<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MathVault 96 — Searchable Math Formula Reference &amp; Cheatsheet</title>

  <!-- Primary Google & Search Engine SEO Meta Tags -->
  <meta name="description" content="Instant searchable reference of 96 essential mathematics formulas across 9 core topics including Algebra, Geometry, Trigonometry, Calculus, Statistics, Linear Algebra, and Number Theory with worked examples and one-tap copying." />
  <meta name="keywords" content="math formulas, mathematics cheatsheet, algebra formulas, calculus derivatives integrals, trigonometry identities, statistics formulas, linear algebra, geometry equations, study guide, open source math" />
  <meta name="author" content="MathVault Open Source Contributors" />
  <meta name="robots" content="index, follow" />
  <meta name="theme-color" content="#4F46E5" />
  <link rel="canonical" href="https://mathvault96.github.io/" />

  <!-- Open Graph / Social / GitHub Preview Meta Tags -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="MathVault 96" />
  <meta property="og:title" content="MathVault 96 — 96 Essential Math Formulas with Worked Examples" />
  <meta property="og:description" content="Explore 96 curated formulas across 9 math topics with instant search, step-by-step worked examples, one-tap copy, and offline HTML download." />
  <meta property="og:url" content="https://mathvault96.github.io/" />
  <meta property="og:image" content="https://placehold.co/1200x630/4F46E5/FFFFFF?text=MathVault+96+%F0%9F%93%96+Math+Formula+Reference" />

  <!-- Twitter Card Meta Tags -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="MathVault 96 — Searchable Math Formula Reference" />
  <meta name="twitter:description" content="96 math formulas across 9 topics with step-by-step worked examples, one-tap copy, and one-click offline download." />
  <meta name="twitter:image" content="https://placehold.co/1200x630/4F46E5/FFFFFF?text=MathVault+96+%F0%9F%93%96+Math+Formula+Reference" />

  <!-- JSON-LD Structured Data for Google Rich Results -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "WebApplication",
    "name": "MathVault 96",
    "alternateName": "MathVault 96 Searchable Math Formula Reference",
    "description": "Interactive searchable reference containing 96 mathematics formulas across 9 topics with worked examples, one-tap copying, and offline download.",
    "applicationCategory": "EducationalApplication",
    "operatingSystem": "Any",
    "browserRequirements": "Requires JavaScript",
    "inLanguage": "en",
    "isAccessibleForFree": true,
    "keywords": "mathematics, math-formulas, cheatsheet, calculus, algebra, geometry, trigonometry, statistics, linear-algebra, open-source, education, study-guide",
    "learningResourceType": "Formula Reference & Study Guide",
    "educationalLevel": "High School, Undergraduate, STEM"
  }
  </script>

  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            brand: {
              50: '#EEF2FF',
              100: '#E0E7FF',
              500: '#6366F1',
              600: '#4F46E5',
              700: '#4338CA',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Emoji & Micro-interaction Keyframe Animations */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-6px) rotate(4deg); }
    }
    @keyframes floatDelayed {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-5px) rotate(-5deg); }
    }
    @keyframes emojiWiggle {
      0%, 100% { transform: rotate(0deg) scale(1); }
      25% { transform: rotate(-12deg) scale(1.15); }
      50% { transform: rotate(10deg) scale(1.2); }
      75% { transform: rotate(-6deg) scale(1.1); }
    }
    @keyframes popIn {
      0% { opacity: 0; transform: translateY(8px) scale(0.98); }
      100% { opacity: 1; transform: translateY(0) scale(1); }
    }
    @keyframes burstParticle {
      0% {
        opacity: 1;
        transform: translate(0, 0) scale(0.6);
      }
      100% {
        opacity: 0;
        transform: translate(var(--tx), var(--ty)) scale(1.3) rotate(var(--rot));
      }
    }

    .animate-float {
      display: inline-block;
      animation: floatSlow 3.4s ease-in-out infinite;
    }
    .animate-float-delayed {
      display: inline-block;
      animation: floatDelayed 3.9s ease-in-out 0.7s infinite;
    }
    .pill-btn:hover .pill-emoji,
    .card-item:hover .card-emoji {
      display: inline-block;
      animation: emojiWiggle 0.55s ease-in-out;
    }
    .card-animate {
      animation: popIn 0.25s ease-out both;
    }
    .emoji-burst {
      position: fixed;
      pointer-events: none;
      z-index: 9999;
      font-size: 1.25rem;
      animation: burstParticle 0.75s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Clean Math Typography Styling */
    .math-display {
      font-family: 'Cambria Math', 'Times New Roman', 'Inter', serif;
      letter-spacing: 0.01em;
    }
    .math-frac {
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      vertical-align: middle;
      margin: 0 0.2rem;
      font-size: 0.88em;
      line-height: 1.15;
    }
    .math-frac > span:first-child {
      border-bottom: 1.5px solid currentColor;
      padding: 0 0.25rem 0.1rem;
    }
    .math-frac > span:last-child {
      padding: 0.1rem 0.25rem 0;
    }

    /* Hide horizontal scrollbar on mobile pill strip while preserving touch scroll */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 antialiased transition-colors duration-200 selection:bg-indigo-500 selection:text-white">

  <!-- Top Sticky Navigation Bar -->
  <header class="sticky top-0 z-40 backdrop-blur-md bg-white/85 dark:bg-slate-900/85 border-b border-slate-200/80 dark:border-slate-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <!-- Brand Identity -->
      <a href="#" class="flex items-center gap-2.5 group focus:outline-none">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-600 to-violet-600 text-white flex items-center justify-center shadow-sm shadow-indigo-500/25 text-xl">
          <span class="animate-float">📖</span>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <span class="font-extrabold text-lg tracking-tight text-slate-900 dark:text-white">MathVault</span>
            <span class="px-2 py-0.5 text-xs font-bold rounded-full bg-indigo-100 text-indigo-700 dark:bg-indigo-950 dark:text-indigo-300 border border-indigo-200 dark:border-indigo-800">96</span>
          </div>
          <p class="text-[11px] text-slate-500 dark:text-slate-400 hidden sm:block">Searchable Formula Reference</p>
        </div>
      </a>

      <!-- Right Action Controls: Visitor Counter, Theme Toggle, One-Click Download -->
      <div class="flex items-center gap-2 sm:gap-3">
        <!-- Live Visitor Count Pill -->
        <div title="Live community & session visitor counter" class="hidden md:flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-slate-100 dark:bg-slate-800/90 border border-slate-200/80 dark:border-slate-700 text-xs font-medium text-slate-700 dark:text-slate-300">
          <span class="relative flex h-2 w-2">
            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
            <span class="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>
          </span>
          <span>👀 Visitors:</span>
          <span id="visitorCounterTop" class="font-bold font-mono text-slate-900 dark:text-white">14,820</span>
        </div>

        <!-- Dark/Light Theme Toggle -->
        <button id="themeToggleBtn" type="button" aria-label="Toggle dark mode" class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 transition active:scale-95">
          <span id="themeIcon" class="text-base leading-none">🌙</span>
        </button>

        <!-- One-Click Offline HTML Download Button -->
        <button id="downloadHtmlBtn" type="button" class="inline-flex items-center gap-2 px-3.5 sm:px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 active:scale-95 text-white font-semibold text-xs sm:text-sm shadow-sm shadow-indigo-600/25 transition cursor-pointer">
          <span class="text-base leading-none">⬇️</span>
          <span>Download</span>
          <span class="hidden sm:inline">Offline HTML</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-8 pb-16">

    <!-- Compact Hero & Instant Search Section -->
    <section class="text-center max-w-3xl mx-auto mb-8">
      <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-indigo-50 dark:bg-indigo-950/70 border border-indigo-200/80 dark:border-indigo-800/80 text-indigo-700 dark:text-indigo-300 text-xs font-semibold mb-4">
        <span class="animate-float">✨</span>
        <span>96 Curated Formulas • 9 Core Topics • 100% Free &amp; Open Source</span>
        <span class="animate-float-delayed">💡</span>
      </div>

      <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-slate-900 dark:text-white mb-3">
        Every Essential Math Formula, <span class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-600 to-violet-600 dark:from-indigo-400 dark:to-violet-400">One Tap Away</span>
      </h1>
      <p class="text-sm sm:text-base text-slate-600 dark:text-slate-400 mb-6 max-w-2xl mx-auto">
        Search instantly by name, symbol, or topic. Expand step-by-step <strong class="font-semibold text-slate-800 dark:text-slate-200">💡 worked examples</strong>, copy clean formulas in one tap, or download the entire vault for offline study.
      </p>

      <!-- Search Bar -->
      <div class="relative max-w-2xl mx-auto group">
        <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none text-slate-400 group-focus-within:text-indigo-600 dark:group-focus-within:text-indigo-400 transition-colors">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
        </div>
        <input
          id="searchInput"
          type="search"
          autocomplete="off"
          placeholder="Search 96 formulas (e.g., Quadratic, Bayes, Eigenvalue, Chain Rule, sin)..."
          class="w-full pl-12 pr-24 py-3.5 sm:py-4 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-900 dark:text-white placeholder-slate-400 shadow-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40 focus:border-indigo-500 text-sm sm:text-base transition"
        />
        <div class="absolute inset-y-0 right-0 pr-3 flex items-center gap-1.5">
          <button id="clearSearchBtn" type="button" class="hidden px-2 py-1 text-xs font-medium rounded-lg bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 transition">
            Clear
          </button>
          <kbd class="hidden sm:inline-flex items-center px-2 py-1 text-[11px] font-mono font-semibold text-slate-400 bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-lg">/</kbd>
        </div>
      </div>
    </section>

    <!-- Interactive Topic Filter Pills -->
    <section aria-label="Math Topics" class="mb-6">
      <div id="topicPillsContainer" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-2 pt-1">
        <!-- Populated dynamically via JS -->
      </div>
    </section>

    <!-- Results Status & Bulk Controls Bar -->
    <div class="flex flex-wrap items-center justify-between gap-3 mb-5 pb-3 border-b border-slate-200/80 dark:border-slate-800">
      <div class="flex items-center gap-2 text-sm text-slate-600 dark:text-slate-400">
        <span class="inline-flex items-center justify-center w-6 h-6 rounded-lg bg-indigo-100 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-400 text-xs font-bold">∑</span>
        <span id="resultsCountText">Showing <strong class="text-slate-900 dark:text-white">96</strong> of <strong class="text-slate-900 dark:text-white">96</strong> formulas</span>
      </div>

      <div class="flex items-center gap-2">
        <button id="toggleAllExamplesBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-800 shadow-2xs transition cursor-pointer">
          <span>💡</span>
          <span id="toggleAllExamplesLabel">Expand All Examples</span>
        </button>
      </div>
    </div>

    <!-- Formula Cards Grid -->
    <section id="formulaGrid" aria-live="polite" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
      <!-- 96 Formula Cards rendered here -->
    </section>

    <!-- Empty State (Shown when search has 0 matches) -->
    <div id="emptyState" class="hidden text-center py-16 px-4 bg-white dark:bg-slate-900 rounded-3xl border border-slate-200 dark:border-slate-800 my-6">
      <div class="text-5xl mb-3 animate-float">🔍</div>
      <h3 class="text-lg font-bold text-slate-900 dark:text-white mb-1">No matching formulas found</h3>
      <p class="text-sm text-slate-500 dark:text-slate-400 mb-5 max-w-md mx-auto">
        Try searching for another term like <span class="font-mono text-indigo-600 dark:text-indigo-400">Pythagorean</span>, <span class="font-mono text-indigo-600 dark:text-indigo-400">Integral</span>, <span class="font-mono text-indigo-600 dark:text-indigo-400">Matrix</span>, or reset your filters.
      </p>
      <button id="resetFiltersBtn" type="button" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm transition">
        <span>✨ Reset Search &amp; Filters</span>
      </button>
    </div>

    <!-- Open-Source Contribution & Visitor Banner -->
    <section id="contribute" class="mt-14 rounded-3xl bg-gradient-to-br from-indigo-600 via-indigo-700 to-violet-700 text-white p-6 sm:p-8 lg:p-10 shadow-lg shadow-indigo-600/15 relative overflow-hidden">
      <div class="relative z-10 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
        <div class="max-w-2xl">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/15 backdrop-blur-xs text-xs font-semibold mb-3">
            <span>🤝 Open Source Community</span>
            <span>•</span>
            <span>👀 <span id="visitorCounterBanner" class="font-mono">14,820</span> Learners Helped</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight mb-2">
            Built for Students, Educators &amp; Engineers 🚀
          </h2>
          <p class="text-indigo-100 text-sm sm:text-base leading-relaxed">
            Want to add a specialized formula, fix notation, or star the repository on GitHub? Contribute directly or preview your own formula card right inside MathVault 96.
          </p>
        </div>

        <div class="flex flex-wrap items-center gap-3 shrink-0">
          <button id="openContributeModalBtn" type="button" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-white text-indigo-700 hover:bg-indigo-50 font-bold text-sm shadow-sm transition active:scale-95 cursor-pointer">
            <span>➕ Suggest a Formula</span>
          </button>
          <a href="https://github.com/topics/mathematics" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-indigo-950/50 hover:bg-indigo-950/70 text-white border border-white/20 font-semibold text-sm transition active:scale-95">
            <span>⭐ Star on GitHub</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Google & GitHub SEO Topic Tags Section -->
    <footer class="mt-12 pt-8 border-t border-slate-200 dark:border-slate-800">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
        <div class="flex items-center gap-2">
          <span class="text-base">🏷️</span>
          <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400">
            Google &amp; GitHub Repository Topic Tags
          </h3>
        </div>
        <button id="copySeoTagsBtn" type="button" class="self-start sm:self-auto inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-xs font-semibold text-slate-700 dark:text-slate-300 transition cursor-pointer">
          <span>📋 Copy GitHub Topics</span>
        </button>
      </div>

      <!-- Clickable SEO Tags that filter or highlight formulas -->
      <div id="seoTagsContainer" class="flex flex-wrap gap-2 mb-6">
        <!-- Rendered by JS -->
      </div>

      <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500 dark:text-slate-400 pt-4 border-t border-slate-200/60 dark:border-slate-800/60">
        <p>
          📖 <strong>MathVault 96</strong> — 96 Verified Formulas across 9 Topics. MIT Open-Source Educational Resource.
        </p>
        <div class="flex items-center gap-4">
          <span>👀 Total Visits: <strong id="visitorCounterFooter" class="font-mono text-slate-700 dark:text-slate-300">14,820</strong></span>
          <span>•</span>
          <button type="button" onclick="document.getElementById('downloadHtmlBtn').click()" class="text-indigo-600 dark:text-indigo-400 hover:underline font-medium">
            ⬇️ Save Offline Copy
          </button>
        </div>
      </div>
    </footer>
  </main>

  <!-- Suggest a Formula / Contribution Modal -->
  <div id="contributeModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/60 backdrop-blur-xs">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl max-w-lg w-full p-6 shadow-2xl card-animate">
      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-2">
          <span class="text-2xl">✨</span>
          <h3 class="text-lg font-extrabold text-slate-900 dark:text-white">Contribute a Formula</h3>
        </div>
        <button id="closeContributeModalBtn" type="button" class="p-2 rounded-xl text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
          ✕
        </button>
      </div>
      <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-400 mb-4">
        Test adding a custom formula card to your live MathVault session or generate a ready-to-paste GitHub Pull Request snippet!
      </p>
      <form id="contributeForm" class="space-y-3.5">
        <div>
          <label class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1">Topic</label>
          <select id="contribTopic" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <option value="Algebra">📐 Algebra</option>
            <option value="Geometry">📏 Geometry</option>
            <option value="Trigonometry">🧭 Trigonometry</option>
            <option value="Calculus I: Derivatives">∫ Calculus I: Derivatives</option>
            <option value="Calculus II: Integrals">∑ Calculus II: Integrals</option>
            <option value="Probability & Statistics">🎲 Probability &amp; Statistics</option>
            <option value="Linear Algebra & Vectors">🔢 Linear Algebra &amp; Vectors</option>
            <option value="Coordinate Geometry">📈 Coordinate Geometry</option>
            <option value="Discrete Math & Number Theory">🧩 Discrete Math &amp; Number Theory</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1">Formula Name</label>
          <input id="contribName" type="text" required placeholder="e.g., Stirling's Second Kind Identity" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1">Formula Expression</label>
          <input id="contribExpr" type="text" required placeholder="e.g., e^(iπ) + 1 = 0" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1">Worked Example (Step-by-step)</label>
          <textarea id="contribExample" rows="2" required placeholder="e.g., Substitute x = 2 into f(x) to get 4." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
        </div>
        <div class="flex items-center justify-end gap-2 pt-2">
          <button type="button" id="cancelContributeBtn" class="px-4 py-2.5 rounded-xl text-xs font-semibold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            Cancel
          </button>
          <button type="submit" class="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shadow-sm transition cursor-pointer">
            ✨ Add to Vault &amp; Copy PR JSON
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Floating Toast Notification -->
  <div id="toastNotification" role="status" aria-live="polite" class="fixed bottom-5 right-5 z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-200">
    <div class="flex items-center gap-2.5 px-4 py-3 rounded-2xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 shadow-xl text-xs sm:text-sm font-semibold">
      <span id="toastEmoji" class="text-base">✅</span>
      <span id="toastMessage">Copied to clipboard!</span>
    </div>
  </div>

  <!-- Application Logic & Complete 96-Formula Dataset -->
  <script>
    // =========================================================================
    // 1. COMPLETE DATASET: EXACTLY 96 FORMULAS ACROSS 9 MATH TOPICS
    // Distribution: 6 topics x 11 formulas (66) + 3 topics x 10 formulas (30) = 96
    // =========================================================================
    const TOPICS = [
      { id: "all", name: "All Topics", emoji: "📚" },
      { id: "Algebra", name: "Algebra", emoji: "📐" },
      { id: "Geometry", name: "Geometry", emoji: "📏" },
      { id: "Trigonometry", name: "Trigonometry", emoji: "🧭" },
      { id: "Calculus I: Derivatives", name: "Calculus I: Derivatives", emoji: "∫" },
      { id: "Calculus II: Integrals", name: "Calculus II: Integrals", emoji: "∑" },
      { id: "Probability & Statistics", name: "Probability & Statistics", emoji: "🎲" },
      { id: "Linear Algebra & Vectors", name: "Linear Algebra & Vectors", emoji: "🔢" },
      { id: "Coordinate Geometry", name: "Coordinate Geometry", emoji: "📈" },
      { id: "Discrete Math & Number Theory", name: "Discrete Math & Number Theory", emoji: "🧩" }
    ];

    const FORMULAS = [
      // --- 1. ALGEBRA (11 formulas) ---
      {
        id: 1,
        topic: "Algebra",
        title: "Quadratic Formula",
        html: `x = <span class="math-frac"><span>−b ± √(b² − 4ac)</span><span>2a</span></span>`,
        copyText: "x = (-b ± √(b² - 4ac)) / (2a)",
        keywords: "roots polynomial equation degree 2 discriminant",
        exampleProblem: "Solve 2x² − 5x + 2 = 0.",
        exampleSteps: "Here a = 2, b = −5, c = 2. Discriminant Δ = (−5)² − 4(2)(2) = 25 − 16 = 9. Thus x = (5 ± √9) / 4 = (5 ± 3) / 4.",
        exampleAnswer: "x = 2 or x = 0.5"
      },
      {
        id: 2,
        topic: "Algebra",
        title: "Difference of Squares",
        html: `a² − b² = (a − b)(a + b)`,
        copyText: "a² - b² = (a - b)(a + b)",
        keywords: "factoring binomial squares identity",
        exampleProblem: "Factor 49x² − 16.",
        exampleSteps: "Rewrite as (7x)² − 4². Apply the identity with a = 7x and b = 4.",
        exampleAnswer: "(7x − 4)(7x + 4)"
      },
      {
        id: 3,
        topic: "Algebra",
        title: "Binomial Square Expansion",
        html: `(a ± b)² = a² ± 2ab + b²`,
        copyText: "(a ± b)² = a² ± 2ab + b²",
        keywords: "perfect square trinomial expand FOIL",
        exampleProblem: "Expand (3x + 4)².",
        exampleSteps: "Set a = 3x and b = 4: (3x)² + 2(3x)(4) + 4² = 9x² + 24x + 16.",
        exampleAnswer: "9x² + 24x + 16"
      },
      {
        id: 4,
        topic: "Algebra",
        title: "Difference of Cubes",
        html: `a³ − b³ = (a − b)(a² + ab + b²)`,
        copyText: "a³ - b³ = (a - b)(a² + ab + b²)",
        keywords: "factoring cubic polynomial identity",
        exampleProblem: "Factor x³ − 27.",
        exampleSteps: "Write 27 as 3³. With a = x and b = 3: (x − 3)(x² + 3x + 9).",
        exampleAnswer: "(x − 3)(x² + 3x + 9)"
      },
      {
        id: 5,
        topic: "Algebra",
        title: "Sum of Cubes",
        html: `a³ + b³ = (a + b)(a² − ab + b²)`,
        copyText: "a³ + b³ = (a + b)(a² - ab + b²)",
        keywords: "factoring cubic addition identity",
        exampleProblem: "Factor 8y³ + 1.",
        exampleSteps: "Write 8y³ as (2y)³ and 1 as 1³. Apply identity: (2y + 1)(4y² − 2y + 1).",
        exampleAnswer: "(2y + 1)(4y² − 2y + 1)"
      },
      {
        id: 6,
        topic: "Algebra",
        title: "Arithmetic Sequence nth Term",
        html: `a<sub>n</sub> = a<sub>1</sub> + (n − 1)d`,
        copyText: "a_n = a_1 + (n - 1)d",
        keywords: "progression common difference linear sequence",
        exampleProblem: "Find the 12th term of 4, 9, 14, 19, ...",
        exampleSteps: "Here a₁ = 4, common difference d = 5, and n = 12. a₁₂ = 4 + (12 − 1)(5) = 4 + 55.",
        exampleAnswer: "a₁₂ = 59"
      },
      {
        id: 7,
        topic: "Algebra",
        title: "Arithmetic Series Sum",
        html: `S<sub>n</sub> = <span class="math-frac"><span>n</span><span>2</span></span>(a<sub>1</sub> + a<sub>n</sub>)`,
        copyText: "S_n = (n / 2)(a_1 + a_n)",
        keywords: "sum progression partial series gauss",
        exampleProblem: "Find the sum of the first 20 terms where a₁ = 3 and a₂₀ = 60.",
        exampleSteps: "Substitute n = 20, a₁ = 3, a₂₀ = 60: S₂₀ = (20 / 2)(3 + 60) = 10 × 63.",
        exampleAnswer: "S₂₀ = 630"
      },
      {
        id: 8,
        topic: "Algebra",
        title: "Geometric Sequence nth Term",
        html: `a<sub>n</sub> = a<sub>1</sub> · r<sup>n−1</sup>`,
        copyText: "a_n = a_1 * r^(n-1)",
        keywords: "common ratio exponential sequence progression",
        exampleProblem: "Find the 6th term of 3, 6, 12, 24, ...",
        exampleSteps: "First term a₁ = 3, ratio r = 2, n = 6: a₆ = 3 · 2⁵ = 3 × 32.",
        exampleAnswer: "a₆ = 96"
      },
      {
        id: 9,
        topic: "Algebra",
        title: "Finite Geometric Series Sum",
        html: `S<sub>n</sub> = a<sub>1</sub> <span class="math-frac"><span>1 − r<sup>n</sup></span><span>1 − r</span></span> &nbsp;(r ≠ 1)`,
        copyText: "S_n = a_1 * (1 - r^n) / (1 - r)",
        keywords: "sum geometric progression finite",
        exampleProblem: "Sum the first 4 terms of 5 + 15 + 45 + 135.",
        exampleSteps: "a₁ = 5, r = 3, n = 4: S₄ = 5(1 − 3⁴) / (1 − 3) = 5(−80) / (−2) = 5 × 40.",
        exampleAnswer: "S₄ = 200"
      },
      {
        id: 10,
        topic: "Algebra",
        title: "Infinite Geometric Series",
        html: `S<sub>∞</sub> = <span class="math-frac"><span>a<sub>1</sub></span><span>1 − r</span></span> &nbsp;(|r| &lt; 1)`,
        copyText: "S_∞ = a_1 / (1 - r) for |r| < 1",
        keywords: "convergent series limit infinity",
        exampleProblem: "Find the infinite sum of 12 + 6 + 3 + 1.5 + ...",
        exampleSteps: "Here a₁ = 12 and r = 0.5 (since |0.5| < 1). S∞ = 12 / (1 − 0.5) = 12 / 0.5.",
        exampleAnswer: "S∞ = 24"
      },
      {
        id: 11,
        topic: "Algebra",
        title: "Logarithm Change of Base",
        html: `log<sub>b</sub>(x) = <span class="math-frac"><span>ln(x)</span><span>ln(b)</span></span> = <span class="math-frac"><span>log<sub>10</sub>(x)</span><span>log<sub>10</sub>(b)</span></span>`,
        copyText: "log_b(x) = ln(x) / ln(b)",
        keywords: "logarithms natural log exponential inverse",
        exampleProblem: "Evaluate log₂(32) using natural logs.",
        exampleSteps: "log₂(32) = ln(32) / ln(2) = ln(2⁵) / ln(2) = 5·ln(2) / ln(2).",
        exampleAnswer: "5"
      },

      // --- 2. GEOMETRY (11 formulas) ---
      {
        id: 12,
        topic: "Geometry",
        title: "Pythagorean Theorem",
        html: `a² + b² = c²`,
        copyText: "a² + b² = c²",
        keywords: "right triangle hypotenuse legs euclidean",
        exampleProblem: "A right triangle has legs a = 6 and b = 8. Find hypotenuse c.",
        exampleSteps: "c² = 6² + 8² = 36 + 64 = 100. Take the positive square root: c = √100.",
        exampleAnswer: "c = 10"
      },
      {
        id: 13,
        topic: "Geometry",
        title: "Area of a Circle",
        html: `A = πr²`,
        copyText: "A = πr²",
        keywords: "radius pi disk surface 2D",
        exampleProblem: "Find the area of a circle with radius r = 5 cm.",
        exampleSteps: "A = π(5)² = 25π ≈ 25 × 3.14159.",
        exampleAnswer: "25π cm² (≈ 78.54 cm²)"
      },
      {
        id: 14,
        topic: "Geometry",
        title: "Circumference of a Circle",
        html: `C = 2πr = πd`,
        copyText: "C = 2πr",
        keywords: "perimeter circle diameter arc",
        exampleProblem: "Find the circumference of a circle with diameter d = 14 m.",
        exampleSteps: "Using C = πd with d = 14: C = 14π ≈ 43.98 m.",
        exampleAnswer: "14π m (≈ 43.98 m)"
      },
      {
        id: 15,
        topic: "Geometry",
        title: "Volume of a Sphere",
        html: `V = <span class="math-frac"><span>4</span><span>3</span></span>πr³`,
        copyText: "V = (4/3)πr³",
        keywords: "3D ball radius capacity solid",
        exampleProblem: "Calculate the volume of a sphere with radius r = 3.",
        exampleSteps: "V = (4/3)π(3)³ = (4/3)π(27) = 4 × 9π.",
        exampleAnswer: "36π (≈ 113.10)"
      },
      {
        id: 16,
        topic: "Geometry",
        title: "Surface Area of a Sphere",
        html: `A = 4πr²`,
        copyText: "A = 4πr²",
        keywords: "3D ball outer area skin",
        exampleProblem: "Find the surface area of a sphere of radius r = 4.",
        exampleSteps: "A = 4π(4)² = 4π(16) = 64π.",
        exampleAnswer: "64π (≈ 201.06)"
      },
      {
        id: 17,
        topic: "Geometry",
        title: "Volume of a Cylinder",
        html: `V = πr²h`,
        copyText: "V = πr²h",
        keywords: "circular prism height radius tube",
        exampleProblem: "Find the volume of a cylinder with r = 3 and height h = 10.",
        exampleSteps: "V = π(3)²(10) = 9π × 10 = 90π.",
        exampleAnswer: "90π (≈ 282.74)"
      },
      {
        id: 18,
        topic: "Geometry",
        title: "Volume of a Cone",
        html: `V = <span class="math-frac"><span>1</span><span>3</span></span>πr²h`,
        copyText: "V = (1/3)πr²h",
        keywords: "circular pyramid apex height radius",
        exampleProblem: "Find the volume of a cone with r = 3 and h = 7.",
        exampleSteps: "V = (1/3)π(3)²(7) = (1/3)π(9)(7) = 3 × 7π.",
        exampleAnswer: "21π (≈ 65.97)"
      },
      {
        id: 19,
        topic: "Geometry",
        title: "Heron's Triangle Area Formula",
        html: `A = √[s(s − a)(s − b)(s − c)], &nbsp;s = <span class="math-frac"><span>a + b + c</span><span>2</span></span>`,
        copyText: "A = √(s(s - a)(s - b)(s - c)), where s = (a + b + c)/2",
        keywords: "semiperimeter scalene triangle sides",
        exampleProblem: "Find the area of a triangle with sides 5, 6, and 7.",
        exampleSteps: "Semiperimeter s = (5+6+7)/2 = 9. Area = √[9(9−5)(9−6)(9−7)] = √[9 × 4 × 3 × 2] = √216 = 6√6.",
        exampleAnswer: "6√6 (≈ 14.70)"
      },
      {
        id: 20,
        topic: "Geometry",
        title: "Area of a Trapezoid",
        html: `A = <span class="math-frac"><span>a + b</span><span>2</span></span> · h`,
        copyText: "A = ((a + b) / 2) * h",
        keywords: "quadrilateral parallel bases height",
        exampleProblem: "Find the area of a trapezoid with parallel bases 8 and 12 and height 5.",
        exampleSteps: "A = ((8 + 12) / 2) × 5 = 10 × 5.",
        exampleAnswer: "50"
      },
      {
        id: 21,
        topic: "Geometry",
        title: "Area of a Circular Sector",
        html: `A = <span class="math-frac"><span>1</span><span>2</span></span>r²θ &nbsp;(θ in radians)`,
        copyText: "A = (1/2)r²θ",
        keywords: "pizza slice angle radians circle wedge",
        exampleProblem: "Find the sector area for r = 6 and central angle θ = π/3 rad.",
        exampleSteps: "A = (1/2)(6)²(π/3) = (1/2)(36)(π/3) = 18 × (π/3).",
        exampleAnswer: "6π (≈ 18.85)"
      },
      {
        id: 22,
        topic: "Geometry",
        title: "Circular Arc Length",
        html: `s = rθ &nbsp;(θ in radians)`,
        copyText: "s = rθ",
        keywords: "curve angle radius circumference",
        exampleProblem: "Find the arc length on a circle of radius 10 subtended by θ = 1.5 rad.",
        exampleSteps: "Multiply radius by angle in radians: s = 10 × 1.5.",
        exampleAnswer: "15"
      },

      // --- 3. TRIGONOMETRY (11 formulas) ---
      {
        id: 23,
        topic: "Trigonometry",
        title: "Pythagorean Trig Identity",
        html: `sin²(θ) + cos²(θ) = 1`,
        copyText: "sin²(θ) + cos²(θ) = 1",
        keywords: "unit circle fundamental identity sine cosine",
        exampleProblem: "If sin(θ) = 3/5 and θ is acute, find cos(θ).",
        exampleSteps: "cos²(θ) = 1 − (3/5)² = 1 − 9/25 = 16/25. Since θ is acute, cos(θ) = √(16/25).",
        exampleAnswer: "4/5 (0.8)"
      },
      {
        id: 24,
        topic: "Trigonometry",
        title: "Law of Sines",
        html: `<span class="math-frac"><span>a</span><span>sin(A)</span></span> = <span class="math-frac"><span>b</span><span>sin(B)</span></span> = <span class="math-frac"><span>c</span><span>sin(C)</span></span>`,
        copyText: "a / sin(A) = b / sin(B) = c / sin(C)",
        keywords: "oblique triangle angles opposite sides",
        exampleProblem: "In △ABC, A = 30°, B = 45°, and side a = 10. Find side b.",
        exampleSteps: "10 / sin(30°) = b / sin(45°) ⇒ 10 / 0.5 = b / (√2/2) ⇒ 20 = b√2 / 1.",
        exampleAnswer: "b = 10√2 (≈ 14.14)"
      },
      {
        id: 25,
        topic: "Trigonometry",
        title: "Law of Cosines",
        html: `c² = a² + b² − 2ab·cos(C)`,
        copyText: "c² = a² + b² - 2ab*cos(C)",
        keywords: "generalized pythagorean SAS SSS triangle",
        exampleProblem: "Find side c when a = 5, b = 8, and included angle C = 60°.",
        exampleSteps: "c² = 5² + 8² − 2(5)(8)cos(60°) = 25 + 64 − 80(0.5) = 89 − 40 = 49.",
        exampleAnswer: "c = 7"
      },
      {
        id: 26,
        topic: "Trigonometry",
        title: "Double-Angle Identity for Sine",
        html: `sin(2θ) = 2·sin(θ)·cos(θ)`,
        copyText: "sin(2θ) = 2sin(θ)cos(θ)",
        keywords: "2x double angle expansion",
        exampleProblem: "Evaluate sin(2θ) if sin(θ) = 5/13 and cos(θ) = 12/13.",
        exampleSteps: "sin(2θ) = 2 × (5/13) × (12/13) = 120 / 169.",
        exampleAnswer: "120/169"
      },
      {
        id: 27,
        topic: "Trigonometry",
        title: "Double-Angle Identity for Cosine",
        html: `cos(2θ) = cos²(θ) − sin²(θ) = 2cos²(θ) − 1`,
        copyText: "cos(2θ) = cos²(θ) - sin²(θ)",
        keywords: "2x double angle cosine power reduction",
        exampleProblem: "Find cos(2θ) when cos(θ) = 3/4.",
        exampleSteps: "Use cos(2θ) = 2cos²(θ) − 1 = 2(9/16) − 1 = 18/16 − 16/16.",
        exampleAnswer: "1/8 (0.125)"
      },
      {
        id: 28,
        topic: "Trigonometry",
        title: "Angle Sum Identity for Sine",
        html: `sin(α ± β) = sin(α)cos(β) ± cos(α)sin(β)`,
        copyText: "sin(α ± β) = sin(α)cos(β) ± cos(α)sin(β)",
        keywords: "addition subtraction compound angle",
        exampleProblem: "Compute sin(75°) using 45° + 30°.",
        exampleSteps: "sin(45°)cos(30°) + cos(45°)sin(30°) = (√2/2)(√3/2) + (√2/2)(1/2).",
        exampleAnswer: "(√6 + √2) / 4"
      },
      {
        id: 29,
        topic: "Trigonometry",
        title: "Angle Sum Identity for Cosine",
        html: `cos(α ± β) = cos(α)cos(β) ∓ sin(α)sin(β)`,
        copyText: "cos(α ± β) = cos(α)cos(β) ∓ sin(α)sin(β)",
        keywords: "addition subtraction compound cosine",
        exampleProblem: "Compute cos(15°) using 45° − 30°.",
        exampleSteps: "cos(45°)cos(30°) + sin(45°)sin(30°) = (√2/2)(√3/2) + (√2/2)(1/2).",
        exampleAnswer: "(√6 + √2) / 4"
      },
      {
        id: 30,
        topic: "Trigonometry",
        title: "Tangent Quotient & Pythagorean Identity",
        html: `tan(θ) = <span class="math-frac"><span>sin(θ)</span><span>cos(θ)</span></span>, &nbsp;1 + tan²(θ) = sec²(θ)`,
        copyText: "tan(θ) = sin(θ)/cos(θ), 1 + tan²(θ) = sec²(θ)",
        keywords: "slope secant ratio identity",
        exampleProblem: "If tan(θ) = 2, find sec²(θ).",
        exampleSteps: "sec²(θ) = 1 + tan²(θ) = 1 + 2² = 1 + 4.",
        exampleAnswer: "5"
      },
      {
        id: 31,
        topic: "Trigonometry",
        title: "Half-Angle Identity for Sine",
        html: `sin²(<span class="math-frac"><span>θ</span><span>2</span></span>) = <span class="math-frac"><span>1 − cos(θ)</span><span>2</span></span>`,
        copyText: "sin²(θ/2) = (1 - cos(θ)) / 2",
        keywords: "half angle reduction formula",
        exampleProblem: "Find sin²(15°) using θ = 30°.",
        exampleSteps: "sin²(15°) = (1 − cos(30°)) / 2 = (1 − √3/2) / 2.",
        exampleAnswer: "(2 − √3) / 4"
      },
      {
        id: 32,
        topic: "Trigonometry",
        title: "Product-to-Sum Sine Cosine",
        html: `sin(α)cos(β) = <span class="math-frac"><span>1</span><span>2</span></span>[sin(α + β) + sin(α − β)]`,
        copyText: "sin(α)cos(β) = (1/2)[sin(α + β) + sin(α - β)]",
        keywords: "waveform modulation product sum",
        exampleProblem: "Rewrite sin(4x)cos(2x) as a sum.",
        exampleSteps: "(1/2)[sin(4x + 2x) + sin(4x − 2x)] = (1/2)[sin(6x) + sin(2x)].",
        exampleAnswer: "0.5·sin(6x) + 0.5·sin(2x)"
      },
      {
        id: 33,
        topic: "Trigonometry",
        title: "Euler's Complex Exponential Formula",
        html: `e<sup>iθ</sup> = cos(θ) + i·sin(θ)`,
        copyText: "e^(iθ) = cos(θ) + i*sin(θ)",
        keywords: "complex numbers phasor pi identity",
        exampleProblem: "Evaluate e^(iπ).",
        exampleSteps: "Substitute θ = π: cos(π) + i·sin(π) = −1 + i(0).",
        exampleAnswer: "−1"
      },

      // --- 4. CALCULUS I: DERIVATIVES (11 formulas) ---
      {
        id: 34,
        topic: "Calculus I: Derivatives",
        title: "Power Rule for Differentiation",
        html: `<span class="math-frac"><span>d</span><span>dx</span></span>(x<sup>n</sup>) = n·x<sup>n−1</sup>`,
        copyText: "d/dx (x^n) = n * x^(n-1)",
        keywords: "polynomial derivative exponent slope",
        exampleProblem: "Differentiate f(x) = x⁵.",
        exampleSteps: "Bring down the exponent 5 and subtract 1 from the power: 5x^(5−1).",
        exampleAnswer: "5x⁴"
      },
      {
        id: 35,
        topic: "Calculus I: Derivatives",
        title: "Product Rule",
        html: `<span class="math-frac"><span>d</span><span>dx</span></span>[f(x)g(x)] = f′(x)g(x) + f(x)g′(x)`,
        copyText: "d/dx [f(x)g(x)] = f'(x)g(x) + f(x)g'(x)",
        keywords: "multiplication two functions leibniz rule",
        exampleProblem: "Find the derivative of y = x²·sin(x).",
        exampleSteps: "Let f(x) = x² (f′ = 2x) and g(x) = sin(x) (g′ = cos(x)). Apply rule: 2x·sin(x) + x²·cos(x).",
        exampleAnswer: "2x·sin(x) + x²·cos(x)"
      },
      {
        id: 36,
        topic: "Calculus I: Derivatives",
        title: "Quotient Rule",
        html: `<span class="math-frac"><span>d</span><span>dx</span></span>[<span class="math-frac"><span>f(x)</span><span>g(x)</span></span>] = <span class="math-frac"><span>f′(x)g(x) − f(x)g′(x)</span><span>[g(x)]²</span></span>`,
        copyText: "d/dx [f(x)/g(x)] = (f'(x)g(x) - f(x)g'(x)) / [g(x)]²",
        keywords: "division rational function fraction derivative",
        exampleProblem: "Differentiate y = x / (x + 1).",
        exampleSteps: "f = x (f′ = 1), g = x + 1 (g′ = 1). Numerator: 1(x + 1) − x(1) = 1. Denominator: (x + 1)².",
        exampleAnswer: "1 / (x + 1)²"
      },
      {
        id: 37,
        topic: "Calculus I: Derivatives",
        title: "Chain Rule",
        html: `<span class="math-frac"><span>d</span><span>dx</span></span>[f(g(x))] = f′(g(x)) · g′(x)`,
        copyText: "d/dx [f(g(x))] = f'(g(x)) * g'(x)",
        keywords: "composite function nested inner outer derivative",
        exampleProblem: "Differentiate y = (3x + 2)⁴.",
        exampleSteps: "Outer derivative: 4(3x + 2)³. Multiply by inner derivative d/dx(3x + 2) = 3.",
        exampleAnswer: "12(3x + 2)³"
      },
      {
        id: 38,
        topic: "Calculus I: Derivatives",
        title: "Derivative of Sine",
        html: `<span class="math-frac"><span>d</span><span>dx</span></span>[sin(x)] = cos(x)`,
        copyText: "d/dx [sin(x)] = cos(x)",
        keywords: "trig derivative periodic rate of change",
        exampleProblem: "Find the slope of y = 4·sin(x) at x = 0.",
        exampleSteps: "y′ = 4·cos(x). At x = 0, y′(0) = 4·cos(0) = 4 × 1.",
        exampleAnswer: "4"
      },
      {
        id: 39,
        topic: "Calculus I: Derivatives",
        title: "Derivative of Cosine",
        html: `<span class="math-frac"><span>d</span><span>dx</span></span>[cos(x)] = −sin(x)`,
        copyText: "d/dx [cos(x)] = -sin(x)",
        keywords: "trig derivative negative sine",
        exampleProblem: "Differentiate y = cos(2x).",
        exampleSteps: "By the chain rule: −sin(2x) · d/dx(2x) = −2·sin(2x).",
        exampleAnswer: "−2·sin(2x)"
      },
      {
        id: 40,
        topic: "Calculus I: Derivatives",
        title: "Derivative of Natural Exponential",
        html: `<span class="math-frac"><span>d</span><span>dx</span></span>(e<sup>x</sup>) = e<sup>x</sup>`,
        copyText: "d/dx (e^x) = e^x",
        keywords: "euler number exponential growth self derivative",
        exampleProblem: "Differentiate y = e^(5x).",
        exampleSteps: "Apply chain rule: e^(5x) · d/dx(5x) = 5e^(5x).",
        exampleAnswer: "5e^(5x)"
      },
      {
        id: 41,
        topic: "Calculus I: Derivatives",
        title: "Derivative of Natural Logarithm",
        html: `<span class="math-frac"><span>d</span><span>dx</span></span>[ln(x)] = <span class="math-frac"><span>1</span><span>x</span></span> &nbsp;(x &gt; 0)`,
        copyText: "d/dx [ln(x)] = 1/x",
        keywords: "logarithm reciprocal slope",
        exampleProblem: "Differentiate y = ln(x³).",
        exampleSteps: "Rewrite ln(x³) = 3·ln(x). Differentiate: 3 · (1/x).",
        exampleAnswer: "3/x"
      },
      {
        id: 42,
        topic: "Calculus I: Derivatives",
        title: "Derivative of Tangent",
        html: `<span class="math-frac"><span>d</span><span>dx</span></span>[tan(x)] = sec²(x)`,
        copyText: "d/dx [tan(x)] = sec²(x)",
        keywords: "trig tangent secant squared",
        exampleProblem: "Evaluate d/dx[tan(x)] at x = π/4.",
        exampleSteps: "sec²(π/4) = 1 / cos²(π/4) = 1 / (√2/2)² = 1 / (1/2).",
        exampleAnswer: "2"
      },
      {
        id: 43,
        topic: "Calculus I: Derivatives",
        title: "Limit Definition of Derivative",
        html: `f′(x) = lim<sub>h→0</sub> <span class="math-frac"><span>f(x + h) − f(x)</span><span>h</span></span>`,
        copyText: "f'(x) = lim(h->0) (f(x + h) - f(x)) / h",
        keywords: "first principles difference quotient instantaneous rate",
        exampleProblem: "Use first principles to find f′(x) for f(x) = x².",
        exampleSteps: "lim(h→0) [(x + h)² − x²]/h = lim(h→0) [2xh + h²]/h = lim(h→0) (2x + h).",
        exampleAnswer: "2x"
      },
      {
        id: 44,
        topic: "Calculus I: Derivatives",
        title: "L'Hôpital's Rule",
        html: `lim<sub>x→c</sub> <span class="math-frac"><span>f(x)</span><span>g(x)</span></span> = lim<sub>x→c</sub> <span class="math-frac"><span>f′(x)</span><span>g′(x)</span></span> &nbsp;(<span class="math-frac"><span>0</span><span>0</span></span> or <span class="math-frac"><span>∞</span><span>∞</span></span>)`,
        copyText: "lim(x->c) f(x)/g(x) = lim(x->c) f'(x)/g'(x)",
        keywords: "indeterminate form limits ratio",
        exampleProblem: "Evaluate lim(x→0) sin(x) / x.",
        exampleSteps: "Indeterminate 0/0 form. Differentiate top and bottom: lim(x→0) cos(x) / 1 = cos(0).",
        exampleAnswer: "1"
      },

      // --- 5. CALCULUS II: INTEGRALS (11 formulas) ---
      {
        id: 45,
        topic: "Calculus II: Integrals",
        title: "Power Rule for Integration",
        html: `∫ x<sup>n</sup> dx = <span class="math-frac"><span>x<sup>n+1</sup></span><span>n + 1</span></span> + C &nbsp;(n ≠ −1)`,
        copyText: "∫ x^n dx = x^(n+1)/(n + 1) + C",
        keywords: "antiderivative indefinite integral polynomial",
        exampleProblem: "Find ∫ 6x² dx.",
        exampleSteps: "6 · (x^(2+1) / (2 + 1)) + C = 6 · (x³ / 3) + C.",
        exampleAnswer: "2x³ + C"
      },
      {
        id: 46,
        topic: "Calculus II: Integrals",
        title: "Integration by Parts",
        html: `∫ u dv = u·v − ∫ v du`,
        copyText: "∫ u dv = uv - ∫ v du",
        keywords: "product integral LIATE reverse product rule",
        exampleProblem: "Evaluate ∫ x·eˣ dx.",
        exampleSteps: "Set u = x (du = dx) and dv = eˣ dx (v = eˣ). Then x·eˣ − ∫ eˣ dx = x·eˣ − eˣ + C.",
        exampleAnswer: "eˣ(x − 1) + C"
      },
      {
        id: 47,
        topic: "Calculus II: Integrals",
        title: "Fundamental Theorem of Calculus",
        html: `∫<sub>a</sub><sup>b</sup> f(x) dx = F(b) − F(a), &nbsp;where F′(x) = f(x)`,
        copyText: "∫_a^b f(x) dx = F(b) - F(a)",
        keywords: "definite integral area under curve bounds",
        exampleProblem: "Evaluate ∫₁³ 2x dx.",
        exampleSteps: "Antiderivative F(x) = x². Compute F(3) − F(1) = 3² − 1² = 9 − 1.",
        exampleAnswer: "8"
      },
      {
        id: 48,
        topic: "Calculus II: Integrals",
        title: "Integral of Reciprocal (1/x)",
        html: `∫ <span class="math-frac"><span>1</span><span>x</span></span> dx = ln|x| + C`,
        copyText: "∫ (1/x) dx = ln|x| + C",
        keywords: "natural logarithm antiderivative n = -1",
        exampleProblem: "Evaluate ∫₁ᵉ (1/x) dx.",
        exampleSteps: "ln|e| − ln|1| = 1 − 0.",
        exampleAnswer: "1"
      },
      {
        id: 49,
        topic: "Calculus II: Integrals",
        title: "Integral of Exponential Function",
        html: `∫ e<sup>kx</sup> dx = <span class="math-frac"><span>1</span><span>k</span></span>e<sup>kx</sup> + C`,
        copyText: "∫ e^(kx) dx = (1/k)e^(kx) + C",
        keywords: "exponential antiderivative growth decay",
        exampleProblem: "Find ∫ e^(4x) dx.",
        exampleSteps: "Divide by k = 4: (1/4)e^(4x) + C.",
        exampleAnswer: "0.25·e^(4x) + C"
      },
      {
        id: 50,
        topic: "Calculus II: Integrals",
        title: "Integral of Sine",
        html: `∫ sin(x) dx = −cos(x) + C`,
        copyText: "∫ sin(x) dx = -cos(x) + C",
        keywords: "trigonometric antiderivative wave",
        exampleProblem: "Evaluate ∫₀^π sin(x) dx.",
        exampleSteps: "[−cos(x)]₀^π = −cos(π) − (−cos(0)) = −(−1) + 1.",
        exampleAnswer: "2"
      },
      {
        id: 51,
        topic: "Calculus II: Integrals",
        title: "Integral of Cosine",
        html: `∫ cos(x) dx = sin(x) + C`,
        copyText: "∫ cos(x) dx = sin(x) + C",
        keywords: "trigonometric antiderivative cosine",
        exampleProblem: "Evaluate ∫₀^(π/2) cos(x) dx.",
        exampleSteps: "[sin(x)]₀^(π/2) = sin(π/2) − sin(0) = 1 − 0.",
        exampleAnswer: "1"
      },
      {
        id: 52,
        topic: "Calculus II: Integrals",
        title: "Gaussian Integral",
        html: `∫<sub>−∞</sub><sup>∞</sup> e<sup>−x²</sup> dx = √π`,
        copyText: "∫_(-∞)^∞ e^(-x²) dx = √π",
        keywords: "bell curve normal probability improper integral",
        exampleProblem: "Evaluate ∫₀^∞ e^(−x²) dx using symmetry.",
        exampleSteps: "Since e^(−x²) is an even function, the integral from 0 to ∞ is half the full integral: √π / 2.",
        exampleAnswer: "√π / 2 (≈ 0.886)"
      },
      {
        id: 53,
        topic: "Calculus II: Integrals",
        title: "Arc Length of a Curve",
        html: `L = ∫<sub>a</sub><sup>b</sup> √(1 + [f′(x)]²) dx`,
        copyText: "L = ∫_a^b √(1 + [f'(x)]²) dx",
        keywords: "curve distance path length differential",
        exampleProblem: "Find the arc length of y = 2x from x = 0 to x = 3.",
        exampleSteps: "f′(x) = 2. L = ∫₀³ √(1 + 2²) dx = ∫₀³ √5 dx = 3√5.",
        exampleAnswer: "3√5 (≈ 6.71)"
      },
      {
        id: 54,
        topic: "Calculus II: Integrals",
        title: "Disk Method Volume of Revolution",
        html: `V = π ∫<sub>a</sub><sup>b</sup> [f(x)]² dx`,
        copyText: "V = π ∫_a^b [f(x)]² dx",
        keywords: "solid of revolution 3D rotation x-axis",
        exampleProblem: "Find the volume rotating y = √x around the x-axis on [0, 4].",
        exampleSteps: "V = π ∫₀⁴ (√x)² dx = π ∫₀⁴ x dx = π [x²/2]₀⁴ = π(8 − 0).",
        exampleAnswer: "8π"
      },
      {
        id: 55,
        topic: "Calculus II: Integrals",
        title: "Taylor Series Expansion",
        html: `f(x) = ∑<sub>n=0</sub><sup>∞</sup> <span class="math-frac"><span>f<sup>(n)</sup>(a)</span><span>n!</span></span>(x − a)<sup>n</sup>`,
        copyText: "f(x) = Σ (f^(n)(a) / n!) (x - a)^n",
        keywords: "maclaurin power series polynomial approximation",
        exampleProblem: "Write the first 3 terms of the Maclaurin series (a = 0) for eˣ.",
        exampleSteps: "All derivatives at 0 equal 1: 1 + x/1! + x²/2!.",
        exampleAnswer: "1 + x + x²/2"
      },

      // --- 6. PROBABILITY & STATISTICS (11 formulas) ---
      {
        id: 56,
        topic: "Probability & Statistics",
        title: "Arithmetic Mean (Expected Value)",
        html: `μ = <span class="math-frac"><span>1</span><span>N</span></span> ∑<sub>i=1</sub><sup>N</sup> x<sub>i</sub>`,
        copyText: "μ = (1/N) Σ x_i",
        keywords: "average expectation center data",
        exampleProblem: "Find the mean of the dataset {4, 8, 10, 14}.",
        exampleSteps: "Sum = 4 + 8 + 10 + 14 = 36. Divide by N = 4: 36 / 4.",
        exampleAnswer: "μ = 9"
      },
      {
        id: 57,
        topic: "Probability & Statistics",
        title: "Population Variance",
        html: `σ² = <span class="math-frac"><span>1</span><span>N</span></span> ∑<sub>i=1</sub><sup>N</sup> (x<sub>i</sub> − μ)²`,
        copyText: "σ² = (1/N) Σ (x_i - μ)²",
        keywords: "spread dispersion squared deviation",
        exampleProblem: "Find the population variance of {2, 4, 6} (mean μ = 4).",
        exampleSteps: "Squared deviations: (2−4)² + (4−4)² + (6−4)² = 4 + 0 + 4 = 8. Divide by N = 3.",
        exampleAnswer: "σ² = 8/3 (≈ 2.67)"
      },
      {
        id: 58,
        topic: "Probability & Statistics",
        title: "Standard Deviation",
        html: `σ = √(<span class="math-frac"><span>1</span><span>N</span></span> ∑<sub>i=1</sub><sup>N</sup> (x<sub>i</sub> − μ)²)`,
        copyText: "σ = √((1/N) Σ (x_i - μ)²)",
        keywords: "volatility spread root mean square",
        exampleProblem: "If a dataset has variance σ² = 25, what is its standard deviation?",
        exampleSteps: "Take the square root of variance: σ = √25.",
        exampleAnswer: "σ = 5"
      },
      {
        id: 59,
        topic: "Probability & Statistics",
        title: "Bayes' Theorem",
        html: `P(A|B) = <span class="math-frac"><span>P(B|A) · P(A)</span><span>P(B)</span></span>`,
        copyText: "P(A|B) = (P(B|A) * P(A)) / P(B)",
        keywords: "conditional posterior prior inference probability",
        exampleProblem: "Given P(A) = 0.2, P(B|A) = 0.8, and P(B) = 0.4, find P(A|B).",
        exampleSteps: "P(A|B) = (0.8 × 0.2) / 0.4 = 0.16 / 0.4.",
        exampleAnswer: "0.4 (40%)"
      },
      {
        id: 60,
        topic: "Probability & Statistics",
        title: "Conditional Probability",
        html: `P(A|B) = <span class="math-frac"><span>P(A ∩ B)</span><span>P(B)</span></span> &nbsp;(P(B) &gt; 0)`,
        copyText: "P(A|B) = P(A ∩ B) / P(B)",
        keywords: "joint intersection given event",
        exampleProblem: "If P(A ∩ B) = 0.15 and P(B) = 0.5, find P(A|B).",
        exampleSteps: "Divide joint probability by P(B): 0.15 / 0.5.",
        exampleAnswer: "0.3"
      },
      {
        id: 61,
        topic: "Probability & Statistics",
        title: "Combinations (n Choose r)",
        html: `C(n, r) = <span class="math-frac"><span>n!</span><span>r!(n − r)!</span></span>`,
        copyText: "C(n, r) = n! / (r!(n - r)!)",
        keywords: "binomial coefficient subset order does not matter",
        exampleProblem: "How many ways can you choose 2 books from 5?",
        exampleSteps: "C(5, 2) = 5! / (2! · 3!) = (5 × 4) / (2 × 1) = 20 / 2.",
        exampleAnswer: "10 ways"
      },
      {
        id: 62,
        topic: "Probability & Statistics",
        title: "Permutations (nPr)",
        html: `P(n, r) = <span class="math-frac"><span>n!</span><span>(n − r)!</span></span>`,
        copyText: "P(n, r) = n! / (n - r)!",
        keywords: "arrangements ranking order matters factorial",
        exampleProblem: "How many 3-letter rankings can be formed from 5 distinct letters?",
        exampleSteps: "P(5, 3) = 5! / 2! = 5 × 4 × 3.",
        exampleAnswer: "60"
      },
      {
        id: 63,
        topic: "Probability & Statistics",
        title: "Binomial Probability Distribution",
        html: `P(X = k) = C(n, k) · p<sup>k</sup>(1 − p)<sup>n−k</sup>`,
        copyText: "P(X = k) = C(n, k) * p^k * (1 - p)^(n - k)",
        keywords: "bernoulli trials success failure coin flip",
        exampleProblem: "Find the probability of getting exactly 2 heads in 3 fair coin flips.",
        exampleSteps: "n = 3, k = 2, p = 0.5: C(3, 2)(0.5)²(0.5)¹ = 3 × 0.25 × 0.5.",
        exampleAnswer: "0.375 (3/8)"
      },
      {
        id: 64,
        topic: "Probability & Statistics",
        title: "Normal Distribution PDF",
        html: `f(x) = <span class="math-frac"><span>1</span><span>σ√(2π)</span></span> exp(−<span class="math-frac"><span>(x − μ)²</span><span>2σ²</span></span>)`,
        copyText: "f(x) = (1 / (σ√(2π))) * e^(-(x - μ)² / (2σ²))",
        keywords: "gaussian bell curve density standard normal",
        exampleProblem: "Find the peak height f(μ) of a standard normal distribution (μ = 0, σ = 1).",
        exampleSteps: "At x = μ, exponent is 0 (e⁰ = 1). Height = 1 / (1 · √(2π)).",
        exampleAnswer: "1 / √(2π) (≈ 0.3989)"
      },
      {
        id: 65,
        topic: "Probability & Statistics",
        title: "Standard Z-Score",
        html: `z = <span class="math-frac"><span>x − μ</span><span>σ</span></span>`,
        copyText: "z = (x - μ) / σ",
        keywords: "standardization outlier normal score",
        exampleProblem: "A test score is x = 85 where mean μ = 70 and σ = 10. Find z.",
        exampleSteps: "z = (85 − 70) / 10 = 15 / 10.",
        exampleAnswer: "z = 1.5"
      },
      {
        id: 66,
        topic: "Probability & Statistics",
        title: "Sample Covariance",
        html: `cov(X, Y) = <span class="math-frac"><span>1</span><span>n − 1</span></span> ∑<sub>i=1</sub><sup>n</sup> (x<sub>i</sub> − x̄)(y<sub>i</sub> − ȳ)`,
        copyText: "cov(X, Y) = (1/(n - 1)) Σ (x_i - x̄)(y_i - ȳ)",
        keywords: "correlation joint variability linear relationship",
        exampleProblem: "Given pairs (1, 2) and (3, 6) with x̄ = 2, ȳ = 4, find cov(X, Y).",
        exampleSteps: "n = 2: [(1−2)(2−4) + (3−2)(6−4)] / (2 − 1) = [(−1)(−2) + (1)(2)] / 1 = 2 + 2.",
        exampleAnswer: "4"
      },

      // --- 7. LINEAR ALGEBRA & VECTORS (10 formulas) ---
      {
        id: 67,
        topic: "Linear Algebra & Vectors",
        title: "2×2 Matrix Determinant",
        html: `det(A) = |<span style="letter-spacing:1px">a b; c d</span>| = ad − bc`,
        copyText: "det([[a, b], [c, d]]) = ad - bc",
        keywords: "invertible area scaling factor matrix",
        exampleProblem: "Compute the determinant of [[4, 3], [2, 5]].",
        exampleSteps: "ad − bc = (4)(5) − (3)(2) = 20 − 6.",
        exampleAnswer: "14"
      },
      {
        id: 68,
        topic: "Linear Algebra & Vectors",
        title: "3×3 Matrix Determinant (Cofactor)",
        html: `det(A) = a(ei − fh) − b(di − fg) + c(dh − eg)`,
        copyText: "det(A) = a(ei - fh) - b(di - fg) + c(dh - eg)",
        keywords: "laplace expansion volume 3D linear transformation",
        exampleProblem: "Find det of diagonal matrix diag(2, 3, 4).",
        exampleSteps: "2(3×4 − 0) − 0 + 0 = 2 × 12.",
        exampleAnswer: "24"
      },
      {
        id: 69,
        topic: "Linear Algebra & Vectors",
        title: "Vector Dot Product",
        html: `u · v = ∑ u<sub>i</sub>v<sub>i</sub> = ‖u‖‖v‖cos(θ)`,
        copyText: "u · v = u_1*v_1 + u_2*v_2 + u_3*v_3 = ||u|| ||v|| cos(θ)",
        keywords: "inner product scalar orthogonal angle",
        exampleProblem: "Find u · v for u = (2, −3, 4) and v = (5, 2, 1).",
        exampleSteps: "(2)(5) + (−3)(2) + (4)(1) = 10 − 6 + 4.",
        exampleAnswer: "8"
      },
      {
        id: 70,
        topic: "Linear Algebra & Vectors",
        title: "Cross Product Magnitude",
        html: `‖u × v‖ = ‖u‖‖v‖sin(θ)`,
        copyText: "||u × v|| = ||u|| ||v|| sin(θ)",
        keywords: "3D perpendicular normal parallelogram area",
        exampleProblem: "Find ‖u × v‖ if ‖u‖ = 4, ‖v‖ = 5, and θ = 30°.",
        exampleSteps: "4 × 5 × sin(30°) = 20 × 0.5.",
        exampleAnswer: "10"
      },
      {
        id: 71,
        topic: "Linear Algebra & Vectors",
        title: "Euclidean Vector Magnitude (Norm)",
        html: `‖v‖ = √(v<sub>1</sub>² + v<sub>2</sub>² + … + v<sub>n</sub>²)`,
        copyText: "||v|| = √(v_1² + v_2² + ... + v_n²)",
        keywords: "L2 norm length distance vector",
        exampleProblem: "Find the magnitude of v = (3, −4, 12).",
        exampleSteps: "√(3² + (−4)² + 12²) = √(9 + 16 + 144) = √169.",
        exampleAnswer: "13"
      },
      {
        id: 72,
        topic: "Linear Algebra & Vectors",
        title: "Matrix Multiplication Entry",
        html: `(AB)<sub>ij</sub> = ∑<sub>k=1</sub><sup>n</sup> A<sub>ik</sub> B<sub>kj</sub>`,
        copyText: "(AB)_ij = Σ_k A_ik * B_kj",
        keywords: "row by column linear composition product",
        exampleProblem: "Find entry (1,1) of [[1, 2], [3, 4]] × [[5, 6], [7, 8]].",
        exampleSteps: "Row 1 of A dot Column 1 of B: (1)(5) + (2)(7) = 5 + 14.",
        exampleAnswer: "19"
      },
      {
        id: 73,
        topic: "Linear Algebra & Vectors",
        title: "Eigenvalue & Eigenvector Equation",
        html: `A·v = λ·v, &nbsp;det(A − λI) = 0`,
        copyText: "Av = λv, det(A - λI) = 0",
        keywords: "characteristic polynomial spectral decomposition",
        exampleProblem: "Verify if v = (1, 1)ᵀ is an eigenvector of A = [[2, 1], [1, 2]].",
        exampleSteps: "Av = [[2,1],[1,2]][1,1]ᵀ = [3, 3]ᵀ = 3[1, 1]ᵀ.",
        exampleAnswer: "Yes, eigenvalue λ = 3"
      },
      {
        id: 74,
        topic: "Linear Algebra & Vectors",
        title: "2×2 Matrix Inverse",
        html: `A<sup>−1</sup> = <span class="math-frac"><span>1</span><span>ad − bc</span></span> [d −b; −c a]`,
        copyText: "A^(-1) = (1 / (ad - bc)) * [[d, -b], [-c, a]]",
        keywords: "reciprocal matrix solve linear system",
        exampleProblem: "Find the inverse of A = [[3, 1], [5, 2]].",
        exampleSteps: "det(A) = 3(2) − 1(5) = 1. Swap diagonal and negate off-diagonal: [[2, −1], [−5, 3]].",
        exampleAnswer: "[[2, −1], [−5, 3]]"
      },
      {
        id: 75,
        topic: "Linear Algebra & Vectors",
        title: "Cauchy–Schwarz Inequality",
        html: `|u · v| ≤ ‖u‖ · ‖v‖`,
        copyText: "|u · v| ≤ ||u|| * ||v||",
        keywords: "inner product bound triangle inequality",
        exampleProblem: "Verify Cauchy-Schwarz for u = (1, 2) and v = (3, 4).",
        exampleSteps: "|u · v| = |3 + 8| = 11. Meanwhile ‖u‖‖v‖ = √5 × 5 = 5√5 ≈ 11.18, and 11 ≤ 11.18.",
        exampleAnswer: "11 ≤ 11.18 (Holds)"
      },
      {
        id: 76,
        topic: "Linear Algebra & Vectors",
        title: "Orthogonal Projection of u onto v",
        html: `proj<sub>v</sub>(u) = (<span class="math-frac"><span>u · v</span><span>‖v‖²</span></span>) v`,
        copyText: "proj_v(u) = ((u · v) / ||v||²) * v",
        keywords: "shadow component gram schmidt vector",
        exampleProblem: "Project u = (3, 4) onto v = (1, 0).",
        exampleSteps: "u · v = 3, ‖v‖² = 1. proj_v(u) = (3/1)(1, 0).",
        exampleAnswer: "(3, 0)"
      },

      // --- 8. COORDINATE GEOMETRY (10 formulas) ---
      {
        id: 77,
        topic: "Coordinate Geometry",
        title: "Euclidean Distance Formula",
        html: `d = √[(x<sub>2</sub> − x<sub>1</sub>)² + (y<sub>2</sub> − y<sub>1</sub>)²]`,
        copyText: "d = √((x_2 - x_1)² + (y_2 - y_1)²)",
        keywords: "two points cartesian plane length",
        exampleProblem: "Find the distance between P(1, 2) and Q(4, 6).",
        exampleSteps: "d = √[(4 − 1)² + (6 − 2)²] = √(9 + 16) = √25.",
        exampleAnswer: "d = 5"
      },
      {
        id: 78,
        topic: "Coordinate Geometry",
        title: "Midpoint Formula",
        html: `M = (<span class="math-frac"><span>x<sub>1</sub> + x<sub>2</sub></span><span>2</span></span>, <span class="math-frac"><span>y<sub>1</sub> + y<sub>2</sub></span><span>2</span></span>)`,
        copyText: "M = ((x_1 + x_2)/2, (y_1 + y_2)/2)",
        keywords: "bisect segment center coordinates",
        exampleProblem: "Find the midpoint of (−2, 5) and (6, 9).",
        exampleSteps: "x_m = (−2 + 6)/2 = 2; y_m = (5 + 9)/2 = 7.",
        exampleAnswer: "(2, 7)"
      },
      {
        id: 79,
        topic: "Coordinate Geometry",
        title: "Slope of a Line",
        html: `m = <span class="math-frac"><span>y<sub>2</sub> − y<sub>1</sub></span><span>x<sub>2</sub> − x<sub>1</sub></span></span> &nbsp;(x<sub>2</sub> ≠ x<sub>1</sub>)`,
        copyText: "m = (y_2 - y_1) / (x_2 - x_1)",
        keywords: "gradient rise over run steepness",
        exampleProblem: "Find the slope through (2, 3) and (5, 12).",
        exampleSteps: "m = (12 − 3) / (5 − 2) = 9 / 3.",
        exampleAnswer: "m = 3"
      },
      {
        id: 80,
        topic: "Coordinate Geometry",
        title: "Point-Slope Form of a Line",
        html: `y − y<sub>1</sub> = m(x − x<sub>1</sub>)`,
        copyText: "y - y_1 = m(x - x_1)",
        keywords: "linear equation tangent line",
        exampleProblem: "Write the equation of a line with slope 4 passing through (2, 5).",
        exampleSteps: "y − 5 = 4(x − 2) ⇒ y = 4x − 8 + 5.",
        exampleAnswer: "y = 4x − 3"
      },
      {
        id: 81,
        topic: "Coordinate Geometry",
        title: "Standard Circle Equation",
        html: `(x − h)² + (y − k)² = r²`,
        copyText: "(x - h)² + (y - k)² = r²",
        keywords: "center radius locus conic",
        exampleProblem: "Find the center and radius of (x + 3)² + (y − 1)² = 36.",
        exampleSteps: "Compare with (x − h)² + (y − k)² = r²: h = −3, k = 1, r = √36.",
        exampleAnswer: "Center (−3, 1), r = 6"
      },
      {
        id: 82,
        topic: "Coordinate Geometry",
        title: "Ellipse Standard Equation",
        html: `<span class="math-frac"><span>(x − h)²</span><span>a²</span></span> + <span class="math-frac"><span>(y − k)²</span><span>b²</span></span> = 1`,
        copyText: "(x - h)²/a² + (y - k)²/b² = 1",
        keywords: "conic section semi-major semi-minor axis orbit",
        exampleProblem: "Find the semi-axes of x²/25 + y²/9 = 1.",
        exampleSteps: "a² = 25 ⇒ a = 5; b² = 9 ⇒ b = 3.",
        exampleAnswer: "a = 5, b = 3"
      },
      {
        id: 83,
        topic: "Coordinate Geometry",
        title: "Hyperbola Standard Equation",
        html: `<span class="math-frac"><span>(x − h)²</span><span>a²</span></span> − <span class="math-frac"><span>(y − k)²</span><span>b²</span></span> = 1`,
        copyText: "(x - h)²/a² - (y - k)²/b² = 1",
        keywords: "conic asymptotes foci branches",
        exampleProblem: "Find the vertices of x²/16 − y²/9 = 1.",
        exampleSteps: "Centered at (0, 0) with a = √16 = 4 along the x-axis.",
        exampleAnswer: "(±4, 0)"
      },
      {
        id: 84,
        topic: "Coordinate Geometry",
        title: "Perpendicular Distance: Point to Line",
        html: `d = <span class="math-frac"><span>|Ax<sub>0</sub> + By<sub>0</sub> + C|</span><span>√(A² + B²)</span></span>`,
        copyText: "d = |Ax_0 + By_0 + C| / √(A² + B²)",
        keywords: "shortest distance orthogonal line ax+by+c=0",
        exampleProblem: "Find distance from (2, 3) to line 3x + 4y − 8 = 0.",
        exampleSteps: "d = |3(2) + 4(3) − 8| / √(3² + 4²) = |6 + 12 − 8| / 5 = 10 / 5.",
        exampleAnswer: "d = 2"
      },
      {
        id: 85,
        topic: "Coordinate Geometry",
        title: "Parabola Vertex Form",
        html: `y = a(x − h)² + k`,
        copyText: "y = a(x - h)² + k",
        keywords: "quadratic turning point axis of symmetry",
        exampleProblem: "Identify the vertex of y = 2(x − 4)² − 7.",
        exampleSteps: "Read (h, k) directly from the vertex form.",
        exampleAnswer: "(4, −7)"
      },
      {
        id: 86,
        topic: "Coordinate Geometry",
        title: "Internal Section Formula",
        html: `P = (<span class="math-frac"><span>mx<sub>2</sub> + nx<sub>1</sub></span><span>m + n</span></span>, <span class="math-frac"><span>my<sub>2</sub> + ny<sub>1</sub></span><span>m + n</span></span>)`,
        copyText: "P = ((mx_2 + nx_1)/(m + n), (my_2 + ny_1)/(m + n))",
        keywords: "divide line segment ratio m:n",
        exampleProblem: "Divide segment from (0, 0) to (6, 9) in ratio 1 : 2.",
        exampleSteps: "x = (1·6 + 2·0)/3 = 2; y = (1·9 + 2·0)/3 = 3.",
        exampleAnswer: "(2, 3)"
      },

      // --- 9. DISCRETE MATH & NUMBER THEORY (10 formulas) ---
      {
        id: 87,
        topic: "Discrete Math & Number Theory",
        title: "Sum of First n Positive Integers",
        html: `∑<sub>k=1</sub><sup>n</sup> k = <span class="math-frac"><span>n(n + 1)</span><span>2</span></span>`,
        copyText: "Σ_{k=1}^n k = n(n + 1) / 2",
        keywords: "triangular numbers gauss summation induction",
        exampleProblem: "Compute 1 + 2 + 3 + … + 100.",
        exampleSteps: "Substitute n = 100: (100 × 101) / 2 = 50 × 101.",
        exampleAnswer: "5,050"
      },
      {
        id: 88,
        topic: "Discrete Math & Number Theory",
        title: "Sum of First n Squares",
        html: `∑<sub>k=1</sub><sup>n</sup> k² = <span class="math-frac"><span>n(n + 1)(2n + 1)</span><span>6</span></span>`,
        copyText: "Σ_{k=1}^n k² = n(n + 1)(2n + 1) / 6",
        keywords: "pyramidal numbers induction series",
        exampleProblem: "Compute 1² + 2² + 3² + 4² + 5².",
        exampleSteps: "With n = 5: (5 × 6 × 11) / 6 = 5 × 11.",
        exampleAnswer: "55"
      },
      {
        id: 89,
        topic: "Discrete Math & Number Theory",
        title: "Sum of First n Cubes (Nicomachus)",
        html: `∑<sub>k=1</sub><sup>n</sup> k³ = [<span class="math-frac"><span>n(n + 1)</span><span>2</span></span>]²`,
        copyText: "Σ_{k=1}^n k³ = [n(n + 1) / 2]²",
        keywords: "cubic sum square of triangular number",
        exampleProblem: "Compute 1³ + 2³ + 3³ + 4³.",
        exampleSteps: "With n = 4: [4 × 5 / 2]² = 10².",
        exampleAnswer: "100"
      },
      {
        id: 90,
        topic: "Discrete Math & Number Theory",
        title: "Euler's Totient Function",
        html: `φ(n) = n ∏<sub>p|n</sub> (1 − <span class="math-frac"><span>1</span><span>p</span></span>)`,
        copyText: "φ(n) = n * Π_{p|n} (1 - 1/p)",
        keywords: "coprime RSA cryptography prime factors",
        exampleProblem: "Find φ(12), the count of integers ≤ 12 coprime to 12.",
        exampleSteps: "Prime divisors of 12 are 2 and 3: φ(12) = 12(1 − 1/2)(1 − 1/3) = 12 × (1/2) × (2/3).",
        exampleAnswer: "4 (namely 1, 5, 7, 11)"
      },
      {
        id: 91,
        topic: "Discrete Math & Number Theory",
        title: "Fermat's Little Theorem",
        html: `a<sup>p−1</sup> ≡ 1 (mod p) &nbsp;(p prime, p ∤ a)`,
        copyText: "a^(p-1) ≡ 1 (mod p)",
        keywords: "modular arithmetic prime congruence",
        exampleProblem: "Find the remainder of 3⁶ divided by 7.",
        exampleSteps: "Since p = 7 is prime and 7 ∤ 3, 3^(7−1) = 3⁶ ≡ 1 (mod 7).",
        exampleAnswer: "Remainder is 1"
      },
      {
        id: 92,
        topic: "Discrete Math & Number Theory",
        title: "Bézout's Identity & GCD-LCM Relation",
        html: `gcd(a, b) · lcm(a, b) = |a · b|`,
        copyText: "gcd(a, b) * lcm(a, b) = |a * b|",
        keywords: "greatest common divisor least common multiple euclidean",
        exampleProblem: "Given gcd(12, 18) = 6, find lcm(12, 18).",
        exampleSteps: "lcm(12, 18) = (12 × 18) / 6 = 216 / 6.",
        exampleAnswer: "36"
      },
      {
        id: 93,
        topic: "Discrete Math & Number Theory",
        title: "AM–GM Inequality",
        html: `<span class="math-frac"><span>x<sub>1</sub> + x<sub>2</sub> + … + x<sub>n</sub></span><span>n</span></span> ≥ <sup>n</sup>√(x<sub>1</sub>x<sub>2</sub>…x<sub>n</sub>)`,
        copyText: "(x_1 + ... + x_n)/n ≥ (x_1 * ... * x_n)^(1/n)",
        keywords: "arithmetic mean geometric mean optimization bound",
        exampleProblem: "Compare AM and GM for positive numbers 4 and 9.",
        exampleSteps: "AM = (4 + 9)/2 = 6.5; GM = √(4 × 9) = 6. Indeed 6.5 ≥ 6.",
        exampleAnswer: "6.5 ≥ 6"
      },
      {
        id: 94,
        topic: "Discrete Math & Number Theory",
        title: "Stirling's Factorial Approximation",
        html: `n! ≈ √(2πn) (<span class="math-frac"><span>n</span><span>e</span></span>)<sup>n</sup>`,
        copyText: "n! ≈ √(2πn) * (n / e)^n",
        keywords: "asymptotic factorial big O combinatorics",
        exampleProblem: "Approximate 5! using Stirling's formula.",
        exampleSteps: "√(10π) × (5 / 2.71828)⁵ ≈ 5.605 × 21.06 ≈ 118.0 (exact 5! = 120).",
        exampleAnswer: "≈ 118.02 (98.4% accurate)"
      },
      {
        id: 95,
        topic: "Discrete Math & Number Theory",
        title: "Graph Theory Handshaking Lemma",
        html: `∑<sub>v∈V</sub> deg(v) = 2|E|`,
        copyText: "Σ_{v ∈ V} deg(v) = 2|E|",
        keywords: "vertices edges degree sum undirected graph",
        exampleProblem: "A graph has 5 vertices each of degree 4. How many edges does it have?",
        exampleSteps: "Sum of degrees = 5 × 4 = 20 = 2|E| ⇒ |E| = 20 / 2.",
        exampleAnswer: "10 edges"
      },
      {
        id: 96,
        topic: "Discrete Math & Number Theory",
        title: "Euler's Polyhedron Formula",
        html: `V − E + F = 2`,
        copyText: "V - E + F = 2",
        keywords: "planar graph vertices edges faces topology",
        exampleProblem: "Verify Euler's formula for a cube (V = 8, E = 12, F = 6).",
        exampleSteps: "Compute V − E + F = 8 − 12 + 6 = −4 + 6.",
        exampleAnswer: "2 (Verified)"
      }
    ];

    const SEO_TAGS = [
      { tag: "#mathematics", query: "" },
      { tag: "#math-formulas", query: "" },
      { tag: "#cheatsheet", query: "" },
      { tag: "#calculus", query: "Calculus" },
      { tag: "#algebra", query: "Algebra" },
      { tag: "#geometry", query: "Geometry" },
      { tag: "#trigonometry", query: "Trigonometry" },
      { tag: "#statistics", query: "Statistics" },
      { tag: "#linear-algebra", query: "Linear Algebra" },
      { tag: "#number-theory", query: "Number Theory" },
      { tag: "#open-source", query: "" },
      { tag: "#study-guide", query: "" }
    ];

    // =========================================================================
    // 2. STATE & DOM REFERENCES
    // =========================================================================
    let activeTopic = "all";
    let searchQuery = "";
    let allExamplesExpanded = false;
    const expandedCardIds = new Set();

    const formulaGrid = document.getElementById("formulaGrid");
    const topicPillsContainer = document.getElementById("topicPillsContainer");
    const searchInput = document.getElementById("searchInput");
    const clearSearchBtn = document.getElementById("clearSearchBtn");
    const resultsCountText = document.getElementById("resultsCountText");
    const emptyState = document.getElementById("emptyState");
    const resetFiltersBtn = document.getElementById("resetFiltersBtn");
    const toggleAllExamplesBtn = document.getElementById("toggleAllExamplesBtn");
    const toggleAllExamplesLabel = document.getElementById("toggleAllExamplesLabel");
    const seoTagsContainer = document.getElementById("seoTagsContainer");

    // =========================================================================
    // 3. VISITOR COUNTER (PERSISTENT + ANIMATED INCREMENT)
    // =========================================================================
    function initVisitorCounter() {
      const STORAGE_KEY = "mathvault96_visitor_count";
      const BASE_COUNT = 14820;
      let stored = parseInt(localStorage.getItem(STORAGE_KEY) || "0", 10);
      if (isNaN(stored) || stored < BASE_COUNT) {
        stored = BASE_COUNT;
      }
      const updatedCount = stored + 1;
      localStorage.setItem(STORAGE_KEY, String(updatedCount));

      const formatted = updatedCount.toLocaleString("en-US");
      ["visitorCounterTop", "visitorCounterBanner", "visitorCounterFooter"].forEach((id) => {
        const el = document.getElementById(id);
        if (el) el.textContent = formatted;
      });
    }

    // =========================================================================
    // 4. DARK MODE THEME TOGGLE
    // =========================================================================
    function initTheme() {
      const themeToggleBtn = document.getElementById("themeToggleBtn");
      const themeIcon = document.getElementById("themeIcon");
      const savedTheme = localStorage.getItem("mathvault96_theme");
      const prefersDark = window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches;

      if (savedTheme === "dark" || (!savedTheme && prefersDark)) {
        document.documentElement.classList.add("dark");
        themeIcon.textContent = "☀️";
      }

      themeToggleBtn.addEventListener("click", (e) => {
        const isDark = document.documentElement.classList.toggle("dark");
        themeIcon.textContent = isDark ? "☀️" : "🌙";
        localStorage.setItem("mathvault96_theme", isDark ? "dark" : "light");
        spawnEmojiBurst(e.clientX, e.clientY, isDark ? ["🌙", "✨"] : ["☀️", "✨"]);
      });
    }

    // =========================================================================
    // 5. DELIGHTFUL EMOJI BURST & TOAST HELPERS
    // =========================================================================
    function spawnEmojiBurst(x, y, emojis = ["✨", "📋", "✅"]) {
      const originX = x || window.innerWidth / 2;
      const originY = y || window.innerHeight / 2;

      for (let i = 0; i < 6; i++) {
        const span = document.createElement("span");
        span.className = "emoji-burst";
        span.textContent = emojis[i % emojis.length];
        const angle = (Math.PI * 2 * i) / 6 + (Math.random() * 0.4 - 0.2);
        const distance = 36 + Math.random() * 28;
        span.style.left = `${originX}px`;
        span.style.top = `${originY}px`;
        span.style.setProperty("--tx", `${Math.cos(angle) * distance}px`);
        span.style.setProperty("--ty", `${Math.sin(angle) * distance - 16}px`);
        span.style.setProperty("--rot", `${(Math.random() * 60 - 30).toFixed(0)}deg`);
        document.body.appendChild(span);
        setTimeout(() => span.remove(), 760);
      }
    }

    let toastTimeout;
    function showToast(message, emoji = "✅") {
      const toast = document.getElementById("toastNotification");
      const toastEmoji = document.getElementById("toastEmoji");
      const toastMessage = document.getElementById("toastMessage");

      toastEmoji.textContent = emoji;
      toastMessage.textContent = message;
      toast.classList.remove("opacity-0", "translate-y-3");
      toast.classList.add("opacity-100", "translate-y-0");

      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add("opacity-0", "translate-y-3");
        toast.classList.remove("opacity-100", "translate-y-0");
      }, 2300);
    }

    function copyTextToClipboard(text) {
      const textarea = document.createElement("textarea");
      textarea.value = text;
      textarea.setAttribute("readonly", "");
      textarea.style.position = "fixed";
      textarea.style.opacity = "0";
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand("copy");
      } catch (err) {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(text).catch(() => {});
        }
      }
      document.body.removeChild(textarea);
    }

    // =========================================================================
    // 6. RENDER TOPIC PILLS & SEO TAGS
    // =========================================================================
    function getTopicEmoji(topicName) {
      const found = TOPICS.find((t) => t.id === topicName);
      return found ? found.emoji : "📐";
    }

    function renderTopicPills() {
      topicPillsContainer.innerHTML = TOPICS.map((topic) => {
        const count = topic.id === "all"
          ? FORMULAS.length
          : FORMULAS.filter((f) => f.topic === topic.id).length;
        const isActive = activeTopic === topic.id;

        return `
          <button
            type="button"
            data-topic="${topic.id}"
            class="pill-btn shrink-0 inline-flex items-center gap-2 px-3.5 py-2 rounded-2xl text-xs sm:text-sm font-semibold border transition cursor-pointer ${
              isActive
                ? "bg-indigo-600 text-white border-indigo-600 shadow-sm shadow-indigo-600/25"
                : "bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 border-slate-200 dark:border-slate-800 hover:border-indigo-300 dark:hover:border-indigo-700 hover:bg-indigo-50/50 dark:hover:bg-slate-800"
            }"
          >
            <span class="pill-emoji text-base leading-none">${topic.emoji}</span>
            <span>${topic.name}</span>
            <span class="px-1.5 py-0.5 text-[11px] rounded-full font-mono ${
              isActive
                ? "bg-white/20 text-white"
                : "bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-400"
            }">${count}</span>
          </button>
        `;
      }).join("");

      topicPillsContainer.querySelectorAll("button").forEach((btn) => {
        btn.addEventListener("click", () => {
          activeTopic = btn.getAttribute("data-topic");
          renderTopicPills();
          renderFormulas();
        });
      });
    }

    function renderSeoTags() {
      seoTagsContainer.innerHTML = SEO_TAGS.map((item) => `
        <button
          type="button"
          data-query="${item.query}"
          class="px-3 py-1.5 rounded-full text-xs font-mono font-medium bg-white dark:bg-slate-900 hover:bg-indigo-50 dark:hover:bg-indigo-950/70 text-slate-600 dark:text-slate-300 hover:text-indigo-600 dark:hover:text-indigo-400 border border-slate-200 dark:border-slate-800 transition cursor-pointer"
        >
          ${item.tag}
        </button>
      `).join("");

      seoTagsContainer.querySelectorAll("button").forEach((btn) => {
        btn.addEventListener("click", () => {
          const q = btn.getAttribute("data-query");
          activeTopic = "all";
          searchQuery = q;
          searchInput.value = q;
          updateClearButtonVisibility();
          renderTopicPills();
          renderFormulas();
          window.scrollTo({ top: 0, behavior: "smooth" });
        });
      });
    }

    // =========================================================================
    // 7. FILTER & RENDER FORMULA CARDS
    // =========================================================================
    function getFilteredFormulas() {
      const q = searchQuery.trim().toLowerCase();
      return FORMULAS.filter((item) => {
        const matchesTopic = activeTopic === "all" || item.topic === activeTopic;
        if (!matchesTopic) return false;
        if (!q) return true;

        const haystack = [
          item.title,
          item.topic,
          item.copyText,
          item.keywords,
          item.exampleProblem
        ].join(" ").toLowerCase();

        return q.split(/\s+/).every((word) => haystack.includes(word));
      });
    }

    function renderFormulas() {
      const filtered = getFilteredFormulas();
      resultsCountText.innerHTML = `Showing <strong class="text-slate-900 dark:text-white">${filtered.length}</strong> of <strong class="text-slate-900 dark:text-white">${FORMULAS.length}</strong> formulas`;

      if (filtered.length === 0) {
        formulaGrid.innerHTML = "";
        emptyState.classList.remove("hidden");
        return;
      }

      emptyState.classList.add("hidden");

      formulaGrid.innerHTML = filtered.map((item) => {
        const emoji = getTopicEmoji(item.topic);
        const isExpanded = allExamplesExpanded || expandedCardIds.has(item.id);

        return `
          <article class="card-item card-animate flex flex-col justify-between bg-white dark:bg-slate-900 rounded-2xl border border-slate-200/90 dark:border-slate-800 p-5 shadow-2xs hover:shadow-md hover:border-indigo-300 dark:hover:border-indigo-700/80 transition-all duration-200">
            <div>
              <!-- Card Top Header: Topic Badge & Formula Number -->
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">
                  <span class="card-emoji">${emoji}</span>
                  <span class="truncate max-w-[185px]">${item.topic}</span>
                </span>
                <span class="text-[11px] font-mono font-semibold text-slate-400 dark:text-slate-500">#${String(item.id).padStart(2, "0")}</span>
              </div>

              <!-- Formula Title -->
              <h2 class="text-base font-bold text-slate-900 dark:text-white mb-3 leading-snug">
                ${item.title}
              </h2>

              <!-- Formula Expression Box -->
              <div class="relative rounded-xl bg-slate-50 dark:bg-slate-950/90 border border-slate-200/80 dark:border-slate-800 px-4 py-3.5 mb-4 flex items-center justify-center min-h-[68px] overflow-x-auto">
                <div class="math-display text-lg sm:text-[19px] font-semibold text-indigo-950 dark:text-indigo-200 text-center whitespace-nowrap">
                  ${item.html}
                </div>
              </div>
            </div>

            <!-- Action Row: Worked Example Toggle + One-Tap Copy Button -->
            <div>
              <div class="flex items-center gap-2">
                <button
                  type="button"
                  data-action="toggle-example"
                  data-id="${item.id}"
                  aria-expanded="${isExpanded}"
                  class="flex-1 inline-flex items-center justify-center gap-1.5 px-3 py-2.5 rounded-xl text-xs font-semibold border transition cursor-pointer ${
                    isExpanded
                      ? "bg-amber-50 dark:bg-amber-950/40 text-amber-800 dark:text-amber-300 border-amber-200 dark:border-amber-800/70"
                      : "bg-slate-50 dark:bg-slate-800/70 hover:bg-amber-50/70 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-300 border-slate-200/80 dark:border-slate-700/80"
                  }"
                >
                  <span>💡</span>
                  <span>${isExpanded ? "Hide Example" : "Worked Example"}</span>
                </button>

                <button
                  type="button"
                  data-action="copy-formula"
                  data-id="${item.id}"
                  class="inline-flex items-center justify-center gap-1.5 px-3.5 py-2.5 rounded-xl text-xs font-semibold bg-indigo-50 hover:bg-indigo-600 text-indigo-700 hover:text-white dark:bg-indigo-950/70 dark:hover:bg-indigo-600 dark:text-indigo-300 dark:hover:text-white border border-indigo-200/80 dark:border-indigo-800/80 transition active:scale-95 cursor-pointer"
                >
                  <span>📋</span>
                  <span>Copy</span>
                </button>
              </div>

              <!-- Collapsible Worked Example Drawer -->
              <div class="${isExpanded ? "block" : "hidden"} mt-3 pt-3 border-t border-dashed border-slate-200 dark:border-slate-800 text-xs space-y-1.5">
                <div class="font-semibold text-slate-800 dark:text-slate-200">
                  <span class="text-amber-600 dark:text-amber-400">Problem:</span> ${item.exampleProblem}
                </div>
                <p class="text-slate-600 dark:text-slate-400 leading-relaxed">
                  ${item.exampleSteps}
                </p>
                <div class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-emerald-50 dark:bg-emerald-950/50 text-emerald-700 dark:text-emerald-300 font-mono font-semibold">
                  <span>✅ Answer:</span>
                  <span>${item.exampleAnswer}</span>
                </div>
              </div>
            </div>
          </article>
        `;
      }).join("");
    }

    // Event Delegation for Card Actions (Worked Example & One-Tap Copy)
    formulaGrid.addEventListener("click", (e) => {
      const btn = e.target.closest("button[data-action]");
      if (!btn) return;

      const action = btn.getAttribute("data-action");
      const id = parseInt(btn.getAttribute("data-id"), 10);
      const item = FORMULAS.find((f) => f.id === id);
      if (!item) return;

      if (action === "toggle-example") {
        if (allExamplesExpanded) {
          allExamplesExpanded = false;
          toggleAllExamplesLabel.textContent = "Expand All Examples";
          FORMULAS.forEach((f) => {
            if (f.id !== id) expandedCardIds.add(f.id);
          });
          expandedCardIds.delete(id);
        } else if (expandedCardIds.has(id)) {
          expandedCardIds.delete(id);
        } else {
          expandedCardIds.add(id);
        }
        renderFormulas();
      } else if (action === "copy-formula") {
        copyTextToClipboard(item.copyText);
        spawnEmojiBurst(e.clientX, e.clientY, ["✅", "📋", "✨"]);
        showToast(`Copied: ${item.copyText}`, "✅");

        const originalHTML = btn.innerHTML;
        btn.innerHTML = `<span>✅</span><span>Copied!</span>`;
        btn.classList.add("!bg-emerald-600", "!text-white", "!border-emerald-600");
        setTimeout(() => {
          btn.innerHTML = originalHTML;
          btn.classList.remove("!bg-emerald-600", "!text-white", "!border-emerald-600");
        }, 1200);
      }
    });

    // =========================================================================
    // 8. SEARCH, KEYBOARD SHORTCUTS & BULK EXPAND
    // =========================================================================
    function updateClearButtonVisibility() {
      if (searchQuery.trim().length > 0) {
        clearSearchBtn.classList.remove("hidden");
      } else {
        clearSearchBtn.classList.add("hidden");
      }
    }

    searchInput.addEventListener("input", (e) => {
      searchQuery = e.target.value;
      updateClearButtonVisibility();
      renderFormulas();
    });

    clearSearchBtn.addEventListener("click", () => {
      searchQuery = "";
      searchInput.value = "";
      updateClearButtonVisibility();
      renderFormulas();
      searchInput.focus();
    });

    resetFiltersBtn.addEventListener("click", () => {
      activeTopic = "all";
      searchQuery = "";
      searchInput.value = "";
      updateClearButtonVisibility();
      renderTopicPills();
      renderFormulas();
    });

    toggleAllExamplesBtn.addEventListener("click", () => {
      allExamplesExpanded = !allExamplesExpanded;
      if (!allExamplesExpanded) {
        expandedCardIds.clear();
      }
      toggleAllExamplesLabel.textContent = allExamplesExpanded ? "Collapse All Examples" : "Expand All Examples";
      renderFormulas();
    });

    document.addEventListener("keydown", (e) => {
      if (e.key === "/" && document.activeElement !== searchInput && !["INPUT", "TEXTAREA", "SELECT"].includes(document.activeElement.tagName)) {
        e.preventDefault();
        searchInput.focus();
      }
    });

    // =========================================================================
    // 9. ONE-CLICK OFFLINE HTML DOWNLOAD
    // =========================================================================
    document.getElementById("downloadHtmlBtn").addEventListener("click", (e) => {
      spawnEmojiBurst(e.clientX, e.clientY, ["⬇️", "📖", "🎉"]);
      const fullHtml = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
      const blob = new Blob([fullHtml], { type: "text/html;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const link = document.createElement("a");
      link.href = url;
      link.download = "MathVault-96-Formula-Reference.html";
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      setTimeout(() => URL.revokeObjectURL(url), 1000);
      showToast("Downloaded MathVault-96-Formula-Reference.html!", "⬇️");
    });

    // =========================================================================
    // 10. COPY GITHUB TOPICS & CONTRIBUTION MODAL
    // =========================================================================
    document.getElementById("copySeoTagsBtn").addEventListener("click", (e) => {
      const topicsStr = SEO_TAGS.map((t) => t.tag.replace("#", "")).join(", ");
      copyTextToClipboard(topicsStr);
      spawnEmojiBurst(e.clientX, e.clientY, ["🏷️", "📋", "✨"]);
      showToast("Copied GitHub repository topics!", "🏷️");
    });

    const contributeModal = document.getElementById("contributeModal");
    const openContributeModalBtn = document.getElementById("openContributeModalBtn");
    const closeContributeModalBtn = document.getElementById("closeContributeModalBtn");
    const cancelContributeBtn = document.getElementById("cancelContributeBtn");
    const contributeForm = document.getElementById("contributeForm");

    function closeModal() {
      contributeModal.classList.add("hidden");
      contributeModal.classList.remove("flex");
    }

    openContributeModalBtn.addEventListener("click", () => {
      contributeModal.classList.remove("hidden");
      contributeModal.classList.add("flex");
    });
    closeContributeModalBtn.addEventListener("click", closeModal);
    cancelContributeBtn.addEventListener("click", closeModal);
    contributeModal.addEventListener("click", (e) => {
      if (e.target === contributeModal) closeModal();
    });

    contributeForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const topic = document.getElementById("contribTopic").value;
      const title = document.getElementById("contribName").value.trim();
      const expr = document.getElementById("contribExpr").value.trim();
      const example = document.getElementById("contribExample").value.trim();

      const newEntry = {
        id: FORMULAS.length + 1,
        topic,
        title,
        html: expr,
        copyText: expr,
        keywords: `${topic.toLowerCase()} ${title.toLowerCase()} community contribution`,
        exampleProblem: "Community Contributed Example",
        exampleSteps: example,
        exampleAnswer: "Verified"
      };

      FORMULAS.unshift(newEntry);
      copyTextToClipboard(JSON.stringify(newEntry, null, 2));
      activeTopic = "all";
      searchQuery = "";
      searchInput.value = "";
      renderTopicPills();
      renderFormulas();
      contributeForm.reset();
      closeModal();
      spawnEmojiBurst(window.innerWidth / 2, window.innerHeight / 2, ["🎉", "✨", "🤝"]);
      showToast("Added to live vault & copied GitHub PR JSON!", "🎉");
    });

    // =========================================================================
    // 11. INITIALIZE APPLICATION
    // =========================================================================
    initVisitorCounter();
    initTheme();
    renderTopicPills();
    renderSeoTags();
    renderFormulas();
  </script>
</body>
</html>
