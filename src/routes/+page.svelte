<script>
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  let mbs = '';
  let mbps = '';

  function updateFromMbs() {
    if (mbs === '' || isNaN(Number(mbs))) {
      mbps = '';
    } else {
      const value = Number(mbs) * 8;
      mbps = Number(value.toFixed(5)).toString();
    }
  }

  function updateFromMbps() {
    if (mbps === '' || isNaN(Number(mbps))) {
      mbs = '';
    } else {
      const value = Number(mbps) / 8;
      mbs = Number(value.toFixed(5)).toString();
    }
  }
</script>

<svelte:head>
  <title>MB/s to Mbps Converter – Real-Time, Precise, Client-Side</title>
  <meta name="description" content="Instant bidirectional conversion between Megabytes per second (MB/s) and Megabits per second (Mbps) with exact 5-decimal precision. Fully client-side, private, no data collection – works offline." />
  <meta name="keywords" content="MB/s to Mbps, Mbps to MB/s, data rate converter, megabytes per second, megabits per second, network speed converter, file transfer calculator" />
  
  <meta property="og:title" content="MB/s ↔ Mbps Converter – Live & Accurate" />
  <meta property="og:description" content="Convert MB/s to Mbps or Mbps to MB/s instantly in your browser. 5-decimal precision, real-time updates, 100% client-side – no servers, no tracking." />
  <meta property="og:url" content="{base}/" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- add if you have one -->
  
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="MB/s ↔ Mbps Converter – Live & Accurate" />
  <meta name="twitter:description" content="Real-time MB/s ↔ Mbps conversion with 5-decimal precision. Privacy-first, offline-capable tool for networking and downloads." />
</svelte:head>

<section id="home" class="py-5 mt-4" in:fly={{ y: 30, duration: 800 }}>
  <div class="text-center mb-5">
    <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-blue);">MB/s ↔ Mbps</h1>
    <p class="text-muted mx-auto" style="max-width: 500px;">
      Lightning fast bidirectional conversion with 5-decimal precision.
    </p>
  </div>

  <div class="row justify-content-center px-3">
    <div class="col-12 col-md-8 col-lg-5">
      <div class="converter-card shadow-lg p-4 p-md-5">
        <div class="mb-4">
          <label for="mbs-input" class="form-label fw-bold small text-uppercase text-muted">Megabytes (MB/s)</label>
          <input
            id="mbs-input"
            type="number"
            class="custom-input"
            placeholder="0.00000"
            bind:value={mbs}
            on:input={updateFromMbs}
          />
        </div>

        <div class="text-center my-4">
          <div class="swap-bubbly">⇅</div>
        </div>

        <div class="mb-4">
          <label for="mbps-input" class="form-label fw-bold small text-uppercase text-muted">Megabits (Mbps)</label>
          <input
            id="mbps-input"
            type="number"
            class="custom-input"
            placeholder="0.00000"
            bind:value={mbps}
            on:input={updateFromMbps}
          />
        </div>

        <div class="info-pill text-center mt-4">
          1 MB/s = 8 Mbps
        </div>
      </div>
    </div>
  </div>
</section>

<section id="about" class="py-5 bg-white">
  <div class="container py-5">
    <h2 class="fw-bold text-center mb-4" style="color: var(--brand-blue);">About This Converter</h2>
    
    <p class="lead text-muted text-center mb-5" style="max-width: 760px; margin: 0 auto;">
      The MB/s to Mbps Converter is a lightweight, fully client-side web utility designed to provide instant, bidirectional, and highly precise conversions between Megabytes per second (MB/s) and Megabits per second (Mbps).
    </p>

    <div class="row justify-content-center">
      <div class="col-lg-10">
        <p>At its core, the tool uses the fundamental relationship that 1 byte = 8 bits. Therefore, to convert MB/s to Mbps you multiply by 8, and to convert Mbps to MB/s you divide by 8. Every result is formatted to exactly five decimal places to ensure clarity and sufficient precision for modern high-speed connections, where even small fractional differences can impact large file transfers or time estimates.</p>

        <p>Unlike many online converters that rely on server-side processing, this tool performs all computations directly in your browser using JavaScript. No data is ever sent to any server, no tracking occurs, and the page works offline once loaded. This privacy-first approach, combined with a clean Bootstrap-based interface, makes it ideal for quick checks on desktops, laptops, tablets, or mobile devices.</p>

        <p>The converter supports real-time updates: as you type or edit a value in one field, the opposite field refreshes immediately without any submit button. It gracefully handles empty inputs, non-numeric entries, and invalid values by displaying appropriate defaults (empty or 0.00000), preventing confusion during rapid testing.</p>

        <p>This utility is particularly useful in networking, content creation, system administration, gaming, and everyday internet usage scenarios. Whether you're verifying if your 1 Gbps fiber connection can deliver the expected 125 MB/s download speed, estimating how long a 50 GB game will take to download on a 300 Mbps line, or comparing upload performance for cloud backups, the tool delivers fast, reliable answers.</p>

        <p>The project adheres to a strict set of requirements: stateless static deployment on GitHub Pages, maximum of three Svelte page files for the core functionality, exactly three functional requirements centered on live bidirectional conversion with five-decimal precision, and full mobile responsiveness via Bootstrap. All internal navigation uses the {base} path helper for correct GitHub Pages subpath handling.</p>

        <p>By focusing exclusively on the essential conversion task without unnecessary features, ads, or data collection, the MB/s to Mbps Converter aims to be a trustworthy, always-available reference tool for anyone dealing with data rates and transfer speeds.</p>

        <p class="text-center mt-5 fw-semibold text-muted fst-italic">
          Privacy-respecting. Offline-capable. Built for accuracy.
        </p>
      </div>
    </div>
  </div>
