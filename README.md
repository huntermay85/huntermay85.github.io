<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mayberry Christmas Light Show</title>

  <!-- Google Fonts: Inter & Material Symbols Rounded -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@24,500,1,0&display=swap"
    rel="stylesheet"
  />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    :root {
      --md-primary: #0f3d2e;      /* Festive Evergreen */
      --md-primary-light: #165440;
      --md-crimson: #b3261e;      /* Festive Crimson */
      --md-crimson-hover: #8f1d17;
      --md-gold: #f5c542;         /* Warm Gold */
      --md-surface: #f8f9f7;      /* Light Clean Surface */
      --md-card: #ffffff;
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: var(--md-surface);
      color: #1c2420;
      margin: 0;
      overflow-x: hidden;
    }

    .material-symbols-rounded {
      font-variation-settings: 'FILL' 1, 'wght' 500, 'GRAD' 0, 'opsz' 24;
      vertical-align: middle;
      line-height: 1;
    }

    /* Background falling snow canvas */
    #snowCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 5;
      transition: opacity 0.35s ease;
    }

    #snowCanvas.snow-hidden {
      opacity: 0;
    }

    /* Festive Hero Background */
    .hero-bg {
      background:
        radial-gradient(circle at 18% 22%, rgba(245, 197, 66, 0.18), transparent 44%),
        radial-gradient(circle at 82% 28%, rgba(179, 38, 30, 0.25), transparent 46%),
        linear-gradient(155deg, #0b2e23 0%, #0f3d2e 55%, #0b291f 100%);
    }

    /* Subtle festive divider bar */
    .lights-divider {
      height: 4px;
      background: linear-gradient(
        90deg,
        #b3261e 0%,
        #f5c542 25%,
        #1e7a5c 50%,
        #f5c542 75%,
        #b3261e 100%
      );
    }

    /* Material Design 3 Elevated Cards */
    .m3-card {
      background-color: var(--md-card);
      border-radius: 24px;
      border: 1px solid rgba(15, 61, 46, 0.08);
      box-shadow: 0 4px 20px rgba(15, 23, 42, 0.05), 0 1px 3px rgba(15, 23, 42, 0.04);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .m3-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 28px rgba(15, 61, 46, 0.1), 0 2px 6px rgba(15, 23, 42, 0.05);
    }

    /* Responsive 16:9 YouTube wrapper */
    .video-aspect {
      position: relative;
      width: 100%;
      padding-top: 56.25%;
      border-radius: 20px;
      overflow: hidden;
      background-color: #0f172a;
      box-shadow: 0 14px 34px rgba(15, 23, 42, 0.18);
    }

    .video-aspect iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: 0;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toggleable Falling Snow Canvas -->
  <canvas id="snowCanvas" aria-hidden="true"></canvas>

  <!-- Sticky Top App Bar -->
  <header class="sticky top-0 z-30 bg-[#0f3d2e]/95 backdrop-blur-md text-white border-b border-white/10">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
      <a href="#top" class="flex items-center gap-2.5 font-bold tracking-tight text-base sm:text-lg truncate">
        <span class="w-9 h-9 rounded-full bg-[#f5c542]/20 text-[#f5c542] flex items-center justify-center shrink-0">
          <span class="material-symbols-rounded text-xl">lightbulb</span>
        </span>
        <span class="truncate">Mayberry Christmas Light Show</span>
      </a>

      <div class="flex items-center gap-2 sm:gap-5 shrink-0">
        <nav class="hidden md:flex items-center gap-5 text-sm font-medium text-white/90">
          <a href="#info" class="hover:text-[#f5c542] transition-colors">Show Info</a>
          <a href="#videos" class="hover:text-[#f5c542] transition-colors">Watch Playlist</a>
          <a href="#support" class="hover:text-[#f5c542] transition-colors">Updates &amp; Support</a>
        </nav>

        <!-- Snow On / Off Toggle Button -->
        <button
          id="snowToggle"
          type="button"
          aria-pressed="true"
          class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-full text-xs sm:text-sm font-semibold bg-white/15 hover:bg-white/25 border border-white/20 text-white transition-all cursor-pointer"
        >
          <span class="material-symbols-rounded text-base text-[#f5c542]">ac_unit</span>
          <span id="snowToggleText">Snow On</span>
        </button>
      </div>
    </div>
  </header>

  <main id="top" class="flex-1 relative z-10">

    <!-- Hero Section -->
    <section class="hero-bg text-white relative">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 py-20 sm:py-24 text-center">
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/10 border border-white/15 text-[#f5c542] text-xs sm:text-sm font-semibold mb-6">
          <span class="material-symbols-rounded text-base">radio</span>
          <span>Tune to 106.5 FM • 6:00 PM – 10:00 PM</span>
        </div>

        <h1 class="text-4xl sm:text-5xl md:text-6xl font-extrabold tracking-tight leading-tight mb-5">
          Mayberry Christmas Light Show
        </h1>

        <p class="text-lg sm:text-xl text-white/85 max-w-2xl mx-auto leading-relaxed">
          Pull up, tune your radio to 106.5 FM, and enjoy 9,022 lights synchronized to 73 songs and movie bits.
        </p>

        <!-- Centered Top Action Buttons -->
        <div
          style="display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 16px; width: 100%; margin: 24px auto 0; text-align: center;"
        >
          <a
            href="https://mayberrychristmaslightshow.remotefalcon.com/remote-falcon"
            target="_blank"
            rel="noopener noreferrer"
            style="display: inline-flex; align-items: center; justify-content: center; height: 48px; padding: 0 24px; border-radius: 999px; background-color: #b3261e; color: #ffffff; font-weight: 600; font-size: 15px; text-decoration: none; gap: 8px; box-shadow: 0 6px 18px rgba(0, 0, 0, 0.22);"
          >
            <span class="material-symbols-rounded text-xl">queue_music</span>
            <span>Request a Song</span>
            <span class="material-symbols-rounded text-lg">open_in_new</span>
          </a>

          <a
            href="https://www.buymeacoffee.com/huntermaybg"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Buy Me A Coffee"
            style="display: inline-flex; align-items: center; justify-content: center; height: 48px; line-height: 0; border-radius: 12px; overflow: hidden; box-shadow: 0 6px 18px rgba(0, 0, 0, 0.22);"
          >
            <img
              src="https://cdn.buymeacoffee.com/buttons/v2/default-red.png"
              alt="Buy Me A Coffee"
              style="height: 48px; width: auto; max-width: none; display: block;"
            />
          </a>
        </div>
      </div>
      <div class="lights-divider"></div>
    </section>

    <!-- Show Info Cards Grid -->
    <section id="info" class="max-w-6xl mx-auto px-4 sm:px-6 py-16 sm:py-20">
      <div class="text-center max-w-2xl mx-auto mb-12">
        <span class="inline-block text-xs font-bold uppercase tracking-widest text-[#b3261e] mb-2">
          Plan Your Visit
        </span>
        <h2 class="text-3xl sm:text-4xl font-bold text-[#1c2420] tracking-tight">
          Show Information
        </h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- Radio Station Card -->
        <article class="m3-card p-7 flex items-start gap-5">
          <div class="w-14 h-14 rounded-2xl bg-[#b3261e]/10 text-[#b3261e] flex items-center justify-center shrink-0">
            <span class="material-symbols-rounded text-3xl">radio</span>
          </div>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider text-[#b3261e] mb-1">Radio Station</p>
            <h3 class="text-2xl font-bold text-[#1c2420] mb-2">106.5 FM</h3>
            <p class="text-slate-600 leading-relaxed">
              Tune your car radio to <strong>106.5 FM</strong> once you arrive to hear the music and movie bits synced with the lights.
            </p>
          </div>
        </article>

        <!-- Hours of Operation Card -->
        <article class="m3-card p-7 flex items-start gap-5">
          <div class="w-14 h-14 rounded-2xl bg-[#0f3d2e]/10 text-[#0f3d2e] flex items-center justify-center shrink-0">
            <span class="material-symbols-rounded text-3xl">schedule</span>
          </div>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider text-[#0f3d2e] mb-1">Hours of Operation</p>
            <h3 class="text-2xl font-bold text-[#1c2420] mb-2">6:00 PM – 10:00 PM</h3>
            <p class="text-slate-600 leading-relaxed">
              Stop by nightly during show hours throughout the holiday season to enjoy the display from your vehicle.
            </p>
          </div>
        </article>

        <!-- Show Highlights Card -->
        <article class="m3-card p-7 flex items-start gap-5">
          <div class="w-14 h-14 rounded-2xl bg-[#f5c542]/25 text-[#9a7200] flex items-center justify-center shrink-0">
            <span class="material-symbols-rounded text-3xl">auto_awesome</span>
          </div>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider text-[#9a7200] mb-1">Show Highlights</p>
            <h3 class="text-2xl font-bold text-[#1c2420] mb-2">9,022 Lights • 73 Songs &amp; Movie Bits</h3>
            <p class="text-slate-600 leading-relaxed">
              Enjoy a full lineup of synchronized sequences plus interactive song requests via Remote Falcon.
            </p>
          </div>
        </article>

        <!-- Interactive Song Requests Card -->
        <article class="m3-card p-7 flex items-start gap-5">
          <div class="w-14 h-14 rounded-2xl bg-[#0f3d2e] text-[#f5c542] flex items-center justify-center shrink-0">
            <span class="material-symbols-rounded text-3xl">touch_app</span>
          </div>
          <div class="flex-1">
            <p class="text-xs font-bold uppercase tracking-wider text-[#0f3d2e] mb-1">Interactive Song Requests</p>
            <h3 class="text-2xl font-bold text-[#1c2420] mb-2">Remote Falcon</h3>
            <p class="text-slate-600 leading-relaxed mb-4">
              Choose what plays next right from your phone when you pull up to the show!
            </p>
            <a
              href="https://mayberrychristmaslightshow.remotefalcon.com/remote-falcon"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-[#0f3d2e] hover:bg-[#165440] text-white text-sm font-semibold transition-colors"
            >
              <span>Request a Song</span>
              <span class="material-symbols-rounded text-base">open_in_new</span>
            </a>
          </div>
        </article>
      </div>
    </section>

    <!-- Centered YouTube Playlist Section -->
    <section id="videos" class="bg-[#0f3d2e]/[0.04] border-y border-[#0f3d2e]/10 py-16 sm:py-20">
      <div class="max-w-6xl mx-auto px-4 sm:px-6">
        <div class="text-center max-w-2xl mx-auto mb-10">
          <span class="inline-block text-xs font-bold uppercase tracking-widest text-[#0f3d2e] mb-2">
            Watch Online
          </span>
          <h2 class="text-3xl sm:text-4xl font-bold text-[#1c2420] tracking-tight mb-3">
            YouTube Show Playlist
          </h2>
          <p class="text-slate-600">
            Watch recorded sequences directly below or open the full playlist on YouTube.
          </p>
        </div>

        <div class="mx-auto w-full" style="max-width: 920px;">
          <div class="video-aspect">
            <iframe
              src="https://www.youtube.com/embed/videoseries?list=PLEFcaiVj6NspHgbVyOWpigpOqhM6ehDGy"
              title="Mayberry Christmas Light Show YouTube Playlist"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
              allowfullscreen
              loading="lazy"
            ></iframe>
          </div>

          <div class="mt-8 text-center">
            <a
              href="https://youtube.com/playlist?list=PLEFcaiVj6NspHgbVyOWpigpOqhM6ehDGy"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-full bg-[#b3261e] hover:bg-[#8f1d17] text-white font-semibold shadow-md transition-colors"
            >
              <span class="material-symbols-rounded text-xl">smart_display</span>
              <span>Open Playlist on YouTube</span>
              <span class="material-symbols-rounded text-lg">open_in_new</span>
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- Updates & Support Panel -->
    <section id="support" class="max-w-5xl mx-auto px-4 sm:px-6 py-16 sm:py-20">
      <div class="m3-card p-8 sm:p-10 bg-gradient-to-br from-white to-[#0f3d2e]/[0.04]">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-center">
          <div class="md:col-span-2">
            <span class="inline-block text-xs font-bold uppercase tracking-widest text-[#b3261e] mb-2">
              Updates &amp; Support
            </span>
            <h2 class="text-2xl sm:text-3xl font-bold text-[#1c2420] mb-3">
              Stay Connected with the Show
            </h2>
            <p class="text-slate-600 leading-relaxed">
              Check our Facebook page for the latest show updates, schedule notes, and community posts. Please remember to dim your headlights and avoid blocking neighboring driveways while watching.
            </p>
          </div>

          <div class="md:col-span-1 flex md:justify-end">
            <a
              href="https://www.facebook.com/profile.php?id=100086976476270"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full md:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full bg-[#0f3d2e] hover:bg-[#165440] text-white font-semibold shadow-sm transition-colors text-center"
            >
              <span class="material-symbols-rounded text-xl">thumb_up</span>
              <span>Follow on Facebook</span>
              <span class="material-symbols-rounded text-base">open_in_new</span>
            </a>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- Clean Footer -->
  <footer class="bg-[#0f3d2e] text-white relative z-10">
    <div class="lights-divider"></div>
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-10 text-center">
      <p class="font-bold text-lg mb-1">Mayberry Christmas Light Show</p>
      <p class="text-sm text-white/80 mb-2">
        106.5 FM • 6:00 PM – 10:00 PM Daily
      </p>
      <p class="text-xs text-[#f5c542]/90">
        Tip: Use the “Snow On / Off” button in the top bar anytime to toggle the falling snow background.
      </p>
    </div>
  </footer>

  <!-- Minimal Toggleable Snow Script -->
  <script>
    (function () {
      const canvas = document.getElementById('snowCanvas');
      const toggleBtn = document.getElementById('snowToggle');
      const toggleText = document.getElementById('snowToggleText');

      if (!canvas || !canvas.getContext) return;

      const ctx = canvas.getContext('2d');
      let snowEnabled = true;
      let frameId = null;
      let width = 0;
      let height = 0;
      let flakes = [];

      function resize() {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
      }

      function initFlakes(count) {
        flakes = [];
        for (let i = 0; i < count; i++) {
          flakes.push({
            x: Math.random() * width,
            y: Math.random() * height,
            r: Math.random() * 2.5 + 1,
            sy: Math.random() * 0.9 + 0.35,
            sx: (Math.random() - 0.5) * 0.45,
            a: Math.random() * 0.5 + 0.25
          });
        }
      }

      function render() {
        if (!snowEnabled) {
          frameId = null;
          return;
        }

        ctx.clearRect(0, 0, width, height);

        for (let i = 0; i < flakes.length; i++) {
          const f = flakes[i];
          ctx.beginPath();
          ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(255, 255, 255, ${f.a})`;
          ctx.fill();

          f.y += f.sy;
          f.x += f.sx;

          if (f.y > height + f.r) {
            f.y = -f.r;
            f.x = Math.random() * width;
          }
          if (f.x > width + f.r) {
            f.x = -f.r;
          } else if (f.x < -f.r) {
            f.x = width + f.r;
          }
        }

        frameId = window.requestAnimationFrame(render);
      }

      window.addEventListener('resize', function () {
        resize();
        const count = window.innerWidth < 640 ? 45 : 75;
        if (Math.abs(flakes.length - count) > 15) {
          initFlakes(count);
        }
      });

      if (toggleBtn && toggleText) {
        toggleBtn.addEventListener('click', function () {
          snowEnabled = !snowEnabled;
          toggleBtn.setAttribute('aria-pressed', String(snowEnabled));
          toggleText.textContent = snowEnabled ? 'Snow On' : 'Snow Off';

          if (snowEnabled) {
            canvas.classList.remove('snow-hidden');
            if (frameId === null) render();
          } else {
            canvas.classList.add('snow-hidden');
            if (frameId !== null) {
              window.cancelAnimationFrame(frameId);
              frameId = null;
            }
            ctx.clearRect(0, 0, width, height);
          }
        });
      }

      resize();
      initFlakes(window.innerWidth < 640 ? 45 : 75);
      render();
    })();
  </script>
</body>
</html>
