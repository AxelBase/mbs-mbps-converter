<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | MB/s ↔ Mbps Converter</title>
  <meta name="description" content="Read how the MB/s to Mbps Converter protects your privacy with a strict no-data-collection, fully client-side approach." />
  <meta property="og:title" content="Privacy Policy | MB/s ↔ Mbps Converter" />
  <meta property="og:description" content="Read how the MB/s to Mbps Converter protects your privacy with a strict no-data-collection, fully client-side approach." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 21, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>MB/s ↔ Mbps Converter</strong>, a simple, browser-based utility for real-time conversion between Megabytes per second and Megabits per second. We (“we,” “us,” or “our”) are deeply committed to user privacy. This entire tool operates <strong>exclusively client-side</strong> — meaning <strong>no data of any kind is ever collected, stored, transmitted, or logged by us</strong>. This Privacy Policy explains our zero-data-collection practices in clear detail.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>Because all calculations happen inside your browser, we do not and cannot access:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong>: names, email addresses, IP addresses, or any identifiers.</li>
      <li><strong>Usage or Analytics Data</strong>: visit timestamps, browser fingerprints, device types, geographic location, or session duration.</li>
      <li><strong>Input Data</strong>: the numbers you enter in the MB/s or Mbps fields are processed only locally and never leave your device.</li>
      <li><strong>Cookies or Tracking Technologies</strong>: we use <strong>no cookies</strong>, localStorage (beyond temporary session use by the browser), trackers, pixels, or analytics services.</li>
    </ul>
    <p>Your conversions remain <strong>100% private</strong> — even from us.</p>

    <h2>3. How the Tool Operates</h2>
    <p>When you use the converter:</p>
    <ul>
      <li>All math (×8 / ÷8) and formatting to five decimal places occur in JavaScript running on your device.</li>
      <li>No requests are made to any external server, API, or CDN beyond loading the static page assets.</li>
      <li>Browser features like clipboard copy (if implemented) or printing happen entirely locally.</li>
      <li>Any temporary values held during your session are discarded when you refresh or close the tab.</li>
    </ul>

    <h2>4. Third-Party Services</h2>
    <p>We do not partner with or embed any third-party services that collect data. If the site uses a CDN to deliver static files (CSS, JS, fonts), those requests are anonymous and contain no personal information. We do not include advertising, social plugins, or analytics scripts.</p>

    <h2>5. Data Security</h2>
    <p>Since we collect nothing, there is no data to secure on our end. We recommend you:</p>
    <ul>
      <li>Use a modern, updated browser with strong security settings.</li>
      <li>Avoid entering sensitive numbers in shared or public environments.</li>
      <li>Clear browser cache if concerned about temporary local data.</li>
    </ul>

    <h2>6. Children’s Privacy</h2>
    <p>This tool is not directed at children under 13. We do not knowingly process data from children.</p>

    <h2>7. International Users & Compliance</h2>
    <p>As no personal data is collected, the tool inherently complies with <strong>GDPR</strong>, <strong>CCPA/CPRA</strong>, <strong>POPIA</strong> (South Africa), and similar regulations that apply only when data processing occurs.</p>

    <h2>8. Changes to This Policy</h2>
    <p>We may revise this Privacy Policy occasionally. Updates will appear here with a new effective date. Continued use constitutes acceptance of changes.</p>

    <h2>9. Contact</h2>
    <p>For questions about this policy, please reach out via the contact form or email listed on the site (if provided).</p>

    <p class="italic-note">Our <strong>zero-data-collection model</strong> is the foundation of this tool. Thank you for trusting us with your conversions.</p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-secondary);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-secondary);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-primary);
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-primary);
  }
  .prose ul li::marker {
    color: var(--accent-primary);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>