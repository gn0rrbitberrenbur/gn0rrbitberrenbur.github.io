<script lang="ts">
    import { flushSync, onDestroy } from "svelte";
    import { Gomoku } from "svelte-gomoku";

    import {
        validateSettings,
        type EngineInfo,
        type GameMode,
        type GameSettings,
        type Player,
        type SearchMetrics,
        type UiToWorker,
        type WorkerToUi,
    } from "./engine/engine.messages";

    type GameMove = { row: number; col: number; player: Player; move: number };

    let game = $state<ReturnType<typeof Gomoku>>();
    let board = $state<(Player | null)[][] | undefined>();
    let history = $state<GameMove[]>([]);
    let engineWorker: Worker | undefined;

    let screen = $state<"menu" | "game">("menu");

    let draft = $state<GameSettings>({
        humanColor: "black",
        gameMode: "freestyle",
        boardSize: 15,
        searchTimeMs: 2000,
        metricsIntervalMs: 50,
        maxDepth: 12,
        maxNodes: 0,
        ttSizeBytes: 0,
    });

    let settings = $state<GameSettings>({
        humanColor: "black",
        gameMode: "freestyle",
        boardSize: 15,
        searchTimeMs: 2000,
        metricsIntervalMs: 50,
        maxDepth: 12,
        maxNodes: 0,
        ttSizeBytes: 0,
    });

    let engineInfo = $state<EngineInfo | null>(null);
    let menuError = $state("");
    let ready = $state(false);
    let locked = $state(true);
    let ended = $state(false);
    let failed = $state(false);
    let winner = $state<Player | null>(null);
    let current = $state<Player>("black");
    let liveMetricsEnabled = $state(false);
    let metricsPending = $state(false);
    let status = $state("");

    let metrics = $state<SearchMetrics | null>(null);
    let metricsWarning = $state("");

    const numberFormatter = new Intl.NumberFormat("en-US", {
        maximumFractionDigits: 0,
    });

    function colorName(color: Player): string {
        return color === "black" ? "Black" : "White";
    }

    function gameModeName(mode: GameMode): string {
        return mode === "standard"
            ? "Standard · exactly five"
            : "Freestyle · five or more";
    }

    function formatNumber(value: number | null | undefined): string {
        return value == null ? "—" : numberFormatter.format(value);
    }

    function formatDecimal(value: number | null | undefined): string {
        return value == null
            ? "—"
            : value.toLocaleString("en-US", {
                  maximumFractionDigits: 2,
              });
    }

    let metricCards = $derived([
        {
            label: "Nodes",
            value: formatNumber(metrics?.nodes_total),
        },
        {
            label: "Nodes / Second",
            value: formatNumber(metrics?.nps),
        },
        {
            label: "Search Time",
            value: metrics ? `${formatNumber(metrics.elapsed_ms)} ms` : "—",
        },
        {
            label: "Current Depth",
            value: formatNumber(metrics?.depth_current),
        },
        {
            label: "Completed Depth",
            value: formatNumber(metrics?.depth_completed),
        },
        {
            label: "Active Workers",
            value: formatNumber(metrics?.workers_active),
        },
        {
            label: "Root Candidates",
            value: formatNumber(metrics?.root_candidates_count),
        },
        {
            label: "Alpha-Beta Cutoffs",
            value: formatNumber(metrics?.alpha_beta_cutoffs_total),
        },
        {
            label: "Rating · Black positive",
            value: formatDecimal(metrics?.score),
        },
        {
            label: "Best Move · Column / Row",
            value: metrics?.best_move
                ? `${metrics.best_move.x + 1} / ${metrics.best_move.y + 1}`
                : "—",
        },
        {
            label: "TT-Probes",
            value: formatNumber(metrics?.tt_probes_total),
        },
        {
            label: "TT-Hits",
            value: formatNumber(metrics?.tt_hits_total),
        },
        {
            label: "TT-Hit Rate",
            value:
                metrics && metrics.tt_probes_total > 0
                    ? `${formatDecimal(
                          (metrics.tt_hits_total / metrics.tt_probes_total) *
                              100,
                      )} %`
                    : "—",
        },
        {
            label: "TT-Occupancy",
            value: metrics
                ? `${formatDecimal(metrics.tt_occupancy_permille / 10)} %`
                : "—",
        },
        {
            label: "TT-Capacity",
            value: formatNumber(metrics?.tt_capacity_entries),
        },
        {
            label: "TT-Memory",
            value: metrics
                ? `${formatDecimal(metrics.tt_allocated_bytes / 1024 / 1024)} MiB`
                : "—",
        },
    ]);

    function stopWorker(): void {
        engineWorker?.terminate();
        engineWorker = undefined;
    }

    onDestroy(stopWorker);

    function fail(message: string): void {
        failed = true;
        locked = true;
        metricsPending = false;
        status = message;
        console.error(message);
        stopWorker();
    }

    function send(message: UiToWorker): void {
        if (!engineWorker) {
            fail("The connection to the engine is missing.");
            return;
        }

        engineWorker.postMessage(message);
    }

    function handleWorkerMessage(message: WorkerToUi): void {
        switch (message.type) {
            case "log":
                console.debug(`[${message.stream}] ${message.text}`);
                break;

            case "ready":
                engineInfo = message.engineInfo;
                ready = true;

                if (settings.humanColor === "white") {
                    locked = true;
                    status = "Engine opens as black...";
                    send({ type: "begin" });
                } else {
                    locked = false;
                    status = "Your turn.";
                }
                break;

            case "metrics-state":
                liveMetricsEnabled = message.enabled;
                metricsPending = false;
                break;

            case "metrics":
                metrics = message.metrics;
                metricsWarning = "";
                break;

            case "metrics-error":
                metricsWarning = `Metrics could not be read: ${message.message}`;

                console.error(metricsWarning);
                break;

            case "move": {
                if (!game || current === settings.humanColor || ended) {
                    fail("Engine returned an unexpected move.");
                    return;
                }

                // move() also considers the locked prop.
                flushSync(() => {
                    locked = false;
                });

                if (!game.move(message.row, message.col)) {
                    fail("The engine move could not be made.");
                    return;
                }

                locked = ended;

                if (!ended) {
                    status = "Your turn.";
                }
                break;
            }

            case "error":
                fail(`Engine error: ${message.message}`);
                break;
        }
    }

    function startGame(event: SubmitEvent): void {
        event.preventDefault();

        const validationError = validateSettings(draft);

        if (validationError) {
            menuError = validationError;
            return;
        }

        stopWorker();

        settings = { ...draft };
        menuError = "";
        ready = false;
        locked = true;
        ended = false;
        failed = false;
        winner = null;
        current = "black";
        liveMetricsEnabled = false;
        metricsPending = false;
        metrics = null;
        metricsWarning = "";
        board = undefined;
        history = [];
        status = "WASM Engine is loading...";
        engineInfo = null;
        screen = "game";

        try {
            const worker = new Worker(
                new URL("./engine/engine.worker.ts", import.meta.url),
                { type: "module" },
            );

            engineWorker = worker;

            worker.onmessage = (event: MessageEvent<WorkerToUi>) => {
                if (engineWorker !== worker || screen !== "game") return;
                handleWorkerMessage(event.data);
            };

            worker.onerror = (event) => {
                if (engineWorker !== worker) return;

                console.error("Worker error event:", event);

                fail(
                    `Worker error: ${
                        event.message || "Details are in the browser console."
                    }`,
                );
            };

            worker.onmessageerror = () => {
                if (engineWorker !== worker) return;
                fail("A worker message could not be read.");
            };

            send({
                type: "init",
                settings: { ...settings },
            });
        } catch (error) {
            fail(
                `Worker could not be started: ${
                    error instanceof Error ? error.message : String(error)
                }`,
            );
        }
    }

    function returnToMenu(): void {
        stopWorker();

        screen = "menu";
        ready = false;
        locked = true;
        ended = false;
        failed = false;
        metricsPending = false;
        metrics = null;
        metricsWarning = "";
        menuError = "";
        board = undefined;
        history = [];
    }

    function handleMove(move: {
        row: number;
        col: number;
        player: Player;
    }): void {
        if (move.player !== settings.humanColor) return;

        locked = true;
        metrics = null;
        metricsWarning = "";

        const worker = engineWorker;

        // Wins and draws are checked by the component after onMove.
        queueMicrotask(() => {
            if (
                !worker ||
                engineWorker !== worker ||
                screen !== "game" ||
                ended ||
                failed
            ) {
                return;
            }

            if (!ready) {
                fail("The engine is not ready yet.");
                return;
            }

            status = "Engine is thinking...";

            send({
                type: "turn",
                row: move.row,
                col: move.col,
            });
        });
    }

    function handleWin(player: Player): void {
        if (settings.gameMode === "standard") {
            const lastMove = history.at(-1);
            if (!lastMove || !hasExactFive(lastMove)) {
                winner = null;
                current = player === "black" ? "white" : "black";
                return;
            }
        }

        ended = true;
        locked = true;

        status = player === settings.humanColor ? "You win!" : "Engine wins!";
    }

    function hasExactFive(move: GameMove): boolean {
        const stone = board?.[move.row]?.[move.col];
        if (!stone) return false;

        const directions = [
            [0, 1],
            [1, 0],
            [1, 1],
            [1, -1],
        ];
        return directions.some(([dr, dc]) => {
            let count = 1;
            for (const sign of [-1, 1]) {
                let row = move.row + dr * sign;
                let col = move.col + dc * sign;
                while (board?.[row]?.[col] === stone) {
                    count += 1;
                    row += dr * sign;
                    col += dc * sign;
                }
            }
            return count === 5;
        });
    }

    function handleDraw(): void {
        ended = true;
        locked = true;
        status = "Draw";
    }

    function toggleMetrics(): void {
        if (!ready || locked || failed || metricsPending || !engineWorker) {
            return;
        }

        metricsPending = true;
        send({ type: "toggle-metrics" });
    }
