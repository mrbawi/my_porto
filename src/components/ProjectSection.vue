<script setup>
import ProjectCard from './ProjectCard.vue'
import { projects } from '../data/projects.js'
</script>
<template>
  <section id="projects" class="projects page-shell section-rule">
    <div class="section-top"><p class="eyebrow">02 / SELECTED WORK</p><p class="section-note">Pilihan karya yang menunjukkan proses belajar, kreativitas, dan pemecahan masalah.</p></div>
    <div class="heading-row"><h2 class="section-heading"><span>SELECTED</span><span>PROJECTS<span class="dot">.</span></span></h2><span class="work-count">{{ String(projects.length).padStart(2, '0') }} PROJECT</span></div>
    <ProjectCard v-for="project in projects" :key="project.number" :project="project" />
  </section>
</template>
<style scoped>
.projects{padding-top:25px;padding-bottom:100px}.section-top{display:flex;justify-content:space-between;align-items:flex-start}.section-top .eyebrow{margin:0}.section-note{max-width:270px;margin:0;color:var(--muted);font-size:12px;line-height:1.7}.heading-row{display:flex;justify-content:space-between;align-items:flex-end;margin-top:64px}.dot{color:var(--rust)}.work-count{font:9px var(--mono);letter-spacing:.1em;color:var(--muted);padding-bottom:6px}
@media(max-width:768px){.projects{padding-bottom:75px}.heading-row{margin-top:45px}}
@media(max-width:560px){.projects{padding-top:20px;padding-bottom:68px}.section-top{gap:12px;flex-direction:column}.section-top .eyebrow{font-size:8px}.section-note{max-width:310px;font-size:11px}.heading-row{align-items:flex-start;flex-direction:column;gap:14px;margin-top:34px}.heading-row .section-heading{font-size:clamp(2.7rem,12vw,4.1rem)}.work-count{align-self:flex-end;padding:0;font-size:7px}}
</style>
