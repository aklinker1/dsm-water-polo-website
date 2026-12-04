<script vapor lang="ts">
import ContentLayout from "../layouts/ContentLayout.vue";
</script>

<template>
  <ContentLayout class="min-h-[70vh]" title="Waivers">
    <p>
      To participate in one of our practices, tournaments, or other events, you
      must fill out our
      <strong>Waiver</strong> and <strong>Code of Conduct</strong> yearly.
    </p>
    <p>Click the links below to fill them out:</p>
    <div class="flex flex-col px-8 items-center gap-4">
      <a
        class="flex gap-4 p-8 bg-primary/0 hover:bg-primary/10 ring ring-primary/50 hover:ring-primary rounded w-full md:max-w-[50%] items-center transition"
        href="https://docuseal.com/d/BvUhy4ufdRoFPF"
        target="_blank"
      >
        <span class="block flex-1">I am an adult, 18 years or older</span>
        <i
          class="i-heroicons-arrow-right-16-solid block shrink-0 text-primary"
        />
      </a>
      <a
        class="flex gap-4 p-8 bg-primary/0 hover:bg-primary/10 ring ring-primary/50 hover:ring-primary rounded w-full md:max-w-[50%] items-center transition"
        href="https://docuseal.com/d/qW2qMxfTP7z2A5"
        target="_blank"
      >
        <span class="block flex-1"
          >I am the parent/legal guardian of a minor (17 years or younger)</span
        >
        <i
          class="i-heroicons-arrow-right-16-solid block shrink-0 text-primary"
        />
      </a>
    </div>
  </ContentLayout>
</template>
