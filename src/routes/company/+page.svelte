<script lang="ts">
  import Footer from '$lib/components/Footer.svelte';

  const palette = [
    '#C05621', // Terracotta Amber
    '#B7791F', // Warm Ochre Gold
    '#2F855A', // Forest Moss
    '#276749', // Jade Emerald
    '#285E61', // Mineral Slate Teal
    '#2B6CB0', // Deep Azure Cobalt
    '#6B46C1', // Royal Heather Violet
    '#B83280', // Velvet Rose
  ];

  const missionWords = [
    'Our',
    'mission',
    'is',
    'to',
    'put',
    'technology',
    'back',
    'in',
    "humanity's",
    'hands.'
  ];

  let charCount = 0;
  const processedWords = missionWords.map((word) => {
    const letters = word.split('').map((char) => {
      const isPeriod = char === '.';
      const index = isPeriod ? -1 : charCount++;
      const color = isPeriod ? '#2A2A2A' : palette[index % palette.length];
      return { char, index, color, isPeriod };
    });
    return { word, letters };
  });
</script>

<svelte:head>
  <title>Company Overview | Carthigan</title>
  <meta
    name="description"
    content="Our mission is to put technology back in humanity's hands. Learn about Carthigan's core engineering pillars, company commitments, and leadership."
  />
</svelte:head>

