```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Velvet Crown Casino — Texas Hold'em Poker</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Playfair Display -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Playfair+Display:wght@700;800&display=swap" rel="stylesheet" />

  <style>
    :root {
      --felt-center: #145a3d;
      --felt-mid: #0e422c;
      --felt-edge: #072619;
      --rail-dark: #2c1810;
      --rail-light: #4a2a1c;
      --gold: #e5c158;
      --gold-dim: #b89330;
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      padding: 0;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background: radial-gradient(circle at 50% 35%, #16221e 0%, #0a0f0d 75%, #050706 100%);
      color: #f4f4f5;
      min-height: 100vh;
      overflow-x: hidden;
    }

    .font-display {
      font-family: 'Playfair Display', Georgia, serif;
    }

    /* Poker Table Styling */
    .poker-table-outer {
      position: relative;
      border-radius: 9999px;
      background: linear-gradient(145deg, var(--rail-light), var(--rail-dark) 50%, #1a0d08);
      padding: 14px;
      box-shadow:
        0 25px 60px rgba(0, 0, 0, 0.75),
        inset 0 2px 6px rgba(255, 255, 255, 0.12),
        inset 0 -4px 12px rgba(0, 0, 0, 0.6);
      border: 2px solid #5c3a28;
    }

    @media (max-width: 768px) {
      .poker-table-outer {
        border-radius: 48px;
        padding: 10px;
      }
    }

    .poker-felt {
      position: relative;
      border-radius: 9999px;
      background:
        radial-gradient(ellipse at 50% 42%, var(--felt-center) 0%, var(--felt-mid) 58%, var(--felt-edge) 100%);
      box-shadow:
        inset 0 0 60px rgba(0, 0, 0, 0.65),
        inset 0 0 0 2px rgba(229, 193, 88, 0.25),
        inset 0 0 0 8px rgba(0, 0, 0, 0.18);
      overflow: hidden;
    }

    @media (max-width: 768px) {
      .poker-felt {
        border-radius: 40px;
      }
    }

    /* Subtle Felt Noise Texture */
    .poker-felt::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: radial-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 0);
      background-size: 4px 4px;
      pointer-events: none;
      opacity: 0.7;
    }

    /* Gold inner racing line */
    .felt-ring {
      position: absolute;
      inset: 14px;
      border-radius: 9999px;
      border: 1px solid rgba(229, 193, 88, 0.18);
      pointer-events: none;
    }
    @media (max-width: 768px) {
      .felt-ring {
        border-radius: 30px;
        inset: 8px;
      }
    }

    /* Playing Cards */
    .playing-card {
      width: 60px;
      height: 86px;
      border-radius: 8px;
      background: linear-gradient(180deg, #ffffff 0%, #f3f4f6 100%);
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.45), 0 0 0 1px rgba(0, 0, 0, 0.12);
      position: relative;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 4px 5px;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
      transform-style: preserve-3d;
    }

    @media (max-width: 640px) {
      .playing-card {
        width: 46px;
        height: 66px;
        padding: 3px 4px;
        border-radius: 6px;
      }
    }

    .playing-card.community-card {
      width: 68px;
      height: 98px;
    }

    @media (max-width: 640px) {
      .playing-card.community-card {
        width: 50px;
        height: 72px;
      }
    }

    .playing-card.winner-glow {
      box-shadow: 0 0 0 2.5px #facc15, 0 0 20px rgba(250, 204, 21, 0.75), 0 8px 18px rgba(0, 0, 0, 0.5);
      transform: translateY(-6px);
    }

    .playing-card.best5-hover-glow {
      box-shadow: 0 0 0 2px rgba(52, 211, 153, 0.95), 0 0 14px rgba(52, 211, 153, 0.55), 0 6px 14px rgba(0, 0, 0, 0.45);
      transform: translateY(-4px);
    }

    .playing-card.card-back {
      background:
        repeating-linear-gradient(
          45deg,
          #7f1d1d,
          #7f1d1d 4px,
          #991b1b 4px,
          #991b1b 8px
        );
      border: 3px solid #f8fafc;
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.5);
    }

    .playing-card.card-back::after {
      content: "";
      position: absolute;
      inset: 5px;
      border-radius: 4px;
      border: 1px solid rgba(255, 255, 255, 0.35);
      background: radial-gradient(circle, rgba(229, 193, 88, 0.35) 0%, transparent 65%);
    }

    .card-deal-anim {
      animation: dealIn 0.36s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes dealIn {
      0% {
        opacity: 0;
        transform: translateY(-30px) scale(0.75) rotate(-8deg);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1) rotate(0deg);
      }
    }

    /* Poker Chip Visual */
    .chip-icon {
      display: inline-block;
      width: 16px;
      height: 16px;
      border-radius: 50%;
      border: 2px dashed rgba(255, 255, 255, 0.8);
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.5), inset 0 0 0 2px rgba(0, 0, 0, 0.25);
      flex-shrink: 0;
    }

    .chip-gold { background: #eab308; }
    .chip-red { background: #dc2626; }
    .chip-blue { background: #2563eb; }
    .chip-green { background: #16a34a; }
    .chip-black { background: #1f2937; }

    /* Active Turn Pulse */
    .active-seat {
      box-shadow: 0 0 0 2px #facc15, 0 0 24px rgba(250, 204, 21, 0.45);
    }

    /* Custom Range Slider */
    input[type="range"].poker-slider {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 6px;
      border-radius: 999px;
      background: linear-gradient(90deg, #16a34a, #eab308, #dc2626);
      outline: none;
    }

    input[type="range"].poker-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: #fff;
      border: 3px solid #eab308;
      cursor: pointer;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.5);
    }

    input[type="range"].poker-slider::-moz-range-thumb {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: #fff;
      border: 3px solid #eab308;
      cursor: pointer;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.5);
    }

    /* Modal Backdrop */
    .modal-backdrop {
      backdrop-filter: blur(6px);
      background: rgba(0, 0, 0, 0.72);
    }

    /* Screen Transitions */
    .screen {
      transition: opacity 0.3s ease, transform 0.3s ease;
      pointer-events: auto;
    }
    .screen.hidden-screen {
      display: none !important;
      opacity: 0;
      transform: scale(0.985);
      pointer-events: none;
    }

    /* Modals & Hidden Overlays must never intercept clicks */
    .modal-backdrop.hidden,
    .hidden.fixed {
      display: none !important;
      pointer-events: none !important;
    }

    /* Ensure interactive controls stay above decorative layers */
    header,
    main,
    section,
    button,
    input,
    .rl-cell,
    .playing-card {
      pointer-events: auto;
    }

    button {
      position: relative;
      z-index: 2;
    }

    /* Floating Suit Particles on Main Menu */
    .suit-bg-layer {
      position: fixed;
      inset: 0;
      overflow: hidden;
      pointer-events: none;
      z-index: 0;
    }
    .floating-suit {
      position: absolute;
      bottom: -40px;
      font-size: 28px;
      color: rgba(229, 193, 88, 0.09);
      animation: floatUp linear infinite;
      user-select: none;
    }
    @keyframes floatUp {
      0% {
        transform: translateY(0) rotate(0deg);
        opacity: 0;
      }
      12% {
        opacity: 1;
      }
      88% {
        opacity: 1;
      }
      100% {
        transform: translateY(-115vh) rotate(220deg);
        opacity: 0;
      }
    }

    /* Floating Bonus Toast */
    @keyframes bonusPop {
      0% {
        opacity: 0;
        transform: translate(-50%, 10px) scale(0.85);
      }
      20% {
        opacity: 1;
        transform: translate(-50%, -18px) scale(1.06);
      }
      80% {
        opacity: 1;
        transform: translate(-50%, -44px) scale(1);
      }
      100% {
        opacity: 0;
        transform: translate(-50%, -70px) scale(0.95);
      }
    }
    .bonus-toast-anim {
      animation: bonusPop 1.8s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* Game Modes Hub — Explicit non-overlapping 3-column layout */
    #screenModes {
      position: relative;
      z-index: 10;
      overflow: visible;
    }

    .modes-grid {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: 1.5rem;
      align-items: stretch;
      width: 100%;
    }

    @media (min-width: 768px) {
      .modes-grid {
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 1.5rem;
      }
    }

    .mode-card {
      position: relative;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      min-width: 0;
      height: 100%;
      overflow: hidden;
      isolation: isolate;
    }

    /* Subtle Gold Shimmer Button */
    .btn-gold-shimmer {
      background: linear-gradient(110deg, #eab308 0%, #fde68a 45%, #d97706 100%);
      background-size: 200% auto;
      transition: background-position 0.4s ease, transform 0.15s ease, box-shadow 0.25s ease;
    }
    .btn-gold-shimmer:hover {
      background-position: right center;
      box-shadow: 0 0 28px rgba(234, 179, 8, 0.45);
    }

    /* Roulette Betting Board Styles */
    .rl-cell {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      border: 1px solid rgba(255, 255, 255, 0.22);
      border-radius: 6px;
      cursor: pointer;
      transition: transform 0.1s ease, filter 0.15s ease, box-shadow 0.15s ease;
      min-height: 36px;
      font-size: 0.78rem;
    }
    .rl-cell:hover {
      filter: brightness(1.22);
      box-shadow: inset 0 0 0 1.5px rgba(250, 204, 21, 0.85);
      z-index: 2;
    }
    .rl-cell:active {
      transform: scale(0.96);
    }
    .rl-red { background: linear-gradient(180deg, #dc2626 0%, #991b1b 100%); color: #fff; }
    .rl-black { background: linear-gradient(180deg, #27272a 0%, #09090b 100%); color: #f4f4f5; }
    .rl-green { background: linear-gradient(180deg, #16a34a 0%, #14532d 100%); color: #fff; }
    .rl-outside { background: linear-gradient(180deg, rgba(16, 185, 129, 0.16) 0%, rgba(6, 78, 59, 0.35) 100%); color: #fef3c7; }
    .rl-cell.rl-win-highlight {
      box-shadow: 0 0 0 2.5px #facc15, 0 0 18px rgba(250, 204, 21, 0.9);
      z-index: 5;
      animation: pulseWin 0.7s ease-in-out infinite alternate;
    }
    @keyframes pulseWin {
      from { transform: scale(1); }
      to { transform: scale(1.06); }
    }
    .rl-chip-badge {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      min-width: 24px;
      height: 24px;
      padding: 0 4px;
      border-radius: 9999px;
      background: linear-gradient(145deg, #fde047, #d97706);
      border: 2px dashed #ffffff;
      color: #09090b;
      font-size: 9px;
      font-weight: 900;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 3px 8px rgba(0, 0, 0, 0.65);
      pointer-events: none;
      z-index: 4;
    }
  </style>
</head>
<body class="flex flex-col min-h-screen relative">

  <!-- Ambient Floating Suits Background -->
  <div class="suit-bg-layer" id="suitBgLayer" aria-hidden="true"></div>

  <!-- Top Navigation / Header (Shared across all screens) -->
  <header class="w-full px-4 sm:px-6 py-3 flex items-center justify-between border-b border-emerald-900/40 bg-black/50 backdrop-blur-md z-30">
    <div class="flex items-center gap-2.5 cursor-pointer" id="brandLogoBtn" title="Back to Main Menu">
      <div class="w-9 h-9 rounded-full bg-gradient-to-br from-amber-300 to-amber-600 flex items-center justify-center shadow-lg text-black font-extrabold text-base">
        ♛
      </div>
      <div>
        <h1 class="font-display text-base sm:text-xl font-bold tracking-wide text-amber-200 leading-none">Velvet Crown</h1>
        <p class="text-[9px] sm:text-[11px] text-emerald-300/75 tracking-[0.2em] uppercase">Casino &amp; Poker</p>
      </div>
    </div>

    <div class="flex items-center gap-2 sm:gap-3">
      <!-- Persistent Bankroll Pill -->
      <div class="flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-emerald-950/85 border border-amber-400/35 text-xs sm:text-sm shadow-inner">
        <span class="chip-icon chip-gold !w-3.5 !h-3.5"></span>
        <span id="globalBalance" class="font-extrabold text-amber-300">$1,500</span>
      </div>

      <!-- Daily Bonus Quick Pill -->
      <button id="headerDailyBtn" class="hidden sm:flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-amber-500/15 hover:bg-amber-500/25 border border-amber-400/40 text-xs font-bold text-amber-200 transition cursor-pointer">
        <span>🎁</span>
        <span id="headerDailyText">+500 Ready</span>
      </button>

      <!-- Hand Num (shown on poker screen) -->
      <div id="headerPokerStats" class="hidden items-center gap-2 px-3 py-1 rounded-full bg-emerald-950/70 border border-emerald-700/40 text-xs text-emerald-200">
        <span>Blinds:</span>
        <span class="font-bold text-amber-300" id="headerBlinds">$10 / $20</span>
        <span class="text-emerald-600">|</span>
        <span>Hand #<span class="font-bold text-white" id="headerHandNum">1</span></span>
      </div>

      <!-- Leave Table / Back to Menu (shown on poker screen) -->
      <button id="btnLeaveTable" class="hidden px-3 py-1.5 rounded-lg bg-zinc-800/90 hover:bg-zinc-700 border border-zinc-600/60 text-xs sm:text-sm font-semibold text-zinc-100 transition items-center gap-1 cursor-pointer">
        <span>←</span>
        <span>Lobby</span>
      </button>

      <!-- Hand Rankings Button -->
      <button id="btnHandRankings" class="hidden px-3 py-1.5 rounded-lg bg-zinc-800/90 hover:bg-zinc-700 border border-zinc-600/60 text-xs sm:text-sm font-medium text-amber-200 transition items-center gap-1.5 cursor-pointer">
        <span>📋</span>
        <span class="hidden sm:inline">Rankings</span>
      </button>

      <!-- Sound Toggle Button -->
      <button id="btnSoundToggle" class="px-3 py-1.5 rounded-lg bg-zinc-800/90 hover:bg-zinc-700 border border-zinc-600/60 text-xs sm:text-sm font-medium text-zinc-200 transition flex items-center gap-1.5 cursor-pointer" title="Toggle Sound">
        <span id="soundIcon">🔊</span>
        <span class="hidden sm:inline" id="soundLabel">Sound On</span>
      </button>
    </div>
  </header>

  <!-- =====================================================================
       SCREEN 1: MAIN MENU
       ===================================================================== -->
  <section id="screenMenu" class="screen flex-1 w-full max-w-5xl mx-auto px-4 py-8 sm:py-12 flex flex-col items-center justify-center z-10 relative">
    <div class="text-center max-w-2xl mx-auto mb-8 sm:mb-10">
      <div class="inline-flex items-center gap-2 px-4 py-1 rounded-full bg-amber-400/10 border border-amber-400/30 text-amber-300 text-xs font-semibold tracking-widest uppercase mb-5">
        <span>♠</span>
        <span>Private High-Stakes Lounge</span>
        <span>♥</span>
      </div>
      <h2 class="font-display text-4xl sm:text-6xl font-extrabold tracking-tight text-transparent bg-clip-text bg-gradient-to-b from-amber-100 via-amber-300 to-amber-600 drop-shadow-lg leading-tight">
        Velvet Crown Casino
      </h2>
      <p class="mt-4 text-sm sm:text-base text-emerald-100/80 max-w-lg mx-auto leading-relaxed">
        Step up to the emerald felt. Outsmart sharp AI rivals, build your bankroll, and claim your free daily chips every morning at 7:00 AM.
      </p>

      <!-- Primary CTA -->
      <div class="mt-8 flex flex-col sm:flex-row items-center justify-center gap-3.5">
        <button id="btnPlayMenu" class="btn-gold-shimmer w-full sm:w-auto px-12 py-4 rounded-2xl text-zinc-950 font-extrabold text-lg tracking-wider shadow-2xl active:scale-95 cursor-pointer flex items-center justify-center gap-2.5">
          <span>PLAY</span>
          <span>→</span>
        </button>
        <button id="btnMenuRankings" class="w-full sm:w-auto px-6 py-4 rounded-2xl bg-zinc-900/80 hover:bg-zinc-800 border border-zinc-700 text-amber-200 font-semibold text-sm transition cursor-pointer">
          Hand Rankings Guide
        </button>
      </div>
    </div>

    <!-- Daily 500 Free Chips Card -->
    <div class="w-full max-w-md bg-black/55 backdrop-blur-md border border-amber-400/30 rounded-3xl p-5 sm:p-6 shadow-2xl relative overflow-hidden">
      <div class="flex items-start justify-between gap-4">
        <div>
          <div class="inline-flex items-center gap-1.5 text-amber-300 text-xs font-extrabold uppercase tracking-wider mb-1">
            <span>🎁</span>
            <span>Daily Free Bonus</span>
          </div>
          <h3 class="font-display text-xl sm:text-2xl font-bold text-white">+500 Free Chips</h3>
          <p class="text-xs text-emerald-100/75 mt-1">Resets every 24 hours at 7:00 AM local time.</p>
          <div class="mt-3">
            <div id="dailyStatusLabel" class="text-[10px] uppercase tracking-widest text-zinc-400 font-bold">Reward Available</div>
            <div id="dailyCountdown" class="text-sm sm:text-base font-extrabold text-emerald-300 font-mono">Ready to claim!</div>
          </div>
        </div>
        <button id="btnClaimDaily" type="button" class="px-5 py-2.5 rounded-xl bg-gradient-to-b from-emerald-500 to-emerald-700 hover:from-emerald-400 hover:to-emerald-600 text-white font-bold text-sm shadow-lg active:scale-95 transition cursor-pointer whitespace-nowrap">
          Claim +500
        </button>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       SCREEN 2: GAME MODES SELECTION
       ===================================================================== -->
  <section id="screenModes" class="screen hidden-screen flex-1 w-full max-w-5xl mx-auto px-4 py-8 sm:py-10 flex flex-col justify-center z-10 relative">
    <div class="flex items-center justify-between gap-3 mb-6">
      <button id="btnBackToMenu" class="px-4 py-2 rounded-xl bg-zinc-900/90 hover:bg-zinc-800 border border-zinc-700 text-xs sm:text-sm font-semibold text-zinc-200 transition flex items-center gap-2 cursor-pointer">
        <span>←</span>
        <span>Back to Menu</span>
      </button>
      <div class="text-right">
        <h2 class="font-display text-2xl sm:text-3xl font-bold text-amber-200">Select Game Mode</h2>
        <p class="text-xs text-emerald-300/75">Choose a table to sit down at</p>
      </div>
    </div>

    <div class="modes-grid">
      <!-- Mode 1: Texas Hold'em Poker (PLAYABLE) -->
      <div class="mode-card group bg-gradient-to-b from-emerald-950/90 to-black/80 border-2 border-amber-400/50 rounded-3xl p-6 shadow-2xl hover:border-amber-300 transition">
        <div class="absolute top-3 right-3 px-2.5 py-1 rounded-full bg-emerald-500 text-zinc-950 text-[10px] font-extrabold uppercase tracking-wider">
          Live Now
        </div>
        <div>
          <div class="w-14 h-14 rounded-2xl bg-emerald-900/80 border border-amber-400/40 flex items-center justify-center text-3xl mb-4 group-hover:scale-105 transition">
            ♠
          </div>
          <h3 class="font-display text-2xl font-bold text-white">Texas Hold'em</h3>
          <p class="text-xs sm:text-sm text-emerald-100/75 mt-2 leading-relaxed">
            No-limit cash table with 3 distinct AI opponents (Tight, Balanced &amp; Aggressive). Full hand evaluator &amp; blinds $10/$20.
          </p>
          <div class="mt-4 flex flex-wrap gap-2 text-[11px] font-semibold">
            <span class="px-2.5 py-1 rounded-lg bg-black/40 border border-white/10 text-amber-300">Blinds $10/$20</span>
            <span class="px-2.5 py-1 rounded-lg bg-black/40 border border-white/10 text-emerald-300">4-Player Table</span>
          </div>
        </div>
        <button id="btnEnterPoker" type="button" class="btn-gold-shimmer mt-6 w-full py-3.5 rounded-xl text-zinc-950 font-extrabold text-sm tracking-wide shadow-lg active:scale-95 cursor-pointer">
          PLAY NOW →
        </button>
      </div>

      <!-- Mode 2: Blackjack (PLAYABLE) -->
      <div class="mode-card group bg-gradient-to-b from-emerald-950/90 to-black/80 border-2 border-amber-400/50 rounded-3xl p-6 shadow-2xl hover:border-amber-300 transition">
        <div class="absolute top-3 right-3 px-2.5 py-1 rounded-full bg-emerald-500 text-zinc-950 text-[10px] font-extrabold uppercase tracking-wider">
          Live Now
        </div>
        <div>
          <div class="w-14 h-14 rounded-2xl bg-emerald-900/80 border border-amber-400/40 flex items-center justify-center text-3xl mb-4 group-hover:scale-105 transition">
            🃏
          </div>
          <h3 class="font-display text-2xl font-bold text-white">Blackjack</h3>
          <p class="text-xs sm:text-sm text-emerald-100/75 mt-2 leading-relaxed">
            Classic 21 against the house dealer from a 6-deck shoe. Split pairs, double down, and hit Blackjack for a 3:2 payout.
          </p>
          <div class="mt-4 flex flex-wrap gap-2 text-[11px] font-semibold">
            <span class="px-2.5 py-1 rounded-lg bg-black/40 border border-white/10 text-amber-300">Pays 3:2</span>
            <span class="px-2.5 py-1 rounded-lg bg-black/40 border border-white/10 text-emerald-300">Dealer Stands 17</span>
          </div>
        </div>
        <button id="btnEnterBlackjack" type="button" class="btn-gold-shimmer mt-6 w-full py-3.5 rounded-xl text-zinc-950 font-extrabold text-sm tracking-wide shadow-lg active:scale-95 cursor-pointer">
          PLAY NOW →
        </button>
      </div>

      <!-- Mode 3: Roulette (PLAYABLE) -->
      <div class="mode-card group bg-gradient-to-b from-emerald-950/90 to-black/80 border-2 border-amber-400/50 rounded-3xl p-6 shadow-2xl hover:border-amber-300 transition">
        <div class="absolute top-3 right-3 px-2.5 py-1 rounded-full bg-emerald-500 text-zinc-950 text-[10px] font-extrabold uppercase tracking-wider">
          Live Now
        </div>
        <div>
          <div class="w-14 h-14 rounded-2xl bg-emerald-900/80 border border-amber-400/40 flex items-center justify-center text-3xl mb-4 group-hover:scale-105 transition">
            🎡
          </div>
          <h3 class="font-display text-2xl font-bold text-white">European Roulette</h3>
          <p class="text-xs sm:text-sm text-emerald-100/75 mt-2 leading-relaxed">
            Single-zero wheel (0–36) with smooth physics, bouncing ivory ball, straight-up 35:1 bets, dozens, columns &amp; red/black.
          </p>
          <div class="mt-4 flex flex-wrap gap-2 text-[11px] font-semibold">
            <span class="px-2.5 py-1 rounded-lg bg-black/40 border border-white/10 text-amber-300">Single Zero</span>
            <span class="px-2.5 py-1 rounded-lg bg-black/40 border border-white/10 text-emerald-300">Pays 35:1</span>
          </div>
        </div>
        <button id="btnEnterRoulette" type="button" class="btn-gold-shimmer mt-6 w-full py-3.5 rounded-xl text-zinc-950 font-extrabold text-sm tracking-wide shadow-lg active:scale-95 cursor-pointer">
          PLAY NOW →
        </button>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       SCREEN 3: MAIN POKER GAME STAGE
       ===================================================================== -->
  <main id="screenPoker" class="screen hidden-screen flex-1 w-full max-w-6xl mx-auto px-2 sm:px-4 py-3 sm:py-5 flex flex-col justify-between gap-3 z-10 relative">

    <!-- Poker Table Area -->
    <div class="poker-table-outer w-full flex-1 flex flex-col min-h-[460px] sm:min-h-[520px]">
      <div class="poker-felt w-full flex-1 p-3 sm:p-6 flex flex-col justify-between relative">
        <div class="felt-ring"></div>

        <!-- Top AI Opponent: Marcus (Seat 2) -->
        <div class="flex justify-center z-10">
          <div id="seat-2" class="bg-black/55 backdrop-blur-sm rounded-2xl px-3 py-2 border border-white/10 min-w-[140px] sm:min-w-[180px] transition-all duration-300 relative">
            <div class="flex items-center justify-between gap-2 mb-1.5">
              <div class="flex items-center gap-1.5">
                <span class="w-6 h-6 rounded-full bg-indigo-600 text-[11px] font-bold flex items-center justify-center">M</span>
                <div>
                  <div class="text-xs sm:text-sm font-bold leading-none text-white flex items-center gap-1">
                    Marcus
                    <span id="badge-pos-2" class="hidden text-[9px] px-1.5 py-0.5 rounded-full font-extrabold"></span>
                  </div>
                  <div class="text-[10px] text-amber-300 font-semibold mt-0.5 flex items-center gap-1">
                    <span class="chip-icon chip-gold !w-2.5 !h-2.5"></span>
                    <span id="chips-2">$1,000</span>
                  </div>
                </div>
              </div>
              <span id="status-2" class="text-[9px] sm:text-[10px] font-bold px-2 py-0.5 rounded-full bg-zinc-700/80 text-zinc-200 uppercase">Tight</span>
            </div>
            <div id="cards-2" class="flex justify-center gap-1.5 h-[68px] sm:h-[86px] items-center"></div>
            <div id="bet-2" class="hidden absolute -bottom-5 left-1/2 -translate-x-1/2 bg-black/80 border border-amber-500/50 rounded-full px-2 py-0.5 text-[10px] font-bold text-amber-300 flex items-center gap-1 shadow">
              <span class="chip-icon chip-red !w-2.5 !h-2.5"></span>
              <span>$0</span>
            </div>
          </div>
        </div>

        <!-- Middle Row: Left AI (Elena) + Community Cards/Pot + Right AI (Viktor) -->
        <div class="flex items-center justify-between gap-2 sm:gap-4 my-2 z-10 flex-wrap lg:flex-nowrap">
          <!-- Left AI: Elena (Seat 1) -->
          <div id="seat-1" class="bg-black/55 backdrop-blur-sm rounded-2xl px-2.5 sm:px-3 py-2 border border-white/10 min-w-[125px] sm:min-w-[165px] transition-all duration-300 relative order-1">
            <div class="flex items-center justify-between gap-1.5 mb-1.5">
              <div class="flex items-center gap-1.5">
                <span class="w-6 h-6 rounded-full bg-rose-600 text-[11px] font-bold flex items-center justify-center">E</span>
                <div>
                  <div class="text-xs sm:text-sm font-bold leading-none text-white flex items-center gap-1">
                    Elena
                    <span id="badge-pos-1" class="hidden text-[9px] px-1.5 py-0.5 rounded-full font-extrabold"></span>
                  </div>
                  <div class="text-[10px] text-amber-300 font-semibold mt-0.5 flex items-center gap-1">
                    <span class="chip-icon chip-gold !w-2.5 !h-2.5"></span>
                    <span id="chips-1">$1,000</span>
                  </div>
                </div>
              </div>
              <span id="status-1" class="text-[9px] font-bold px-1.5 py-0.5 rounded-full bg-zinc-700/80 text-zinc-200 uppercase">Balanced</span>
            </div>
            <div id="cards-1" class="flex justify-center gap-1 sm:gap-1.5 h-[68px] sm:h-[86px] items-center"></div>
            <div id="bet-1" class="hidden absolute -bottom-5 left-1/2 -translate-x-1/2 bg-black/80 border border-amber-500/50 rounded-full px-2 py-0.5 text-[10px] font-bold text-amber-300 flex items-center gap-1 shadow">
              <span class="chip-icon chip-blue !w-2.5 !h-2.5"></span>
              <span>$0</span>
            </div>
          </div>

          <!-- Center Board: Pot + Community Cards + Announcement -->
          <div class="flex-1 flex flex-col items-center justify-center order-3 lg:order-2 w-full mt-3 lg:mt-0">
            <!-- Pot Badge -->
            <div class="flex items-center gap-2 bg-black/60 border border-amber-400/40 rounded-full px-4 py-1.5 shadow-lg mb-2.5">
              <span class="chip-icon chip-gold"></span>
              <span class="text-xs uppercase tracking-wider text-emerald-200 font-semibold">Pot</span>
              <span id="potDisplay" class="text-base sm:text-lg font-extrabold text-amber-300">$0</span>
            </div>

            <!-- Community Cards Container -->
            <div id="communityCards" class="flex items-center justify-center gap-1.5 sm:gap-2.5 min-h-[76px] sm:min-h-[102px] px-2">
              <!-- Cards rendered here -->
            </div>

            <!-- Status Banner / Phase Indicator -->
            <div id="tableMessage" class="mt-2.5 px-4 py-1 rounded-full bg-black/50 border border-white/10 text-xs sm:text-sm font-medium text-emerald-100 text-center max-w-md shadow">
              Click "Deal Hand" to begin
            </div>
          </div>

          <!-- Right AI: Viktor (Seat 3) -->
          <div id="seat-3" class="bg-black/55 backdrop-blur-sm rounded-2xl px-2.5 sm:px-3 py-2 border border-white/10 min-w-[125px] sm:min-w-[165px] transition-all duration-300 relative order-2 lg:order-3">
            <div class="flex items-center justify-between gap-1.5 mb-1.5">
              <div class="flex items-center gap-1.5">
                <span class="w-6 h-6 rounded-full bg-amber-600 text-[11px] font-bold flex items-center justify-center">V</span>
                <div>
                  <div class="text-xs sm:text-sm font-bold leading-none text-white flex items-center gap-1">
                    Viktor
                    <span id="badge-pos-3" class="hidden text-[9px] px-1.5 py-0.5 rounded-full font-extrabold"></span>
                  </div>
                  <div class="text-[10px] text-amber-300 font-semibold mt-0.5 flex items-center gap-1">
                    <span class="chip-icon chip-gold !w-2.5 !h-2.5"></span>
                    <span id="chips-3">$1,000</span>
                  </div>
                </div>
              </div>
              <span id="status-3" class="text-[9px] font-bold px-1.5 py-0.5 rounded-full bg-zinc-700/80 text-zinc-200 uppercase">Aggressive</span>
            </div>
            <div id="cards-3" class="flex justify-center gap-1 sm:gap-1.5 h-[68px] sm:h-[86px] items-center"></div>
            <div id="bet-3" class="hidden absolute -bottom-5 left-1/2 -translate-x-1/2 bg-black/80 border border-amber-500/50 rounded-full px-2 py-0.5 text-[10px] font-bold text-amber-300 flex items-center gap-1 shadow">
              <span class="chip-icon chip-green !w-2.5 !h-2.5"></span>
              <span>$0</span>
            </div>
          </div>
        </div>

        <!-- Bottom Player Seat: You (Seat 0) -->
        <div class="flex justify-center z-10 mt-2">
          <div id="seat-0" class="bg-black/65 backdrop-blur-md rounded-2xl px-4 py-2.5 border border-amber-400/25 min-w-[240px] sm:min-w-[300px] transition-all duration-300 relative shadow-xl">
            <div id="bet-0" class="hidden absolute -top-4 left-1/2 -translate-x-1/2 bg-black/85 border border-amber-400/60 rounded-full px-2.5 py-0.5 text-[11px] font-bold text-amber-300 flex items-center gap-1 shadow-md">
              <span class="chip-icon chip-gold !w-3 !h-3"></span>
              <span>$0</span>
            </div>

            <div class="flex items-center justify-between gap-3">
              <!-- Player Info -->
              <div class="flex flex-col justify-center">
                <div class="flex items-center gap-1.5">
                  <span class="w-7 h-7 rounded-full bg-emerald-600 text-xs font-extrabold flex items-center justify-center border border-emerald-300/40">Y</span>
                  <div>
                    <div class="text-sm font-bold text-white flex items-center gap-1.5">
                      You
                      <span id="badge-pos-0" class="hidden text-[9px] px-1.5 py-0.5 rounded-full font-extrabold"></span>
                    </div>
                    <div class="text-xs text-amber-300 font-bold flex items-center gap-1">
                      <span class="chip-icon chip-gold !w-3 !h-3"></span>
                      <span id="chips-0">$1,000</span>
                    </div>
                  </div>
                </div>
                <div class="mt-1.5 flex items-center gap-1.5">
                  <span id="status-0" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-800/80 text-emerald-100 uppercase">Ready</span>
                  <span id="playerHandStrength" class="text-[10px] font-semibold px-2 py-0.5 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-200 hidden"></span>
                </div>
              </div>

              <!-- Player Hole Cards -->
              <div id="cards-0" class="flex items-center gap-2 min-h-[70px] sm:min-h-[88px]"></div>
            </div>
          </div>
        </div>

      </div>
    </div>

    <!-- Bottom Controls Dock -->
    <section class="w-full bg-zinc-950/90 border border-zinc-800 rounded-2xl p-3 sm:p-4 shadow-2xl">
      <!-- Action Buttons (Player Turn) -->
      <div id="actionControls" class="hidden flex-col lg:flex-row items-stretch lg:items-center justify-between gap-3">
        <!-- Main Fold / Check-Call Buttons -->
        <div class="flex items-center gap-2 sm:gap-3">
          <button id="btnFold" class="flex-1 lg:flex-none px-5 py-3 rounded-xl bg-gradient-to-b from-red-600 to-red-800 hover:from-red-500 hover:to-red-700 text-white font-bold text-sm shadow-lg border border-red-400/30 active:scale-95 transition cursor-pointer">
            Fold
          </button>
          <button id="btnCall" class="flex-1 lg:flex-none px-6 py-3 rounded-xl bg-gradient-to-b from-emerald-600 to-emerald-800 hover:from-emerald-500 hover:to-emerald-700 text-white font-bold text-sm shadow-lg border border-emerald-400/30 active:scale-95 transition cursor-pointer">
            Check
          </button>
        </div>

        <!-- Raise Controls & Slider -->
        <div class="flex-1 flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5 bg-zinc-900/90 p-2.5 rounded-xl border border-zinc-800">
          <div class="flex items-center gap-1.5 justify-between sm:justify-start">
            <button data-quick="min" class="quick-bet px-2.5 py-1.5 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-[11px] font-bold text-zinc-200 transition cursor-pointer">Min</button>
            <button data-quick="half" class="quick-bet px-2.5 py-1.5 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-[11px] font-bold text-zinc-200 transition cursor-pointer">½ Pot</button>
            <button data-quick="pot" class="quick-bet px-2.5 py-1.5 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-[11px] font-bold text-zinc-200 transition cursor-pointer">Pot</button>
            <button data-quick="allin" class="quick-bet px-2.5 py-1.5 rounded-lg bg-amber-900/60 hover:bg-amber-800/80 border border-amber-500/40 text-[11px] font-bold text-amber-300 transition cursor-pointer">All-In</button>
          </div>

          <div class="flex-1 flex items-center gap-2.5 px-1">
            <input id="raiseSlider" type="range" class="poker-slider flex-1" min="20" max="1000" step="10" value="40" />
            <span id="raiseAmountLabel" class="min-w-[64px] text-right font-extrabold text-amber-300 text-sm">$40</span>
          </div>

          <button id="btnRaise" class="px-5 py-2.5 rounded-xl bg-gradient-to-b from-amber-400 to-amber-600 hover:from-amber-300 hover:to-amber-500 text-zinc-950 font-extrabold text-sm shadow-lg active:scale-95 transition cursor-pointer whitespace-nowrap">
            Raise to $40
          </button>
        </div>
      </div>

      <!-- Between Hands / Next Hand Controls -->
      <div id="roundControls" class="flex items-center justify-between gap-3 flex-wrap">
        <div class="text-xs sm:text-sm text-zinc-400 flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
          <span id="roundHintText">Ready to deal a new hand of Texas Hold'em.</span>
        </div>
        <div class="flex items-center gap-2">
          <button id="btnNextHand" class="px-6 py-2.5 rounded-xl bg-gradient-to-b from-amber-400 to-amber-600 hover:from-amber-300 hover:to-amber-500 text-zinc-950 font-extrabold text-sm shadow-lg active:scale-95 transition cursor-pointer">
            Deal Hand
          </button>
        </div>
      </div>
    </section>
  </main>

  <!-- =====================================================================
       SCREEN 4: BLACKJACK GAME STAGE
       ===================================================================== -->
  <main id="screenBlackjack" class="screen hidden-screen flex-1 w-full max-w-5xl mx-auto px-2 sm:px-4 py-3 sm:py-5 flex flex-col justify-between gap-3 z-10 relative">

    <!-- Blackjack Table -->
    <div class="poker-table-outer w-full flex-1 flex flex-col min-h-[450px] sm:min-h-[500px]">
      <div class="poker-felt w-full flex-1 p-4 sm:p-6 flex flex-col justify-between relative">
        <div class="felt-ring"></div>

        <!-- Top Rule Bar -->
        <div class="flex items-center justify-between z-10 text-[11px] sm:text-xs px-2">
          <div class="px-3 py-1 rounded-full bg-black/45 border border-amber-400/25 text-amber-200 font-semibold">
            Blackjack pays 3:2 • Dealer stands on all 17s • Bankroll: <span id="bjBankroll" class="text-amber-300 font-extrabold">$1,500</span>
          </div>
          <div class="px-3 py-1 rounded-full bg-black/45 border border-emerald-500/30 text-emerald-200 font-semibold flex items-center gap-1.5">
            <span>Shoe:</span>
            <span id="bjShoeCount" class="text-white font-bold">312</span>
            <span class="text-emerald-400">cards</span>
          </div>
        </div>

        <!-- Dealer Area -->
        <div class="flex flex-col items-center justify-center z-10 my-2">
          <div class="flex items-center gap-2 mb-2">
            <span class="w-7 h-7 rounded-full bg-zinc-900 border border-amber-400/50 flex items-center justify-center text-amber-300 text-xs font-extrabold">♛</span>
            <span class="font-display text-lg font-bold text-amber-100">Dealer</span>
            <span id="bjDealerScore" class="px-2.5 py-0.5 rounded-full bg-black/65 border border-amber-400/40 text-xs font-extrabold text-amber-300">0</span>
          </div>
          <div id="bjDealerCards" class="flex items-center justify-center gap-2 min-h-[82px] sm:min-h-[104px]">
            <!-- Dealer cards rendered here -->
          </div>
        </div>

        <!-- Center Status / Result Banner -->
        <div class="flex justify-center z-10 my-1">
          <div id="bjStatusBanner" class="px-5 py-1.5 rounded-full bg-black/60 border border-amber-400/30 text-xs sm:text-sm font-bold text-emerald-100 text-center shadow-lg">
            Place your bet to begin
          </div>
        </div>

        <!-- Player Hands Area (Supports 1 or 2 Split Hands) -->
        <div class="flex flex-col items-center justify-center z-10 my-2">
          <div id="bjPlayerHands" class="flex flex-wrap items-start justify-center gap-4 sm:gap-8 w-full">
            <!-- Player hand(s) rendered here -->
          </div>
        </div>

        <!-- Bottom Bet Indicator -->
        <div class="flex items-center justify-center gap-3 z-10">
          <div class="flex items-center gap-2 px-4 py-1.5 rounded-full bg-black/65 border border-amber-400/40 shadow-lg">
            <span class="chip-icon chip-gold"></span>
            <span class="text-xs uppercase tracking-wider text-emerald-200 font-semibold">Current Bet</span>
            <span id="bjBetAmt" class="text-base font-extrabold text-amber-300">$0</span>
          </div>
        </div>

      </div>
    </div>

    <!-- Bottom Controls Dock for Blackjack -->
    <section id="bjControls" class="w-full bg-zinc-950/90 border border-zinc-800 rounded-2xl p-3 sm:p-4 shadow-2xl">
      <!-- Betting Phase Controls -->
      <div id="bjBetControls" class="flex flex-col lg:flex-row items-stretch lg:items-center justify-between gap-3">
        <!-- Chip Selector Buttons -->
        <div class="flex items-center justify-center sm:justify-start gap-2 flex-wrap">
          <button type="button" data-bj-chip="10" class="bj-chip-btn px-3.5 py-2 rounded-full bg-blue-700 hover:bg-blue-600 border-2 border-dashed border-white/80 text-white font-extrabold text-xs shadow-lg active:scale-95 transition cursor-pointer">+$10</button>
          <button type="button" data-bj-chip="25" class="bj-chip-btn px-3.5 py-2 rounded-full bg-emerald-700 hover:bg-emerald-600 border-2 border-dashed border-white/80 text-white font-extrabold text-xs shadow-lg active:scale-95 transition cursor-pointer">+$25</button>
          <button type="button" data-bj-chip="50" class="bj-chip-btn px-3.5 py-2 rounded-full bg-red-700 hover:bg-red-600 border-2 border-dashed border-white/80 text-white font-extrabold text-xs shadow-lg active:scale-95 transition cursor-pointer">+$50</button>
          <button type="button" data-bj-chip="100" class="bj-chip-btn px-3.5 py-2 rounded-full bg-zinc-900 hover:bg-zinc-800 border-2 border-dashed border-amber-300 text-amber-300 font-extrabold text-xs shadow-lg active:scale-95 transition cursor-pointer">+$100</button>
          <button type="button" data-bj-chip="250" class="bj-chip-btn px-3.5 py-2 rounded-full bg-amber-600 hover:bg-amber-500 border-2 border-dashed border-white/90 text-zinc-950 font-extrabold text-xs shadow-lg active:scale-95 transition cursor-pointer">+$250</button>
          <button type="button" data-bj-chip="500" class="bj-chip-btn px-3.5 py-2 rounded-full bg-purple-700 hover:bg-purple-600 border-2 border-dashed border-amber-200 text-white font-extrabold text-xs shadow-lg active:scale-95 transition cursor-pointer">+$500</button>
        </div>

        <!-- Utility & Deal Buttons -->
        <div class="flex items-center gap-2 justify-end flex-wrap">
          <button id="bjClearBetBtn" type="button" class="px-3.5 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 border border-zinc-700 text-zinc-200 font-bold text-xs cursor-pointer">Clear Bet</button>
          <button id="bjRebetBtn" type="button" class="px-3.5 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 border border-zinc-700 text-amber-200 font-bold text-xs cursor-pointer">Rebet</button>
          <button id="bjAllInBtn" type="button" class="px-3.5 py-2.5 rounded-xl bg-amber-900/60 hover:bg-amber-800/80 border border-amber-500/40 text-amber-300 font-bold text-xs cursor-pointer">All-In</button>
          <button id="bjDealBtn" type="button" class="btn-gold-shimmer px-8 py-2.5 rounded-xl text-zinc-950 font-extrabold text-sm tracking-wider shadow-lg active:scale-95 cursor-pointer disabled:opacity-40 disabled:cursor-not-allowed">
            DEAL
          </button>
        </div>
      </div>

      <!-- Playing Phase Controls -->
      <div id="bjActionControls" class="hidden flex-wrap items-center justify-center gap-2.5 sm:gap-3">
        <button id="bjHitBtn" type="button" class="flex-1 sm:flex-none px-7 py-3 rounded-xl bg-gradient-to-b from-emerald-500 to-emerald-700 hover:from-emerald-400 hover:to-emerald-600 text-white font-extrabold text-sm shadow-lg border border-emerald-300/30 active:scale-95 transition cursor-pointer">
          Hit
        </button>
        <button id="bjStandBtn" type="button" class="flex-1 sm:flex-none px-7 py-3 rounded-xl bg-gradient-to-b from-red-600 to-red-800 hover:from-red-500 hover:to-red-700 text-white font-extrabold text-sm shadow-lg border border-red-400/30 active:scale-95 transition cursor-pointer">
          Stand
        </button>
        <button id="bjDoubleBtn" type="button" class="flex-1 sm:flex-none px-6 py-3 rounded-xl bg-gradient-to-b from-amber-400 to-amber-600 hover:from-amber-300 hover:to-amber-500 text-zinc-950 font-extrabold text-sm shadow-lg active:scale-95 transition cursor-pointer disabled:opacity-40 disabled:cursor-not-allowed">
          Double Down
        </button>
        <button id="bjSplitBtn" type="button" class="flex-1 sm:flex-none px-6 py-3 rounded-xl bg-gradient-to-b from-indigo-500 to-indigo-700 hover:from-indigo-400 hover:to-indigo-600 text-white font-extrabold text-sm shadow-lg border border-indigo-300/30 active:scale-95 transition cursor-pointer disabled:opacity-40 disabled:cursor-not-allowed">
          Split
        </button>
      </div>

      <!-- Round Complete Controls -->
      <div id="bjRoundControls" class="hidden items-center justify-between gap-3 flex-wrap">
        <div class="text-xs sm:text-sm text-zinc-300 flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-amber-400"></span>
          <span id="bjRoundSummary">Round complete.</span>
        </div>
        <button id="bjNewHandBtn" type="button" class="btn-gold-shimmer px-7 py-2.5 rounded-xl text-zinc-950 font-extrabold text-sm shadow-lg active:scale-95 cursor-pointer">
          New Hand
        </button>
      </div>
    </section>
  </main>

  <!-- =====================================================================
       SCREEN 5: EUROPEAN ROULETTE GAME STAGE
       ===================================================================== -->
  <main id="screenRoulette" class="screen hidden-screen flex-1 w-full max-w-6xl mx-auto px-2 sm:px-4 py-3 sm:py-5 flex flex-col justify-between gap-3 z-10 relative">
    <!-- Top Info Ribbon: Rule + History -->
    <div class="flex flex-wrap items-center justify-between gap-2 bg-black/50 border border-amber-400/25 rounded-2xl px-4 py-2">
      <div class="flex items-center gap-2 text-xs text-amber-200 font-semibold">
        <span>🎡</span>
        <span>European Single-Zero Roulette • Straight Up pays 35:1</span>
      </div>
      <div class="flex items-center gap-1.5 flex-wrap">
        <span class="text-[10px] uppercase tracking-wider text-zinc-400 font-bold mr-1">History:</span>
        <div id="rlHistory" class="flex items-center gap-1 min-h-[24px]">
          <span class="text-[11px] text-zinc-500 italic">No spins yet</span>
        </div>
      </div>
    </div>

    <!-- Main Roulette Felt Grid: Wheel + Betting Board -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 items-center bg-gradient-to-b from-[#0e422c] to-[#072619] border-2 border-[#5c3a28] rounded-3xl p-3 sm:p-5 shadow-2xl">
      <!-- Left: Canvas Wheel & Result Callout -->
      <div class="lg:col-span-5 flex flex-col items-center justify-center relative">
        <div class="relative w-full max-w-[320px] aspect-square flex items-center justify-center">
          <canvas id="rlWheelCanvas" class="w-full h-full rounded-full drop-shadow-[0_12px_28px_rgba(0,0,0,0.75)]"></canvas>
          <!-- Center Win Callout Overlay -->
          <div id="rlCenterBadge" class="absolute w-20 h-20 rounded-full bg-gradient-to-b from-zinc-900 to-black border-2 border-amber-400/80 shadow-xl flex flex-col items-center justify-center pointer-events-none">
            <span class="text-[9px] uppercase tracking-widest text-amber-300 font-bold">Last</span>
            <span id="rlLastNumber" class="font-display text-2xl font-extrabold text-white">—</span>
          </div>
        </div>
        <div id="rlStatusBanner" class="mt-3 px-4 py-1.5 rounded-full bg-black/60 border border-amber-400/35 text-xs sm:text-sm font-bold text-emerald-100 text-center max-w-xs">
          Select a chip &amp; place your bets
        </div>
      </div>

      <!-- Right: Interactive Betting Board -->
      <div class="lg:col-span-7 flex flex-col gap-2 w-full overflow-x-auto pb-1">
        <div class="min-w-[460px] flex flex-col gap-1.5">
          <!-- Main Numbers Grid (0 + 1..36 + 2:1 Columns) -->
          <div class="grid grid-cols-14 gap-1" style="grid-template-columns: 44px repeat(12, minmax(0, 1fr)) 46px;" id="rlNumberGrid">
            <!-- Populated dynamically by JS -->
          </div>

          <!-- Dozens Row -->
          <div class="grid gap-1" style="grid-template-columns: 44px repeat(3, minmax(0, 1fr)) 46px;">
            <div></div>
            <button data-rl-bet="dozen1" class="rl-cell rl-outside">1st 12 <span class="ml-1 text-[9px] text-amber-300/80">2:1</span></button>
            <button data-rl-bet="dozen2" class="rl-cell rl-outside">2nd 12 <span class="ml-1 text-[9px] text-amber-300/80">2:1</span></button>
            <button data-rl-bet="dozen3" class="rl-cell rl-outside">3rd 12 <span class="ml-1 text-[9px] text-amber-300/80">2:1</span></button>
            <div></div>
          </div>

          <!-- Outside Even-Money Bets Row -->
          <div class="grid gap-1" style="grid-template-columns: 44px repeat(6, minmax(0, 1fr)) 46px;">
            <div></div>
            <button data-rl-bet="low" class="rl-cell rl-outside">1–18</button>
            <button data-rl-bet="even" class="rl-cell rl-outside">EVEN</button>
            <button data-rl-bet="red" class="rl-cell rl-red">RED</button>
            <button data-rl-bet="black" class="rl-cell rl-black">BLACK</button>
            <button data-rl-bet="odd" class="rl-cell rl-outside">ODD</button>
            <button data-rl-bet="high" class="rl-cell rl-outside">19–36</button>
            <div></div>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom Controls Dock for Roulette -->
    <section class="w-full bg-zinc-950/90 border border-zinc-800 rounded-2xl p-3 sm:p-4 shadow-2xl flex flex-col lg:flex-row items-stretch lg:items-center justify-between gap-3">
      <!-- Chip Denomination Selector -->
      <div class="flex items-center justify-center sm:justify-start gap-2 flex-wrap">
        <span class="text-[11px] uppercase tracking-wider text-zinc-400 font-bold mr-1">Chip:</span>
        <button type="button" data-rl-chip="10" class="rl-chip-sel px-3.5 py-2 rounded-full bg-blue-700 border-2 border-dashed border-white text-white font-extrabold text-xs shadow-lg cursor-pointer transition">$10</button>
        <button type="button" data-rl-chip="25" class="rl-chip-sel px-3.5 py-2 rounded-full bg-emerald-600 border-2 border-dashed border-white text-white font-extrabold text-xs shadow-lg cursor-pointer transition">$25</button>
        <button type="button" data-rl-chip="50" class="rl-chip-sel px-3.5 py-2 rounded-full bg-red-700 border-2 border-dashed border-white text-white font-extrabold text-xs shadow-lg cursor-pointer transition">$50</button>
        <button type="button" data-rl-chip="100" class="rl-chip-sel px-3.5 py-2 rounded-full bg-zinc-900 border-2 border-dashed border-amber-300 text-amber-300 font-extrabold text-xs shadow-lg cursor-pointer transition">$100</button>
        <button type="button" data-rl-chip="250" class="rl-chip-sel px-3.5 py-2 rounded-full bg-amber-600 border-2 border-dashed border-white text-zinc-950 font-extrabold text-xs shadow-lg cursor-pointer transition">$250</button>
        <button type="button" data-rl-chip="500" class="rl-chip-sel px-3.5 py-2 rounded-full bg-purple-700 border-2 border-dashed border-amber-200 text-white font-extrabold text-xs shadow-lg cursor-pointer transition">$500</button>
        <button type="button" data-rl-chip="1000" class="rl-chip-sel px-3.5 py-2 rounded-full bg-emerald-700 border-2 border-dashed border-amber-200 text-white font-extrabold text-xs shadow-lg cursor-pointer transition">$1,000</button>
      </div>

      <!-- Total Bet & Action Buttons -->
      <div class="flex items-center justify-between sm:justify-end gap-2 flex-wrap">
        <div class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-black/60 border border-amber-400/35 text-xs">
          <span class="text-zinc-400 font-semibold">Total Bet:</span>
          <span id="rlTotalBet" class="font-extrabold text-amber-300 text-sm">$0</span>
        </div>
        <button id="rlBtnClear" class="px-3.5 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 border border-zinc-700 text-zinc-200 font-bold text-xs cursor-pointer">Clear Bets</button>
        <button id="rlBtnRebet" class="px-3.5 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 border border-zinc-700 text-amber-200 font-bold text-xs cursor-pointer">Rebet Last</button>
        <button id="rlBtnSpin" class="btn-gold-shimmer px-8 py-2.5 rounded-xl text-zinc-950 font-extrabold text-sm tracking-wider shadow-lg active:scale-95 cursor-pointer disabled:opacity-40 disabled:cursor-not-allowed">
          SPIN
        </button>
      </div>
    </section>
  </main>

  <div id="rankingsModal" class="hidden fixed inset-0 z-50 modal-backdrop flex items-center justify-center p-4">
    <div class="bg-zinc-900 border border-amber-500/40 rounded-2xl max-w-lg w-full max-h-[85vh] overflow-y-auto shadow-2xl p-5">
      <div class="flex items-center justify-between pb-3 border-b border-zinc-800 mb-3">
        <h2 class="font-display text-xl font-bold text-amber-300">Poker Hand Rankings</h2>
        <button id="btnCloseRankings" class="w-8 h-8 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-zinc-300 flex items-center justify-center cursor-pointer">✕</button>
      </div>
      <div class="space-y-2 text-xs sm:text-sm">
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/70"><span class="font-bold text-amber-300">1. Royal Flush</span><span class="text-zinc-300">A K Q J 10 (same suit)</span></div>
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/40"><span class="font-bold text-white">2. Straight Flush</span><span class="text-zinc-300">5 consecutive cards, same suit</span></div>
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/70"><span class="font-bold text-white">3. Four of a Kind</span><span class="text-zinc-300">4 cards of the same rank</span></div>
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/40"><span class="font-bold text-white">4. Full House</span><span class="text-zinc-300">3 of a kind + a pair</span></div>
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/70"><span class="font-bold text-white">5. Flush</span><span class="text-zinc-300">Any 5 cards of the same suit</span></div>
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/40"><span class="font-bold text-white">6. Straight</span><span class="text-zinc-300">5 consecutive cards, mixed suits</span></div>
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/70"><span class="font-bold text-white">7. Three of a Kind</span><span class="text-zinc-300">3 cards of the same rank</span></div>
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/40"><span class="font-bold text-white">8. Two Pair</span><span class="text-zinc-300">2 different pairs</span></div>
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/70"><span class="font-bold text-white">9. One Pair</span><span class="text-zinc-300">2 cards of the same rank</span></div>
        <div class="flex justify-between p-2 rounded-lg bg-zinc-800/40"><span class="font-bold text-white">10. High Card</span><span class="text-zinc-300">Highest card plays</span></div>
      </div>
    </div>
  </div>

  <!-- Game Over / Rebuy Modal -->
  <div id="gameOverModal" class="hidden fixed inset-0 z-50 modal-backdrop flex items-center justify-center p-4">
    <div class="bg-zinc-900 border border-amber-500/50 rounded-2xl max-w-sm w-full p-6 text-center shadow-2xl">
      <div class="text-4xl mb-2" id="gameOverEmoji">🏆</div>
      <h2 class="font-display text-2xl font-bold text-amber-300 mb-2" id="gameOverTitle">Game Over</h2>
      <p class="text-sm text-zinc-300 mb-5" id="gameOverMsg">You ran out of chips! Ready to rebuy and take back the table?</p>
      <button id="btnRebuy" class="w-full py-3 rounded-xl bg-gradient-to-b from-amber-400 to-amber-600 hover:from-amber-300 hover:to-amber-500 text-zinc-950 font-extrabold text-sm shadow-lg cursor-pointer">
        Rebuy ($1,000) & Play Again
      </button>
    </div>
  </div>

  <script>
    /* =========================================================================
       SOUND ENGINE (Web Audio API — no external files required)
       ========================================================================= */
    const Sound = (() => {
      let ctx = null;
      let enabled = true;

      function ensureCtx() {
        if (!ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) ctx = new AudioCtx();
        }
        if (ctx && ctx.state === 'suspended') {
          ctx.resume().catch(() => {});
        }
      }

      function toggle() {
        enabled = !enabled;
        return enabled;
      }

      function playCard() {
        if (!enabled) return;
        ensureCtx();
        if (!ctx) return;
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(620, now);
        osc.frequency.exponentialRampToValueAtTime(180, now + 0.06);
        gain.gain.setValueAtTime(0.12, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.07);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 0.075);
      }

      function playChip() {
        if (!enabled) return;
        ensureCtx();
        if (!ctx) return;
        const now = ctx.currentTime;
        [1400, 1950].forEach((freq, idx) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(freq, now + idx * 0.03);
          gain.gain.setValueAtTime(0.08, now + idx * 0.03);
          gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.03 + 0.06);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now + idx * 0.03);
          osc.stop(now + idx * 0.03 + 0.065);
        });
      }

      function playFold() {
        if (!enabled) return;
        ensureCtx();
        if (!ctx) return;
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(240, now);
        osc.frequency.exponentialRampToValueAtTime(110, now + 0.12);
        gain.gain.setValueAtTime(0.1, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.13);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 0.14);
      }

      function playWin() {
        if (!enabled) return;
        ensureCtx();
        if (!ctx) return;
        const now = ctx.currentTime;
        [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(freq, now + i * 0.08);
          gain.gain.setValueAtTime(0.1, now + i * 0.08);
          gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.08 + 0.3);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now + i * 0.08);
          osc.stop(now + i * 0.08 + 0.32);
        });
      }

      function playDailyBonus() {
        if (!enabled) return;
        ensureCtx();
        if (!ctx) return;
        const now = ctx.currentTime;
        [587.33, 783.99, 987.77, 1174.66, 1567.98].forEach((freq, i) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(freq, now + i * 0.07);
          gain.gain.setValueAtTime(0.11, now + i * 0.07);
          gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.07 + 0.35);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now + i * 0.07);
          osc.stop(now + i * 0.07 + 0.36);
        });
      }

      return { toggle, playCard, playChip, playFold, playWin, playDailyBonus };
    })();

    // Web Audio tick/clack helper for Roulette wheel
    const RouletteSound = (() => {
      let ctx = null;
      function playTick(pitch = 900) {
        try {
          if (!ctx) {
            const AC = window.AudioContext || window.webkitAudioContext;
            if (AC) ctx = new AC();
          }
          if (!ctx) return;
          if (ctx.state === 'suspended') ctx.resume().catch(() => {});
          const now = ctx.currentTime;
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(pitch, now);
          osc.frequency.exponentialRampToValueAtTime(220, now + 0.025);
          gain.gain.setValueAtTime(0.06, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.03);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now);
          osc.stop(now + 0.035);
        } catch (e) {}
      }
      return { playTick };
    })();

    /* =========================================================================
       PERSISTENT BANKROLL & DAILY +500 CHIPS (RESETS 7:00 AM LOCAL TIME)
       ========================================================================= */
    const STORAGE_CHIPS_KEY = 'velvet_crown_chips_v1';
    const STORAGE_DAILY_KEY = 'velvet_crown_daily_window_v1';
    const DEFAULT_STARTING_CHIPS = 1500;
    const DAILY_BONUS_AMOUNT = 500;

    function loadBankroll() {
      const saved = localStorage.getItem(STORAGE_CHIPS_KEY);
      if (saved === null) {
        localStorage.setItem(STORAGE_CHIPS_KEY, String(DEFAULT_STARTING_CHIPS));
        return DEFAULT_STARTING_CHIPS;
      }
      const parsed = parseInt(saved, 10);
      return Number.isFinite(parsed) && parsed >= 0 ? parsed : DEFAULT_STARTING_CHIPS;
    }

    function saveBankroll(amount) {
      const clean = Math.max(0, Math.floor(amount));
      localStorage.setItem(STORAGE_CHIPS_KEY, String(clean));
      document.getElementById('globalBalance').textContent = `$${clean.toLocaleString()}`;
    }

    /**
     * Returns the current active 7:00 AM reset window key ("YYYY-MM-DD").
     * If local time >= 07:00 today, window is today's date.
     * If local time < 07:00 today, window is yesterday's date.
     */
    function getActiveResetWindowKey() {
      const now = new Date();
      const windowDate = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      if (now.getHours() < 7) {
        windowDate.setDate(windowDate.getDate() - 1);
      }
      const y = windowDate.getFullYear();
      const m = String(windowDate.getMonth() + 1).padStart(2, '0');
      const d = String(windowDate.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function getNextResetTimestamp() {
      const now = new Date();
      const next = new Date(now.getFullYear(), now.getMonth(), now.getDate(), 7, 0, 0, 0);
      if (now.getTime() >= next.getTime()) {
        next.setDate(next.getDate() + 1);
      }
      return next.getTime();
    }

    function isDailyBonusAvailable() {
      return localStorage.getItem(STORAGE_DAILY_KEY) !== getActiveResetWindowKey();
    }

    function formatCountdown(ms) {
      const totalSec = Math.max(0, Math.floor(ms / 1000));
      const h = String(Math.floor(totalSec / 3600)).padStart(2, '0');
      const m = String(Math.floor((totalSec % 3600) / 60)).padStart(2, '0');
      const s = String(totalSec % 60).padStart(2, '0');
      return `${h}:${m}:${s}`;
    }

    function updateDailyBonusUI() {
      const available = isDailyBonusAvailable();
      const btnClaim = document.getElementById('btnClaimDaily');
      const countdownEl = document.getElementById('dailyCountdown');
      const labelEl = document.getElementById('dailyStatusLabel');
      const headerDailyText = document.getElementById('headerDailyText');

      if (available) {
        labelEl.textContent = 'Reward Available';
        countdownEl.textContent = 'Ready to claim!';
        countdownEl.className = 'text-sm sm:text-base font-extrabold text-emerald-300 font-mono';
        btnClaim.disabled = false;
        btnClaim.textContent = 'Claim +500';
        btnClaim.className = 'px-5 py-2.5 rounded-xl bg-gradient-to-b from-emerald-500 to-emerald-700 hover:from-emerald-400 hover:to-emerald-600 text-white font-bold text-sm shadow-lg active:scale-95 transition cursor-pointer whitespace-nowrap';
        headerDailyText.textContent = '+500 Ready';
      } else {
        const remaining = getNextResetTimestamp() - Date.now();
        const formatted = formatCountdown(remaining);
        labelEl.textContent = 'Next Reset (7:00 AM)';
        countdownEl.textContent = formatted;
        countdownEl.className = 'text-sm sm:text-base font-extrabold text-amber-300 font-mono';
        btnClaim.disabled = true;
        btnClaim.textContent = 'Claimed';
        btnClaim.className = 'px-5 py-2.5 rounded-xl bg-zinc-800 border border-zinc-700 text-zinc-400 font-bold text-sm cursor-not-allowed whitespace-nowrap';
        headerDailyText.textContent = `🎁 ${formatted}`;
      }
    }

    function showBonusToast(text) {
      const toast = document.createElement('div');
      toast.textContent = text;
      toast.className = 'fixed top-20 left-1/2 z-50 px-5 py-2 rounded-full bg-amber-400 text-zinc-950 font-extrabold text-base shadow-2xl pointer-events-none bonus-toast-anim';
      document.body.appendChild(toast);
      setTimeout(() => toast.remove(), 1900);
    }

    function claimDailyBonus() {
      if (!isDailyBonusAvailable()) return;
      localStorage.setItem(STORAGE_DAILY_KEY, getActiveResetWindowKey());
      const newBal = loadBankroll() + DAILY_BONUS_AMOUNT;
      saveBankroll(newBal);
      // Sync live poker seat if loaded
      state.players[0].chips = newBal;
      if (state.phase === 'idle' || state.phase === 'showdown') {
        updateUI();
      }
      Sound.playDailyBonus();
      showBonusToast('+500 Free Chips!');
      updateDailyBonusUI();
    }

    // Tick daily countdown every second
    setInterval(updateDailyBonusUI, 1000);

    // Populate floating background suit particles
    (function initSuitParticles() {
      const layer = document.getElementById('suitBgLayer');
      const icons = ['♠', '♥', '♦', '♣'];
      for (let i = 0; i < 16; i++) {
        const el = document.createElement('span');
        el.className = 'floating-suit';
        el.textContent = icons[i % icons.length];
        el.style.left = `${(i * 6.4 + Math.random() * 4) % 98}%`;
        el.style.fontSize = `${18 + Math.random() * 24}px`;
        el.style.animationDuration = `${14 + Math.random() * 14}s`;
        el.style.animationDelay = `-${Math.random() * 18}s`;
        layer.appendChild(el);
      }
    })();

    /* =========================================================================
       SCREEN NAVIGATION (MENU <-> MODES <-> POKER / BLACKJACK / ROULETTE)
       ========================================================================= */
    function showScreen(screenId) {
      ['screenMenu', 'screenModes', 'screenPoker', 'screenBlackjack', 'screenRoulette'].forEach(id => {
        const el = document.getElementById(id);
        if (id === screenId) el.classList.remove('hidden-screen');
        else el.classList.add('hidden-screen');
      });

      const onPoker = screenId === 'screenPoker';
      const onBlackjack = screenId === 'screenBlackjack';
      const onRoulette = screenId === 'screenRoulette';
      const inGame = onPoker || onBlackjack || onRoulette;

      document.getElementById('headerPokerStats').classList.toggle('hidden', !onPoker);
      document.getElementById('headerPokerStats').classList.toggle('md:flex', onPoker);
      document.getElementById('btnLeaveTable').classList.toggle('hidden', !inGame);
      document.getElementById('btnLeaveTable').classList.toggle('flex', inGame);
      document.getElementById('btnHandRankings').classList.toggle('hidden', !onPoker);
      document.getElementById('btnHandRankings').classList.toggle('flex', onPoker);

      if (onPoker) {
        // Sync human chips with persistent bankroll
        state.players[0].chips = loadBankroll();
        updateUI();
      } else if (onBlackjack) {
        clearTimeout(state.aiTimer);
        bjInitScreen();
      } else if (onRoulette) {
        clearTimeout(state.aiTimer);
        clearTimeout(bjState.timer);
        rlInitScreen();
      } else {
        clearTimeout(state.aiTimer);
        clearTimeout(bjState.timer);
        saveBankroll(loadBankroll());
      }
    }

    /* =========================================================================
       CARDS & DECK UTILITIES
       ========================================================================= */
    const SUITS = [
      { key: 's', symbol: '♠', color: 'text-zinc-900' },
      { key: 'h', symbol: '♥', color: 'text-red-600' },
      { key: 'd', symbol: '♦', color: 'text-red-600' },
      { key: 'c', symbol: '♣', color: 'text-zinc-900' }
    ];
    const RANKS = [
      { val: 2, label: '2' }, { val: 3, label: '3' }, { val: 4, label: '4' },
      { val: 5, label: '5' }, { val: 6, label: '6' }, { val: 7, label: '7' },
      { val: 8, label: '8' }, { val: 9, label: '9' }, { val: 10, label: '10' },
      { val: 11, label: 'J' }, { val: 12, label: 'Q' }, { val: 13, label: 'K' },
      { val: 14, label: 'A' }
    ];

    function createDeck() {
      const deck = [];
      for (const s of SUITS) {
        for (const r of RANKS) {
          deck.push({
            id: `${r.label}${s.key}`,
            rank: r.val,
            label: r.label,
            suit: s.key,
            symbol: s.symbol,
            color: s.color
          });
        }
      }
      // Fisher-Yates shuffle
      for (let i = deck.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [deck[i], deck[j]] = [deck[j], deck[i]];
      }
      return deck;
    }

    function cardKey(card) {
      if (!card) return '';
      return card.id || `${card.label ?? card.rank}${card.suit}`;
    }

    function renderCardHTML(card, { hidden = false, isCommunity = false, highlight = false, hoverGlow = false, animate = false } = {}) {
      const baseClasses = [
        'playing-card',
        isCommunity ? 'community-card' : '',
        hidden ? 'card-back' : '',
        highlight ? 'winner-glow' : '',
        hoverGlow ? 'best5-hover-glow' : '',
        animate ? 'card-deal-anim' : ''
      ].join(' ');

      if (hidden) {
        return `<div class="${baseClasses}"></div>`;
      }

      const key = cardKey(card);
      return `
        <div class="${baseClasses}" data-card-key="${key}">
          <div class="flex items-center justify-between leading-none ${card.color}">
            <span class="text-[11px] sm:text-xs font-extrabold">${card.label}</span>
            <span class="text-[10px] sm:text-xs">${card.symbol}</span>
          </div>
          <div class="self-center text-lg sm:text-2xl leading-none ${card.color}">${card.symbol}</div>
          <div class="flex items-center justify-between leading-none rotate-180 ${card.color}">
            <span class="text-[11px] sm:text-xs font-extrabold">${card.label}</span>
            <span class="text-[10px] sm:text-xs">${card.symbol}</span>
          </div>
        </div>
      `;
    }

    /* =========================================================================
       5-CARD POKER HAND EVALUATOR (Evaluates best 5 of up to 7 cards)
       ========================================================================= */
    function getCombinations(arr, k) {
      const results = [];
      function helper(start, combo) {
        if (combo.length === k) {
          results.push(combo.slice());
          return;
        }
        for (let i = start; i < arr.length; i++) {
          combo.push(arr[i]);
          helper(i + 1, combo);
          combo.pop();
        }
      }
      helper(0, []);
      return results;
    }

    function evaluate5(cards) {
      const ranks = cards.map(c => c.rank).sort((a, b) => b - a);
      const suits = cards.map(c => c.suit);
      const isFlush = suits.every(s => s === suits[0]);

      // Count frequencies
      const counts = {};
      for (const r of ranks) counts[r] = (counts[r] || 0) + 1;
      const groups = Object.entries(counts)
        .map(([rank, count]) => ({ rank: Number(rank), count }))
        .sort((a, b) => b.count - a.count || b.rank - a.rank);

      // Straight check
      const uniqueRanks = [...new Set(ranks)];
      let isStraight = false;
      let straightHigh = 0;
      if (uniqueRanks.length === 5) {
        if (uniqueRanks[0] - uniqueRanks[4] === 4) {
          isStraight = true;
          straightHigh = uniqueRanks[0];
        } else if (
          uniqueRanks[0] === 14 && uniqueRanks[1] === 5 &&
          uniqueRanks[2] === 4 && uniqueRanks[3] === 3 && uniqueRanks[4] === 2
        ) {
          isStraight = true;
          straightHigh = 5; // Wheel A-2-3-4-5
        }
      }

      // Rank categories: 8=SF/RF, 7=4K, 6=FH, 5=Flush, 4=Straight, 3=3K, 2=2P, 1=1P, 0=High
      if (isFlush && isStraight) {
        return {
          cat: 8,
          tiebreak: [straightHigh],
          name: straightHigh === 14 ? 'Royal Flush' : 'Straight Flush'
        };
      }
      if (groups[0].count === 4) {
        return { cat: 7, tiebreak: [groups[0].rank, groups[1].rank], name: 'Four of a Kind' };
      }
      if (groups[0].count === 3 && groups[1].count === 2) {
        return { cat: 6, tiebreak: [groups[0].rank, groups[1].rank], name: 'Full House' };
      }
      if (isFlush) {
        return { cat: 5, tiebreak: ranks, name: 'Flush' };
      }
      if (isStraight) {
        return { cat: 4, tiebreak: [straightHigh], name: 'Straight' };
      }
      if (groups[0].count === 3) {
        const kickers = groups.slice(1).map(g => g.rank);
        return { cat: 3, tiebreak: [groups[0].rank, ...kickers], name: 'Three of a Kind' };
      }
      if (groups[0].count === 2 && groups[1].count === 2) {
        const pairHigh = Math.max(groups[0].rank, groups[1].rank);
        const pairLow = Math.min(groups[0].rank, groups[1].rank);
        return { cat: 2, tiebreak: [pairHigh, pairLow, groups[2].rank], name: 'Two Pair' };
      }
      if (groups[0].count === 2) {
        const kickers = groups.slice(1).map(g => g.rank);
        return { cat: 1, tiebreak: [groups[0].rank, ...kickers], name: 'One Pair' };
      }
      return { cat: 0, tiebreak: ranks, name: 'High Card' };
    }

    function compareEval(a, b) {
      if (a.cat !== b.cat) return a.cat - b.cat;
      for (let i = 0; i < Math.max(a.tiebreak.length, b.tiebreak.length); i++) {
        const diff = (a.tiebreak[i] || 0) - (b.tiebreak[i] || 0);
        if (diff !== 0) return diff;
      }
      return 0;
    }

    function evaluateBestHand(cards) {
      if (!Array.isArray(cards) || cards.length === 0) {
        return { cat: 0, tiebreak: [0], name: 'No Cards', best5: [] };
      }
      if (cards.length < 5) {
        // Quick pre-flop helper using exact card objects
        if (cards.length === 2) {
          const sorted = [...cards].sort((a, b) => b.rank - a.rank);
          if (sorted[0].rank === sorted[1].rank) {
            return { cat: 1, tiebreak: [sorted[0].rank], name: `Pocket Pair (${sorted[0].label}s)`, best5: sorted };
          }
          const hi = sorted[0];
          const hiName = hi.rank === 14 ? 'Ace' : hi.rank === 13 ? 'King' : hi.rank === 12 ? 'Queen' : hi.rank === 11 ? 'Jack' : hi.label;
          return { cat: 0, tiebreak: [hi.rank], name: `${hiName} High`, best5: sorted };
        }
        return { cat: 0, tiebreak: [0], name: 'High Card', best5: cards };
      }
      const combos = getCombinations(cards, 5);
      let best = null;
      for (const c of combos) {
        const ev = evaluate5(c);
        if (!best || compareEval(ev, best) > 0) {
          best = { ...ev, best5: c };
        }
      }
      return best;
    }

    function evaluate7CardHand(cards7) {
      const uniqueByKey = [];
      const seen = new Set();
      for (const c of cards7 || []) {
        const k = cardKey(c);
        if (k && !seen.has(k)) {
          seen.add(k);
          uniqueByKey.push(c);
        }
      }
      return evaluateBestHand(uniqueByKey);
    }

    /* =========================================================================
       GAME STATE & CONSTANTS
       ========================================================================= */
    const SMALL_BLIND = 10;
    const BIG_BLIND = 20;
    const STARTING_CHIPS = 1000;

    const state = {
      players: [
        { id: 0, name: 'You', isHuman: true, chips: loadBankroll(), hole: [], bet: 0, folded: false, allIn: false, acted: false, style: 'human', statusText: 'Ready' },
        { id: 1, name: 'Elena', isHuman: false, chips: STARTING_CHIPS, hole: [], bet: 0, folded: false, allIn: false, acted: false, style: 'balanced', statusText: 'Balanced' },
        { id: 2, name: 'Marcus', isHuman: false, chips: STARTING_CHIPS, hole: [], bet: 0, folded: false, allIn: false, acted: false, style: 'tight', statusText: 'Tight' },
        { id: 3, name: 'Viktor', isHuman: false, chips: STARTING_CHIPS, hole: [], bet: 0, folded: false, allIn: false, acted: false, style: 'aggressive', statusText: 'Aggressive' }
      ],
      deck: [],
      community: [],
      deckCommunity: [],
      pot: 0,
      currentBet: 0,
      minRaise: BIG_BLIND,
      dealerIdx: 0,
      turnIdx: 0,
      phase: 'idle', // idle | preflop | flop | turn | river | showdown
      handNum: 0,
      winningIds: [],
      winningBest5Keys: new Set(),
      hoverBest5Keys: new Set(),
      showAllCards: false,
      aiTimer: null
    };

    /* =========================================================================
       DOM ELEMENTS
       ========================================================================= */
    const elPot = document.getElementById('potDisplay');
    const elCommunity = document.getElementById('communityCards');
    const elTableMsg = document.getElementById('tableMessage');
    const elHandNum = document.getElementById('headerHandNum');
    const elActionControls = document.getElementById('actionControls');
    const elRoundControls = document.getElementById('roundControls');
    const elRoundHint = document.getElementById('roundHintText');
    const elBtnNextHand = document.getElementById('btnNextHand');
    const elBtnFold = document.getElementById('btnFold');
    const elBtnCall = document.getElementById('btnCall');
    const elBtnRaise = document.getElementById('btnRaise');
    const elRaiseSlider = document.getElementById('raiseSlider');
    const elRaiseLabel = document.getElementById('raiseAmountLabel');
    const elPlayerHandStrength = document.getElementById('playerHandStrength');

    /* =========================================================================
       RENDERING
       ========================================================================= */
    function setMessage(msg) {
      elTableMsg.textContent = msg;
    }

    function updateUI({ animateCards = false } = {}) {
      // Keep persistent bankroll synced with human seat
      saveBankroll(state.players[0].chips);

      elPot.textContent = `$${state.pot.toLocaleString()}`;
      elHandNum.textContent = state.handNum || 1;

      const human = state.players[0];
      const humanEval = (human.hole.length === 2 && !human.folded)
        ? evaluate7CardHand([...human.hole, ...state.community])
        : null;
      const humanBest5Keys = new Set((humanEval?.best5 || []).map(cardKey));

      // Render community cards strictly from state.community
      let commHTML = '';
      for (let i = 0; i < 5; i++) {
        if (state.community[i]) {
          const c = state.community[i];
          const k = cardKey(c);
          const isWinCard = state.phase === 'showdown' && state.winningBest5Keys.has(k);
          const isHoverCard = state.phase !== 'showdown' && state.hoverBest5Keys.has(k);
          commHTML += renderCardHTML(c, {
            isCommunity: true,
            highlight: isWinCard,
            hoverGlow: isHoverCard,
            animate: animateCards && i >= state.community.length - (state.phase === 'flop' ? 3 : 1)
          });
        } else {
          commHTML += `<div class="w-[50px] h-[72px] sm:w-[68px] sm:h-[98px] rounded-lg border-2 border-dashed border-emerald-400/20 bg-black/15"></div>`;
        }
      }
      elCommunity.innerHTML = commHTML;

      // Determine blind positions for badges
      const sbIdx = nextActiveSeat(state.dealerIdx, true);
      const bbIdx = nextActiveSeat(sbIdx, true);

      // Update each seat
      state.players.forEach((p, idx) => {
        const seatEl = document.getElementById(`seat-${idx}`);
        const chipsEl = document.getElementById(`chips-${idx}`);
        const statusEl = document.getElementById(`status-${idx}`);
        const cardsEl = document.getElementById(`cards-${idx}`);
        const betEl = document.getElementById(`bet-${idx}`);
        const badgePosEl = document.getElementById(`badge-pos-${idx}`);

        chipsEl.textContent = `$${p.chips.toLocaleString()}`;
        statusEl.textContent = p.statusText;

        // Status badge color
        statusEl.className = 'text-[9px] sm:text-[10px] font-bold px-2 py-0.5 rounded-full uppercase ';
        if (p.folded) statusEl.className += 'bg-red-900/70 text-red-200';
        else if (p.allIn) statusEl.className += 'bg-amber-500 text-zinc-950';
        else if (state.winningIds.includes(idx)) statusEl.className += 'bg-emerald-500 text-zinc-950';
        else statusEl.className += 'bg-zinc-700/80 text-zinc-200';

        // Active seat highlight
        seatEl.classList.toggle('active-seat', state.phase !== 'idle' && state.phase !== 'showdown' && state.turnIdx === idx);
        seatEl.classList.toggle('opacity-50', p.folded || (p.chips === 0 && p.bet === 0 && state.phase === 'idle'));

        // Position badges (D / SB / BB)
        if (state.phase !== 'idle' && state.players.filter(pl => pl.chips > 0 || pl.bet > 0).length >= 2) {
          if (idx === state.dealerIdx) {
            badgePosEl.textContent = 'D';
            badgePosEl.className = 'text-[9px] px-1.5 py-0.5 rounded-full font-extrabold bg-amber-300 text-zinc-950';
          } else if (idx === sbIdx) {
            badgePosEl.textContent = 'SB';
            badgePosEl.className = 'text-[9px] px-1.5 py-0.5 rounded-full font-extrabold bg-sky-400 text-zinc-950';
          } else if (idx === bbIdx) {
            badgePosEl.textContent = 'BB';
            badgePosEl.className = 'text-[9px] px-1.5 py-0.5 rounded-full font-extrabold bg-purple-400 text-zinc-950';
          } else {
            badgePosEl.className = 'hidden';
          }
        } else {
          badgePosEl.className = 'hidden';
        }

        // Bet bubble
        if (p.bet > 0) {
          betEl.classList.remove('hidden');
          betEl.querySelector('span:last-child').textContent = `$${p.bet}`;
        } else {
          betEl.classList.add('hidden');
        }

        // Cards
        if (p.hole.length === 2) {
          const reveal = p.isHuman || (state.showAllCards && !p.folded);
          const isWinSeat = state.winningIds.includes(idx);
          cardsEl.innerHTML = p.hole.map(c => {
            const k = cardKey(c);
            const highlight = reveal && state.phase === 'showdown' && isWinSeat && state.winningBest5Keys.has(k);
            const hoverGlow = p.isHuman && state.phase !== 'showdown' && state.hoverBest5Keys.has(k);
            return renderCardHTML(c, {
              hidden: !reveal,
              highlight,
              hoverGlow,
              animate: animateCards && state.phase === 'preflop'
            });
          }).join('');
        } else {
          cardsEl.innerHTML = '';
        }
      });

      // Player Hand Strength indicator (exact evaluated hand from hole + visible community)
      if (humanEval) {
        elPlayerHandStrength.textContent = humanEval.name;
        elPlayerHandStrength.title = `Best 5: ${(humanEval.best5 || []).map(c => `${c.label}${c.symbol}`).join(' ')}`;
        elPlayerHandStrength.classList.remove('hidden');
        elPlayerHandStrength.onmouseenter = () => {
          state.hoverBest5Keys = humanBest5Keys;
          updateUI();
        };
        elPlayerHandStrength.onmouseleave = () => {
          state.hoverBest5Keys = new Set();
          updateUI();
        };
      } else {
        state.hoverBest5Keys = new Set();
        elPlayerHandStrength.classList.add('hidden');
        elPlayerHandStrength.onmouseenter = null;
        elPlayerHandStrength.onmouseleave = null;
      }

      // Controls visibility
      const isHumanTurn = state.phase !== 'idle' && state.phase !== 'showdown' && state.turnIdx === 0 && !human.folded && !human.allIn;
      if (isHumanTurn) {
        elActionControls.classList.remove('hidden');
        elActionControls.classList.add('flex');
        elRoundControls.classList.add('hidden');
        syncHumanBetControls();
      } else {
        elActionControls.classList.add('hidden');
        elActionControls.classList.remove('flex');
        elRoundControls.classList.remove('hidden');
        if (state.phase === 'idle' || state.phase === 'showdown') {
          elBtnNextHand.disabled = false;
          elBtnNextHand.classList.remove('opacity-50');
          elBtnNextHand.textContent = state.handNum === 0 ? 'Deal Hand' : 'Next Hand';
          elRoundHint.textContent = state.phase === 'showdown' ? 'Hand complete. Click Next Hand to keep playing.' : 'Ready to deal a new hand.';
        } else {
          elBtnNextHand.disabled = true;
          elBtnNextHand.classList.add('opacity-50');
          elRoundHint.textContent = `${state.players[state.turnIdx].name} is thinking...`;
        }
      }
    }

    function syncHumanBetControls() {
      const p = state.players[0];
      const toCall = Math.max(0, state.currentBet - p.bet);
      elBtnCall.textContent = toCall === 0 ? 'Check' : (toCall >= p.chips ? `Call All-In ($${p.chips})` : `Call $${toCall}`);

      const minTotalRaise = Math.min(p.chips + p.bet, state.currentBet + state.minRaise);
      const maxTotalRaise = p.chips + p.bet;
      const canRaise = p.chips > toCall;

      elRaiseSlider.disabled = !canRaise;
      elBtnRaise.disabled = !canRaise;
      if (canRaise) {
        elRaiseSlider.min = minTotalRaise;
        elRaiseSlider.max = maxTotalRaise;
        elRaiseSlider.value = Math.max(minTotalRaise, Math.min(maxTotalRaise, Number(elRaiseSlider.value) || minTotalRaise));
        updateRaiseLabel();
        elBtnRaise.classList.remove('opacity-40');
      } else {
        elBtnRaise.textContent = 'Raise';
        elRaiseLabel.textContent = '—';
        elBtnRaise.classList.add('opacity-40');
      }
    }

    function updateRaiseLabel() {
      const val = Number(elRaiseSlider.value);
      const p = state.players[0];
      elRaiseLabel.textContent = `$${val}`;
      elBtnRaise.textContent = val >= p.chips + p.bet ? `All-In $${val}` : (state.currentBet === 0 ? `Bet $${val}` : `Raise to $${val}`);
    }

    /* =========================================================================
       CORE POKER FLOW
       ========================================================================= */
    function nextActiveSeat(fromIdx, includeAllIn = false) {
      for (let step = 1; step <= state.players.length; step++) {
        const idx = (fromIdx + step) % state.players.length;
        const p = state.players[idx];
        if (!p.folded && p.chips > 0) return idx;
        if (includeAllIn && !p.folded && p.allIn) return idx;
      }
      return fromIdx;
    }

    function activePlayers() {
      return state.players.filter(p => !p.folded);
    }

    function playersWhoCanAct() {
      return state.players.filter(p => !p.folded && !p.allIn && p.chips > 0);
    }

    function startNewHand() {
      clearTimeout(state.aiTimer);
      // Check if human is busted
      if (state.players[0].chips <= 0) {
        showGameOver(false);
        return;
      }
      // Refill busted AI check / victory check
      const aliveAI = state.players.slice(1).filter(p => p.chips > 0);
      if (aliveAI.length === 0) {
        showGameOver(true);
        return;
      }

      state.handNum++;
      state.deck = createDeck();
      state.community = [];
      // Pre-draw the 5 community cards from the single authoritative deck (revealed progressively)
      state.deckCommunity = [
        state.deck.pop(),
        state.deck.pop(),
        state.deck.pop(),
        state.deck.pop(),
        state.deck.pop()
      ];
      state.pot = 0;
      state.currentBet = BIG_BLIND;
      state.minRaise = BIG_BLIND;
      state.winningIds = [];
      state.winningBest5Keys = new Set();
      state.hoverBest5Keys = new Set();
      state.showAllCards = false;
      state.phase = 'preflop';

      // Advance dealer to next seat with chips
      state.dealerIdx = nextActiveSeat(state.dealerIdx, false);

      // Reset players
      state.players.forEach(p => {
        p.hole = [];
        p.bet = 0;
        p.allIn = false;
        p.acted = false;
        if (p.chips > 0) {
          p.folded = false;
          p.statusText = p.isHuman ? 'Your Seat' : p.style.charAt(0).toUpperCase() + p.style.slice(1);
        } else {
          p.folded = true;
          p.statusText = 'Out';
        }
      });

      // Deal 2 cards to each player with chips
      for (const p of state.players) {
        if (!p.folded) {
          p.hole = [state.deck.pop(), state.deck.pop()];
        }
      }

      // Post blinds
      const sbIdx = nextActiveSeat(state.dealerIdx, false);
      const bbIdx = nextActiveSeat(sbIdx, false);
      postBet(state.players[sbIdx], SMALL_BLIND);
      state.players[sbIdx].statusText = 'Small Blind';
      postBet(state.players[bbIdx], BIG_BLIND);
      state.players[bbIdx].statusText = 'Big Blind';

      // First to act pre-flop is UTG (after BB)
      state.turnIdx = nextActiveSeat(bbIdx, false);
      Sound.playCard();
      setMessage(`Hand #${state.handNum} — Pre-Flop! Blinds $${SMALL_BLIND}/$${BIG_BLIND}.`);
      updateUI({ animateCards: true });
      scheduleTurn();
    }

    function postBet(player, amount) {
      const actual = Math.min(player.chips, amount);
      player.chips -= actual;
      player.bet += actual;
      state.pot += actual;
      if (player.chips === 0) {
        player.allIn = true;
      }
      if (player.bet > state.currentBet) {
        state.currentBet = player.bet;
      }
    }

    function applyAction(player, action, targetTotalBet = 0) {
      if (action === 'fold') {
        player.folded = true;
        player.acted = true;
        player.statusText = 'Folded';
        Sound.playFold();
        setMessage(`${player.name} folds.`);
      } else if (action === 'check') {
        player.acted = true;
        player.statusText = 'Checked';
        Sound.playCard();
        setMessage(`${player.name} checks.`);
      } else if (action === 'call') {
        const needed = state.currentBet - player.bet;
        postBet(player, needed);
        player.acted = true;
        player.statusText = player.allIn ? 'All-In!' : `Called $${needed}`;
        Sound.playChip();
        setMessage(`${player.name} ${player.allIn ? 'goes ALL-IN!' : `calls $${needed}.`}`);
      } else if (action === 'raise') {
        const cappedTotal = Math.min(player.chips + player.bet, Math.max(targetTotalBet, state.currentBet + state.minRaise));
        const raiseDiff = cappedTotal - state.currentBet;
        if (raiseDiff > 0) state.minRaise = Math.max(state.minRaise, raiseDiff);
        const addAmt = cappedTotal - player.bet;
        postBet(player, addAmt);
        player.acted = true;
        player.statusText = player.allIn ? 'All-In!' : `Raised to $${player.bet}`;
        // Reset other players' acted flag so they can respond
        state.players.forEach(p => {
          if (p.id !== player.id && !p.folded && !p.allIn) p.acted = false;
        });
        Sound.playChip();
        setMessage(`${player.name} ${player.allIn ? 'goes ALL-IN' : `raises to $${player.bet}`}!`);
      }

      updateUI();
      advanceTurn();
    }

    function advanceTurn() {
      // Check if only 1 player remains (everyone else folded)
      const remaining = activePlayers();
      if (remaining.length === 1) {
        const winner = remaining[0];
        winner.chips += state.pot;
        state.winningIds = [winner.id];
        state.phase = 'showdown';
        winner.statusText = `Won $${state.pot}`;
        Sound.playWin();
        setMessage(`${winner.name} wins $${state.pot} (opponents folded)!`);
        updateUI();
        return;
      }

      // Check if betting round is complete
      const canAct = playersWhoCanAct();
      const allMatched = canAct.every(p => p.acted && p.bet === state.currentBet);

      if (canAct.length === 0 || allMatched) {
        nextStreet();
        return;
      }

      // Move to next player who can act
      state.turnIdx = nextActiveSeat(state.turnIdx, false);
      updateUI();
      scheduleTurn();
    }

    function nextStreet() {
      // Reset round bets
      state.players.forEach(p => {
        p.bet = 0;
        p.acted = false;
        if (!p.folded && !p.allIn) p.statusText = 'Waiting';
      });
      state.currentBet = 0;
      state.minRaise = BIG_BLIND;

      if (state.phase === 'preflop') {
        state.phase = 'flop';
        state.community = state.deckCommunity.slice(0, 3);
        Sound.playCard();
        setMessage('Flop dealt!');
      } else if (state.phase === 'flop') {
        state.phase = 'turn';
        state.community = state.deckCommunity.slice(0, 4);
        Sound.playCard();
        setMessage('Turn card dealt!');
      } else if (state.phase === 'turn') {
        state.phase = 'river';
        state.community = state.deckCommunity.slice(0, 5);
        Sound.playCard();
        setMessage('River card dealt! Final betting round.');
      } else if (state.phase === 'river') {
        doShowdown();
        return;
      }

      // If 0 or 1 players can act (others all-in), auto-deal next street
      if (playersWhoCanAct().length <= 1) {
        updateUI({ animateCards: true });
        state.aiTimer = setTimeout(() => nextStreet(), 950);
        return;
      }

      state.turnIdx = nextActiveSeat(state.dealerIdx, false);
      updateUI({ animateCards: true });
      scheduleTurn();
    }

    function doShowdown() {
      state.phase = 'showdown';
      state.showAllCards = true;
      state.hoverBest5Keys = new Set();

      const contenders = activePlayers().map(p => ({
        player: p,
        eval: evaluate7CardHand([...p.hole, ...state.community])
      }));

      // Find best evaluation
      let bestEval = contenders[0].eval;
      for (const c of contenders) {
        if (compareEval(c.eval, bestEval) > 0) bestEval = c.eval;
      }

      const winners = contenders.filter(c => compareEval(c.eval, bestEval) === 0);
      const share = Math.floor(state.pot / winners.length);
      let remainder = state.pot - share * winners.length;

      state.winningIds = winners.map(w => w.player.id);
      const winKeys = new Set();
      winners.forEach(w => {
        (w.eval.best5 || []).forEach(c => winKeys.add(cardKey(c)));
        const winAmt = share + (remainder > 0 ? 1 : 0);
        if (remainder > 0) remainder--;
        w.player.chips += winAmt;
        w.player.statusText = `Winner!`;
      });
      state.winningBest5Keys = winKeys;

      Sound.playWin();
      if (winners.length === 1) {
        setMessage(`${winners[0].player.name} wins $${state.pot} with ${bestEval.name}!`);
      } else {
        setMessage(`Split pot! ${winners.map(w => w.player.name).join(' & ')} win $${share} each (${bestEval.name}).`);
      }
      updateUI();
    }

    /* =========================================================================
       AI DECISION LOGIC
       ========================================================================= */
    function scheduleTurn() {
      clearTimeout(state.aiTimer);
      if (state.phase === 'idle' || state.phase === 'showdown') return;
      const p = state.players[state.turnIdx];
      if (p.isHuman) return;

      state.aiTimer = setTimeout(() => {
        runAITurn(p);
      }, 650 + Math.random() * 450);
    }

    function runAITurn(p) {
      const toCall = Math.max(0, state.currentBet - p.bet);
      const evalRes = evaluateBestHand([...p.hole, ...state.community]);

      // Simple strength score 0.0 -> 1.0
      let strength = 0.25;
      if (state.phase === 'preflop') {
        const r1 = p.hole[0].rank;
        const r2 = p.hole[1].rank;
        const suited = p.hole[0].suit === p.hole[1].suit;
        if (r1 === r2) strength = 0.65 + (r1 / 14) * 0.35;
        else strength = ((r1 + r2) / 28) * 0.72 + (suited ? 0.1 : 0);
      } else {
        strength = Math.min(1, 0.22 + evalRes.cat * 0.18 + (evalRes.tiebreak[0] || 0) / 70);
      }

      // Personality bias
      const agg = p.style === 'aggressive' ? 0.18 : p.style === 'tight' ? -0.1 : 0.02;
      const effective = strength + agg + (Math.random() * 0.16 - 0.08);

      if (toCall === 0) {
        if (effective > 0.72 && p.chips > state.minRaise) {
          const raiseAmt = Math.min(p.chips + p.bet, Math.max(BIG_BLIND, Math.round(state.pot * 0.5 / 10) * 10));
          applyAction(p, 'raise', raiseAmt);
        } else {
          applyAction(p, 'check');
        }
      } else {
        const potOdds = toCall / (state.pot + toCall);
        if (effective < potOdds + 0.14 && toCall > BIG_BLIND) {
          applyAction(p, 'fold');
        } else if (effective > 0.8 && p.chips > toCall + state.minRaise && Math.random() < 0.55) {
          const target = Math.min(p.chips + p.bet, state.currentBet + Math.max(state.minRaise, Math.round(state.pot * 0.5 / 10) * 10));
          applyAction(p, 'raise', target);
        } else {
          applyAction(p, 'call');
        }
      }
    }

    /* =========================================================================
       MODALS & EVENT LISTENERS
       ========================================================================= */
    function showGameOver(isVictory) {
      const modal = document.getElementById('gameOverModal');
      document.getElementById('gameOverEmoji').textContent = isVictory ? '🏆' : '💸';
      document.getElementById('gameOverTitle').textContent = isVictory ? 'Table Champion!' : 'Out of Chips';
      document.getElementById('gameOverMsg').textContent = isVictory
        ? 'You defeated every opponent at Royal Felt! Play another tournament?'
        : 'You busted out! Ready to rebuy for $1,000 and jump back in?';
      modal.classList.remove('hidden');
    }

    document.getElementById('btnRebuy').addEventListener('click', () => {
      document.getElementById('gameOverModal').classList.add('hidden');
      state.players.forEach(p => { p.chips = STARTING_CHIPS; p.folded = false; p.bet = 0; p.hole = []; });
      saveBankroll(STARTING_CHIPS);
      state.handNum = 0;
      startNewHand();
    });

    document.getElementById('btnNextHand').addEventListener('click', startNewHand);

    elBtnFold.addEventListener('click', () => {
      if (state.turnIdx === 0 && state.phase !== 'showdown') applyAction(state.players[0], 'fold');
    });

    elBtnCall.addEventListener('click', () => {
      if (state.turnIdx === 0 && state.phase !== 'showdown') {
        const toCall = state.currentBet - state.players[0].bet;
        applyAction(state.players[0], toCall <= 0 ? 'check' : 'call');
      }
    });

    elBtnRaise.addEventListener('click', () => {
      if (state.turnIdx === 0 && state.phase !== 'showdown') {
        applyAction(state.players[0], 'raise', Number(elRaiseSlider.value));
      }
    });

    elRaiseSlider.addEventListener('input', updateRaiseLabel);

    document.querySelectorAll('.quick-bet').forEach(btn => {
      btn.addEventListener('click', () => {
        const p = state.players[0];
        const minTotal = Math.min(p.chips + p.bet, state.currentBet + state.minRaise);
        const maxTotal = p.chips + p.bet;
        const type = btn.dataset.quick;
        let val = minTotal;
        if (type === 'half') val = Math.round((state.currentBet + state.pot * 0.5) / 10) * 10;
        if (type === 'pot') val = Math.round((state.currentBet + state.pot) / 10) * 10;
        if (type === 'allin') val = maxTotal;
        elRaiseSlider.value = Math.max(minTotal, Math.min(maxTotal, val));
        updateRaiseLabel();
      });
    });

    // Sound toggle
    document.getElementById('btnSoundToggle').addEventListener('click', () => {
      const on = Sound.toggle();
      document.getElementById('soundIcon').textContent = on ? '🔊' : '🔇';
      document.getElementById('soundLabel').textContent = on ? 'Sound On' : 'Muted';
    });

    // Hand rankings modal
    const rankingsModal = document.getElementById('rankingsModal');
    document.getElementById('btnHandRankings').addEventListener('click', () => rankingsModal.classList.remove('hidden'));
    document.getElementById('btnMenuRankings').addEventListener('click', () => rankingsModal.classList.remove('hidden'));
    document.getElementById('btnCloseRankings').addEventListener('click', () => rankingsModal.classList.add('hidden'));
    rankingsModal.addEventListener('click', (e) => {
      if (e.target === rankingsModal) rankingsModal.classList.add('hidden');
    });

    // Screen Navigation & Daily Bonus Listeners
    document.getElementById('btnPlayMenu').addEventListener('click', () => showScreen('screenModes'));
    document.getElementById('btnBackToMenu').addEventListener('click', () => showScreen('screenMenu'));
    document.getElementById('brandLogoBtn').addEventListener('click', () => showScreen('screenMenu'));
    document.getElementById('btnEnterPoker').addEventListener('click', () => showScreen('screenPoker'));
    document.getElementById('btnEnterBlackjack').addEventListener('click', () => showScreen('screenBlackjack'));
    document.getElementById('btnEnterRoulette').addEventListener('click', () => showScreen('screenRoulette'));
    document.getElementById('btnLeaveTable').addEventListener('click', () => showScreen('screenModes'));
    document.getElementById('btnClaimDaily').addEventListener('click', claimDailyBonus);
    document.getElementById('headerDailyBtn').addEventListener('click', () => {
      showScreen('screenMenu');
      if (isDailyBonusAvailable()) claimDailyBonus();
    });

    /* =========================================================================
       BLACKJACK ENGINE (6-Deck Shoe, Soft/Hard Aces, Double Down & Split)
       ========================================================================= */
    const BJ_DECK_COUNT = 6;
    const bjState = {
      bjShoe: [],
      phase: 'betting', // betting | player | dealer | done
      bet: 0,
      lastBet: 50,
      dealerHand: [],
      dealerHidden: true,
      hands: [], // [{ cards: [], bet: 0, stood: false, busted: false, doubled: false, isBlackjack: false, result: '' }]
      activeHandIdx: 0,
      timer: null
    };

    function bjCardValueFromRank(rank) {
      if (rank >= 11 && rank <= 13) return 10;
      if (rank === 14) return 11;
      return rank;
    }

    function bjCreateShoe() {
      const shoe = [];
      for (let d = 0; d < BJ_DECK_COUNT; d++) {
        for (const s of SUITS) {
          for (const r of RANKS) {
            shoe.push({
              id: `${d}-${r.label}${s.key}`,
              rank: r.val,
              label: r.label,
              suit: s.key,
              symbol: s.symbol,
              color: s.color,
              value: bjCardValueFromRank(r.val)
            });
          }
        }
      }
      for (let i = shoe.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [shoe[i], shoe[j]] = [shoe[j], shoe[i]];
      }
      return shoe;
    }

    function bjDrawCard() {
      if (bjState.bjShoe.length < 60) {
        bjState.bjShoe = bjCreateShoe();
        bjSetMessage('Fresh 6-deck shoe shuffled!');
      }
      return bjState.bjShoe.pop();
    }

    function bjCardValue(card) {
      if (typeof card.value === 'number') return card.value;
      return bjCardValueFromRank(card.rank);
    }

    function calcBjHand(cards) {
      let total = 0;
      let aces = 0;
      for (const c of cards || []) {
        total += bjCardValue(c);
        if (c.rank === 14) aces++;
      }
      while (total > 21 && aces > 0) {
        total -= 10;
        aces--;
      }
      const isBlackjack = (cards || []).length === 2 && total === 21;
      return { total, isSoft: aces > 0, isBlackjack };
    }

    function bjHandScore(cards) {
      return calcBjHand(cards);
    }

    function bjFormatScore(cards) {
      const { total, isSoft, isBlackjack } = calcBjHand(cards);
      if (isBlackjack) return '21 (BJ!)';
      if (isSoft && total < 21) return `Soft ${total}`;
      return `${total}`;
    }

    function bjSetMessage(msg) {
      document.getElementById('bjStatusBanner').textContent = msg;
    }

    function bjInitScreen() {
      clearTimeout(bjState.timer);
      if (bjState.bjShoe.length < 60) {
        bjState.bjShoe = bjCreateShoe();
      }
      // Safety guard: never leave phase stuck in 'dealer' on re-entry
      if (bjState.phase === 'dealer') {
        bjState.phase = 'betting';
        bjState.dealerHand = [];
        bjState.hands = [];
      }
      if (bjState.phase === 'betting' && bjState.bet === 0) {
        const bal = loadBankroll();
        bjState.bet = bal >= 50 ? 50 : bal;
      }
      bjRender();
    }

    function bjRender({ animate = false } = {}) {
      const bal = loadBankroll();
      document.getElementById('bjBankroll').textContent = `$${bal.toLocaleString()}`;
      document.getElementById('bjShoeCount').textContent = bjState.bjShoe.length;
      document.getElementById('bjBetAmt').textContent = `$${bjState.bet.toLocaleString()}`;

      // Dealer cards & score
      const elDealerCards = document.getElementById('bjDealerCards');
      const elDealerScore = document.getElementById('bjDealerScore');
      if (bjState.dealerHand.length === 0) {
        elDealerCards.innerHTML = `<div class="px-5 py-4 rounded-2xl border-2 border-dashed border-emerald-400/20 bg-black/15 text-xs text-emerald-200/60">Dealer awaits cards</div>`;
        elDealerScore.textContent = '0';
      } else {
        elDealerCards.innerHTML = bjState.dealerHand.map((c, idx) => {
          const hide = bjState.dealerHidden && idx === 1;
          return renderCardHTML(c, { hidden: hide, isCommunity: true, animate });
        }).join('');
        elDealerScore.textContent = bjState.dealerHidden
          ? `${bjCardValue(bjState.dealerHand[0])}`
          : bjFormatScore(bjState.dealerHand);
      }

      // Player hands
      const elHands = document.getElementById('bjPlayerHands');
      if (bjState.hands.length === 0) {
        elHands.innerHTML = `<div class="px-6 py-5 rounded-2xl border-2 border-dashed border-emerald-400/25 bg-black/20 text-xs sm:text-sm text-emerald-200/70">Select chips below &amp; click <b>DEAL</b></div>`;
      } else {
        elHands.innerHTML = bjState.hands.map((hand, idx) => {
          const isActive = bjState.phase === 'player' && idx === bjState.activeHandIdx;
          const score = bjHandScore(hand.cards);
          const scoreText = hand.busted ? `BUST (${score.total})` : bjFormatScore(hand.cards);
          const resultBadge = hand.result
            ? `<span class="mt-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-extrabold uppercase tracking-wide ${
                hand.result.includes('Blackjack') || hand.result.includes('Win')
                  ? 'bg-emerald-500 text-zinc-950'
                  : hand.result.includes('Push')
                    ? 'bg-amber-400 text-zinc-950'
                    : 'bg-red-600 text-white'
              }">${hand.result}</span>`
            : '';

          return `
            <div class="flex flex-col items-center px-4 py-3 rounded-2xl bg-black/45 border transition-all duration-300 ${
              isActive ? 'border-amber-400 shadow-[0_0_20px_rgba(250,204,21,0.35)] scale-[1.03]' : 'border-white/10'
            }">
              <div class="flex items-center gap-2 mb-2">
                <span class="text-xs font-bold text-white">${bjState.hands.length > 1 ? `Hand ${idx + 1}` : 'Your Hand'}</span>
                <span class="px-2 py-0.5 rounded-full text-[11px] font-extrabold ${
                  hand.busted ? 'bg-red-700 text-white' : 'bg-amber-400/20 border border-amber-400/40 text-amber-200'
                }">${scoreText}</span>
                <span class="text-[11px] font-bold text-amber-300">$${hand.bet.toLocaleString()}</span>
              </div>
              <div class="flex items-center justify-center gap-1.5 min-h-[76px] sm:min-h-[96px]">
                ${hand.cards.map(c => renderCardHTML(c, { isCommunity: true, animate })).join('')}
              </div>
              ${resultBadge}
            </div>
          `;
        }).join('');
      }

      // Toggle bottom control panels
      const betPanel = document.getElementById('bjBetControls');
      const actPanel = document.getElementById('bjActionControls');
      const roundPanel = document.getElementById('bjRoundControls');

      betPanel.classList.toggle('hidden', bjState.phase !== 'betting');
      betPanel.classList.toggle('flex', bjState.phase === 'betting');
      actPanel.classList.toggle('hidden', bjState.phase !== 'player');
      actPanel.classList.toggle('flex', bjState.phase === 'player');
      roundPanel.classList.toggle('hidden', bjState.phase !== 'done');
      roundPanel.classList.toggle('flex', bjState.phase === 'done');

      if (bjState.phase === 'betting') {
        document.getElementById('bjDealBtn').disabled = bjState.bet <= 0 || bjState.bet > bal;
      }

      if (bjState.phase === 'player') {
        const hand = bjState.hands[bjState.activeHandIdx];
        const canDouble = Boolean(hand) && hand.cards.length === 2 && bal >= hand.bet;
        const canSplit = Boolean(hand) &&
          bjState.hands.length < 2 &&
          hand.cards.length === 2 &&
          bjCardValue(hand.cards[0]) === bjCardValue(hand.cards[1]) &&
          bal >= hand.bet;

        document.getElementById('bjHitBtn').disabled = false;
        document.getElementById('bjStandBtn').disabled = false;
        document.getElementById('bjDoubleBtn').disabled = !canDouble;
        document.getElementById('bjSplitBtn').disabled = !canSplit;
      }
    }

    function bjDeal() {
      if (bjState.phase !== 'betting') return;
      const bal = loadBankroll();
      if (bjState.bet <= 0) {
        bjSetMessage('Select a chip amount before dealing.');
        return;
      }
      if (bjState.bet > bal) {
        bjState.bet = bal;
        bjSetMessage('Bet adjusted to your available bankroll.');
        bjRender();
        return;
      }
      if (bjState.bjShoe.length < 60) {
        bjState.bjShoe = bjCreateShoe();
      }

      saveBankroll(bal - bjState.bet);
      bjState.lastBet = bjState.bet;
      bjState.phase = 'player';
      bjState.dealerHidden = true;
      bjState.activeHandIdx = 0;

      const pCard1 = bjDrawCard();
      const dCard1 = bjDrawCard();
      const pCard2 = bjDrawCard();
      const dCard2 = bjDrawCard();

      bjState.dealerHand = [dCard1, dCard2];
      const pEval = calcBjHand([pCard1, pCard2]);
      bjState.hands = [{
        cards: [pCard1, pCard2],
        bet: bjState.bet,
        stood: false,
        busted: false,
        doubled: false,
        isBlackjack: pEval.isBlackjack,
        result: ''
      }];

      Sound.playCard();

      const dealerBJ = calcBjHand(bjState.dealerHand).isBlackjack;
      const playerBJ = bjState.hands[0].isBlackjack;

      if (playerBJ || dealerBJ) {
        bjState.dealerHidden = false;
        bjResolveRound();
        return;
      }

      bjSetMessage('Your turn — Hit, Stand, Double Down, or Split');
      bjRender({ animate: true });
    }

    function bjHit() {
      if (bjState.phase !== 'player') return;
      const hand = bjState.hands[bjState.activeHandIdx];
      if (!hand) return;

      hand.cards.push(bjDrawCard());
      Sound.playCard();

      const { total } = bjHandScore(hand.cards);
      if (total > 21) {
        hand.busted = true;
        hand.result = 'Bust';
        Sound.playFold();
        bjAdvanceHand();
      } else if (total === 21) {
        hand.stood = true;
        bjAdvanceHand();
      } else {
        bjRender({ animate: true });
      }
    }

    function bjStand() {
      if (bjState.phase !== 'player') return;
      const hand = bjState.hands[bjState.activeHandIdx];
      if (!hand) return;
      hand.stood = true;
      bjAdvanceHand();
    }

    function bjDoubleDown() {
      if (bjState.phase !== 'player') return;
      const hand = bjState.hands[bjState.activeHandIdx];
      const bal = loadBankroll();
      if (!hand || hand.cards.length !== 2 || bal < hand.bet) return;

      saveBankroll(bal - hand.bet);
      hand.bet *= 2;
      hand.doubled = true;
      hand.cards.push(bjDrawCard());
      Sound.playChip();

      const { total } = bjHandScore(hand.cards);
      if (total > 21) {
        hand.busted = true;
        hand.result = 'Bust';
        Sound.playFold();
      } else {
        hand.stood = true;
      }
      bjAdvanceHand();
    }

    function bjSplit() {
      if (bjState.phase !== 'player') return;
      const hand = bjState.hands[bjState.activeHandIdx];
      const bal = loadBankroll();
      if (
        !hand ||
        bjState.hands.length >= 2 ||
        hand.cards.length !== 2 ||
        bjCardValue(hand.cards[0]) !== bjCardValue(hand.cards[1]) ||
        bal < hand.bet
      ) return;

      saveBankroll(bal - hand.bet);
      const cardA = hand.cards[0];
      const cardB = hand.cards[1];

      bjState.hands = [
        { cards: [cardA, bjDrawCard()], bet: hand.bet, stood: false, busted: false, doubled: false, isBlackjack: false, result: '' },
        { cards: [cardB, bjDrawCard()], bet: hand.bet, stood: false, busted: false, doubled: false, isBlackjack: false, result: '' }
      ];
      bjState.activeHandIdx = 0;
      Sound.playCard();
      bjSetMessage('Split! Playing Hand 1 of 2');
      bjRender({ animate: true });
    }

    function bjAdvanceHand() {
      if (bjState.activeHandIdx < bjState.hands.length - 1) {
        bjState.activeHandIdx++;
        bjSetMessage(`Playing Hand ${bjState.activeHandIdx + 1} of ${bjState.hands.length}`);
        bjRender({ animate: true });
        return;
      }

      if (bjState.hands.every(h => h.busted)) {
        bjState.dealerHidden = false;
        bjResolveRound();
        return;
      }

      bjState.phase = 'dealer';
      bjState.dealerHidden = false;
      bjSetMessage("Dealer's turn...");
      bjRender({ animate: true });

      const playDealerStep = () => {
        const { total } = bjHandScore(bjState.dealerHand);
        if (total < 17) {
          bjState.dealerHand.push(bjDrawCard());
          Sound.playCard();
          bjRender({ animate: true });
          bjState.timer = setTimeout(playDealerStep, 500);
        } else {
          bjResolveRound();
        }
      };
      bjState.timer = setTimeout(playDealerStep, 500);
    }

    function bjResolveRound() {
      clearTimeout(bjState.timer);
      bjState.phase = 'done';
      const dealerEval = calcBjHand(bjState.dealerHand);
      const dealerScore = dealerEval.total;
      const dealerBJ = dealerEval.isBlackjack;
      const dealerBust = dealerScore > 21;

      let totalReturned = 0;
      let totalWagered = 0;
      let hitBJ = false;

      bjState.hands.forEach(hand => {
        totalWagered += hand.bet;
        const playerEval = calcBjHand(hand.cards);
        const playerScore = playerEval.total;
        hand.isBlackjack = playerEval.isBlackjack;

        if (hand.busted || playerScore > 21) {
          hand.busted = true;
          hand.result = 'Bust';
        } else if (hand.isBlackjack && !dealerBJ) {
          const payout = Math.floor(hand.bet * 2.5);
          totalReturned += payout;
          hand.result = `Blackjack! +$${Math.floor(hand.bet * 1.5)}`;
          hitBJ = true;
        } else if (dealerBJ && !hand.isBlackjack) {
          hand.result = 'Dealer BJ';
        } else if (dealerBust) {
          totalReturned += hand.bet * 2;
          hand.result = `Win! +$${hand.bet}`;
        } else if (playerScore > dealerScore) {
          totalReturned += hand.bet * 2;
          hand.result = `Win! +$${hand.bet}`;
        } else if (playerScore < dealerScore) {
          hand.result = 'Lose';
        } else {
          totalReturned += hand.bet;
          hand.result = 'Push';
        }
      });

      if (totalReturned > 0) {
        saveBankroll(loadBankroll() + totalReturned);
      }

      const net = totalReturned - totalWagered;
      if (hitBJ) {
        Sound.playDailyBonus();
        bjSetMessage(`BLACKJACK! You won +$${net.toLocaleString()}!`);
        showBonusToast(`BLACKJACK! +$${net.toLocaleString()}`);
      } else if (net > 0) {
        Sound.playWin();
        bjSetMessage(`You win +$${net.toLocaleString()}!`);
      } else if (net === 0) {
        Sound.playChip();
        bjSetMessage('Push — bet returned.');
      } else {
        Sound.playFold();
        bjSetMessage(`Dealer wins. (${net.toLocaleString()})`);
      }

      document.getElementById('bjRoundSummary').textContent =
        net > 0 ? `Profit: +$${net.toLocaleString()}` : net === 0 ? 'Push — even hand.' : `Net: -$${Math.abs(net).toLocaleString()}`;

      bjRender();
    }

    function bjNewHand() {
      clearTimeout(bjState.timer);
      bjState.phase = 'betting';
      bjState.dealerHand = [];
      bjState.dealerHidden = true;
      bjState.hands = [];
      bjState.activeHandIdx = 0;
      const bal = loadBankroll();
      bjState.bet = Math.min(bjState.lastBet, bal);
      bjSetMessage('Place your bet to begin');
      bjRender();
    }

    // Blackjack Event Listeners
    document.querySelectorAll('#screenBlackjack [data-bj-chip]').forEach(btn => {
      btn.addEventListener('click', () => {
        if (bjState.phase !== 'betting') return;
        const add = Number(btn.dataset.bjChip);
        const bal = loadBankroll();
        bjState.bet = Math.min(bal, bjState.bet + add);
        Sound.playChip();
        bjRender();
      });
    });

    document.getElementById('bjClearBetBtn').addEventListener('click', () => {
      if (bjState.phase !== 'betting') return;
      bjState.bet = 0;
      bjSetMessage('Bet cleared.');
      bjRender();
    });

    document.getElementById('bjRebetBtn').addEventListener('click', () => {
      if (bjState.phase !== 'betting') return;
      const bal = loadBankroll();
      bjState.bet = Math.min(bal, bjState.lastBet);
      Sound.playChip();
      bjSetMessage(bjState.bet > 0 ? `Rebet set to $${bjState.bet.toLocaleString()}.` : 'No chips available to rebet.');
      bjRender();
    });

    document.getElementById('bjAllInBtn').addEventListener('click', () => {
      if (bjState.phase !== 'betting') return;
      bjState.bet = loadBankroll();
      Sound.playChip();
      bjRender();
    });

    document.getElementById('bjDealBtn').addEventListener('click', bjDeal);
    document.getElementById('bjHitBtn').addEventListener('click', bjHit);
    document.getElementById('bjStandBtn').addEventListener('click', bjStand);
    document.getElementById('bjDoubleBtn').addEventListener('click', bjDoubleDown);
    document.getElementById('bjSplitBtn').addEventListener('click', bjSplit);
    document.getElementById('bjNewHandBtn').addEventListener('click', bjNewHand);

    /* =========================================================================
       EUROPEAN ROULETTE ENGINE (0–36 Single Zero, Canvas Physics & Betting)
       ========================================================================= */
    const RL_WHEEL_ORDER = [
      0, 32, 15, 19, 4, 21, 2, 25, 17, 34, 6, 27, 13, 36, 11, 30, 8, 23,
      10, 5, 24, 16, 33, 1, 20, 14, 31, 9, 22, 18, 29, 7, 28, 12, 35, 3, 26
    ];
    const RL_REDS = new Set([1,3,5,7,9,12,14,16,18,19,21,23,25,27,30,32,34,36]);

    function rlColorOf(num) {
      if (num === 0) return 'green';
      return RL_REDS.has(num) ? 'red' : 'black';
    }

    const rlState = {
      selectedChip: 50,
      bets: {},       // { betKey: amount }
      lastBets: {},
      history: [],
      spinning: false,
      wheelAngle: 0,
      ballAngle: 0,
      ballRadiusFactor: 0.88,
      boardBuilt: false,
      lastWinKey: null
    };

    function rlInitScreen() {
      rlState.spinning = false;
      if (!rlState.boardBuilt) {
        rlBuildBoard();
        rlState.boardBuilt = true;
      }
      rlHighlightChipBtn();
      rlResizeCanvas();
      rlDrawWheel();
      rlRenderBets();
    }

    function rlBuildBoard() {
      const grid = document.getElementById('rlNumberGrid');
      let html = '';

      // Build 3 rows (top row: 3,6,9..36 | mid: 2,5,8..35 | bottom: 1,4,7..34)
      for (let row = 0; row < 3; row++) {
        if (row === 0) {
          html += `<button type="button" data-rl-bet="num_0" class="rl-cell rl-green" style="grid-row: span 3 / span 3; pointer-events: auto;">0</button>`;
        }
        for (let col = 0; col < 12; col++) {
          const num = col * 3 + (3 - row);
          const colorCls = rlColorOf(num) === 'red' ? 'rl-red' : 'rl-black';
          html += `<button type="button" data-rl-bet="num_${num}" class="rl-cell ${colorCls}" style="pointer-events: auto;">${num}</button>`;
        }
        const colNum = 3 - row;
        html += `<button type="button" data-rl-bet="col${colNum}" class="rl-cell rl-outside text-[10px]" style="pointer-events: auto;">2:1</button>`;
      }
      grid.innerHTML = html;

      // Attach click handlers to every betting cell on the Roulette screen
      document.querySelectorAll('#screenRoulette [data-rl-bet]').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.preventDefault();
          rlPlaceBet(btn.dataset.rlBet);
        });
      });
    }

    function rlHighlightChipBtn() {
      document.querySelectorAll('.rl-chip-sel').forEach(btn => {
        const val = Number(btn.dataset.rlChip);
        const active = val === rlState.selectedChip;
        btn.classList.toggle('ring-4', active);
        btn.classList.toggle('ring-amber-300', active);
        btn.classList.toggle('scale-110', active);
        btn.classList.toggle('opacity-75', !active);
      });
    }

    function rlTotalBet() {
      return Object.values(rlState.bets).reduce((sum, v) => sum + v, 0);
    }

    function rlPlaceBet(key) {
      if (rlState.spinning) return;
      const chip = rlState.selectedChip;
      if (loadBankroll() < chip) {
        document.getElementById('rlStatusBanner').textContent = 'Not enough chips for that bet!';
        return;
      }
      saveBankroll(loadBankroll() - chip);
      rlState.bets[key] = (rlState.bets[key] || 0) + chip;
      Sound.playChip();
      rlRenderBets();
    }

    function rlClearBets() {
      if (rlState.spinning) return;
      const refund = rlTotalBet();
      if (refund > 0) saveBankroll(loadBankroll() + refund);
      rlState.bets = {};
      Sound.playFold();
      document.getElementById('rlStatusBanner').textContent = 'Bets cleared. Place your bets!';
      rlRenderBets();
    }

    function rlRebetLast() {
      if (rlState.spinning) return;
      const entries = Object.entries(rlState.lastBets);
      if (entries.length === 0) {
        document.getElementById('rlStatusBanner').textContent = 'No previous bet to repeat.';
        return;
      }
      // First refund current bets
      const currentTotal = rlTotalBet();
      const needed = entries.reduce((s, [, v]) => s + v, 0);
      const avail = loadBankroll() + currentTotal;
      if (avail < needed) {
        document.getElementById('rlStatusBanner').textContent = 'Insufficient chips to rebet last spin.';
        return;
      }
      saveBankroll(avail - needed);
      rlState.bets = { ...rlState.lastBets };
      Sound.playChip();
      document.getElementById('rlStatusBanner').textContent = 'Last bets restored!';
      rlRenderBets();
    }

    function rlFormatChip(amount) {
      if (amount >= 1000) return `${(amount / 1000).toFixed(amount % 1000 === 0 ? 0 : 1)}k`;
      return `${amount}`;
    }

    function rlRenderBets() {
      document.getElementById('rlTotalBet').textContent = `$${rlTotalBet().toLocaleString()}`;
      document.querySelectorAll('[data-rl-bet]').forEach(btn => {
        const key = btn.dataset.rlBet;
        const amt = rlState.bets[key] || 0;
        const existing = btn.querySelector('.rl-chip-badge');
        if (existing) existing.remove();
        btn.classList.toggle('rl-win-highlight', rlState.lastWinKey === key);
        if (amt > 0) {
          const badge = document.createElement('span');
          badge.className = 'rl-chip-badge';
          badge.textContent = rlFormatChip(amt);
          btn.appendChild(badge);
        }
      });
      document.getElementById('rlBtnSpin').disabled = rlState.spinning || rlTotalBet() === 0;
    }

    function rlResizeCanvas() {
      const canvas = document.getElementById('rlWheelCanvas');
      if (!canvas) return;
      const rect = canvas.getBoundingClientRect();
      const size = Math.max(220, Math.floor(rect.width || 300));
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = size * dpr;
      canvas.height = size * dpr;
      const ctx = canvas.getContext('2d');
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    function rlDrawWheel() {
      const canvas = document.getElementById('rlWheelCanvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      const size = canvas.width / dpr;
      const cx = size / 2;
      const cy = size / 2;
      const outerR = size * 0.48;
      const pocketR = size * 0.43;
      const innerR = size * 0.27;
      const seg = (Math.PI * 2) / RL_WHEEL_ORDER.length;

      ctx.clearRect(0, 0, size, size);

      // Outer wooden/gold rim
      ctx.beginPath();
      ctx.arc(cx, cy, outerR, 0, Math.PI * 2);
      ctx.fillStyle = '#3b1f14';
      ctx.fill();
      ctx.lineWidth = 4;
      ctx.strokeStyle = '#d4af37';
      ctx.stroke();

      // Rotating pockets
      ctx.save();
      ctx.translate(cx, cy);
      ctx.rotate(rlState.wheelAngle);

      for (let i = 0; i < RL_WHEEL_ORDER.length; i++) {
        const num = RL_WHEEL_ORDER[i];
        const a0 = i * seg - Math.PI / 2;
        const a1 = a0 + seg;

        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.arc(0, 0, pocketR, a0, a1);
        ctx.closePath();
        const col = rlColorOf(num);
        ctx.fillStyle = col === 'green' ? '#15803d' : col === 'red' ? '#b91c1c' : '#18181b';
        ctx.fill();
        ctx.lineWidth = 1;
        ctx.strokeStyle = '#e5c158';
        ctx.stroke();

        // Number label
        ctx.save();
        ctx.rotate(a0 + seg / 2);
        ctx.fillStyle = '#ffffff';
        ctx.font = `bold ${Math.max(9, Math.floor(size * 0.036))}px Inter, sans-serif`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(String(num), pocketR * 0.84, 0);
        ctx.restore();
      }

      // Inner cone ring
      ctx.beginPath();
      ctx.arc(0, 0, innerR, 0, Math.PI * 2);
      ctx.fillStyle = '#14532d';
      ctx.fill();
      ctx.lineWidth = 2.5;
      ctx.strokeStyle = '#e5c158';
      ctx.stroke();
      ctx.restore();

      // Ivory ball
      const bx = cx + Math.cos(rlState.ballAngle) * (pocketR * rlState.ballRadiusFactor);
      const by = cy + Math.sin(rlState.ballAngle) * (pocketR * rlState.ballRadiusFactor);
      ctx.beginPath();
      ctx.arc(bx, by, Math.max(5, size * 0.024), 0, Math.PI * 2);
      const grad = ctx.createRadialGradient(bx - 2, by - 2, 1, bx, by, 7);
      grad.addColorStop(0, '#ffffff');
      grad.addColorStop(1, '#d4d4d8');
      ctx.fillStyle = grad;
      ctx.fill();
      ctx.lineWidth = 1;
      ctx.strokeStyle = 'rgba(0,0,0,0.45)';
      ctx.stroke();
    }

    function rlSpin() {
      if (rlState.spinning || rlTotalBet() === 0) return;
      rlState.spinning = true;
      rlState.lastWinKey = null;
      rlState.lastBets = { ...rlState.bets };
      document.getElementById('rlStatusBanner').textContent = 'No more bets — wheel spinning!';
      rlRenderBets();

      const winIdx = Math.floor(Math.random() * RL_WHEEL_ORDER.length);
      const winNum = RL_WHEEL_ORDER[winIdx];
      const seg = (Math.PI * 2) / RL_WHEEL_ORDER.length;

      const startWheel = rlState.wheelAngle;
      const wheelSpins = 4 + Math.random() * 1.5;
      const targetWheel = startWheel + wheelSpins * Math.PI * 2;

      // Compute final ball angle so it lands squarely on winIdx
      const finalPocketAngle = targetWheel + winIdx * seg - Math.PI / 2 + seg / 2;
      const startBall = rlState.ballAngle;
      const targetBall = finalPocketAngle - Math.PI * 2 * 6;

      const duration = 3800;
      const startTime = performance.now();
      let lastTickStep = -1;

      function easeOutCubic(t) {
        return 1 - Math.pow(1 - t, 3);
      }

      function animate(now) {
        const elapsed = now - startTime;
        const progress = Math.min(1, elapsed / duration);
        const eased = easeOutCubic(progress);

        rlState.wheelAngle = startWheel + (targetWheel - startWheel) * eased;
        rlState.ballAngle = startBall + (targetBall - startBall) * eased;

        // Ball bounces inward near the end
        if (progress < 0.72) {
          rlState.ballRadiusFactor = 0.89;
        } else {
          const bp = (progress - 0.72) / 0.28;
          const bounce = Math.abs(Math.sin(bp * Math.PI * 3)) * 0.06 * (1 - bp);
          rlState.ballRadiusFactor = 0.89 - bp * 0.21 + bounce;
        }

        const tickStep = Math.floor(eased * 36);
        if (tickStep !== lastTickStep) {
          lastTickStep = tickStep;
          RouletteSound.playTick(750 + (1 - progress) * 400);
        }

        rlDrawWheel();

        if (progress < 1) {
          requestAnimationFrame(animate);
        } else {
          rlFinishSpin(winNum);
        }
      }
      requestAnimationFrame(animate);
    }

    function rlFinishSpin(winNum) {
      rlState.spinning = false;
      rlState.lastWinKey = `num_${winNum}`;
      const col = rlColorOf(winNum);

      // Update center callout
      const lastEl = document.getElementById('rlLastNumber');
      lastEl.textContent = String(winNum);
      lastEl.className = `font-display text-2xl font-extrabold ${
        col === 'red' ? 'text-red-400' : col === 'green' ? 'text-emerald-400' : 'text-zinc-100'
      }`;

      // Update history ribbon (keep last 10)
      rlState.history.unshift(winNum);
      if (rlState.history.length > 10) rlState.history.pop();
      document.getElementById('rlHistory').innerHTML = rlState.history.map(n => {
        const c = rlColorOf(n);
        const bg = c === 'red' ? 'bg-red-600' : c === 'green' ? 'bg-emerald-600' : 'bg-zinc-800 border border-zinc-600';
        return `<span class="w-6 h-6 rounded-full ${bg} text-white text-[11px] font-extrabold flex items-center justify-center shadow">${n}</span>`;
      }).join('');

      // Calculate total payout (original bet + winnings)
      let totalReturn = 0;
      const totalWagered = rlTotalBet();
      for (const [key, amount] of Object.entries(rlState.bets)) {
        if (key === `num_${winNum}`) totalReturn += amount * 36;
        else if (key === 'red' && col === 'red') totalReturn += amount * 2;
        else if (key === 'black' && col === 'black') totalReturn += amount * 2;
        else if (key === 'even' && winNum !== 0 && winNum % 2 === 0) totalReturn += amount * 2;
        else if (key === 'odd' && winNum % 2 === 1) totalReturn += amount * 2;
        else if (key === 'low' && winNum >= 1 && winNum <= 18) totalReturn += amount * 2;
        else if (key === 'high' && winNum >= 19 && winNum <= 36) totalReturn += amount * 2;
        else if (key === 'dozen1' && winNum >= 1 && winNum <= 12) totalReturn += amount * 3;
        else if (key === 'dozen2' && winNum >= 13 && winNum <= 24) totalReturn += amount * 3;
        else if (key === 'dozen3' && winNum >= 25 && winNum <= 36) totalReturn += amount * 3;
        else if (key === 'col1' && winNum !== 0 && winNum % 3 === 1) totalReturn += amount * 3;
        else if (key === 'col2' && winNum !== 0 && winNum % 3 === 2) totalReturn += amount * 3;
        else if (key === 'col3' && winNum !== 0 && winNum % 3 === 0) totalReturn += amount * 3;
      }

      if (totalReturn > 0) {
        saveBankroll(loadBankroll() + totalReturn);
      }

      const net = totalReturn - totalWagered;
      const banner = document.getElementById('rlStatusBanner');
      if (net > 0) {
        Sound.playWin();
        banner.textContent = `${winNum} (${col.toUpperCase()})! You won +$${net.toLocaleString()}!`;
        showBonusToast(`+${net.toLocaleString()} Chips!`);
      } else if (totalReturn > 0) {
        Sound.playChip();
        banner.textContent = `${winNum} (${col.toUpperCase()})! Returned $${totalReturn.toLocaleString()}.`;
      } else {
        Sound.playFold();
        banner.textContent = `${winNum} (${col.toUpperCase()}) — House wins ($${totalWagered.toLocaleString()}).`;
      }

      rlState.bets = {};
      rlRenderBets();
    }

    // Roulette Event Listeners
    document.querySelectorAll('.rl-chip-sel').forEach(btn => {
      btn.addEventListener('click', () => {
        rlState.selectedChip = Number(btn.dataset.rlChip);
        Sound.playChip();
        rlHighlightChipBtn();
      });
    });
    document.getElementById('rlBtnClear').addEventListener('click', rlClearBets);
    document.getElementById('rlBtnRebet').addEventListener('click', rlRebetLast);
    document.getElementById('rlBtnSpin').addEventListener('click', rlSpin);
    window.addEventListener('resize', () => {
      if (!document.getElementById('screenRoulette').classList.contains('hidden-screen')) {
        rlResizeCanvas();
        rlDrawWheel();
      }
    });

    // Initial Render
    saveBankroll(loadBankroll());
    updateDailyBonusUI();
    updateUI();

    // Resilient Event Delegation & DOMContentLoaded Safety Guard
    document.addEventListener('DOMContentLoaded', () => {
      try {
        saveBankroll(loadBankroll());
        updateDailyBonusUI();
        updateUI();
        rlResizeCanvas();
        rlDrawWheel();

        document.addEventListener('click', (e) => {
          const target = e.target.closest('button, [data-action], [data-bj-chip], [data-rl-bet], [data-rl-chip], .quick-bet');
          if (!target) return;

          const id = target.id;
          if (id === 'btnPlayMenu' || id === 'btnPlay') return showScreen('screenModes');
          if (id === 'btnBackToMenu' || id === 'brandLogoBtn') return showScreen('screenMenu');
          if (id === 'btnEnterPoker') return showScreen('screenPoker');
          if (id === 'btnEnterBlackjack') return showScreen('screenBlackjack');
          if (id === 'btnEnterRoulette') return showScreen('screenRoulette');
          if (id === 'btnLeaveTable') return showScreen('screenModes');
          if (id === 'btnClaimDaily') return claimDailyBonus();
          if (id === 'headerDailyBtn') {
            showScreen('screenMenu');
            if (isDailyBonusAvailable()) claimDailyBonus();
            return;
          }
          if (id === 'btnHandRankings' || id === 'btnMenuRankings') {
            document.getElementById('rankingsModal')?.classList.remove('hidden');
            return;
          }
          if (id === 'btnCloseRankings') {
            document.getElementById('rankingsModal')?.classList.add('hidden');
            return;
          }
          if (id === 'btnSoundToggle') {
            const on = Sound.toggle();
            const icon = document.getElementById('soundIcon');
            const label = document.getElementById('soundLabel');
            if (icon) icon.textContent = on ? '🔊' : '🔇';
            if (label) label.textContent = on ? 'Sound On' : 'Muted';
            return;
          }
          if (id === 'btnNextHand') return startNewHand();
          if (id === 'btnFold' && state.turnIdx === 0 && state.phase !== 'showdown') return applyAction(state.players[0], 'fold');
          if (id === 'btnCall' && state.turnIdx === 0 && state.phase !== 'showdown') {
            const toCall = state.currentBet - state.players[0].bet;
            return applyAction(state.players[0], toCall <= 0 ? 'check' : 'call');
          }
          if (id === 'btnRaise' && state.turnIdx === 0 && state.phase !== 'showdown') {
            return applyAction(state.players[0], 'raise', Number(elRaiseSlider.value));
          }
          if (id === 'btnRebuy') {
            document.getElementById('gameOverModal')?.classList.add('hidden');
            state.players.forEach(p => { p.chips = STARTING_CHIPS; p.folded = false; p.bet = 0; p.hole = []; });
            saveBankroll(STARTING_CHIPS);
            state.handNum = 0;
            return startNewHand();
          }

          // Blackjack controls
          if (target.dataset.bjChip && bjState.phase === 'betting') {
            bjState.bet = Math.min(loadBankroll(), bjState.bet + Number(target.dataset.bjChip));
            Sound.playChip();
            return bjRender();
          }
          if (id === 'bjClearBetBtn' && bjState.phase === 'betting') {
            bjState.bet = 0;
            bjSetMessage('Bet cleared.');
            return bjRender();
          }
          if (id === 'bjRebetBtn' && bjState.phase === 'betting') {
            bjState.bet = Math.min(loadBankroll(), bjState.lastBet);
            Sound.playChip();
            return bjRender();
          }
          if (id === 'bjAllInBtn' && bjState.phase === 'betting') {
            bjState.bet = loadBankroll();
            Sound.playChip();
            return bjRender();
          }
          if (id === 'bjDealBtn') return bjDeal();
          if (id === 'bjHitBtn') return bjHit();
          if (id === 'bjStandBtn') return bjStand();
          if (id === 'bjDoubleBtn') return bjDoubleDown();
          if (id === 'bjSplitBtn') return bjSplit();
          if (id === 'bjNewHandBtn') return bjNewHand();

          // Roulette controls
          if (target.dataset.rlChip) {
            rlState.selectedChip = Number(target.dataset.rlChip);
            Sound.playChip();
            return rlHighlightChipBtn();
          }
          if (target.dataset.rlBet) return rlPlaceBet(target.dataset.rlBet);
          if (id === 'rlBtnClear') return rlClearBets();
          if (id === 'rlBtnRebet') return rlRebetLast();
          if (id === 'rlBtnSpin') return rlSpin();
        });
      } catch (err) {
        console.error('Velvet Crown init error:', err);
      }
    });
  </script>
</body>
</html>
```