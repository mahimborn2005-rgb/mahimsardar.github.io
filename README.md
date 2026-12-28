<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ANIMA — Futuristic VR Equipment, Gaming Tools &amp; Digital Gadgets</title>
  <meta name="description" content="Explore ANIMA spatial computing headsets, pro haptic VR gaming gear, and holographic Anima digital gadgets." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="styles/main.css" />
</head>
<body data-page="home">
  <div id="global-header-mount"></div>

  <div class="promo-ribbon">
    Holiday Spatial Event: Get up to $300 trade-in credit toward Anima Vision X1 + code <strong>ANIMA10</strong> for 10% off.
    <a href="configure.html?product=vision-x1">Shop now ›</a>
  </div>

  <main>
    <!-- Hero: Anima Vision X1 -->
    <section class="hero-stage">
      <div class="hero-ambient-grid"></div>
      <div class="hero-copy reveal">
        <span class="eyebrow">ANIMA Spatial Computing</span>
        <h1 class="display-xl gradient-text">Anima Vision X1</h1>
        <p class="lead">Dual 8K Micro-OLED optics fused inside aerospace titanium and laminated sapphire glass. Welcome to the spatial era.</p>
        <div class="btn-row center">
          <a href="vision.html" class="btn btn-glass">Learn more</a>
          <a href="configure.html?product=vision-x1" class="btn btn-primary">Buy — $2,499</a>
        </div>
      </div>
      <div class="hero-media reveal">
        <img src="assets/images/hero-vision-x1.jpg" alt="Anima Vision X1 spatial VR headset in obsidian titanium" />
      </div>
    </section>

    <!-- Full-bleed Light Band: Anima Optic Air -->
    <section class="apple-showcase-band band-light">
      <div class="container reveal">
        <span class="eyebrow eyebrow-light">Featherweight Mixed Reality</span>
        <h2 class="display-lg">Anima Optic Air</h2>
        <p class="lead" style="max-width:600px;margin:14px auto 26px;">290 grams of pure ceramic and brushed silver titanium. Wireless Wi-Fi 7 spatial streaming with zero tether.</p>
        <div class="btn-row center">
          <a href="vision.html#optic-air" class="btn btn-dark">Explore Optic Air</a>
          <a href="configure.html?product=optic-air" class="btn btn-outline-light">Buy — $1,199</a>
        </div>
      </div>
      <div class="band-media reveal">
        <img src="assets/images/optic-air.jpg" alt="Anima Optic Air ultra-light silver VR visor" />
      </div>
    </section>

    <!-- Full-bleed Dark Band: Anima Prism Core -->
    <section class="apple-showcase-band band-dark">
      <div class="container reveal">
        <span class="eyebrow">Digital Gadgets &amp; Holographic Anima</span>
        <h2 class="display-lg gradient-text-warm">Anima Prism Core</h2>
        <p class="lead" style="max-width:620px;margin:14px auto 26px;">A 360-degree crystal light-field chamber projecting living cyber-anime companions, voice intelligence, and ambient telemetry on your desk.</p>
        <div class="btn-row center">
          <a href="gadgets.html" class="btn btn-glass">Discover Anima Gadgets</a>
          <a href="configure.html?product=anima-prism" class="btn btn-primary">Buy — $699</a>
        </div>
      </div>
      <div class="band-media reveal">
        <img src="assets/images/anima-prism.jpg" alt="Anima Prism holographic crystal desk companion" />
      </div>
    </section>

    <!-- Interactive 3D Spatial Hardware Studio -->
    <section class="section-dark">
      <div class="container">
        <div class="section-header center reveal">
          <span class="eyebrow">Real-Time WebGL Hardware Studio</span>
          <h2 class="display-lg">Inspect every millimeter in 3D.</h2>
          <p class="lead">Drag to orbit 360°, switch hardware lines, swap titanium finishes, and trigger an exploded internal optical assembly.</p>
        </div>

        <div class="studio-3d-shell reveal" data-3d-shell data-model="vision" data-finish="obsidian">
          <div class="studio-3d-hud-top">
            <div class="hud-pill"><span class="hud-dot"></span> Interactive 3D Stage • Drag to Orbit</div>
            <div class="control-group" style="pointer-events:auto;">
              <button type="button" class="seg-btn active" data-model-btn="vision">Vision X1</button>
              <button type="button" class="seg-btn" data-model-btn="optic">Optic Air</button>
              <button type="button" class="seg-btn" data-model-btn="gaming">Gaming Blades</button>
              <button type="button" class="seg-btn" data-model-btn="prism">Anima Prism</button>
            </div>
          </div>

          <div class="studio-3d-canvas-wrap tall" data-3d-canvas></div>

          <div class="studio-3d-hud-bottom">
            <div class="control-group">
              <span class="control-label">Finish</span>
              <button type="button" class="swatch-dot active" data-finish-btn="obsidian" style="background:#202430;" title="Obsidian Titanium" aria-label="Obsidian Titanium"></button>
              <button type="button" class="swatch-dot" data-finish-btn="silver" style="background:#d8dee9;" title="Cyber Silver" aria-label="Cyber Silver"></button>
              <button type="button" class="swatch-dot" data-finish-btn="bronze" style="background:#8f7260;" title="Nebula Bronze" aria-label="Nebula Bronze"></button>
              <button type="button" class="swatch-dot" data-finish-btn="violet" style="background:#8b5cf6;" title="Vesper Violet" aria-label="Vesper Violet"></button>
            </div>

            <div class="control-group">
              <button type="button" class="seg-btn" data-explode-btn>Exploded View</button>
              <button type="button" class="seg-btn" data-wire-btn>X-Ray Wireframe</button>
              <button type="button" class="seg-btn" data-spin-btn>Auto-Spin</button>
              <button type="button" class="seg-btn" data-reset-btn>Reset View</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Bento Grid: Ecosystem Showcase -->
    <section class="section-tile-light">
      <div class="container">
        <div class="section-header reveal">
          <span class="eyebrow eyebrow-light">The ANIMA Ecosystem</span>
          <h2 class="display-lg">Built to work in spatial unison.</h2>
        </div>

        <div class="bento-grid">
          <article class="bento-card span-7 reveal">
            <div>
              <span class="eyebrow eyebrow-light">Gaming VR Tools</span>
              <h3 class="display-md">PulseGrip Exoskeleton &amp; Kinectra</h3>
              <p class="lead" style="margin-top:10px;">Per-finger pneumatic force feedback and 0.9ms ultra-wideband spatial tracking for competitive esports VR.</p>
              <div class="btn-row" style="margin-top:20px;">
                <a href="gaming.html" class="link-arrow">Explore Gaming Tools ›</a>
                <a href="configure.html?product=pulse-grip" class="link-arrow">Buy from $329 ›</a>
              </div>
            </div>
            <div class="bento-media">
              <img src="assets/images/gaming-pulsegrip.jpg" alt="PulseGrip haptic VR gaming gloves and controllers" />
            </div>
          </article>

          <article class="bento-card span-5 reveal">
            <div>
              <span class="eyebrow eyebrow-light">Neural Wearables</span>
              <h3 class="display-md">EchoLink &amp; ChronoDeck</h3>
              <p class="lead" style="margin-top:10px;">Open-ear titanium spatial audio cuffs paired with a 16-channel EMG gesture wrist deck.</p>
              <div class="btn-row" style="margin-top:20px;">
                <a href="gadgets.html" class="link-arrow">Explore Wearables ›</a>
              </div>
            </div>
            <div class="bento-media">
              <img src="assets/images/gadgets-wearables.jpg" alt="EchoLink neural earbuds and ChronoDeck wrist wearable" />
            </div>
          </article>

          <article class="bento-card span-6 reveal">
            <div>
              <span class="eyebrow eyebrow-light">Spatial Operating System</span>
              <h3 class="display-md">AnimaOS 3.0</h3>
              <p class="lead" style="margin-top:10px;">Zero-controller eye-and-gesture spatial canvas with native volumetric avatar rendering and 144Hz passthrough.</p>
              <div style="margin-top:18px;">
                <a href="anima-os.html" class="link-arrow">Dive into AnimaOS ›</a>
              </div>
            </div>
          </article>

          <article class="bento-card span-6 reveal">
            <div>
              <span class="eyebrow eyebrow-light">Side-by-Side Specs</span>
              <h3 class="display-md">Find your exact rig.</h3>
              <p class="lead" style="margin-top:10px;">Compare resolution, photon latency, haptic feedback, materials, and pricing across all 8 ANIMA products.</p>
              <div style="margin-top:18px;">
                <a href="compare.html" class="link-arrow">Compare All Models ›</a>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Horizontal Feature Reel -->
    <section class="section-obsidian" data-reel-wrap>
      <div class="container">
        <div class="reel-header reveal">
          <div>
            <span class="eyebrow">Engineering Benchmarks</span>
            <h2 class="display-lg">Numbers that bend reality.</h2>
          </div>
          <div class="reel-nav">
            <button type="button" class="circle-btn" data-reel-prev aria-label="Scroll left">‹</button>
            <button type="button" class="circle-btn" data-reel-next aria-label="Scroll right">›</button>
          </div>
        </div>

        <div class="reel-track reveal">
          <div class="reel-item">
            <span class="eyebrow">Micro-OLED Clarity</span>
            <div class="stat-metric gradient-text">27M px</div>
            <p class="lead" style="font-size:0.96rem;">Custom 4K-per-eye stacked OLED panels eliminate screen-door texture for razor-sharp spatial text.</p>
          </div>
          <div class="reel-item">
            <span class="eyebrow">Haptic Speed</span>
            <div class="stat-metric gradient-text">0.9 ms</div>
            <p class="lead" style="font-size:0.96rem;">Sub-millisecond UWB radio synchronizes PulseGrip finger tendons and Kinectra triggers effortlessly.</p>
          </div>
          <div class="reel-item">
            <span class="eyebrow">Volumetric Brightness</span>
            <div class="stat-metric gradient-text-warm">1,200 nits</div>
            <p class="lead" style="font-size:0.96rem;">Anima Prism projects luminous 3D holographic anime and AI companions visible in daylight rooms.</p>
          </div>
          <div class="reel-item">
            <span class="eyebrow">Chassis Alloy</span>
            <div class="stat-metric gradient-text">Grade 5</div>
            <p class="lead" style="font-size:0.96rem;">CNC-milled 100% recycled aerospace titanium frame wrapped around curved optical sapphire crystal.</p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <div id="global-footer-mount"></div>

  <script defer src="assets/vendor/three.min.js"></script>
  <script defer src="assets/vendor/OrbitControls.js"></script>
  <script defer src="assets/vendor/RoomEnvironment.js"></script>
  <script defer src="scripts/data.js"></script>
  <script defer src="scripts/spatial3d.js"></script>
  <script defer src="scripts/app.js"></script>
</body>
</html>
