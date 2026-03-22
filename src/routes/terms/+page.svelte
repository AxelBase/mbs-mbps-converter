<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | MB/s ↔ Mbps Converter</title>
  <meta name="description" content="Review the terms governing use of the free, client-side MB/s to Mbps Converter utility." />
  <meta property="og:title" content="Terms and Conditions | MB/s ↔ Mbps Converter" />
  <meta property="og:description" content="Review the terms governing use of the free, client-side MB/s to Mbps Converter utility." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 21, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>MB/s ↔ Mbps Converter</strong> (the “Service”), you agree to be bound by these Terms and Conditions (“Terms”). If you do not agree, do not use the Service. These Terms form a legally binding agreement between you and the operator of this static, client-side utility.</p>

    <h2>2. Description of Service</h2>
    <p>The Service is a <strong>free, browser-based tool</strong> that performs real-time conversion between Megabytes per second (MB/s) and Megabits per second (Mbps) using the exact factor of 8. All processing occurs locally in your browser. <strong>No account, login, or personal data is required or collected</strong>.</p>

    <h2>3. Permitted Use</h2>
    <p>You may use the Service for:</p>
    <ul>
      <li>Personal, educational, or professional reference purposes</li>
      <li>Estimating network performance, download/upload times, or file transfer rates</li>
      <li>Any lawful, non-commercial or commercial purpose that does not violate these Terms</li>
    </ul>

    <h2>4. Prohibited Use</h2>
    <p>You agree <strong>not to</strong>:</p>
    <ul>
      <li>Attempt to reverse-engineer, decompile, or extract the underlying JavaScript logic beyond what is normally visible in a browser</li>
      <li>Use the Service in any way that could overburden, disable, or impair the static hosting infrastructure</li>
      <li>Use automated scripts or bots to access or scrape the Service in a manner that simulates excessive human usage</li>
      <li>Use the Service for illegal activities or to facilitate unlawful conduct</li>
    </ul>

    <h2>5. Accuracy & Reliability Disclaimer</h2>
    <p>The Service uses simple arithmetic (×8 / ÷8) with five-decimal-place formatting for clarity. Results are mathematically correct but <strong>not guaranteed</strong> to reflect real-world network conditions, which are affected by latency, packet loss, protocol overhead, ISP throttling, hardware limitations, and other variables. <strong>We provide no warranty</strong> regarding accuracy for any specific use case.</p>

    <h2>6. No Warranty & Limitation of Liability</h2>
    <p>The Service is provided “as is” and “as available” <strong>without warranties</strong> of any kind, express or implied. We are not liable for any indirect, incidental, special, consequential, or punitive damages arising from your use of or inability to use the Service — even if advised of the possibility of such damages. Our total liability shall not exceed the amount you paid us (which is zero).</p>

    <h2>7. Intellectual Property</h2>
    <p>The design, layout, text, and JavaScript logic are protected by copyright and other intellectual property laws. You may not reproduce, distribute, or create derivative works except for personal, non-commercial archiving or fair-use purposes.</p>

    <h2>8. Changes to Terms</h2>
    <p>We may update these Terms at any time. Continued use after changes constitutes acceptance of the revised Terms.</p>

    <h2>9. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the site operator is based, without regard to conflict-of-law principles.</p>

    <h2>10. Contact</h2>
    <p>For questions about these Terms, please use the contact method provided on the site (if available).</p>

    <p class="italic-note">Thank you for using our <strong>privacy-respecting, no-nonsense converter</strong>. We hope it serves you well.</p>
  </article>
</div>

<style>
  /* Identical style to Privacy page for consistency */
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