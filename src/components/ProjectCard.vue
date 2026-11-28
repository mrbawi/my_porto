<script setup>
defineProps({ project: { type: Object, required: true } })
</script>
<template>
  <article class="project-card">
    <div class="preview" role="img" :aria-label="`Placeholder screenshot ${project.name}. Ganti dengan screenshot aplikasi asli.`">
      <span class="preview-top"><span>{{ project.name }}</span><span>{{ project.technology }}</span></span>
      <div class="preview-center"><span class="sun">◉</span><span class="preview-title">{{ project.name }}</span><span class="preview-note">SCREENSHOT PROYEK<br>GANTI DENGAN GAMBAR ASLI</span></div>
      <span class="preview-bottom">PROJECT {{ project.number }} / APP PREVIEW</span>
    </div>
    <div class="project-info">
      <div class="project-name"><span class="project-number">{{ project.number }} — {{ project.category }}</span><h3>{{ project.name }}</h3><p>{{ project.description }}</p>
        <ul class="features"><li v-for="feature in project.features" :key="feature">{{ feature }}</li></ul>
      </div>
      <div class="project-meta"><span class="tech-tag">{{ project.technology }}</span><dl><div><dt>PERAN</dt><dd>{{ project.role }}</dd></div><div><dt>DURASI</dt><dd>{{ project.duration }}</dd></div><div><dt>STATUS</dt><dd>{{ project.status }}</dd></div></dl><a class="project-link" :href="project.github" target="_blank" rel="noreferrer">LIHAT DI GITHUB <span>↗</span></a></div>
    </div>
  </article>
</template>
<style scoped>
.project-card{margin-top:58px}.preview{height:clamp(300px,42vw,520px);background:#e7e0d4;position:relative;overflow:hidden;padding:22px 25px;display:flex;flex-direction:column;justify-content:space-between;transition:background .35s}.project-card:hover .preview{background:#e2d8ca}.preview-top,.preview-bottom{display:flex;justify-content:space-between;font:9px var(--mono);letter-spacing:.09em;color:#71695f}.preview-center{height:80%;display:flex;flex-direction:column;align-items:center;justify-content:center;position:relative}.sun{position:absolute;font-size:clamp(150px,31vw,390px);line-height:1;color:rgba(185,99,77,.14)}.preview-title{position:relative;font:500 clamp(2rem,7.5vw,7rem)/.94 var(--serif);letter-spacing:-.06em;text-align:center}.preview-note{position:relative;margin-top:20px;font:8px/1.6 var(--mono);letter-spacing:.12em;text-align:center;color:var(--muted)}
.project-info{display:grid;grid-template-columns:1.5fr .75fr;gap:12%;padding:28px 0 0}.project-number{font:9px var(--mono);letter-spacing:.12em;color:var(--rust)}h3{font:500 clamp(2.4rem,5vw,4.8rem)/1.05 var(--serif);letter-spacing:-.045em;margin:10px 0 14px}.project-name p{max-width:610px;color:var(--muted);line-height:1.8;margin:0}.features{list-style:none;display:flex;flex-wrap:wrap;gap:8px 20px;padding:0;margin:17px 0 0;font:9px var(--mono);text-transform:uppercase;letter-spacing:.05em}.features li::before{content:'↗';color:var(--rust);margin-right:7px}.tech-tag{display:inline-block;padding:5px 10px;border:1px solid var(--rust);color:var(--rust);font:9px var(--mono);text-transform:uppercase;letter-spacing:.1em}.project-meta dl{margin:20px 0 18px}.project-meta dl div{display:flex;justify-content:space-between;gap:12px;padding:7px 0;border-bottom:1px solid var(--line)}dt{font:8px var(--mono);letter-spacing:.09em;color:var(--muted)}dd{margin:0;text-align:right;font-size:11px}.project-link{display:flex;justify-content:space-between;align-items:center;text-decoration:none;border-bottom:1px solid var(--ink);padding:9px 0;font:9px var(--mono);letter-spacing:.08em;transition:color .2s}.project-link span{font-size:18px;color:var(--rust);transition:transform .2s}.project-link:hover{color:var(--rust)}.project-link:hover span{transform:translate(3px,-3px)}
@media(max-width:768px){.project-card{margin-top:38px}.preview{height:340px}.project-info{gap:7%}}
@media(max-width:560px){.preview{height:270px;padding:15px}.preview-top,.preview-bottom{font-size:7px}.project-info{grid-template-columns:1fr;gap:25px}h3{font-size:3rem}.project-meta dl{margin-top:14px}}
</style>
