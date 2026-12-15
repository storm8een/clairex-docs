<script setup lang="ts">
const { data: snippet } = await useAsyncData('snippet-server-listen', () =>
  queryCollection('snippets').path('/snippets/quickstart').first()
)
</script>

<template>
  <div
    class="flex flex-col lg:flex-row items-start lg:items-center justify-between gap-10 lg:gap-12 px-6 py-12 sm:py-16 lg:py-20 max-w-6xl mx-auto bg-background"
  >
    <!-- headline -->
    <div class="flex flex-col gap-5 sm:gap-6 max-w-lg">
      <h1
        class="text-3xl sm:text-4xl lg:text-5xl font-bold text-foreground leading-tight"
      >
        <span class="text-primary">Ichika</span><br />
        The class-based web framework for Bun.
      </h1>
      <p class="text-lg text-muted-foreground leading-relaxed">
        Type once. Validate everywhere. No magic, just classes.
      </p>
      <p class="text-sm text-muted-foreground">
        Classes you instantiate. Types you declare. Validation that's built in.
      </p>
      <div class="flex flex-wrap gap-3 sm:gap-4 mt-2">
        <NuxtLink
          to="/docs/getting-started/introduction"
          class="px-5 py-2.5 rounded-md bg-primary text-primary-foreground text-sm font-medium hover:bg-primary-hover transition-colors"
        >
          Get Started
        </NuxtLink>
        <a
          href="https://github.com/yusuf-codes10/ichikax-core"
          target="_blank"
          class="px-5 py-2.5 rounded-md border border-border text-foreground text-sm font-medium hover:bg-accent transition-colors"
        >
          View on GitHub
        </a>
      </div>
    </div>

    <!-- image -->
    <!-- ! change to the div -->
    <!-- <div class="ichika-prose block w-full min-w-0 flex-1">
      <pre><code><span style="color: var(--secondary)">new</span> <span style="color: var(--foreground)">Ichika</span>(<span style="color: #F0C0B8">3000</span>)
  .<span style="color: var(--primary);">listen</span>();</code></pre>
    </div> -->
    <div v-if="snippet" class="ichika-prose w-full">
    <ContentRenderer :value="snippet" />
  </div>
    <!-- <div class="hidden lg:block shrink-0">
      <img
        src="/images/example.png"
        alt="ichikaX code example"
        class="w-120 h-auto rounded-lg shadow-lg border border-border"
      />
    </div> -->
  </div>
</template>
