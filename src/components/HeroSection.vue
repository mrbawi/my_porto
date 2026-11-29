<script setup>
import { onMounted, ref } from 'vue'

const portraitPath = '/images/ilham.png'
const hasPortrait = ref(false)

onMounted(async () => {
  try {
    const response = await fetch(portraitPath, { method: 'HEAD' })
    hasPortrait.value = response.ok
  } catch {
    hasPortrait.value = false
  }
})
</script>

<template>
  <section id="home" class="hero page-shell">
    <div class="hero-word" aria-label="Portfolio">PORTFOLIO<span class="hero-period">.</span></div>
    <div class="hero-grid">
      <div class="intro">
        <p class="eyebrow intro-label">HALO, SAYA <span>— 01 / INTRODUCTION</span></p>
        <h1>MUHAMAD<br><em>ILHAM</em></h1>
        <p class="role">FRONTEND DEVELOPER<br>&amp; MOBILE DEVELOPER</p>
        <p class="bio">Saya membangun pengalaman digital yang terasa jelas, bermanfaat, dan menyenangkan untuk digunakan. Berbasis di Bandung, saya terus belajar melalui setiap baris kode.</p>
        <p class="signature">Muhamad Ilham</p>
      </div>
      <div class="portrait-wrap">
        <span class="portrait-index">MI — PROFILE</span>
        <div class="portrait-disc"></div>
        <img v-if="hasPortrait" class="portrait-image" :src="portraitPath" alt="Foto profil Muhamad Ilham" />
        <div v-else class="portrait-placeholder" role="img" :aria-label="`Placeholder foto profil. Tambahkan foto di ${portraitPath}`">
          <span class="placeholder-frame"><span>MI</span><small>FOTO PROFIL<br>GANTI DENGAN FOTO ASLI</small></span>
        </div>
        <span class="location">BANDUNG · JAWA BARAT · INDONESIA</span>
        <span class="portrait-caption">FIG. 01 &nbsp; — &nbsp; MUHAMAD ILHAM</span>
      </div>
    </div>
    <div class="hero-bottom"><span>DESIGN WITH INTENTION. BUILD WITH CURIOSITY.</span><a href="#projects">SCROLL TO EXPLORE <span>↓</span></a></div>
  </section>
</template>

<style scoped>
.hero{padding-top:25px}.hero-word{position:relative;z-index:1;font:700 clamp(6rem,19.3vw,17.5rem)/.83 var(--display);letter-spacing:-.055em;white-space:nowrap;margin-left:-.045em}.hero-period{color:var(--rust)}
.hero-grid{display:grid;grid-template-columns:1fr .92fr;gap:8%;align-items:center;margin-top:28px;padding:24px 4.5% 5px}.intro-label{margin:0 0 29px}.intro-label span{color:var(--muted);margin-left:13px;font-size:9px}.intro h1{font:500 clamp(3.6rem,7vw,6.6rem)/.86 var(--serif);letter-spacing:-.055em;margin:0 0 25px}.intro h1 em{font-weight:500;color:var(--rust)}.role{font:10px/1.65 var(--mono);letter-spacing:.12em;margin:0 0 19px}.bio{max-width:370px;color:var(--muted);font-size:14px;line-height:1.8;margin:0}.signature{font:italic 25px var(--serif);margin:24px 0 0;transform:rotate(-5deg);display:inline-block}
.portrait-wrap{position:relative;min-height:478px;display:flex;justify-content:center;align-items:center}.portrait-disc{position:absolute;width:min(100%,410px);aspect-ratio:1;background:var(--rust);border-radius:50%;top:50%;left:50%;transform:translate(-48%,-48%)}.portrait-placeholder,.portrait-image{position:relative;z-index:1;width:76%;height:440px;border:1px solid rgba(23,23,21,.12)}.portrait-placeholder{background:#d8d0c3;display:grid;place-items:center;overflow:hidden}.portrait-image{display:block;object-fit:cover;object-position:center 35%}.placeholder-frame{text-align:center;color:#746d63;display:flex;flex-direction:column;align-items:center;gap:15px}.placeholder-frame>span{font:500 100px/.9 var(--serif);letter-spacing:-.08em;color:rgba(23,23,21,.35)}.placeholder-frame small{font:8px/1.6 var(--mono);letter-spacing:.09em}.portrait-index,.portrait-caption{position:absolute;font:8px var(--mono);letter-spacing:.12em;color:var(--muted)}.portrait-index{top:11px;left:3%}.portrait-caption{bottom:0;left:6%}.location{position:absolute;right:-32px;top:50%;writing-mode:vertical-rl;transform:rotate(180deg);font:8px var(--mono);letter-spacing:.13em}
.hero-bottom{display:flex;justify-content:space-between;border-top:1px solid var(--line);margin-top:40px;padding:14px 0 24px;font:8px var(--mono);letter-spacing:.1em;color:var(--muted)}.hero-bottom a{text-decoration:none;color:var(--ink)}.hero-bottom a span{color:var(--rust);font-size:16px;margin-left:8px;vertical-align:-2px}
@media(max-width:1024px){.hero-word{font-size:19vw}.hero-grid{gap:4%;padding-inline:2%}.portrait-wrap{min-height:410px}.portrait-placeholder,.portrait-image{height:380px}.portrait-disc{width:100%}.location{right:-10px}}
@media(max-width:768px){.hero{padding-top:38px}.hero-word{font-size:18.8vw;letter-spacing:-.06em}.hero-grid{grid-template-columns:1fr 1fr;gap:3%;margin-top:35px;padding-inline:0}.intro h1{font-size:clamp(3rem,8vw,4.7rem)}.bio{font-size:13px}.portrait-wrap{min-height:360px}.portrait-placeholder,.portrait-image{height:320px;width:78%}.portrait-disc{width:106%}.location{right:-3px;font-size:7px}.hero-bottom{margin-top:30px}}
@media(max-width:560px){.hero{padding-top:22px}.hero-word{font-size:18vw;margin-left:-.055em}.hero-grid{grid-template-columns:1fr;gap:18px;margin-top:24px;padding:10px 0 0}.intro-label{margin-bottom:17px;font-size:8px}.intro-label span{font-size:7px;margin-left:6px}.intro h1{font-size:clamp(3.5rem,15vw,5rem);margin-bottom:18px}.role{font-size:8px;margin-bottom:13px}.bio{max-width:100%;font-size:13px;line-height:1.75}.signature{margin-top:12px;font-size:23px}.portrait-wrap{min-height:320px;margin:0 12px}.portrait-disc{width:min(92%,310px)}.portrait-placeholder,.portrait-image{height:295px;width:72%}.location{right:-3px;font-size:6px}.portrait-index,.portrait-caption{font-size:7px}.hero-bottom{gap:12px;align-items:center;flex-wrap:wrap;margin-top:18px;padding:12px 0 20px;font-size:6.5px}.hero-bottom span{white-space:normal}.hero-bottom a{white-space:nowrap}}
</style>
