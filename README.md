<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Portfolio of Muhammad Huzaifa - Mechanical Engineering Undergraduate at NED UET specializing in CAD, FEA Simulation, Material Selection, and Hardware Prototyping.">
  <title>Muhammad Huzaifa | Mechanical & Simulation Engineering Portfolio</title>

  <!-- Google Fonts: Space Grotesk (Display/UI) + JetBrains Mono (Technical/Specs) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            blueprint: {
              bg: '#0B0F17',
              surface: '#131A26',
              border: '#1F2937',
              borderLight: '#2D3748',
              cyan: '#06B6D4',
              cyanHover: '#0891B2',
              amber: '#F59E0B',
              amberHover: '#D97706',
              text: '#F3F4F6',
              muted: '#9CA3AF'
            }
          },
          fontFamily: {
            sans: ['"Space Grotesk"', 'system-ui', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace']
          }
        }
      }
    }
  </script>

  <style>
    /* CAD Blueprint Drafting Grid Background */
    .bg-blueprint-grid {
      background-color: #0B0F17;
      background-image: 
        linear-gradient(to right, rgba(6, 182, 212, 0.04) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(6, 182, 212, 0.04) 1px, transparent 1px),
        linear-gradient(to right, rgba(255, 255, 255, 0.015) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.015) 1px, transparent 1px);
      background-size: 80px 80px, 80px 80px, 16px 16px, 16px 16px;
      background-position: -1px -1px;
    }

    /* Glassmorphism Card Effect */
    .glass-card {
      background: rgba(19, 26, 38, 0.85);
      backdrop-filter: blur(12px);
      border: 1px solid #1F2937;
    }

    .glass-card:hover {
      border-color: rgba(6, 182, 212, 0.4);
      box-shadow: 0 0 25px -5px rgba(6, 182, 212, 0.15);
    }

    /* Technical Corner Reticles */
    .reticle-corner {
      position: relative;
    }
    .reticle-corner::before {
      content: '';
      position: absolute;
      top: -1px;
      left: -1px;
      width: 8px;
      height: 8px;
      border-top: 2px solid #06B6D4;
      border-left: 2px solid #06B6D4;
      pointer-events: none;
    }
    .reticle-corner::after {
      content: '';
      position: absolute;
      bottom: -1px;
      right: -1px;
      width: 8px;
      height: 8px;
      border-bottom: 2px solid #06B6D4;
      border-right: 2px solid #06B6D4;
      pointer-events: none;
    }

    /* Thermal/FEA Spectrum Line */
    .fea-spectrum-bar {
      height: 2px;
      background: linear-gradient(90deg, #06B6D4 0%, #10B981 35%, #F59E0B 70%, #EF4444 100%);
    }

    /* Scroll Animation */
    .reveal-on-scroll {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.7s cubic-bezier(0.16, 1, 0.3, 1), transform 0.7s cubic-bezier(0.16, 1, 0.3, 1);
    }
    .reveal-on-scroll.revealed {
      opacity: 1;
      transform: translateY(0);
    }

    /* Gear Animations */
    @keyframes gear-rotate {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    @keyframes gear-counter-rotate {
      from { transform: rotate(0deg); }
      to { transform: rotate(-360deg); }
    }
    .animate-spin-slow { animation: gear-rotate 40s linear infinite; }
    .animate-spin-reverse-slow { animation: gear-counter-rotate 30s linear infinite; }
  </style>
</head>
<body class="bg-blueprint-bg text-blueprint-text font-sans antialiased bg-blueprint-grid selection:bg-blueprint-cyan selection:text-black">

  <!-- =========================================
       STICKY NAVBAR
       ========================================= -->
  <header class="fixed top-0 left-0 right-0 z-40 bg-blueprint-bg/85 backdrop-blur-md border-b border-blueprint-border">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      
      <!-- Brand Logo -->
      <a href="#" class="flex items-center gap-2.5 font-mono text-sm tracking-wider group focus:outline-none focus:ring-2 focus:ring-blueprint-cyan rounded-md p-1">
        <span class="w-8 h-8 rounded border border-blueprint-border bg-blueprint-surface flex items-center justify-center text-blueprint-cyan font-bold text-xs group-hover:border-blueprint-cyan group-hover:shadow-[0_0_12px_rgba(6,182,212,0.4)] transition-all">
          MH
        </span>
        <div class="flex flex-col">
          <span class="font-bold tracking-tight text-blueprint-text group-hover:text-blueprint-cyan transition-colors">M. HUIZAIFA</span>
          <span class="text-[10px] text-blueprint-muted font-mono leading-none">NED UET // MECH_V2.7</span>
        </div>
      </a>

      <!-- Desktop Links -->
      <nav class="hidden lg:flex items-center gap-7 font-mono text-xs uppercase tracking-widest text-blueprint-muted">
        <a href="#projects" class="hover:text-blueprint-cyan transition-colors py-1">01.// Projects</a>
        <a href="#skills" class="hover:text-blueprint-cyan transition-colors py-1">02.// Skills</a>
        <a href="#certifications" class="text-blueprint-cyan hover:text-white transition-colors py-1 flex items-center gap-1">
          <span class="w-1.5 h-1.5 rounded-full bg-blueprint-cyan animate-pulse"></span>03.// Credentials
        </a>
        <a href="#timeline" class="hover:text-blueprint-cyan transition-colors py-1">04.// Education</a>
        <a href="#contact" class="hover:text-blueprint-cyan transition-colors py-1">05.// Contact</a>
      </nav>

      <!-- Action Button -->
      <div class="flex items-center gap-3">
        <!-- REPLACE WITH YOUR RESUME PATH: assets/Muhammad_Huzaifa_Resume.pdf -->
        <a href="assets/Muhammad_Huzaifa_Resume.pdf" download="Muhammad_Huzaifa_Resume.pdf" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded border border-blueprint-cyan/50 text-blueprint-cyan hover:bg-blueprint-cyan hover:text-black font-mono text-xs font-semibold tracking-wider transition-all shadow-[0_0_10px_rgba(6,182,212,0.15)] hover:shadow-[0_0_15px_rgba(6,182,212,0.4)]">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
          RESUME.PDF
        </a>

        <!-- Mobile Menu Toggle -->
        <button id="mobile-menu-btn" class="lg:hidden p-2 text-blueprint-muted hover:text-blueprint-text focus:outline-none" aria-label="Toggle Navigation">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"/></svg>
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown -->
    <div id="mobile-menu" class="hidden lg:hidden bg-blueprint-surface border-b border-blueprint-border px-4 py-4 space-y-3 font-mono text-xs tracking-wider uppercase">
      <a href="#projects" class="block text-blueprint-muted hover:text-blueprint-cyan py-1">01.// Projects</a>
      <a href="#skills" class="block text-blueprint-muted hover:text-blueprint-cyan py-1">02.// Skills</a>
      <a href="#certifications" class="block text-blueprint-cyan font-bold py-1">03.// Credentials [Verified]</a>
      <a href="#timeline" class="block text-blueprint-muted hover:text-blueprint-cyan py-1">04.// Education</a>
      <a href="#contact" class="block text-blueprint-muted hover:text-blueprint-cyan py-1">05.// Contact</a>
    </div>
  </header>

  <main>
    <!-- =========================================
         HERO SECTION
         ========================================= -->
    <section class="relative min-h-[90vh] flex items-center pt-24 pb-16 overflow-hidden border-b border-blueprint-border">
      <div class="absolute inset-0 pointer-events-none opacity-20 flex justify-between p-8 text-[10px] font-mono text-blueprint-cyan select-none">
        <div>X: +24.8607<br>Y: +67.0011 (NED UET)</div>
        <div class="text-right">SCALE: 1:1<br>TOL: ISO 2768-m</div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
        
        <div class="lg:col-span-7 space-y-6">
          <div class="inline-flex items-center gap-2.5 px-3 py-1.5 rounded-full border border-blueprint-cyan/30 bg-blueprint-cyan/5 text-blueprint-cyan font-mono text-xs font-medium">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            AVAILABLE FOR 2027 ENGINEERING INTERNSHIPS
          </div>

          <div class="space-y-2">
            <p class="font-mono text-sm text-blueprint-muted tracking-widest uppercase">// PORTFOLIO CAD / FEA / MATERIALS</p>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white leading-[1.1]">
              Muhammad <span class="text-transparent bg-clip-text bg-gradient-to-r from-blueprint-cyan via-teal-300 to-blueprint-amber">Huzaifa</span>
            </h1>
            <p class="text-lg sm:text-xl font-mono text-blueprint-cyan/90 font-medium pt-1">
              Mechanical Engineering Student @ NED UET
            </p>
          </div>

          <p class="text-blueprint-muted text-base sm:text-lg max-w-2xl leading-relaxed">
            Bridging mechanical system design, rocket simulation, and structural validation through <span class="text-blueprint-text font-medium">FEA & trajectory modeling</span>, <span class="text-blueprint-text font-medium">Ashby material trade-offs</span>, and international competition design.
          </p>

          <div class="grid grid-cols-3 gap-4 pt-2 pb-2 max-w-lg border-y border-blueprint-border/80 font-mono text-xs">
            <div>
              <span class="block text-xl font-bold text-blueprint-amber">BIRST</span>
              <span class="text-blueprint-muted">Bronze Honor III</span>
            </div>
            <div>
              <span class="block text-xl font-bold text-blueprint-cyan">IMechE</span>
              <span class="text-blueprint-muted">Mechathon X</span>
            </div>
            <div>
              <span class="block text-xl font-bold text-white">CEFR B</span>
              <span class="text-blueprint-muted">Middlesex Univ</span>
            </div>
          </div>

          <div class="flex flex-wrap items-center gap-4 pt-2">
            <a href="#projects" class="px-6 py-3 rounded bg-blueprint-cyan hover:bg-blueprint-cyanHover text-black font-semibold text-sm font-mono tracking-wider transition-all shadow-[0_0_20px_rgba(6,182,212,0.3)] flex items-center gap-2">
              <span>EXPLORE CASE STUDIES</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"/></svg>
            </a>
            <a href="#certifications" class="px-6 py-3 rounded border border-blueprint-border hover:border-blueprint-cyan text-blueprint-text hover:bg-blueprint-surface font-mono text-sm tracking-wider transition-all">
              VIEW CREDENTIALS
            </a>
          </div>
        </div>

        <!-- Right: Animated Blueprint CAD Gear -->
        <div class="lg:col-span-5 flex items-center justify-center relative">
          <div class="w-72 h-72 sm:w-88 sm:h-88 relative flex items-center justify-center">
            <div class="absolute inset-0 rounded-full border border-dashed border-blueprint-cyan/20 animate-spin-slow"></div>
            <div class="absolute inset-4 rounded-full border border-blueprint-border"></div>

            <svg class="w-56 h-56 text-blueprint-cyan/70 drop-shadow-[0_0_15px_rgba(6,182,212,0.25)] animate-spin-reverse-slow" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="1.2">
              <circle cx="50" cy="50" r="44" stroke-dasharray="2 2" stroke-opacity="0.4"/>
              <circle cx="50" cy="50" r="38"/>
              <circle cx="50" cy="50" r="24" stroke="#F59E0B" stroke-opacity="0.8"/>
              <circle cx="50" cy="50" r="10" fill="#131A26" stroke="#06B6D4"/>
              <path d="M50 6 L53 12 L47 12 Z M50 94 L53 88 L47 88 Z M6 50 L12 53 L12 47 Z M94 50 L88 53 L88 47 Z M19 19 L25 23 L21 27 Z M81 81 L75 77 L79 73 Z M19 81 L21 73 L27 77 Z M81 19 L79 27 L73 23 Z" fill="currentColor"/>
              <line x1="50" y1="2" x2="50" y2="98" stroke-dasharray="4 4" stroke-opacity="0.3"/>
              <line x1="2" y1="50" x2="98" y2="50" stroke-dasharray="4 4" stroke-opacity="0.3"/>
            </svg>

            <div class="absolute -bottom-3 right-4 bg-blueprint-surface border border-blueprint-border px-3 py-1.5 rounded shadow-lg font-mono text-[11px] flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-blueprint-amber animate-ping"></span>
              <span class="text-blueprint-muted">SIM FLIGHT:</span>
              <span class="text-blueprint-text font-bold">BIRST LEVEL III</span>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- =========================================
         PROJECTS SECTION
         ========================================= -->
    <section id="projects" class="py-24 border-b border-blueprint-border relative">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 pb-6 border-b border-blueprint-border/80">
          <div>
            <div class="flex items-center gap-2 text-blueprint-cyan font-mono text-xs tracking-widest uppercase mb-1">
              <span class="w-1.5 h-1.5 bg-blueprint-cyan"></span> 01. KEY WORK
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">Engineering Case Studies</h2>
            <p class="text-blueprint-muted text-sm mt-1 max-w-xl">
              FEA stress criteria, mathematical rocket flight simulation, and precision tolerance drafting.
            </p>
          </div>

          <div class="mt-6 md:mt-0 flex flex-wrap gap-2 font-mono text-xs" id="project-filters">
            <button class="filter-btn active px-3 py-1.5 rounded border border-blueprint-cyan bg-blueprint-cyan/10 text-blueprint-cyan" data-filter="all">ALL [04]</button>
            <button class="filter-btn px-3 py-1.5 rounded border border-blueprint-border bg-blueprint-surface text-blueprint-muted hover:text-blueprint-text" data-filter="fea">FEA & MATERIALS</button>
            <button class="filter-btn px-3 py-1.5 rounded border border-blueprint-border bg-blueprint-surface text-blueprint-muted hover:text-blueprint-text" data-filter="cad">CAD & DESIGN</button>
            <button class="filter-btn px-3 py-1.5 rounded border border-blueprint-border bg-blueprint-surface text-blueprint-muted hover:text-blueprint-text" data-filter="aero">AEROSPACE</button>
            <button class="filter-btn px-3 py-1.5 rounded border border-blueprint-border bg-blueprint-surface text-blueprint-muted hover:text-blueprint-text" data-filter="hardware">HARDWARE</button>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8" id="projects-grid">

          <!-- PROJECT 1 -->
          <article class="project-card glass-card rounded-lg overflow-hidden flex flex-col reticle-corner reveal-on-scroll" data-category="fea">
            <div class="fea-spectrum-bar"></div>
            <div class="relative bg-blueprint-bg/80 border-b border-blueprint-border p-6 flex flex-col justify-between h-48 overflow-hidden group">
              <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#06B6D4_1px,transparent_1px)] [background-size:12px_12px]"></div>
              <div class="flex items-center justify-between z-10 font-mono text-[11px] text-blueprint-muted">
                <span class="px-2 py-0.5 rounded bg-blueprint-surface border border-blueprint-border text-blueprint-cyan">FEA & MATERIALS</span>
                <span>MESH: 1.2mm TET10</span>
              </div>
              <div class="flex items-center justify-center z-10 text-center">
                <div>
                  <div class="text-2xl font-mono font-bold text-white tracking-wider">σ_max: 184.2 MPa</div>
                  <div class="text-xs font-mono text-emerald-400">FOS: 2.14 vs. Al 7075-T6</div>
                </div>
              </div>
              <div class="flex items-center justify-between z-10 font-mono text-[10px] text-blueprint-muted">
                <span>SOLVER: Ansys Mechanical</span>
                <span>STATUS: Validated</span>
              </div>
            </div>
            <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
              <div>
                <h3 class="text-xl font-bold text-white hover:text-blueprint-cyan transition-colors">
                  Structural Pivot Bracket: Optimization & Material Trade-Off
                </h3>
                <p class="text-blueprint-muted text-sm mt-2 leading-relaxed">
                  Screened structural alloys in Ansys Granta Selector for high specific stiffness $(E/\rho)$. Validated optimized topology in Ansys Mechanical under 8.5 kN bearing forces.
                </p>
              </div>
              <div class="grid grid-cols-3 gap-2 py-2 border-y border-blueprint-border/60 font-mono text-xs">
                <div><span class="block text-blueprint-muted text-[10px]">MASS REDUCTION</span><span class="text-blueprint-cyan font-bold">-26.4%</span></div>
                <div><span class="block text-blueprint-muted text-[10px]">MIN FOS</span><span class="text-white font-bold">2.14</span></div>
                <div><span class="block text-blueprint-muted text-[10px]">MAX DEFLECTION</span><span class="text-blueprint-amber font-bold">0.41 mm</span></div>
              </div>
              <div class="flex flex-wrap items-center justify-between gap-3 pt-2">
                <div class="flex flex-wrap gap-1.5 font-mono text-[10px]">
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">Ansys</span>
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">Granta Selector</span>
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">Al 7075-T6</span>
                </div>
                <button class="open-case-study-btn text-xs font-mono text-blueprint-cyan hover:underline flex items-center gap-1 font-semibold" data-project="0">
                  FULL CASE STUDY <span>→</span>
                </button>
              </div>
            </div>
          </article>

          <!-- PROJECT 2 -->
          <article class="project-card glass-card rounded-lg overflow-hidden flex flex-col reticle-corner reveal-on-scroll" data-category="aero">
            <div class="fea-spectrum-bar"></div>
            <div class="relative bg-blueprint-bg/80 border-b border-blueprint-border p-6 flex flex-col justify-between h-48 overflow-hidden group">
              <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#F59E0B_1px,transparent_1px)] [background-size:12px_12px]"></div>
              <div class="flex items-center justify-between z-10 font-mono text-[11px] text-blueprint-muted">
                <span class="px-2 py-0.5 rounded bg-blueprint-surface border border-blueprint-border text-blueprint-amber">AEROSPACE & SIM</span>
                <span>AWARD: BIRST BRONZE</span>
              </div>
              <div class="flex items-center justify-center z-10 text-center">
                <div>
                  <div class="text-2xl font-mono font-bold text-white tracking-wider">APOGEE: 3,140 m</div>
                  <div class="text-xs font-mono text-blueprint-cyan">STABILITY MARGIN: 2.04 cal</div>
                </div>
              </div>
              <div class="flex items-center justify-between z-10 font-mono text-[10px] text-blueprint-muted">
                <span>SIMULATOR: OpenRocket / MATLAB</span>
                <span>MAX VELOCITY: Mach 0.88</span>
              </div>
            </div>
            <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
              <div>
                <h3 class="text-xl font-bold text-white hover:text-blueprint-cyan transition-colors">
                  High-Power Rocket Flight Dynamics & Trajectory Simulation (BIRST)
                </h3>
                <p class="text-blueprint-muted text-sm mt-2 leading-relaxed">
                  Competed in Brazilian International Rocket Simulation Tournament. Implemented aerodynamic drag modeling and stability margin controls across transonic flight regimes.
                </p>
              </div>
              <div class="grid grid-cols-3 gap-2 py-2 border-y border-blueprint-border/60 font-mono text-xs">
                <div><span class="block text-blueprint-muted text-[10px]">SIM APOGEE</span><span class="text-blueprint-cyan font-bold">10,300 ft</span></div>
                <div><span class="block text-blueprint-muted text-[10px]">SCORING LEVEL</span><span class="text-blueprint-amber font-bold">Bronze III</span></div>
                <div><span class="block text-blueprint-muted text-[10px]">FIN PROFILE</span><span class="text-white font-bold">Clipped-Delta</span></div>
              </div>
              <div class="flex flex-wrap items-center justify-between gap-3 pt-2">
                <div class="flex flex-wrap gap-1.5 font-mono text-[10px]">
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">OpenRocket</span>
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">OSIFOG</span>
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">MATLAB</span>
                </div>
                <button class="open-case-study-btn text-xs font-mono text-blueprint-cyan hover:underline flex items-center gap-1 font-semibold" data-project="1">
                  FULL CASE STUDY <span>→</span>
                </button>
              </div>
            </div>
          </article>

          <!-- PROJECT 3 -->
          <article class="project-card glass-card rounded-lg overflow-hidden flex flex-col reticle-corner reveal-on-scroll" data-category="cad">
            <div class="fea-spectrum-bar"></div>
            <div class="relative bg-blueprint-bg/80 border-b border-blueprint-border p-6 flex flex-col justify-between h-48 overflow-hidden group">
              <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#06B6D4_1px,transparent_1px)] [background-size:12px_12px]"></div>
              <div class="flex items-center justify-between z-10 font-mono text-[11px] text-blueprint-muted">
                <span class="px-2 py-0.5 rounded bg-blueprint-surface border border-blueprint-border text-blueprint-cyan">CAD & DRAFTING</span>
                <span>STANDARD: ASME Y14.5</span>
              </div>
              <div class="flex items-center justify-center z-10 text-center">
                <div>
                  <div class="text-2xl font-mono font-bold text-white tracking-wider">34 COMPONENTS</div>
                  <div class="text-xs font-mono text-blueprint-amber">WORST-CASE STACK: 0.12mm</div>
                </div>
              </div>
              <div class="flex items-center justify-between z-10 font-mono text-[10px] text-blueprint-muted">
                <span>CAD: SolidWorks / AutoCAD</span>
                <span>MATES: Zero Conflict</span>
              </div>
            </div>
            <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
              <div>
                <h3 class="text-xl font-bold text-white hover:text-blueprint-cyan transition-colors">
                  Dual-Stage Epicyclic Reducer Subassembly & GD&T Package
                </h3>
                <p class="text-blueprint-muted text-sm mt-2 leading-relaxed">
                  Developed fully parametric planetary reduction gear set with ISO metric involute tooth profiles. Generated 12 production drawings with datum reference frames.
                </p>
              </div>
              <div class="grid grid-cols-3 gap-2 py-2 border-y border-blueprint-border/60 font-mono text-xs">
                <div><span class="block text-blueprint-muted text-[10px]">GEAR RATIO</span><span class="text-blueprint-cyan font-bold">14.8 : 1</span></div>
                <div><span class="block text-blueprint-muted text-[10px]">CLEARANCE</span><span class="text-white font-bold">H7 / g6</span></div>
                <div><span class="block text-blueprint-muted text-[10px]">PARTS</span><span class="text-blueprint-amber font-bold">34 Units</span></div>
              </div>
              <div class="flex flex-wrap items-center justify-between gap-3 pt-2">
                <div class="flex flex-wrap gap-1.5 font-mono text-[10px]">
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">SolidWorks</span>
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">AutoCAD</span>
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">GD&T</span>
                </div>
                <button class="open-case-study-btn text-xs font-mono text-blueprint-cyan hover:underline flex items-center gap-1 font-semibold" data-project="2">
                  FULL CASE STUDY <span>→</span>
                </button>
              </div>
            </div>
          </article>

          <!-- PROJECT 4 -->
          <article class="project-card glass-card rounded-lg overflow-hidden flex flex-col reticle-corner reveal-on-scroll" data-category="hardware">
            <div class="fea-spectrum-bar"></div>
            <div class="relative bg-blueprint-bg/80 border-b border-blueprint-border p-6 flex flex-col justify-between h-48 overflow-hidden group">
              <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#10B981_1px,transparent_1px)] [background-size:12px_12px]"></div>
              <div class="flex items-center justify-between z-10 font-mono text-[11px] text-blueprint-muted">
                <span class="px-2 py-0.5 rounded bg-blueprint-surface border border-blueprint-border text-emerald-400">HARDWARE & LAB</span>
                <span>VOLTAGE: 24V / 12V / 5V DC</span>
              </div>
              <div class="flex items-center justify-center z-10 text-center">
                <div>
                  <div class="text-2xl font-mono font-bold text-white tracking-wider">4-CHANNEL ISOLATED</div>
                  <div class="text-xs font-mono text-emerald-400">RIPPLE: &lt; 18 mVpp @ 5A</div>
                </div>
              </div>
              <div class="flex items-center justify-between z-10 font-mono text-[10px] text-blueprint-muted">
                <span>TEST RIG: Oscilloscope / Rigol</span>
                <span>PROTECTION: OVP / OCP</span>
              </div>
            </div>
            <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
              <div>
                <h3 class="text-xl font-bold text-white hover:text-blueprint-cyan transition-colors">
                  Multi-Rail Sensor Power Distribution & Instrumentation Rig
                </h3>
                <p class="text-blueprint-muted text-sm mt-2 leading-relaxed">
                  Engineered calibration bench for strain gauges and thermal transducers. Integrated isolated buck circuits with active TVS protection and continuous serial telemetry.
                </p>
              </div>
              <div class="grid grid-cols-3 gap-2 py-2 border-y border-blueprint-border/60 font-mono text-xs">
                <div><span class="block text-blueprint-muted text-[10px]">POWER</span><span class="text-blueprint-cyan font-bold">120 W</span></div>
                <div><span class="block text-blueprint-muted text-[10px]">LOG RATE</span><span class="text-white font-bold">100 Hz</span></div>
                <div><span class="block text-blueprint-muted text-[10px]">CUTOFF</span><span class="text-blueprint-amber font-bold">75°C Auto</span></div>
              </div>
              <div class="flex flex-wrap items-center justify-between gap-3 pt-2">
                <div class="flex flex-wrap gap-1.5 font-mono text-[10px]">
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">Power Electronics</span>
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">Diagnostics</span>
                  <span class="px-2 py-0.5 rounded bg-blueprint-border/60 text-blueprint-muted">Prototyping</span>
                </div>
                <button class="open-case-study-btn text-xs font-mono text-blueprint-cyan hover:underline flex items-center gap-1 font-semibold" data-project="3">
                  FULL CASE STUDY <span>→</span>
                </button>
              </div>
            </div>
          </article>

        </div>
      </div>
    </section>

    <!-- =========================================
         TECHNICAL SKILLS MATRIX
         ========================================= -->
    <section id="skills" class="py-24 border-b border-blueprint-border bg-blueprint-bg/50 relative">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="mb-12 pb-6 border-b border-blueprint-border/80">
          <div class="flex items-center gap-2 text-blueprint-cyan font-mono text-xs tracking-widest uppercase mb-1">
            <span class="w-1.5 h-1.5 bg-blueprint-cyan"></span> 02. TOOLBOX & COMPETENCY
          </div>
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">Engineering Skills Matrix</h2>
          <p class="text-blueprint-muted text-sm mt-1">
            Validated engineering software, simulation toolchains, and hands-on laboratory proficiencies.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          
          <!-- Simulation -->
          <div class="glass-card rounded-lg p-6 space-y-6 reticle-corner reveal-on-scroll">
            <div class="flex items-center justify-between border-b border-blueprint-border pb-3">
              <h3 class="text-lg font-bold text-white flex items-center gap-2">
                <span class="text-blueprint-cyan">01//</span> Simulation & Analysis
              </h3>
              <svg class="w-5 h-5 text-blueprint-cyan" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"/></svg>
            </div>
            <ul class="space-y-4 font-mono text-xs">
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">Ansys Mechanical (FEA)</span><span class="text-blueprint-cyan">Advanced</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Static Structural, Boundary Restraints, Stress Singularity Auditing</p>
              </li>
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">Ansys Granta Selector</span><span class="text-blueprint-cyan">Proficient</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Ashby Material Performance Charts, Cost & Environmental Optimization</p>
              </li>
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">OpenRocket (BIRST Honored)</span><span class="text-blueprint-amber">Awarded</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Center of Pressure vs CG Drift, Transonic Flutter, Ballistic Trajectory</p>
              </li>
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">MATLAB / Simulink</span><span class="text-blueprint-cyan">Proficient</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Numerical ODE Solvers, Aerodynamic Drag Coefficients, Signal Filtering</p>
              </li>
            </ul>
          </div>

          <!-- CAD -->
          <div class="glass-card rounded-lg p-6 space-y-6 reticle-corner reveal-on-scroll">
            <div class="flex items-center justify-between border-b border-blueprint-border pb-3">
              <h3 class="text-lg font-bold text-white flex items-center gap-2">
                <span class="text-blueprint-cyan">02//</span> CAD & Technical Drafting
              </h3>
              <svg class="w-5 h-5 text-blueprint-cyan" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 4a2 2 0 114 0v1a1 1 0 001 1h3a1 1 0 011 1v3a1 1 0 01-1 1h-1a2 2 0 100 4h1a1 1 0 011 1v3a1 1 0 01-1 1h-3a1 1 0 01-1-1v-1a2 2 0 10-4 0v1a1 1 0 01-1 1H7a1 1 0 01-1-1v-3a1 1 0 00-1-1H4a2 2 0 110-4h1a1 1 0 001-1V7a1 1 0 011-1h3a1 1 0 001-1V4z"/></svg>
            </div>
            <ul class="space-y-4 font-mono text-xs">
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">SolidWorks (Part/Assy)</span><span class="text-blueprint-cyan">CSWA Track</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Parametric 3D Solid Modeling, Top-Down Assemblies, Clash Detection</p>
              </li>
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">GD&T (ASME Y14.5)</span><span class="text-blueprint-cyan">Advanced</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Datum Reference Frames, Position True Tolerances, Runout & Clearance</p>
              </li>
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">AutoCAD 2D Drafting</span><span class="text-blueprint-cyan">Proficient</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Engineering Production Drawings, Cross-Sections, ISO Standards</p>
              </li>
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">DFM & Prototyping</span><span class="text-blueprint-amber">Applied</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Design for 3D Printing (FDM), CNC Clearance, Sheet Metal Forming</p>
              </li>
            </ul>
          </div>

          <!-- Hardware -->
          <div class="glass-card rounded-lg p-6 space-y-6 reticle-corner reveal-on-scroll">
            <div class="flex items-center justify-between border-b border-blueprint-border pb-3">
              <h3 class="text-lg font-bold text-white flex items-center gap-2">
                <span class="text-blueprint-cyan">03//</span> Hardware & Validation
              </h3>
              <svg class="w-5 h-5 text-blueprint-cyan" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
            </div>
            <ul class="space-y-4 font-mono text-xs">
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">DC Power Systems</span><span class="text-blueprint-cyan">Hands-On</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Linear & Buck Regulators, Reverse Polarity Protection, Ripple Analysis</p>
              </li>
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">Bench Diagnostics</span><span class="text-blueprint-cyan">Proficient</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Oscilloscopes, Digital Multimeters, Shunts, Transducer Signal Conditioning</p>
              </li>
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">Mechatronics Integration</span><span class="text-blueprint-cyan">IMechE Tested</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Arduino Microcontrollers, Sensor Telemetry, Actuator Motor Controls</p>
              </li>
              <li class="space-y-1">
                <div class="flex justify-between"><span class="text-blueprint-text font-semibold">Machine Shop Safety</span><span class="text-blueprint-amber">Certified</span></div>
                <p class="text-blueprint-muted text-[11px] font-sans">Manual Mills, Lathes, Drill Presses, Precision Calipers & Micrometers</p>
              </li>
            </ul>
          </div>

        </div>
      </div>
    </section>

    <!-- =========================================
         NEW: DEDICATED CERTIFICATIONS SECTION
         ========================================= -->
    <section id="certifications" class="py-24 border-b border-blueprint-border relative bg-blueprint-bg">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 pb-6 border-b border-blueprint-border/80">
          <div>
            <div class="flex items-center gap-2 text-blueprint-cyan font-mono text-xs tracking-widest uppercase mb-1">
              <span class="w-1.5 h-1.5 bg-blueprint-cyan"></span> 03. FORMAL ACCREDITATIONS
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">Certifications & Honors</h2>
            <p class="text-blueprint-muted text-sm mt-1 max-w-xl">
              Verified competition honors, international simulation challenges, and institutional credentials.
            </p>
          </div>
          <div class="mt-4 md:mt-0 font-mono text-xs text-blueprint-muted">
            TOTAL VERIFIED: <span class="text-blueprint-cyan font-bold">03 RECORDS</span>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
          
          <!-- CERTIFICATE 1: BIRST Bronze Honor Level III -->
          <div class="glass-card rounded-lg overflow-hidden flex flex-col justify-between reticle-corner reveal-on-scroll border border-blueprint-amber/30">
            <div class="fea-spectrum-bar"></div>
            
            <div class="p-6 space-y-4">
              <!-- Top Metadata Badge -->
              <div class="flex items-center justify-between font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-blueprint-amber/10 border border-blueprint-amber/40 text-blueprint-amber font-semibold">
                  HONOR LEVEL III
                </span>
                <span class="text-blueprint-muted">BRAZIL // 2026</span>
              </div>

              <!-- Certificate Title -->
              <div>
                <h3 class="text-xl font-bold text-white group-hover:text-blueprint-cyan transition-colors">
                  Bronze Honor &mdash; Level III
                </h3>
                <p class="text-blueprint-cyan font-mono text-xs mt-1">
                  Brazilian International Rocket Simulation Tournament (BIRST)
                </p>
              </div>

              <!-- Description -->
              <p class="text-blueprint-muted text-xs leading-relaxed">
                Awarded by <strong class="text-blueprint-text">OSIFOG</strong> for outstanding performance in aerospace rocket simulation. Designs were assessed via mathematical scoring algorithms evaluating trajectory performance, stability, and aerospace theory.
              </p>

              <!-- Technical Details Strip -->
              <div class="p-3 bg-blueprint-bg rounded border border-blueprint-border/60 font-mono text-[11px] space-y-1.5">
                <div class="flex justify-between">
                  <span class="text-blueprint-muted">CREDENTIAL ID:</span>
                  <span class="text-blueprint-amber font-bold">W9WZW6</span>
                </div>
                <div class="flex justify-between">
                  <span class="text-blueprint-muted">ORGANIZATION:</span>
                  <span class="text-blueprint-text">OSIFOG (Brazil)</span>
                </div>
                <div class="flex justify-between">
                  <span class="text-blueprint-muted">EVALUATION:</span>
                  <span class="text-blueprint-cyan">Math Flight Formula</span>
                </div>
              </div>
            </div>

            <!-- Inspect Button / Action -->
            <div class="p-6 pt-0">
              <button class="open-cert-modal-btn w-full py-2.5 px-4 rounded border border-blueprint-border hover:border-blueprint-amber bg-blueprint-surface hover:bg-blueprint-amber/10 text-blueprint-text hover:text-blueprint-amber font-mono text-xs tracking-wider transition-all flex items-center justify-center gap-2"
                      data-cert-index="0">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/></svg>
                INSPECT CREDENTIAL DOCUMENT
              </button>
            </div>
          </div>

          <!-- CERTIFICATE 2: IMechE Mechathon X -->
          <div class="glass-card rounded-lg overflow-hidden flex flex-col justify-between reticle-corner reveal-on-scroll border border-blueprint-cyan/30">
            <div class="fea-spectrum-bar"></div>
            
            <div class="p-6 space-y-4">
              <div class="flex items-center justify-between font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-blueprint-cyan/10 border border-blueprint-cyan/40 text-blueprint-cyan font-semibold">
                  IMechE COMPETITION
                </span>
                <span class="text-blueprint-muted">NED UET CHAPTER</span>
              </div>

              <div>
                <h3 class="text-xl font-bold text-white group-hover:text-blueprint-cyan transition-colors">
                  Mechathon X &mdash; Certificate of Appreciation
                </h3>
                <p class="text-blueprint-cyan font-mono text-xs mt-1">
                  Institution of Mechanical Engineers (IMechE)
                </p>
              </div>

              <p class="text-blueprint-muted text-xs leading-relaxed">
                Presented by the <strong class="text-blueprint-text">IMechE NED Student Chapter</strong> in collaboration with <strong class="text-blueprint-text">Reon Energy</strong>. Awarded for active technical participation and problem-solving in the Mechathon X engineering hackathon.
              </p>

              <div class="p-3 bg-blueprint-bg rounded border border-blueprint-border/60 font-mono text-[11px] space-y-1.5">
                <div class="flex justify-between">
                  <span class="text-blueprint-muted">SIGNATORY:</span>
                  <span class="text-blueprint-text font-bold">Dr. Tariq Jamil</span>
                </div>
                <div class="flex justify-between">
                  <span class="text-blueprint-muted">STUDENT CHAIR:</span>
                  <span class="text-blueprint-text">Asad Ali</span>
                </div>
                <div class="flex justify-between">
                  <span class="text-blueprint-muted">INDUSTRY PARTNER:</span>
                  <span class="text-blueprint-cyan">Reon Energy</span>
                </div>
              </div>
            </div>

            <div class="p-6 pt-0">
              <button class="open-cert-modal-btn w-full py-2.5 px-4 rounded border border-blueprint-border hover:border-blueprint-cyan bg-blueprint-surface hover:bg-blueprint-cyan/10 text-blueprint-text hover:text-blueprint-cyan font-mono text-xs tracking-wider transition-all flex items-center justify-center gap-2"
                      data-cert-index="1">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/></svg>
                INSPECT CREDENTIAL DOCUMENT
              </button>
            </div>
          </div>

          <!-- CERTIFICATE 3: Middlesex University London / Aptech -->
          <div class="glass-card rounded-lg overflow-hidden flex flex-col justify-between reticle-corner reveal-on-scroll border border-blueprint-border">
            <div class="fea-spectrum-bar"></div>
            
            <div class="p-6 space-y-4">
              <div class="flex items-center justify-between font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-blueprint-surface border border-blueprint-border text-emerald-400 font-semibold">
                  GRADE B // CEFR A1.1
                </span>
                <span class="text-blueprint-muted">AUG 2023</span>
              </div>

              <div>
                <h3 class="text-xl font-bold text-white group-hover:text-blueprint-cyan transition-colors">
                  Certificate of Achievement (English A1.1)
                </h3>
                <p class="text-blueprint-cyan font-mono text-xs mt-1">
                  Middlesex University London / Aptech Academy
                </p>
              </div>

              <p class="text-blueprint-muted text-xs leading-relaxed">
                Course designed by <strong class="text-blueprint-text">Middlesex University London</strong> aligned to the Common European Framework of Reference for Languages (CEFR). Completed at ACE-PK-KARACHI-10-METRO-STAR-GATE.
              </p>

              <div class="p-3 bg-blueprint-bg rounded border border-blueprint-border/60 font-mono text-[11px] space-y-1.5">
                <div class="flex justify-between">
                  <span class="text-blueprint-muted">SERIAL NUMBER:</span>
                  <span class="text-emerald-400 font-bold">501584</span>
                </div>
                <div class="flex justify-between">
                  <span class="text-blueprint-muted">ISSUED BY:</span>
                  <span class="text-blueprint-text">AGLSM SDN BHD</span>
                </div>
                <div class="flex justify-between">
                  <span class="text-blueprint-muted">FRAMEWORK:</span>
                  <span class="text-blueprint-cyan">CEFR Standard</span>
                </div>
              </div>
            </div>

            <div class="p-6 pt-0">
              <button class="open-cert-modal-btn w-full py-2.5 px-4 rounded border border-blueprint-border hover:border-blueprint-cyan bg-blueprint-surface hover:bg-blueprint-cyan/10 text-blueprint-text hover:text-blueprint-cyan font-mono text-xs tracking-wider transition-all flex items-center justify-center gap-2"
                      data-cert-index="2">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/></svg>
                INSPECT CREDENTIAL DOCUMENT
              </button>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- =========================================
         EDUCATION & HIGHLIGHTS TIMELINE
         ========================================= -->
    <section id="timeline" class="py-24 border-b border-blueprint-border relative">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="mb-12 pb-6 border-b border-blueprint-border/80">
          <div class="flex items-center gap-2 text-blueprint-cyan font-mono text-xs tracking-widest uppercase mb-1">
            <span class="w-1.5 h-1.5 bg-blueprint-cyan"></span> 04. ACADEMIC RECORD
          </div>
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">Education & Milestones</h2>
          <p class="text-blueprint-muted text-sm mt-1">
            Undergraduate journey at NED University of Engineering & Technology.
          </p>
        </div>

        <div class="relative border-l border-blueprint-border ml-4 sm:ml-32 space-y-12">

          <!-- Milestone 1 -->
          <div class="relative pl-8 sm:pl-10 reveal-on-scroll">
            <div class="absolute -left-3 top-1.5 w-6 h-6 rounded-full bg-blueprint-surface border-2 border-blueprint-cyan flex items-center justify-center">
              <span class="w-1.5 h-1.5 rounded-full bg-blueprint-cyan"></span>
            </div>
            <div class="hidden sm:block absolute -left-36 top-1 text-right font-mono text-xs text-blueprint-muted">
              2023 &mdash; 2027<br><span class="text-blueprint-cyan">Expected Grad</span>
            </div>

            <div class="glass-card rounded-lg p-6 reticle-corner">
              <div class="sm:hidden font-mono text-xs text-blueprint-cyan mb-1">2023 &mdash; 2027 (Expected)</div>
              <h3 class="text-lg font-bold text-white">B.E. in Mechanical Engineering</h3>
              <p class="text-blueprint-cyan font-mono text-xs mt-0.5">NED University of Engineering & Technology (Karachi)</p>
              
              <div class="mt-4 text-blueprint-muted text-sm space-y-2">
                <p><strong class="text-blueprint-text">Core Curriculum:</strong> Mechanics of Materials, Computer-Aided Design (CAD), Thermodynamics, Fluid Mechanics, Engineering Metallurgy, Manufacturing Processes.</p>
                <p><strong class="text-blueprint-text">Academic Status:</strong> 2nd-Year Mechanical Engineering Student. Active participant in IMechE technical challenges and international simulation contests.</p>
              </div>
            </div>
          </div>

          <!-- Milestone 2 -->
          <div class="relative pl-8 sm:pl-10 reveal-on-scroll">
            <div class="absolute -left-3 top-1.5 w-6 h-6 rounded-full bg-blueprint-surface border-2 border-blueprint-amber flex items-center justify-center">
              <span class="w-1.5 h-1.5 rounded-full bg-blueprint-amber"></span>
            </div>
            <div class="hidden sm:block absolute -left-36 top-1 text-right font-mono text-xs text-blueprint-muted">
              2024 &mdash; Present<br><span class="text-blueprint-amber">Competition</span>
            </div>

            <div class="glass-card rounded-lg p-6 reticle-corner">
              <div class="sm:hidden font-mono text-xs text-blueprint-amber mb-1">2024 &mdash; Present</div>
              <h3 class="text-lg font-bold text-white">Aerospace Simulation Competitor</h3>
              <p class="text-blueprint-amber font-mono text-xs mt-0.5">Brazilian International Rocket Simulation Tournament (BIRST / OSIFOG)</p>
              
              <div class="mt-4 text-blueprint-muted text-sm space-y-2">
                <p>• Engineered mathematical models for high-power rocket trajectories to earn <strong class="text-blueprint-text">Bronze Honor (Level III)</strong>.</p>
                <p>• Applied numerical Runge-Kutta flight equation solving and center of pressure aerodynamic stability optimizations.</p>
              </div>
            </div>
          </div>

          <!-- Milestone 3 -->
          <div class="relative pl-8 sm:pl-10 reveal-on-scroll">
            <div class="absolute -left-3 top-1.5 w-6 h-6 rounded-full bg-blueprint-surface border-2 border-blueprint-border flex items-center justify-center">
              <span class="w-1.5 h-1.5 rounded-full bg-blueprint-muted"></span>
            </div>
            <div class="hidden sm:block absolute -left-36 top-1 text-right font-mono text-xs text-blueprint-muted">
              2023 &mdash; 2024<br><span class="text-blueprint-muted">IMechE</span>
            </div>

            <div class="glass-card rounded-lg p-6 reticle-corner">
              <div class="sm:hidden font-mono text-xs text-blueprint-muted mb-1">2023 &mdash; 2024</div>
              <h3 class="text-lg font-bold text-white">Mechathon X Engineering Participant</h3>
              <p class="text-blueprint-muted font-mono text-xs mt-0.5">IMechE NED UET Chapter & Reon Energy</p>
              
              <div class="mt-4 text-blueprint-muted text-sm space-y-2">
                <p>• Collaborated with interdisciplinary engineering students on rapid mechatronic hardware challenges.</p>
                <p>• Validated mechanical structures under time and budget constraints during live hackathon judging.</p>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- =========================================
         CONTACT & INQUIRY SECTION
         ========================================= -->
    <section id="contact" class="py-24 relative">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        
        <div class="inline-flex items-center gap-2 text-blueprint-cyan font-mono text-xs tracking-widest uppercase mb-2">
          <span class="w-1.5 h-1.5 bg-blueprint-cyan"></span> 05. TRANSMISSION / INQUIRY
        </div>
        
        <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white mb-4">
          Open to 2027 Engineering Internships
        </h2>
        
        <p class="text-blueprint-muted text-base max-w-xl mx-auto mb-10 leading-relaxed">
          Seeking mechanical design, FEA structural simulation, and aerospace engineering internship opportunities.
        </p>

        <div class="glass-card rounded-xl p-8 max-w-xl mx-auto text-center space-y-6 reticle-corner">
          
          <div class="space-y-1">
            <span class="text-xs font-mono text-blueprint-muted uppercase tracking-wider">Direct Communications Channel</span>
            <!-- REPLACE WITH YOUR ACTUAL EMAIL -->
            <div id="email-text" class="text-xl sm:text-2xl font-mono font-bold text-blueprint-cyan break-all">
              huzaifa.engineering@example.com
            </div>
          </div>

          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <button id="copy-email-btn" class="w-full sm:w-auto px-6 py-3 rounded bg-blueprint-cyan hover:bg-blueprint-cyanHover text-black font-mono text-xs font-bold tracking-wider transition-all shadow-[0_0_15px_rgba(6,182,212,0.3)] flex items-center justify-center gap-2">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3"/></svg>
              <span id="copy-btn-text">COPY EMAIL TO CLIPBOARD</span>
            </button>

            <a href="mailto:huzaifa.engineering@example.com" class="w-full sm:w-auto px-6 py-3 rounded border border-blueprint-border hover:border-blueprint-muted bg-blueprint-surface text-blueprint-text font-mono text-xs tracking-wider transition-all flex items-center justify-center gap-2">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
              OPEN EMAIL CLIENT
            </a>
          </div>

          <div id="copy-toast" class="hidden text-xs font-mono text-emerald-400 bg-emerald-950/40 border border-emerald-500/30 py-1.5 px-3 rounded inline-block">
            ✓ Copied email address to clipboard.
          </div>

          <div class="pt-6 border-t border-blueprint-border flex items-center justify-center gap-6 font-mono text-xs">
            <!-- REPLACE WITH YOUR ACTUAL URLS -->
            <a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener" class="text-blueprint-muted hover:text-blueprint-cyan transition-colors flex items-center gap-1.5">
              <span>LinkedIn</span> ↗
            </a>
            <span class="text-blueprint-border">•</span>
            <a href="https://grabcad.com/yourusername" target="_blank" rel="noopener" class="text-blueprint-muted hover:text-blueprint-cyan transition-colors flex items-center gap-1.5">
              <span>GrabCAD</span> ↗
            </a>
            <span class="text-blueprint-border">•</span>
            <a href="https://github.com/yourusername" target="_blank" rel="noopener" class="text-blueprint-muted hover:text-blueprint-cyan transition-colors flex items-center gap-1.5">
              <span>GitHub</span> ↗
            </a>
          </div>
        </div>

      </div>
    </section>
  </main>

  <!-- =========================================
       FOOTER
       ========================================= -->
  <footer class="border-t border-blueprint-border bg-blueprint-bg py-8 font-mono text-xs text-blueprint-muted">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
      <div class="flex items-center gap-2">
        <span class="w-2 h-2 bg-blueprint-cyan"></span>
        <span>SYS: MUHAMMAD_HUIZAIFA_NEDUET_MECH</span>
      </div>
      <div>
        Designed for GitHub Pages &bull; HTML5 / TailwindCSS / Vanilla JS
      </div>
      <div class="text-blueprint-muted/60">
        STATIC &bull; ZERO BUILD TOOLS REQUIRED
      </div>
    </div>
  </footer>

  <!-- =========================================
       MODAL 1: ENGINEERING CASE STUDY MODAL
       ========================================= -->
  <div id="project-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md opacity-0 pointer-events-none transition-opacity duration-200" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div id="modal-dialog" class="glass-card bg-[#0F1522] border border-blueprint-cyan/30 rounded-xl max-w-3xl w-full max-h-[90vh] overflow-y-auto shadow-2xl transform scale-95 transition-transform duration-200 p-6 sm:p-8 space-y-6 relative">
      <button id="modal-close-btn" class="absolute top-4 right-4 p-2 text-blueprint-muted hover:text-white rounded border border-blueprint-border bg-blueprint-surface focus:outline-none focus:ring-2 focus:ring-blueprint-cyan" aria-label="Close Case Study">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>

      <div class="space-y-1 pr-8">
        <div class="flex items-center gap-2 font-mono text-xs text-blueprint-cyan">
          <span id="modal-category">CATEGORY</span>
          <span>&bull;</span>
          <span id="modal-system">SYSTEM SPEC</span>
        </div>
        <h3 id="modal-title" class="text-2xl sm:text-3xl font-bold text-white">Project Title</h3>
      </div>

      <div class="space-y-2 border-t border-blueprint-border pt-4">
        <h4 class="font-mono text-xs uppercase tracking-wider text-blueprint-cyan flex items-center gap-2">
          <span>01.</span> OPERATING PROBLEM & CONSTRAINTS
        </h4>
        <p id="modal-problem" class="text-sm text-blueprint-muted leading-relaxed"></p>
      </div>

      <div class="space-y-3 border-t border-blueprint-border pt-4">
        <h4 class="font-mono text-xs uppercase tracking-wider text-blueprint-cyan flex items-center gap-2">
          <span>02.</span> MATERIAL SELECTION & ASHBY TRADE-OFF (GRANTA SELECTOR)
        </h4>
        <p id="modal-material-desc" class="text-sm text-blueprint-muted leading-relaxed"></p>
        <div class="overflow-x-auto border border-blueprint-border rounded">
          <table class="w-full text-left font-mono text-xs">
            <thead class="bg-blueprint-surface text-blueprint-muted border-b border-blueprint-border">
              <tr>
                <th class="p-2.5">Candidate Material</th>
                <th class="p-2.5">Yield (MPa)</th>
                <th class="p-2.5">Density (g/cm³)</th>
                <th class="p-2.5">Index Metric</th>
                <th class="p-2.5">Verdict</th>
              </tr>
            </thead>
            <tbody id="modal-material-table" class="divide-y divide-blueprint-border text-blueprint-text"></tbody>
          </table>
        </div>
      </div>

      <div class="space-y-3 border-t border-blueprint-border pt-4">
        <h4 class="font-mono text-xs uppercase tracking-wider text-blueprint-cyan flex items-center gap-2">
          <span>03.</span> SIMULATION BOUNDARY CONDITIONS & MESH CONVERGENCE
        </h4>
        <div id="modal-fea-specs" class="grid grid-cols-1 sm:grid-cols-2 gap-4 font-mono text-xs"></div>
      </div>

      <div class="space-y-2 border-t border-blueprint-border pt-4 bg-blueprint-cyan/5 p-4 rounded border border-blueprint-cyan/20">
        <h4 class="font-mono text-xs uppercase tracking-wider text-blueprint-cyan flex items-center gap-2 font-bold">
          <span>04.</span> QUANTIFIED ENGINEERING OUTCOME & DELIVERABLE
        </h4>
        <p id="modal-outcome" class="text-sm text-blueprint-text leading-relaxed font-sans"></p>
      </div>

      <div class="flex items-center justify-end gap-3 pt-2">
        <button id="modal-secondary-close" class="px-5 py-2 rounded border border-blueprint-border hover:bg-blueprint-surface text-blueprint-text font-mono text-xs tracking-wider">
          CLOSE CASE STUDY (ESC)
        </button>
      </div>
    </div>
  </div>

  <!-- =========================================
       MODAL 2: CERTIFICATE INSPECTION LIGHTBOX
       ========================================= -->
  <div id="cert-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/85 backdrop-blur-md opacity-0 pointer-events-none transition-opacity duration-200" role="dialog" aria-modal="true" aria-labelledby="cert-modal-title">
    <div id="cert-modal-dialog" class="glass-card bg-[#0F1522] border border-blueprint-cyan/40 rounded-xl max-w-2xl w-full max-h-[92vh] overflow-y-auto shadow-2xl transform scale-95 transition-transform duration-200 p-6 space-y-4 relative">
      
      <button id="cert-modal-close-btn" class="absolute top-4 right-4 p-2 text-blueprint-muted hover:text-white rounded border border-blueprint-border bg-blueprint-surface focus:outline-none" aria-label="Close Certificate">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>

      <div>
        <span id="cert-modal-org" class="font-mono text-xs text-blueprint-cyan">ORGANIZATION</span>
        <h3 id="cert-modal-title" class="text-xl sm:text-2xl font-bold text-white mt-1">Certificate Title</h3>
      </div>

      <!-- Preview Box (User can replace with their actual image files) -->
      <div class="relative rounded-lg overflow-hidden border border-blueprint-border bg-blueprint-bg flex items-center justify-center min-h-[300px] p-2">
        <img id="cert-modal-img" src="" alt="Verified Certificate" class="max-h-[60vh] w-auto object-contain rounded shadow-lg">
      </div>

      <!-- Metadata Box -->
      <div id="cert-modal-meta" class="p-4 rounded bg-blueprint-surface border border-blueprint-border font-mono text-xs space-y-2">
        <!-- Populated via JS -->
      </div>

      <div class="flex justify-end pt-2">
        <button id="cert-modal-close-action" class="px-5 py-2 rounded border border-blueprint-border hover:bg-blueprint-surface text-blueprint-text font-mono text-xs">
          CLOSE VIEWER (ESC)
        </button>
      </div>

    </div>
  </div>

  <!-- =========================================
       SCRIPTS
       ========================================= -->
  <script>
    // -------------------------------------------------------------
    // DATA: CERTIFICATES REPOSITORY
    // -------------------------------------------------------------
    const CERTIFICATES_DATA = [
      {
        title: "Bronze Honor Level III &mdash; Rocket Simulation",
        org: "OSIFOG / BIRST (Brazilian International Rocket Simulation Tournament)",
        // Save your 3rd uploaded image as: assets/certs/birst-rocket.jpg
        img: "assets/certs/birst-rocket.jpg",
        fallbackLabel: "BIRST Bronze Honor Certificate (ID: W9WZW6)",
        meta: [
          { k: "RECIPIENT", v: "Muhammad Huzaifa (M Huzaifa)" },
          { k: "CREDENTIAL ID", v: "W9WZW6" },
          { k: "LOCATION & DATE", v: "Brazil, December 2026" },
          { k: "ASSESSMENT", v: "Mathematical scoring formula on trajectory & aerodynamic data" },
          { k: "VERIFICATION", v: "Signed by Vinícius Leandro Vargas do Lago (BIRST President)" }
        ]
      },
      {
        title: "Mechathon X &mdash; Certificate of Appreciation",
        org: "Institution of Mechanical Engineers (IMechE) // NED UET Student Chapter",
        // Save your 1st uploaded image as: assets/certs/mechathon-x.jpg
        img: "assets/certs/mechathon-x.jpg",
        fallbackLabel: "IMechE Mechathon X Certificate",
        meta: [
          { k: "RECIPIENT", v: "Muhammad Huzaifa" },
          { k: "EVENT", v: "Mechathon X Engineering Challenge" },
          { k: "INSTITUTION", v: "NED University of Engineering & Technology" },
          { k: "SIGNATORIES", v: "Dr. Tariq Jamil (Faculty Advisor) & Asad Ali (Student Chair)" },
          { k: "PARTNER", v: "Reon Energy" }
        ]
      },
      {
        title: "Certificate of Achievement (English A1.1 - Grade B)",
        org: "Middlesex University London & Aptech English Learning Academy",
        // Save your 2nd uploaded image as: assets/certs/english-cefr.jpg
        img: "assets/certs/english-cefr.jpg",
        fallbackLabel: "Middlesex Univ English Certificate (Sr: 501584)",
        meta: [
          { k: "RECIPIENT", v: "Muhammad Huzaifa" },
          { k: "SERIAL NO", v: "501584" },
          { k: "DATE", v: "23rd August 2023" },
          { k: "GRADE & LEVEL", v: "Grade B &bull; CEFR A1.1 Framework" },
          { k: "ISSUED BY", v: "AGLSM SDN BHD, Kuala Lumpur, Malaysia" }
        ]
      }
    ];

    // -------------------------------------------------------------
    // DATA: ENGINEERING CASE STUDIES
    // -------------------------------------------------------------
    const CASE_STUDIES = [
      {
        id: 0,
        category: "FEA & MATERIALS",
        system: "SOLVER: ANSYS MECHANICAL 2024 R1",
        title: "Structural Pivot Bracket: Optimization & Material Trade-Off",
        problem: "Linkage under 8.5 kN multi-axial bearing forces requiring Min FOS ≥ 2.0 and mass reduction exceeding 20%.",
        materialDesc: "Evaluated Al 7075-T6 vs Ti-6Al-4V using Ansys Granta minimum mass performance index E^(1/2) / ρ.",
        candidates: [
          { name: "Al 7075-T6 (Selected)", yield: "503 MPa", density: "2.81", index: "0.252", verdict: "Optimal strength-to-weight and machinability" },
          { name: "Ti-6Al-4V (Grade 5)", yield: "880 MPa", density: "4.43", index: "0.211", verdict: "Excess raw material cost" },
          { name: "AISI 4130 Steel", yield: "435 MPa", density: "7.85", index: "0.084", verdict: "Disqualified: Mass penalty" }
        ],
        boundaryConditions: [
          { label: "Applied Load", val: "8,500 N Vector at +15°" },
          { label: "Supports", val: "Fixed cylindrical pin bearing" },
          { label: "Element Formulation", val: "10-Node Quadratic Tet (SOLID187)" },
          { label: "Stress Metric", val: "Von Mises: 184.2 MPa (FOS 2.14)" }
        ],
        outcome: "Topology optimization trimmed part mass by 26.4% (420g to 309g) while meeting all aerospace stiffness criteria."
      },
      {
        id: 1,
        category: "AEROSPACE & SIMULATION",
        system: "SIMULATOR: OPENROCKET / BIRST TOURNAMENT",
        title: "Single-Stage Rocket Flight Dynamics (BIRST Bronze Honor)",
        problem: "Control static stability between 1.8 and 2.3 calibers through transonic velocity (Mach 0.75 - 0.90) without structural flutter.",
        materialDesc: "Selected 3K 2x2 twill Carbon Fiber / Epoxy matrix for clipped-delta fins to maximize torsional flutter resistance.",
        candidates: [
          { name: "Carbon Fiber / Epoxy", yield: "600 MPa", density: "1.55", index: "0.450", verdict: "Selected: High flutter rigidity" },
          { name: "G10 Garolite", yield: "270 MPa", density: "1.85", index: "0.190", verdict: "Unfavorable aft weight distribution" },
          { name: "Aircraft Birch", yield: "45 MPa", density: "0.68", index: "0.080", verdict: "Disqualified: Aerodynamic delamination" }
        ],
        boundaryConditions: [
          { label: "Impulse Motor", val: "Cesaroni K-Class (1,740 N·s)" },
          { label: "Wind Conditions", val: "12 knot crosswind gust model" },
          { label: "Time Step", val: "Δt = 0.001s (Runge-Kutta 4th order)" },
          { label: "Stability", val: "2.04 calibers at burnout" }
        ],
        outcome: "Awarded Bronze Honor Level III in the Brazilian International Rocket Simulation Tournament (BIRST / OSIFOG)."
      },
      {
        id: 2,
        category: "CAD & DRAFTING",
        system: "CAD: SOLIDWORKS / ASME Y14.5",
        title: "Dual-Stage Epicyclic Reducer Subassembly & GD&T Package",
        problem: "Compact 14.8:1 reduction drive inside an 85mm envelope with 0.04 - 0.08 mm backlash tolerance.",
        materialDesc: "Case-hardened AISI 8620 Alloy Steel gears paired with Al 6061-T6 anodized chassis.",
        candidates: [
          { name: "AISI 8620 (Gears)", yield: "530 MPa", density: "7.85", index: "58-62 HRC", verdict: "Exceptional surface hardness" },
          { name: "Al 6061-T6 (Housing)", yield: "276 MPa", density: "2.70", index: "High Cond", verdict: "Rapid thermal dissipation" },
          { name: "Brass C36000", yield: "310 MPa", density: "8.50", index: "Low Friction", verdict: "Self-lubricating pin sleeves" }
        ],
        boundaryConditions: [
          { label: "Input Torque", val: "2.5 N·m continuous @ 3,000 RPM" },
          { label: "Reduction Ratio", val: "14.8:1 compound planetary" },
          { label: "Tolerance Scheme", val: "ASME Y14.5 MMC True Position" },
          { label: "Collision Check", val: "0.0 mm interference over 360°" }
        ],
        outcome: "Completed 12 production drawing sheets with full datum frames and fit-stack verification."
      },
      {
        id: 3,
        category: "HARDWARE & LAB",
        system: "PLATFORM: ISOLATED DC BENCH CALIBRATION",
        title: "Multi-Rail Sensor Power Distribution & Instrumentation Rig",
        problem: "Suppression of switching ripple on shared 24V/12V/5V rails degrading load cell reading precision.",
        materialDesc: "4-layer FR-4 circuit with unbroken internal ground reference plane.",
        candidates: [
          { name: "4-Layer FR-4", yield: "N/A", density: "1.85", index: "GND Plane", verdict: "Maximum EMI suppression" },
          { name: "2-Layer Standard", yield: "N/A", density: "1.85", index: "High Loop", verdict: "Unacceptable ground bounce" },
          { name: "Aluminum IMS", yield: "N/A", density: "2.70", index: "Thermal", verdict: "Cost prohibitive" }
        ],
        boundaryConditions: [
          { label: "Input Range", val: "18V - 32V DC wide input" },
          { label: "Output Ripple", val: "< 18 mVpp @ 5A dynamic load" },
          { label: "Isolation", val: "1,500 Vrms galvanic barrier" },
          { label: "Thermal Cutoff", val: "Automatic trigger at 75°C" }
        ],
        outcome: "Lowered measurement floor noise by 24 dB, enabling 0.1g resolution at 100 Hz sampling rate."
      }
    ];

    // -------------------------------------------------------------
    // PROJECT FILTERING
    // -------------------------------------------------------------
    const filterButtons = document.querySelectorAll('.filter-btn');
    const projectCards = document.querySelectorAll('.project-card');

    filterButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        filterButtons.forEach(b => {
          b.classList.remove('active', 'border-blueprint-cyan', 'bg-blueprint-cyan/10', 'text-blueprint-cyan');
          b.classList.add('border-blueprint-border', 'bg-blueprint-surface', 'text-blueprint-muted');
        });
        btn.classList.add('active', 'border-blueprint-cyan', 'bg-blueprint-cyan/10', 'text-blueprint-cyan');
        btn.classList.remove('border-blueprint-border', 'bg-blueprint-surface', 'text-blueprint-muted');

        const filter = btn.getAttribute('data-filter');
        projectCards.forEach(card => {
          const category = card.getAttribute('data-category');
          if (filter === 'all' || category === filter) {
            card.style.display = 'flex';
          } else {
            card.style.display = 'none';
          }
        });
      });
    });

    // -------------------------------------------------------------
    // CASE STUDY MODAL LOGIC
    // -------------------------------------------------------------
    const modal = document.getElementById('project-modal');
    const modalDialog = document.getElementById('modal-dialog');
    const closeBtns = [document.getElementById('modal-close-btn'), document.getElementById('modal-secondary-close')];
    const openBtns = document.querySelectorAll('.open-case-study-btn');

    function openModal(projectId) {
      const data = CASE_STUDIES[projectId];
      if (!data) return;

      document.getElementById('modal-category').textContent = data.category;
      document.getElementById('modal-system').textContent = data.system;
      document.getElementById('modal-title').textContent = data.title;
      document.getElementById('modal-problem').textContent = data.problem;
      document.getElementById('modal-material-desc').textContent = data.materialDesc;
      document.getElementById('modal-outcome').textContent = data.outcome;

      const tableBody = document.getElementById('modal-material-table');
      tableBody.innerHTML = '';
      data.candidates.forEach(c => {
        const row = document.createElement('tr');
        row.innerHTML = `
          <td class="p-2.5 font-semibold text-white">${c.name}</td>
          <td class="p-2.5">${c.yield}</td>
          <td class="p-2.5">${c.density}</td>
          <td class="p-2.5 text-blueprint-cyan">${c.index}</td>
          <td class="p-2.5 text-blueprint-muted">${c.verdict}</td>
        `;
        tableBody.appendChild(row);
      });

      const specsGrid = document.getElementById('modal-fea-specs');
      specsGrid.innerHTML = '';
      data.boundaryConditions.forEach(bc => {
        const div = document.createElement('div');
        div.className = 'p-2.5 rounded bg-blueprint-surface border border-blueprint-border';
        div.innerHTML = `
          <div class="text-[10px] text-blueprint-muted uppercase">${bc.label}</div>
          <div class="text-blueprint-cyan font-semibold mt-0.5">${bc.val}</div>
        `;
        specsGrid.appendChild(div);
      });

      modal.classList.remove('opacity-0', 'pointer-events-none');
      modalDialog.classList.remove('scale-95');
      modalDialog.classList.add('scale-100');
      document.body.style.overflow = 'hidden';
    }

    function closeModal() {
      modal.classList.add('opacity-0', 'pointer-events-none');
      modalDialog.classList.remove('scale-100');
      modalDialog.classList.add('scale-95');
      document.body.style.overflow = 'auto';
    }

    openBtns.forEach(btn => {
      btn.addEventListener('click', (e) => {
        e.preventDefault();
        openModal(btn.getAttribute('data-project'));
      });
    });

    closeBtns.forEach(btn => btn.addEventListener('click', closeModal));
    modal.addEventListener('click', (e) => { if (e.target === modal) closeModal(); });

    // -------------------------------------------------------------
    // CERTIFICATE LIGHTBOX MODAL LOGIC
    // -------------------------------------------------------------
    const certModal = document.getElementById('cert-modal');
    const certModalDialog = document.getElementById('cert-modal-dialog');
    const certCloseBtns = [document.getElementById('cert-modal-close-btn'), document.getElementById('cert-modal-close-action')];
    const certOpenBtns = document.querySelectorAll('.open-cert-modal-btn');

    function openCertModal(index) {
      const cert = CERTIFICATES_DATA[index];
      if (!cert) return;

      document.getElementById('cert-modal-org').textContent = cert.org;
      document.getElementById('cert-modal-title').innerHTML = cert.title;
      
      const imgEl = document.getElementById('cert-modal-img');
      imgEl.src = cert.img;
      imgEl.onerror = function() {
        // Fallback display if image hasn't been uploaded yet
        this.src = `https://placehold.co/800x600/131A26/06B6D4?text=${encodeURIComponent(cert.fallbackLabel)}`;
      };

      const metaContainer = document.getElementById('cert-modal-meta');
      metaContainer.innerHTML = '';
      cert.meta.forEach(m => {
        const row = document.createElement('div');
        row.className = 'flex justify-between border-b border-blueprint-border/60 pb-1';
        row.innerHTML = `
          <span class="text-blueprint-muted">${m.k}:</span>
          <span class="text-blueprint-text font-bold">${m.v}</span>
        `;
        metaContainer.appendChild(row);
      });

      certModal.classList.remove('opacity-0', 'pointer-events-none');
      certModalDialog.classList.remove('scale-95');
      certModalDialog.classList.add('scale-100');
      document.body.style.overflow = 'hidden';
    }

    function closeCertModal() {
      certModal.classList.add('opacity-0', 'pointer-events-none');
      certModalDialog.classList.remove('scale-100');
      certModalDialog.classList.add('scale-95');
      document.body.style.overflow = 'auto';
    }

    certOpenBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        openCertModal(btn.getAttribute('data-cert-index'));
      });
    });

    certCloseBtns.forEach(btn => btn.addEventListener('click', closeCertModal));
    certModal.addEventListener('click', (e) => { if (e.target === certModal) closeCertModal(); });

    // Global ESC handler
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        if (!modal.classList.contains('pointer-events-none')) closeModal();
        if (!certModal.classList.contains('pointer-events-none')) closeCertModal();
      }
    });

    // -------------------------------------------------------------
    // CLIPBOARD COPY
    // -------------------------------------------------------------
    const copyBtn = document.getElementById('copy-email-btn');
    const emailText = document.getElementById('email-text').textContent.trim();
    const copyToast = document.getElementById('copy-toast');
    const copyBtnText = document.getElementById('copy-btn-text');

    copyBtn.addEventListener('click', () => {
      navigator.clipboard.writeText(emailText).then(() => {
        copyToast.classList.remove('hidden');
        copyBtnText.textContent = "COPIED TO CLIPBOARD!";
        setTimeout(() => {
          copyToast.classList.add('hidden');
          copyBtnText.textContent = "COPY EMAIL TO CLIPBOARD";
        }, 3500);
      });
    });

    // -------------------------------------------------------------
    // MOBILE NAV & SCROLL REVEAL
    // -------------------------------------------------------------
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    mobileMenuBtn.addEventListener('click', () => mobileMenu.classList.toggle('hidden'));
    mobileMenu.querySelectorAll('a').forEach(l => l.addEventListener('click', () => mobileMenu.classList.add('hidden')));

    const revealElements = document.querySelectorAll('.reveal-on-scroll');
    const observer = new IntersectionObserver((entries, obs) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('revealed');
          obs.unobserve(entry.target);
        }
      });
    }, { threshold: 0.1 });
    revealElements.forEach(el => observer.observe(el));
  </script>
</body>
</html>
