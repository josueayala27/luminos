<template>
  <div id="loader-screen" style="clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);"
    class="flex items-center justify-center h-screen w-full bg-black fixed top-0 left-0 z-10">
    <NuxtImg v-for="item in [
      'woman_with_metallic_silver_tote_bag_orange_background.png',
      'oversized_black_graphic_tshirt_bucket_hat_gray_background.png',
      'black_fabric_keychain_orange_background.png',
      'woman_with_metallic_silver_tote_bag_orange_background.png',
      'oversized_black_graphic_tshirt_bucket_hat_gray_background.png',
      'black_fabric_keychain_orange_background.png'
    ]" :key="item" style="scale: 0;" class="absolute z-1 loader-image" provider="cloudflare"
      :src="`/${item}`" height="250" format="avif" />

    <div class="relative ">
      <h1 id="luminos-loader-text"
        class="font-sans font-black text-8xl leading-[.75] overflow-clip opacity-0 z-2 relative mix-blend-difference text-white">
        LUMINOS
      </h1>
      <p class="absolute top-0 -right-10 text-white font-medium text-lg w-9">{{ count }}
      </p>
    </div>
  </div>

  <div class="z-9 fixed top-0 left-0 h-28.75 w-full flex items-center justify-between px-6">
    <div></div>
    <div id="nav-items-container" class="flex gap-6 overflow-hidden">
      <p class="text-3xl font-bold nav-item translate-y-full">Shop</p>
      <p class="text-3xl font-bold nav-item translate-y-full">Bag (0)</p>
    </div>
  </div>

  <div class="relative z-0 pt-28.75 p-6 overflow-hidden text-[#da4f01]">
    <div>
      <h1 class="font-bold text-9xl overflow-hidden inline-block" id="fitty">
        LUMINOS
      </h1>
    </div>

    <div id="h-line" class="h-1.25 w-0 bg-[#da4f01]" />

    <div class="mt-6 grid grid-cols-3">
      <p>
        LUMINOS
      </p>
      <div class="flex flex-col gap-4">
        <p>WHY</p>
        <p>
          The Malla team builds things they'd actually wear. This store and signature collection is
          proof — real creativity, real obsession with apparel, no filler.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { gsap } from 'gsap';
import SplitText from 'gsap/SplitText';
import GSDevTools from 'gsap/GSDevTools';
import { CustomEase } from "gsap/CustomEase";
import fitty from 'fitty'

const count = ref('001');
const counter = { value: 1 }

onMounted(() => {
  gsap.registerPlugin(GSDevTools, SplitText, CustomEase);

  CustomEase.create("hop", "0.8, 0, 0.2, 1");
  CustomEase.create("hop2", "0.9, 0, 0.1, 1");

  fitty('#fitty');
  new SplitText("#luminos-loader-text", { type: "chars", charsClass: 'loader-text-char' });
  new SplitText("#fitty", { type: "chars", charsClass: 'fitty-text-char' });
  showLuminosText();
});

function showLuminosText() {
  const timeline = gsap.timeline({ id: 'Initial animation' });

  /**
   * Loader animations.
   */
  timeline.set('#luminos-loader-text', { opacity: 1 });
  timeline
    .to(counter, {
      value: 100,
      duration: 3,
      ease: 'hop2',
      onUpdate: () => {
        count.value = String(Math.round(counter.value)).padStart(3, '0')
      }
    })
    .addLabel('counter')
    .to('.loader-text-char', {
      y: '0%',
      stagger: {
        each: 0.2,
        from: 'random'
      },
      ease: 'hop2',
      delay: 0.5
    }, '<')
    .to('.loader-image', {
      scale: 1,
      stagger: 0.2,
      ease: 'hop',
      rotate: "random(-20, 20)",
    }, '<')
    .to('.loader-text-char', {
      y: '-100%',
      stagger: 0.1,
      ease: 'hop2'
    }, 'counter')
    .to('.loader-image', {
      scale: 0,
      rotate: 0,
      stagger: -0.1,
      ease: 'cubic-bezier(0.32, 0.72, 0, 1)',
      duration: .4
    }, '<')
    .addLabel('loader-out')
    .to('#loader-screen', {
      clipPath: "polygon(0% 0%, 100% 0%, 100% 0%, 0% 0%)",
      ease: 'hop2',
      duration: 1.5
    }, '-=0.5')
    .addLabel('loader-end')

  /**
   * Home animations.
   */
  timeline
    .to('.fitty-text-char', {
      y: '0%',
      stagger: {
        each: 0.2,
        from: 'random'
      },
      duration: 1.5,
      ease: 'hop2',
    }, '<-=.5')
    .to('#h-line', {
      width: '100%',
      ease: 'hop2',
      duration: 2
    }, '-=1.8')
    .to('.nav-item', {
      y: 0,
      stagger: .2,
      onComplete() {
        gsap.set('#nav-items-container', { overflow: 'visible' })
      },
    }, 'loader-end')

  timeline.play("loader-out");
}
</script>

<style>
.loader-text-char {
  transform: translateY(100%);
}

.fitty-text-char {
  transform: translateY(100%);
}
</style>