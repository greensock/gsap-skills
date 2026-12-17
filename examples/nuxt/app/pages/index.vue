<script setup>
import { onMounted, onUnmounted, ref } from "vue";

const { gsap, ScrollTrigger, lazyLoadPlugin } = useGSAP();

const heading = ref(null);
let ctx;
onMounted(async () => {
  const SplitText = await lazyLoadPlugin("SplitText");
  const target = heading.value;
  if (!target) return;

  ctx = gsap.context(() => {
    const split = SplitText.create(target, {
      type: "chars",
    });
    gsap.from(split.chars, {
      autoAlpha: 0,
      y: -50,
      xPercent: -100,
      rotation: -45,
      ease: "power1.inOut",
      stagger: {
        amount: 0.3,
      },
    });

    gsap.set(target, { autoAlpha: 1 });
  });
});

onUnmounted(() => {
  ctx && ctx.revert();
});
</script>

<template>
  <main>
    <h1 ref="heading">GSAP SplitText</h1>
  </main>
</template>

<style scoped>
  main {
    width: 100%;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', Arial, sans-serif;
    font-size: 18px;
  }

  main h1 {
    opacity: 0;
    visibility: hidden;
  }
</style>