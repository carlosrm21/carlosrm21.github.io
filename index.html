<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Syne:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{
  --bg:#0a0a0f;
  --bg2:#0f0f1a;
  --bg3:#13131f;
  --surface:#1a1a2e;
  --surface2:#16213e;
  --accent:#00d4ff;
  --accent2:#7b2fff;
  --accent3:#ff2d78;
  --text:#e8e8f0;
  --text2:#8888aa;
  --text3:#5555770;
  --border:rgba(0,212,255,0.15);
  --glow:rgba(0,212,255,0.08);
  --mono:'Space Mono',monospace;
  --sans:'Syne',sans-serif;
}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:var(--sans);overflow-x:hidden;line-height:1.6}

/* ── SCANLINE OVERLAY ── */
body::before{content:'';position:fixed;top:0;left:0;width:100%;height:100%;background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,0,0,0.03) 2px,rgba(0,0,0,0.03) 4px);pointer-events:none;z-index:9999}

/* ── NAV ── */
nav{position:fixed;top:0;left:0;right:0;z-index:1000;backdrop-filter:blur(20px);background:rgba(10,10,15,0.85);border-bottom:1px solid var(--border);padding:0 2rem}
.nav-inner{max-width:1100px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;height:60px}
.nav-logo{font-family:var(--mono);font-size:13px;color:var(--accent);letter-spacing:0.05em}
.nav-logo span{color:var(--text2)}
.nav-links{display:flex;gap:2rem}
.nav-links a{color:var(--text2);text-decoration:none;font-size:13px;font-family:var(--mono);letter-spacing:0.05em;transition:color 0.2s;position:relative}
.nav-links a:hover{color:var(--accent)}
.nav-links a::after{content:'';position:absolute;bottom:-4px;left:0;width:0;height:1px;background:var(--accent);transition:width 0.3s}
.nav-links a:hover::after{width:100%}

