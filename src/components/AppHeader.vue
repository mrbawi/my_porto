<template>
  <header class="site-header page-shell">
    <a class="brand" href="#home" aria-label="Muhamad Ilham, home"><span class="brand-star">✳</span><span>DEVELOPER<br>PORTFOLIO</span></a>
    <div class="header-right"><span class="availability"><i></i> AVAILABLE FOR COLLABORATION <span class="header-arrow">↗</span></span><a href="mailto:ilhm282@gmail.com">ILHM282@GMAIL.COM</a></div>
  </header>
</template>
<style scoped>
.site-header{height:88px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line)}
.brand{display:flex;align-items:center;gap:12px;text-decoration:none;font:10px/1.35 var(--mono);letter-spacing:.08em}.brand-star{font-size:24px;color:var(--rust)}
.header-right{display:flex;align-items:center;gap:32px;font:9px var(--mono);letter-spacing:.08em}.header-right a{text-decoration:none;border-bottom:1px solid var(--line);padding-bottom:3px}.availability{display:flex;align-items:center;gap:9px}.availability i{width:6px;height:6px;border-radius:50%;background:var(--rust)}.header-arrow{color:var(--rust);font-size:16px}
@media(max-width:768px){.site-header{height:72px}.header-right{gap:15px}.availability{font-size:8px}.header-right>a{font-size:8px}}
@media(max-width:480px){.site-header{height:68px;align-items:center}.brand{gap:8px;font-size:9px}.brand-star{font-size:21px}.header-right{flex-direction:column;align-items:flex-end;gap:3px}.availability{font-size:6.5px;gap:6px;letter-spacing:.04em}.header-right>a{font-size:7px;letter-spacing:.04em}}
</style>
