<template>
  <footer id="contact" class="footer">
    <div class="page-shell footer-inner">
      <div class="footer-top">
        <p class="eyebrow">05 / GET IN TOUCH</p>
        <span class="footer-mark">✳</span>
      </div>

      <h2>LET’S BUILD<br><em>SOMETHING USEFUL.</em></h2>

      <div class="footer-middle">
        <p>Punya ide atau ingin berkolaborasi?<br>Hubungi saya melalui email.</p>
        <a class="email-cta" href="mailto:ilhm282@gmail.com">ILHM282@GMAIL.COM <span>↗</span></a>
      </div>

      <div class="contact-grid">
        <a href="mailto:ilhm282@gmail.com">
          <span class="eyebrow">EMAIL</span>
          <span>ilhm282@gmail.com <b>↗</b></span>
        </a>
        <a href="https://github.com/mrbawi" target="_blank" rel="noreferrer">
          <span class="eyebrow">GITHUB</span>
          <span>github.com/mrbawi <b>↗</b></span>
        </a>
        <a href="https://instagram.com/mhmdhamm_26" target="_blank" rel="noreferrer">
          <span class="eyebrow">INSTAGRAM</span>
          <span>@mhmdhamm_26 <b>↗</b></span>
        </a>
        <div>
          <span class="eyebrow">LOKASI</span>
          <span>Bandung, Indonesia</span>
        </div>
      </div>

      <div class="footer-bottom">
        <span>MUHAMAD ILHAM · DEVELOPER PORTFOLIO</span>
        <a href="#home">KEMBALI KE ATAS ↑</a>
        <span>DIBUAT DENGAN RASA INGIN TAHU</span>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer{background:var(--ink);color:var(--paper);padding:27px 0 17px}
.footer-top{display:flex;justify-content:space-between;align-items:center}
.footer-top .eyebrow{color:#b2aa9e;margin:0}
.footer-mark{font-size:23px;color:var(--rust)}
h2{font:600 clamp(3.1rem,9vw,8rem)/.94 var(--serif);letter-spacing:-.055em;margin:61px 0 27px}
h2 em{font-weight:500;color:#d8a18f}
.footer-middle{display:flex;justify-content:space-between;align-items:flex-end;border-bottom:1px solid #4c4942;padding-bottom:35px}
.footer-middle p{color:#b2aa9e;font-size:12px;line-height:1.8;margin:0}
.email-cta{font:11px var(--mono);letter-spacing:.09em;text-decoration:none;border-bottom:1px solid var(--rust);padding:0 0 9px}
.email-cta span{font-size:19px;color:var(--rust);margin-left:15px;transition:transform .2s}
.email-cta:hover span{display:inline-block;transform:translate(3px,-3px)}

/* 4 kolom karena sekarang ada Instagram */
.contact-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:0 16px;padding:23px 0 31px;border-bottom:1px solid #4c4942}
.contact-grid>div,.contact-grid>a{display:flex;flex-direction:column;gap:8px;text-decoration:none;font-size:11px;overflow-wrap:anywhere}
.contact-grid .eyebrow{color:#9c9488;font-size:8px}
.contact-grid b{color:var(--rust);font-weight:400}
.contact-grid a:hover>span:last-child{color:#d8a18f}

.footer-bottom{display:flex;justify-content:space-between;padding-top:14px;color:#9c9488;font:8px var(--mono);letter-spacing:.09em}
.footer-bottom a{color:var(--paper);text-decoration:none}

@media(max-width:560px){
  .footer{padding-top:20px}
  .footer-top .eyebrow{font-size:8px}
  h2{font-size:clamp(2.5rem,11.5vw,4rem);line-height:1;margin:39px 0 22px}
  .footer-middle{align-items:flex-start;flex-direction:column;gap:17px;padding-bottom:22px}
  .footer-middle p{font-size:11px}
  .email-cta{font-size:9px}
  .contact-grid{grid-template-columns:1fr 1fr;gap:20px 12px;padding:20px 0 24px}
  .contact-grid>div,.contact-grid>a{gap:6px;font-size:10px}
  .contact-grid .eyebrow{font-size:7px}
  .footer-bottom{flex-wrap:wrap;gap:10px;font-size:6px;line-height:1.6}
  .footer-bottom span:last-child{width:100%}
}
</style>