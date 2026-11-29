<script lang="ts">
  import Footer from "$lib/components/Footer.svelte";
</script>

<svelte:head>
  <title>Privacy Policy | Carthigan</title>
  <meta
    name="description"
    content="How Carthigan handles website visits, waitlist signups, and privacy requests."
  />
  <link rel="canonical" href="https://carthigan.com/privacy" />
</svelte:head>

<div class="min-h-screen bg-carthigan-cream text-carthigan-charcoal">
  <main class="mx-auto max-w-3xl px-6 pb-20 pt-32 md:px-12">
    <h1 class="font-display text-4xl font-bold tracking-tight md:text-6xl">
      Privacy Policy
    </h1>
    <p class="mt-6 text-lg leading-relaxed text-carthigan-charcoal/80">
      This policy explains how Carthigan handles personal information when you
      visit carthigan.com or its subdomains, join a waitlist, or contact us about
      the site.
    </p>

    <div class="mt-10 space-y-8 leading-relaxed text-carthigan-charcoal/80">
      <section class="space-y-3">
        <h2 class="font-display text-2xl font-bold text-carthigan-charcoal">
          What we collect and why
        </h2>
        <p>
          When you join a waitlist, we record your email address, phone number,
          the course or product you selected, the time you signed up, and the
          browser information your device sends. We use your contact details to
          send updates about what you signed up for. The signup time and browser
          information help us manage and troubleshoot submissions.
        </p>
        <p>
          If you email us, we receive your email address and whatever you include
          in your message. We use that information to respond to your request.
        </p>
      </section>

      <section class="space-y-3">
        <h2 class="font-display text-2xl font-bold text-carthigan-charcoal">
          Website requests and service providers
        </h2>
        <p>
          Cloudflare hosts and protects the site. It processes technical details
          such as your IP address and the pages you request to deliver the site,
          help prevent abuse, and diagnose problems. We store waitlist submissions
          in Google Firebase Cloud Firestore. Messages to the privacy contact
          below are forwarded by Cloudflare Email Routing to a Gmail inbox.
        </p>
        <p>
          Your browser loads fonts from Google Fonts and some imagery from
          Unsplash. Those providers receive technical information, such as your
          IP address, when your browser requests those files. Our providers may
          process information outside the country where you live. We may also
          disclose information when required by law.
        </p>
      </section>

      <section class="space-y-3">
        <h2 class="font-display text-2xl font-bold text-carthigan-charcoal">
          Retention and your choices
        </h2>
        <p>
          How long we keep your information depends on whether we still need it
          to manage your waitlist signup, respond to your request, or meet legal
          obligations.
        </p>
        <p>
          You can ask to see, correct, or delete your personal information, or
          ask us to stop sending updates, by emailing
          <a class="font-medium underline underline-offset-4" href="mailto:edengilbert@carthigan.com">edengilbert@carthigan.com</a>.
          If you have a concern about how we handle your information, you can
          also contact Uganda’s
          <a class="font-medium underline underline-offset-4" href="https://pdpo.go.ug/">Personal Data Protection Office</a>.
        </p>
      </section>
    </div>
  </main>

  <Footer />
</div>
