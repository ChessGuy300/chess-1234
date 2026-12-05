# chess-1234
Chess 1234 — a free, not-for-profit online chess game with 7 difficulty levels, 1 &amp; 2 player modes, and an AI coach.
# Chess 1234

Play **Chess 1234** online for free: [https://sites.google.com/view/6767676767-chess1234/chess-1234](https://sites.google.com/view/6767676767-chess1234/chess-1234)

### Features
- 7 difficulty levels
- 1 & 2 player modes
- Built-in AI coach
- Customisable board and settings

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chess 1234</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome for crisp Chess icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Tone.js for procedural sound effects -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --board-light: #e2e8f0;
            --board-dark: #475569;
            --board-border-inner: #1e293b;
            --board-border-outer: #334155;
            --highlight-move: rgba(56, 189, 248, 0.45);
            --highlight-last: rgba(250, 204, 21, 0.35);
            --highlight-check: rgba(239, 68, 68, 0.75);
        }

        body {
            font-family: 'Inter', sans-serif;
            background: radial-gradient(circle at top left, #0f172a, #1e1b4b, #090d16);
            color: #f8fafc;
            min-height: 100vh;
            overflow-x: hidden;
            user-select: none;
        }

        h1, .brand-font {
            font-family: 'Cinzel', serif;
        }

        /* Responsive Chessboard Sizing (Optimized for Google Sites Embeds) */
        .board-wrapper {
            width: min(92vw, 66vh, 540px);
            height: min(92vw, 66vh, 540px);
            box-shadow: 0 20px 40px -12px rgba(0, 0, 0, 0.7), 0 0 0 6px var(--board-border-inner), 0 0 0 8px var(--board-border-outer);
            border-radius: 0.75rem;
            overflow: hidden;
            position: relative;
            transition: box-shadow 0.3s ease;
        }

        .chess-grid {
            display: grid;
            grid-template-columns: repeat(8, 1fr);
            grid-template-rows: repeat(8, 1fr);
            width: 100%;
            height: 100%;
        }

        .square {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: background-color 0.2s ease;
        }

        .square.light {
            background-color: var(--board-light);
            color: #1e293b;
        }

        .square.dark {
            background-color: var(--board-dark);
            color: #f8fafc;
        }

        /* Highlights */
        .square.selected {
            background-color: #0284c7 !important;
        }

        .square.last-move::after {
            content: '';
            position: absolute;
            inset: 0;
            background-color: var(--highlight-last);
            pointer-events: none;
        }

        .square.in-check {
            background: radial-gradient(circle, #ef4444 20%, #991b1b 100%) !important;
            animation: pulseCheck 1.5s infinite;
        }

        @keyframes pulseCheck {
            0%, 100% { filter: brightness(1); }
            50% { filter: brightness(1.25); }
        }

        /* Legal move indicators */
        .valid-dot {
            width: 28%;
            height: 28%;
            background-color: rgba(15, 23, 42, 0.35);
            border-radius: 50%;
            pointer-events: none;
            z-index: 5;
            transition: transform 0.15s ease;
        }

        .square.dark .valid-dot {
            background-color: rgba(248, 250, 252, 0.35);
        }

        .square:hover .valid-dot {
            transform: scale(1.25);
        }

        .valid-capture {
            position: absolute;
            inset: 6%;
            border: 4px solid rgba(239, 68, 68, 0.75);
            border-radius: 50%;
            pointer-events: none;
            z-index: 5;
        }

        /* Chess Pieces & Custom Styles */
        .piece {
            font-size: clamp(1.5rem, 5.2vw, 2.85rem);
            z-index: 10;
            transition: transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1), color 0.25s ease, filter 0.25s ease;
            pointer-events: none;
            line-height: 1;
        }

        /* Style 1: Modern Classic (Default) */
        .piece-style-classic.white {
            color: #ffffff;
            filter: drop-shadow(0 3px 3px rgba(0, 0, 0, 0.65)) drop-shadow(0 0 1px #0f172a);
        }
        .piece-style-classic.black {
            color: #0f172a;
            filter: drop-shadow(0 2px 2px rgba(255, 255, 255, 0.35));
        }

        /* Style 2: Royal Gold & Obsidian */
        .piece-style-royal.white {
            color: #fef08a;
            filter: drop-shadow(0 3px 4px rgba(0, 0, 0, 0.8)) drop-shadow(0 0 2px #b45309);
        }
        .piece-style-royal.black {
            color: #1e1b4b;
            filter: drop-shadow(0 2px 2px rgba(165, 180, 252, 0.45)) drop-shadow(0 0 1px #000000);
        }

        /* Style 3: Cyberpunk Neon */
        .piece-style-neon.white {
            color: #e0f2fe;
            filter: drop-shadow(0 0 6px #38bdf8) drop-shadow(0 2px 3px rgba(0, 0, 0, 0.85));
        }
        .piece-style-neon.black {
            color: #18181b;
            filter: drop-shadow(0 0 5px #f43f5e) drop-shadow(0 0 1px #fb7185);
        }

        /* Style 4: Traditional Staunton Unicode */
        .piece-style-staunton {
            font-family: "Segoe UI Symbol", "Apple Symbols", "DejaVu Sans", serif;
            font-size: clamp(1.85rem, 6vw, 3.35rem);
        }
        .piece-style-staunton.white {
            color: #fffbeb;
            filter: drop-shadow(0 3px 3px rgba(0, 0, 0, 0.7)) drop-shadow(0 0 1px #451a03);
        }
        .piece-style-staunton.black {
            color: #1c1917;
            filter: drop-shadow(0 2px 2px rgba(255, 255, 255, 0.35));
        }

        .square:hover .piece {
            transform: translateY(-2px) scale(1.06);
        }

        /* Coordinate Labels */
        .coord-rank {
            position: absolute;
            top: 2px;
            left: 4px;
            font-size: 0.65rem;
            font-weight: 700;
            opacity: 0.75;
            pointer-events: none;
        }

        .coord-file {
            position: absolute;
            bottom: 1px;
            right: 4px;
            font-size: 0.65rem;
            font-weight: 700;
            opacity: 0.75;
            pointer-events: none;
        }

        /* Custom Arcade/Game Buttons */
        .game-btn {
            background: linear-gradient(145deg, #1e293b, #0f172a);
            border: 1px solid rgba(148, 163, 184, 0.25);
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.4), inset 0 1px 0 rgba(255, 255, 255, 0.1);
            transition: all 0.2s ease;
        }

        .game-btn:hover:not(:disabled) {
            transform: translateY(-2px);
            border-color: #38bdf8;
            box-shadow: 0 8px 15px -3px rgba(56, 189, 248, 0.25), inset 0 1px 0 rgba(255, 255, 255, 0.2);
        }

        .game-btn:active:not(:disabled) {
            transform: translateY(0);
        }

        .game-btn:disabled {
            opacity: 0.45;
            cursor: not-allowed;
        }

        .game-btn-primary {
            background: linear-gradient(135deg, #0284c7, #2563eb);
            border: 1px solid rgba(125, 211, 252, 0.4);
        }

        .game-btn-primary:hover:not(:disabled) {
            background: linear-gradient(135deg, #0ea5e9, #3b82f6);
            box-shadow: 0 8px 20px -3px rgba(14, 165, 233, 0.45);
        }

        /* Theme Swatch Selector */
        .theme-swatch {
            transition: all 0.2s ease;
        }
        .theme-swatch.active {
            box-shadow: 0 0 0 2px #0f172a, 0 0 0 4px #38bdf8;
            transform: scale(1.06);
        }

        /* Custom Scrollbar for Move History */
        .custom-scroll::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scroll::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.5);
            border-radius: 4px;
        }
        .custom-scroll::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 4px;
        }
    </style>
</head>
<body class="flex flex-col items-center justify-center p-2 sm:p-3 lg:p-4">

    <!-- Header -->
    <header class="w-full max-w-6xl flex flex-wrap items-center justify-between gap-2 mb-2.5">
        <div class="flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-sky-400 to-indigo-600 flex items-center justify-center shadow-lg">
                <i class="fa-solid fa-chess-knight text-white text-lg"></i>
            </div>
            <div>
                <h1 class="text-lg sm:text-xl font-bold tracking-wider text-white leading-tight">CHESS 1234</h1>
                <p class="text-[11px] text-slate-400">Full FIDE Rules, AI & Coach Analysis</p>
            </div>
        </div>

        <!-- Status Pill -->
        <div id="status-banner" class="px-3.5 py-1.5 rounded-full bg-slate-800/80 border border-slate-700 backdrop-blur-md flex items-center gap-2 shadow-lg">
            <span id="turn-indicator" class="w-3 h-3 rounded-full bg-white shadow-[0_0_8px_#fff]"></span>
            <span id="status-text" class="text-xs sm:text-sm font-semibold tracking-wide text-slate-100">White's Turn</span>
        </div>
    </header>

    <!-- Main Game Container -->
    <main class="w-full max-w-6xl flex flex-col lg:flex-row items-center lg:items-stretch justify-center gap-4">
        
        <!-- Left / Center: Board & Player Bars -->
        <div class="flex flex-col items-center justify-center gap-2">
            
            <!-- Top Player Bar (Black by default) -->
            <div id="top-player-bar" class="w-full flex items-center justify-between bg-slate-900/75 border border-slate-800 px-3 py-1.5 rounded-xl backdrop-blur-sm">
                <div class="flex items-center gap-2">
                    <div id="top-avatar" class="w-7 h-7 rounded-lg bg-slate-800 border border-slate-600 flex items-center justify-center text-slate-200 text-xs">
                        <i class="fa-solid fa-robot"></i>
                    </div>
                    <div>
                        <div id="top-name" class="text-xs sm:text-sm font-semibold text-slate-200 leading-tight">AI Opponent (Black)</div>
                        <div id="top-captured" class="flex items-center gap-1 text-[11px] text-slate-400 h-3.5"></div>
                    </div>
                </div>
                <div id="top-advantage" class="text-xs font-bold text-sky-400 bg-sky-950/60 px-2 py-0.5 rounded hidden"></div>
            </div>

            <!-- The Chessboard -->
            <div class="board-wrapper">
                <div id="chessboard" class="chess-grid"></div>

                <!-- Pawn Promotion Modal Overlay -->
                <div id="promotion-modal" class="hidden absolute inset-0 bg-slate-950/80 backdrop-blur-sm z-30 flex flex-col items-center justify-center p-4">
                    <div class="bg-slate-900 border border-slate-700 p-5 rounded-2xl shadow-2xl text-center">
                        <h3 class="text-base font-bold text-white mb-3">Promote Pawn To</h3>
                        <div id="promotion-options" class="flex items-center gap-3">
                            <!-- Populated dynamically -->
                        </div>
                    </div>
                </div>

                <!-- Game Over Overlay -->
                <div id="gameover-modal" class="hidden absolute inset-0 bg-slate-950/85 backdrop-blur-md z-40 flex flex-col items-center justify-center p-6 text-center">
                    <div class="bg-slate-900/95 border border-slate-700 p-6 sm:p-8 rounded-2xl shadow-2xl max-w-sm w-full">
                        <div id="gameover-icon" class="w-16 h-16 mx-auto mb-4 rounded-full bg-gradient-to-tr from-amber-500 to-yellow-300 flex items-center justify-center text-slate-950 text-3xl shadow-lg">
                            <i class="fa-solid fa-trophy"></i>
                        </div>
                        <h2 id="gameover-title" class="text-2xl font-bold text-white brand-font mb-1">Checkmate!</h2>
                        <p id="gameover-subtitle" class="text-sm text-slate-300 mb-6">White wins the match.</p>
                        <button onclick="resetGame()" class="w-full py-3 px-4 rounded-xl game-btn game-btn-primary font-semibold text-white flex items-center justify-center gap-2">
                            <i class="fa-solid fa-rotate-right"></i> Play Again
                        </button>
                    </div>
                </div>
            </div>

            <!-- Bottom Player Bar (White by default) -->
            <div id="bottom-player-bar" class="w-full flex items-center justify-between bg-slate-900/75 border border-slate-800 px-3 py-1.5 rounded-xl backdrop-blur-sm">
                <div class="flex items-center gap-2">
                    <div id="bottom-avatar" class="w-7 h-7 rounded-lg bg-slate-100 border border-white flex items-center justify-center text-slate-900 text-xs">
                        <i class="fa-solid fa-user"></i>
                    </div>
                    <div>
                        <div id="bottom-name" class="text-xs sm:text-sm font-semibold text-white leading-tight">You (White)</div>
                        <div id="bottom-captured" class="flex items-center gap-1 text-[11px] text-slate-400 h-3.5"></div>
                    </div>
                </div>
                <div id="bottom-advantage" class="text-xs font-bold text-sky-400 bg-sky-950/60 px-2 py-0.5 rounded hidden"></div>
            </div>
        </div>

        <!-- Right Sidebar: Controls & Move History -->
        <aside class="w-full max-w-md lg:w-80 flex flex-col justify-between gap-2.5 bg-slate-900/70 border border-slate-800 p-3 rounded-2xl backdrop-blur-md shadow-xl">
            
            <!-- Game Mode & AI Difficulty -->
            <div class="space-y-2">
                <div class="flex items-center justify-between">
                    <span class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Game Mode</span>
                    <button id="sound-toggle" onclick="toggleSound()" class="text-slate-300 hover:text-sky-400 text-xs px-2 py-0.5 rounded-lg bg-slate-800/80 border border-slate-700" title="Toggle Sound">
                        <i id="sound-icon" class="fa-solid fa-volume-high"></i>
                    </button>
                </div>
                <div class="grid grid-cols-2 gap-1.5">
                    <button id="mode-ai" onclick="setGameMode('ai')" class="py-1.5 px-2.5 rounded-xl text-xs font-semibold game-btn game-btn-primary text-white flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-robot"></i> vs AI
                    </button>
                    <button id="mode-pvp" onclick="setGameMode('pvp')" class="py-1.5 px-2.5 rounded-xl text-xs font-semibold game-btn text-slate-300 flex items-center justify-center gap-1.5">
                        <i class="fa-solid fa-user-group"></i> 2 Players
                    </button>
                </div>

                <!-- AI Difficulty Selector (7 Levels) -->
                <div id="ai-settings" class="pt-0.5">
                    <div class="flex items-center justify-between mb-1">
                        <label class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">AI Strength</label>
                        <span id="diff-label" class="text-[11px] font-medium text-sky-400">Club (~1200)</span>
                    </div>
                    <div class="grid grid-cols-4 gap-1">
                        <button onclick="setAIDifficulty(0)" id="diff-0" class="diff-btn py-1 rounded-lg text-[10px] font-medium game-btn text-slate-300" title="Easy (~250)">Easy</button>
                        <button onclick="setAIDifficulty(1)" id="diff-1" class="diff-btn py-1 rounded-lg text-[10px] font-medium game-btn text-slate-300" title="Novice (~600)">Novice</button>
                        <button onclick="setAIDifficulty(2)" id="diff-2" class="diff-btn py-1 rounded-lg text-[10px] font-medium game-btn text-slate-300" title="Casual (~900)">Casual</button>
                        <button onclick="setAIDifficulty(3)" id="diff-3" class="diff-btn py-1 rounded-lg text-[10px] font-medium game-btn game-btn-primary text-white" title="Club (~1200)">Club</button>
                        <button onclick="setAIDifficulty(4)" id="diff-4" class="diff-btn py-1 rounded-lg text-[10px] font-medium game-btn text-slate-300" title="Tactical (~1600)">Tactical</button>
                        <button onclick="setAIDifficulty(5)" id="diff-5" class="diff-btn py-1 rounded-lg text-[10px] font-medium game-btn text-slate-300" title="Grandmaster (~2000)">GM</button>
                        <button onclick="setAIDifficulty(6)" id="diff-6" class="diff-btn col-span-2 py-1 rounded-lg text-[10px] font-semibold game-btn text-amber-300" title="Super Grandmaster (~3000)">Super GM</button>
                    </div>
                </div>

                <!-- Coach Mode Toggle & Feedback Panel -->
                <div class="pt-0.5">
                    <div class="flex items-center justify-between mb-1">
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-slate-400 flex items-center gap-1.5">
                            <i class="fa-solid fa-graduation-cap text-amber-400"></i> Coach Mode
                        </span>
                        <button id="coach-toggle" onclick="toggleCoachMode()" class="px-2 py-0.5 rounded-full text-[10px] font-semibold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40 transition">
                            ON
                        </button>
                    </div>
                    <div id="coach-panel" class="bg-slate-950/75 border border-slate-800 rounded-xl p-2 text-[11px] space-y-1">
                        <div class="flex items-center justify-between">
                            <span id="coach-badge" class="px-1.5 py-0.5 rounded text-[9px] font-bold uppercase tracking-wider bg-slate-800 text-slate-300">Ready</span>
                            <button id="coach-hint-btn" onclick="showCoachHint()" class="text-[10px] text-sky-400 hover:text-sky-300 font-medium flex items-center gap-1">
                                <i class="fa-regular fa-lightbulb"></i> Best Move Hint
                            </button>
                        </div>
                        <p id="coach-message" class="text-slate-300 leading-snug">Make your opening move! I'll analyze every play and highlight tactical improvements.</p>
                    </div>
                </div>
            </div>

            <hr class="border-slate-800">

            <!-- Board & Piece Customization -->
            <div class="space-y-2">
                <div>
                    <div class="flex items-center justify-between mb-1">
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Board Theme</span>
                        <span id="board-theme-label" class="text-[10px] font-medium text-sky-400">Slate</span>
                    </div>
                    <div id="board-theme-options" class="grid grid-cols-5 gap-1.5">
                        <!-- Populated dynamically -->
                    </div>
                </div>

                <div>
                    <div class="flex items-center justify-between mb-1">
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Piece Style</span>
                        <span id="piece-style-label" class="text-[10px] font-medium text-sky-400">Classic</span>
                    </div>
                    <div class="grid grid-cols-2 gap-1">
                        <button onclick="setPieceStyle('classic')" id="pstyle-classic" class="pstyle-btn py-1 px-2 rounded-lg text-[11px] font-medium game-btn game-btn-primary text-white flex items-center justify-center gap-1.5">
                            <i class="fa-solid fa-chess-knight"></i> Classic
                        </button>
                        <button onclick="setPieceStyle('royal')" id="pstyle-royal" class="pstyle-btn py-1 px-2 rounded-lg text-[11px] font-medium game-btn text-slate-300 flex items-center justify-center gap-1.5">
                            <i class="fa-solid fa-crown text-amber-300"></i> Royal Gold
                        </button>
                        <button onclick="setPieceStyle('neon')" id="pstyle-neon" class="pstyle-btn py-1 px-2 rounded-lg text-[11px] font-medium game-btn text-slate-300 flex items-center justify-center gap-1.5">
                            <i class="fa-solid fa-bolt text-sky-400"></i> Cyber Neon
                        </button>
                        <button onclick="setPieceStyle('staunton')" id="pstyle-staunton" class="pstyle-btn py-1 px-2 rounded-lg text-[11px] font-medium game-btn text-slate-300 flex items-center justify-center gap-1.5">
                            <span class="text-xs leading-none">♞</span> Staunton
                        </button>
                    </div>
                </div>
            </div>

            <hr class="border-slate-800">

            <!-- Move History Log -->
            <div class="flex flex-col flex-1 min-h-[85px] max-h-[140px]">
                <div class="flex items-center justify-between mb-1">
                    <span class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Move History</span>
                    <span id="move-count" class="text-[10px] text-slate-500">0 moves</span>
                </div>
                <div id="move-history" class="flex-1 overflow-y-auto custom-scroll bg-slate-950/60 border border-slate-800/80 rounded-xl p-1.5 space-y-0.5 text-[11px] font-mono">
                    <div class="text-slate-500 text-center py-4 italic">Make a move to start the game</div>
                </div>
            </div>

            <!-- Action Buttons (Placed cleanly outside the canvas/board) -->
            <div class="grid grid-cols-3 gap-1.5">
                <button onclick="resetGame()" class="py-1.5 px-2 rounded-xl game-btn text-[11px] font-semibold text-slate-200 flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-plus text-sky-400"></i>
                    <span>New</span>
                </button>
                <button id="undo-btn" onclick="undoMove()" disabled class="py-1.5 px-2 rounded-xl game-btn text-[11px] font-semibold text-slate-200 flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-rotate-left text-amber-400"></i>
                    <span>Undo</span>
                </button>
                <button onclick="flipBoard()" class="py-1.5 px-2 rounded-xl game-btn text-[11px] font-semibold text-slate-200 flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-retweet text-emerald-400"></i>
                    <span>Flip</span>
                </button>
            </div>
        </aside>
    </main>

    <script>
        /**
         * ============================================================================
         * AUDIO SYNTHESIS (Tone.js) - Zero external assets required
         * ============================================================================
         */
        let soundEnabled = true;
        let synth = null;

        function initAudio() {
            if (!synth && typeof Tone !== 'undefined') {
                synth = new Tone.PolySynth(Tone.Synth, {
                    oscillator: { type: "triangle" },
                    envelope: { attack: 0.005, decay: 0.1, sustain: 0.05, release: 0.2 }
                }).toDestination();
                synth.volume.value = -10;
            }
        }

        function playSound(type) {
            if (!soundEnabled) return;
            try {
                if (Tone.context.state !== 'running') Tone.start();
                initAudio();
                if (!synth) return;

                switch (type) {
                    case 'move':
                        synth.triggerAttackRelease("C4", "32n");
                        break;
                    case 'capture':
                        synth.triggerAttackRelease(["E3", "G#3"], "16n");
                        break;
                    case 'castle':
                        synth.triggerAttackRelease(["C4", "G4"], "16n");
                        break;
                    case 'check':
                        synth.triggerAttackRelease(["A4", "D#5"], "16n");
                        break;
                    case 'gameover':
                        synth.triggerAttackRelease(["C4", "E4", "G4", "C5"], "4n");
                        break;
                }
            } catch (e) {
                // Ignore audio context restrictions if not yet interacted
            }
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            const icon = document.getElementById('sound-icon');
            icon.className = soundEnabled ? 'fa-solid fa-volume-high' : 'fa-solid fa-volume-xmark text-slate-500';
        }

        /**
         * ============================================================================
         * CHESS ENGINE, THEMES & STATE
         * ============================================================================
         */
        const BOARD_THEMES = {
            slate:    { name: 'Slate',      light: '#e2e8f0', dark: '#475569', borderIn: '#1e293b', borderOut: '#334155' },
            emerald:  { name: 'Tournament', light: '#eeeed2', dark: '#769656', borderIn: '#2d3b1e', borderOut: '#485e30' },
            walnut:   { name: 'Walnut',     light: '#f0d9b5', dark: '#b58863', borderIn: '#452715', borderOut: '#6b3e23' },
            ocean:    { name: 'Deep Sea',   light: '#dee3e6', dark: '#4b7399', borderIn: '#172a3d', borderOut: '#274666' },
            amethyst: { name: 'Amethyst',   light: '#ede9fe', dark: '#6d28d9', borderIn: '#2e1065', borderOut: '#4c1d95' }
        };

        const PIECE_STYLES = {
            classic:  { name: 'Classic',    type: 'fa' },
            royal:    { name: 'Royal Gold', type: 'fa' },
            neon:     { name: 'Cyber Neon', type: 'fa' },
            staunton: { name: 'Staunton',   type: 'unicode' }
        };

        const PIECE_ICONS = {
            'wK': 'fa-chess-king',   'wQ': 'fa-chess-queen',
            'wR': 'fa-chess-rook',   'wB': 'fa-chess-bishop',
            'wN': 'fa-chess-knight', 'wP': 'fa-chess-pawn',
            'bK': 'fa-chess-king',   'bQ': 'fa-chess-queen',
            'bR': 'fa-chess-rook',   'bB': 'fa-chess-bishop',
            'bN': 'fa-chess-knight', 'bP': 'fa-chess-pawn'
        };

        const PIECE_UNICODE = {
            'wK': '♔', 'wQ': '♕', 'wR': '♖', 'wB': '♗', 'wN': '♘', 'wP': '♙',
            'bK': '♚', 'bQ': '♛', 'bR': '♜', 'bB': '♝', 'bN': '♞', 'bP': '♟'
        };

        let currentBoardTheme = 'slate';
        let currentPieceStyle = 'classic';

        const PIECE_VALUES = { P: 100, N: 320, B: 330, R: 500, Q: 900, K: 20000 };

        // Piece-Square Tables (from White's perspective) for positional AI evaluation
        const PST = {
            P: [
                [0,  0,  0,  0,  0,  0,  0,  0],
                [50, 50, 50, 50, 50, 50, 50, 50],
                [10, 10, 20, 30, 30, 20, 10, 10],
                [5,  5, 10, 25, 25, 10,  5,  5],
                [0,  0,  0, 20, 20,  0,  0,  0],
                [5, -5,-10,  0,  0,-10, -5,  5],
                [5, 10, 10,-20,-20, 10, 10,  5],
                [0,  0,  0,  0,  0,  0,  0,  0]
            ],
            N: [
                [-50,-40,-30,-30,-30,-30,-40,-50],
                [-40,-20,  0,  0,  0,  0,-20,-40],
                [-30,  0, 10, 15, 15, 10,  0,-30],
                [-30,  5, 15, 20, 20, 15,  5,-30],
                [-30,  0, 15, 20, 20, 15,  0,-30],
                [-30,  5, 10, 15, 15, 10,  5,-30],
                [-40,-20,  0,  5,  5,  0,-20,-40],
                [-50,-40,-30,-30,-30,-30,-40,-50]
            ],
            B: [
                [-20,-10,-10,-10,-10,-10,-10,-20],
                [-10,  0,  0,  0,  0,  0,  0,-10],
                [-10,  0,  5, 10, 10,  5,  0,-10],
                [-10,  5,  5, 10, 10,  5,  5,-10],
                [-10,  0, 10, 10, 10, 10,  0,-10],
                [-10, 10, 10, 10, 10, 10, 10,-10],
                [-10,  5,  0,  0,  0,  0,  5,-10],
                [-20,-10,-10,-10,-10,-10,-10,-20]
            ],
            R: [
                [0,  0,  0,  0,  0,  0,  0,  0],
                [5, 10, 10, 10, 10, 10, 10,  5],
                [-5,  0,  0,  0,  0,  0,  0, -5],
                [-5,  0,  0,  0,  0,  0,  0, -5],
                [-5,  0,  0,  0,  0,  0,  0, -5],
                [-5,  0,  0,  0,  0,  0,  0, -5],
                [-5,  0,  0,  0,  0,  0,  0, -5],
                [0,  0,  0,  5,  5,  0,  0,  0]
            ],
            Q: [
                [-20,-10,-10, -5, -5,-10,-10,-20],
                [-10,  0,  0,  0,  0,  0,  0,-10],
                [-10,  0,  5,  5,  5,  5,  0,-10],
                [-5,  0,  5,  5,  5,  5,  0, -5],
                [0,  0,  5,  5,  5,  5,  0, -5],
                [-10,  5,  5,  5,  5,  5,  0,-10],
                [-10,  0,  5,  0,  0,  0,  0,-10],
                [-20,-10,-10, -5, -5,-10,-10,-20]
            ],
            K: [
                [-30,-40,-40,-50,-50,-40,-40,-30],
                [-30,-40,-40,-50,-50,-40,-40,-30],
                [-30,-40,-40,-50,-50,-40,-40,-30],
                [-30,-40,-40,-50,-50,-40,-40,-30],
                [-20,-30,-30,-40,-40,-30,-30,-20],
                [-10,-20,-20,-20,-20,-20,-20,-10],
                [20, 20,  0,  0,  0,  0, 20, 20],
                [20, 30, 10,  0,  0, 10, 30, 20]
            ]
        };

        let board = [];
        let turn = 'w';
        let selectedSquare = null;
        let validMovesForSelected = [];
        let lastMove = null;
        let castlingRights = { wK: true, wQ: true, bK: true, bQ: true };
        let enPassantTarget = null;
        let historyStack = [];
        let moveLog = [];
        let capturedPieces = { w: [], b: [] };
        
        let gameMode = 'ai';
        let aiDifficulty = 3;
        let coachMode = true;
        let hintSquares = null;
        let isFlipped = false;
        let isGameOver = false;
        let aiThinking = false;
        let pendingPromotionMove = null;

        /**
         * Initializes a fresh standard chess board
         */
        function resetGame() {
            board = [
                ['bR', 'bN', 'bB', 'bQ', 'bK', 'bB', 'bN', 'bR'],
                ['bP', 'bP', 'bP', 'bP', 'bP', 'bP', 'bP', 'bP'],
                [null, null, null, null, null, null, null, null],
                [null, null, null, null, null, null, null, null],
                [null, null, null, null, null, null, null, null],
                [null, null, null, null, null, null, null, null],
                ['wP', 'wP', 'wP', 'wP', 'wP', 'wP', 'wP', 'wP'],
                ['wR', 'wN', 'wB', 'wQ', 'wK', 'wB', 'wN', 'wR']
            ];
            turn = 'w';
            selectedSquare = null;
            validMovesForSelected = [];
            lastMove = null;
            castlingRights = { wK: true, wQ: true, bK: true, bQ: true };
            enPassantTarget = null;
            historyStack = [];
            moveLog = [];
            capturedPieces = { w: [], b: [] };
            isGameOver = false;
            aiThinking = false;
            pendingPromotionMove = null;
            hintSquares = null;

            document.getElementById('gameover-modal').classList.add('hidden');
            document.getElementById('promotion-modal').classList.add('hidden');
            resetCoachFeedback();
            updateUI();
        }

        /**
         * Deep clone board helper
         */
        function cloneBoard(b) {
            return b.map(row => [...row]);
        }

        /**
         * Check coordinates within 8x8 bounds
         */
        function inBounds(r, c) {
            return r >= 0 && r < 8 && c >= 0 && c < 8;
        }

        /**
         * Generate pseudo-legal moves for a piece at (r, c)
         */
        function getPseudoMoves(b, r, c, cr, ep) {
            const piece = b[r][c];
            if (!piece) return [];
            const color = piece[0];
            const type = piece[1];
            const enemy = color === 'w' ? 'b' : 'w';
            const moves = [];

            if (type === 'P') {
                const dir = color === 'w' ? -1 : 1;
                const startRow = color === 'w' ? 6 : 1;
                const promoRow = color === 'w' ? 0 : 7;

                // Forward 1
                if (inBounds(r + dir, c) && !b[r + dir][c]) {
                    moves.push({ fromR: r, fromC: c, toR: r + dir, toC: c, isPromotion: (r + dir) === promoRow });
                    // Forward 2 from starting rank
                    if (r === startRow && !b[r + 2 * dir][c]) {
                        moves.push({ fromR: r, fromC: c, toR: r + 2 * dir, toC: c, isDoublePawn: true });
                    }
                }

                // Captures & En Passant
                for (const dc of [-1, 1]) {
                    const nr = r + dir;
                    const nc = c + dc;
                    if (inBounds(nr, nc)) {
                        if (b[nr][nc] && b[nr][nc][0] === enemy) {
                            moves.push({ fromR: r, fromC: c, toR: nr, toC: nc, isPromotion: nr === promoRow });
                        } else if (ep && ep.r === nr && ep.c === nc) {
                            moves.push({ fromR: r, fromC: c, toR: nr, toC: nc, isEnPassant: true });
                        }
                    }
                }
            } else if (type === 'N') {
                const jumps = [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
                for (const [dr, dc] of jumps) {
                    const nr = r + dr, nc = c + dc;
                    if (inBounds(nr, nc) && (!b[nr][nc] || b[nr][nc][0] === enemy)) {
                        moves.push({ fromR: r, fromC: c, toR: nr, toC: nc });
                    }
                }
            } else if (type === 'B' || type === 'R' || type === 'Q') {
                const dirs = [];
                if (type === 'B' || type === 'Q') dirs.push([-1,-1],[-1,1],[1,-1],[1,1]);
                if (type === 'R' || type === 'Q') dirs.push([-1,0],[1,0],[0,-1],[0,1]);

                for (const [dr, dc] of dirs) {
                    let nr = r + dr, nc = c + dc;
                    while (inBounds(nr, nc)) {
                        if (!b[nr][nc]) {
                            moves.push({ fromR: r, fromC: c, toR: nr, toC: nc });
                        } else {
                            if (b[nr][nc][0] === enemy) {
                                moves.push({ fromR: r, fromC: c, toR: nr, toC: nc });
                            }
                            break;
                        }
                        nr += dr;
                        nc += dc;
                    }
                }
            } else if (type === 'K') {
                for (let dr = -1; dr <= 1; dr++) {
                    for (let dc = -1; dc <= 1; dc++) {
                        if (dr === 0 && dc === 0) continue;
                        const nr = r + dr, nc = c + dc;
                        if (inBounds(nr, nc) && (!b[nr][nc] || b[nr][nc][0] === enemy)) {
                            moves.push({ fromR: r, fromC: c, toR: nr, toC: nc });
                        }
                    }
                }

                // Castling
                const homeRow = color === 'w' ? 7 : 0;
                if (r === homeRow && c === 4 && !isSquareAttacked(b, homeRow, 4, enemy)) {
                    // Kingside
                    if ((color === 'w' ? cr.wK : cr.bK) &&
                        !b[homeRow][5] && !b[homeRow][6] &&
                        b[homeRow][7] === `${color}R` &&
                        !isSquareAttacked(b, homeRow, 5, enemy) &&
                        !isSquareAttacked(b, homeRow, 6, enemy)) {
                        moves.push({ fromR: homeRow, fromC: 4, toR: homeRow, toC: 6, isCastle: 'K' });
                    }
                    // Queenside
                    if ((color === 'w' ? cr.wQ : cr.bQ) &&
                        !b[homeRow][3] && !b[homeRow][2] && !b[homeRow][1] &&
                        b[homeRow][0] === `${color}R` &&
                        !isSquareAttacked(b, homeRow, 3, enemy) &&
                        !isSquareAttacked(b, homeRow, 2, enemy)) {
                        moves.push({ fromR: homeRow, fromC: 4, toR: homeRow, toC: 2, isCastle: 'Q' });
                    }
                }
            }

            return moves;
        }

        /**
         * Check if a square (r, c) is attacked by `attackerColor`
         */
        function isSquareAttacked(b, r, c, attackerColor) {
            // Pawn attacks
            const pawnDir = attackerColor === 'w' ? 1 : -1;
            for (const dc of [-1, 1]) {
                const pr = r + pawnDir, pc = c + dc;
                if (inBounds(pr, pc) && b[pr][pc] === `${attackerColor}P`) return true;
            }

            // Knight attacks
            const jumps = [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
            for (const [dr, dc] of jumps) {
                const nr = r + dr, nc = c + dc;
                if (inBounds(nr, nc) && b[nr][nc] === `${attackerColor}N`) return true;
            }

            // King attacks
            for (let dr = -1; dr <= 1; dr++) {
                for (let dc = -1; dc <= 1; dc++) {
                    if (dr === 0 && dc === 0) continue;
                    const nr = r + dr, nc = c + dc;
                    if (inBounds(nr, nc) && b[nr][nc] === `${attackerColor}K`) return true;
                }
            }

            // Orthogonal (Rook / Queen)
            const ortho = [[-1,0],[1,0],[0,-1],[0,1]];
            for (const [dr, dc] of ortho) {
                let nr = r + dr, nc = c + dc;
                while (inBounds(nr, nc)) {
                    const p = b[nr][nc];
                    if (p) {
                        if (p === `${attackerColor}R` || p === `${attackerColor}Q`) return true;
                        break;
                    }
                    nr += dr;
                    nc += dc;
                }
            }

            // Diagonal (Bishop / Queen)
            const diag = [[-1,-1],[-1,1],[1,-1],[1,1]];
            for (const [dr, dc] of diag) {
                let nr = r + dr, nc = c + dc;
                while (inBounds(nr, nc)) {
                    const p = b[nr][nc];
                    if (p) {
                        if (p === `${attackerColor}B` || p === `${attackerColor}Q`) return true;
                        break;
                    }
                    nr += dr;
                    nc += dc;
                }
            }

            return false;
        }

        /**
         * Locate King coordinates for a given color
         */
        function findKing(b, color) {
            for (let r = 0; r < 8; r++) {
                for (let c = 0; c < 8; c++) {
                    if (b[r][c] === `${color}K`) return { r, c };
                }
            }
            return null;
        }

        /**
         * Returns true if `color`'s King is currently in check
         */
        function isInCheck(b, color) {
            const king = findKing(b, color);
            if (!king) return false;
            const enemy = color === 'w' ? 'b' : 'w';
            return isSquareAttacked(b, king.r, king.c, enemy);
        }

        /**
         * Simulate a move on a cloned board & return updated state
         */
        function simulateMove(b, move, cr, ep) {
            const nb = cloneBoard(b);
            const ncr = { ...cr };
            let nep = null;

            const piece = nb[move.fromR][move.fromC];
            const color = piece[0];
            const type = piece[1];

            nb[move.toR][move.toC] = move.promoteTo ? `${color}${move.promoteTo}` : piece;
            nb[move.fromR][move.fromC] = null;

            // En Passant capture
            if (move.isEnPassant) {
                nb[move.fromR][move.toC] = null;
            }

            // Double pawn push sets En Passant square
            if (move.isDoublePawn) {
                nep = { r: (move.fromR + move.toR) / 2, c: move.fromC };
            }

            // Castling rook movement
            if (move.isCastle === 'K') {
                nb[move.fromR][5] = `${color}R`;
                nb[move.fromR][7] = null;
            } else if (move.isCastle === 'Q') {
                nb[move.fromR][3] = `${color}R`;
                nb[move.fromR][0] = null;
            }

            // Update castling rights
            if (type === 'K') {
                if (color === 'w') { ncr.wK = false; ncr.wQ = false; }
                else { ncr.bK = false; ncr.bQ = false; }
            }
            if (move.fromR === 7 && move.fromC === 0) ncr.wQ = false;
            if (move.fromR === 7 && move.fromC === 7) ncr.wK = false;
            if (move.fromR === 0 && move.fromC === 0) ncr.bQ = false;
            if (move.fromR === 0 && move.fromC === 7) ncr.bK = false;
            if (move.toR === 7 && move.toC === 0) ncr.wQ = false;
            if (move.toR === 7 && move.toC === 7) ncr.wK = false;
            if (move.toR === 0 && move.toC === 0) ncr.bQ = false;
            if (move.toR === 0 && move.toC === 7) ncr.bK = false;

            return { board: nb, castlingRights: ncr, enPassantTarget: nep };
        }

        /**
         * Get strictly legal moves for a piece at (r, c)
         */
        function getLegalMovesForSquare(b, r, c, cr, ep) {
            const piece = b[r][c];
            if (!piece) return [];
            const color = piece[0];
            const pseudo = getPseudoMoves(b, r, c, cr, ep);
            const legal = [];

            for (const m of pseudo) {
                if (m.isPromotion && !m.promoteTo) {
                    const sim = simulateMove(b, { ...m, promoteTo: 'Q' }, cr, ep);
                    if (!isInCheck(sim.board, color)) {
                        legal.push(m);
                    }
                } else {
                    const sim = simulateMove(b, m, cr, ep);
                    if (!isInCheck(sim.board, color)) {
                        legal.push(m);
                    }
                }
            }
            return legal;
        }

        /**
         * Get all legal moves for `color` (expands promotions for AI)
         */
        function getAllLegalMoves(b, color, cr, ep) {
            const allMoves = [];
            for (let r = 0; r < 8; r++) {
                for (let c = 0; c < 8; c++) {
                    if (b[r][c] && b[r][c][0] === color) {
                        const sqMoves = getLegalMovesForSquare(b, r, c, cr, ep);
                        for (const m of sqMoves) {
                            if (m.isPromotion) {
                                for (const promo of ['Q', 'R', 'B', 'N']) {
                                    allMoves.push({ ...m, promoteTo: promo });
                                }
                            } else {
                                allMoves.push(m);
                            }
                        }
                    }
                }
            }
            return allMoves;
        }

        /**
         * Convert board coordinate to algebraic square (e.g., 7,4 -> "e1")
         */
        function toAlgebraic(r, c) {
            const files = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'];
            return `${files[c]}${8 - r}`;
        }

        /**
         * Build standard-style algebraic notation for Move History
         */
        function buildMoveNotation(prevBoard, move, nextBoard, nextTurn, nextCR, nextEP) {
            if (move.isCastle === 'K') return 'O-O';
            if (move.isCastle === 'Q') return 'O-O-O';

            const piece = prevBoard[move.fromR][move.fromC];
            const type = piece[1];
            const isCapture = Boolean(prevBoard[move.toR][move.toC]) || move.isEnPassant;
            const dest = toAlgebraic(move.toR, move.toC);

            let notation = '';
            if (type === 'P') {
                if (isCapture) notation += `${toAlgebraic(move.fromR, move.fromC)[0]}x`;
                notation += dest;
                if (move.promoteTo) notation += `=${move.promoteTo}`;
            } else {
                notation += type;
                if (isCapture) notation += 'x';
                notation += dest;
            }

            const enemyInCheck = isInCheck(nextBoard, nextTurn);
            const enemyMoves = getAllLegalMoves(nextBoard, nextTurn, nextCR, nextEP);
            if (enemyInCheck && enemyMoves.length === 0) notation += '#';
            else if (enemyInCheck) notation += '+';

            return notation;
        }

        /**
         * Execute a confirmed move on the main game board
         */
        function executeMove(move) {
            hintSquares = null;

            // Evaluate player's move for Coach Mode before applying
            let coachEvalData = null;
            if (coachMode && (gameMode === 'pvp' || turn === 'w')) {
                coachEvalData = evaluatePlayerMoveForCoach(board, move, turn, castlingRights, enPassantTarget);
            }

            // Save snapshot for Undo
            historyStack.push({
                board: cloneBoard(board),
                turn,
                castlingRights: { ...castlingRights },
                enPassantTarget: enPassantTarget ? { ...enPassantTarget } : null,
                lastMove: lastMove ? { ...lastMove } : null,
                capturedPieces: { w: [...capturedPieces.w], b: [...capturedPieces.b] },
                moveLog: [...moveLog]
            });

            const targetPiece = board[move.toR][move.toC];
            const isCapture = Boolean(targetPiece) || move.isEnPassant;

            // Track captured pieces
            if (targetPiece) {
                capturedPieces[turn].push(targetPiece);
            } else if (move.isEnPassant) {
                capturedPieces[turn].push(board[move.fromR][move.toC]);
            }

            const nextTurn = turn === 'w' ? 'b' : 'w';
            const sim = simulateMove(board, move, castlingRights, enPassantTarget);
            const notation = buildMoveNotation(board, move, sim.board, nextTurn, sim.castlingRights, sim.enPassantTarget);

            board = sim.board;
            castlingRights = sim.castlingRights;
            enPassantTarget = sim.enPassantTarget;
            lastMove = { fromR: move.fromR, fromC: move.fromC, toR: move.toR, toC: move.toC };
            moveLog.push({ turn, notation, badge: coachEvalData ? coachEvalData.tag : null });

            if (coachEvalData) {
                renderCoachFeedback(coachEvalData, notation);
            }

            turn = nextTurn;
            selectedSquare = null;
            validMovesForSelected = [];

            // Check End of Game Conditions
            const legalNextMoves = getAllLegalMoves(board, turn, castlingRights, enPassantTarget);
            const inCheckNow = isInCheck(board, turn);

            if (legalNextMoves.length === 0) {
                isGameOver = true;
                playSound('gameover');
                updateUI();
                showGameOver(inCheckNow ? 'checkmate' : 'stalemate');
                return;
            }

            // Play appropriate sound
            if (inCheckNow) playSound('check');
            else if (move.isCastle) playSound('castle');
            else if (isCapture) playSound('capture');
            else playSound('move');

            updateUI();

            // Trigger AI if applicable
            if (!isGameOver && gameMode === 'ai' && turn === 'b') {
                aiThinking = true;
                updateStatusBanner();
                setTimeout(makeAIMove, 320);
            }
        }

        /**
         * ============================================================================
         * AI OPPONENT (Minimax with Alpha-Beta Pruning, Quiescence & Piece-Square Tables)
         * ============================================================================
         */
        function evaluateBoard(b, includeMobility = false) {
            let score = 0;
            let whitePieces = 0, blackPieces = 0;

            for (let r = 0; r < 8; r++) {
                for (let c = 0; c < 8; c++) {
                    const p = b[r][c];
                    if (!p) continue;
                    const color = p[0];
                    const type = p[1];
                    const material = PIECE_VALUES[type];
                    const pstRow = color === 'w' ? r : 7 - r;
                    const positional = PST[type][pstRow][c];

                    if (color === 'w') {
                        score += (material + positional);
                        if (type !== 'P' && type !== 'K') whitePieces++;
                    } else {
                        score -= (material + positional);
                        if (type !== 'P' && type !== 'K') blackPieces++;
                    }
                }
            }

            // Enhanced positional evaluation for Super Grandmaster mode
            if (includeMobility) {
                const centerSquares = [[3,3],[3,4],[4,3],[4,4]];
                for (const [r, c] of centerSquares) {
                    if (b[r][c]) {
                        score += b[r][c][0] === 'w' ? 18 : -18;
                    }
                }
                // Bishop pair bonus
                let wBishops = 0, bBishops = 0;
                for (let r = 0; r < 8; r++) {
                    for (let c = 0; c < 8; c++) {
                        if (b[r][c] === 'wB') wBishops++;
                        else if (b[r][c] === 'bB') bBishops++;
                    }
                }
                if (wBishops >= 2) score += 35;
                if (bBishops >= 2) score -= 35;
            }

            return score;
        }

        function quiescenceSearch(b, alpha, beta, isMaximizing, cr, ep, qDepth = 0) {
            const standPat = evaluateBoard(b, true);
            if (qDepth >= 3) return standPat;

            if (isMaximizing) {
                if (standPat >= beta) return beta;
                if (alpha < standPat) alpha = standPat;

                const moves = getAllLegalMoves(b, 'w', cr, ep).filter(m => b[m.toR][m.toC] || m.isEnPassant || m.isPromotion);
                moves.sort((a, m2) => (PIECE_VALUES[b[m2.toR][m2.toC]?.[1]] || 0) - (PIECE_VALUES[b[a.toR][a.toC]?.[1]] || 0));

                for (const m of moves) {
                    const sim = simulateMove(b, m, cr, ep);
                    const score = quiescenceSearch(sim.board, alpha, beta, false, sim.castlingRights, sim.enPassantTarget, qDepth + 1);
                    if (score >= beta) return beta;
                    if (score > alpha) alpha = score;
                }
                return alpha;
            } else {
                if (standPat <= alpha) return alpha;
                if (beta > standPat) beta = standPat;

                const moves = getAllLegalMoves(b, 'b', cr, ep).filter(m => b[m.toR][m.toC] || m.isEnPassant || m.isPromotion);
                moves.sort((a, m2) => (PIECE_VALUES[b[m2.toR][m2.toC]?.[1]] || 0) - (PIECE_VALUES[b[a.toR][a.toC]?.[1]] || 0));

                for (const m of moves) {
                    const sim = simulateMove(b, m, cr, ep);
                    const score = quiescenceSearch(sim.board, alpha, beta, true, sim.castlingRights, sim.enPassantTarget, qDepth + 1);
                    if (score <= alpha) return alpha;
                    if (score < beta) beta = score;
                }
                return beta;
            }
        }

        function minimax(b, depth, alpha, beta, isMaximizing, cr, ep, useQuiescence = false) {
            const color = isMaximizing ? 'w' : 'b';
            const moves = getAllLegalMoves(b, color, cr, ep);

            if (moves.length === 0) {
                if (isInCheck(b, color)) {
                    return isMaximizing ? -99999 - depth : 99999 + depth;
                }
                return 0; // Stalemate
            }

            if (depth === 0) {
                return useQuiescence ? quiescenceSearch(b, alpha, beta, isMaximizing, cr, ep) : evaluateBoard(b);
            }

            // MVV-LVA Move ordering: high-value captures & promotions first for rapid alpha-beta pruning
            moves.sort((a, m2) => {
                const scoreA = (b[a.toR][a.toC] ? PIECE_VALUES[b[a.toR][a.toC][1]] * 10 - PIECE_VALUES[b[a.fromR][a.fromC][1]] : 0) + (a.isPromotion ? 800 : 0);
                const scoreB = (b[m2.toR][m2.toC] ? PIECE_VALUES[b[m2.toR][m2.toC][1]] * 10 - PIECE_VALUES[b[m2.fromR][m2.fromC][1]] : 0) + (m2.isPromotion ? 800 : 0);
                return scoreB - scoreA;
            });

            if (isMaximizing) {
                let maxEval = -Infinity;
                for (const m of moves) {
                    const sim = simulateMove(b, m, cr, ep);
                    const ev = minimax(sim.board, depth - 1, alpha, beta, false, sim.castlingRights, sim.enPassantTarget, useQuiescence);
                    maxEval = Math.max(maxEval, ev);
                    alpha = Math.max(alpha, ev);
                    if (beta <= alpha) break;
                }
                return maxEval;
            } else {
                let minEval = Infinity;
                for (const m of moves) {
                    const sim = simulateMove(b, m, cr, ep);
                    const ev = minimax(sim.board, depth - 1, alpha, beta, true, sim.castlingRights, sim.enPassantTarget, useQuiescence);
                    minEval = Math.min(minEval, ev);
                    beta = Math.min(beta, ev);
                    if (beta <= alpha) break;
                }
                return minEval;
            }
        }

        function makeAIMove() {
            if (isGameOver) {
                aiThinking = false;
                return;
            }

            const moves = getAllLegalMoves(board, 'b', castlingRights, enPassantTarget);
            if (moves.length === 0) {
                aiThinking = false;
                return;
            }

            let chosenMove = null;

            if (aiDifficulty === 0) {
                // Easy (~250): Beginner play - mostly random moves, occasionally misses captures or retreats
                if (Math.random() < 0.85) {
                    chosenMove = moves[Math.floor(Math.random() * moves.length)];
                } else {
                    let worstOrRandom = moves[Math.floor(Math.random() * moves.length)];
                    chosenMove = worstOrRandom;
                }
            } else if (aiDifficulty === 1) {
                // Novice (~600): Mostly random with occasional captures
                if (Math.random() < 0.65) {
                    chosenMove = moves[Math.floor(Math.random() * moves.length)];
                } else {
                    let bestScore = Infinity;
                    for (const m of moves) {
                        const sim = simulateMove(board, m, castlingRights, enPassantTarget);
                        const score = evaluateBoard(sim.board) + (Math.random() * 120 - 60);
                        if (score < bestScore) {
                            bestScore = score;
                            chosenMove = m;
                        }
                    }
                }
            } else if (aiDifficulty === 2) {
                // Casual (~900): Depth 1 greedy with noticeable evaluation noise
                let bestScore = Infinity;
                for (const m of moves) {
                    const sim = simulateMove(board, m, castlingRights, enPassantTarget);
                    const score = evaluateBoard(sim.board) + (Math.random() * 65 - 32.5);
                    if (score < bestScore) {
                        bestScore = score;
                        chosenMove = m;
                    }
                }
            } else if (aiDifficulty === 3) {
                // Club (~1200): Depth 2 tactical search with slight variety
                let bestScore = Infinity;
                let scoredMoves = [];
                moves.sort((a, m2) => (board[m2.toR][m2.toC] ? 1 : 0) - (board[a.toR][a.toC] ? 1 : 0));

                for (const m of moves) {
                    const sim = simulateMove(board, m, castlingRights, enPassantTarget);
                    const score = minimax(sim.board, 1, -Infinity, Infinity, true, sim.castlingRights, sim.enPassantTarget, false);
                    scoredMoves.push({ move: m, score });
                    if (score < bestScore) bestScore = score;
                }
                const candidates = scoredMoves.filter(item => item.score <= bestScore + 25);
                chosenMove = candidates[Math.floor(Math.random() * candidates.length)].move;
            } else if (aiDifficulty === 6) {
                // Super Grandmaster (~3000): Deep search (Depth 4) + Quiescence Capture Horizon + Positional Evaluation
                let bestScore = Infinity;
                let bestMoves = [];
                let alpha = -Infinity;
                const beta = Infinity;

                moves.sort((a, m2) => {
                    const scoreA = (board[a.toR][a.toC] ? PIECE_VALUES[board[a.toR][a.toC][1]] * 10 : 0) + (a.isPromotion ? 800 : 0);
                    const scoreB = (board[m2.toR][m2.toC] ? PIECE_VALUES[board[m2.toR][m2.toC][1]] * 10 : 0) + (m2.isPromotion ? 800 : 0);
                    return scoreB - scoreA;
                });

                for (const m of moves) {
                    const sim = simulateMove(board, m, castlingRights, enPassantTarget);
                    const score = minimax(sim.board, 3, alpha, beta, true, sim.castlingRights, sim.enPassantTarget, true);
                    if (score < bestScore) {
                        bestScore = score;
                        bestMoves = [m];
                    } else if (score === bestScore) {
                        bestMoves.push(m);
                    }
                }
                chosenMove = bestMoves[Math.floor(Math.random() * bestMoves.length)];
            } else {
                // Tactical (4 -> Depth 3) or Grandmaster (5 -> Depth 4)
                const searchDepth = aiDifficulty === 4 ? 3 : 4;
                let bestScore = Infinity;
                let bestMoves = [];

                moves.sort((a, m2) => (board[m2.toR][m2.toC] ? 1 : 0) - (board[a.toR][a.toC] ? 1 : 0));

                for (const m of moves) {
                    const sim = simulateMove(board, m, castlingRights, enPassantTarget);
                    const score = minimax(sim.board, searchDepth - 1, -Infinity, Infinity, true, sim.castlingRights, sim.enPassantTarget, false);
                    if (score < bestScore) {
                        bestScore = score;
                        bestMoves = [m];
                    } else if (score === bestScore) {
                        bestMoves.push(m);
                    }
                }
                chosenMove = bestMoves[Math.floor(Math.random() * bestMoves.length)];
            }

            aiThinking = false;
            if (chosenMove) {
                executeMove(chosenMove);
            }
        }

        /**
         * ============================================================================
         * COACH MODE ANALYSIS & HINTS
         * ============================================================================
         */
        function toggleCoachMode() {
            coachMode = !coachMode;
            const btn = document.getElementById('coach-toggle');
            const panel = document.getElementById('coach-panel');

            if (coachMode) {
                btn.textContent = 'ON';
                btn.className = 'px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40 transition';
                panel.classList.remove('hidden');
            } else {
                btn.textContent = 'OFF';
                btn.className = 'px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-slate-800 text-slate-400 border border-slate-700 transition';
                panel.classList.add('hidden');
                hintSquares = null;
                renderBoard();
            }
        }

        function resetCoachFeedback() {
            const badge = document.getElementById('coach-badge');
            const msg = document.getElementById('coach-message');
            if (!badge || !msg) return;
            badge.className = 'px-2 py-0.5 rounded text-[10px] font-bold uppercase tracking-wider bg-slate-800 text-slate-300';
            badge.textContent = 'Ready';
            msg.textContent = "Make your opening move! I'll analyze every play and highlight tactical improvements.";
        }

        function findBestMoveForColor(b, color, cr, ep, depth = 2) {
            const moves = getAllLegalMoves(b, color, cr, ep);
            if (moves.length === 0) return null;

            const isMax = color === 'w';
            let bestScore = isMax ? -Infinity : Infinity;
            let bestMove = moves[0];

            moves.sort((a, m2) => (b[m2.toR][m2.toC] ? 1 : 0) - (b[a.toR][a.toC] ? 1 : 0));

            for (const m of moves) {
                const sim = simulateMove(b, m, cr, ep);
                const score = minimax(sim.board, depth - 1, -Infinity, Infinity, !isMax, sim.castlingRights, sim.enPassantTarget);
                if ((isMax && score > bestScore) || (!isMax && score < bestScore)) {
                    bestScore = score;
                    bestMove = m;
                }
            }
            return { move: bestMove, score: bestScore };
        }

        function evaluatePlayerMoveForCoach(b, playedMove, color, cr, ep) {
            const isMax = color === 'w';
            const bestResult = findBestMoveForColor(b, color, cr, ep, 2);
            if (!bestResult) return null;

            const playedSim = simulateMove(b, playedMove, cr, ep);
            const playedScore = minimax(playedSim.board, 1, -Infinity, Infinity, !isMax, playedSim.castlingRights, playedSim.enPassantTarget);

            // Centipawn loss from the moving player's perspective
            const cpLoss = isMax ? (bestResult.score - playedScore) : (playedScore - bestResult.score);
            const bestSim = simulateMove(b, bestResult.move, cr, ep);
            const bestNotation = buildMoveNotation(b, bestResult.move, bestSim.board, isMax ? 'b' : 'w', bestSim.castlingRights, bestSim.enPassantTarget);

            const isSameMove = playedMove.fromR === bestResult.move.fromR &&
                               playedMove.fromC === bestResult.move.fromC &&
                               playedMove.toR === bestResult.move.toR &&
                               playedMove.toC === bestResult.move.toC;

            if (isSameMove || cpLoss <= 15) {
                return {
                    tag: '★',
                    label: 'Best Move',
                    badgeClass: 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/40',
                    advice: playedMove.isCastle
                        ? 'Great king safety! Castling connects your rooks and shelters your king.'
                        : 'Spot on! That was the strongest continuation in this position.'
                };
            } else if (cpLoss <= 55) {
                return {
                    tag: '✓',
                    label: 'Good Move',
                    badgeClass: 'bg-sky-500/20 text-sky-300 border border-sky-500/40',
                    advice: `Solid play, though ${bestNotation} kept slightly more pressure on the board.`
                };
            } else if (cpLoss <= 140) {
                return {
                    tag: '?!',
                    label: 'Inaccuracy',
                    badgeClass: 'bg-amber-500/20 text-amber-300 border border-amber-500/40',
                    advice: `Gives up a bit of initiative. Playing ${bestNotation} would have been stronger.`
                };
            } else if (cpLoss <= 300) {
                return {
                    tag: '?',
                    label: 'Mistake',
                    badgeClass: 'bg-orange-500/20 text-orange-300 border border-orange-500/40',
                    advice: `Watch out—this loses ground. ${bestNotation} was a much safer and more active choice.`
                };
            } else {
                return {
                    tag: '??',
                    label: 'Blunder',
                    badgeClass: 'bg-rose-500/20 text-rose-300 border border-rose-500/40',
                    advice: `Critical oversight! This allows your opponent a major tactical gain. ${bestNotation} was needed.`
                };
            }
        }

        function renderCoachFeedback(evalData, playedNotation) {
            const badge = document.getElementById('coach-badge');
            const msg = document.getElementById('coach-message');
            if (!badge || !msg) return;

            badge.className = `px-2 py-0.5 rounded text-[10px] font-bold uppercase tracking-wider ${evalData.badgeClass}`;
            badge.textContent = `${evalData.tag} ${evalData.label} (${playedNotation})`;
            msg.textContent = evalData.advice;
        }

        function showCoachHint() {
            if (isGameOver || aiThinking || !coachMode) return;
            if (gameMode === 'ai' && turn === 'b') return;

            const best = findBestMoveForColor(board, turn, castlingRights, enPassantTarget, 2);
            if (!best) return;

            const sim = simulateMove(board, best.move, castlingRights, enPassantTarget);
            const notation = buildMoveNotation(board, best.move, sim.board, turn === 'w' ? 'b' : 'w', sim.castlingRights, sim.enPassantTarget);

            hintSquares = {
                fromR: best.move.fromR,
                fromC: best.move.fromC,
                toR: best.move.toR,
                toC: best.move.toC
            };

            const badge = document.getElementById('coach-badge');
            const msg = document.getElementById('coach-message');
            badge.className = 'px-2 py-0.5 rounded text-[10px] font-bold uppercase tracking-wider bg-indigo-500/25 text-indigo-300 border border-indigo-500/40';
            badge.textContent = 'Coach Hint';
            msg.textContent = `Consider playing ${notation} (${toAlgebraic(best.move.fromR, best.move.fromC)} → ${toAlgebraic(best.move.toR, best.move.toC)}). Highlighted on the board!`;

            renderBoard();
        }

        /**
         * ============================================================================
         * UI RENDERING & INTERACTION HANDLERS
         * ============================================================================
         */
        function createPieceElement(pieceCode, extraClass = '') {
            const colorClass = pieceCode[0] === 'w' ? 'white' : 'black';
            const styleCfg = PIECE_STYLES[currentPieceStyle];

            if (styleCfg.type === 'unicode') {
                const span = document.createElement('span');
                span.className = `piece piece-style-${currentPieceStyle} ${colorClass} ${extraClass}`.trim();
                span.textContent = PIECE_UNICODE[pieceCode];
                return span;
            } else {
                const icon = document.createElement('i');
                icon.className = `fa-solid ${PIECE_ICONS[pieceCode]} piece piece-style-${currentPieceStyle} ${colorClass} ${extraClass}`.trim();
                return icon;
            }
        }

        function initThemeSelectors() {
            const container = document.getElementById('board-theme-options');
            container.innerHTML = '';
            Object.entries(BOARD_THEMES).forEach(([key, theme]) => {
                const btn = document.createElement('button');
                btn.id = `btheme-${key}`;
                btn.title = theme.name;
                btn.onclick = () => setBoardTheme(key);
                btn.className = `theme-swatch h-7 rounded-lg overflow-hidden grid grid-cols-2 border border-slate-600/80 cursor-pointer ${key === currentBoardTheme ? 'active' : ''}`;
                btn.innerHTML = `
                    <span style="background-color: ${theme.light};"></span>
                    <span style="background-color: ${theme.dark};"></span>
                `;
                container.appendChild(btn);
            });
        }

        function setBoardTheme(themeKey) {
            const theme = BOARD_THEMES[themeKey];
            if (!theme) return;
            currentBoardTheme = themeKey;

            const root = document.documentElement;
            root.style.setProperty('--board-light', theme.light);
            root.style.setProperty('--board-dark', theme.dark);
            root.style.setProperty('--board-border-inner', theme.borderIn);
            root.style.setProperty('--board-border-outer', theme.borderOut);

            document.getElementById('board-theme-label').textContent = theme.name;
            Object.keys(BOARD_THEMES).forEach(k => {
                const el = document.getElementById(`btheme-${k}`);
                if (el) el.classList.toggle('active', k === themeKey);
            });
        }

        function setPieceStyle(styleKey) {
            if (!PIECE_STYLES[styleKey]) return;
            currentPieceStyle = styleKey;
            document.getElementById('piece-style-label').textContent = PIECE_STYLES[styleKey].name;

            Object.keys(PIECE_STYLES).forEach(k => {
                const btn = document.getElementById(`pstyle-${k}`);
                if (!btn) return;
                if (k === styleKey) {
                    btn.classList.add('game-btn-primary', 'text-white');
                    btn.classList.remove('text-slate-300');
                } else {
                    btn.classList.remove('game-btn-primary', 'text-white');
                    btn.classList.add('text-slate-300');
                }
            });

            renderBoard();
        }

        function renderBoard() {
            const grid = document.getElementById('chessboard');
            grid.innerHTML = '';

            const inCheckColor = isInCheck(board, turn) ? turn : null;
            const kingPos = inCheckColor ? findKing(board, inCheckColor) : null;
            const files = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'];

            for (let rowIdx = 0; rowIdx < 8; rowIdx++) {
                for (let colIdx = 0; colIdx < 8; colIdx++) {
                    const r = isFlipped ? 7 - rowIdx : rowIdx;
                    const c = isFlipped ? 7 - colIdx : colIdx;

                    const sq = document.createElement('div');
                    const isLight = (r + c) % 2 === 0;
                    sq.className = `square ${isLight ? 'light' : 'dark'}`;
                    sq.dataset.r = r;
                    sq.dataset.c = c;

                    if (selectedSquare && selectedSquare.r === r && selectedSquare.c === c) {
                        sq.classList.add('selected');
                    }

                    if (lastMove && ((lastMove.fromR === r && lastMove.fromC === c) || (lastMove.toR === r && lastMove.toC === c))) {
                        sq.classList.add('last-move');
                    }

                    if (hintSquares && ((hintSquares.fromR === r && hintSquares.fromC === c) || (hintSquares.toR === r && hintSquares.toC === c))) {
                        sq.style.boxShadow = 'inset 0 0 0 3px #34d399';
                    }

                    if (kingPos && kingPos.r === r && kingPos.c === c) {
                        sq.classList.add('in-check');
                    }

                    // Rank & File labels along outer edges
                    if (colIdx === 0) {
                        const rankLabel = document.createElement('span');
                        rankLabel.className = 'coord-rank';
                        rankLabel.textContent = 8 - r;
                        sq.appendChild(rankLabel);
                    }
                    if (rowIdx === 7) {
                        const fileLabel = document.createElement('span');
                        fileLabel.className = 'coord-file';
                        fileLabel.textContent = files[c];
                        sq.appendChild(fileLabel);
                    }

                    // Render Piece
                    const piece = board[r][c];
                    if (piece) {
                        sq.appendChild(createPieceElement(piece));
                    }

                    // Legal Move Indicator
                    const matchingMove = validMovesForSelected.find(m => m.toR === r && m.toC === c);
                    if (matchingMove) {
                        const indicator = document.createElement('div');
                        const isCap = Boolean(piece) || matchingMove.isEnPassant;
                        indicator.className = isCap ? 'valid-capture' : 'valid-dot';
                        sq.appendChild(indicator);
                    }

                    sq.addEventListener('click', () => handleSquareClick(r, c));
                    grid.appendChild(sq);
                }
            }
        }

        function handleSquareClick(r, c) {
            if (isGameOver || aiThinking || pendingPromotionMove) return;
            if (gameMode === 'ai' && turn === 'b') return;

            // Check if clicked square is a valid destination for currently selected piece
            const chosenMove = validMovesForSelected.find(m => m.toR === r && m.toC === c);
            if (chosenMove) {
                if (chosenMove.isPromotion) {
                    openPromotionModal(chosenMove);
                } else {
                    executeMove(chosenMove);
                }
                return;
            }

            // Select own piece
            const clickedPiece = board[r][c];
            if (clickedPiece && clickedPiece[0] === turn) {
                if (selectedSquare && selectedSquare.r === r && selectedSquare.c === c) {
                    selectedSquare = null;
                    validMovesForSelected = [];
                } else {
                    selectedSquare = { r, c };
                    validMovesForSelected = getLegalMovesForSquare(board, r, c, castlingRights, enPassantTarget);
                }
                renderBoard();
            } else {
                selectedSquare = null;
                validMovesForSelected = [];
                renderBoard();
            }
        }

        function openPromotionModal(baseMove) {
            pendingPromotionMove = baseMove;
            const modal = document.getElementById('promotion-modal');
            const optionsDiv = document.getElementById('promotion-options');
            optionsDiv.innerHTML = '';

            const choices = ['Q', 'R', 'B', 'N'];
            for (const type of choices) {
                const btn = document.createElement('button');
                btn.className = 'w-14 h-14 rounded-xl game-btn flex items-center justify-center hover:border-sky-400';
                btn.appendChild(createPieceElement(`${turn}${type}`, '!text-3xl'));
                btn.onclick = () => {
                    const finalMove = { ...pendingPromotionMove, promoteTo: type };
                    pendingPromotionMove = null;
                    modal.classList.add('hidden');
                    executeMove(finalMove);
                };
                optionsDiv.appendChild(btn);
            }

            modal.classList.remove('hidden');
        }

        function updateStatusBanner() {
            const indicator = document.getElementById('turn-indicator');
            const text = document.getElementById('status-text');

            if (isGameOver) return;

            if (aiThinking) {
                indicator.className = 'w-3.5 h-3.5 rounded-full bg-sky-400 animate-ping';
                text.textContent = 'AI is thinking...';
                return;
            }

            const inCheckNow = isInCheck(board, turn);
            if (turn === 'w') {
                indicator.className = 'w-3.5 h-3.5 rounded-full bg-white shadow-[0_0_8px_#fff]';
                text.textContent = inCheckNow ? 'White is in Check!' : "White's Turn";
            } else {
                indicator.className = 'w-3.5 h-3.5 rounded-full bg-slate-950 border border-slate-400';
                text.textContent = inCheckNow ? 'Black is in Check!' : "Black's Turn";
            }
        }

        function renderCapturedAndAdvantage() {
            const order = { Q: 1, R: 2, B: 3, N: 4, P: 5 };
            const sortFn = (a, b) => order[a[1]] - order[b[1]];

            const whiteCaps = [...capturedPieces.w].sort(sortFn);
            const blackCaps = [...capturedPieces.b].sort(sortFn);

            const topColor = isFlipped ? 'w' : 'b';
            const bottomColor = isFlipped ? 'b' : 'w';

            const topCapList = topColor === 'w' ? whiteCaps : blackCaps;
            const bottomCapList = bottomColor === 'w' ? whiteCaps : blackCaps;

            document.getElementById('top-captured').innerHTML = topCapList
                .map(p => `<i class="fa-solid ${PIECE_ICONS[p]} ${p[0] === 'w' ? 'text-slate-100' : 'text-slate-400'}"></i>`).join('');
            document.getElementById('bottom-captured').innerHTML = bottomCapList
                .map(p => `<i class="fa-solid ${PIECE_ICONS[p]} ${p[0] === 'w' ? 'text-slate-100' : 'text-slate-400'}"></i>`).join('');

            // Calculate Material Score
            let whiteMat = 0, blackMat = 0;
            for (let r = 0; r < 8; r++) {
                for (let c = 0; c < 8; c++) {
                    const p = board[r][c];
                    if (!p || p[1] === 'K') continue;
                    const val = PIECE_VALUES[p[1]] / 100;
                    if (p[0] === 'w') whiteMat += val;
                    else blackMat += val;
                }
            }

            const diff = Math.round(whiteMat - blackMat);
            const topAdvEl = document.getElementById('top-advantage');
            const botAdvEl = document.getElementById('bottom-advantage');
            topAdvEl.classList.add('hidden');
            botAdvEl.classList.add('hidden');

            if (diff > 0) {
                const targetEl = bottomColor === 'w' ? botAdvEl : topAdvEl;
                targetEl.textContent = `+${diff}`;
                targetEl.classList.remove('hidden');
            } else if (diff < 0) {
                const targetEl = bottomColor === 'b' ? botAdvEl : topAdvEl;
                targetEl.textContent = `+${Math.abs(diff)}`;
                targetEl.classList.remove('hidden');
            }
        }

        function renderMoveHistory() {
            const container = document.getElementById('move-history');
            document.getElementById('move-count').textContent = `${moveLog.length} move${moveLog.length === 1 ? '' : 's'}`;

            if (moveLog.length === 0) {
                container.innerHTML = '<div class="text-slate-500 text-center py-8 italic">Make a move to start the game</div>';
                return;
            }

            let html = '';
            for (let i = 0; i < moveLog.length; i += 2) {
                const moveNum = Math.floor(i / 2) + 1;
                const wEntry = moveLog[i];
                const bEntry = moveLog[i + 1];
                const wMove = wEntry ? `${wEntry.notation}${wEntry.badge ? ` <span class="text-[10px] text-sky-400">${wEntry.badge}</span>` : ''}` : '';
                const bMove = bEntry ? `${bEntry.notation}${bEntry.badge ? ` <span class="text-[10px] text-sky-400">${bEntry.badge}</span>` : ''}` : '';
                html += `
                    <div class="grid grid-cols-12 px-2 py-1 rounded hover:bg-slate-800/60">
                        <span class="col-span-2 text-slate-500">${moveNum}.</span>
                        <span class="col-span-5 text-slate-200 font-semibold">${wMove}</span>
                        <span class="col-span-5 text-slate-300">${bMove}</span>
                    </div>
                `;
            }
            container.innerHTML = html;
            container.scrollTop = container.scrollHeight;
        }

        function updatePlayerBars() {
            const topName = document.getElementById('top-name');
            const bottomName = document.getElementById('bottom-name');
            const topAvatar = document.getElementById('top-avatar');
            const bottomAvatar = document.getElementById('bottom-avatar');

            if (!isFlipped) {
                topName.textContent = gameMode === 'ai' ? 'AI Opponent (Black)' : 'Player 2 (Black)';
                bottomName.textContent = gameMode === 'ai' ? 'You (White)' : 'Player 1 (White)';
                topAvatar.innerHTML = `<i class="fa-solid ${gameMode === 'ai' ? 'fa-robot' : 'fa-user'}"></i>`;
                bottomAvatar.innerHTML = '<i class="fa-solid fa-user"></i>';
            } else {
                topName.textContent = gameMode === 'ai' ? 'You (White)' : 'Player 1 (White)';
                bottomName.textContent = gameMode === 'ai' ? 'AI Opponent (Black)' : 'Player 2 (Black)';
                topAvatar.innerHTML = '<i class="fa-solid fa-user"></i>';
                bottomAvatar.innerHTML = `<i class="fa-solid ${gameMode === 'ai' ? 'fa-robot' : 'fa-user'}"></i>`;
            }
        }

        function updateUI() {
            renderBoard();
            updateStatusBanner();
            renderCapturedAndAdvantage();
            renderMoveHistory();
            updatePlayerBars();
            document.getElementById('undo-btn').disabled = historyStack.length === 0 || aiThinking;
        }

        function showGameOver(reason) {
            const modal = document.getElementById('gameover-modal');
            const title = document.getElementById('gameover-title');
            const subtitle = document.getElementById('gameover-subtitle');
            const icon = document.getElementById('gameover-icon');
            const statusText = document.getElementById('status-text');

            if (reason === 'checkmate') {
                const winner = turn === 'w' ? 'Black' : 'White';
                title.textContent = 'Checkmate!';
                subtitle.textContent = `${winner} wins the match.`;
                statusText.textContent = `Checkmate — ${winner} Wins`;
                icon.innerHTML = '<i class="fa-solid fa-trophy"></i>';
            } else {
                title.textContent = 'Stalemate!';
                subtitle.textContent = 'The match ends in a draw.';
                statusText.textContent = 'Draw by Stalemate';
                icon.innerHTML = '<i class="fa-solid fa-handshake"></i>';
            }

            modal.classList.remove('hidden');
        }

        /**
         * ============================================================================
         * CONTROL ACTIONS (Mode, Difficulty, Undo, Flip)
         * ============================================================================
         */
        function setGameMode(mode) {
            gameMode = mode;
            const aiBtn = document.getElementById('mode-ai');
            const pvpBtn = document.getElementById('mode-pvp');
            const aiSettings = document.getElementById('ai-settings');

            if (mode === 'ai') {
                aiBtn.classList.add('game-btn-primary', 'text-white');
                aiBtn.classList.remove('text-slate-300');
                pvpBtn.classList.remove('game-btn-primary', 'text-white');
                pvpBtn.classList.add('text-slate-300');
                aiSettings.classList.remove('hidden');
            } else {
                pvpBtn.classList.add('game-btn-primary', 'text-white');
                pvpBtn.classList.remove('text-slate-300');
                aiBtn.classList.remove('game-btn-primary', 'text-white');
                aiBtn.classList.add('text-slate-300');
                aiSettings.classList.add('hidden');
            }
            resetGame();
        }

        function setAIDifficulty(level) {
            aiDifficulty = level;
            const labels = {
                0: 'Easy (~250)',
                1: 'Novice (~600)',
                2: 'Casual (~900)',
                3: 'Club (~1200)',
                4: 'Tactical (~1600)',
                5: 'Grandmaster (~2000)',
                6: 'Super GM (~3000)'
            };
            const diffLabel = document.getElementById('diff-label');
            if (diffLabel) diffLabel.textContent = labels[level] || '';

            [0, 1, 2, 3, 4, 5, 6].forEach(lvl => {
                const btn = document.getElementById(`diff-${lvl}`);
                if (!btn) return;
                if (lvl === level) {
                    btn.classList.add('game-btn-primary', 'text-white');
                    btn.classList.remove('text-slate-300', 'text-amber-300');
                } else {
                    btn.classList.remove('game-btn-primary', 'text-white');
                    btn.classList.add(lvl === 6 ? 'text-amber-300' : 'text-slate-300');
                }
            });
        }

        function undoMove() {
            if (historyStack.length === 0 || aiThinking) return;

            // In AI mode, undo both AI's response and player's move so it's player's turn again
            const steps = (gameMode === 'ai' && turn === 'w' && historyStack.length >= 2) ? 2 : 1;

            for (let i = 0; i < steps; i++) {
                const prev = historyStack.pop();
                if (!prev) break;
                board = prev.board;
                turn = prev.turn;
                castlingRights = prev.castlingRights;
                enPassantTarget = prev.enPassantTarget;
                lastMove = prev.lastMove;
                capturedPieces = prev.capturedPieces;
                moveLog = prev.moveLog;
            }

            selectedSquare = null;
            validMovesForSelected = [];
            hintSquares = null;
            isGameOver = false;
            document.getElementById('gameover-modal').classList.add('hidden');
            resetCoachFeedback();
            updateUI();
        }

        function flipBoard() {
            isFlipped = !isFlipped;
            updateUI();
        }

        // Start game on window load
        window.onload = function () {
            initThemeSelectors();
            setBoardTheme('slate');
            resetGame();
        };
    </script>
</body>
</html>