</script>

<svelte:head>
    <title>Moku Gomoku</title>
    <meta name="description" content="Play Gomoku against moku" />
</svelte:head>

<main class:menu-screen={screen === "menu"} class="game-shell">
    <header>
        <div>
            <h1>
                {#if screen === "menu"}
                    Gomoku
                {:else if engineInfo}
                    {engineInfo.name} {engineInfo.version}
                {:else}
                    Loading engine...
                {/if}
            </h1>

            <p class="subtitle">
                {#if screen === "menu"}
                    Configure your game.
                {:else}
                    You: {colorName(settings.humanColor)}
                    · Engine:
                    {colorName(
                        settings.humanColor === "black" ? "white" : "black",
                    )}
                {/if}
            </p>
        </div>

        {#if screen === "game"}
            <div class="controls">
                <button onclick={returnToMenu}>New Game</button>

                <button
                    onclick={toggleMetrics}
                    disabled={!ready || locked || failed || metricsPending}
                >
                    Live metrics {liveMetricsEnabled ? "off" : "on"}
                </button>
            </div>
        {/if}
    </header>

    {#if screen === "menu"}
        <section class="panel menu-panel" aria-labelledby="menu-title">
            <h2 id="menu-title">New Game</h2>

            <form onsubmit={startGame}>
                <label>
                    Your color
                    <select bind:value={draft.humanColor}>
                        <option value="black">Black · you start</option>
                        <option value="white">White · engine starts</option>
                    </select>
                </label>

                <label>
                    Game mode
                    <select bind:value={draft.gameMode}>
                        <option value="freestyle">
                            Freestyle · five or more in a row
                        </option>
                        <option value="standard">
                            Standard · exactly five in a row
                        </option>
                    </select>
                </label>

                <label>
                    Board size
                    <input
                        type="number"
                        min="5"
                        max="19"
                        step="1"
                        required
                        bind:value={draft.boardSize}
                    />
                    <small>Quadratic board with 5 to 19 fields per side.</small>
                </label>

                <details class="dev-options">
                    <summary>
                        <span class="dev-options-arrow" aria-hidden="true">
                            ▶
                        </span>
                        <span>devoptions</span>
                    </summary>

                    <div class="dev-options-content">
                        <label>
                            Engine search time per move (ms)
                            <input
                                type="number"
                                min="100"
                                max="60000"
                                step="1"
                                required
                                bind:value={draft.searchTimeMs}
                            />
                            <small>100 to 60000 ms</small>
                        </label>

                        <label>
                            Metrics interval (ms)
                            <input
                                type="number"
                                min="1"
                                max="60000"
                                step="1"
                                required
                                bind:value={draft.metricsIntervalMs}
                            />
                            <small>
                                Progress updates at least after this interval.
                            </small>
                        </label>

                        <label>
                            Maximum search depth
                            <input
                                type="number"
                                min="1"
                                max="20"
                                step="1"
                                required
                                bind:value={draft.maxDepth}
                            />
                            <small>
                                1 to 20 plies. Time limits may stop earlier.
                            </small>
                        </label>

                        <label>
                            Maximum recursive nodes
                            <input
                                type="number"
                                min="0"
                                max="2147483647"
                                step="1"
                                required
                                bind:value={draft.maxNodes}
                            />
                            <small>0 disables the node limit.</small>
                        </label>

                        <label>
                            TT memory budget
                            <select bind:value={draft.ttSizeBytes}>
                                <option value={0}>Default · 192 MiB</option>
                                <option value={16 * 1024 * 1024}>16 MiB</option>
                                <option value={32 * 1024 * 1024}>32 MiB</option>
                                <option value={64 * 1024 * 1024}>64 MiB</option>
                                <option value={128 * 1024 * 1024}>
                                    128 MiB
                                </option>
                                <option value={256 * 1024 * 1024}>
                                    256 MiB · capped at default
                                </option>
                            </select>
                            <small>
                                Entry storage is rounded down to a power-of-two
                                size.
                            </small>
                        </label>
                    </div>
                </details>

                {#if menuError}
                    <p class="warning" role="alert">{menuError}</p>
                {/if}

                <button class="primary" type="submit">Start Game</button>
            </form>
        </section>
    {:else}
        <section class="panel" aria-label="Gomoku game">
            <p class="status" role="status">{status}</p>

            <p class="game-summary">
                {settings.boardSize} × {settings.boardSize}
                · Mode: {gameModeName(settings.gameMode)}
                · Search time: {formatNumber(settings.searchTimeMs)} ms · Max depth:
                {settings.maxDepth}
                · Max nodes: {settings.maxNodes === 0
                    ? "unlimited"
                    : formatNumber(settings.maxNodes)}
                · TT: {settings.ttSizeBytes === 0
                    ? "default"
                    : `${settings.ttSizeBytes / 1024 / 1024} MiB budget`}
                · Metrics interval: {formatNumber(settings.metricsIntervalMs)} ms
            </p>

            <div
                class="board-frame"
                style={`--board-size: ${settings.boardSize}`}
            >
                <Gomoku
                    class="site-theme"
                    bind:this={game}
                    bind:locked
                    bind:winner
                    bind:current
                    bind:board
                    bind:history
                    size={settings.boardSize}
                    onMove={handleMove}
                    onWin={handleWin}
                    onDraw={handleDraw}
                />
            </div>
        </section>

        <details class="metrics-options">
            <summary>
                <div class="summary-content">
                    <div class="metrics-summary-title">
                        <span class="metrics-options-arrow" aria-hidden="true">
                            ▶
                        </span>
                        <span>Search Statistics</span>
                    </div>
                    <span class="debug-state" class:active={liveMetricsEnabled}>
                        {liveMetricsEnabled
                            ? "Live metrics on"
                            : "Live metrics off"}
                    </span>
                </div>
            </summary>

            <div class="metrics-options-content">
                {#if metricsWarning}
                    <p class="warning" role="alert">{metricsWarning}</p>
                {/if}

                <div class="debug-heading">
                    <p>
                        {#if !liveMetricsEnabled}
                            Live metrics disabled.
                        {:else if metrics?.event === "search_progress"}
                            Search running · Values are being updated.
                        {:else if metrics?.event === "search_finished"}
                            Search finished · last Snapshot.
                        {:else}
                            Waiting for search metrics
                        {/if}
                    </p>
                </div>

                <dl class="metrics-grid">
                    {#each metricCards as card (card.label)}
                        <div class="metric-card">
                            <dt>{card.label}</dt>
                            <dd>{card.value}</dd>
                        </div>
                    {/each}
                </dl>
            </div>
        </details>
    {/if}
</main>

<style>
    .game-shell {
        width: min(100%, 1100px);
        min-height: 100vh;
        margin: 0 auto;
        padding: 2rem 1rem;
        display: grid;
        align-content: center;
        justify-items: center;
        gap: 1.5rem;
        box-sizing: border-box;
    }

    header {
        width: 100%;
    }

    h1 {
        margin: 0;
        font-size: clamp(2.2rem, 5vw, 3.5rem);
        line-height: 1.05;
        letter-spacing: -0.05em;
        color: var(--text);
    }

    .subtitle {
        margin: 0.5rem 0 0;
        color: var(--muted);
        font-size: 0.98rem;
    }

    .controls {
        display: flex;
        gap: 0.75rem;
        flex-wrap: wrap;
        justify-content: flex-end;
    }

    .controls button,
    .primary,
    form button {
        border: 1px solid var(--border);
        border-radius: 999px;
        background: var(--surface);
        color: var(--text);
        padding: 0.7rem 1.1rem;
        cursor: pointer;
        transition:
            transform 0.15s ease,
            border-color 0.15s ease,
            background 0.15s ease;
    }

    .controls button:hover,
    .primary:hover,
    form button:hover {
        transform: translateY(-1px);
        border-color: var(--accent);
        background: rgba(254, 128, 25, 0.08);
    }

    .panel {
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: 1rem;
        box-shadow: 0 12px 28px rgba(0, 0, 0, 0.08);
        padding: 1.2rem 1.1rem;
    }

    .menu-panel {
        width: min(100%, 640px);
        justify-self: center;
        margin: 0 auto;
    }

    h2 {
        margin: 0 0 1rem;
        font-size: 1.4rem;
        color: var(--text);
    }

    form {
        display: grid;
        gap: 1rem;
    }

    label {
        display: grid;
        gap: 0.5rem;
        font-weight: 600;
        color: var(--text);
    }

    select,
    input {
        width: 100%;
        box-sizing: border-box;
        background: rgba(255, 255, 255, 0.18);
        border: 1px solid var(--border);
        border-radius: 0.7rem;
        color: var(--text);
        padding: 0.7rem 0.8rem;
    }

    small {
        color: var(--muted);
        font-size: 0.82rem;
        font-weight: 500;
    }

    .dev-options {
        border: 1px solid var(--border);
        border-radius: 0.8rem;
        overflow: hidden;
        background: rgba(0, 0, 0, 0.02);
    }

    .dev-options summary {
        display: flex;
        align-items: center;
        gap: 0.55rem;
        cursor: pointer;
        padding: 0.7rem 0.8rem;
        font-weight: 700;
        color: var(--text);
        list-style: none;
    }

    .dev-options summary::-webkit-details-marker {
        display: none;
    }

    .dev-options-arrow {
        display: inline-block;
        font-size: 0.75rem;
        transition: transform 0.15s ease;
    }

    .dev-options[open] .dev-options-arrow {
        transform: rotate(90deg);
    }

    .hint,
    .warning,
    .status,
    .game-summary {
        margin: 0;
        color: var(--muted);
    }

    .warning {
        color: var(--accent);
        font-weight: 600;
    }

    .status {
        font-size: 1rem;
        font-weight: 700;
        color: var(--accent-strong);
    }

    .game-summary {
        margin-top: 0.35rem;
        margin-bottom: 1rem;
        font-size: 0.9rem;
    }

    .board-frame {
        display: flex;
        justify-content: center;
        align-items: center;
        padding: 1rem 0;
    }

    :global(.site-theme) {
        --board-bg: var(--surface);
        --board-border: var(--border);
        --grid-line: var(--accent);
        display: inline-block;
        font-family: inherit;
    }

    :global(.site-theme .board) {
        background: var(--board-bg);
        border: 2px solid var(--board-border);
        border-radius: 0.65rem;
        box-shadow:
            inset 0 0 0 1px rgba(255, 255, 255, 0.08),
            0 14px 30px rgba(0, 0, 0, 0.12);
    }

    :global(.site-theme .tile) {
        border-color: var(--grid-line);
    }

    :global(.site-theme .stone.black) {
        background: radial-gradient(circle at 30% 30%, #4f4f4f, #111111 68%);
    }

    :global(.site-theme .stone.white) {
        background: radial-gradient(circle at 30% 30%, #ffffff, #dfe3ea);
        border: 1px solid var(--border);
    }

    :global(.site-theme .cell.preview:hover .stone.ghost) {
        opacity: 0.45;
    }

    .debug-heading {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 1rem;
        margin-bottom: 1rem;
    }

    .debug-heading p {
        margin: 0;
        color: var(--muted);
    }

    .debug-state {
        display: inline-flex;
        align-items: center;
        padding: 0.35rem 0.8rem;
        border-radius: 999px;
        border: 1px solid var(--border);
        background: rgba(0, 0, 0, 0.03);
        color: var(--muted);
        font-size: 0.8rem;
        font-weight: 700;
        text-transform: uppercase;
        letter-spacing: 0.09em;
    }

    .debug-state.active {
        color: var(--green);
        border-color: var(--green);
        background: rgba(104, 157, 106, 0.12);
    }

    .metrics-options {
        width: 100%;
        border: 1px solid var(--border);
        border-radius: 0.8rem;
        overflow: hidden;
        background: rgba(0, 0, 0, 0.02);
    }

    .metrics-options summary {
        cursor: pointer;
        padding: 0.8rem 1rem;
        list-style: none;
        font-weight: 700;
        color: var(--text);
    }

    .metrics-options summary::-webkit-details-marker {
        display: none;
    }

    .summary-content {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 0.75rem;
    }

    .metrics-summary-title {
        display: flex;
        align-items: center;
        gap: 0.55rem;
    }

    .metrics-options-arrow {
        display: inline-block;
        font-size: 0.75rem;
        transition: transform 0.15s ease;
    }

    .metrics-options[open] .metrics-options-arrow {
        transform: rotate(90deg);
    }

    .metrics-options-content {
        display: grid;
        gap: 1rem;
        padding: 0 1rem 1rem;
    }

    .metrics-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
        gap: 0.8rem;
        margin: 0;
    }

    .metric-card {
        display: grid;
        gap: 0.3rem;
        padding: 0.8rem 0.9rem;
        border-radius: 0.8rem;
        border: 1px solid var(--border);
        background: rgba(255, 255, 255, 0.04);
    }

    .metric-card dt {
        color: var(--muted);
        font-size: 0.76rem;
        letter-spacing: 0.06em;
        text-transform: uppercase;
    }

    .metric-card dd {
        margin: 0;
        font-weight: 700;
        color: var(--text);
    }

    @media (max-width: 640px) {
        .game-shell {
            grid-template-columns: minmax(0, 1fr);
            min-height: auto;
            padding: 1rem 0 2rem;
            align-content: start;
        }

        header {
            display: grid;
            gap: 0.75rem;
            align-items: start;
        }

        .controls {
            width: 100%;
            justify-content: stretch;
            flex-wrap: nowrap;
        }

        .controls button {
            flex: 1 1 0;
            width: 100%;
        }

        .panel {
            width: 100%;
            box-sizing: border-box;
            padding-inline: 0.5rem;
        }

        .menu-panel {
            width: min(100%, 640px);
        }

        .board-frame {
            container-type: inline-size;
            padding: 0.5rem 0;
        }

        :global(.site-theme .board) {
            --cell: min(32px, calc((100cqw - 4px) / var(--size))) !important;
        }

        .debug-heading {
            display: grid;
            gap: 0.5rem;
            align-items: start;
        }

        .metrics-grid {
            grid-template-columns: repeat(2, minmax(0, 1fr));
        }
    }
</style>
