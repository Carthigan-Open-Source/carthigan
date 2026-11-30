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
