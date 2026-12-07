<template>
  <!-- HLB-FORK: brand-logo — the HLB CBS Group South Africa wordmark at the
  foot of the sidebar, on the agent desk and the portal (app #109). Blue on the
  light theme, white on the dark one; both are transparent WebP from marketing.
  It shares the last row with the collapse button (AppSidebar's `brand` slot).
  Hidden when the sidebar is collapsed: the brand icon at the top stays.
  pb-2 matches px-2: the logo is taller than the row's button, so without it
  the gap below the logo is half the gap to its left. -->
  <div v-if="!isCollapsed" class="min-w-0 flex-1 px-2 pb-2 select-none">
    <img
      :src="logoBlue"
      :alt="__('HLB CBS Group South Africa')"
      class="hlb-wordmark hlb-wordmark-light"
      draggable="false"
    />
    <img
      :src="logoWhite"
      :alt="__('HLB CBS Group South Africa')"
      class="hlb-wordmark hlb-wordmark-dark"
      draggable="false"
    />
    <!-- HLB-FORK: brand-logo — the running build under the logo (app #227). -->
    <p
      v-if="build.data?.build"
      class="mt-1 truncate text-xs text-ink-gray-5 select-text"
      :title="__('Build {0}', [build.data.build])"
    >
      {{ __("Build {0}", [build.data.build]) }}
    </p>
  </div>
</template>

<script setup lang="ts">
import logoBlue from "@/assets/hlb/hlb-logo-blue.webp";
import logoWhite from "@/assets/hlb/hlb-logo-white.webp";
import { __ } from "@/translation";
import { createResource } from "frappe-ui";

defineProps<{ isCollapsed: boolean }>();

const build = createResource({
  url: "company_helpdesk.api.build_info",
  method: "GET",
  cache: "hlb-build-info",
  auto: true,
});
</script>

<style>
.hlb-wordmark {
  display: block;
  width: 100%;
  max-width: 9rem;
  height: auto;
}
.hlb-wordmark-dark {
  display: none;
}
[data-theme="dark"] .hlb-wordmark-light {
  display: none;
}
[data-theme="dark"] .hlb-wordmark-dark {
  display: block;
}
</style>
