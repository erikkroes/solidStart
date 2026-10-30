---
layout: samples.html
permalink: /good/
---

<style>
  main{max-width:none;padding:0}
  .wrap{max-width:68rem;margin:0 auto;padding:0 1.5rem}
  .nav{display:flex;justify-content:space-between;align-items:center;padding:1.25rem 0}
  .nav .logo{font-weight:700;font-size:1.4rem;color:#2d2d35;text-decoration:none}
  .nav ul{display:flex;gap:1.5rem;list-style:none;margin:0;padding:0}
  .nav a{color:#2d2d35}
  .hero{background:#2d2d35;color:#eee;padding:5rem 0}
  .hero h1{font-size:2.8rem;line-height:1.15;margin:0 0 1rem;max-width:20ch}
  .hero p{max-width:50ch;margin:0 0 2rem}
  .btn{display:inline-block;background:#ffcc33;color:#2d2d35;padding:.75rem 1.5rem;font-weight:700;text-decoration:none;border-radius:.25rem}
  /* .btn:focus,.nav a:focus{outline:3px solid #0a58ca;outline-offset:3px} */
  .section{padding:4rem 0}
  .section h2{margin-top:0}
  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(15rem,1fr));gap:1.5rem}
  .card{background:#fff;padding:1.5rem;border-radius:.5rem;box-shadow:0 1px 4px rgba(0,0,0,.15)}
  .card h3{margin-top:0}
  .card img{display:block;width:100%;height:auto;border-radius:.25rem;margin-bottom:1rem}
  .alt{background:#fff}
  .alt .card{background:#eee;box-shadow:none}
  .cta{background:#ffcc33;text-align:center;padding:4rem 0}
  .cta .btn{background:#2d2d35;color:#eee}
  footer{padding:2rem 0;font-size:1rem;text-align:center}
    .skiplink { 
   position: absolute; 
   top: -9999px; 
   left: 0; 
   background: #ffcc33; 
   color: #fff; 
   padding: 8px; 
   z-index: 100; 
} 
:focus {
  box-shadow: 0 0 0 .375rem white;
  outline: .375rem double black;
  border-radius: .125rem;
}
.skiplink:focus { 
   top: 0; 
}
@media (width <= 480px) {
  .nav {
    display: block;
  }
}
</style>

<header class="wrap nav">
  <a href="#main-content" class="skiplink">Skip to main content</a>
  <a class="logo" href="/keyboard/">Placeholder Studio</a>
  <nav aria-label="Main">
    <ul>
      <li><a href="#services">Services</a></li>
      <li><a href="#work">Work</a></li>
      <li><a href="#work">Awards</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
</header>

<section class="hero">
  <div class="wrap">
    <h1>We build fast, accessible websites that grow your business.</h1>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
    <a class="btn" href="#contact">Start a project</a>
  </div>
</section>

<section class="section" id="services">
  <div class="wrap">
    <h2>Services</h2>
    <div class="grid">
      <div class="card"><h3>Web design</h3><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p></div>
      <div class="card"><h3>Development</h3><p>Ut enim ad minim veniam, quis nostrud exercitation ullamco.</p></div>
      <div class="card"><h3>Accessibility audits</h3><p>Duis aute irure dolor in reprehenderit in voluptate velit.</p></div>
    </div>
  </div>
</section>

<section class="section alt" id="work">
  <div class="wrap">
    <h2>Selected work</h2>
    <div class="grid">
      <div class="card"><img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 400 220'%3E%3Crect width='400' height='220' fill='%235b8def'/%3E%3Ccircle cx='60' cy='110' r='34' fill='white'/%3E%3Cpath d='M60 84l18 26-18 26-18-26z' fill='%235b8def'/%3E%3Ctext x='112' y='124' font-family='Helvetica%2CArial%2Csans-serif' font-size='42' font-weight='700' fill='white'%3ENorthwind%3C/text%3E%3C/svg%3E" alt="" width="400" height="220"><h3>Northwind</h3><p>Placeholder case study description.</p></div>
      <div class="card"><img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 400 220'%3E%3Crect width='400' height='220' fill='%23e0674f'/%3E%3Crect x='26' y='76' width='68' height='68' rx='14' fill='white'/%3E%3Ccircle cx='60' cy='110' r='18' fill='%23e0674f'/%3E%3Ctext x='112' y='124' font-family='Helvetica%2CArial%2Csans-serif' font-size='42' font-weight='700' fill='white'%3EBrightleaf%3C/text%3E%3C/svg%3E" alt="" width="400" height="220"><h3>Brightleaf</h3><p>Placeholder case study description.</p></div>
      <div class="card"><img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 400 220'%3E%3Crect width='400' height='220' fill='%233fae7a'/%3E%3Cpath d='M26 144V76h68v68z' fill='white'/%3E%3Cpath d='M44 126V94h32v32z' fill='%233fae7a'/%3E%3Ctext x='112' y='124' font-family='Helvetica%2CArial%2Csans-serif' font-size='42' font-weight='700' fill='white'%3EQuadro%3C/text%3E%3C/svg%3E" alt="" width="400" height="220"><h3>Quadro</h3><p>Placeholder case study description.</p></div>
    </div>
  </div>
</section>

<section class="cta" id="contact">
  <div class="wrap">
    <h2>Have a project in mind?</h2>
    <p>Excepteur sint occaecat cupidatat non proident.</p>
    <a class="btn" href="mailto:hello@example.com">hello@example.com</a>
  </div>
</section>

<footer class="wrap">&copy; Placeholder Studio. All content is placeholder.</footer>
