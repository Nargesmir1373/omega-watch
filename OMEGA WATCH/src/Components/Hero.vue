<script setup>
import heroVideo from '@/assets/video/HP_SE_007FirstLight_16x9_1920x1080_webedit_16x9-1920x1080-Q29.mp4'
</script>

<template>
  <section class="hero">
    <video
      :src="heroVideo"
      autoplay
      muted
      loop
      playsinline
      class="w-full h-screen object-cover"
    ></video>
  </section>
</template>
