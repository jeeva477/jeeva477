<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jeeva P | Interactive 3D Human Studio Portfolio</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Three.js r128 & OrbitControls -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>

  <!-- Google Fonts: Plus Jakarta Sans & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
          colors: {
            studio: {
              bg: '#12141a',
              slate: '#181c26',
              amber: '#fbbf24',
              gold: '#f59e0b',
              teal: '#2dd4bf',
              sky: '#38bdf8',
              ivory: '#f8fafc',
            }
          }
        }
      }
    }
  </script>

  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: radial-gradient(circle at 62% 42%, #232734 0%, #171a23 48%, #101218 100%);
      color: #f8fafc;
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    #studio-canvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      z-index: 1;
      cursor: grab;
      touch-action: none;
    }

    #studio-canvas:active {
      cursor: grabbing;
    }

    /* Warm Architectural Frosted Glass */
    .studio-glass {
      background: rgba(24, 28, 38, 0.74);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid rgba(251, 191, 36, 0.22);
      box-shadow:
        0 18px 42px -12px rgba(0, 0, 0, 0.6),
        inset 0 1px 0 rgba(255, 255, 255, 0.06);
    }

    .studio-card {
      background: rgba(31, 36, 49, 0.68);
      border: 1px solid rgba(251, 191, 36, 0.14);
      transition: all 0.25s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .studio-card:hover {
      background: rgba(40, 46, 62, 0.88);
      border-color: rgba(251, 191, 36, 0.55);
      transform: translateY(-2px);
      box-shadow: 0 10px 26px -6px rgba(245, 158, 11, 0.18);
    }

    /* Custom Scrollbar */
    .custom-scroll {
      scrollbar-width: thin;
      scrollbar-color: rgba(251, 191, 36, 0.4) rgba(18, 20, 26, 0.35);
    }
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: rgba(18, 20, 26, 0.35);
      border-radius: 9999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: rgba(251, 191, 36, 0.42);
      border-radius: 9999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: rgba(251, 191, 36, 0.78);
    }

    /* Navigation & Gesture Active Pills */
    .nav-pill.active {
      background: linear-gradient(135deg, rgba(251, 191, 36, 0.22), rgba(245, 158, 11, 0.12));
      border-color: rgba(251, 191, 36, 0.7);
      color: #fde68a;
      box-shadow: 0 0 18px rgba(245, 158, 11, 0.22);
    }

    .gesture-pill.active {
      background: rgba(251, 191, 36, 0.24);
      border-color: #fbbf24;
      color: #fef3c7;
      box-shadow: 0 0 14px rgba(251, 191, 36, 0.25);
    }

    /* Smooth HUD Panel Transitions */
    .panel-animate {
      transition: opacity 0.35s ease, transform 0.38s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .panel-collapsed {
      opacity: 0 !important;
      pointer-events: none !important;
      transform: translateX(-18px) scale(0.98) !important;
    }

    @keyframes pulseSoft {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.45; }
    }
    .blink-dot {
      animation: pulseSoft 2s infinite;
    }
  </style>
