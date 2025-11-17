<template>
  <iframe
    width="560"
    height="315"
   src="https://www.youtube.com/embed/RhZZ0whiuT8?si=ZNhSWrRC-g-NmIF3" ${props.videoId}
    title="YouTube video player"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen
  ></iframe>
</template>

<script setup>
const props = defineProps({
  videoId: {
    type: Number,
    required: true,
  },
});
</script>