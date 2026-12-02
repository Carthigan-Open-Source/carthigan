<script lang="ts">
  import WaitlistModal from '$lib/components/WaitlistModal.svelte';
  import Footer from '$lib/components/Footer.svelte';

  let isModalOpen = $state(false);

  function openWaitlist() {
    isModalOpen = true;
  }
</script>

<svelte:head>
  <title>Research | Carthigan</title>
</svelte:head>

<WaitlistModal bind:isOpen={isModalOpen} productName="AI Research Partners" />

<div class="bg-carthigan-cream min-h-screen font-sans">
  <!-- Navigation (Desktop only, mobile uses floating header) -->
  <nav class="hidden md:flex absolute top-0 left-0 w-full p-6 md:p-12 z-30 justify-between items-center pointer-events-none">
    <a href="/" class="pointer-events-auto text-sm font-bold uppercase tracking-widest text-carthigan-charcoal/40 hover:text-carthigan-charcoal transition-colors">
      ← Back to Carthigan
    </a>
  </nav>

  <!-- Hero Section -->
  <header class="grid items-center gap-10 px-6 pt-32 pb-12 md:px-12 md:pb-20 lg:grid-cols-2 lg:gap-12 max-w-7xl mx-auto border-b border-carthigan-charcoal/5">
    <div class="space-y-8 animate-fade-in-up">
      <div class="inline-flex items-center gap-3 px-4 py-2 border border-carthigan-charcoal/20 text-carthigan-charcoal/60 text-xs font-mono rounded-full">
        <span>arXiv:2512.001</span>
        <span class="w-1 h-1 bg-carthigan-charcoal/40 rounded-full"></span>
        <span>BitNet Architecture</span>
      </div>
      
      <h1 class="text-5xl sm:text-6xl md:text-7xl xl:text-8xl font-bold tracking-tighter text-carthigan-charcoal leading-[0.9]">
        Intelligence<br/>at the Edge.
      </h1>
      
      <p class="text-xl md:text-2xl font-light text-carthigan-charcoal/80 max-w-2xl leading-relaxed">
        We are moving beyond the era of massive GPU clusters. Carthigan Research is pioneering <strong>1-Bit LLMs</strong> and quantized models designed to run natively on African hardware.
      </p>

      <div class="pt-8">
        <button onclick={openWaitlist} class="text-sm font-bold uppercase tracking-widest border-b-2 border-carthigan-charcoal hover:opacity-70 transition-opacity pb-1">
          Join Research Partnership
        </button>
      </div>
    </div>

    <video
      class="block aspect-[4/3] w-full max-w-2xl bg-carthigan-charcoal focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-carthigan-charcoal"
      aria-label="Close-up of hands soldering a circuit board"
      poster="/research-circuit-board.webp"
      preload="none"
      width="960"
      height="720"
      controls
      muted
      playsinline
    >
      <source src="/research-circuit-board.mp4" type="video/mp4" />
    </video>
  </header>

  <!-- Core Research Areas -->
  <section class="py-24 px-6 md:px-12 max-w-7xl mx-auto">
      <div class="grid md:grid-cols-2 gap-16 md:gap-24">
          
          <!-- Bit Models -->
          <div class="space-y-6 group cursor-default">
              <div class="w-16 h-16 border border-carthigan-charcoal/10 flex items-center justify-center bg-white">
                  <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" class="text-carthigan-charcoal"><rect x="4" y="4" width="16" height="16" rx="2" ry="2"></rect><rect x="9" y="9" width="2" height="2"></rect><rect x="9" y="13" width="2" height="2"></rect><rect x="13" y="9" width="2" height="2"></rect><rect x="13" y="13" width="2" height="2"></rect></svg>
              </div>
              <h2 class="text-4xl font-display font-bold text-carthigan-charcoal group-hover:text-carthigan-charcoal/70 transition-colors">Bit Models</h2>
              <p class="text-lg font-light text-carthigan-charcoal/80 leading-relaxed">
                  Current AI models are too bloated for edge devices and consumer hardware. We are researching <strong>1.58-bit quantization</strong> techniques that reduce model size by 90% while retaining reasoning capabilities.
              </p>
              <ul class="space-y-2 text-sm font-mono text-carthigan-charcoal/60 pt-2 border-l-2 border-carthigan-charcoal/10 pl-4">
                  <li>• Inference on 2GB RAM devices</li>
                  <li>• Zero-latency offline reasoning</li>
                  <li>• Energy-efficient matrix multiplication</li>
              </ul>
          </div>

          <!-- Sovereign Data -->
          <div class="space-y-6 group cursor-default">
              <div class="w-16 h-16 border border-carthigan-charcoal/10 flex items-center justify-center bg-white">
                  <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" class="text-carthigan-charcoal"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path></svg>
              </div>
              <h2 class="text-4xl font-display font-bold text-carthigan-charcoal group-hover:text-carthigan-charcoal/70 transition-colors">Data Sovereignty</h2>
              <p class="text-lg font-light text-carthigan-charcoal/80 leading-relaxed">
                  An AI is only as good as its training data. We are building the largest structured dataset of <strong>Bantu languages</strong> and African cultural contexts, ensuring our models understand "Ubuntu" not just as a word, but as a concept.
              </p>
              <ul class="space-y-2 text-sm font-mono text-carthigan-charcoal/60 pt-2 border-l-2 border-carthigan-charcoal/10 pl-4">
                  <li>• RLHF with local linguistic experts</li>
                  <li>• Cultural alignment safety layers</li>
                  <li>• Preserving oral histories and cultural heritage</li>
              </ul>
          </div>

      </div>
  </section>

  <section id="open-datasets" aria-labelledby="open-datasets-title" class="scroll-mt-24 border-t border-carthigan-charcoal/10 bg-white/40">
    <div class="mx-auto max-w-7xl px-6 py-16 md:px-12 md:py-24">
      <h2 id="open-datasets-title" class="font-display text-4xl font-bold tracking-tight md:text-5xl">
        Open Datasets &amp; Releases
      </h2>
      <p class="mt-4 max-w-2xl text-lg leading-relaxed text-carthigan-charcoal/80">
        We publish datasets and evaluation tools for Luganda and Kampala Luglish.
        They support our work on offline assistants like
        <a href="/ramesses" class="font-semibold underline underline-offset-4">Ramesses</a>.
      </p>

      <div class="mt-10 grid gap-8 lg:grid-cols-2">
        <article class="min-w-0 border-t border-carthigan-charcoal/20 pt-6">
          <div class="flex flex-wrap items-baseline gap-x-3 gap-y-2">
            <h3 class="break-words font-display text-2xl font-bold md:text-3xl">Nile-Luganda-Tools</h3>
            <span class="rounded-full border border-carthigan-charcoal/20 px-2.5 py-1 font-mono text-xs">v1.1</span>
          </div>
          <ul aria-label="Nile-Luganda-Tools release details" class="mt-4 flex flex-wrap gap-2 font-mono text-xs">
            <li class="rounded-full border border-carthigan-charcoal/20 px-3 py-1">6,068 Examples</li>
            <li class="rounded-full border border-carthigan-charcoal/20 px-3 py-1">22 Mobile Tools</li>
            <li class="rounded-full border border-carthigan-charcoal/20 px-3 py-1">50/50 Luganda &amp; Luglish</li>
            <li class="rounded-full border border-carthigan-charcoal/20 px-3 py-1">Apache 2.0</li>
          </ul>
          <p class="mt-5 leading-relaxed text-carthigan-charcoal/80">
            An open tool-calling dataset and standalone evaluation harness for Luganda (lg) and Kampala
            Luglish, built for offline mobile assistants like Ramesses. It covers 22 device tools,
            408 multi-tool chains, 200 clarification turns, 556 no-tool controls, East African Luganda
            clock normalization (<span lang="lg">ssaawa emu ez'enkya</span> = 07:00), and UGX math.
          </p>
          <div class="mt-4 flex flex-wrap gap-x-6">
            <a href="https://huggingface.co/datasets/carthigan-research/Nile-Luganda-Tools" target="_blank" rel="noopener noreferrer" aria-label="Nile-Luganda-Tools on Hugging Face" class="inline-flex min-h-11 items-center font-semibold underline underline-offset-4">Hugging Face</a>
            <a href="https://github.com/Carthigan-Inc/nile-luganda-tools" target="_blank" rel="noopener noreferrer" aria-label="Nile-Luganda-Tools on GitHub" class="inline-flex min-h-11 items-center font-semibold underline underline-offset-4">GitHub</a>
          </div>
        </article>

        <article class="min-w-0 border-t border-carthigan-charcoal/20 pt-6">
          <div class="flex flex-wrap items-baseline gap-x-3 gap-y-2">
            <h3 class="break-words font-display text-2xl font-bold md:text-3xl">Nile-Luganda-Chat</h3>
            <span class="rounded-full border border-carthigan-charcoal/20 px-2.5 py-1 font-mono text-xs">v1.1</span>
          </div>
          <ul aria-label="Nile-Luganda-Chat release details" class="mt-4 flex flex-wrap gap-2 font-mono text-xs">
            <li class="rounded-full border border-carthigan-charcoal/20 px-3 py-1">14,862 Examples</li>
            <li class="rounded-full border border-carthigan-charcoal/20 px-3 py-1">10 Categories</li>
            <li class="rounded-full border border-carthigan-charcoal/20 px-3 py-1">WAXAL + Kampala Dialogues</li>
            <li class="rounded-full border border-carthigan-charcoal/20 px-3 py-1">CC-BY-SA-4.0</li>
          </ul>
          <p class="mt-5 leading-relaxed text-carthigan-charcoal/80">
            A conversational, cultural, reasoning, and native-fluency dataset with 6,101 original
            Carthigan examples: Kampala multi-turn dialogues, Luganda proverbs (<em lang="lg">engero</em>),
            UGX business math, East African clock problems, Mobile Money SMS summarization, coding
            help, and writing scenes.
          </p>
          <p class="mt-3 leading-relaxed text-carthigan-charcoal/80">
            It also includes 8,761 native Luganda transcripts derived from Google Research and Makerere
            University’s WAXAL corpus
            (<a href="https://huggingface.co/datasets/google/WaxalNLP" target="_blank" rel="noopener noreferrer" class="underline underline-offset-4">google/WaxalNLP</a>,
            <code>lug_asr</code> and <code>lug_tts</code>).
          </p>
          <div class="mt-4 flex flex-wrap gap-x-6">
            <a href="https://huggingface.co/datasets/carthigan-research/Nile-Luganda-Chat" target="_blank" rel="noopener noreferrer" aria-label="Nile-Luganda-Chat on Hugging Face" class="inline-flex min-h-11 items-center font-semibold underline underline-offset-4">Hugging Face</a>
            <a href="https://github.com/Carthigan-Inc/nile-luganda-chat" target="_blank" rel="noopener noreferrer" aria-label="Nile-Luganda-Chat on GitHub" class="inline-flex min-h-11 items-center font-semibold underline underline-offset-4">GitHub</a>
          </div>
        </article>
      </div>

      <div class="mt-10 flex flex-wrap items-center justify-between gap-x-8 gap-y-2 border-y border-carthigan-charcoal/20 py-4">
        <p class="font-mono text-sm font-semibold">20,930 verified Luganda &amp; Kampala Luglish examples</p>
        <div class="flex flex-wrap gap-x-6">
          <a href="https://huggingface.co/carthigan-research" target="_blank" rel="noopener noreferrer" class="inline-flex min-h-11 items-center text-sm font-semibold underline underline-offset-4">Hugging Face Org</a>
          <a href="https://github.com/Carthigan-Inc" target="_blank" rel="noopener noreferrer" class="inline-flex min-h-11 items-center text-sm font-semibold underline underline-offset-4">GitHub Org</a>
        </div>
      </div>
      <p class="mt-3 text-sm text-carthigan-charcoal/75">
        Validation covered dataset structure and splits. Carthigan-generated rows marked for native-speaker review are still pending that review.
      </p>
    </div>
  </section>

  <!-- The Lab Visual (Abstract) -->
  <section class="py-24 bg-carthigan-charcoal text-carthigan-cream relative overflow-hidden">
      <div class="max-w-7xl mx-auto px-6 md:px-12 relative z-10 grid md:grid-cols-2 gap-12 items-center">
          <div>
              <h2 class="text-3xl md:text-5xl font-display font-bold mb-6">The Carthigan Lab</h2>
              <p class="text-carthigan-cream/60 leading-relaxed mb-8 max-w-md">
                  We publish our findings. Our goal is to advance the field of efficient computing for the entire Global South.
              </p>
              <button class="text-xs font-mono border border-carthigan-cream/20 px-4 py-2 rounded hover:bg-carthigan-cream/10 transition-colors opacity-50 cursor-not-allowed">
                  READ_WHITE_PAPER_V1.PDF (LOCKED)
              </button>
          </div>
          
          <!-- Neural Network Visual -->
          <div class="relative h-[300px] w-full opacity-30">
               <svg class="w-full h-full" viewBox="0 0 400 300">
                   <!-- Nodes -->
                   {#each Array(20) as _, i}
                       <circle cx={Math.random() * 400} cy={Math.random() * 300} r="2" fill="white" class="animate-pulse" style="animation-delay: {Math.random()}s" />
                   {/each}
                   <!-- Lines (Simulated connections) -->
                   <path d="M50,150 Q200,50 350,150 T50,150" fill="none" stroke="white" stroke-width="0.5" opacity="0.5" />
                   <path d="M50,150 Q200,250 350,150 T50,150" fill="none" stroke="white" stroke-width="0.5" opacity="0.5" />
                   <path d="M100,50 L300,250" fill="none" stroke="white" stroke-width="0.5" opacity="0.3" />
                   <path d="M300,50 L100,250" fill="none" stroke="white" stroke-width="0.5" opacity="0.3" />
               </svg>
          </div>
      </div>
  </section>

  <p class="mx-auto max-w-7xl px-6 py-4 text-xs text-carthigan-charcoal/70 md:px-12">
    Research hero footage:
    <a
      href="https://www.pexels.com/video/a-person-is-working-on-a-circuit-board-4709394/"
      target="_blank"
      rel="noopener noreferrer"
      class="underline underline-offset-2"
    >cottonbro studio on Pexels</a>.
  </p>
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
</style>
