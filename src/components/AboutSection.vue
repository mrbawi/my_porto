<template>
  <section id="about" class="about page-shell section-rule">
    <div class="about-heading"><p class="eyebrow">04 / A LITTLE ABOUT ME</p><h2 class="section-heading"><span>ABOUT</span><span>ME<span class="dot">.</span></span></h2></div>
    <div class="about-grid">
      <div class="about-copy"><p>Saya merupakan siswa SMK jurusan Rekayasa Perangkat Lunak di SMK Assalaam Bandung. Saya memiliki ketertarikan pada pengembangan frontend, backend, dan aplikasi mobile.</p><p>Saya mampu bekerja sama dalam tim, memiliki kemampuan komunikasi yang baik, mudah beradaptasi, dan memiliki kemampuan leadership yang terus saya kembangkan.</p><p>Saya senang mempelajari teknologi baru dan membangun produk digital yang dapat memberikan manfaat.</p></div>
      <div class="about-facts"><div class="fact"><span class="eyebrow">PENDIDIKAN</span><strong>SMK Assalaam Bandung</strong><span>Rekayasa Perangkat Lunak</span></div><div class="fact"><span class="eyebrow">LOKASI</span><strong>Bandung, Jawa Barat</strong><span>Indonesia</span></div><div class="about-note">ALWAYS LEARNING<br>ALWAYS BUILDING <span>✳</span></div></div>
    </div>
  </section>
</template>
<style scoped>
.about{padding-top:25px;padding-bottom:110px}.about-heading{display:flex;justify-content:space-between;align-items:flex-start}.about-heading .eyebrow{margin:0}.about-heading .section-heading{font-size:clamp(3.2rem,7vw,6.7rem)}.dot{color:var(--rust)}.about-grid{display:grid;grid-template-columns:1.1fr .7fr;gap:16%;margin:49px 7% 0}.about-copy p{max-width:560px;margin:0 0 17px;color:var(--muted);line-height:1.9;font-size:13px}.about-facts{border-top:1px solid var(--line)}.fact{display:flex;flex-direction:column;gap:3px;padding:15px 0;border-bottom:1px solid var(--line)}.fact .eyebrow{color:var(--rust);font-size:8px;margin-bottom:6px}.fact strong{font:500 18px var(--serif)}.fact>span:last-child{font-size:11px;color:var(--muted)}.about-note{font:8px/1.7 var(--mono);letter-spacing:.1em;color:var(--muted);margin-top:28px}.about-note span{color:var(--rust);font-size:17px;margin-left:5px}
@media(max-width:768px){.about{padding-bottom:80px}.about-grid{gap:9%;margin-inline:2%}}
@media(max-width:560px){.about{padding-top:20px;padding-bottom:70px}.about-heading{display:block}.about-heading .eyebrow{font-size:8px}.about-heading .section-heading{font-size:clamp(3.2rem,14vw,4.8rem);margin-top:23px}.about-grid{grid-template-columns:1fr;gap:24px;margin:28px 0 0}.about-copy p{font-size:13px;line-height:1.8;margin-bottom:14px}.fact{padding:13px 0}.fact strong{font-size:17px}.about-note{margin-top:22px}}
</style>