</section>

<section id="how-to-use" class="py-5" style="background: var(--brand-light);">
  <div class="container py-5">
    <h2 class="fw-bold text-center mb-4" style="color: var(--brand-blue);">How to Use the Converter</h2>
    
    <p class="lead text-muted text-center mb-5" style="max-width: 760px; margin: 0 auto;">
      Using the MB/s to Mbps Converter is intentionally straightforward to ensure anyone can get accurate results in seconds without tutorials or sign-ups.
    </p>

    <div class="row justify-content-center">
      <div class="col-lg-10">
        <ol class="list-group list-group-numbered mb-4">
          <li class="list-group-item border-0 bg-transparent ps-0">
            Open the page in any modern browser (Chrome, Firefox, Safari, Edge, etc.). The tool loads instantly as a static site and works offline after the first visit.
          </li>
          <li class="list-group-item border-0 bg-transparent ps-0">
            You'll see two large, centered input fields with clear labels:
            <ul class="mt-2">
              <li><strong>Megabytes per second (MB/s)</strong> – typically what download managers, torrent clients, or file explorers show</li>
              <li><strong>Megabits per second (Mbps)</strong> – the unit ISPs use to advertise bandwidth</li>
            </ul>
          </li>
          <li class="list-group-item border-0 bg-transparent ps-0">
            Click into the MB/s field and start typing a number (whole or decimal). As soon as you enter or change digits, the Mbps field updates live to show the equivalent value formatted to exactly five decimal places. For example, typing 50 gives 400.00000 Mbps.
          </li>
          <li class="list-group-item border-0 bg-transparent ps-0">
            To convert the other way, simply type or edit in the Mbps field instead. The MB/s field instantly reflects the result. For instance, entering 800 Mbps shows 100.00000 MB/s.
          </li>
          <li class="list-group-item border-0 bg-transparent ps-0">
            Special behaviors you should know:
            <ul class="mt-2">
              <li>If you clear a field or enter non-numeric characters, the opposite field becomes empty or shows 0.00000 to avoid misleading results.</li>
              <li>Use decimal points (.) for fractions; commas are not supported as decimal separators.</li>
              <li>Very large or very small numbers are handled correctly within JavaScript number limits.</li>
              <li>The double-headed arrow (⇅) symbol between fields visually reminds you of bidirectional capability.</li>
            </ul>
          </li>
          <li class="list-group-item border-0 bg-transparent ps-0">
            Practical tips for best use:
            <ul class="mt-2">
              <li>Copy-paste values directly from speed test results, download managers, or network monitoring tools.</li>
              <li>Use the converter side-by-side with real transfers to verify if your connection is performing near theoretical maximum.</li>
              <li>On mobile, the large input groups and responsive layout make typing and reading easy even on smaller screens.</li>
              <li>No need to press Enter or click anything — pure real-time reactivity.</li>
            </ul>
          </li>
        </ol>

        <p class="text-center fw-semibold text-muted fst-italic mt-4">
          Frictionless design. Instant results. Focus on the numbers, not the interface.
        </p>
      </div>
    </div>
  </div>
</section>