</head>
<body class="antialiased selection:bg-amber-400 selection:text-slate-950">

  <!-- Full-Viewport Interactive 3D Studio Canvas -->
  <div id="studio-canvas" aria-label="Interactive 3D Human Developer Studio"></div>

  <!-- 3D Spatial Plaque Hover Tooltip -->
  <div id="spatial-tooltip" class="fixed z-30 pointer-events-none hidden studio-glass rounded-2xl px-4 py-3 max-w-xs border border-amber-400/50 shadow-2xl">
    <div class="flex items-center gap-2">
      <span id="tt-badge" class="text-[10px] font-mono uppercase tracking-wider px-2 py-0.5 rounded-full bg-amber-400/20 text-amber-300 border border-amber-400/40">PROJECT</span>
      <span id="tt-title" class="text-sm font-bold text-white">Title</span>
    </div>
    <p id="tt-desc" class="text-xs text-slate-300 mt-1.5 leading-relaxed"></p>
    <div class="text-[11px] font-mono text-amber-300 mt-2 flex items-center gap-1.5">
      <span>Click plaque to inspect repository</span>
    </div>
  </div>

  <!-- 3D Plaque Inspection Modal -->
  <div id="project-modal" class="fixed inset-0 z-40 hidden items-center justify-center p-4 bg-black/65 backdrop-blur-sm">
    <div class="studio-glass rounded-3xl max-w-md w-full p-6 border border-amber-400/45 relative shadow-2xl">
      <button id="close-modal-btn" class="absolute top-4 right-4 w-9 h-9 rounded-xl bg-slate-800/80 hover:bg-amber-400/20 text-slate-300 hover:text-amber-300 flex items-center justify-center border border-slate-700 transition" aria-label="Close modal">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
      <span class="inline-block text-[11px] font-mono uppercase tracking-widest px-2.5 py-1 rounded-full bg-amber-400/15 text-amber-300 border border-amber-400/30 mb-3">
        SPATIAL PROJECT PLAQUE
      </span>
      <h3 id="pm-title" class="text-2xl font-bold text-white mb-2">Project Title</h3>
      <p id="pm-desc" class="text-sm text-slate-300 leading-relaxed mb-4">Project description</p>
      <div id="pm-tags" class="flex flex-wrap gap-1.5 mb-5"></div>
      <div class="flex items-center gap-3">
        <a id="pm-link" href="#" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold text-sm transition shadow-lg shadow-amber-500/20">
          <span>View on GitHub</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
        </a>
        <button id="pm-dismiss" class="px-4 py-2.5 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-200 text-sm font-medium border border-slate-600 transition">
          Close
        </button>
      </div>
    </div>
  </div>

  <!-- Foreground Architectural HUD -->
  <div class="fixed inset-0 z-10 pointer-events-none flex flex-col justify-between p-3 sm:p-5 md:p-6">

    <!-- TOP BAR: IDENTITY, SOCIAL LINKS & AVATAR FOCUS TOGGLE -->
    <header class="pointer-events-auto studio-glass rounded-2xl px-4 py-3 sm:px-6 sm:py-3.5 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
      <!-- Brand / Name -->
      <div class="flex items-center gap-3.5">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-amber-400 via-amber-500 to-teal-500 p-[1.5px] shrink-0 shadow-lg shadow-amber-500/20">
          <div class="w-full h-full bg-[#141720] rounded-[14px] flex items-center justify-center font-mono font-bold text-amber-300 text-base">
            JP
          </div>
        </div>
        <div>
          <div class="flex flex-wrap items-center gap-2">
            <h1 class="text-lg sm:text-xl md:text-2xl font-extrabold tracking-tight text-white">Jeeva P</h1>
            <span class="inline-flex items-center gap-1.5 text-[11px] font-mono px-2.5 py-0.5 rounded-full bg-teal-400/15 text-teal-300 border border-teal-400/35">
              <span class="w-1.5 h-1.5 rounded-full bg-teal-300 blink-dot"></span>
              3D Studio Live
            </span>
          </div>
          <p class="text-xs sm:text-sm text-amber-200/90 font-medium">MCA Student · Python Developer · AI/ML Learner</p>
        </div>
      </div>

      <!-- Social Links & Focus Avatar Button -->
      <div class="flex flex-wrap items-center gap-2">
        <a href="https://github.com/jeeva477" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-900/75 hover:bg-amber-400/20 text-slate-200 hover:text-amber-200 border border-slate-700/80 hover:border-amber-400/50 text-xs font-medium transition" title="GitHub">
          <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path fill-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" clip-rule="evenodd"/></svg>
          <span class="hidden sm:inline">GitHub</span>
        </a>
        <a href="https://www.linkedin.com/in/jeeva-p-96b61738a/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-900/75 hover:bg-amber-400/20 text-slate-200 hover:text-amber-200 border border-slate-700/80 hover:border-amber-400/50 text-xs font-medium transition" title="LinkedIn">
          <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"/></svg>
          <span class="hidden sm:inline">LinkedIn</span>
        </a>
        <a href="https://leetcode.com/u/H4GzH6ad9r/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-900/75 hover:bg-amber-400/20 text-slate-200 hover:text-amber-200 border border-slate-700/80 hover:border-amber-400/50 text-xs font-medium transition" title="LeetCode">
          <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M13.483 0a1.374 1.374 0 0 0-.961.438L7.116 6.226l-3.854 4.126a5.266 5.266 0 0 0-1.209 2.104 5.35 5.35 0 0 0-.125.513 5.527 5.527 0 0 0 .062 2.362 5.83 5.83 0 0 0 .349 1.017 5.938 5.938 0 0 0 1.271 1.818l4.277 4.193.039.038c2.248 2.165 5.852 2.133 8.063-.074l2.396-2.392c.54-.54.54-1.414.003-1.955a1.378 1.378 0 0 0-1.951-.003l-2.396 2.392a3.021 3.021 0 0 1-4.205.038l-.02-.019-4.276-4.193c-.652-.64-.972-1.469-.948-2.263a2.68 2.68 0 0 1 .066-.523 2.545 2.545 0 0 1 .619-1.164L9.13 8.114c1.058-1.134 3.204-1.27 4.43-.278l3.501 2.831c.593.48 1.461.387 1.94-.207a1.384 1.384 0 0 0-.207-1.943l-3.5-2.831c-.8-.647-1.766-1.045-2.774-1.202l2.015-2.158A1.384 1.384 0 0 0 13.483 0zm-2.866 12.815a1.38 1.38 0 0 0-1.38 1.382 1.38 1.38 0 0 0 1.38 1.382H20.79a1.38 1.38 0 0 0 1.38-1.382 1.38 1.38 0 0 0-1.38-1.382z"/></svg>
          <span class="hidden sm:inline">LeetCode</span>
        </a>
        <a href="mailto:jeevaspidey@gmail.com" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-900/75 hover:bg-amber-400/20 text-slate-200 hover:text-amber-200 border border-slate-700/80 hover:border-amber-400/50 text-xs font-medium transition" title="Email">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
          <span class="hidden sm:inline">Email</span>
        </a>

        <!-- Focus Avatar Toggle -->
        <button id="focus-avatar-btn" class="ml-1 inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-amber-400/20 hover:bg-amber-400/30 text-amber-200 border border-amber-400/55 text-xs font-bold transition shadow-sm">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/></svg>
          <span id="focus-avatar-label">Focus Avatar</span>
        </button>
      </div>
    </header>

    <!-- CENTER STAGE: LEFT GLASSMORPHIC CONTENT PANEL + RIGHT AVATAR GESTURE BAR -->
    <main class="relative flex-1 flex flex-col lg:flex-row items-center lg:items-stretch justify-between my-3 gap-3 overflow-hidden">

      <!-- Focus Avatar Mode Floating Hint -->
      <div id="focus-hint-banner" class="hidden pointer-events-auto self-center mx-auto studio-glass rounded-full px-5 py-2.5 border border-amber-400/45 text-xs font-mono text-amber-200 flex items-center gap-2.5 shadow-xl">
        <span class="w-2 h-2 rounded-full bg-amber-400 blink-dot"></span>
        <span>Avatar Focus View · Move Cursor for Eye Tracking · Drag to Orbit 360°</span>
      </div>

      <!-- SECTION 1: STUDIO OVERVIEW -->
      <section id="sec-overview" class="hud-section panel-animate pointer-events-auto studio-glass rounded-3xl p-5 sm:p-6 w-full lg:max-w-[530px] max-h-full overflow-y-auto custom-scroll">
        <div class="flex items-center justify-between gap-2 mb-2.5">
          <span class="text-xs font-mono uppercase tracking-widest text-amber-400">01 // STUDIO OVERVIEW</span>
          <span class="text-[11px] font-mono text-slate-400">Move cursor — Jeeva tracks you</span>
        </div>

        <h2 class="text-2xl sm:text-3xl font-extrabold text-white mb-3 leading-tight">
          Building Practical <span class="text-amber-300">AI</span> and <span class="text-teal-300">Software</span> Solutions
        </h2>

        <p class="text-sm sm:text-[15px] text-slate-200 leading-relaxed mb-4">
          Hi, I'm <strong class="text-white">Jeeva P</strong>, an MCA student and aspiring software/AI engineer passionate about building practical solutions with <span class="text-amber-200 font-semibold">Python, Java, machine learning, and modern web technologies</span>.
        </p>

        <!-- Engineering Loop Box -->
        <div class="rounded-2xl bg-slate-900/75 border border-amber-400/30 p-3.5 mb-4">
          <div class="text-[10px] font-mono uppercase tracking-widest text-slate-400 mb-1">Continuous Engineering Loop</div>
          <div class="font-mono text-xs sm:text-sm font-semibold text-amber-300">
            Learn → Experiment → Build → Evaluate → Improve
          </div>
        </div>

        <div class="mb-4">
          <div class="text-xs font-mono uppercase tracking-wider text-slate-400 mb-2">Core Focus &amp; Experimentation Areas</div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs text-slate-200">
            <div class="flex items-center gap-2 bg-slate-900/55 rounded-xl px-3 py-2 border border-slate-700/60">
              <span class="text-amber-400 font-bold">▸</span> Machine Learning &amp; Data Analysis
            </div>
            <div class="flex items-center gap-2 bg-slate-900/55 rounded-xl px-3 py-2 border border-slate-700/60">
              <span class="text-amber-400 font-bold">▸</span> Natural Language Processing
            </div>
            <div class="flex items-center gap-2 bg-slate-900/55 rounded-xl px-3 py-2 border border-slate-700/60">
              <span class="text-amber-400 font-bold">▸</span> Deep Learning Fundamentals
            </div>
            <div class="flex items-center gap-2 bg-slate-900/55 rounded-xl px-3 py-2 border border-slate-700/60">
              <span class="text-amber-400 font-bold">▸</span> Generative AI &amp; RAG Concepts
            </div>
            <div class="flex items-center gap-2 bg-slate-900/55 rounded-xl px-3 py-2 border border-slate-700/60">
              <span class="text-amber-400 font-bold">▸</span> Reinforcement Learning
            </div>
            <div class="flex items-center gap-2 bg-slate-900/55 rounded-xl px-3 py-2 border border-slate-700/60">
              <span class="text-amber-400 font-bold">▸</span> Algorithms, DSA &amp; Web Apps
            </div>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2.5 pt-1">
          <button data-goto="projects" class="px-4 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold text-xs sm:text-sm transition shadow-lg shadow-amber-500/20">
            Explore 8 Featured Projects →
          </button>
          <button data-goto="skills" class="px-4 py-2.5 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-amber-200 border border-amber-400/30 font-semibold text-xs sm:text-sm transition">
            View Technical Stack
          </button>
        </div>
      </section>

      <!-- SECTION 2: SKILLS & STACK -->
      <section id="sec-skills" class="hud-section hidden panel-animate pointer-events-auto studio-glass rounded-3xl p-5 sm:p-6 w-full lg:max-w-[580px] max-h-full overflow-y-auto custom-scroll">
        <div class="flex items-center justify-between gap-2 mb-2.5">
          <span class="text-xs font-mono uppercase tracking-widest text-amber-400">02 // SKILLS &amp; TECH STACK</span>
          <span class="text-[11px] font-mono text-slate-400">Full-Stack &amp; AI Engineering</span>
        </div>

        <h2 class="text-xl sm:text-2xl font-extrabold text-white mb-4">Technical Skills &amp; Core Tools</h2>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <!-- Programming Languages -->
          <div class="studio-card rounded-2xl p-4">
            <div class="flex items-center gap-2 mb-2.5">
              <span class="w-2 h-2 rounded-full bg-amber-400"></span>
              <h3 class="text-sm font-bold text-amber-300">Programming Languages</h3>
            </div>
            <div class="flex flex-wrap gap-1.5">
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-amber-400/30 text-xs font-mono text-white">Python</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-amber-400/30 text-xs font-mono text-white">Java</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-amber-400/30 text-xs font-mono text-white">JavaScript</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-amber-400/30 text-xs font-mono text-white">SQL</span>
            </div>
          </div>

          <!-- AI, Data Science & ML -->
          <div class="studio-card rounded-2xl p-4">
            <div class="flex items-center gap-2 mb-2.5">
              <span class="w-2 h-2 rounded-full bg-teal-400"></span>
              <h3 class="text-sm font-bold text-teal-300">AI, Data Science &amp; ML</h3>
            </div>
            <div class="flex flex-wrap gap-1.5">
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-teal-400/30 text-xs font-mono text-white">NumPy</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-teal-400/30 text-xs font-mono text-white">Pandas</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-teal-400/30 text-xs font-mono text-white">Matplotlib</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-teal-400/30 text-xs font-mono text-white">Scikit-learn</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-teal-400/30 text-xs font-mono text-white">TensorFlow</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-teal-400/30 text-xs font-mono text-white">Keras</span>
            </div>
          </div>

          <!-- NLP & Generative AI -->
          <div class="studio-card rounded-2xl p-4">
            <div class="flex items-center gap-2 mb-2.5">
              <span class="w-2 h-2 rounded-full bg-sky-400"></span>
              <h3 class="text-sm font-bold text-sky-300">NLP &amp; Generative AI</h3>
            </div>
            <div class="flex flex-wrap gap-1.5">
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-sky-400/30 text-xs font-mono text-white">Transformers</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-sky-400/30 text-xs font-mono text-white">TF-IDF</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-sky-400/30 text-xs font-mono text-white">Text Classification</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-sky-400/30 text-xs font-mono text-white">Embeddings</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-sky-400/30 text-xs font-mono text-white">RAG Concepts</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-sky-400/30 text-xs font-mono text-white">LLM Fundamentals</span>
            </div>
          </div>

          <!-- Development Tools & Core CS -->
          <div class="studio-card rounded-2xl p-4">
            <div class="flex items-center gap-2 mb-2.5">
              <span class="w-2 h-2 rounded-full bg-rose-300"></span>
              <h3 class="text-sm font-bold text-rose-200">Dev Tools &amp; Core CS</h3>
            </div>
            <div class="flex flex-wrap gap-1.5">
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-rose-300/30 text-xs font-mono text-white">OOP</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-rose-300/30 text-xs font-mono text-white">Data Structures &amp; Algorithms</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-rose-300/30 text-xs font-mono text-white">Graph Algorithms</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-rose-300/30 text-xs font-mono text-white">MySQL</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-rose-300/30 text-xs font-mono text-white">Git &amp; GitHub</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-900/90 border border-rose-300/30 text-xs font-mono text-white">HTML / CSS / VS Code</span>
            </div>
          </div>
        </div>
      </section>

      <!-- SECTION 3: FEATURED PROJECTS -->
      <section id="sec-projects" class="hud-section hidden panel-animate pointer-events-auto studio-glass rounded-3xl p-5 sm:p-6 w-full lg:max-w-[640px] max-h-full overflow-y-auto custom-scroll">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
          <span class="text-xs font-mono uppercase tracking-widest text-amber-400">03 // FEATURED PROJECTS</span>
          <span class="text-[11px] font-mono text-slate-400">Click Cards or 3D Floating Plaques</span>
        </div>

        <h2 class="text-xl sm:text-2xl font-extrabold text-white mb-4">8 Engineered AI &amp; Software Repositories</h2>

        <div id="projects-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <!-- Populated dynamically via JS -->
        </div>
      </section>

      <!-- SECTION 4: EXPERIENCE & EDUCATION -->
      <section id="sec-experience" class="hud-section hidden panel-animate pointer-events-auto studio-glass rounded-3xl p-5 sm:p-6 w-full lg:max-w-[560px] max-h-full overflow-y-auto custom-scroll">
        <div class="flex items-center justify-between gap-2 mb-2.5">
          <span class="text-xs font-mono uppercase tracking-widest text-amber-400">04 // EXPERIENCE &amp; EDUCATION</span>
          <span class="text-[11px] font-mono text-slate-400">Industry &amp; Academic Track</span>
        </div>

        <!-- Internship -->
        <div class="mb-5">
          <h2 class="text-lg sm:text-xl font-bold text-white mb-2.5">Internship Experience</h2>
          <div class="studio-card rounded-2xl p-4 border-l-4 border-l-amber-400">
            <div class="flex flex-wrap items-start justify-between gap-2 mb-1">
              <h3 class="text-sm sm:text-base font-bold text-white">YBI Foundation — Data Science and Machine Learning Intern</h3>
              <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-full bg-amber-400/15 text-amber-300 border border-amber-400/35">2 Weeks</span>
            </div>
            <div class="text-xs font-mono text-slate-400 mb-2">
              Completed: February 18, 2024 · Credential ID: <span class="text-amber-300 select-all">7CKPBD2UO9EH0</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
              Completed practical data-science and machine-learning tasks involving data analysis, model-building concepts, and applied project work.
            </p>
          </div>
        </div>

        <!-- Education -->
        <div>
          <h2 class="text-lg sm:text-xl font-bold text-white mb-2.5">Education</h2>
          <div class="space-y-3">
            <div class="studio-card rounded-2xl p-4">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <h3 class="text-sm sm:text-base font-bold text-white">Master of Computer Applications — MCA</h3>
                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-full bg-teal-400/15 text-teal-300 border border-teal-400/35">2025 – 2027</span>
              </div>
              <p class="text-xs sm:text-sm text-amber-200 font-medium mt-1">Alliance University, Bengaluru</p>
            </div>

            <div class="studio-card rounded-2xl p-4">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <h3 class="text-sm sm:text-base font-bold text-white">Bachelor of Science — Computer Science</h3>
                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-full bg-slate-700/80 text-slate-300 border border-slate-600">2022 – 2025</span>
              </div>
              <p class="text-xs sm:text-sm text-amber-200 font-medium mt-1">Sri Ramakrishna College of Arts &amp; Science, Coimbatore</p>
            </div>
          </div>
        </div>
      </section>

      <!-- SECTION 5: CERTIFICATIONS & CONNECT -->
      <section id="sec-certifications" class="hud-section hidden panel-animate pointer-events-auto studio-glass rounded-3xl p-5 sm:p-6 w-full lg:max-w-[580px] max-h-full overflow-y-auto custom-scroll">
        <div class="flex items-center justify-between gap-2 mb-2.5">
          <span class="text-xs font-mono uppercase tracking-widest text-amber-400">05 // CERTIFICATIONS &amp; CONNECT</span>
          <span class="text-[11px] font-mono text-slate-400">8 Verified Credentials</span>
        </div>

        <h2 class="text-xl sm:text-2xl font-extrabold text-white mb-3">Courses &amp; Certifications</h2>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mb-5">
          <div class="studio-card rounded-xl p-3">
            <div class="text-xs font-bold text-white">Fundamentals of Reinforcement Learning</div>
            <div class="text-[11px] font-mono text-amber-300 mt-1">University of Alberta</div>
          </div>
          <div class="studio-card rounded-xl p-3">
            <div class="text-xs font-bold text-white">Neural Networks and Deep Learning</div>
            <div class="text-[11px] font-mono text-amber-300 mt-1">DeepLearning.AI</div>
          </div>
          <div class="studio-card rounded-xl p-3">
            <div class="text-xs font-bold text-white">Generative AI for Everyone</div>
            <div class="text-[11px] font-mono text-amber-300 mt-1">DeepLearning.AI</div>
          </div>
          <div class="studio-card rounded-xl p-3">
            <div class="text-xs font-bold text-white">NLP with Classification and Vector Spaces</div>
            <div class="text-[11px] font-mono text-amber-300 mt-1">DeepLearning.AI</div>
          </div>
          <div class="studio-card rounded-xl p-3">
            <div class="text-xs font-bold text-white">Applied Statistics for Data Analytics</div>
            <div class="text-[11px] font-mono text-amber-300 mt-1">DeepLearning.AI</div>
          </div>
          <div class="studio-card rounded-xl p-3">
            <div class="text-xs font-bold text-white">Computer Networks and Network Security</div>
            <div class="text-[11px] font-mono text-amber-300 mt-1">IBM</div>
          </div>
          <div class="studio-card rounded-xl p-3">
            <div class="text-xs font-bold text-white">Introduction to Software Engineering</div>
            <div class="text-[11px] font-mono text-amber-300 mt-1">IBM</div>
          </div>
          <div class="studio-card rounded-xl p-3">
            <div class="text-xs font-bold text-white">Introduction to Databases</div>
            <div class="text-[11px] font-mono text-amber-300 mt-1">Meta</div>
          </div>
        </div>

        <!-- Direct Contact Card -->
        <div class="rounded-2xl bg-slate-900/80 border border-amber-400/35 p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <div class="text-xs font-mono uppercase tracking-wider text-amber-400">Let's Build Together</div>
            <p class="text-xs sm:text-sm text-slate-300 mt-0.5">Open to AI/ML internships, Python/Java roles &amp; software collaborations.</p>
          </div>
          <div class="flex items-center gap-2 shrink-0">
            <a href="mailto:jeevaspidey@gmail.com" class="px-3.5 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold text-xs transition shadow-md">
              Email Jeeva
            </a>
            <button id="copy-email-btn" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-amber-200 border border-amber-400/35 font-mono text-xs transition">
              Copy Email
            </button>
          </div>
        </div>
      </section>

      <!-- RIGHT FLOATING AVATAR GESTURE & EXPRESSION CONTROLLER -->
      <aside class="pointer-events-auto self-end lg:self-end studio-glass rounded-2xl p-2 sm:p-2.5 flex lg:flex-col items-center gap-1.5 shadow-xl">
        <span class="hidden lg:block text-[10px] font-mono uppercase tracking-widest text-amber-300/90 px-2 pt-1 pb-0.5">Avatar Pose</span>
        <button data-gesture="wave" class="gesture-pill active px-3 py-1.5 rounded-xl border border-transparent text-xs font-semibold text-slate-300 hover:text-white transition w-full text-center">
          👋 Wave
        </button>
        <button data-gesture="present" class="gesture-pill px-3 py-1.5 rounded-xl border border-transparent text-xs font-semibold text-slate-300 hover:text-white transition w-full text-center">
          ✨ Present
        </button>
        <button data-gesture="think" class="gesture-pill px-3 py-1.5 rounded-xl border border-transparent text-xs font-semibold text-slate-300 hover:text-white transition w-full text-center">
          🤔 Think
        </button>
        <button data-gesture="focus" class="gesture-pill px-3 py-1.5 rounded-xl border border-transparent text-xs font-semibold text-slate-300 hover:text-white transition w-full text-center">
          💻 Focus
        </button>
      </aside>

    </main>

    <!-- BOTTOM NAVIGATION BAR -->
    <footer class="pointer-events-auto flex justify-center">
      <nav class="studio-glass rounded-2xl p-1.5 flex items-center gap-1 sm:gap-1.5 overflow-x-auto max-w-full" aria-label="Portfolio Sections">
        <button data-section="overview" class="nav-pill active px-3 py-2 sm:px-4 sm:py-2 rounded-xl border border-transparent text-xs sm:text-sm font-semibold text-slate-300 hover:text-white whitespace-nowrap transition flex items-center gap-1.5">
          <span class="font-mono text-[11px] text-amber-400">01</span>
          <span>Studio Overview</span>
        </button>
        <button data-section="skills" class="nav-pill px-3 py-2 sm:px-4 sm:py-2 rounded-xl border border-transparent text-xs sm:text-sm font-semibold text-slate-300 hover:text-white whitespace-nowrap transition flex items-center gap-1.5">
          <span class="font-mono text-[11px] text-amber-400">02</span>
          <span>Skills &amp; Stack</span>
        </button>
        <button data-section="projects" class="nav-pill px-3 py-2 sm:px-4 sm:py-2 rounded-xl border border-transparent text-xs sm:text-sm font-semibold text-slate-300 hover:text-white whitespace-nowrap transition flex items-center gap-1.5">
          <span class="font-mono text-[11px] text-amber-400">03</span>
          <span>Featured Projects</span>
        </button>
        <button data-section="experience" class="nav-pill px-3 py-2 sm:px-4 sm:py-2 rounded-xl border border-transparent text-xs sm:text-sm font-semibold text-slate-300 hover:text-white whitespace-nowrap transition flex items-center gap-1.5">
          <span class="font-mono text-[11px] text-amber-400">04</span>
          <span>Experience &amp; Education</span>
        </button>
        <button data-section="certifications" class="nav-pill px-3 py-2 sm:px-4 sm:py-2 rounded-xl border border-transparent text-xs sm:text-sm font-semibold text-slate-300 hover:text-white whitespace-nowrap transition flex items-center gap-1.5">
          <span class="font-mono text-[11px] text-amber-400">05</span>
          <span>Certifications &amp; Connect</span>
        </button>
      </nav>
    </footer>

  </div>

  <!-- Copy Notification Toast -->
  <div id="copy-toast" class="fixed bottom-20 right-5 z-50 hidden studio-glass rounded-xl px-4 py-2.5 border border-amber-400/60 text-xs font-mono text-amber-200 shadow-2xl">
    Copied jeevaspidey@gmail.com to clipboard!
  </div>

  <script>
    /**
     * =========================================================================
     * 1. CANONICAL PORTFOLIO DATA (Jeeva P)
     * =========================================================================
     */
    const PROJECTS = [
      {
        id: 'ai-coach',
        icon: '🤖',
        title: 'AI Interview Coach',
        description: 'AI-focused project exploring interview preparation, structured practice, and intelligent feedback workflows.',
        tags: ['Python', 'AI Workflows', 'NLP'],
        url: 'https://github.com/jeeva477/ai_coach',
        accent: '#fbbf24'
      },
      {
        id: 'nlp',
        icon: '📝',
        title: 'Natural Language Processing',
        description: 'A collection of NLP implementations covering text preprocessing, feature extraction, classification, and language-processing concepts.',
        tags: ['NLP', 'TF-IDF', 'Text Classification'],
        url: 'https://github.com/jeeva477/NLP',
        accent: '#38bdf8'
      },
      {
        id: 'deep-learning',
        icon: '🧠',
        title: 'Deep Learning Experiments',
        description: 'Deep-learning implementations and experiments focused on neural networks, model training, and evaluation.',
        tags: ['TensorFlow', 'Keras', 'Neural Networks'],
        url: 'https://github.com/jeeva477/Deep-Learning',
        accent: '#2dd4bf'
      },
      {
        id: 'breast-cancer',
        icon: '🎗️',
        title: 'Breast Cancer Prediction',
        description: 'Machine-learning classification project involving data preparation, feature engineering, model training, and evaluation.',
        tags: ['Scikit-learn', 'Pandas', 'Classification'],
        url: 'https://github.com/jeeva477/Breast-cancer',
        accent: '#fda4af'
      },
      {
        id: 'renewable-energy',
        icon: '⚡',
        title: 'Hybrid Renewable Energy System',
        description: 'Project exploring a hybrid energy-generation model combining solar, wind, and hydro power sources.',
        tags: ['Energy Modeling', 'Simulation', 'Analytics'],
        url: 'https://github.com/jeeva477/hybrid-renewable-energy-using-solar-wind-hydro-power-plant',
        accent: '#f59e0b'
      },
      {
        id: 'shortest-route',
        icon: '🗺️',
        title: 'Shortest Route Optimization',
        description: "Graph-based route-finding project using Dijkstra's algorithm to identify efficient paths between locations.",
        tags: ['Python', 'NetworkX', 'Streamlit', 'Map Integration'],
        url: 'https://github.com/jeeva477/shortest-route-',
        accent: '#38bdf8'
      },
      {
        id: 'rl',
        icon: '🎮',
        title: 'Reinforcement Learning',
        description: 'Repository containing reinforcement-learning implementations, experiments, and algorithmic practice.',
        tags: ['Python', 'RL Agents', 'Algorithms'],
        url: 'https://github.com/jeeva477/RL',
        accent: '#2dd4bf'
      },
      {
        id: 'resume-agent',
        icon: '📄',
        title: 'Resume Agent',
        description: 'AI-oriented project exploring intelligent resume-related functionality and automation concepts.',
        tags: ['Generative AI', 'LLM', 'Automation'],
        url: 'https://github.com/jeeva477/resume-agent',
        accent: '#fbbf24'
      }
    ];

    function renderProjectsUI() {
      const container = document.getElementById('projects-list');
      if (!container) return;
      container.innerHTML = PROJECTS.map(p => `
        <a href="${p.url}" target="_blank" rel="noopener noreferrer" class="studio-card rounded-2xl p-4 flex flex-col justify-between group">
          <div>
            <div class="flex items-start justify-between gap-2 mb-1.5">
              <div class="flex items-center gap-2">
                <span class="text-base">${p.icon}</span>
                <h3 class="text-sm font-bold text-white group-hover:text-amber-300 transition">${p.title}</h3>
              </div>
              <svg class="w-4 h-4 text-slate-400 group-hover:text-amber-300 shrink-0 transition transform group-hover:translate-x-0.5 group-hover:-translate-y-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
              </svg>
            </div>
            <p class="text-xs text-slate-300 leading-relaxed mb-3">${p.description}</p>
          </div>
          <div class="flex flex-wrap gap-1.5">
            ${p.tags.map(t => `<span class="text-[10px] font-mono px-2 py-0.5 rounded-md bg-slate-900/90 text-amber-200 border border-amber-400/25">${t}</span>`).join('')}
          </div>
        </a>
      `).join('');
    }

    /**
     * =========================================================================
     * 2. THREE.JS ARCHITECTURAL WARM STUDIO & REALISTIC 3D HUMANOID AVATAR
     * =========================================================================
     */
    let scene, camera, renderer, controls, raycaster;
    const pointerNDC = new THREE.Vector2(0, 0);
    const normalizedMouse = { x: 0, y: 0 };

    // Character Articulated Hierarchy & Animation Handles
    const avatarRig = {
      root: null,
      pelvis: null,
      spine: null,
      chest: null,
      neck: null,
      head: null,
      leftEyePupil: null,
      rightEyePupil: null,
      leftEyelid: null,
      rightEyelid: null,
      leftEyebrow: null,
      rightEyebrow: null,
      mouthSmile: null,
      leftShoulder: null,
      leftElbow: null,
      leftWrist: null,
      rightShoulder: null,
      rightElbow: null,
      rightWrist: null,
      leftHip: null,
      rightHip: null
    };

    // Gesture & Blink State
    let currentGesture = 'wave';
    let gestureTriggerTime = 0;
    let nextBlinkTime = 2.5;
    let blinkProgress = 0;
    let isBlinking = false;

    // Spatial Project Plaques & Dust Motes
    const plaqueMeshes = [];
    let dustParticles = null;
    let hoveredPlaque = null;

    // Camera Flight Choreography
    const cameraFlight = {
      active: false,
      targetPos: new THREE.Vector3(1.15, 1.52, 3.25),
      targetLookAt: new THREE.Vector3(-0.35, 1.28, 0.0)
    };

    const CAMERA_VIEWS = {
      overview: {
        pos: new THREE.Vector3(1.15, 1.52, 3.25),
        lookAt: new THREE.Vector3(-0.42, 1.28, 0.0),
        mobilePos: new THREE.Vector3(0.15, 1.52, 3.55),
        mobileLookAt: new THREE.Vector3(0.0, 1.22, 0.0)
      },
      skills: {
        pos: new THREE.Vector3(1.65, 1.62, 2.95),
        lookAt: new THREE.Vector3(-0.35, 1.32, 0.0),
        mobilePos: new THREE.Vector3(0.4, 1.58, 3.35),
        mobileLookAt: new THREE.Vector3(0.0, 1.28, 0.0)
      },
      projects: {
        pos: new THREE.Vector3(0.95, 1.72, 3.85),
        lookAt: new THREE.Vector3(-0.45, 1.32, 0.0),
        mobilePos: new THREE.Vector3(0.0, 1.68, 4.1),
        mobileLookAt: new THREE.Vector3(0.0, 1.28, 0.0)
      },
      experience: {
        pos: new THREE.Vector3(0.68, 1.56, 2.65),
        lookAt: new THREE.Vector3(-0.32, 1.36, 0.0),
        mobilePos: new THREE.Vector3(0.0, 1.56, 3.0),
        mobileLookAt: new THREE.Vector3(0.0, 1.32, 0.0)
      },
      certifications: {
        pos: new THREE.Vector3(1.32, 1.54, 3.05),
        lookAt: new THREE.Vector3(-0.38, 1.30, 0.0),
        mobilePos: new THREE.Vector3(0.1, 1.54, 3.4),
        mobileLookAt: new THREE.Vector3(0.0, 1.26, 0.0)
      }
    };

    /**
     * Helper: Create high-resolution texture for 3D floating project plaques
     */
    function createPlaqueTexture(project) {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 220;
      const ctx = canvas.getContext('2d');

      // Frosted dark slate rounded card
      ctx.fillStyle = 'rgba(20, 24, 34, 0.92)';
      roundRect(ctx, 10, 10, 492, 200, 28);
      ctx.fill();

      // Warm gold accent border
      ctx.lineWidth = 4;
      ctx.strokeStyle = project.accent || '#fbbf24';
      roundRect(ctx, 10, 10, 492, 200, 28);
      ctx.stroke();

      // Top badge
      ctx.fillStyle = 'rgba(251, 191, 36, 0.16)';
      roundRect(ctx, 28, 26, 175, 32, 12);
      ctx.fill();
      ctx.font = 'bold 16px "JetBrains Mono", monospace';
      ctx.fillStyle = project.accent || '#fbbf24';
      ctx.fillText('GITHUB PROJECT', 42, 47);

      // Project Title
      ctx.font = 'bold 28px "Plus Jakarta Sans", sans-serif';
      ctx.fillStyle = '#f8fafc';
      const titleStr = `${project.icon} ${project.title}`;
      ctx.fillText(titleStr.length > 26 ? titleStr.slice(0, 25) + '…' : titleStr, 28, 96);

      // Tags line
      ctx.font = '18px "JetBrains Mono", monospace';
      ctx.fillStyle = '#94a3b8';
      ctx.fillText(project.tags.slice(0, 3).join(' · '), 28, 140);

      // Call to action
      ctx.font = 'bold 17px "JetBrains Mono", monospace';
      ctx.fillStyle = '#fde68a';
      ctx.fillText('Click plaque to inspect →', 28, 182);

      const tex = new THREE.CanvasTexture(canvas);
      tex.anisotropy = 4;
      return tex;
    }

    /**
     * Helper: Create glowing code/AI dashboard texture for workstation display
     */
    function createLaptopScreenTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 320;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#0f131a';
      ctx.fillRect(0, 0, 512, 320);

      // Top editor bar
      ctx.fillStyle = '#191f2c';
      ctx.fillRect(0, 0, 512, 34);
      const dots = ['#fda4af', '#fbbf24', '#2dd4bf'];
      dots.forEach((c, i) => {
        ctx.fillStyle = c;
        ctx.beginPath();
        ctx.arc(22 + i * 18, 17, 5, 0, Math.PI * 2);
        ctx.fill();
      });
      ctx.font = '14px "JetBrains Mono", monospace';
      ctx.fillStyle = '#94a3b8';
      ctx.fillText('jeeva_ai_pipeline.py — Studio', 85, 22);

      // Syntax-highlighted Python/AI snippet
      const lines = [
        { color: '#fbbf24', text: 'import torch, transformers as tr' },
        { color: '#38bdf8', text: 'class PracticalAIAgent:' },
        { color: '#f8fafc', text: '    def __init__(self, engineer="Jeeva P"):' },
        { color: '#2dd4bf', text: '        self.stack = ["Python", "Java", "ML"]' },
        { color: '#fda4af', text: '        self.loop = "Learn -> Build -> Improve"' },
        { color: '#38bdf8', text: '    def evaluate(self, metrics):' },
        { color: '#fbbf24', text: '        return {"accuracy": 0.984, "ready": True}' }
      ];
      ctx.font = '15px "JetBrains Mono", monospace';
      lines.forEach((l, idx) => {
        ctx.fillStyle = l.color;
        ctx.fillText(l.text, 22, 68 + idx * 30);
      });

      // Bottom status bar
      ctx.fillStyle = 'rgba(251, 191, 36, 0.18)';
      ctx.fillRect(0, 286, 512, 34);
      ctx.fillStyle = '#fde68a';
      ctx.font = 'bold 13px "JetBrains Mono", monospace';
      ctx.fillText('● MODEL READY · ALLIANCE UNIV MCA · BENGALURU', 20, 308);

      return new THREE.CanvasTexture(canvas);
    }

    function roundRect(ctx, x, y, w, h, r) {
      ctx.beginPath();
      ctx.moveTo(x + r, y);
      ctx.lineTo(x + w - r, y);
      ctx.quadraticCurveTo(x + w, y, x + w, y + r);
      ctx.lineTo(x + w, y + h - r);
      ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
      ctx.lineTo(x + r, y + h);
      ctx.quadraticCurveTo(x, y + h, x, y + h - r);
      ctx.lineTo(x, y + r);
      ctx.quadraticCurveTo(x, y, x + r, y);
      ctx.closePath();
    }

    /**
     * Build Anatomically Proportioned, Expressive 3D Humanoid Developer
     */
    function buildHumanDeveloperAvatar() {
      const root = new THREE.Group();
      root.position.set(0.18, 0, 0); // Positioned gracefully on right side of desktop composition
      avatarRig.root = root;

      // Subsurface-like Warm Golden-Tan Skin Material
      const skinMat = new THREE.MeshPhysicalMaterial({
        color: 0xd89b74,
        roughness: 0.44,
        metalness: 0.02,
        clearcoat: 0.16,
        clearcoatRoughness: 0.55,
        sheen: 0.35,
        sheenColor: new THREE.Color(0xffbfa3)
      });

      // Darker warm shade for nostrils/lips/creases
      const lipMat = new THREE.MeshPhysicalMaterial({
        color: 0xb56e54,
        roughness: 0.5,
        clearcoat: 0.2
      });

      // Modern Textured Dark Hair Material (#1b1d24)
      const hairMat = new THREE.MeshStandardMaterial({
        color: 0x1b1d24,
        roughness: 0.62,
        metalness: 0.08
      });

      // Fitted Smart-Casual Dark Navy Polo / Crew-Neck Shirt (#1a273d)
      const shirtMat = new THREE.MeshPhysicalMaterial({
        color: 0x1a273d,
        roughness: 0.72,
        metalness: 0.04,
        sheen: 0.45,
        sheenColor: new THREE.Color(0x3b5278)
      });

      // Tailored Collar Accent
      const collarMat = new THREE.MeshPhysicalMaterial({
        color: 0x23334f,
        roughness: 0.65,
        sheen: 0.5,
        sheenColor: new THREE.Color(0x526d9c)
      });

      // Dark Charcoal Trousers (#22252d)
      const trouserMat = new THREE.MeshStandardMaterial({
        color: 0x22252d,
        roughness: 0.78,
        metalness: 0.05
      });

      // Sleek Sneakers / Studio Footwear
      const shoeMat = new THREE.MeshStandardMaterial({
        color: 0x15171e,
        roughness: 0.45
      });
      const soleMat = new THREE.MeshStandardMaterial({
        color: 0xe2e8f0,
        roughness: 0.6
      });

      // --- PELVIS & LOWER BODY ---
      const pelvis = new THREE.Group();
      pelvis.position.set(0, 0.94, 0);
      root.add(pelvis);
      avatarRig.pelvis = pelvis;

      const hipMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.165, 0.16, 0.22, 24), trouserMat);
      hipMesh.scale.set(1.12, 1, 0.78);
      hipMesh.castShadow = true;
      pelvis.add(hipMesh);

      // Belt & Brushed Gold Buckle
      const belt = new THREE.Mesh(new THREE.CylinderGeometry(0.169, 0.169, 0.036, 24), new THREE.MeshStandardMaterial({ color: 0x14151a, roughness: 0.4 }));
      belt.scale.set(1.12, 1, 0.79);
      belt.position.y = 0.085;
      pelvis.add(belt);

      const buckle = new THREE.Mesh(new THREE.BoxGeometry(0.05, 0.042, 0.02), new THREE.MeshStandardMaterial({ color: 0xfbbf24, metalness: 0.85, roughness: 0.25 }));
      buckle.position.set(0, 0.085, 0.132);
      pelvis.add(buckle);

      // Left & Right Legs (Standing casually with slight natural stance)
      function createLeg(sideSign) {
        const hipJoint = new THREE.Group();
        hipJoint.position.set(sideSign * 0.095, -0.08, 0);
        pelvis.add(hipJoint);

        // Thigh
        const thigh = new THREE.Mesh(new THREE.CylinderGeometry(0.082, 0.066, 0.42, 20), trouserMat);
        thigh.position.y = -0.21;
        thigh.castShadow = true;
        hipJoint.add(thigh);

        // Knee + Calf
        const calf = new THREE.Mesh(new THREE.CylinderGeometry(0.064, 0.048, 0.42, 20), trouserMat);
        calf.position.set(0, -0.60, -0.01);
        calf.castShadow = true;
        hipJoint.add(calf);

        // Studio Sneaker
        const shoeGroup = new THREE.Group();
        shoeGroup.position.set(0, -0.82, 0.035);
        const upper = new THREE.Mesh(new THREE.BoxGeometry(0.095, 0.065, 0.21), shoeMat);
        upper.position.y = 0.025;
        upper.castShadow = true;
        const sole = new THREE.Mesh(new THREE.BoxGeometry(0.102, 0.024, 0.22), soleMat);
        sole.position.y = -0.01;
        shoeGroup.add(upper, sole);
        hipJoint.add(shoeGroup);

        return hipJoint;
      }

      avatarRig.leftHip = createLeg(1);
      avatarRig.rightHip = createLeg(-1);
      avatarRig.leftHip.rotation.z = -0.025;
      avatarRig.rightHip.rotation.z = 0.025;

      // --- SPINE & SCULPTED TORSO ---
      const spine = new THREE.Group();
      spine.position.set(0, 0.1, 0);
      pelvis.add(spine);
      avatarRig.spine = spine;

      // Abdomen / Waist
      const waist = new THREE.Mesh(new THREE.CylinderGeometry(0.175, 0.162, 0.24, 24), shirtMat);
      waist.scale.set(1.12, 1, 0.76);
      waist.position.y = 0.12;
      waist.castShadow = true;
      spine.add(waist);

      // Upper Chest (Breathing Pivot)
      const chest = new THREE.Group();
      chest.position.set(0, 0.24, 0);
      spine.add(chest);
      avatarRig.chest = chest;

      const ribcage = new THREE.Mesh(new THREE.CylinderGeometry(0.205, 0.175, 0.28, 28), shirtMat);
      ribcage.scale.set(1.18, 1, 0.76);
      ribcage.position.y = 0.13;
      ribcage.castShadow = true;
      chest.add(ribcage);

      // Rounded Shoulders Cap
      const shoulderBridge = new THREE.Mesh(new THREE.SphereGeometry(0.21, 24, 18), shirtMat);
      shoulderBridge.scale.set(1.18, 0.42, 0.74);
      shoulderBridge.position.y = 0.255;
      chest.add(shoulderBridge);

      // Tailored Polo Collar & Placket
      const collarRing = new THREE.Mesh(new THREE.TorusGeometry(0.088, 0.022, 14, 28), collarMat);
      collarRing.rotation.x = Math.PI / 2.15;
      collarRing.position.set(0, 0.285, 0.012);
      chest.add(collarRing);

      const placket = new THREE.Mesh(new THREE.BoxGeometry(0.036, 0.13, 0.015), collarMat);
      placket.position.set(0, 0.205, 0.152);
      chest.add(placket);

      // Subtle Amber Studio Lapel Pin
      const lapelPin = new THREE.Mesh(
        new THREE.OctahedronGeometry(0.012, 0),
        new THREE.MeshStandardMaterial({ color: 0xfbbf24, emissive: 0xf59e0b, emissiveIntensity: 0.6, metalness: 0.8, roughness: 0.2 })
      );
      lapelPin.position.set(0.085, 0.20, 0.145);
      chest.add(lapelPin);

      // --- NECK & EXPRESSIVE SCULPTED HEAD ---
      const neck = new THREE.Group();
      neck.position.set(0, 0.28, 0.005);
      chest.add(neck);
      avatarRig.neck = neck;

      const neckMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.062, 0.072, 0.12, 20), skinMat);
      neckMesh.position.y = 0.055;
      neckMesh.castShadow = true;
      neck.add(neckMesh);

      const head = new THREE.Group();
      head.position.set(0, 0.12, 0.01);
      neck.add(head);
      avatarRig.head = head;

      // Cranium & Smooth Jawline Sculpt
      const cranium = new THREE.Mesh(new THREE.SphereGeometry(0.128, 32, 32), skinMat);
      cranium.scale.set(0.92, 1.08, 0.98);
      cranium.position.y = 0.115;
      cranium.castShadow = true;
      head.add(cranium);

      const jaw = new THREE.Mesh(new THREE.SphereGeometry(0.098, 24, 24), skinMat);
      jaw.scale.set(0.86, 0.88, 0.92);
      jaw.position.set(0, 0.055, 0.018);
      jaw.castShadow = true;
      head.add(jaw);

      // Sculpted Nose Bridge & Tip
      const noseBridge = new THREE.Mesh(new THREE.CylinderGeometry(0.011, 0.018, 0.052, 14), skinMat);
      noseBridge.rotation.x = -0.24;
      noseBridge.position.set(0, 0.105, 0.122);
      head.add(noseBridge);

      const noseTip = new THREE.Mesh(new THREE.SphereGeometry(0.017, 14, 14), skinMat);
      noseTip.scale.set(1.1, 0.85, 1.0);
      noseTip.position.set(0, 0.082, 0.132);
      head.add(noseTip);

      // Ears
      [-1, 1].forEach(side => {
        const ear = new THREE.Mesh(new THREE.SphereGeometry(0.024, 14, 14), skinMat);
        ear.scale.set(0.45, 1.15, 0.75);
        ear.position.set(side * 0.116, 0.102, -0.005);
        head.add(ear);
      });

      // --- EXPRESSIVE EYES (Sclera, Warm Dark Brown Iris, Pupil, Specular Catchlight & Animated Eyelids) ---
      const scleraMat = new THREE.MeshPhysicalMaterial({
        color: 0xf8fafc,
        roughness: 0.15,
        clearcoat: 0.9
      });
      const irisMat = new THREE.MeshStandardMaterial({
        color: 0x2b1d14,
        roughness: 0.25
      });
      const pupilMat = new THREE.MeshBasicMaterial({ color: 0x090a0f });
      const catchlightMat = new THREE.MeshBasicMaterial({ color: 0xffffff });

      function buildEye(sideSign) {
        const eyeSocket = new THREE.Group();
        eyeSocket.position.set(sideSign * 0.044, 0.118, 0.104);
        head.add(eyeSocket);

        // Eyeball
        const eyeball = new THREE.Mesh(new THREE.SphereGeometry(0.021, 20, 20), scleraMat);
        eyeball.scale.set(1.05, 0.92, 0.85);
        eyeSocket.add(eyeball);

        // Moving Iris + Pupil Group (tracks cursor in real time!)
        const gazeGroup = new THREE.Group();
        gazeGroup.position.z = 0.016;
        eyeSocket.add(gazeGroup);

        const iris = new THREE.Mesh(new THREE.CircleGeometry(0.011, 20), irisMat);
        gazeGroup.add(iris);

        const pupil = new THREE.Mesh(new THREE.CircleGeometry(0.0055, 16), pupilMat);
        pupil.position.z = 0.0006;
        gazeGroup.add(pupil);

        // Specular Catchlight Dot for life-like spark
        const catchlight = new THREE.Mesh(new THREE.CircleGeometry(0.0023, 10), catchlightMat);
        catchlight.position.set(0.0035, 0.0038, 0.0012);
        gazeGroup.add(catchlight);

        // Upper Eyelid for natural blinking
        const eyelid = new THREE.Mesh(
          new THREE.SphereGeometry(0.0225, 20, 14, 0, Math.PI * 2, 0, Math.PI * 0.52),
          skinMat
        );
        eyelid.scale.set(1.08, 0.96, 0.92);
        eyelid.rotation.x = -Math.PI * 0.48; // Open state
        eyeSocket.add(eyelid);

        return { gazeGroup, eyelid };
      }

      const leftEye = buildEye(1);
      const rightEye = buildEye(-1);
      avatarRig.leftEyePupil = leftEye.gazeGroup;
      avatarRig.rightEyePupil = rightEye.gazeGroup;
      avatarRig.leftEyelid = leftEye.eyelid;
      avatarRig.rightEyelid = rightEye.eyelid;

      // Natural Sculpted Eyebrows
      function buildEyebrow(sideSign) {
        const brow = new THREE.Mesh(new THREE.BoxGeometry(0.044, 0.0085, 0.014), hairMat);
        brow.position.set(sideSign * 0.045, 0.146, 0.112);
        brow.rotation.z = sideSign * -0.06;
        brow.rotation.y = sideSign * 0.18;
        head.add(brow);
        return brow;
      }
      avatarRig.leftEyebrow = buildEyebrow(1);
      avatarRig.rightEyebrow = buildEyebrow(-1);

      // Subtle Warm Friendly Smile
      const smileCurve = new THREE.TorusGeometry(0.024, 0.0042, 10, 20, Math.PI * 0.72);
      const smileMesh = new THREE.Mesh(smileCurve, lipMat);
      smileMesh.rotation.z = Math.PI * 1.14;
      smileMesh.rotation.x = -0.15;
      smileMesh.position.set(0, 0.056, 0.114);
      head.add(smileMesh);
      avatarRig.mouthSmile = smileMesh;

      // --- MODERN TEXTURED QUIFF HAIR (#1b1d24) ---
      const hairGroup = new THREE.Group();
      head.add(hairGroup);

      // Back & Sides Cap
      const hairCap = new THREE.Mesh(
        new THREE.SphereGeometry(0.133, 28, 24, 0, Math.PI * 2, 0, Math.PI * 0.62),
        hairMat
      );
      hairCap.scale.set(0.95, 1.08, 1.02);
      hairCap.position.set(0, 0.122, -0.008);
      hairCap.rotation.x = -0.18;
      hairCap.castShadow = true;
      hairGroup.add(hairCap);

      // Textured Front Quiff Volume Locks
      const quiffVolumes = [
        { pos: [0, 0.238, 0.045], scale: [1.1, 0.65, 1.25], rot: [0.28, 0.05, -0.08], r: 0.072 },
        { pos: [-0.042, 0.228, 0.032], scale: [0.95, 0.6, 1.15], rot: [0.22, -0.15, 0.12], r: 0.062 },
        { pos: [0.046, 0.225, 0.028], scale: [0.95, 0.58, 1.12], rot: [0.24, 0.18, -0.15], r: 0.060 },
        { pos: [0, 0.205, -0.065], scale: [1.15, 0.85, 1.05], rot: [-0.2, 0, 0], r: 0.085 }
      ];
      quiffVolumes.forEach(q => {
        const lock = new THREE.Mesh(new THREE.SphereGeometry(q.r, 18, 16), hairMat);
        lock.scale.set(...q.scale);
        lock.position.set(...q.pos);
        lock.rotation.set(...q.rot);
        lock.castShadow = true;
        hairGroup.add(lock);
      });

      // Sideburns
      [-1, 1].forEach(side => {
        const sb = new THREE.Mesh(new THREE.BoxGeometry(0.014, 0.055, 0.032), hairMat);
        sb.position.set(side * 0.114, 0.125, 0.022);
        hairGroup.add(sb);
      });

      // --- ARTICULATED SHOULDERS, ARMS, ELBOWS, FOREARMS & HANDS WITH FINGERS ---
      function buildArticulatedArm(sideSign) {
        // sideSign: +1 = Character's Left Arm (Viewer's Right), -1 = Character's Right Arm (Viewer's Left)
        const shoulder = new THREE.Group();
        shoulder.position.set(sideSign * 0.245, 0.235, 0);
        chest.add(shoulder);

        // Polo Sleeve Cuff
        const sleeve = new THREE.Mesh(new THREE.CylinderGeometry(0.066, 0.058, 0.15, 18), shirtMat);
        sleeve.position.y = -0.065;
        sleeve.castShadow = true;
        shoulder.add(sleeve);

        // Upper Arm Skin
        const upperArm = new THREE.Mesh(new THREE.CylinderGeometry(0.053, 0.046, 0.16, 16), skinMat);
        upperArm.position.y = -0.19;
        upperArm.castShadow = true;
        shoulder.add(upperArm);

        // Elbow Joint
        const elbow = new THREE.Group();
        elbow.position.set(0, -0.27, 0);
        shoulder.add(elbow);

        const elbowJointCap = new THREE.Mesh(new THREE.SphereGeometry(0.045, 14, 14), skinMat);
        elbow.add(elbowJointCap);

        // Forearm
        const forearm = new THREE.Mesh(new THREE.CylinderGeometry(0.045, 0.036, 0.24, 16), skinMat);
        forearm.position.y = -0.12;
        forearm.castShadow = true;
        elbow.add(forearm);

        // Wrist & Sculpted Hand with 5 Fingers
        const wrist = new THREE.Group();
        wrist.position.set(0, -0.245, 0);
        elbow.add(wrist);

        const palm = new THREE.Mesh(new THREE.BoxGeometry(0.054, 0.068, 0.024), skinMat);
        palm.position.y = -0.032;
        palm.castShadow = true;
        wrist.add(palm);

        // 4 Articulated Fingers
        for (let f = 0; f < 4; f++) {
          const fingerLen = f === 1 || f === 2 ? 0.048 : 0.041;
          const finger = new THREE.Mesh(new THREE.CylinderGeometry(0.0062, 0.0052, fingerLen, 10), skinMat);
          finger.position.set((f - 1.5) * 0.0125, -0.066 - fingerLen * 0.45, 0.004);
          finger.rotation.x = 0.18;
          wrist.add(finger);
        }

        // Opposable Thumb
        const thumb = new THREE.Mesh(new THREE.CylinderGeometry(0.007, 0.006, 0.038, 10), skinMat);
        thumb.position.set(-sideSign * 0.032, -0.038, 0.012);
        thumb.rotation.z = sideSign * 0.55;
        thumb.rotation.x = 0.35;
        wrist.add(thumb);

        return { shoulder, elbow, wrist };
      }

      const leftArm = buildArticulatedArm(1);
      const rightArm = buildArticulatedArm(-1);

      avatarRig.leftShoulder = leftArm.shoulder;
      avatarRig.leftElbow = leftArm.elbow;
      avatarRig.leftWrist = leftArm.wrist;

      avatarRig.rightShoulder = rightArm.shoulder;
      avatarRig.rightElbow = rightArm.elbow;
      avatarRig.rightWrist = rightArm.wrist;

      scene.add(root);
    }

    /**
     * Build Warm Architectural Studio Environment & Glass-Walnut Workstation Console
     */
    function buildArchitecturalStudio() {
      // 1. Curved Studio Floor with Soft Satin Reflection
      const floorGeo = new THREE.CircleGeometry(14, 64);
      const floorMat = new THREE.MeshStandardMaterial({
        color: 0x161922,
        roughness: 0.42,
        metalness: 0.25
      });
      const floor = new THREE.Mesh(floorGeo, floorMat);
      floor.rotation.x = -Math.PI / 2;
      floor.receiveShadow = true;
      scene.add(floor);

      // Subtle Concentric Architectural Floor Rings (Warm Gold & Teal)
      const ring1 = new THREE.Mesh(
        new THREE.RingGeometry(1.55, 1.58, 72),
        new THREE.MeshBasicMaterial({ color: 0xfbbf24, side: THREE.DoubleSide, transparent: true, opacity: 0.26 })
      );
      ring1.rotation.x = -Math.PI / 2;
      ring1.position.y = 0.003;
      scene.add(ring1);

      const ring2 = new THREE.Mesh(
        new THREE.RingGeometry(2.65, 2.675, 96),
        new THREE.MeshBasicMaterial({ color: 0x2dd4bf, side: THREE.DoubleSide, transparent: true, opacity: 0.16 })
      );
      ring2.rotation.x = -Math.PI / 2;
      ring2.position.y = 0.003;
      scene.add(ring2);

      // Architectural Background Vertical Light Pillars
      const pillarPositions = [
        { x: -3.2, z: -3.6, color: 0xf59e0b },
        { x: 3.4, z: -3.2, color: 0x38bdf8 },
        { x: 0.2, z: -4.4, color: 0xfbbf24 }
      ];
      pillarPositions.forEach(p => {
        const strip = new THREE.Mesh(
          new THREE.BoxGeometry(0.035, 3.8, 0.035),
          new THREE.MeshBasicMaterial({ color: p.color, transparent: true, opacity: 0.35 })
        );
        strip.position.set(p.x, 1.9, p.z);
        scene.add(strip);
      });

      // 2. Sleek Floating Glass-and-Walnut Workstation Console in front of Character
      const deskGroup = new THREE.Group();
      deskGroup.position.set(0.18, 0.86, 0.44);
      scene.add(deskGroup);

      // Rich Walnut Wood Rim Base
      const walnutMat = new THREE.MeshStandardMaterial({
        color: 0x4a2e1b,
        roughness: 0.48,
        metalness: 0.12
      });
      const walnutFrame = new THREE.Mesh(new THREE.BoxGeometry(0.92, 0.028, 0.42), walnutMat);
      walnutFrame.castShadow = true;
      walnutFrame.receiveShadow = true;
      deskGroup.add(walnutFrame);

      // Frosted Tinted Glass Top
      const glassTopMat = new THREE.MeshPhysicalMaterial({
        color: 0x1e293b,
        roughness: 0.15,
        metalness: 0.1,
        transmission: 0.45,
        transparent: true,
        opacity: 0.78
      });
      const glassTop = new THREE.Mesh(new THREE.BoxGeometry(0.88, 0.012, 0.38), glassTopMat);
      glassTop.position.y = 0.018;
      deskGroup.add(glassTop);

      // Minimalist Matte-Black Architectural Desk Pedestal Leg
      const legMesh = new THREE.Mesh(
        new THREE.CylinderGeometry(0.026, 0.038, 0.86, 16),
        new THREE.MeshStandardMaterial({ color: 0x181b22, metalness: 0.7, roughness: 0.3 })
      );
      legMesh.position.set(0.34, -0.43, 0);
      deskGroup.add(legMesh);

      // 3. Sleek Studio Laptop / AI Display on the Console
      const laptopGroup = new THREE.Group();
      laptopGroup.position.set(-0.14, 0.026, -0.02);
      laptopGroup.rotation.y = 0.24;
      deskGroup.add(laptopGroup);

      const aluminumMat = new THREE.MeshStandardMaterial({
        color: 0x2a303d,
        metalness: 0.75,
        roughness: 0.28
      });
      const laptopBase = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.01, 0.22), aluminumMat);
      laptopBase.castShadow = true;
      laptopGroup.add(laptopBase);

      const lidPivot = new THREE.Group();
      lidPivot.position.set(0, 0.005, -0.105);
      lidPivot.rotation.x = -0.34;
      laptopGroup.add(lidPivot);

      const lidBack = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.21, 0.008), aluminumMat);
      lidBack.position.set(0, 0.105, 0);
      lidPivot.add(lidBack);

      const screenMesh = new THREE.Mesh(
        new THREE.PlaneGeometry(0.30, 0.19),
        new THREE.MeshBasicMaterial({ map: createLaptopScreenTexture() })
      );
      screenMesh.position.set(0, 0.105, 0.005);
      lidPivot.add(screenMesh);

      // 4. Orbiting Interactive 3D Project Plaques around Jeeva
      const ringRadius = 1.65;
      PROJECTS.forEach((proj, idx) => {
        const angle = (idx / PROJECTS.length) * Math.PI * 2;
        const tex = createPlaqueTexture(proj);
        const geo = new THREE.PlaneGeometry(0.68, 0.29);
        const mat = new THREE.MeshBasicMaterial({
          map: tex,
          transparent: true,
          side: THREE.DoubleSide
        });
        const mesh = new THREE.Mesh(geo, mat);
        mesh.userData = {
          project: proj,
          angleOffset: angle,
          baseY: 1.25 + (idx % 2 === 0 ? 0.18 : -0.14)
        };
        scene.add(mesh);
        plaqueMeshes.push(mesh);
      });

      // 5. Warm Floating Dust Motes / Studio Bokeh Particles
      const moteCount = 260;
      const moteGeo = new THREE.BufferGeometry();
      const motePositions = new Float32Array(moteCount * 3);
      for (let i = 0; i < moteCount * 3; i += 3) {
        motePositions[i] = (Math.random() - 0.5) * 9;
        motePositions[i + 1] = 0.2 + Math.random() * 3.4;
        motePositions[i + 2] = (Math.random() - 0.5) * 8;
      }
      moteGeo.setAttribute('position', new THREE.BufferAttribute(motePositions, 3));
      const moteMat = new THREE.PointsMaterial({
        color: 0xfde68a,
        size: 0.026,
        transparent: true,
        opacity: 0.55
      });
      dustParticles = new THREE.Points(moteGeo, moteMat);
      scene.add(dustParticles);
    }

    /**
     * Initialize Three.js Renderer, Three-Point Warm Studio Lighting & Controls
     */
    function initStudioScene() {
      const container = document.getElementById('studio-canvas');
      scene = new THREE.Scene();
      scene.fog = new THREE.FogExp2(0x12141a, 0.085);

      camera = new THREE.PerspectiveCamera(42, window.innerWidth / window.innerHeight, 0.1, 60);
      const isMobile = window.innerWidth < 1024;
      const initialView = CAMERA_VIEWS.overview;
      camera.position.copy(isMobile ? initialView.mobilePos : initialView.pos);

      renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true, powerPreference: 'high-performance' });
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      renderer.toneMapping = THREE.ACESFilmicToneMapping;
      renderer.toneMappingExposure = 1.15;
      container.appendChild(renderer.domElement);

      // OrbitControls for effortless 360° camera rotation & zoom
      controls = new THREE.OrbitControls(camera, renderer.domElement);
      controls.target.copy(isMobile ? initialView.mobileLookAt : initialView.lookAt);
      controls.enableDamping = true;
      controls.dampingFactor = 0.06;
      controls.minDistance = 1.6;
      controls.maxDistance = 6.2;
      controls.maxPolarAngle = Math.PI * 0.49;
      controls.minPolarAngle = Math.PI * 0.18;
      controls.update();

      // Cancel programmed camera flight if user manually drags/zooms
      controls.addEventListener('start', () => {
        cameraFlight.active = false;
      });

      // --- WARM THREE-POINT ARCHITECTURAL STUDIO LIGHTING ---
      // 1. Soft Warm Ambient Hemisphere Light
      const hemiLight = new THREE.HemisphereLight(0xfffbeb, 0x1e293b, 0.85);
      scene.add(hemiLight);

      // 2. Warm Amber / Soft Gold Key Light (Front-Right 45°)
      const keyLight = new THREE.DirectionalLight(0xffedd5, 1.65);
      keyLight.position.set(2.4, 3.2, 2.8);
      keyLight.castShadow = true;
      keyLight.shadow.mapSize.width = 1024;
      keyLight.shadow.mapSize.height = 1024;
      keyLight.shadow.camera.near = 0.5;
      keyLight.shadow.camera.far = 12;
      keyLight.shadow.bias = -0.0005;
      scene.add(keyLight);

      // 3. Crisp Daylight Teal / Cerulean Fill Light (Left Side)
      const fillLight = new THREE.PointLight(0x38bdf8, 1.15, 10);
      fillLight.position.set(-2.6, 1.9, 1.8);
      scene.add(fillLight);

      // 4. Warm Rose/Amber Rim Light (Back Contour Separation)
      const rimLight = new THREE.SpotLight(0xfbbf24, 1.75, 12, Math.PI / 4, 0.5);
      rimLight.position.set(-1.2, 2.8, -2.5);
      rimLight.target.position.set(0.18, 1.3, 0);
      scene.add(rimLight);
      scene.add(rimLight.target);

      // 5. Subtle Laptop Screen Glow on Avatar's Chin/Chest
      const screenGlow = new THREE.PointLight(0x2dd4bf, 0.45, 1.5);
      screenGlow.position.set(0.05, 1.05, 0.45);
      scene.add(screenGlow);

      raycaster = new THREE.Raycaster();

      buildArchitecturalStudio();
      buildHumanDeveloperAvatar();
      bindInteractionListeners();
    }

    /**
     * Real-Time Humanoid Animation Controller (Breathing, Blinking, Cursor Eye/Head Tracking, Gestures)
     */
    const clock = new THREE.Clock();

    function updateHumanoidLife(elapsed, dt) {
      if (!avatarRig.root) return;

      // 1. Natural Sinusoidal Chest Breathing & Subtle Weight Shift
      const breath = Math.sin(elapsed * 2.1);
      if (avatarRig.chest) {
        avatarRig.chest.scale.set(1 + breath * 0.014, 1 + breath * 0.01, 1 + breath * 0.022);
        avatarRig.chest.position.y = 0.24 + breath * 0.004;
      }
      if (avatarRig.pelvis) {
        avatarRig.pelvis.position.x = Math.sin(elapsed * 0.85) * 0.014;
        avatarRig.pelvis.rotation.z = Math.sin(elapsed * 0.85) * 0.012;
      }

      // 2. Periodic Lifelike Eye Blinking (Every 3 - 5 seconds)
      if (!isBlinking && elapsed >= nextBlinkTime) {
        isBlinking = true;
        blinkProgress = 0;
      }
      if (isBlinking) {
        blinkProgress += dt * 7.5; // Crisp ~0.26s blink
        const blinkCurve = Math.sin(Math.min(blinkProgress, 1) * Math.PI);
        const lidAngle = THREE.MathUtils.lerp(-Math.PI * 0.48, 0.04, blinkCurve);
        if (avatarRig.leftEyelid && avatarRig.rightEyelid) {
          avatarRig.leftEyelid.rotation.x = lidAngle;
          avatarRig.rightEyelid.rotation.x = lidAngle;
        }
        if (blinkProgress >= 1) {
          isBlinking = false;
          nextBlinkTime = elapsed + 2.8 + Math.random() * 2.5;
        }
      }

      // 3. Real-Time Cursor Eye & Head Tracking
      const targetHeadYaw = THREE.MathUtils.clamp(normalizedMouse.x * 0.34, -0.4, 0.4);
      const targetHeadPitch = THREE.MathUtils.clamp(-normalizedMouse.y * 0.22, -0.25, 0.25);

      if (avatarRig.head && avatarRig.neck) {
        const gestureHeadTilt = currentGesture === 'think' ? 0.11 : Math.sin(elapsed * 1.1) * 0.03;
        avatarRig.head.rotation.y += (targetHeadYaw - avatarRig.head.rotation.y) * 0.09;
        avatarRig.head.rotation.x += (targetHeadPitch - avatarRig.head.rotation.x) * 0.09;
        avatarRig.head.rotation.z += (gestureHeadTilt - avatarRig.head.rotation.z) * 0.07;

        avatarRig.neck.rotation.y = avatarRig.head.rotation.y * 0.35;
        avatarRig.neck.rotation.x = avatarRig.head.rotation.x * 0.35;
      }

      // Pupils track cursor even faster than head for human realism
      if (avatarRig.leftEyePupil && avatarRig.rightEyePupil) {
        const eyeX = THREE.MathUtils.clamp(normalizedMouse.x * 0.0055, -0.006, 0.006);
        const eyeY = THREE.MathUtils.clamp(normalizedMouse.y * 0.004, -0.0045, 0.0045);
        avatarRig.leftEyePupil.position.x += (eyeX - avatarRig.leftEyePupil.position.x) * 0.18;
        avatarRig.leftEyePupil.position.y += (eyeY - avatarRig.leftEyePupil.position.y) * 0.18;
        avatarRig.rightEyePupil.position.x = avatarRig.leftEyePupil.position.x;
        avatarRig.rightEyePupil.position.y = avatarRig.leftEyePupil.position.y;
      }

      // 4. Expressive Articulated Arm & Hand Gestures
      const gTime = elapsed - gestureTriggerTime;
      let lSh = { x: -0.18, y: 0, z: 0.12 };
      let lEl = { x: -0.55, y: 0, z: 0 };
      let lWr = { x: 0, y: 0, z: 0 };

      let rSh = { x: -0.35, y: -0.15, z: -0.12 };
      let rEl = { x: -0.95, y: 0.25, z: 0 };
      let rWr = { x: 0, y: 0, z: 0 };

      if (currentGesture === 'wave') {
        // Left arm raises and waves naturally
        const waveCycle = Math.sin(gTime * 5.2);
        lSh = { x: -0.35, y: 0.15, z: 2.35 };
        lEl = { x: -0.45, y: 0.2, z: -0.35 + waveCycle * 0.28 };
        lWr = { x: 0, y: 0, z: waveCycle * 0.22 };
        // Right hand rests near workstation console
        rSh = { x: -0.42, y: -0.18, z: -0.1 };
        rEl = { x: -1.05, y: 0.3, z: 0 };
      } else if (currentGesture === 'present') {
        // Open welcoming presentation gesture toward floating project plaques
        const pulse = Math.sin(elapsed * 2.4) * 0.06;
        lSh = { x: -0.52 + pulse, y: 0.28, z: 0.38 };
        lEl = { x: -0.82, y: -0.25, z: 0 };
        lWr = { x: -0.2, y: 0.4, z: 0 };

        rSh = { x: -0.48 - pulse, y: -0.22, z: -0.28 };
        rEl = { x: -0.88, y: 0.3, z: 0 };
      } else if (currentGesture === 'think') {
        // Thoughtful pose: right hand raised near chin, left arm folded across waist
        lSh = { x: -0.28, y: 0.35, z: 0.15 };
        lEl = { x: -1.35, y: -0.65, z: 0 };

        rSh = { x: -0.78, y: -0.32, z: -0.18 };
        rEl = { x: -1.92, y: 0.42, z: 0 };
        rWr = { x: 0.2, y: 0.2, z: 0 };
      } else if (currentGesture === 'focus') {
        // Coding/Engineering focus pose: both hands poised at the glass-walnut laptop console
        const typeTap = Math.sin(elapsed * 9.0) * 0.03;
        lSh = { x: -0.52, y: 0.24, z: 0.12 };
        lEl = { x: -1.12 + typeTap, y: -0.38, z: 0 };

        rSh = { x: -0.50, y: -0.24, z: -0.12 };
        rEl = { x: -1.10 - typeTap, y: 0.38, z: 0 };
      }

      const damp = 0.085;
      avatarRig.leftShoulder.rotation.x += (lSh.x - avatarRig.leftShoulder.rotation.x) * damp;
      avatarRig.leftShoulder.rotation.y += (lSh.y - avatarRig.leftShoulder.rotation.y) * damp;
      avatarRig.leftShoulder.rotation.z += (lSh.z - avatarRig.leftShoulder.rotation.z) * damp;

      avatarRig.leftElbow.rotation.x += (lEl.x - avatarRig.leftElbow.rotation.x) * damp;
      avatarRig.leftElbow.rotation.y += (lEl.y - avatarRig.leftElbow.rotation.y) * damp;
      avatarRig.leftElbow.rotation.z += (lEl.z - avatarRig.leftElbow.rotation.z) * damp;

      avatarRig.leftWrist.rotation.z += (lWr.z - avatarRig.leftWrist.rotation.z) * damp;

      avatarRig.rightShoulder.rotation.x += (rSh.x - avatarRig.rightShoulder.rotation.x) * damp;
      avatarRig.rightShoulder.rotation.y += (rSh.y - avatarRig.rightShoulder.rotation.y) * damp;
      avatarRig.rightShoulder.rotation.z += (rSh.z - avatarRig.rightShoulder.rotation.z) * damp;

      avatarRig.rightElbow.rotation.x += (rEl.x - avatarRig.rightElbow.rotation.x) * damp;
      avatarRig.rightElbow.rotation.y += (rEl.y - avatarRig.rightElbow.rotation.y) * damp;
      avatarRig.rightElbow.rotation.z += (rEl.z - avatarRig.rightElbow.rotation.z) * damp;

      avatarRig.rightWrist.rotation.x += (rWr.x - avatarRig.rightWrist.rotation.x) * damp;
    }

    /**
     * Update Orbiting Spatial Project Plaques & Raycast Hover
     */
    function updateSpatialPlaques(elapsed) {
      plaqueMeshes.forEach((mesh, i) => {
        const d = mesh.userData;
        const a = d.angleOffset + elapsed * 0.14;
        mesh.position.x = 0.18 + Math.cos(a) * 1.65;
        mesh.position.z = Math.sin(a) * 1.65;
        mesh.position.y = d.baseY + Math.sin(elapsed * 1.4 + i) * 0.045;
        mesh.lookAt(camera.position);
      });

      if (dustParticles) {
        dustParticles.rotation.y = elapsed * 0.02;
      }

      // Raycast hover detection
      raycaster.setFromCamera(pointerNDC, camera);
      const hits = raycaster.intersectObjects(plaqueMeshes, false);
      const tooltip = document.getElementById('spatial-tooltip');
      const canvasEl = document.getElementById('studio-canvas');

      if (hits.length > 0) {
        const hitMesh = hits[0].object;
        if (hoveredPlaque !== hitMesh) {
          if (hoveredPlaque) hoveredPlaque.scale.set(1, 1, 1);
          hoveredPlaque = hitMesh;
          hoveredPlaque.scale.set(1.12, 1.12, 1.12);

          const proj = hitMesh.userData.project;
          document.getElementById('tt-title').textContent = `${proj.icon} ${proj.title}`;
          document.getElementById('tt-desc').textContent = proj.description;
          tooltip.classList.remove('hidden');
          canvasEl.style.cursor = 'pointer';
        }
      } else {
        if (hoveredPlaque) {
          hoveredPlaque.scale.set(1, 1, 1);
          hoveredPlaque = null;
        }
        tooltip.classList.add('hidden');
        canvasEl.style.cursor = 'grab';
      }
    }

    /**
     * Main Render & Animation Loop
     */
    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.getElapsedTime();

      updateHumanoidLife(elapsed, dt);
      updateSpatialPlaques(elapsed);

      if (cameraFlight.active) {
        camera.position.lerp(cameraFlight.targetPos, 0.065);
        controls.target.lerp(cameraFlight.targetLookAt, 0.065);
        if (
          camera.position.distanceTo(cameraFlight.targetPos) < 0.02 &&
          controls.target.distanceTo(cameraFlight.targetLookAt) < 0.02
        ) {
          cameraFlight.active = false;
        }
      }

      controls.update();
      renderer.render(scene, camera);
    }

    /**
     * =========================================================================
     * 3. UI CONTROLS, NAVIGATION & GESTURE TRIGGERS
     * =========================================================================
     */
    let isAvatarFocusMode = false;

    function triggerGesture(gestureName) {
      currentGesture = gestureName;
      gestureTriggerTime = clock.getElapsedTime();
      document.querySelectorAll('.gesture-pill').forEach(btn => {
        btn.classList.toggle('active', btn.getAttribute('data-gesture') === gestureName);
      });
    }

    function switchSection(sectionKey) {
      if (isAvatarFocusMode) {
        toggleAvatarFocus(false);
      }

      document.querySelectorAll('.nav-pill').forEach(btn => {
        btn.classList.toggle('active', btn.getAttribute('data-section') === sectionKey);
      });

      document.querySelectorAll('.hud-section').forEach(sec => {
        sec.classList.toggle('hidden', sec.id !== `sec-${sectionKey}`);
      });

      // Automatically trigger a fitting human gesture when exploring sections
      const autoGestures = {
        overview: 'wave',
        skills: 'focus',
        projects: 'present',
        experience: 'think',
        certifications: 'wave'
      };
      if (autoGestures[sectionKey]) {
        triggerGesture(autoGestures[sectionKey]);
      }

      // Smoothly fly camera to curated vantage point
      const view = CAMERA_VIEWS[sectionKey] || CAMERA_VIEWS.overview;
      const isMobile = window.innerWidth < 1024;
      cameraFlight.targetPos.copy(isMobile ? view.mobilePos : view.pos);
      cameraFlight.targetLookAt.copy(isMobile ? view.mobileLookAt : view.lookAt);
      cameraFlight.active = true;
    }

    function toggleAvatarFocus(forceState) {
      isAvatarFocusMode = typeof forceState === 'boolean' ? forceState : !isAvatarFocusMode;
      const label = document.getElementById('focus-avatar-label');
      const hint = document.getElementById('focus-hint-banner');
      const sections = document.querySelectorAll('.hud-section');

      if (isAvatarFocusMode) {
        label.textContent = 'Show Panels';
        hint.classList.remove('hidden');
        sections.forEach(s => s.classList.add('panel-collapsed'));
        cameraFlight.targetPos.set(0.18, 1.48, 2.55);
        cameraFlight.targetLookAt.set(0.18, 1.24, 0.0);
        cameraFlight.active = true;
      } else {
        label.textContent = 'Focus Avatar';
        hint.classList.add('hidden');
        sections.forEach(s => s.classList.remove('panel-collapsed'));
        const activeBtn = document.querySelector('.nav-pill.active');
        const currentSec = activeBtn ? activeBtn.getAttribute('data-section') : 'overview';
        const view = CAMERA_VIEWS[currentSec] || CAMERA_VIEWS.overview;
        const isMobile = window.innerWidth < 1024;
        cameraFlight.targetPos.copy(isMobile ? view.mobilePos : view.pos);
        cameraFlight.targetLookAt.copy(isMobile ? view.mobileLookAt : view.lookAt);
        cameraFlight.active = true;
      }
    }

    function bindInteractionListeners() {
      // Track pointer for real-time eye/head tracking and tooltip positioning
      window.addEventListener('mousemove', (e) => {
        normalizedMouse.x = (e.clientX / window.innerWidth) * 2 - 1;
        normalizedMouse.y = -(e.clientY / window.innerHeight) * 2 + 1;
        pointerNDC.set(normalizedMouse.x, normalizedMouse.y);

        const tooltip = document.getElementById('spatial-tooltip');
        if (tooltip && !tooltip.classList.contains('hidden')) {
          const left = Math.min(e.clientX + 16, window.innerWidth - tooltip.offsetWidth - 16);
          const top = Math.min(e.clientY + 16, window.innerHeight - tooltip.offsetHeight - 16);
          tooltip.style.left = `${left}px`;
          tooltip.style.top = `${top}px`;
        }
      });

      // Touch move support for eye tracking on mobile/tablet
      window.addEventListener('touchmove', (e) => {
        if (e.touches.length === 1) {
          const t = e.touches[0];
          normalizedMouse.x = (t.clientX / window.innerWidth) * 2 - 1;
          normalizedMouse.y = -(t.clientY / window.innerHeight) * 2 + 1;
          pointerNDC.set(normalizedMouse.x, normalizedMouse.y);
        }
      }, { passive: true });

      // Click 3D Spatial Project Plaque
      const canvasEl = document.getElementById('studio-canvas');
      let downPos = { x: 0, y: 0 };
      canvasEl.addEventListener('pointerdown', (e) => {
        downPos = { x: e.clientX, y: e.clientY };
        pointerNDC.x = (e.clientX / window.innerWidth) * 2 - 1;
        pointerNDC.y = -(e.clientY / window.innerHeight) * 2 + 1;
      });

      canvasEl.addEventListener('pointerup', (e) => {
        const dist = Math.hypot(e.clientX - downPos.x, e.clientY - downPos.y);
        if (dist < 6) {
          raycaster.setFromCamera(pointerNDC, camera);
          const hits = raycaster.intersectObjects(plaqueMeshes, false);
          if (hits.length > 0) {
            openProjectModal(hits[0].object.userData.project);
          }
        }
      });

      // Navigation Dock Buttons
      document.querySelectorAll('.nav-pill').forEach(btn => {
        btn.addEventListener('click', () => switchSection(btn.getAttribute('data-section')));
      });

      // Quick Jump Buttons
      document.querySelectorAll('[data-goto]').forEach(btn => {
        btn.addEventListener('click', () => switchSection(btn.getAttribute('data-goto')));
      });

      // Gesture Pills
      document.querySelectorAll('.gesture-pill').forEach(btn => {
        btn.addEventListener('click', () => triggerGesture(btn.getAttribute('data-gesture')));
      });

      // Focus Avatar Toggle
      document.getElementById('focus-avatar-btn').addEventListener('click', () => toggleAvatarFocus());

      // Modal Close Handlers
      const closeModal = () => {
        const modal = document.getElementById('project-modal');
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      };
      document.getElementById('close-modal-btn').addEventListener('click', closeModal);
      document.getElementById('pm-dismiss').addEventListener('click', closeModal);
      document.getElementById('project-modal').addEventListener('click', (e) => {
        if (e.target.id === 'project-modal') closeModal();
      });

      // Copy Email Button
      document.getElementById('copy-email-btn').addEventListener('click', () => {
        const temp = document.createElement('input');
        temp.value = 'jeevaspidey@gmail.com';
        document.body.appendChild(temp);
        temp.select();
        document.execCommand('copy');
        document.body.removeChild(temp);

        const toast = document.getElementById('copy-toast');
        toast.classList.remove('hidden');
        setTimeout(() => toast.classList.add('hidden'), 2500);
      });

      // Responsive Resize
      window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      });
    }

    function openProjectModal(project) {
      const modal = document.getElementById('project-modal');
      document.getElementById('pm-title').textContent = `${project.icon} ${project.title}`;
      document.getElementById('pm-desc').textContent = project.description;
      document.getElementById('pm-link').href = project.url;
      document.getElementById('pm-tags').innerHTML = project.tags
        .map(tag => `<span class="text-xs font-mono px-2.5 py-1 rounded-lg bg-slate-900 text-amber-200 border border-amber-400/30">${tag}</span>`)
        .join('');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    // Initialize Application on Window Load
    window.onload = function () {
      renderProjectsUI();
      initStudioScene();
      animate();
    };
  </script>
</body>
</html>
