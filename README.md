<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nature's Hidden Superpowers</title>
  <style>
    :root {
      --bg-color: #f4f7f5;
      --card-bg: #ffffff;
      --text-primary: #1a241e;
      --text-secondary: #4a5950;
      --accent: #1e6b4b;
      --accent-light: #e6f2ed;
      --border: #dce5df;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg-color);
      color: var(--text-primary);
      font-family: Georgia, "Times New Roman", serif;
      line-height: 1.85;
      -webkit-font-smoothing: antialiased;
    }

    .progress-bar {
      position: fixed;
      top: 0;
      left: 0;
      height: 4px;
      background: var(--accent);
      width: 0%;
      z-index: 100;
      transition: width 0.1s ease-out;
    }

    header {
      max-width: 820px;
      margin: 0 auto;
      padding: 4.5rem 1.5rem 2.75rem;
      border-bottom: 1px solid var(--border);
    }

    .eyebrow {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 0.85rem;
    }

    h1 {
      font-size: clamp(2.2rem, 5vw, 3.4rem);
      line-height: 1.15;
      font-weight: 700;
      letter-spacing: -0.02em;
      margin-bottom: 1.1rem;
      color: #111914;
    }

    .subtitle {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 1.08rem;
      color: var(--text-secondary);
      line-height: 1.65;
      max-width: 660px;
    }

    main {
      max-width: 820px;
      margin: 0 auto;
      padding: 1.5rem 1.5rem 5rem;
    }

    section {
      padding: 2.75rem 0;
      border-bottom: 1px solid var(--border);
    }

    section:last-of-type {
      border-bottom: none;
    }

    .section-tag {
      display: inline-block;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--accent);
      background: var(--accent-light);
      padding: 0.35rem 0.75rem;
      border-radius: 4px;
      margin-bottom: 1.25rem;
    }

    h2 {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 1.45rem;
      font-weight: 700;
      color: #111914;
      margin-bottom: 1.25rem;
      letter-spacing: -0.01em;
    }

    p {
      font-size: 1.15rem;
      color: var(--text-primary);
    }

    .highlights {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
      margin-top: 2rem;
    }

    .highlight-card {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1.25rem;
      box-shadow: 0 2px 12px rgba(0, 0, 0, 0.03);
    }

    .highlight-card strong {
      display: block;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 0.95rem;
      color: var(--accent);
      margin-bottom: 0.4rem;
    }

    .highlight-card span {
      display: block;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 0.88rem;
      line-height: 1.5;
      color: var(--text-secondary);
    }

    footer {
      max-width: 820px;
      margin: 0 auto;
      padding: 2.5rem 1.5rem;
      text-align: center;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 0.85rem;
      color: var(--text-secondary);
      border-top: 1px solid var(--border);
    }
  </style>
</head>
<body>

  <div class="progress-bar" id="progressBar"></div>

  <header>
    <div class="eyebrow">Biology &amp; Natural Wonders</div>
    <h1>Nature’s Hidden Superpowers</h1>
    <p class="subtitle">From bullet-speed punches and indestructible microscopic survivors to invisible sixth senses that are inspiring next-generation human technology.</p>
  </header>

  <main>
    <!-- Section 1 -->
    <section>
      <span class="section-tag">Part I &bull; Physical Feats</span>
      <h2>Biological Abilities Straight Out of Science Fiction</h2>
      <p>
        Extreme animal abilities captivate people because they showcase biological superpowers that sound like pure science fiction, proving that nature has engineered solutions far more advanced than human technology. Consider the mantis shrimp, a small marine crustacean equipped with club-like appendages that accelerate faster than a bullet from a twenty-two-caliber rifle, striking with enough force to boil the surrounding water in a flash of light and shatter aquarium glass, all while seeing the world through twelve to sixteen color receptors compared to the mere three found in human eyes. Equally astonishing are tardigrades, microscopic eight-legged creatures known as water bears that can survive conditions guaranteed to obliterate nearly any other living organism, including boiling temperatures, freezing near absolute zero, crushing deep-sea pressures, lethal doses of radiation, and even the airless vacuum of outer space, simply by expelling almost all the water from their bodies and curling into a dehydrated, indestructible state of suspended animation for decades until moisture returns. Beyond brute force and survival, other creatures bend the rules of sensory perception and biology in ways humans are only beginning to understand, such as the axolotl salamander’s ability to completely regenerate severed limbs, spinal cords, and even parts of its heart and brain without leaving a single scar, or the lyrebird’s uncanny vocal chords that can flawlessly mimic chainsaws, camera shutters, and car alarms after hearing them just a few times. Even creatures we think of as ordinary harbor hidden talents, like pigeons navigating hundreds of miles across unfamiliar territory by sensing Earth's magnetic field through specialized proteins in their eyes, or octopuses rewriting their own RNA on the fly to adapt their nervous systems to extreme temperature shifts while controlling eight independently thinking arms. Ultimately, exploring these extraordinary animal adaptations fascinates us because every species reveals an entirely different way of sensing, surviving, and interacting with the physical world, reminding us that reality is far stranger and more inventive than our own imaginations.
      </p>

      <div class="highlights">
        <div class="highlight-card">
          <strong>Mantis Shrimp</strong>
          <span>Strikes faster than a .22 caliber bullet and sees with up to 16 color receptors.</span>
        </div>
        <div class="highlight-card">
          <strong>Tardigrades</strong>
          <span>Survive outer space, radiation, and boiling heat by entering suspended animation.</span>
        </div>
        <div class="highlight-card">
          <strong>Axolotl &amp; Octopus</strong>
          <span>Regenerate organs scar-free or rewrite RNA on the fly to adapt to ocean temperatures.</span>
        </div>
      </div>
    </section>

    <!-- Section 2 -->
    <section>
      <span class="section-tag">Part II &bull; Hidden Senses</span>
      <h2>Perceiving Worlds Invisible to Humans</h2>
      <p>
        What makes these biological marvels even more intriguing is how animals have mastered sensory worlds that remain completely invisible and inaccessible to human beings. Bats and dolphins, for example, navigate pitch-black caves and murky ocean depths using biological sonar so precise that a dolphin can detect a tiny coin from over a hundred feet away and even see the skeletal structure of a fish hiding beneath the sand. Meanwhile, sharks and platypuses possess electroreception, a sixth sense that allows them to pick up the faint electrical pulses generated by the beating hearts and twitching muscles of hidden prey, effectively turning the surrounding water into a glowing radar map of life. On land, pit vipers and certain beetles hunt or seek out forest fires using specialized heat-sensing organs capable of detecting temperature changes as minuscule as a few thousandths of a degree, while migratory monarch butterflies and sea turtles rely on internal biological compasses tuned to the angle and intensity of Earth's magnetic field to travel thousands of miles across continents and open oceans without ever getting lost.
      </p>

      <div class="highlights">
        <div class="highlight-card">
          <strong>Biological Sonar</strong>
          <span>Dolphins detect small coins from 100+ feet away and see skeletons buried in sand.</span>
        </div>
        <div class="highlight-card">
          <strong>Electroreception</strong>
          <span>Sharks and platypuses detect the faint electrical signals of hidden prey's heartbeats.</span>
        </div>
        <div class="highlight-card">
          <strong>Magnetic Compasses</strong>
          <span>Monarch butterflies and sea turtles navigate thousands of miles using Earth's magnetic field.</span>
        </div>
      </div>
    </section>

    <!-- Section 3 -->
    <section>
      <span class="section-tag">Part III &bull; Biomimicry</span>
      <h2>Nature’s Blueprints for Future Science</h2>
      <p>
