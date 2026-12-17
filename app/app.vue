<script setup lang="ts">
useHead({
  titleTemplate: (title) =>
    title
      ? `${title} · Ichika`
      : "Ichika",
});
</script>

<template>
  <div>
    <Navbar />
    <NuxtRouteAnnouncer />
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>