<div class="bg-carthigan-cream min-h-screen font-sans">
  <!-- Navigation (Desktop only, mobile uses floating header) -->
  <nav class="hidden md:flex absolute top-0 left-0 w-full p-6 md:p-12 z-30 justify-between items-center pointer-events-none">
    <a href="/" class="pointer-events-auto text-sm font-bold uppercase tracking-widest text-carthigan-charcoal/40 hover:text-carthigan-charcoal transition-colors">
      ← Back to Carthigan
    </a>
  </nav>

  <!-- Hero Section (Google-Style Mission North Star) -->
  <header class="pt-32 pb-20 px-6 md:px-12 max-w-7xl mx-auto border-b border-carthigan-charcoal/5">
    <div class="space-y-8 animate-fade-in-up">

      <h1 class="text-4xl sm:text-6xl md:text-7xl lg:text-8xl font-bold tracking-tighter text-carthigan-charcoal leading-[0.95] max-w-6xl">
        {#each processedWords as { letters }, wIdx}
          <span class="inline-block whitespace-nowrap">
            {#each letters as { char, index, color, isPeriod }}
              {#if isPeriod}
                <span class="text-carthigan-charcoal">{char}</span>
              {:else}
                <span
                  class="wave-letter"
                  style="--char-i: {index}; --char-color: {color};"
                >{char}</span>
              {/if}
            {/each}
          </span>{#if wIdx < processedWords.length - 1}{' '}{/if}
        {/each}
      </h1>
      
      <p class="text-xl md:text-2xl font-light text-carthigan-charcoal/80 max-w-3xl leading-relaxed">
        We build metal-level computing systems, high-performance audio synthesis, and sovereign edge intelligence. Hardened by constraint, engineered for the planet.
      </p>
    </div>
  </header>

  <!-- Core Pillars: Google-Style Bento Grid -->
  <section class="py-24 px-6 md:px-12 max-w-7xl mx-auto">
    <div class="mb-12">
      <h2 class="text-sm font-bold uppercase tracking-[0.3em] text-carthigan-charcoal/40">
        Strategic Pillars
      </h2>
    </div>

    <div class="grid md:grid-cols-12 gap-6">
      <!-- Pillar 1: Humanity & Art (Large Card) -->
      <a
        href="/studio"
        class="md:col-span-8 group bg-white/50 border border-carthigan-charcoal/10 p-8 md:p-12 flex flex-col justify-between hover:bg-white transition-all hover:shadow-xl relative overflow-hidden"
      >
        <div class="space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-[10px] font-mono uppercase tracking-widest text-carthigan-charcoal/40">
              Pillar 01 • Humanity & Our Art
            </span>
            <span class="text-xs font-mono text-carthigan-charcoal/40 group-hover:text-carthigan-charcoal transition-colors">
              Explore Studio →
            </span>
          </div>
          <h3 class="text-3xl md:text-4xl font-display font-bold text-carthigan-charcoal group-hover:opacity-90">
            Humanity and Our Art: Real-Time Sound Synthesis
          </h3>
          <p class="text-carthigan-charcoal/70 text-lg font-light leading-relaxed max-w-2xl">
            Professional VST instruments and 64-bit digital signal processing. We build tools that amplify human artistry rather than replacing it, putting studio-grade sound creation back into the hands of musicians and creators, 100% free.
          </p>
        </div>
      </a>

      <!-- Pillar Video 1: Studio -->
      <div class="md:col-span-4 relative overflow-hidden rounded-xl border border-carthigan-charcoal/10 min-h-[280px]">
        <video
          class="absolute inset-0 w-full h-full object-cover"
          src="/about-pillar-studio.mp4"
          poster="/about-pillar-studio-poster.jpg"
          autoplay
          muted
          loop
          playsinline
          preload="metadata"
          aria-label="Ambient video on Carthigan Studio audio synthesis"
        ></video>
      </div>

      <!-- Pillar 2: A Unified Ecosystem -->
      <a
        href="https://developers.carthigan.com/"
        class="md:col-span-4 group bg-white/50 border border-carthigan-charcoal/10 p-8 md:p-12 flex flex-col justify-between hover:bg-white transition-all hover:shadow-xl relative overflow-hidden"
      >
        <div class="space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-[10px] font-mono uppercase tracking-widest text-carthigan-charcoal/40">
              Pillar 02 • A Unified Ecosystem
            </span>
            <span class="text-xs font-mono text-carthigan-charcoal/40 group-hover:text-carthigan-charcoal transition-colors">
              Explore Developers →
            </span>
          </div>
          <h3 class="text-3xl font-display font-bold text-carthigan-charcoal group-hover:opacity-90">
            A Unified Ecosystem: Bare-Metal Microkernels & Native GPU Pipelines
          </h3>
          <p class="text-carthigan-charcoal/70 font-light leading-relaxed">
            Operating systems, CXX zero-overhead bridges, and hardware-accelerated WGPU rendering engines engineered in Rust and C++. A single cohesive, sovereign computing stack with zero cloud reliance and zero framework bloat.
          </p>
        </div>
      </a>

      <!-- Pillar Video 2: Systems -->
      <div class="md:col-span-8 relative overflow-hidden rounded-xl border border-carthigan-charcoal/10 min-h-[280px]">
        <video
          class="absolute inset-0 w-full h-full object-cover"
          src="/about-pillar-systems.mp4"
          poster="/about-pillar-systems-poster.jpg"
          autoplay
          muted
          loop
          playsinline
          preload="metadata"
          aria-label="Ambient video on Carthage systems engineering"
        ></video>
      </div>

      <!-- Pillar Video 3: Education -->
      <div class="md:col-span-4 relative overflow-hidden rounded-xl border border-carthigan-charcoal/10 min-h-[280px]">
        <video
          class="absolute inset-0 w-full h-full object-cover"
          src="/about-pillar-education.mp4"
          poster="/about-pillar-education-poster.jpg"
          autoplay
          muted
          loop
          playsinline
          preload="metadata"
          aria-label="Ambient video on Carthigan Education"
        ></video>
      </div>

      <!-- Pillar 3: Carthigan Education -->
      <a
        href="https://education.carthigan.com/"
        class="md:col-span-8 group bg-white/50 border border-carthigan-charcoal/10 p-8 md:p-12 flex flex-col justify-between hover:bg-white transition-all hover:shadow-xl relative overflow-hidden"
      >
        <div class="space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-[10px] font-mono uppercase tracking-widest text-carthigan-charcoal/40">
              Pillar 03 • Academy
            </span>
            <span class="text-xs font-mono text-carthigan-charcoal/40 group-hover:text-carthigan-charcoal transition-colors">
              Explore →
            </span>
          </div>
          <h3 class="text-3xl font-display font-bold text-carthigan-charcoal group-hover:opacity-90">
            Carthigan Education
          </h3>
          <p class="text-carthigan-charcoal/70 font-light leading-relaxed">
            First-principles video education. Starting with practical AI Literacy, demystifying neural networks and transformers without the math degree.
          </p>
        </div>
      </a>

      <!-- Pillar 4: Sovereign Edge Intelligence -->
      <a
        href="/research"
        class="md:col-span-12 group bg-white/50 border border-carthigan-charcoal/10 p-8 md:p-12 flex flex-col justify-between hover:bg-white transition-all hover:shadow-xl relative overflow-hidden"
      >
        <div class="space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-[10px] font-mono uppercase tracking-widest text-carthigan-charcoal/40">
              Pillar 04 • Edge AI
            </span>
            <span class="text-xs font-mono text-carthigan-charcoal/40 group-hover:text-carthigan-charcoal transition-colors">
              Explore Research →
            </span>
          </div>
          <h3 class="text-3xl font-display font-bold text-carthigan-charcoal group-hover:opacity-90">
            1.58-Bit Quantization & Linguistic Sovereignty
          </h3>
          <p class="text-carthigan-charcoal/70 text-lg font-light leading-relaxed">
            Compiling ternary-weight LLMs to run locally on low-cost consumer hardware without internet connectivity. Preserving African and Bantu oral traditions through sovereign cultural datasets.
          </p>
        </div>
      </a>
    </div>
  </section>

  <!-- The Origin Narrative -->
  <section class="py-24 px-6 md:px-12 border-t border-carthigan-charcoal/5 bg-white/30">
    <div class="max-w-7xl mx-auto grid md:grid-cols-12 gap-12 items-start">
      <div class="md:col-span-4">
        <div class="md:sticky md:top-32 space-y-6">
          <h2 class="text-sm font-bold uppercase tracking-[0.3em] text-carthigan-charcoal/40">
            The Origin
          </h2>
          <video
            class="w-full aspect-video object-cover rounded-xl border border-carthigan-charcoal/10"
            src="/about-origin.mp4"
            poster="/about-origin-poster.jpg"
            autoplay
            muted
            loop
            playsinline
            preload="metadata"
            aria-label="Ambient video on the origins of Carthigan"
          ></video>
        </div>
      </div>
      <div class="md:col-span-8 space-y-8 text-lg md:text-xl font-light leading-relaxed text-carthigan-charcoal/80">
        <p>
          <strong class="font-medium text-carthigan-charcoal">It started with a contradiction.</strong>
        </p>
        <p>
          Digital infrastructure worldwide, our phones, our operating systems, our cloud services, is monopolized by a handful of centralized giants. Users and developers are digital tenants in their own tools.
        </p>
        <p>
          Carthigan was founded to resolve this. We believe that true sovereignty isn't just about borders; it's about the silicon in your pocket and the code that runs it. By building everything from high-efficiency audio engines to microkernels, we are engineering a truly independent technological future.
        </p>
      </div>
    </div>
  </section>

  <!-- Company Commitments (Google-Style Principles) -->
  <section class="py-24 px-6 md:px-12 max-w-7xl mx-auto border-t border-carthigan-charcoal/5">
    <div class="mb-16">
      <h2 class="text-sm font-bold uppercase tracking-[0.3em] text-carthigan-charcoal/40 mb-4">
        Our Commitments
      </h2>
      <p class="text-3xl md:text-5xl font-display font-bold text-carthigan-charcoal">
        What Guides Our Engineering
      </p>
    </div>

    <div class="grid md:grid-cols-2 gap-8">
      <!-- Commitment 1 -->
      <div class="p-8 border border-carthigan-charcoal/10 bg-white/40 space-y-4">
        <span class="text-xs font-mono uppercase tracking-widest text-carthigan-charcoal/40">01 / Independence</span>
        <h3 class="text-2xl font-display font-bold text-carthigan-charcoal">Zero Digital Vassalage</h3>
        <p class="text-carthigan-charcoal/70 leading-relaxed font-light">
          We reject the modern software model where developers and creators are perpetual tenants renting basic computing tools. We build native, standalone software you actually own.
        </p>
      </div>

      <!-- Commitment 2 -->
      <div class="p-8 border border-carthigan-charcoal/10 bg-white/40 space-y-4">
        <span class="text-xs font-mono uppercase tracking-widest text-carthigan-charcoal/40">02 / Constraint</span>
        <h3 class="text-2xl font-display font-bold text-carthigan-charcoal">Hardened by Extreme Limits</h3>
        <p class="text-carthigan-charcoal/70 leading-relaxed font-light">
          We engineer for minimal RAM, low bandwidth, and intermittent power. When software is hardened against extreme constraint, it runs faster on any machine anywhere on Earth.
        </p>
      </div>

      <!-- Commitment 3 -->
      <div class="p-8 border border-carthigan-charcoal/10 bg-white/40 space-y-4">
        <span class="text-xs font-mono uppercase tracking-widest text-carthigan-charcoal/40">03 / Privacy</span>
        <h3 class="text-2xl font-display font-bold text-carthigan-charcoal">Offline-First Data Sovereignty</h3>
        <p class="text-carthigan-charcoal/70 leading-relaxed font-light">
          Your audio samples, models, and personal data must stay on your hardware. We do not require cloud subscriptions or invasive telemetry for software to function.
        </p>
      </div>

      <!-- Commitment 4 -->
      <div class="p-8 border border-carthigan-charcoal/10 bg-white/40 space-y-4">
        <span class="text-xs font-mono uppercase tracking-widest text-carthigan-charcoal/40">04 / Access</span>
        <h3 class="text-2xl font-display font-bold text-carthigan-charcoal">Universal Free Tooling</h3>
        <p class="text-carthigan-charcoal/70 leading-relaxed font-light">
          Essential tools for creation and intelligence should be democratized. Our NEST synthesizer and AI literacy curriculum are 100% free with zero paywalls.
        </p>
      </div>
    </div>
  </section>

  <!-- Leadership Hub Card -->
  <section class="py-20 px-6 md:px-12 max-w-7xl mx-auto border-t border-carthigan-charcoal/5">
    <div class="bg-carthigan-charcoal text-carthigan-cream p-8 md:p-16 rounded-2xl flex flex-col md:flex-row items-start md:items-center justify-between gap-8">
      <div class="space-y-4 max-w-xl">
        <span class="text-xs font-mono uppercase tracking-widest text-carthigan-cream/50">
          Governance & People
        </span>
        <h3 class="text-3xl md:text-4xl font-display font-bold text-carthigan-cream">
          Executive Leadership Team
        </h3>
        <p class="text-carthigan-cream/70 font-light leading-relaxed">
          Meet the engineers, architects, and founders guiding Carthigan's mission to establish sovereign computing, audio DSP, and education worldwide.
        </p>
      </div>

      <div class="flex flex-col sm:flex-row items-start sm:items-center gap-6">
        <!-- Team avatar previews -->
        <div class="flex -space-x-3">
          <div class="w-12 h-12 rounded-full border-2 border-carthigan-charcoal overflow-hidden bg-white/20 bg-cover bg-center grayscale" style="background-image: url('/ruth-2026.jpg')"></div>
          <div class="w-12 h-12 rounded-full border-2 border-carthigan-charcoal overflow-hidden bg-white/20 bg-cover bg-center grayscale" style="background-image: url('/eden.jpg')"></div>
          <div class="w-12 h-12 rounded-full border-2 border-carthigan-charcoal overflow-hidden bg-white/20 bg-cover bg-center grayscale" style="background-image: url('/joe.jpg')"></div>
        </div>

        <a
          href="/company/leadership"
          class="px-8 py-4 bg-carthigan-cream text-carthigan-charcoal font-bold uppercase tracking-widest text-xs rounded-full hover:bg-white transition-all hover:scale-105 inline-block text-center"
        >
          View Leadership →
        </a>
      </div>
    </div>
  </section>

  <!-- Manifesto Quote -->
  <section class="py-24 px-6 md:px-12 bg-carthigan-cream border-t border-carthigan-charcoal/10 text-center">
    <div class="max-w-4xl mx-auto space-y-6">
      <p class="text-2xl md:text-3xl font-light italic leading-relaxed text-carthigan-charcoal/90 font-display">
        "We do not ask for a seat at the table.<br/>We are building our own table, using our own wood."
      </p>
      <div class="text-xs font-bold uppercase tracking-[0.3em] text-carthigan-charcoal/40">
        The Carthigan Manifesto
      </div>
    </div>
  </section>

  <Footer />
</div>

<style>
  @keyframes fadeInUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .animate-fade-in-up {
    animation: fadeInUp 0.8s ease-out forwards;
  }

  .wave-letter {
    display: inline-block;
    color: #2A2A2A;
    animation: letterWave 7.5s cubic-bezier(0.25, 1, 0.5, 1) infinite;
    animation-delay: calc(var(--char-i) * 0.055s);
    will-change: color, transform;
  }

  @keyframes letterWave {
    0% {
      color: #2A2A2A;
      transform: translateY(0);
    }
    1.5% {
      color: var(--char-color);
      transform: translateY(-1.5px);
    }
    4% {
      color: var(--char-color);
      transform: translateY(-1.5px);
    }
    6%, 100% {
      color: #2A2A2A;
      transform: translateY(0);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .wave-letter {
      animation: none !important;
      color: #2A2A2A !important;
      transform: none !important;
    }
  }
</style>
