<script lang="ts">
  import { page } from "$app/stores";
  import { fade, fly } from "svelte/transition";
  import { onDestroy, untrack } from "svelte";

  let isOpen = $state(false);

  function toggle() {
    isOpen = !isOpen;
    if (typeof document !== "undefined") {
      document.body.style.overflow = isOpen ? "hidden" : "";
    }
  }

  function close() {
    if (isOpen) {
      isOpen = false;
      if (typeof document !== "undefined") {
        document.body.style.overflow = "";
      }
    }
  }

  // Close mobile menu on route change only when pathname actually changes
  let lastPath = "";
  $effect(() => {
    const currentPath = $page.url.pathname;
    untrack(() => {
      if (lastPath && currentPath !== lastPath && isOpen) {
        close();
      }
      lastPath = currentPath;
    });
  });

  // Clean up overflow on destroy
  onDestroy(() => {
    if (typeof document !== "undefined") {
      document.body.style.overflow = "";
    }
  });

  // Close menu on escape key
  function handleKeydown(e: KeyboardEvent) {
    if (e.key === "Escape" && isOpen) {
      close();
    }
  }
</script>

<svelte:window onkeydown={handleKeydown} />

<!-- Header/Navigation Bar - floating pill on mobile, right-aligned on desktop -->
<header
  class="fixed z-[100] transition-all duration-300
         top-4 left-4 right-4 rounded-full border border-carthigan-charcoal/10 bg-carthigan-cream/90 backdrop-blur-md shadow-lg shadow-carthigan-charcoal/5 px-4 py-2.5
         md:top-0 md:right-0 md:left-auto md:w-auto md:rounded-none md:rounded-bl-2xl md:border-none md:shadow-none md:px-6 md:py-4 md:bg-carthigan-cream/80"
>
  <div
    class="max-w-[1400px] mx-auto flex items-center justify-between md:justify-end"
  >
    <!-- Logo - only visible on mobile -->
    <a href="/" onclick={close} class="group flex items-center gap-2.5 md:hidden pl-1">
      <img
        src="/favicon.svg"
        alt="Carthigan Logo"
        class="w-7 h-7 transition-transform group-hover:rotate-12"
      />
      <span
        class="font-space-grotesk text-base font-semibold tracking-tight text-carthigan-charcoal"
        >Carthigan</span
      >
    </a>

    <!-- Desktop Navigation - stays on the right -->
    <nav class="hidden md:flex items-center gap-5 lg:gap-8 ml-auto">
      <a
        href="https://carthigan.com/ramesses"
        class="text-sm text-carthigan-charcoal/70 hover:text-carthigan-charcoal transition-colors"
        >Ramesses</a
      >
      <a
        href="/studio"
        class="text-sm text-carthigan-charcoal/70 hover:text-carthigan-charcoal transition-colors"
        >Studio</a
      >
      <a
        href="https://education.carthigan.com/"
        class="text-sm text-carthigan-charcoal/70 hover:text-carthigan-charcoal transition-colors"
        >Education</a
      >
      <a
        href="https://developers.carthigan.com/"
        class="text-sm text-carthigan-charcoal/70 hover:text-carthigan-charcoal transition-colors"
        >Developers</a
      >
      <a
        href="/research"
        class="text-sm text-carthigan-charcoal/70 hover:text-carthigan-charcoal transition-colors"
        >Research</a
      >
      <a
        href="/company"
        class="text-sm text-carthigan-charcoal/70 hover:text-carthigan-charcoal transition-colors"
        >Company</a
      >
    </nav>

    <!-- Mobile Menu Button -->
    <button
      onclick={toggle}
      class="md:hidden w-8 h-8 flex items-center justify-center relative z-50 cursor-pointer pr-1"
      aria-label={isOpen ? "Close menu" : "Open menu"}
      type="button"
    >
      <div class="relative w-5 h-4 pointer-events-none">
        <span
          class="absolute left-0 w-full h-0.5 bg-carthigan-charcoal transition-all duration-300 {isOpen
            ? 'top-1.5 rotate-45'
            : 'top-0 rotate-0'}"
        ></span>
        <span
          class="absolute left-0 top-1.5 w-full h-0.5 bg-carthigan-charcoal transition-all duration-300 {isOpen
            ? 'opacity-0'
            : 'opacity-100'}"
        ></span>
        <span
          class="absolute left-0 w-full h-0.5 bg-carthigan-charcoal transition-all duration-300 {isOpen
            ? 'top-1.5 -rotate-45'
            : 'top-3 rotate-0'}"
        ></span>
      </div>
    </button>
  </div>
</header>

<!-- Mobile Menu Overlay -->
{#if isOpen}
  <div
    class="fixed inset-0 z-[90] overflow-y-auto bg-carthigan-cream px-6 pb-8 pt-24 md:hidden"
    transition:fade={{ duration: 200 }}
  >
    <nav
      class="flex min-h-full flex-col items-center justify-center gap-4 text-center"
    >
      <a
        href="https://carthigan.com/ramesses"
        onclick={close}
        class="text-3xl font-display font-medium text-carthigan-charcoal hover:opacity-60 transition-opacity"
        in:fly={{ y: 20, duration: 300 }}
      >
        Ramesses
      </a>
      <a
        href="/studio"
        onclick={close}
        class="text-3xl font-display font-medium text-carthigan-charcoal hover:opacity-60 transition-opacity"
        in:fly={{ y: 20, duration: 300, delay: 50 }}
      >
        Studio
      </a>
      <a
        href="https://education.carthigan.com/"
        onclick={close}
        class="text-3xl font-display font-medium text-carthigan-charcoal hover:opacity-60 transition-opacity"
        in:fly={{ y: 20, duration: 300, delay: 100 }}
      >
        Education
      </a>
      <a
        href="https://developers.carthigan.com/"
        onclick={close}
        class="text-3xl font-display font-medium text-carthigan-charcoal hover:opacity-60 transition-opacity"
        in:fly={{ y: 20, duration: 300, delay: 150 }}
      >
        Developers
      </a>
      <a
        href="/research"
        onclick={close}
        class="text-3xl font-display font-medium text-carthigan-charcoal hover:opacity-60 transition-opacity"
        in:fly={{ y: 20, duration: 300, delay: 200 }}
      >
        Research
      </a>
      <a
        href="/company"
        onclick={close}
        class="text-3xl font-display font-medium text-carthigan-charcoal hover:opacity-60 transition-opacity"
        in:fly={{ y: 20, duration: 300, delay: 250 }}
      >
        Company
      </a>
    </nav>
  </div>
{/if}
