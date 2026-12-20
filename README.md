<!DOCTYPE html><html lang="en"><head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SnapShake — Phone Sender</title>
  <script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
  <script id="tailwind-config" data-stitch-original-src="a50a2c99b96bd37a===../../tailwind.config.js">/** @type {import('tailwindcss').Config} */
globalThis.tailwind = globalThis.tailwind || {};
globalThis.tailwind.config = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        'accent': '#F97316',
        'on-accent': '#1A1B23',
        'success': '#15803D',
        'on-success': '#FFFFFF',
        'success-container': '#DCFCE7',
        'on-success-container': '#14532D',
        'light-primary': '#0037B0',
        'light-on-primary': '#FFFFFF',
        'light-primary-container': '#1D4ED8',
        'light-on-primary-container': '#CAD3FF',
        'light-secondary': '#9D4300',
        'light-on-secondary': '#FFFFFF',
        'light-secondary-container': '#FD761A',
        'light-on-secondary-container': '#5C2400',
        'light-tertiary': '#7F2500',
        'light-on-tertiary': '#FFFFFF',
        'light-tertiary-container': '#A73400',
        'light-on-tertiary-container': '#FFC9B7',
        'light-error': '#BA1A1A',
        'light-on-error': '#FFFFFF',
        'light-error-container': '#FFDAD6',
        'light-on-error-container': '#93000A',
        'light-background': '#FAF8FF',
        'light-on-background': '#1A1B23',
        'light-surface': '#FAF8FF',
        'light-surface-dim': '#D9D9E5',
        'light-surface-bright': '#FAF8FF',
        'light-surface-container-lowest': '#FFFFFF',
        'light-surface-container-low': '#F3F2FE',
        'light-surface-container': '#EDEDF9',
        'light-surface-container-high': '#E8E7F3',
        'light-surface-container-highest': '#E2E1ED',
        'light-on-surface': '#1A1B23',
        'light-surface-variant': '#E0E1F4',
        'light-on-surface-variant': '#434655',
        'light-outline': '#747686',
        'light-outline-variant': '#C4C5D7',
        'light-inverse-surface': '#2E3039',
        'light-inverse-on-surface': '#F0F0FB',
        'light-inverse-primary': '#B7C4FF',
        'dark-primary': '#B7C4FF',
        'dark-on-primary': '#002682',
        'dark-primary-container': '#1D4ED8',
        'dark-on-primary-container': '#CAD3FF',
        'dark-secondary': '#FFB690',
        'dark-on-secondary': '#552100',
        'dark-secondary-container': '#EC6A06',
        'dark-on-secondary-container': '#421800',
        'dark-tertiary': '#FFB59C',
        'dark-on-tertiary': '#5C1900',
        'dark-tertiary-container': '#A73400',
        'dark-on-tertiary-container': '#FFC9B7',
        'dark-error': '#FFB4AB',
        'dark-on-error': '#690005',
        'dark-error-container': '#93000A',
        'dark-on-error-container': '#FFDAD6',
        'dark-background': '#11131B',
        'dark-on-background': '#E2E1ED',
        'dark-surface': '#11131B',
        'dark-surface-dim': '#11131B',
        'dark-surface-bright': '#373942',
        'dark-surface-container-lowest': '#0C0E16',
        'dark-surface-container-low': '#1A1B23',
        'dark-surface-container': '#1E1F27',
        'dark-surface-container-high': '#282932',
        'dark-surface-container-highest': '#33343D',
        'dark-on-surface': '#E2E1ED',
        'dark-surface-variant': '#434655',
        'dark-on-surface-variant': '#C4C5D7',
        'dark-outline': '#8E90A0',
        'dark-outline-variant': '#434655',
        'dark-inverse-surface': '#E2E1ED',
        'dark-inverse-on-surface': '#2E3039',
        'dark-inverse-primary': '#2151DA',
      },
      borderRadius: {
        'sm': '4px',
        'DEFAULT': '8px',
        'md': '12px',
        'lg': '16px',
        'xl': '24px',
        'full': '9999px',
      },
      spacing: {
        'gutter-xs': '4px',
        'gutter-sm': '8px',
        'gutter-md': '16px',
        'gutter-lg': '24px',
        'gutter-xl': '32px',
        'section': '48px',
        'page-margin': '24px',
      },
      fontFamily: {
        'display': ['"Instrument Serif"', 'sans-serif'],
        'headline': ['"Instrument Serif"', 'sans-serif'],
        'title': ['"DM Sans"', 'sans-serif'],
        'body': ['"DM Sans"', 'sans-serif'],
        'label': ['"DM Sans"', 'sans-serif'],
        'mono': ['"Space Mono"', 'monospace'],
      },
      fontSize: {
        'display-lg': ['48px', { lineHeight: '52px', letterSpacing: '-0.5px', fontWeight: '400' }],
        'display-lg-mobile': ['32px', { lineHeight: '36px', letterSpacing: '-0.25px', fontWeight: '400' }],
        'headline-lg': ['36px', { lineHeight: '40px', letterSpacing: '-0.25px', fontWeight: '400' }],
        'headline-lg-mobile': ['28px', { lineHeight: '32px', letterSpacing: '-0.25px', fontWeight: '400' }],
        'headline-md': ['22px', { lineHeight: '28px', letterSpacing: '-0.2px', fontWeight: '600' }],
        'title-md': ['16px', { lineHeight: '24px', letterSpacing: '0px', fontWeight: '600' }],
        'body-md': ['15px', { lineHeight: '22px', letterSpacing: '0px', fontWeight: '400' }],
        'body-sm': ['13px', { lineHeight: '18px', letterSpacing: '0px', fontWeight: '400' }],
        'label-lg': ['14px', { lineHeight: '20px', letterSpacing: '0.1px', fontWeight: '600' }],
        'label-sm': ['12px', { lineHeight: '16px', letterSpacing: '0.2px', fontWeight: '500' }],
        'mono-lg': ['24px', { lineHeight: '32px', letterSpacing: '2px', fontWeight: '700' }],
        'mono-sm': ['12px', { lineHeight: '16px', letterSpacing: '0px', fontWeight: '400' }],
      },
      transitionDuration: {
        'state-change': '120ms',
        'photo-arrive': '300ms',
        'shake-pulse': '240ms',
      },
      transitionDelay: {
        'state-change': '0ms',
        'photo-arrive': '0ms',
        'shake-pulse': '0ms',
      },
      transitionTimingFunction: {
        'state-change': 'ease-out',
        'photo-arrive': 'cubic-bezier(0.2, 0, 0, 1)',
        'shake-pulse': 'ease-in-out',
      },
    },
  },
};
if (typeof module !== 'undefined') module.exports = globalThis.tailwind.config;
</script>
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif&amp;display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&amp;display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&amp;display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=block" rel="stylesheet">
  <style>
    .material-symbols-outlined, .material-symbols-rounded, .material-symbols-sharp, .material-icons {
      display: inline-block;
      width: 1em;
      height: 1em;
      line-height: 1 !important;
      box-sizing: content-box;
      overflow: hidden;
      white-space: nowrap;
      direction: ltr;
      vertical-align: middle;
    }
    [hidden] { display: none !important; }
    @keyframes phoneShake {
      0%, 100% { transform: translateX(0) rotate(0deg); }
      20% { transform: translateX(-8px) rotate(-2deg); }
      40% { transform: translateX(8px) rotate(2deg); }
      60% { transform: translateX(-6px) rotate(-1.5deg); }
      80% { transform: translateX(6px) rotate(1.5deg); }
    }
    .animate-phone-shake {
      animation: phoneShake 360ms ease-in-out;
    }
  </style>
