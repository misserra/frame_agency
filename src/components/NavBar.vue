<template>
  <nav
    class="fixed top-0 left-0 right-0 z-50 flex items-center shadow-sm justify-between px-4 md:px-10 py-4 md:py-5 bg-[#ede9e9]/90 backdrop-blur-sm">
    <div class="flex items-center gap-10">
      <span class="font-merriweather font-light text-2xl md:text-3xl tracking-wide">Frame</span>
      <div class="hidden md:flex self-end gap-10">
        <a href="#about"
          class="font-inter font-normal text-base tracking-[0.12em] uppercase hover:opacity-60 transition-opacity">О
          нас</a>
        <a href="#services"
          class="font-inter font-normal text-base tracking-[0.12em] uppercase hover:opacity-60 transition-opacity">Услуги</a>
      </div>
    </div>

    <a href="#contact"
      class="hidden md:block bg-black text-white font-inter font-medium text-sm tracking-[0.12em] uppercase px-8 py-4 hover:bg-neutral-800 transition-colors">
      Заказать проект
    </a>

    <button class="flex md:hidden flex-col justify-center gap-2.5 w-10 h-10" @click="menuOpen = !menuOpen"
      aria-label="Меню">
      <span class="block w-10.5 h-0.5 bg-black transition-all duration-300"
        :class="{ 'rotate-45 translate-y-3': menuOpen }"></span>
      <span class="block w-10.5 h-0.5 bg-black transition-all duration-300" :class="{ 'opacity-0': menuOpen }"></span>
      <span class="block w-10.5 h-0.5 bg-black transition-all duration-300"
        :class="{ '-rotate-45 -translate-y-3': menuOpen }"></span>
    </button>
  </nav>

  <div v-if="menuOpen"
    class="fixed inset-0 z-40 bg-[#ede9e9] flex flex-col items-center justify-center gap-12 md:hidden">
    <a href="#about" @click="menuOpen = false"
      class="font-merriweather font-light text-4xl hover:opacity-60 transition-opacity">О нас</a>
    <a href="#services" @click="menuOpen = false"
      class="font-merriweather font-light text-4xl hover:opacity-60 transition-opacity">Услуги</a>
    <a href="#contact" @click="menuOpen = false"
      class="mt-4 bg-black text-white font-inter font-medium text-sm tracking-[0.12em] uppercase px-14 py-4 hover:bg-neutral-800 transition-colors">
      Заказать проект
    </a>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const menuOpen = ref(false)
</script>
