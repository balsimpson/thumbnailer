<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

<script setup lang="ts">
const appConfig = useAppConfig()

useHead({
  title: appConfig.appName,
  meta: [
    { charset: "utf-8" },
    { name: "viewport", content: "width=device-width, initial-scale=1" },
    {
      name: "description",  
      content:
        appConfig.appDescription,
    },
    {
      name: "keywords",
      content:
        appConfig.appKeywords,
    },
    {
      property: "og:title",
      content: appConfig.appTwitterTitle,
    },
    { name: "theme-color", content: appConfig.appThemeColor as string },
    {
      property: "og:description",
      content:
        appConfig.appDescription,
    },
    { property: "og:image", content: appConfig.appFavicon as string },
    { property: "og:type", content: "website" },
    { name: "twitter:card", content: "summary" },
    {
      name: "twitter:title",
      content: appConfig.appTwitterTitle,
    },
    {
      name: "twitter:description",
      content:
      appConfig.appDescription,
    },
    { name: "twitter:image", content: appConfig.appFavicon as string },
  ],
  link: [
    { rel: "icon", type: "image/x-icon", href: appConfig.appFavicon as string },
    { rel: 'icon', type: 'image/png', href: appConfig.appIcon as string }
  ]
});

</script>

<!-- <style>
html,
body {
  background: linear-gradient(to bottom, #111827, #1f2937); /* from-gray-900 to-gray-800 */
  min-height: 100vh;
}
body::before {
  content: "";
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: env(safe-area-inset-top);
  background: linear-gradient(to bottom, #111827, #1f2937);
  z-index: 9999;
  pointer-events: none;
}
body::after {
  content: "";
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  height: env(safe-area-inset-bottom);
  background: linear-gradient(to bottom, #111827, #1f2937);
  z-index: 9999;
  pointer-events: none;
}
</style> -->