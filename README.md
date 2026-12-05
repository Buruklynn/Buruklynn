<!-- ═══════════════════════════════════════════════════════════════
     BURUKLYNN // FUTURE-PROTOCOL PROFILE  v2099
     Portal hero · doors open · robot emerges · HUD framing
     Images pulled from public CDNs — no local assets required.
     ═══════════════════════════════════════════════════════════════ -->

<div align="center">

<!-- ─────────── HUD FRAME : TOP ─────────── -->
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:000308,40:04101f,100:061a2e&height=22&section=header" width="100%"/>

<!-- ─────────── PORTAL HERO (door-open overlay + robot reveal) ─────────── -->
<div align="center">
  <img src="https://images.unsplash.com/photo-1534796636912-3b95b3ab5986?auto=format&fit=crop&w=1600&q=80"
       width="100%" alt="deep space portal"/>
</div>

<!-- overlay doors + robot drawn in SVG on top of the photo -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 420" width="100%" style="margin-top:-420px;position:relative;z-index:2;display:block">
  <defs>
    <radialGradient id="core" cx="50%" cy="50%" r="50%">
      <stop offset="0%" stop-color="#00F0FF" stop-opacity="1"/>
      <stop offset="60%" stop-color="#0077FF" stop-opacity="0.55"/>
      <stop offset="100%" stop-color="#000308" stop-opacity="0"/>
    </radialGradient>
    <linearGradient id="doorL" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#0a2540"/>
      <stop offset="100%" stop-color="#02101d"/>
    </linearGradient>
    <linearGradient id="doorR" x1="1" y1="0" x2="0" y2="0">
      <stop offset="0%" stop-color="#0a2540"/>
      <stop offset="100%" stop-color="#02101d"/>
    </linearGradient>
    <filter id="glow"><feGaussianBlur stdDeviation="4" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
  </defs>

  <!-- starfield overlay -->
  <g fill="#4DD8F0" opacity="0.5">
    <circle cx="120" cy="60" r="1.4"/><circle cx="300" cy="120" r="1"/><circle cx="880" cy="70" r="1.6"/>
    <circle cx="1050" cy="160" r="1"/><circle cx="180" cy="330" r="1.2"/><circle cx="990" cy="330" r="1.3"/>
  </g>

  <!-- portal glow -->
  <circle cx="600" cy="210" r="180" fill="url(#core)" opacity="0">
    <animate attributeName="opacity" from="0" to="0.9" dur="1.2s" begin="0.4s" fill="freeze"/>
  </circle>

  <!-- ROBOT : pop-out reveal -->
  <g opacity="0" filter="url(#glow)">
    <animate attributeName="opacity" from="0" to="1" dur="1.4s" begin="1.1s" fill="freeze"/>
    <animateTransform attributeName="transform" type="translate" from="0 40" to="0 0" dur="1.6s" begin="1.1s" fill="freeze" calcMode="spline" keySplines="0.2 0.8 0.2 1"/>
    <rect x="560" y="120" width="80" height="70" rx="14" fill="#0e3a5c" stroke="#00F0FF" stroke-width="2"/>
    <rect x="578" y="145" width="16" height="8" rx="3" fill="#00F0FF">
      <animate attributeName="opacity" values="1;0.2;1" dur="2.4s" repeatCount="indefinite"/>
    </rect>
    <rect x="606" y="145" width="16" height="8" rx="3" fill="#00F0FF">
      <animate attributeName="opacity" values="1;0.2;1" dur="2.4s" begin="0.2s" repeatCount="indefinite"/>
    </rect>
    <rect x="545" y="195" width="110" height="120" rx="16" fill="#081f33" stroke="#0077FF" stroke-width="2"/>
    <circle cx="600" cy="250" r="14" fill="#00F0FF" opacity="0.9">
      <animate attributeName="r" values="14;17;14" dur="2s" repeatCount="indefinite"/>
    </circle>
    <rect x="515" y="200" width="22" height="90" rx="10" fill="#0a2540" stroke="#0077FF"/>
    <rect x="663" y="200" width="22" height="90" rx="10" fill="#0a2540" stroke="#0077FF"/>
  </g>

  <!-- LEFT DOOR : slides open -->
  <g>
    <animateTransform attributeName="transform" type="translate" from="0 0" to="-620 0" dur="1.6s" begin="0.2s" fill="freeze" calcMode="spline" keySplines="0.65 0 0.35 1"/>
    <rect x="0" y="0" width="600" height="420" fill="url(#doorL)"/>
    <rect x="560" y="0" width="6" height="420" fill="#00F0FF" opacity="0.8" filter="url(#glow)"/>
    <line x1="120" y1="40" x2="120" y2="380" stroke="#0e3a5c" stroke-width="1" opacity="0.5"/>
    <line x1="400" y1="40" x2="400" y2="380" stroke="#0e3a5c" stroke-width="1" opacity="0.5"/>
  </g>

  <!-- RIGHT DOOR : slides open -->
  <g>
    <animateTransform attributeName="transform" type="translate" from="0 0" to="620 0" dur="1.6s" begin="0.2s" fill="freeze" calcMode="spline" keySplines="0.65 0 0.35 1"/>
    <rect x="600" y="0" width="600" height="420" fill="url(#doorR)"/>
    <rect x="634" y="0" width="6" height="420" fill="#00F0FF" opacity="0.8" filter="url(#glow)"/>
    <line x1="800" y1="40" x2="800" y2="380" stroke="#0e3a5c" stroke-width="1" opacity="0.5"/>
    <line x1="1080" y1="40" x2="1080" y2="380" stroke="#0e3a5c" stroke-width="1" opacity="0.5"/>
  </g>

  <!-- HUD caption -->
  <text x="600" y="395" text-anchor="middle" font-family="monospace" font-size="13" fill="#4DD8F0" opacity="0">
    [ ENTITY DETECTED :: BURUKLYNN // ACCESS GRANTED ]
    <animate attributeName="opacity" from="0" to="0.9" dur="1s" begin="2s" fill="freeze"/>
  </text>
</svg>

<!-- ─────────── SIGNAL DIVIDER ─────────── -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000308,50:00C2FF,100:000308&height=70&section=footer&reversal=true&animation=fadeIn" width="100%"/>

<br/>

<!-- ─────────── IDENTITY TERMINAL ─────────── -->
<a href="https://git.io/typing-svg">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3400&pause=1200&color=00F0FF&center=true&vCenter=true&width=760&lines=%5B+ACCESS+GRANTED+%5D+Welcome%2C+operator.;Deploying+web+platforms+at+scale...;Calibrating+AI+automation+systems...;Designing+products+that+endure.;Mission%3A+build+what%27s+next.+%E2%86%92" alt="Typing SVG"/>
</a>

<br/><br/>

<!-- ─────────── CAPABILITY CHIPS ─────────── -->
<p>
  <img src="https://img.shields.io/badge/●_SYSTEM_ONLINE-00F0FF?style=flat-square&labelColor=000308"/>
  <img src="https://img.shields.io/badge/●_WEB_ENGINEERING-E8FBFF?style=flat-square&labelColor=000308"/>
  <img src="https://img.shields.io/badge/●_AI_SYSTEMS-0077FF?style=flat-square&labelColor=000308"/>
  <img src="https://img.shields.io/badge/●_PRODUCT_BUILDING-4DD8F0?style=flat-square&labelColor=000308"/>
  <img src="https://img.shields.io/badge/●_AVAILABLE_FOR_PROJECTS-8AB4F8?style=flat-square&labelColor=000308"/>
</p>

<br/>

<!-- ─────────── METRICS STRIP ─────────── -->
<table>
<tr>
<td align="center"><b>40+</b><br/><sub>PROJECTS SHIPPED</sub></td>
<td align="center"><b>99.9%</b><br/><sub>UPTIME SLA</sub></td>
<td align="center"><b>&lt;24h</b><br/><sub>RESPONSE TIME</sub></td>
<td align="center"><b>6+</b><br/><sub>YEARS ENGINEERING</sub></td>
</tr>
</table>

<br/>

<!-- ─────────── HUD FRAME : BOTTOM ─────────── -->
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:061a2e,60:04101f,100:000308&height=22&section=footer" width="100%"/>

</div>

<br/>

<!-- ═══════════════════════════════════════════════════════════════
     SECTION : CORE SYSTEMS
     ═══════════════════════════════════════════════════════════════ -->
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:000308,50:00C2FF,100:000308&height=3&section=header" width="80%"/>
<h3><code>// CORE_SYSTEMS</code></h3>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-000308?style=for-the-badge&logo=typescript&logoColor=00F0FF"/>
  <img src="https://img.shields.io/badge/React-000308?style=for-the-badge&logo=react&logoColor=00F0FF"/>
  <img src="https://img.shields.io/badge/Next.js-000308?style=for-the-badge&logo=nextdotjs&logoColor=E8FBFF"/>
  <img src="https://img.shields.io/badge/Node.js-000308?style=for-the-badge&logo=nodedotjs&logoColor=00F0FF"/>
  <img src="https://img.shields.io/badge/Python-000308?style=for-the-badge&logo=python&logoColor=4DD8F0"/>
  <img src="https://img.shields.io/badge/PostgreSQL-000308?style=for-the-badge&logo=postgresql&logoColor=0077FF"/>
  <img src="https://img.shields.io/badge/Docker-000308?style=for-the-badge&logo=docker&logoColor=00F0FF"/>
  <img src="https://img.shields.io/badge/AWS-000308?style=for-the-badge&logo=amazonaws&logoColor=4DD8F0"/>
</p>

<br/>

<!-- ═══════════════════════════════════════════════════════════════
     SECTION : AI & AUTOMATION  (internet images — Unsplash CDN)
     ═══════════════════════════════════════════════════════════════ -->
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:000308,50:0077FF,100:000308&height=3&section=header" width="80%"/>
<h3><code>// AI_&_AUTOMATION</code></h3>
</div>

<p align="center">
  <img src="https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=360&q=80"
       width="31%" height="160" style="border-radius:10px;border:1px solid #0077FF;object-fit:cover" alt="neural network"/>
  <img src="https://images.unsplash.com/photo-1620712943543-bcc4688e7485?auto=format&fit=crop&w=360&q=80"
       width="31%" height="160" style="border-radius:10px;border:1px solid #0077FF;object-fit:cover" alt="AI robot"/>
  <img src="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=360&q=80"
       width="31%" height="160" style="border-radius:10px;border:1px solid #0077FF;object-fit:cover" alt="circuit board"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OpenAI-000308?style=flat-square&labelColor=000308&logo=openai&logoColor=00F0FF"/>
  <img src="https://img.shields.io/badge/LangChain-000308?style=flat-square&labelColor=000308&logo=langchain&logoColor=4DD8F0"/>
  <img src="https://img.shields.io/badge/Vector_DB-000308?style=flat-square&labelColor=000308&logo=pinecone&logoColor=0077FF"/>
  <img src="https://img.shields.io/badge/RAG_Pipelines-000308?style=flat-square&labelColor=000308&logo=databricks&logoColor=E8FBFF"/>
  <img src="https://img.shields.io/badge/Workflow_Automation-000308?style=flat-square&labelColor=000308&logo=zapier&logoColor=00F0FF"/>
</p>

<br/>

<!-- ═══════════════════════════════════════════════════════════════
     SECTION : TELEMETRY
     ═══════════════════════════════════════════════════════════════ -->
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:000308,50:4DD8F0,100:000308&height=3&section=header" width="80%"/>
<h3><code>// TELEMETRY</code></h3>
</div>

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Buruklynn&show_icons=true&hide_border=true&bg_color=000308&title_color=00F0FF&icon_color=4DD8F0&text_color=E8FBFF&ring_color=0077FF"/>
  <img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=Buruklynn&hide_border=true&background=000308&stroke=0077FF&ring=00F0FF&fire=4DD8F0&currStreakLabel=E8FBFF&sideLabels=E8FBFF&dates=4DD8F0"/>
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Buruklynn&layout=compact&hide_border=true&bg_color=000308&title_color=00F0FF&text_color=E8FBFF&langs_count=8"/>
</p>

<br/>

<!-- ═══════════════════════════════════════════════════════════════
     SECTION : OPEN CHANNEL
     ═══════════════════════════════════════════════════════════════ -->
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:000308,50:00C2FF,100:000308&height=3&section=header" width="80%"/>
<h3><code>// OPEN_CHANNEL</code></h3>

<br/>

<p>
  <a href="https://github.com/Buruklynn"><img src="https://img.shields.io/badge/GitHub-000308?style=for-the-badge&logo=github&logoColor=E8FBFF"/></a>
  <a href="https://linkedin.com/in/Buruklynn"><img src="https://img.shields.io/badge/LinkedIn-000308?style=for-the-badge&logo=linkedin&logoColor=00F0FF"/></a>
  <a href="mailto:you@example.com"><img src="https://img.shields.io/badge/Email-000308?style=for-the-badge&logo=gmail&logoColor=4DD8F0"/></a>
  <a href="https://twitter.com/Buruklynn"><img src="https://img.shields.io/badge/X-000308?style=for-the-badge&logo=x&logoColor=E8FBFF"/></a>
</p>

<br/>

<!-- ─────────── HUD FRAME : CLOSE ─────────── -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C2FF,50:0077FF,100:000308&height=90&section=footer&reversal=true&animation=fadeIn" width="100%"/>

<sub><code>[ END_TRANSMISSION :: BURUKLYNN // v2099 ]</code></sub>

</div>
