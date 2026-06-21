<template>
  <section class="px-4 md:px-26 py-10 md:py-8">
    <h2 class="font-merriweather font-light text-[2rem] md:text-[clamp(2rem,4vw,3.875rem)] text-center mb-10 md:mb-16">Как мы работаем</h2>

    <div class="flex flex-col md:grid md:grid-cols-[5fr_6fr] md:gap-16 md:items-center">
      <img
        src="/static/images/third_screen.jpg"
        alt=""
        class="w-full h-72 md:relative md:bottom-5 md:w-100 md:h-130 object-cover mb-8 md:mb-0"
      />
      <div class="space-y-8 md:space-y-10">
        <div v-for="step in steps" :key="step.title">
          <h3 class="font-merriweather font-light text-[1.6rem] md:text-[clamp(2rem,3vw,2.8rem)] mb-2">{{ step.title }}</h3>
          <p class="font-inter font-normal text-sm md:text-[clamp(1rem,1.5vw,1.25rem)] tracking-wide text-neutral-600 leading-relaxed">{{ step.text }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const steps = [
  {
    title: 'Глубокий анализ',
    text: 'Анализ конкурентов, анализ целевой аудитории, разработка стратегии.',
  },
  {
    title: 'Запуск, отслеживание',
    text: 'Создание фото/видео-ряда, разработка контент-плана, коллаборации.',
  },
  {
    title: 'Медиа-присутствие',
    text: 'Работаем над интеграцией бренда в актуальную культурную и модную повестку, повышая его статус, авторитет и желательность.',
  },
]
</script>