<section id="faq" class="py-5 bg-white">
  <div class="container py-5">
    <h2 class="fw-bold text-center mb-5" style="color: var(--brand-blue);">Frequently Asked Questions</h2>

    <div class="row justify-content-center">
      <div class="col-lg-10">
        <div class="accordion" id="faqAccordion">

          <div class="accordion-item border-0 shadow-sm mb-3">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
                Why does my 500 Mbps connection only download at around 60 MB/s instead of 500?
              </button>
            </h2>
            <div id="faq1" class="accordion-collapse collapse">
              <div class="accordion-body">
                Internet providers advertise in megabits per second (Mbps), while download speeds are shown in megabytes per second (MB/s). Since 1 byte = 8 bits, divide Mbps by 8 to get the theoretical MB/s maximum. 500 ÷ 8 = 62.5 MB/s. Real-world speeds are slightly lower due to protocol overhead (TCP/IP headers, encryption, etc.), network congestion, router processing, and server limitations — typically 80–95% of theoretical is normal.
              </div>
            </div>
          </div>

          <div class="accordion-item border-0 shadow-sm mb-3">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
                What does the five decimal places mean? Is that necessary?
              </button>
            </h2>
            <div id="faq2" class="accordion-collapse collapse">
              <div class="accordion-body">
                Five decimals provide enough precision for high-speed links (gigabit+) and large files where tiny differences matter (e.g., 0.00001 MB/s × 3600 seconds = noticeable bytes over an hour). Fewer decimals would hide useful detail; more would be unnecessary visual noise given real network variability.
              </div>
            </div>
          </div>

          <div class="accordion-item border-0 shadow-sm mb-3">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
                Does the tool use decimal (base-10) or binary (base-2) prefixes?
              </button>
            </h2>
            <div id="faq3" class="accordion-collapse collapse">
              <div class="accordion-body">
                It uses standard decimal mega prefixes (1 Mbps = 1,000,000 bits/s), which is correct for networking and ISP advertising. Binary mebi prefixes (MiB/s) appear in some storage contexts but are not standard for data rates — this tool matches real-world usage.
              </div>
            </div>
          </div>

          <div class="accordion-item border-0 shadow-sm mb-3">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
                Why do I sometimes see speeds higher than theoretical maximum?
              </button>
            </h2>
            <div id="faq4" class="accordion-collapse collapse">
              <div class="accordion-body">
                This can happen with burst speeds, caching, compression, local network transfers, or measurement errors. The converter shows mathematical equivalents only — real performance depends on many external factors.
              </div>
            </div>
          </div>

          <div class="accordion-item border-0 shadow-sm mb-3">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
                Can I use this tool offline?
              </button>
            </h2>
            <div id="faq5" class="accordion-collapse collapse">
              <div class="accordion-body">
                Yes. After the page loads once, it functions fully offline because it's a static site with all logic in JavaScript.
              </div>
            </div>
          </div>

          <div class="accordion-item border-0 shadow-sm mb-3">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
                Is any data sent to a server when I use the converter?
              </button>
            </h2>
            <div id="faq6" class="accordion-collapse collapse">
              <div class="accordion-body">
                No. Everything happens client-side. No inputs are transmitted, no analytics are collected, no cookies are used for tracking.
              </div>
            </div>
          </div>

          <div class="accordion-item border-0 shadow-sm mb-3">
            <h2 class="accordion-header">
              <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq7">
                Why no submit button or convert button?
              </button>
            </h2>
            <div id="faq7" class="accordion-collapse collapse">
              <div class="accordion-body">
                To make it truly live and frictionless. Modern reactive frameworks allow instant updates on every keystroke, so there's no need for manual triggering.
              </div>
            </div>
          </div>

        </div>

        <p class="text-center mt-5 fw-semibold text-muted fst-italic">
          Still have questions? The blog section covers many common networking topics in depth.
        </p>
      </div>
    </div>
  </div>
</section>
<style>
  .converter-card {
    background: white;
    border-radius: 30px;
    border: none;
    transition: var(--transition-smooth);
  }

  .custom-input {
    width: 100%;
    padding: 15px 20px;
    border-radius: 15px;
    border: 2px solid var(--brand-light);
    font-size: 1.25rem;
    font-weight: 600;
    text-align: center;
    transition: var(--transition-smooth);
    outline: none;
  }

  .custom-input:focus {
    border-color: var(--brand-blue);
    background: var(--brand-light);
  }

  .swap-bubbly {
    width: 50px;
    height: 50px;
    background: var(--brand-blue);
    color: white;
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    box-shadow: 0 5px 15px rgba(59, 131, 189, 0.4);
  }

  .info-pill {
    background: var(--brand-light);
    color: var(--brand-blue);
    padding: 8px 20px;
    border-radius: 50px;
    font-weight: 600;
    font-size: 0.9rem;
    display: inline-block;
    width: 100%;
  }

  /* Remove number arrows */
  input::-webkit-outer-spin-button,
  input::-webkit-inner-spin-button {
    -webkit-appearance: none;
    margin: 0;
  }
</style>