</head>
<body class="bg-light-surface text-light-on-surface font-body">
  <div class="min-h-[884px] flex flex-col max-w-md mx-auto px-gutter-md py-gutter-lg gap-gutter-lg" data-stitch-vh="min-h-[884px]===min-h-screen">

    <!-- Mobile Header -->
    <header class="flex items-center justify-between gap-gutter-sm pb-gutter-md border-b border-light-outline-variant">
      <div class="flex items-center gap-gutter-sm">
        <span class="inline-flex items-center justify-center w-8 h-8 rounded bg-light-primary text-light-on-primary">
          <span class="material-symbols-outlined text-title-md" aria-hidden="true">vibration</span>
        </span>
        <span class="font-display text-headline-lg-mobile text-light-on-surface" data-design-text-token="headline-lg-mobile">SnapShake</span>
      </div>

      <!-- COMPONENT: badge-success -->
      <span id="connection-pill" data-component-id="badge-success" data-component-type="badge" data-component-variant="success" role="status" class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs rounded-full bg-success-container text-on-success-container font-label text-label-sm">
        <span class="w-2 h-2 rounded-full bg-success" aria-hidden="true"></span>
        <span data-design-text-token="label-sm">Linked · 482-910</span>
      </span>
    </header>

    <!-- Step 1: Link to Connected Device -->
    <section class="flex flex-col gap-gutter-sm">
      <div class="flex items-center justify-between">
        <h1 class="font-title text-title-md text-light-on-surface" data-design-text-token="title-md">1. Connect to screen</h1>
        <span class="font-body text-body-sm text-light-on-surface-variant" data-design-text-token="body-sm">Living Room MacBook</span>
      </div>

      <!-- Pairing Mode Tabs: Room Code / Search / QR / Link -->
      <div class="grid grid-cols-4 gap-gutter-xs p-gutter-xs rounded border border-light-outline-variant bg-light-surface-container-low">
        <button type="button" data-pair-tab="code" class="pair-tab px-gutter-xs py-gutter-xs rounded bg-light-surface-container-lowest text-light-on-surface font-label text-label-sm shadow-sm cursor-pointer">
          <span data-design-text-token="label-sm">Code</span>
        </button>
        <button type="button" data-pair-tab="search" class="pair-tab px-gutter-xs py-gutter-xs rounded text-light-on-surface-variant font-label text-label-sm cursor-pointer">
          <span data-design-text-token="label-sm">Search</span>
        </button>
        <button type="button" data-pair-tab="qr" class="pair-tab px-gutter-xs py-gutter-xs rounded text-light-on-surface-variant font-label text-label-sm cursor-pointer">
          <span data-design-text-token="label-sm">QR</span>
        </button>
        <button type="button" data-pair-tab="link" class="pair-tab px-gutter-xs py-gutter-xs rounded text-light-on-surface-variant font-label text-label-sm cursor-pointer">
          <span data-design-text-token="label-sm">Link</span>
        </button>
      </div>

      <!-- Tab Panel: Room Code -->
      <div id="panel-code" class="pair-panel rounded-md border border-light-outline-variant bg-light-surface-container-lowest p-gutter-md flex items-end gap-gutter-sm">
        <!-- COMPONENT: input-field-text -->
        <label data-component-id="input-field-text" data-component-type="input-field" data-component-variant="text" class="flex flex-col gap-gutter-xs flex-1">
          <span class="font-label text-label-sm text-light-on-surface-variant" data-design-text-token="label-sm">6-digit room code</span>
          <input id="room-code-input" type="text" value="482-910" inputmode="numeric" class="w-full px-gutter-md py-gutter-sm rounded border border-light-outline-variant bg-light-surface-container-low font-mono text-body-md text-light-on-surface tabular-nums focus:border-light-primary focus:ring-1 focus:ring-light-primary">
        </label>
        <button type="button" id="reconnect-btn" class="px-gutter-md py-gutter-sm rounded bg-light-primary text-light-on-primary font-label text-label-lg cursor-pointer">
          <span data-design-text-token="label-lg">Link</span>
        </button>
      </div>

      <!-- Tab Panel: Search Rooms -->
      <div id="panel-search" hidden class="pair-panel rounded-md border border-light-outline-variant bg-light-surface-container-lowest p-gutter-md flex flex-col gap-gutter-sm">
        <label class="flex flex-col gap-gutter-xs">
          <span class="font-label text-label-sm text-light-on-surface-variant" data-design-text-token="label-sm">Search active rooms</span>
          <div class="relative flex items-center">
            <span class="material-symbols-outlined text-title-md text-light-on-surface-variant absolute left-3 pointer-events-none" aria-hidden="true">search</span>
            <input id="mobile-room-search" type="search" placeholder="Room name or 6-digit code..." class="w-full pl-10 pr-gutter-md py-gutter-sm rounded border border-light-outline-variant bg-light-surface-container-low font-body text-body-sm text-light-on-surface placeholder:text-light-on-surface-variant focus:border-light-primary focus:ring-1 focus:ring-light-primary">
          </div>
        </label>

        <div id="mobile-room-results" class="flex flex-col gap-gutter-xs">
          <button type="button" data-room-code="482-910" data-room-name="Living Room MacBook" class="mobile-room-btn w-full text-left rounded border border-light-primary bg-light-surface-container-low p-gutter-sm flex items-center justify-between gap-gutter-sm cursor-pointer">
            <div class="flex flex-col">
              <span class="font-label text-label-sm text-light-on-surface" data-design-text-token="label-sm">Living Room MacBook</span>
              <span class="font-mono text-mono-sm text-light-on-surface-variant tabular-nums" data-design-text-token="mono-sm">482-910 · 2 devices</span>
            </div>
            <span class="font-label text-label-sm text-light-primary" data-design-text-token="label-sm">Linked</span>
          </button>

          <button type="button" data-room-code="719-304" data-room-name="Studio iPad Pro" class="mobile-room-btn w-full text-left rounded border border-light-outline-variant bg-light-surface-container-lowest p-gutter-sm hover:border-light-primary flex items-center justify-between gap-gutter-sm cursor-pointer">
            <div class="flex flex-col">
              <span class="font-label text-label-sm text-light-on-surface" data-design-text-token="label-sm">Studio iPad Pro</span>
              <span class="font-mono text-mono-sm text-light-on-surface-variant tabular-nums" data-design-text-token="mono-sm">719-304 · 3 devices</span>
            </div>
            <span class="font-label text-label-sm text-light-primary" data-design-text-token="label-sm">Join</span>
          </button>

          <button type="button" data-room-code="205-881" data-room-name="Kitchen TV Display" class="mobile-room-btn w-full text-left rounded border border-light-outline-variant bg-light-surface-container-lowest p-gutter-sm hover:border-light-primary flex items-center justify-between gap-gutter-sm cursor-pointer">
            <div class="flex flex-col">
              <span class="font-label text-label-sm text-light-on-surface" data-design-text-token="label-sm">Kitchen TV Display</span>
              <span class="font-mono text-mono-sm text-light-on-surface-variant tabular-nums" data-design-text-token="mono-sm">205-881 · 1 device</span>
            </div>
            <span class="font-label text-label-sm text-light-primary" data-design-text-token="label-sm">Join</span>
          </button>
        </div>
      </div>

      <!-- Tab Panel: QR Scan -->
      <div id="panel-qr" hidden class="pair-panel rounded-md border border-light-outline-variant bg-light-surface-container-lowest p-gutter-md flex items-center gap-gutter-md">
        <div class="w-16 h-16 rounded border border-light-outline-variant bg-light-surface-container-low flex items-center justify-center shrink-0">
          <span class="material-symbols-outlined text-headline-md text-light-primary" aria-hidden="true">qr_code_scanner</span>
        </div>
        <div class="flex flex-col gap-gutter-xs">
          <span class="font-title text-label-lg text-light-on-surface" data-design-text-token="label-lg">Point camera at desktop QR</span>
          <span class="font-body text-body-sm text-light-on-surface-variant" data-design-text-token="body-sm">Auto-connects as soon as the code is in frame.</span>
        </div>
      </div>

      <!-- Tab Panel: Share Link -->
      <div id="panel-link" hidden class="pair-panel rounded-md border border-light-outline-variant bg-light-surface-container-lowest p-gutter-md flex flex-col gap-gutter-xs">
        <span class="font-label text-label-sm text-light-on-surface-variant" data-design-text-token="label-sm">Opened via room link</span>
        <span class="font-mono text-mono-sm text-light-primary" data-design-text-token="mono-sm">https://snapshake.app/r/482910</span>
      </div>
    </section>

    <!-- Step 2: Upload / Choose Photo -->
    <section class="flex flex-col gap-gutter-sm">
      <div class="flex items-center justify-between">
        <h2 class="font-title text-title-md text-light-on-surface" data-design-text-token="title-md">2. Upload a photo</h2>
        <button id="choose-photo-btn" type="button" class="font-label text-label-sm text-light-primary hover:underline cursor-pointer">
          <span data-design-text-token="label-sm">Choose from phone</span>
        </button>
      </div>

      <input id="photo-file-input" type="file" accept="image/*" class="hidden">

      <!-- Selected Photo Preview Card -->
      <article data-component-id="card-elevated" data-component-type="card" data-component-variant="elevated" class="rounded-md border border-light-outline-variant bg-light-surface-container-lowest p-gutter-md shadow-sm flex flex-col gap-gutter-sm">
        <div class="w-full rounded overflow-hidden border border-light-outline-variant bg-light-surface-container-low">
          <img id="mobile-preview-img" src="https://lh3.googleusercontent.com/aida/ALJJyrC717zg8wHlayvS9dHJUng56vJDDVhgEK_wCaW2SDJGQWuT0Ldqt6dm-h_vZmLDXh4a4lqvIiRY1Ch1npeds_5eShFSHCx6IVCUOt7fyH-PBQMpuzOwdzWt30cPrD2GN34zDopYkUNBX-FDPMUbBoPG12s_X5jh1qzobz7ZQY3Sd_utHDfaLSCjBSfaTaJz1BaqArfadChlAT3MekxaE9Q69oyeTgiNGabAA60Zr2OxQZKCvlxWoA" alt="Selected photo ready to shake" class="w-full h-48 object-cover" data-stitch-original-src="e79133b218986386===../../images/photo_big_sur.jpg">
        </div>

        <div class="flex items-center justify-between gap-gutter-sm">
          <span id="mobile-photo-name" class="font-title text-label-lg text-light-on-surface" data-design-text-token="label-lg">Big Sur Coastline</span>
          <span class="font-mono text-mono-sm text-light-on-surface-variant" data-design-text-token="mono-sm">Ready</span>
        </div>

        <!-- Quick Sample Picker -->
        <div class="grid grid-cols-4 gap-gutter-xs pt-gutter-xs border-t border-light-outline-variant">
          <button type="button" data-sample-src="../../images/photo_big_sur.jpg" data-sample-name="Big Sur Coastline" class="sample-thumb rounded overflow-hidden border-2 border-light-primary cursor-pointer">
            <img src="https://lh3.googleusercontent.com/aida/ALJJyrC717zg8wHlayvS9dHJUng56vJDDVhgEK_wCaW2SDJGQWuT0Ldqt6dm-h_vZmLDXh4a4lqvIiRY1Ch1npeds_5eShFSHCx6IVCUOt7fyH-PBQMpuzOwdzWt30cPrD2GN34zDopYkUNBX-FDPMUbBoPG12s_X5jh1qzobz7ZQY3Sd_utHDfaLSCjBSfaTaJz1BaqArfadChlAT3MekxaE9Q69oyeTgiNGabAA60Zr2OxQZKCvlxWoA" alt="Big Sur" class="w-full h-12 object-cover" data-stitch-original-src="e79133b218986386===../../images/photo_big_sur.jpg">
          </button>
          <button type="button" data-sample-src="../../images/photo_campfire.jpg" data-sample-name="Campfire Dusk" class="sample-thumb rounded overflow-hidden border border-light-outline-variant cursor-pointer">
            <img src="https://lh3.googleusercontent.com/aida/ALJJyrDuithM0Fy7nEgxaNJbF-tjA05fgJQ9l89HIrZMfYmCZFsrrCmbmR3URqcJfxNThqBxF1_x89zrCpVsdFqH2dCtmV9vwMtx6W0l0Nvt5MRkb7yWJKo9wOfiHnt0jb96cqvX5NPSyGhaViPpI6pOPHIl80-t09vjIxFlgWfkQncSEKAlaA7VRFUOHYyWl88dTbL2EZIp7o01f-ihMsD3rfK9ERu64PKVZiOgDvfsf5mimamrariVPDc" alt="Campfire" class="w-full h-12 object-cover" data-stitch-original-src="3e6e3222934a400a===../../images/photo_campfire.jpg">
          </button>
          <button type="button" data-sample-src="../../images/photo_coffee_van.jpg" data-sample-name="Tailgate Coffee" class="sample-thumb rounded overflow-hidden border border-light-outline-variant cursor-pointer">
            <img src="https://lh3.googleusercontent.com/aida/ALJJyrCzV7hCiIw_mDmt2u00VYP4la-iUbk2bNDDleykUL816G_5Bl8Ey3n5Gop0PXu9wq31vsIMrXfWdpDB72IQS-QkWAd02uD_6XVeNDgsR7WMHCA2V8_CR93-7wo0J7FaGihLJ7Ri87YFiBtJ_oDv4PpNVQdEUSEMrYJGj6FoWqQ7aYntCEsVqYNaueKG8SM_WVsL1v8QaZRw26hQnTOJeg2ui8FTyyvQ_JY6vJJhm8z2p1WTyUzu1WkRGGs" alt="Coffee van" class="w-full h-12 object-cover" data-stitch-original-src="43541bce33737aa4===../../images/photo_coffee_van.jpg">
          </button>
          <button type="button" data-sample-src="../../images/photo_redwood_trail.jpg" data-sample-name="Redwood Trail" class="sample-thumb rounded overflow-hidden border border-light-outline-variant cursor-pointer">
            <img src="https://lh3.googleusercontent.com/aida/ALJJyrBuKp590Dhp5XXpiz1fv4xTjGML_1pmircH8D7piNBizuO3hyjZU1elT5gyvVScgzaG226MN6dNd07A_qnE8tvi7MXSJ6QsKwGXKipCQ1u4L7fBxQSPh941bOiIU6SIciaRtbkEjPOzgFAAIZqJ7fjm1EnqWqxEmcK3AwTchHBg6-RYHU6tNysJKPoGVBWDXLJBkO57Rp0nYjv9i8HVQcbAHTWdMFJk9QFycixDSVjaHfHSxTq6J3cW3c5RCpE" alt="Redwood trail" class="w-full h-12 object-cover" data-stitch-original-src="e73a91a2990cec1c===../../images/photo_redwood_trail.jpg">
          </button>
        </div>
      </article>
    </section>

    <!-- Step 3: Shake to Send -->
    <section class="flex flex-col gap-gutter-sm mt-auto">
      <article id="shake-card" class="rounded-md border border-light-outline-variant bg-light-surface-container-lowest p-gutter-lg shadow-sm flex flex-col items-center text-center gap-gutter-md">
        <div class="w-14 h-14 rounded-full bg-light-secondary-container text-light-on-secondary-container flex items-center justify-center">
          <span class="material-symbols-outlined text-headline-md" aria-hidden="true">vibration</span>
        </div>

        <div class="flex flex-col gap-gutter-xs">
          <h2 class="font-display text-display-lg-mobile text-light-on-surface" data-design-text-token="display-lg-mobile">Shake phone to send</h2>
          <p id="shake-status-text" class="font-body text-body-sm text-light-on-surface-variant text-pretty" data-design-text-token="body-sm">
            Motion sensor armed. Give your phone a quick shake—or tap below to test.
          </p>
        </div>

        <!-- Motion Intensity Bar -->
        <div class="w-full h-2 rounded-full bg-light-surface-container-high overflow-hidden">
          <div id="shake-meter" class="h-full w-1/6 rounded-full bg-accent transition-transform duration-shake-pulse ease-shake-pulse"></div>
        </div>

        <!-- Shake Sensitivity Settings -->
        <div class="w-full rounded border border-light-outline-variant bg-light-surface-container-low p-gutter-md flex flex-col gap-gutter-sm text-left">
          <div class="flex items-center justify-between gap-gutter-sm">
            <span class="font-label text-label-sm text-light-on-surface" data-design-text-token="label-sm">Shake sensitivity</span>
            <span id="sensitivity-readout" class="font-mono text-mono-sm text-light-primary tabular-nums" data-design-text-token="mono-sm">Balanced · 32 m/s²</span>
          </div>

          <div class="grid grid-cols-3 gap-gutter-xs p-gutter-xs rounded border border-light-outline-variant bg-light-surface-container">
            <button type="button" data-sensitivity-preset="gentle" data-threshold="22" class="sensitivity-preset px-gutter-sm py-gutter-xs rounded text-light-on-surface-variant font-label text-label-sm cursor-pointer">
              <span data-design-text-token="label-sm">Gentle</span>
            </button>
            <button type="button" data-sensitivity-preset="balanced" data-threshold="32" class="sensitivity-preset px-gutter-sm py-gutter-xs rounded bg-light-surface-container-lowest text-light-on-surface font-label text-label-sm shadow-sm cursor-pointer">
              <span data-design-text-token="label-sm">Balanced</span>
            </button>
            <button type="button" data-sensitivity-preset="firm" data-threshold="44" class="sensitivity-preset px-gutter-sm py-gutter-xs rounded text-light-on-surface-variant font-label text-label-sm cursor-pointer">
              <span data-design-text-token="label-sm">Firm</span>
            </button>
          </div>

          <label class="flex flex-col gap-gutter-xs">
            <div class="flex items-center justify-between">
              <span class="font-body text-body-sm text-light-on-surface-variant" data-design-text-token="body-sm">Light flick</span>
              <span class="font-body text-body-sm text-light-on-surface-variant" data-design-text-token="body-sm">Firm shake</span>
            </div>
            <input id="sensitivity-slider" type="range" min="18" max="50" value="32" aria-label="Shake sensitivity threshold" class="w-full accent-light-primary cursor-pointer">
          </label>
        </div>

        <!-- COMPONENT: button-with-icon -->
        <button id="shake-trigger-btn" data-component-id="button-with-icon" data-component-type="button" data-component-variant="with-icon" type="button" class="w-full inline-flex items-center justify-center gap-gutter-sm px-gutter-lg py-gutter-md rounded bg-light-primary text-light-on-primary font-label text-label-lg hover:bg-light-primary-container focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary active:scale-95 transition-transform duration-state-change ease-state-change cursor-pointer">
          <span class="material-symbols-outlined text-title-md" aria-hidden="true">send_to_mobile</span>
          <span id="shake-btn-label" data-design-text-token="label-lg">Simulate shake to send</span>
        </button>
      </article>
    </section>

  </div>

  <script data-stitch-original-script="e79133b218986386===../../images/photo_big_sur.jpg">
    (function () {
      const pairTabs = document.querySelectorAll('.pair-tab');
      const pairPanels = document.querySelectorAll('.pair-panel');
      const choosePhotoBtn = document.getElementById('choose-photo-btn');
      const fileInput = document.getElementById('photo-file-input');
      const previewImg = document.getElementById('mobile-preview-img');
      const photoName = document.getElementById('mobile-photo-name');
      const sampleThumbs = document.querySelectorAll('.sample-thumb');
      const shakeCard = document.getElementById('shake-card');
      const shakeMeter = document.getElementById('shake-meter');
      const shakeStatusText = document.getElementById('shake-status-text');
      const shakeBtn = document.getElementById('shake-trigger-btn');
      const shakeBtnLabel = document.getElementById('shake-btn-label');

      let currentPhoto = {
        src: 'https://lh3.googleusercontent.com/aida/ALJJyrC717zg8wHlayvS9dHJUng56vJDDVhgEK_wCaW2SDJGQWuT0Ldqt6dm-h_vZmLDXh4a4lqvIiRY1Ch1npeds_5eShFSHCx6IVCUOt7fyH-PBQMpuzOwdzWt30cPrD2GN34zDopYkUNBX-FDPMUbBoPG12s_X5jh1qzobz7ZQY3Sd_utHDfaLSCjBSfaTaJz1BaqArfadChlAT3MekxaE9Q69oyeTgiNGabAA60Zr2OxQZKCvlxWoA',
        title: 'Big Sur Coastline'
      };

      pairTabs.forEach(function (tab) {
        tab.addEventListener('click', function () {
          pairTabs.forEach(function (t) {
            t.classList.remove('bg-light-surface-container-lowest', 'text-light-on-surface', 'shadow-sm');
            t.classList.add('text-light-on-surface-variant');
          });
          tab.classList.add('bg-light-surface-container-lowest', 'text-light-on-surface', 'shadow-sm');
          tab.classList.remove('text-light-on-surface-variant');

          pairPanels.forEach(function (p) { p.hidden = true; });
          const target = document.getElementById('panel-' + tab.dataset.pairTab);
          if (target) target.hidden = false;
        });
      });

      choosePhotoBtn.addEventListener('click', function () {
        fileInput.click();
      });

      fileInput.addEventListener('change', function (e) {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const objectUrl = URL.createObjectURL(file);
        currentPhoto = { src: objectUrl, title: file.name.replace(/\.[^.]+$/, '') };
        previewImg.src = objectUrl;
        photoName.textContent = currentPhoto.title;
      });

      sampleThumbs.forEach(function (thumb) {
        thumb.addEventListener('click', function () {
          sampleThumbs.forEach(function (t) {
            t.classList.remove('border-2', 'border-light-primary');
            t.classList.add('border', 'border-light-outline-variant');
          });
          thumb.classList.remove('border', 'border-light-outline-variant');
          thumb.classList.add('border-2', 'border-light-primary');

          currentPhoto = { src: thumb.dataset.sampleSrc, title: thumb.dataset.sampleName };
          previewImg.src = currentPhoto.src;
          photoName.textContent = currentPhoto.title;
        });
      });

      function triggerShakeSend() {
        shakeCard.classList.remove('animate-phone-shake');
        void shakeCard.offsetWidth;
        shakeCard.classList.add('animate-phone-shake');

        shakeMeter.style.width = '100%';
        shakeStatusText.textContent = 'Beamed "' + currentPhoto.title + '" to Living Room MacBook!';
        shakeBtnLabel.textContent = 'Sent! Shake again';

        try {
          const channel = new BroadcastChannel('snapshake_482910');
          channel.postMessage({
            type: 'PHOTO_SHAKEN',
            src: currentPhoto.src,
            title: currentPhoto.title,
            meta: "Beamed via shake · Maya's iPhone · Just now"
          });
        } catch (e) {}

        setTimeout(function () {
          shakeMeter.style.width = '16.6667%';
          shakeBtnLabel.textContent = 'Simulate shake to send';
        }, 2000);
      }

      shakeBtn.addEventListener('click', triggerShakeSend);

      // Real accelerometer shake detection for mobile browsers
      let shakeThreshold = 32;
      const sensitivityPresets = document.querySelectorAll('.sensitivity-preset');
      const sensitivitySlider = document.getElementById('sensitivity-slider');
      const sensitivityReadout = document.getElementById('sensitivity-readout');

      function updateSensitivity(val) {
        shakeThreshold = Number(val);
        sensitivitySlider.value = String(shakeThreshold);
        let label = 'Custom';
        if (shakeThreshold <= 25) label = 'Gentle';
        else if (shakeThreshold <= 37) label = 'Balanced';
        else label = 'Firm';
        sensitivityReadout.textContent = label + ' · ' + shakeThreshold + ' m/s²';

        sensitivityPresets.forEach(function (btn) {
          const isMatch = Number(btn.dataset.threshold) === shakeThreshold;
          if (isMatch) {
            btn.classList.add('bg-light-surface-container-lowest', 'text-light-on-surface', 'shadow-sm');
            btn.classList.remove('text-light-on-surface-variant');
          } else {
            btn.classList.remove('bg-light-surface-container-lowest', 'text-light-on-surface', 'shadow-sm');
            btn.classList.add('text-light-on-surface-variant');
          }
        });
      }

      sensitivityPresets.forEach(function (btn) {
        btn.addEventListener('click', function () {
          updateSensitivity(btn.dataset.threshold);
        });
      });

      sensitivitySlider.addEventListener('input', function (e) {
        updateSensitivity(e.target.value);
      });

      let lastShake = 0;
      if (typeof window !== 'undefined' && 'DeviceMotionEvent' in window) {
        window.addEventListener('devicemotion', function (event) {
          const acc = event.accelerationIncludingGravity;
          if (!acc) return;
          const total = Math.abs(acc.x || 0) + Math.abs(acc.y || 0) + Math.abs(acc.z || 0);
          const now = Date.now();
          if (total > shakeThreshold && now - lastShake > 1500) {
            lastShake = now;
            triggerShakeSend();
          }
        });
      }
      // Mobile room search & multi-device room joining
      const mobileRoomSearch = document.getElementById('mobile-room-search');
      const mobileRoomBtns = document.querySelectorAll('.mobile-room-btn');
      const connectionPillText = document.querySelector('#connection-pill span:last-child');
      const roomCodeInput = document.getElementById('room-code-input');

      if (mobileRoomSearch) {
        mobileRoomSearch.addEventListener('input', function (e) {
          const q = e.target.value.trim().toLowerCase();
          mobileRoomBtns.forEach(function (btn) {
            const name = (btn.dataset.roomName || '').toLowerCase();
            const code = (btn.dataset.roomCode || '').toLowerCase();
            btn.hidden = Boolean(q && !name.includes(q) && !code.includes(q));
          });
        });
      }

      mobileRoomBtns.forEach(function (btn) {
        btn.addEventListener('click', function () {
          const code = btn.dataset.roomCode;
          const name = btn.dataset.roomName;
          mobileRoomBtns.forEach(function (b) {
            b.classList.remove('border-light-primary', 'bg-light-surface-container-low');
            b.classList.add('border-light-outline-variant', 'bg-light-surface-container-lowest');
            const badge = b.querySelector('span:last-child');
            if (badge) badge.textContent = 'Join';
          });
          btn.classList.remove('border-light-outline-variant', 'bg-light-surface-container-lowest');
          btn.classList.add('border-light-primary', 'bg-light-surface-container-low');
          const activeBadge = btn.querySelector('span:last-child');
          if (activeBadge) activeBadge.textContent = 'Linked';

          if (connectionPillText) connectionPillText.textContent = 'Linked · ' + code;
          if (roomCodeInput) roomCodeInput.value = code;
          const hostLabel = document.querySelector('section:first-of-type > div:first-child > span');
          if (hostLabel) hostLabel.textContent = name;
        });
      });
    })();
  </script>


</body></html>
