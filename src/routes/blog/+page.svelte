<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Introducing the MB/s to Mbps Live Converter', 
      description: 'A simple, client-side tool for instant bidirectional conversion between Megabytes per second (MB/s) and Megabits per second (Mbps) with exact 5-decimal precision.' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'Why 1 MB/s Equals Exactly 8 Mbps', 
      description: 'Deep explanation of why network bandwidth (Mbps) and file transfer rates (MB/s) differ by a factor of 8 — understanding bits vs bytes is key.' 
    },
    { 
      href: '/blog/posts/post3', 
      title: 'How to Use the Converter: Real-Time Updates', 
      description: 'Step-by-step guide to typing in either field — see live updates in the opposite field instantly, with graceful handling of invalid inputs.' 
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Precision Matters: Five Decimal Places', 
      description: 'Explore how rounding to five decimals ensures high accuracy for practical networking calculations while avoiding floating-point artifacts.' 
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Common Misconceptions About Internet Speeds', 
      description: 'Why your 100 Mbps connection doesn’t give 100 MB/s downloads — clarifying the bit/byte confusion and real-world overhead factors.' 
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Practical Use Cases: Network Planning', 
      description: 'Real-life examples: estimating download times, comparing ISP plans to actual performance, and sizing storage backups.' 
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Understanding Decimal vs Binary Prefixes', 
      description: 'Why this tool uses standard decimal mega (base-10) conversion — and when binary mebi prefixes might appear in storage contexts.' 
    }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="Articles and guides explaining data rates and the MB/s to Mbps real-time converter." />
</svelte:head>

<div class="container py-5 blog-index" in:fly={{ y: 20, duration: 600 }}>
  <header class="blog-header text-center mb-5">
    <div class="badge-pill mb-3">Knowledge Base</div>
    <h1 class="display-5 fw-bold mb-3" style="color: var(--brand-blue);">AxelBase Insights</h1>
    <p class="text-muted mx-auto" style="max-width: 700px;">
      In-depth explanations and practical guides on understanding bandwidth units, 
      accurate conversion, and real-world networking scenarios.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 400, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card border-0 shadow-sm text-decoration-none h-100">
          <div class="card-body p-4 d-flex flex-column">
            <div class="category-tag mb-3">Networking</div>
            <h2 class="post-title h5 fw-bold mb-3">{post.title}</h2>
            <p class="post-description text-muted small mb-4">{post.description}</p>
            <div class="mt-auto">
              <span class="read-more fw-bold">Read Article 
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
              </span>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-index {
    padding-top: 3rem;
  }

  .badge-pill {
    display: inline-block;
    padding: 6px 16px;
    background: var(--brand-light);
    color: var(--brand-blue);
    border-radius: 50px;
    font-weight: 700;
    font-size: 0.85rem;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
  }

  .post-card {
    border-radius: 24px;
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    background: #ffffff;
  }

  .post-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 40px rgba(59, 131, 189, 0.15) !important;
  }

  .category-tag {
    font-size: 0.75rem;
    font-weight: 700;
    color: #94a3b8;
    text-transform: uppercase;
  }

  .post-title {
    color: #1e293b;
    line-height: 1.4;
    transition: color 0.3s;
  }

  .post-card:hover .post-title {
    color: var(--brand-blue);
  }

  .post-description {
    line-height: 1.6;
  }

  .read-more {
    color: var(--brand-blue);
    font-size: 0.9rem;
    display: flex;
    align-items: center;
    gap: 8px;
    transition: gap 0.3s;
  }

  .post-card:hover .read-more {
    gap: 12px;
  }

  /* Responsive tweaks */
  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>