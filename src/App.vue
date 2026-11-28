<script setup>
import { onMounted, onBeforeUnmount } from 'vue'
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import ProjectSection from './components/ProjectSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import AboutSection from './components/AboutSection.vue'
import AppFooter from './components/AppFooter.vue'

let sectionObserver

onMounted(() => {
  const sections = document.querySelectorAll('.reveal')
  if (!('IntersectionObserver' in window)) {
    sections.forEach((section) => section.classList.add('is-visible'))
    return
  }

  sectionObserver = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        sectionObserver.unobserve(entry.target)
      }
    })
  }, { threshold: 0.12 })

  sections.forEach((section) => sectionObserver.observe(section))
})

onBeforeUnmount(() => sectionObserver?.disconnect())
</script>

<template>
  <AppHeader />
  <main>
    <HeroSection />
    <ProjectSection class="reveal" />
    <SkillsSection class="reveal" />
    <AboutSection class="reveal" />
  </main>
  <AppFooter class="reveal" />
</template>
