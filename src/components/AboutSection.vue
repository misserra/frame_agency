<template>
  <section id="about"
    class="px-4 md:px-32 py-8 md:py-8 flex flex-col md:grid md:grid-cols-[1fr_1fr] md:gap-16 md:items-center">
    <div class="relative z-10 bg-transparent py-8 md:pt-0 md:pr-0 md:py-12 md:-mr-48 md:self-start">
      <p
        class="font-merriweather font-light text-[1.6rem] md:text-[clamp(1.6rem,3.8vw,3rem)] leading-[1.35] md:leading-[1.1]">
        Frame — PR-агентство, работающее с модой, как с культурным высказыванием.
      </p>
      <ul class="mt-8 md:mt-10 space-y-2">
        <li v-for="item in services" :key="item"
          class="font-inter font-light text-base md:text-[clamp(1.2rem,2.5vw,1.5rem)] tracking-wide text-neutral-700">
          — {{ item }}
        </li>
      </ul>
    </div>

    <div class="hidden md:block relative h-125 -ml-14">
      <img src="/static/images/right_large.jpg" alt="" class="absolute inset-0 w-full h-full object-cover pl-48" />
      <img src="/static/images/left_small.jpg" alt="" class="absolute bottom-20 left-0 w-80 object-cover shadow-xl" />
    </div>

    <div class="md:hidden grid grid-cols-2 grid-rows-2 gap-2 h-96 mt-4">
      <img src="/static/images/right_large.jpg" alt="" class="col-span-1 row-span-2 w-full h-full object-cover" />
      <img src="/static/images/mobile_collage_tl.jpg" alt="" class="w-full h-full object-cover" />
      <img src="/static/images/left_small.jpg" alt="" class="w-full h-full object-cover" />
    </div>
  </section>
</template>

<script setup>
const services = [
  'Запуски коллекций',
  'Стратегия продвижения',
  'Повышение узнаваемости',
  'Долгосрочный бренд-имидж',
]
</script>
