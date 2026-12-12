<script lang="ts">
  // Ruth's digital business card. The printed QR code points at
  // carthigan.com/ruth, so keep this URL stable.
  const contact = {
    name: 'Nabusiita Ruth',
    title: 'Chief Executive Officer',
    email: 'rnabusiita@carthigan.com',
    phone: '+256759309215',
    whatsapp: '256759309215', // digits only, country code first
    website: 'https://carthigan.com'
  };

  const prettyPhone = contact.phone.replace(/^\+(\d{3})(\d{3})(\d{6})$/, '+$1 $2 $3');

  const vcard = [
    'BEGIN:VCARD',
    'VERSION:3.0',
    'N:Ruth;Nabusiita;;;',
    `FN:${contact.name}`,
    'ORG:Carthigan',
    `TITLE:${contact.title}`,
    `TEL;TYPE=CELL:${contact.phone}`,
    `EMAIL;TYPE=WORK:${contact.email}`,
    `URL:${contact.website}`,
    'END:VCARD'
  ].join('\r\n');

  const links = [
    { label: 'Website', value: 'carthigan.com', href: contact.website },
    { label: 'Email', value: contact.email, href: `mailto:${contact.email}` },
    { label: 'Call', value: prettyPhone, href: `tel:${contact.phone}` },
    { label: 'WhatsApp', value: 'Message on WhatsApp', href: `https://wa.me/${contact.whatsapp}` }
  ];

  const about = [
    {
      heading: 'Who we are',
      body: 'Carthigan is a Ugandan technology company building sovereign, metal-level computing: software and systems that people and nations own outright instead of renting.'
    },
    {
      heading: 'What we do',
      body: 'We build bare-metal operating systems, studio-grade audio instruments, on-device AI for African languages, and free technology education.'
    },
    {
      heading: 'Who we work with',
      body: 'Governments, universities, enterprises, and creators who want technology they control, and partners who want to build it with us.'
    }
  ];
</script>

<svelte:head>
  <title>{contact.name} | Carthigan</title>
  <meta name="description" content="{contact.name}, {contact.title} at Carthigan. Contact details and background." />
  <meta property="og:title" content="{contact.name} | Carthigan" />
  <meta property="og:image" content="https://carthigan.com/ruth-2026.jpg" />
</svelte:head>

<div class="bg-carthigan-cream min-h-screen font-sans">
  <main class="pt-24 md:pt-32 pb-20 px-6 md:px-12 max-w-5xl mx-auto animate-fade-in-up">
    <!-- Photo + contact -->
    <section class="grid md:grid-cols-[2fr_3fr] gap-10 md:gap-16 items-start pb-14 border-b border-carthigan-charcoal/10">
      <div class="aspect-[4/5] max-w-xs w-full mx-auto md:mx-0 overflow-hidden border border-carthigan-charcoal/10 bg-carthigan-charcoal/5">
        <img src="/ruth-2026.jpg" alt={contact.name} class="w-full h-full object-cover" />
      </div>

      <div class="space-y-8">
        <div class="space-y-2">
          <h1 class="text-4xl md:text-6xl font-bold tracking-tighter text-carthigan-charcoal leading-[0.95]">
            {contact.name}
          </h1>
          <div class="text-sm font-mono text-carthigan-charcoal/50 uppercase tracking-wider">
            {contact.title}, Carthigan
          </div>
        </div>

        <div>
          <h2 class="text-xs font-bold uppercase tracking-[0.3em] text-carthigan-charcoal/40 mb-3">Contact</h2>
          <ul class="divide-y divide-carthigan-charcoal/10 border-y border-carthigan-charcoal/10">
            {#each links as { label, value, href }}
              <li>
                <a
                  {href}
                  target={href.startsWith('http') ? '_blank' : undefined}
                  rel={href.startsWith('http') ? 'noopener' : undefined}
                  class="group flex items-center justify-between gap-4 py-4 hover:bg-white/60 transition-colors px-2 -mx-2"
                >
                  <span class="text-[10px] font-mono uppercase tracking-widest text-carthigan-charcoal/40 w-20 shrink-0">{label}</span>
                  <span class="flex-1 text-carthigan-charcoal font-medium break-all">{value}</span>
                  <span class="text-carthigan-charcoal/30 group-hover:text-carthigan-charcoal transition-colors">→</span>
                </a>
              </li>
            {/each}
          </ul>
        </div>

        <a
          href="data:text/vcard;charset=utf-8,{encodeURIComponent(vcard)}"
          download="Nabusiita-Ruth.vcf"
          class="inline-block px-8 py-4 bg-carthigan-charcoal text-carthigan-cream font-bold uppercase tracking-widest text-xs rounded-full hover:scale-105 transition-transform"
        >
          Save to contacts
        </a>
      </div>
    </section>

    <!-- About Ruth -->
    <section class="py-14 border-b border-carthigan-charcoal/10 space-y-4">
      <h2 class="text-xs font-bold uppercase tracking-[0.3em] text-carthigan-charcoal/40">About Ruth</h2>
      <div class="text-sm font-mono text-carthigan-charcoal/60 uppercase tracking-wider">
        Law · Cybersecurity · International Relations
      </div>
      <p class="text-xl md:text-2xl font-light text-carthigan-charcoal/80 leading-relaxed max-w-3xl">
        A lawyer working where technology, security, and diplomacy meet. Ruth leads Carthigan's strategy,
        governance, and international partnerships, helping institutions adopt technology they can trust and own.
      </p>
    </section>

    <!-- About Carthigan -->
    <section class="py-14 space-y-8">
      <h2 class="text-xs font-bold uppercase tracking-[0.3em] text-carthigan-charcoal/40">About Carthigan</h2>
      <div class="grid md:grid-cols-3 gap-8">
        {#each about as { heading, body }}
          <div class="space-y-2">
            <h3 class="text-xl font-display font-bold text-carthigan-charcoal">{heading}</h3>
            <p class="text-carthigan-charcoal/70 font-light leading-relaxed">{body}</p>
          </div>
        {/each}
      </div>
      <a
        href="/company"
        class="inline-block text-xs font-bold uppercase tracking-widest text-carthigan-charcoal/50 hover:text-carthigan-charcoal transition-colors"
      >
        More about Carthigan →
      </a>
    </section>
  </main>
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
