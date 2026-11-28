<script setup>
import { skillGroups, technologies, approaches } from '../data/skills.js'
</script>
<template>
  <section id="skills" class="skills page-shell section-rule">
    <div class="section-top"><p class="eyebrow">03 / HOW I WORK</p><span class="section-index">PRACTICE &amp; CURIOSITY</span></div>
    <h2 class="section-heading"><span>SKILLS &amp;</span><span>EXPERTISE<span class="dot">.</span></span></h2>
    <div class="skills-grid">
      <div class="skill-list">
        <div v-for="group in skillGroups" :key="group.title" class="skill-group"><h3>{{ group.title }}</h3><div v-for="skill in group.skills" :key="skill" class="skill-row"><span>{{ skill }}</span><span class="skill-line"></span><span class="skill-mark">↗</span></div></div>
        <div class="skill-group tools"><h3>TOOLS</h3><div class="tech-list"><span v-for="tech in technologies" :key="tech">{{ tech }}</span></div></div>
      </div>
      <blockquote>“Building digital products that are useful, intuitive, and visually meaningful.”<span>— CARA SAYA BERKARYA</span></blockquote>
      <div class="approach-list"><article v-for="item in approaches" :key="item.mark" class="approach"><span class="approach-icon">{{ item.mark }}</span><div><h3>{{ item.title }}</h3><p>{{ item.text }}</p></div></article></div>
    </div>
  </section>
</template>
<style scoped>
.skills{padding-top:25px;padding-bottom:105px}.section-top{display:flex;justify-content:space-between;margin-bottom:53px}.section-top .eyebrow{margin:0}.section-index{font:9px var(--mono);letter-spacing:.1em;color:var(--muted)}.dot{color:var(--rust)}.skills-grid{display:grid;grid-template-columns:.9fr 1.1fr .9fr;gap:6%;margin-top:65px}.skill-group{margin-bottom:28px}.skill-group h3{font:9px var(--mono);letter-spacing:.12em;color:var(--rust);margin:0 0 13px}.skill-row{display:flex;align-items:center;gap:10px;border-bottom:1px solid var(--line);padding:7px 0;font-size:11px}.skill-line{flex:1;border-top:1px solid var(--line)}.skill-mark{color:var(--rust)}.tech-list{display:flex;flex-wrap:wrap;gap:7px}.tech-list span{font:9px var(--mono);border:1px solid var(--line);padding:5px 8px}blockquote{margin:0;font:italic 500 clamp(1.8rem,3.4vw,3.3rem)/1.2 var(--serif);letter-spacing:-.035em;align-self:center}blockquote span{display:block;margin-top:25px;font:8px var(--mono);font-style:normal;letter-spacing:.12em;color:var(--muted)}.approach-list{display:flex;flex-direction:column;gap:20px}.approach{display:flex;align-items:flex-start;gap:13px}.approach-icon{flex:0 0 38px;height:38px;border-radius:50%;background:var(--rust);color:var(--paper);display:grid;place-items:center;font:9px var(--mono)}.approach h3{font:500 18px var(--serif);margin:0 0 2px}.approach p{font-size:10px;color:var(--muted);line-height:1.6;margin:0}
@media(max-width:850px){.skills-grid{grid-template-columns:1fr 1fr;gap:35px 8%}.approach-list{grid-column:1/-1;display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.approach{gap:9px}.approach-icon{flex-basis:32px;height:32px}}
@media(max-width:560px){.skills{padding-bottom:75px}.section-top{margin-bottom:38px}.skills-grid{grid-template-columns:1fr;gap:28px;margin-top:37px}.approach-list{grid-column:auto;grid-template-columns:1fr;gap:16px}blockquote{font-size:2.1rem;border-left:2px solid var(--rust);padding-left:18px}.approach p{font-size:11px}}
</style>
