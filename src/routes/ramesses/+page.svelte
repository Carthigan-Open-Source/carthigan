<script lang="ts">
  import Footer from '$lib/components/Footer.svelte';
  import WaitlistModal from '$lib/components/WaitlistModal.svelte';

  let isModalOpen = $state(false);

  const screenshots = [
    { file: 'screenshot-1-private-chat.png', alt: 'Ramesses offline chat asking for clarification before setting an alarm' },
    { file: 'screenshot-2-history-notes.png', alt: 'The Ramesses menu with recent chats and links to notes and memory' },
    { file: 'screenshot-3-phone-actions.png', alt: 'Ramesses asking the user to review a message before opening WhatsApp' },
    { file: 'screenshot-4-math-code.png', alt: 'A quadratic equation worked out in Ramesses with rendered math' }
  ];
</script>

<svelte:head>
  <title>Ramesses | Carthigan</title>
  <meta name="description" content="Ramesses is a private offline AI assistant for Android 7.0 and up. It runs on your phone without internet permission, an account, or tracking." />
  <link rel="canonical" href="https://carthigan.com/ramesses" />
</svelte:head>

<WaitlistModal bind:isOpen={isModalOpen} productName="Ramesses" />

<main class="bg-carthigan-cream text-carthigan-charcoal">
  <header class="mx-auto max-w-7xl px-6 pb-16 pt-32 md:px-12 md:pb-24">
    <div class="flex flex-wrap items-center gap-x-5 gap-y-2">
      <img src="/ramesses/ramesses-icon.svg" alt="" width="64" height="64" class="size-14 border border-carthigan-charcoal/10 md:size-16" />
      <h1 class="font-display text-5xl font-bold tracking-tight sm:text-6xl md:text-8xl">Ramesses</h1>
    </div>
    <p class="mt-6 max-w-3xl font-display text-2xl font-medium md:text-4xl">
      Private offline AI assistant on your phone.
    </p>
    <p class="mt-5 max-w-2xl text-lg leading-relaxed text-carthigan-charcoal/80 md:text-xl">
      Runs 100% locally on Android with zero internet permission, no account, no cloud APIs,
      and no tracking. Built by Carthigan for Android 7.0 and up, including low-RAM phones.
    </p>
    <p class="mt-8 inline-flex items-center gap-2 rounded-full border border-carthigan-charcoal/20 px-3 py-1.5 font-mono text-xs">
      <span class="size-1.5 rounded-full bg-[#FF2400]" aria-hidden="true"></span>
      Coming Soon on Google Play
    </p>
    <div class="mt-4 flex flex-wrap items-center gap-x-6 gap-y-2">
      <button
        type="button"
        onclick={() => (isModalOpen = true)}
        class="min-h-11 bg-carthigan-charcoal px-6 py-3 font-semibold text-carthigan-cream transition-colors hover:bg-black focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4"
      >
        Join Early Access
      </button>
      <a href="/privacy#ramesses" class="inline-flex min-h-11 items-center underline underline-offset-4 hover:text-carthigan-charcoal/75">
        Privacy Policy
      </a>
    </div>
  </header>

  <section aria-labelledby="ramesses-showcase" class="showcase bg-black py-16 text-carthigan-cream md:py-24">
    <div class="mx-auto max-w-7xl px-6 md:px-12">
      <div class="mb-8 h-0.5 w-10 bg-[#FF2400]" aria-hidden="true"></div>
      <h2 id="ramesses-showcase" class="mb-8 font-display text-3xl font-bold tracking-tight md:text-5xl">
        Ramesses on Android
      </h2>
      <div class="grid grid-cols-2 gap-3 sm:gap-5 lg:grid-cols-4">
        {#each screenshots as screenshot (screenshot.file)}
          <img
            src={`/ramesses/${screenshot.file}`}
            alt={screenshot.alt}
            width="1080"
            height="1920"
            loading="lazy"
            decoding="async"
            class="block h-auto w-full border border-carthigan-cream/20 bg-carthigan-charcoal"
          />
        {/each}
      </div>
    </div>
  </section>

  <section aria-labelledby="ramesses-capabilities" class="mx-auto max-w-7xl px-6 py-16 md:px-12 md:py-24">
    <h2 id="ramesses-capabilities" class="font-display text-3xl font-bold tracking-tight md:text-5xl">What Ramesses can do</h2>
    <div class="mt-8 border-t border-carthigan-charcoal/15">
      <section class="grid gap-3 border-b border-carthigan-charcoal/15 py-6 md:grid-cols-3 md:gap-8">
        <h3 class="font-display text-2xl font-bold">100% Offline &amp; Private</h3>
        <p class="leading-relaxed text-carthigan-charcoal/80 md:col-span-2">
          Ramesses declares no <code>INTERNET</code> permission. All inference runs in its on-device
          multimodal engine. Ramesses stores chat history, notes, to-dos, reminders, and memory facts
          locally and never uploads them.
        </p>
      </section>
      <section class="grid gap-3 border-b border-carthigan-charcoal/15 py-6 md:grid-cols-3 md:gap-8">
        <h3 class="font-display text-2xl font-bold">22 On-Device Phone Actions</h3>
        <div class="space-y-3 leading-relaxed text-carthigan-charcoal/80 md:col-span-2">
          <p>Create local notes, search their full text, manage to-dos, and save facts for later chats.</p>
          <p>
            Review a confirmation card before Ramesses takes an external action: setting alarms,
            timers, reminders, or calendar events; toggling the flashlight; opening apps or settings;
            pre-filling a call or SMS; or using WhatsApp to send, share, read, or reply.
          </p>
        </div>
      </section>
      <section class="grid gap-3 border-b border-carthigan-charcoal/15 py-6 md:grid-cols-3 md:gap-8">
        <h3 class="font-display text-2xl font-bold">Vision &amp; Document Reading</h3>
        <p class="leading-relaxed text-carthigan-charcoal/80 md:col-span-2">
          Ask about photos, extract text from digital and scanned PDFs offline, and summarize longer
          documents in chunks.
        </p>
      </section>
      <section class="grid gap-3 border-b border-carthigan-charcoal/15 py-6 md:grid-cols-3 md:gap-8">
        <h3 class="font-display text-2xl font-bold">Offline Math &amp; Code Rendering</h3>
        <p class="leading-relaxed text-carthigan-charcoal/80 md:col-span-2">
          Read equations in a built-in offline LaTeX renderer and copy syntax-highlighted code blocks
          with one tap.
        </p>
      </section>
      <section class="grid gap-3 border-b border-carthigan-charcoal/15 py-6 md:grid-cols-3 md:gap-8">
        <h3 class="font-display text-2xl font-bold">Adaptive Low-Memory Engine</h3>
        <p class="leading-relaxed text-carthigan-charcoal/80 md:col-span-2">
          Ramesses automatically tunes the context window and thread count for phones with 2 GB of RAM.
          You can share the APK directly. It needs no post-install weight download.
        </p>
      </section>
    </div>
  </section>

  <section aria-labelledby="ramesses-roadmap" class="border-t border-carthigan-charcoal/10 bg-white/40 py-16 md:py-20">
    <div class="mx-auto grid max-w-7xl gap-4 px-6 md:grid-cols-3 md:gap-8 md:px-12">
      <h2 id="ramesses-roadmap" class="font-display text-3xl font-bold tracking-tight">
        Luganda &amp; Kampala Luglish
      </h2>
      <div class="md:col-span-2">
        <p class="max-w-2xl leading-relaxed text-carthigan-charcoal/80">
          Our open Nile-Luganda-Tools and Nile-Luganda-Chat datasets are the groundwork for upcoming
          native Luganda and Kampala Luglish support in Ramesses.
        </p>
        <a href="/research#open-datasets" class="mt-3 inline-flex min-h-11 items-center font-semibold underline underline-offset-4 hover:text-carthigan-charcoal/75">
          Explore Open Datasets
        </a>
      </div>
    </div>
  </section>
</main>

<Footer />

<style>
  .showcase {
    background-image:
      linear-gradient(to right, rgb(245 245 240 / 0.06) 1px, transparent 1px),
      linear-gradient(to bottom, rgb(245 245 240 / 0.06) 1px, transparent 1px);
    background-size: 40px 40px;
  }
</style>
