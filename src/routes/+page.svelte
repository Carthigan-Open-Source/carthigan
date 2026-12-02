<script lang="ts">
  import Hero from '$lib/components/Hero.svelte';
  import Philosophy from '$lib/components/Philosophy.svelte';
  import Vision from '$lib/components/Vision.svelte';
  import Footer from '$lib/components/Footer.svelte';
</script>

<svelte:head>
  <title>Carthigan</title>
  <meta name="description" content="World-Class Engineering. Built for the Planet. High-performance software, audio synthesis, and sovereign computing." />
</svelte:head>

<main class="w-full overflow-hidden">
  <Hero />
  <section aria-labelledby="featured-ramesses" class="mx-auto grid max-w-7xl items-center gap-8 border-t border-carthigan-charcoal/10 px-6 py-16 md:grid-cols-2 md:gap-12 md:px-12 md:py-24">
    <div>
      <p class="inline-block rounded-full border border-carthigan-charcoal/20 px-3 py-1 font-mono text-xs">Android 7.0+</p>
      <h2 id="featured-ramesses" class="mt-4 font-display text-4xl font-bold tracking-tight md:text-6xl">Ramesses</h2>
      <p class="mt-4 font-display text-xl font-medium md:text-2xl">Private offline AI assistant on your phone.</p>
      <p class="mt-3 max-w-md leading-relaxed text-carthigan-charcoal/80">
        Chat, read PDFs, and manage notes without an internet connection or an account.
      </p>
      <a href="/ramesses" class="mt-6 inline-flex min-h-11 items-center bg-carthigan-charcoal px-6 py-3 font-semibold text-carthigan-cream transition-colors hover:bg-black focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4">
        Meet Ramesses
      </a>
    </div>
    <div class="flex justify-center border border-black bg-black px-6 py-4 md:px-10 md:py-6">
      <img src="/ramesses/screenshot-1-private-chat.png" alt="Ramesses running an offline chat on Android" width="1080" height="1920" loading="lazy" decoding="async" class="h-auto w-full max-w-56" />
    </div>
  </section>
  <Philosophy />
  <figure class="mx-auto max-w-7xl px-6 pb-16 md:px-12 md:pb-24">
    <img
      src="/carthigan-meeting-room.webp"
      alt="Illustration of a meeting room with the Carthigan wordmark on the wall"
      data-source="illustration"
      data-subject="meeting room"
      width="1920"
      height="1072"
      loading="lazy"
      decoding="async"
      class="block h-auto w-full"
    />
  </figure>
  <Vision />
  <Footer />
</main>