/* ── HERO ── */
#hero{min-height:100vh;display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden;padding:80px 2rem 0}
.hero-bg{position:absolute;inset:0;background:radial-gradient(ellipse 80% 60% at 50% 40%,rgba(123,47,255,0.12) 0%,transparent 70%),radial-gradient(ellipse 60% 40% at 80% 80%,rgba(0,212,255,0.08) 0%,transparent 60%)}
.grid-overlay{position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.03) 1px,transparent 1px);background-size:40px 40px}
.hero-content{position:relative;z-index:2;text-align:center;max-width:800px}
.hero-chip{display:inline-flex;align-items:center;gap:8px;background:rgba(0,212,255,0.08);border:1px solid rgba(0,212,255,0.2);border-radius:100px;padding:6px 16px;font-family:var(--mono);font-size:11px;color:var(--accent);letter-spacing:0.1em;margin-bottom:2rem}
.hero-chip::before{content:'';width:6px;height:6px;border-radius:50%;background:var(--accent);animation:blink 1.5s ease-in-out infinite}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0.3}}
.hero-avatar{width:100px;height:100px;border-radius:50%;border:2px solid rgba(0,212,255,0.4);margin:0 auto 1.5rem;display:block;object-fit:cover;box-shadow:0 0 40px rgba(0,212,255,0.15)}
.hero-name{font-size:clamp(2.5rem,6vw,4.5rem);font-weight:800;line-height:1.05;letter-spacing:-0.02em;margin-bottom:0.5rem}
.hero-name .grad{background:linear-gradient(135deg,var(--accent),var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.hero-role{font-family:var(--mono);font-size:clamp(0.75rem,2vw,1rem);color:var(--accent2);letter-spacing:0.15em;margin-bottom:1.5rem}
.hero-desc{font-size:1rem;color:var(--text2);max-width:580px;margin:0 auto 2.5rem;line-height:1.75}
.hero-btns{display:flex;gap:1rem;justify-content:center;flex-wrap:wrap}
.btn-primary{padding:12px 28px;background:linear-gradient(135deg,var(--accent),var(--accent2));border:none;border-radius:8px;color:#fff;font-family:var(--mono);font-size:13px;cursor:pointer;letter-spacing:0.05em;transition:transform 0.2s,box-shadow 0.2s}
.btn-primary:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(0,212,255,0.3)}
.btn-secondary{padding:12px 28px;background:transparent;border:1px solid var(--border);border-radius:8px;color:var(--text);font-family:var(--mono);font-size:13px;cursor:pointer;letter-spacing:0.05em;transition:all 0.2s}
.btn-secondary:hover{border-color:var(--accent);color:var(--accent);background:var(--glow)}
.hero-stats{display:flex;gap:2rem;justify-content:center;margin-top:3rem;flex-wrap:wrap}
.stat{text-align:center}
.stat-val{font-size:1.8rem;font-weight:800;background:linear-gradient(135deg,var(--accent),var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.stat-lbl{font-family:var(--mono);font-size:11px;color:var(--text2);letter-spacing:0.1em;margin-top:2px}
.scroll-hint{margin-top:3rem;font-family:var(--mono);font-size:11px;color:var(--text2);animation:float 2s ease-in-out infinite}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(6px)}}

/* ── SECTIONS ── */
section{padding:100px 2rem;position:relative}
.container{max-width:1100px;margin:0 auto}
.section-label{font-family:var(--mono);font-size:11px;color:var(--accent);letter-spacing:0.2em;margin-bottom:1rem;display:flex;align-items:center;gap:12px}
.section-label::before{content:'//';color:var(--accent2)}
.section-title{font-size:clamp(2rem,4vw,3rem);font-weight:800;line-height:1.1;margin-bottom:1rem}
.section-sub{font-size:1rem;color:var(--text2);max-width:600px;margin-bottom:3rem}

/* ── ABOUT ── */
#about{background:var(--bg2)}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:start}
@media(max-width:768px){.about-grid{grid-template-columns:1fr}}
.about-text p{color:var(--text2);margin-bottom:1rem;line-height:1.75}
.about-text a{color:var(--accent);text-decoration:none}
.about-links{margin-top:2rem;display:flex;flex-direction:column;gap:12px}
.about-link{display:flex;align-items:center;gap:12px;padding:12px 16px;background:var(--surface);border:1px solid var(--border);border-radius:8px;color:var(--text2);text-decoration:none;font-family:var(--mono);font-size:12px;transition:all 0.2s;letter-spacing:0.05em}
.about-link:hover{border-color:var(--accent);color:var(--accent);background:var(--glow)}
.about-link-icon{width:20px;height:20px;flex-shrink:0;display:flex;align-items:center;justify-content:center}
.terminal-card{background:var(--bg3);border:1px solid var(--border);border-radius:12px;overflow:hidden;font-family:var(--mono)}
.terminal-bar{background:var(--surface);padding:12px 16px;display:flex;align-items:center;gap:8px;border-bottom:1px solid var(--border)}
.dot{width:10px;height:10px;border-radius:50%}
.dot-r{background:#ff5f57}.dot-y{background:#ffbd2e}.dot-g{background:#28c840}
.terminal-title{font-size:11px;color:var(--text2);margin:0 auto;letter-spacing:0.05em}
.terminal-body{padding:20px;font-size:12px;line-height:1.8}
.terminal-body .prompt{color:var(--accent2)}
.terminal-body .cmd{color:var(--text)}
.terminal-body .out{color:var(--text2)}
.terminal-body .val{color:var(--accent)}
.terminal-body .str{color:#ff9f43}

/* ── STACK ── */
#stack{background:var(--bg)}
.tech-groups{display:grid;gap:2rem}
.tech-group-label{font-family:var(--mono);font-size:11px;color:var(--text2);letter-spacing:0.15em;margin-bottom:1rem;border-bottom:1px solid var(--border);padding-bottom:8px}
.tech-grid{display:flex;flex-wrap:wrap;gap:10px}
.tech-tag{display:flex;align-items:center;gap:8px;padding:8px 14px;border-radius:8px;font-family:var(--mono);font-size:12px;border:1px solid;transition:all 0.25s;cursor:default;letter-spacing:0.03em}
.tech-tag:hover{transform:translateY(-2px)}
.tech-be{background:rgba(0,212,255,0.06);border-color:rgba(0,212,255,0.2);color:var(--accent)}
.tech-be:hover{background:rgba(0,212,255,0.12);box-shadow:0 4px 20px rgba(0,212,255,0.15)}
.tech-fe{background:rgba(123,47,255,0.06);border-color:rgba(123,47,255,0.2);color:var(--accent2)}
.tech-fe:hover{background:rgba(123,47,255,0.12);box-shadow:0 4px 20px rgba(123,47,255,0.15)}
.tech-db{background:rgba(255,45,120,0.06);border-color:rgba(255,45,120,0.2);color:var(--accent3)}
.tech-db:hover{background:rgba(255,45,120,0.12);box-shadow:0 4px 20px rgba(255,45,120,0.15)}
.tech-tool{background:rgba(255,159,67,0.06);border-color:rgba(255,159,67,0.2);color:#ff9f43}
.tech-tool:hover{background:rgba(255,159,67,0.12);box-shadow:0 4px 20px rgba(255,159,67,0.15)}
.tech-dot{width:6px;height:6px;border-radius:50%;background:currentColor;opacity:0.7}

/* ── PROJECTS ── */
#projects{background:var(--bg2)}
.projects-header{display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:3rem;flex-wrap:gap;gap:1rem}
.gh-link{font-family:var(--mono);font-size:12px;color:var(--accent);text-decoration:none;border:1px solid var(--border);padding:8px 14px;border-radius:6px;transition:all 0.2s;display:flex;align-items:center;gap:6px}
.gh-link:hover{border-color:var(--accent);background:var(--glow)}
.projects-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:1.5rem}
.repo-card{background:var(--bg3);border:1px solid var(--border);border-radius:14px;padding:1.5rem;transition:all 0.3s;cursor:pointer;position:relative;overflow:hidden;text-decoration:none;display:flex;flex-direction:column;gap:1rem}
.repo-card::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(0,212,255,0.04),transparent);opacity:0;transition:opacity 0.3s}
.repo-card:hover{border-color:rgba(0,212,255,0.35);transform:translateY(-4px);box-shadow:0 20px 60px rgba(0,0,0,0.4)}
.repo-card:hover::before{opacity:1}
.repo-top{display:flex;align-items:center;justify-content:space-between}
.repo-icon{font-size:18px}
.repo-arrow{font-family:var(--mono);font-size:16px;color:var(--accent);opacity:0;transition:opacity 0.2s,transform 0.2s;transform:translateX(-4px)}
.repo-card:hover .repo-arrow{opacity:1;transform:translateX(0)}
.repo-name{font-family:var(--mono);font-size:14px;font-weight:700;color:var(--text);margin-bottom:4px}
.repo-desc{font-size:13px;color:var(--text2);line-height:1.6;flex:1}
.repo-meta{display:flex;gap:1rem;flex-wrap:wrap}
.repo-lang{display:flex;align-items:center;gap:6px;font-family:var(--mono);font-size:11px;color:var(--text2)}
.lang-dot{width:8px;height:8px;border-radius:50%}
.repo-stars{font-family:var(--mono);font-size:11px;color:var(--text2)}
.repo-topics{display:flex;flex-wrap:wrap;gap:6px;margin-top:4px}
.repo-topic{font-family:var(--mono);font-size:10px;padding:3px 8px;border-radius:4px;background:rgba(123,47,255,0.1);border:1px solid rgba(123,47,255,0.2);color:var(--accent2);letter-spacing:0.05em}
.gh-stats{margin-top:3rem;display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:1.5rem}
.gh-stat-card{background:var(--bg3);border:1px solid var(--border);border-radius:12px;overflow:hidden}
.gh-stat-card img{width:100%;display:block}
.projects-loading{text-align:center;padding:4rem;font-family:var(--mono);color:var(--text2);font-size:13px}
.projects-loading::after{content:'...';animation:dots 1.5s steps(3,end) infinite}
@keyframes dots{0%,100%{content:''}33%{content:'.'}66%{content:'..'}100%{content:'...'}}

/* ── CONTACT ── */
#contact{background:var(--bg)}
.contact-wrapper{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:start}
@media(max-width:768px){.contact-wrapper{grid-template-columns:1fr}}
.contact-card{background:var(--bg3);border:1px solid var(--border);border-radius:14px;padding:2rem}
.contact-item{display:flex;align-items:center;gap:16px;padding:14px 0;border-bottom:1px solid var(--border)}
.contact-item:last-child{border-bottom:none}
.contact-icon-wrap{width:40px;height:40px;border-radius:10px;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:16px}
.ci-gh{background:rgba(0,212,255,0.1)}
.ci-li{background:rgba(0,119,255,0.1)}
.ci-em{background:rgba(255,45,120,0.1)}
.ci-ig{background:rgba(255,90,0,0.1)}
.contact-label{font-family:var(--mono);font-size:11px;color:var(--text2);letter-spacing:0.1em;margin-bottom:2px}
.contact-val{font-size:13px;color:var(--text);font-family:var(--mono)}
.contact-val a{color:inherit;text-decoration:none;transition:color 0.2s}
.contact-val a:hover{color:var(--accent)}
.learning-section{margin-top:0}
.learning-section h3{font-size:1.25rem;font-weight:700;margin-bottom:1.5rem;color:var(--text)}
.learning-list{display:flex;flex-direction:column;gap:10px}
.learning-item{display:flex;align-items:center;gap:12px;padding:12px 16px;background:var(--bg3);border:1px solid var(--border);border-radius:10px;font-size:13px;color:var(--text2);transition:border-color 0.2s}
.learning-item:hover{border-color:var(--accent2)}
.li-dot{width:6px;height:6px;border-radius:50%;background:var(--accent2);flex-shrink:0}

/* ── FOOTER ── */
footer{background:var(--bg2);border-top:1px solid var(--border);padding:2rem;text-align:center}
footer p{font-family:var(--mono);font-size:11px;color:var(--text2);letter-spacing:0.05em}
footer span{color:var(--accent)}

/* ── ANIM ── */
.fade-in{opacity:0;transform:translateY(20px);transition:opacity 0.6s ease,transform 0.6s ease}
.fade-in.visible{opacity:1;transform:none}
</style>
</head>
<body>

<nav>
  <div class="nav-inner">
    <div class="nav-logo"><span>~/</span>carlosrm21</div>
    <div class="nav-links">
      <a href="#about">about</a>
      <a href="#stack">stack</a>
      <a href="#projects">projects</a>
      <a href="#contact">contact</a>
    </div>
  </div>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="grid-overlay"></div>
  <div class="hero-content">
    <div class="hero-chip">🟢 Disponible para proyectos</div>
    <img class="hero-avatar" src="https://avatars.githubusercontent.com/u/10780269?v=4" alt="Carlos Rincón Martínez" onerror="this.src='https://avatars.githubusercontent.com/u/10780269?v=4'">
    <h1 class="hero-name">Carlos <span class="grad">Rincón</span><br>Martínez</h1>
    <div class="hero-role">Backend Developer &nbsp;·&nbsp; Java &nbsp;·&nbsp; Spring Boot &nbsp;·&nbsp; Full Stack</div>
    <p class="hero-desc">Desarrollador de software apasionado por construir soluciones eficientes y escalables. Especializado en backend con Java y Spring Boot, con visión full-stack.</p>
    <div class="hero-btns">
      <button class="btn-primary" onclick="document.getElementById('projects').scrollIntoView({behavior:'smooth'})">Ver Proyectos →</button>
      <button class="btn-secondary" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Contacto</button>
    </div>
    <div class="hero-stats" id="hero-stats">
      <div class="stat"><div class="stat-val" id="stat-repos">–</div><div class="stat-lbl">REPOS</div></div>
      <div class="stat"><div class="stat-val" id="stat-follow">–</div><div class="stat-lbl">SIGUIENDO</div></div>
      <div class="stat"><div class="stat-val">3+</div><div class="stat-lbl">AÑOS EXP.</div></div>
    </div>
    <div class="scroll-hint">↓ scroll</div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="container">
    <div class="section-label">SOBRE MÍ</div>
    <h2 class="section-title">Quién soy</h2>
    <div class="about-grid fade-in">
      <div class="about-text">
        <p>Soy <strong>Carlos Rincón Martínez</strong>, desarrollador de software con sede en Colombia. Me especializo en desarrollo <strong>Backend</strong> con Java y Spring Boot, creando APIs robustas y sistemas escalables.</p>
        <p>Trabajo en <strong>movilcomts.net</strong> como parte de un equipo de desarrollo de software, y además tengo conocimientos en <strong>ciberseguridad</strong> que me permiten construir sistemas más seguros desde el diseño.</p>
        <p>Mi stack abarca desde el servidor hasta el cliente: disfruto tanto arquitectar microservicios como pulir interfaces de usuario. Siempre estoy aprendiendo y experimentando con nuevas tecnologías.</p>
        <div class="about-links">
          <a class="about-link" href="https://github.com/carlosrm21" target="_blank">
            <div class="about-link-icon">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/></svg>
            </div>
            github.com/carlosrm21
          </a>
          <a class="about-link" href="https://www.linkedin.com/in/carlos-enrique-rincon-martinez-aa20b0197/" target="_blank">
            <div class="about-link-icon">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
            </div>
            LinkedIn
          </a>
          <a class="about-link" href="mailto:carlosrincon21m@gmail.com">
            <div class="about-link-icon">✉</div>
            carlosrincon21m@gmail.com
          </a>
        </div>
      </div>
      <div class="terminal-card">
        <div class="terminal-bar">
          <div class="dot dot-r"></div><div class="dot dot-y"></div><div class="dot dot-g"></div>
          <div class="terminal-title">whoami.json</div>
        </div>
        <div class="terminal-body">
          <div><span class="prompt">$</span> <span class="cmd">cat dev-profile.json</span></div>
          <div style="margin-top:12px;color:var(--text2)">{</div>
          <div style="padding-left:1rem"><span class="str">"nombre"</span>: <span class="val">"Carlos Rincón M."</span>,</div>
          <div style="padding-left:1rem"><span class="str">"rol"</span>: <span class="val">"Backend Dev"</span>,</div>
          <div style="padding-left:1rem"><span class="str">"ubicacion"</span>: <span class="val">"Colombia 🇨🇴"</span>,</div>
          <div style="padding-left:1rem"><span class="str">"empresa"</span>: <span class="val">"movilcomts.net"</span>,</div>
          <div style="padding-left:1rem"><span class="str">"foco"</span>: [</div>
          <div style="padding-left:2rem"><span class="val">"Java"</span>, <span class="val">"Spring Boot"</span>,</div>
          <div style="padding-left:2rem"><span class="val">"Microservicios"</span>, <span class="val">"REST APIs"</span></div>
          <div style="padding-left:1rem">],</div>
          <div style="padding-left:1rem"><span class="str">"extra"</span>: <span class="val">"Ciberseguridad"</span>,</div>
          <div style="padding-left:1rem"><span class="str">"disponible"</span>: <span style="color:#28c840">true</span></div>
          <div style="color:var(--text2)">}</div>
          <div style="margin-top:12px"><span class="prompt">$</span> <span style="animation:blink 1s infinite;color:var(--accent)">█</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- STACK -->
<section id="stack">
  <div class="container">
    <div class="section-label">TECNOLOGÍAS</div>
    <h2 class="section-title">Mi Stack</h2>
    <p class="section-sub">Herramientas y tecnologías con las que construyo soluciones.</p>
    <div class="tech-groups fade-in">
      <div>
        <div class="tech-group-label">BACKEND</div>
        <div class="tech-grid">
          <div class="tech-tag tech-be"><div class="tech-dot"></div>Java</div>
          <div class="tech-tag tech-be"><div class="tech-dot"></div>Spring Boot</div>
          <div class="tech-tag tech-be"><div class="tech-dot"></div>Spring MVC</div>
          <div class="tech-tag tech-be"><div class="tech-dot"></div>REST APIs</div>
          <div class="tech-tag tech-be"><div class="tech-dot"></div>Microservicios</div>
        </div>
      </div>
      <div>
        <div class="tech-group-label">FRONTEND</div>
        <div class="tech-grid">
          <div class="tech-tag tech-fe"><div class="tech-dot"></div>Angular</div>
          <div class="tech-tag tech-fe"><div class="tech-dot"></div>TypeScript</div>
          <div class="tech-tag tech-fe"><div class="tech-dot"></div>JavaScript</div>
          <div class="tech-tag tech-fe"><div class="tech-dot"></div>HTML5</div>
          <div class="tech-tag tech-fe"><div class="tech-dot"></div>CSS3</div>
          <div class="tech-tag tech-fe"><div class="tech-dot"></div>Bootstrap</div>
        </div>
      </div>
      <div>
        <div class="tech-group-label">BASE DE DATOS</div>
        <div class="tech-grid">
          <div class="tech-tag tech-db"><div class="tech-dot"></div>MySQL</div>
          <div class="tech-tag tech-db"><div class="tech-dot"></div>PostgreSQL</div>
          <div class="tech-tag tech-db"><div class="tech-dot"></div>JPA / Hibernate</div>
        </div>
      </div>
      <div>
        <div class="tech-group-label">HERRAMIENTAS & DEVOPS</div>
        <div class="tech-grid">
          <div class="tech-tag tech-tool"><div class="tech-dot"></div>Git</div>
          <div class="tech-tag tech-tool"><div class="tech-dot"></div>GitHub</div>
          <div class="tech-tag tech-tool"><div class="tech-dot"></div>VS Code</div>
          <div class="tech-tag tech-tool"><div class="tech-dot"></div>IntelliJ IDEA</div>
          <div class="tech-tag tech-tool"><div class="tech-dot"></div>Cloud Computing</div>
          <div class="tech-tag tech-tool"><div class="tech-dot"></div>Ciberseguridad</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="container">
    <div class="projects-header">
      <div>
        <div class="section-label">REPOSITORIOS</div>
        <h2 class="section-title" style="margin-bottom:0.5rem">Proyectos en GitHub</h2>
        <p class="section-sub" style="margin-bottom:0">Conectado en tiempo real con la API de GitHub.</p>
      </div>
      <a class="gh-link" href="https://github.com/carlosrm21?tab=repositories" target="_blank">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/></svg>
        Ver todos →
      </a>
    </div>
    <div id="projects-grid" class="projects-grid fade-in">
      <div class="projects-loading">Cargando repositorios desde GitHub</div>
    </div>
    <div class="gh-stats">
      <div class="gh-stat-card">
        <img src="https://github-readme-stats.vercel.app/api?username=carlosrm21&show_icons=true&theme=tokyonight&hide_border=true&bg_color=13131f&text_color=8888aa&icon_color=00d4ff&title_color=00d4ff" alt="GitHub Stats" loading="lazy" onerror="this.style.display='none'">
      </div>
      <div class="gh-stat-card">
        <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=carlosrm21&layout=compact&theme=tokyonight&hide_border=true&bg_color=13131f&text_color=8888aa&title_color=00d4ff" alt="Top Languages" loading="lazy" onerror="this.style.display='none'">
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="container">
    <div class="section-label">CONTACTO</div>
    <h2 class="section-title">Hablemos</h2>
    <p class="section-sub">¿Tienes un proyecto o una idea? Estoy disponible para colaborar.</p>
    <div class="contact-wrapper fade-in">
      <div class="contact-card">
        <div class="contact-item">
          <div class="contact-icon-wrap ci-gh">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="var(--accent)"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/></svg>
          </div>
          <div>
            <div class="contact-label">GITHUB</div>
            <div class="contact-val"><a href="https://github.com/carlosrm21" target="_blank">github.com/carlosrm21</a></div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon-wrap ci-li">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="#0077ff"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
          </div>
          <div>
            <div class="contact-label">LINKEDIN</div>
            <div class="contact-val"><a href="https://www.linkedin.com/in/carlos-enrique-rincon-martinez-aa20b0197/" target="_blank">Carlos Rincón Martínez</a></div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon-wrap ci-em">
            <span style="font-size:18px">✉</span>
          </div>
          <div>
            <div class="contact-label">EMAIL</div>
            <div class="contact-val"><a href="mailto:carlosrincon21m@gmail.com">carlosrincon21m@gmail.com</a></div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon-wrap ci-ig">
            <span style="font-size:18px">📷</span>
          </div>
          <div>
            <div class="contact-label">INSTAGRAM</div>
            <div class="contact-val"><a href="https://www.instagram.com/carlosrm006/" target="_blank">@carlosrm006</a></div>
          </div>
        </div>
      </div>
      <div class="learning-section">
        <h3>🚀 Actualmente aprendiendo</h3>
        <div class="learning-list">
          <div class="learning-item"><div class="li-dot"></div>Arquitectura de Microservicios</div>
          <div class="learning-item"><div class="li-dot"></div>APIs REST Avanzadas</div>
          <div class="learning-item"><div class="li-dot"></div>Desarrollo Full Stack Moderno</div>
          <div class="learning-item"><div class="li-dot"></div>Cloud Computing (AWS / GCP)</div>
          <div class="learning-item"><div class="li-dot"></div>Análisis de Ciberseguridad</div>
        </div>
      </div>
    </div>
  </div>
</section>

<footer>
  <p>Hecho con <span>♥</span> por Carlos Rincón Martínez &nbsp;·&nbsp; <span>carlosrm21</span> &nbsp;·&nbsp; Colombia 🇨🇴</p>
</footer>

<script>
const GITHUB_USER = 'carlosrm21';
const LANG_COLORS = {
  Java:'#b07219',JavaScript:'#f1e05a',TypeScript:'#2b7489',
  HTML:'#e34c26',CSS:'#563d7c',Python:'#3572A5',
  Vue:'#2c3e50',Go:'#00ADD8',Shell:'#89e051',Kotlin:'#F18E33'
};

async function loadGitHub(){
  try{
    const [userRes, reposRes] = await Promise.all([
      fetch(`https://api.github.com/users/${GITHUB_USER}`),
      fetch(`https://api.github.com/users/${GITHUB_USER}/repos?sort=updated&per_page=12`)
    ]);
    const user = await userRes.json();
    const repos = await reposRes.json();

    document.getElementById('stat-repos').textContent = user.public_repos ?? '–';
    document.getElementById('stat-follow').textContent = user.following ?? '–';

    const grid = document.getElementById('projects-grid');
    grid.innerHTML = '';

    const filtered = repos.filter(r => !r.fork).sort((a,b)=>b.stargazers_count - a.stargazers_count);
    const display = filtered.length ? filtered : repos.slice(0,6);

    display.slice(0,9).forEach(repo=>{
      const langColor = LANG_COLORS[repo.language] || '#8888aa';
      const topics = (repo.topics||[]).slice(0,3);
      const card = document.createElement('a');
      card.className = 'repo-card';
      card.href = repo.html_url;
      card.target = '_blank';
      card.innerHTML = `
        <div class="repo-top">
          <div class="repo-icon">📁</div>
          <div class="repo-arrow">↗</div>
        </div>
        <div>
          <div class="repo-name">${repo.name}</div>
          <div class="repo-desc">${repo.description || 'Sin descripción disponible.'}</div>
        </div>
        ${topics.length?`<div class="repo-topics">${topics.map(t=>`<span class="repo-topic">${t}</span>`).join('')}</div>`:''}
        <div class="repo-meta">
          ${repo.language?`<div class="repo-lang"><div class="lang-dot" style="background:${langColor}"></div>${repo.language}</div>`:''}
          <div class="repo-stars">★ ${repo.stargazers_count}</div>
          <div class="repo-stars">⑂ ${repo.forks_count}</div>
        </div>
      `;
      grid.appendChild(card);
    });

    if(!display.length){
      grid.innerHTML = `<div style="grid-column:1/-1;text-align:center;padding:3rem;font-family:var(--mono);color:var(--text2);font-size:13px">Sin repositorios públicos disponibles aún.<br><a href="https://github.com/${GITHUB_USER}" style="color:var(--accent)">Ver perfil en GitHub →</a></div>`;
    }
  } catch(e){
    document.getElementById('projects-grid').innerHTML = `
      <div style="grid-column:1/-1;text-align:center;padding:3rem;font-family:var(--mono);color:var(--text2);font-size:13px">
        No se pudo conectar con la API de GitHub en este momento.<br>
        <a href="https://github.com/${GITHUB_USER}?tab=repositories" target="_blank" style="color:var(--accent);margin-top:8px;display:inline-block">Ver repositorios directamente →</a>
      </div>
    `;
  }
}

// Intersection observer for fade-in
const observer = new IntersectionObserver(entries=>{
  entries.forEach(e=>{if(e.isIntersecting){e.target.classList.add('visible');observer.unobserve(e.target)}});
},{threshold:0.1});
document.querySelectorAll('.fade-in').forEach(el=>observer.observe(el));

loadGitHub();
</script>
</body>
</html>
