<div align="center">

<!-- ANIMATED WAVING COQUETTE BANNER (Inline SVG + SMIL Animation for GitHub README) -->
<svg width="100%" viewBox="0 0 920 235" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Animated waving pastel banner for Shubhi Pandey">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#ffd6e7"/>
      <stop offset="48%" stop-color="#f3d9ff"/>
      <stop offset="100%" stop-color="#e3d7ff"/>
    </linearGradient>

    <linearGradient id="waveBack" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#e8c2ff" stop-opacity="0.72"/>
      <stop offset="50%" stop-color="#ffc2dc" stop-opacity="0.78"/>
      <stop offset="100%" stop-color="#d5c6ff" stop-opacity="0.72"/>
    </linearGradient>

    <linearGradient id="waveMid" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#ffaad0" stop-opacity="0.82"/>
      <stop offset="50%" stop-color="#e5b8ff" stop-opacity="0.80"/>
      <stop offset="100%" stop-color="#ffb8d9" stop-opacity="0.82"/>
    </linearGradient>

    <linearGradient id="waveFront" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#fff0f6"/>
      <stop offset="50%" stop-color="#f9e8ff"/>
      <stop offset="100%" stop-color="#fff0f6"/>
    </linearGradient>

    <linearGradient id="nameGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#7c2d64"/>
      <stop offset="50%" stop-color="#9d3b7d"/>
      <stop offset="100%" stop-color="#6b3fa0"/>
    </linearGradient>

    <filter id="softGlow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="3.5" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <clipPath id="bannerClip">
      <rect x="0" y="0" width="920" height="235" rx="22"/>
    </clipPath>
  </defs>

  <g clip-path="url(#bannerClip)">
    <!-- Base Pastel Canvas -->
    <rect width="920" height="235" fill="url(#bgGrad)"/>

    <!-- Soft Ambient Orbs -->
    <circle cx="135" cy="52" r="78" fill="#ffffff" opacity="0.28"/>
    <circle cx="790" cy="48" r="88" fill="#ffffff" opacity="0.25"/>
    <circle cx="460" cy="25" r="110" fill="#fff5fa" opacity="0.32"/>

    <!-- Animated Back Wave -->
    <path fill="url(#waveBack)">
      <animate attributeName="d" dur="7s" repeatCount="indefinite" values="
        M0,142 C180,96 320,185 520,136 C700,92 820,164 920,130 L920,235 L0,235 Z;
        M0,132 C190,184 350,96 540,148 C715,194 825,112 920,144 L920,235 L0,235 Z;
        M0,142 C180,96 320,185 520,136 C700,92 820,164 920,130 L920,235 L0,235 Z
      "/>
    </path>

    <!-- Animated Middle Wave -->
    <path fill="url(#waveMid)">
      <animate attributeName="d" dur="5.2s" repeatCount="indefinite" values="
        M0,164 C160,126 330,206 510,158 C695,110 810,186 920,154 L920,235 L0,235 Z;
        M0,156 C185,204 320,122 515,172 C700,218 815,132 920,166 L920,235 L0,235 Z;
        M0,164 C160,126 330,206 510,158 C695,110 810,186 920,154 L920,235 L0,235 Z
      "/>
    </path>

    <!-- Animated Front Waving Ribbon -->
    <path fill="url(#waveFront)">
      <animate attributeName="d" dur="4.2s" repeatCount="indefinite" values="
        M0,192 C195,162 340,222 535,186 C715,152 830,208 920,184 L920,235 L0,235 Z;
        M0,184 C205,218 355,158 545,198 C725,228 825,168 920,194 L920,235 L0,235 Z;
        M0,192 C195,162 340,222 535,186 C715,152 830,208 920,184 L920,235 L0,235 Z
      "/>
    </path>

    <!-- Delicate Coquette Bows (Left & Right) -->
    <g transform="translate(88, 54)" opacity="0.92">
      <path d="M0,0 C-24,-22 -42,-14 -36,4 C-31,18 -12,12 0,0 Z" fill="#ff8ec2"/>
      <path d="M0,0 C24,-22 42,-14 36,4 C31,18 12,12 0,0 Z" fill="#ff8ec2"/>
      <path d="M-4,6 L-18,32 L-8,30 L0,12 Z" fill="#f472b6"/>
      <path d="M4,6 L18,32 L8,30 L0,12 Z" fill="#f472b6"/>
      <circle cx="0" cy="1" r="6.5" fill="#fff5fa" stroke="#e864a6" stroke-width="2"/>
      <animateTransform attributeName="transform" type="translate" values="88,54; 88,48; 88,54" dur="3.8s" repeatCount="indefinite"/>
    </g>

    <g transform="translate(832, 54)" opacity="0.92">
      <path d="M0,0 C-24,-22 -42,-14 -36,4 C-31,18 -12,12 0,0 Z" fill="#c084fc"/>
      <path d="M0,0 C24,-22 42,-14 36,4 C31,18 12,12 0,0 Z" fill="#c084fc"/>
      <path d="M-4,6 L-18,32 L-8,30 L0,12 Z" fill="#a855f7"/>
      <path d="M4,6 L18,32 L8,30 L0,12 Z" fill="#a855f7"/>
      <circle cx="0" cy="1" r="6.5" fill="#faf5ff" stroke="#9333ea" stroke-width="2"/>
      <animateTransform attributeName="transform" type="translate" values="832,54; 832,48; 832,54" dur="4.1s" repeatCount="indefinite"/>
    </g>

    <!-- Floating Hearts -->
    <g fill="#ff6fae" opacity="0.78">
      <path d="M210,44 C210,38 219,38 219,44 C219,38 228,38 228,44 C228,51 219,56 219,56 C219,56 210,51 210,44 Z">
        <animate attributeName="opacity" values="0.35;0.95;0.35" dur="3.1s" repeatCount="indefinite"/>
      </path>
      <path d="M695,42 C695,37 702,37 702,42 C702,37 709,37 709,42 C709,48 702,52 702,52 C702,52 695,48 695,42 Z" fill="#b57edc">
        <animate attributeName="opacity" values="0.9;0.35;0.9" dur="3.6s" repeatCount="indefinite"/>
      </path>
      <path d="M748,118 C748,114 753,114 753,118 C753,114 758,114 758,118 C758,122 753,125 753,125 C753,125 748,122 748,118 Z">
        <animate attributeName="opacity" values="0.4;0.85;0.4" dur="2.7s" repeatCount="indefinite"/>
      </path>
    </g>

    <!-- Twinkling Sparkles -->
    <g fill="#ffffff" filter="url(#softGlow)">
      <path d="M162,106 L166,95 L170,106 L181,110 L170,114 L166,125 L162,114 L151,110 Z">
        <animate attributeName="opacity" values="0.2;1;0.2" dur="2.4s" repeatCount="indefinite"/>
      </path>
      <path d="M765,86 L768,78 L771,86 L779,89 L771,92 L768,100 L765,92 L757,89 Z">
        <animate attributeName="opacity" values="1;0.25;1" dur="2.9s" repeatCount="indefinite"/>
      </path>
      <path d="M312,38 L314,32 L316,38 L322,40 L316,42 L314,48 L312,42 L306,40 Z">
        <animate attributeName="opacity" values="0.3;0.95;0.3" dur="3.3s" repeatCount="indefinite"/>
      </path>
      <path d="M618,46 L620,40 L622,46 L628,48 L622,50 L620,56 L618,50 L612,48 Z">
        <animate attributeName="opacity" values="0.85;0.2;0.85" dur="2.6s" repeatCount="indefinite"/>
      </path>
    </g>

    <!-- Decorative Script Flourish Frame -->
    <path d="M235,134 Q460,152 685,134" fill="none" stroke="#d946a6" stroke-width="2" stroke-linecap="round" opacity="0.45"/>

    <!-- Centerpiece Name Typography -->
    <text x="460" y="108" text-anchor="middle" fill="url(#nameGrad)" filter="url(#softGlow)"
          font-family="'Snell Roundhand', 'Brush Script MT', 'Segoe Script', 'Lucida Handwriting', cursive"
          font-size="64" font-style="italic" font-weight="700" letter-spacing="2.5">
      Shubhi Pandey
    </text>

    <!-- Subtle Subtitle -->
    <text x="460" y="152" text-anchor="middle" fill="#5c2d5c"
          font-family="'Trebuchet MS', 'Segoe UI', sans-serif"
          font-size="15.5" font-weight="600" letter-spacing="2.4">
      ✦ B.TECH CSE &nbsp;·&nbsp; DATA ANALYTICS &amp; AI/ML &nbsp;·&nbsp; SOFT-CODED CRAFT ✦
    </text>
  </g>

  <!-- Rounded Frame Border -->
  <rect x="1" y="1" width="918" height="233" rx="22" fill="none" stroke="#f4a8d4" stroke-width="2" opacity="0.8"/>
</svg>

<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Playfair+Display&weight=600&size=19&pause=1400&color=8B3A72&center=true&vCenter=true&width=720&lines=Turning+raw+datasets+into+clear+stories+%F0%9F%8E%80;Building+clean+interfaces+%26+AI%2FML+experiments+%E2%9C%A8;CSE+undergrad+%40+Dr.+B.+C.+Roy+Engineering+College+%F0%9F%92%96)](https://git.io/typing-svg)

<p>
  <a href="https://github.com/shubhigit25"><img src="https://img.shields.io/badge/GitHub-shubhigit25-f9a8d4?style=for-the-badge&logo=github&logoColor=4a1942&labelColor=fdf2f8" alt="GitHub"/></a>
  <a href="https://www.linkedin.com/in/shubhi-pandey-03a927370/"><img src="https://img.shields.io/badge/LinkedIn-Shubhi%20Pandey-d8b4fe?style=for-the-badge&logo=linkedin&logoColor=3b0764&labelColor=faf5ff" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Focus-Data%20%26%20AI%2FML-fbcfe8?style=for-the-badge&color=f472b6&labelColor=fff1f7" alt="Data & AI/ML"/>
</p>

</div>

---

## 🎀 About Me

<table>
  <tr>
    <td width="32%" align="center" valign="middle">
      <img src="./cartoon.webp.jpeg" width="215" alt="Shubhi Pandey cartoon avatar" style="border-radius: 18px;"/>
      <br/>
      <sub><i>pastel pixels &amp; curious code</i></sub>
    </td>
    <td width="68%" valign="middle">
      <h3>Hello, I'm Shubhi Pandey ✧</h3>
      <p>
        I'm a <strong>B.Tech Computer Science &amp; Engineering</strong> student at <strong>Dr. B. C. Roy Engineering College</strong> with a soft spot for thoughtful UI details, tidy SQL queries, and practical machine learning.
      </p>
      <ul>
        <li>🌸 <strong>What I build:</strong> Analytics workflows, portfolio trackers, forecasting prototypes, and crisp front-end components.</li>
        <li>🪻 <strong>How I work:</strong> Structured notebooks, reproducible scripts, and aesthetics that never sacrifice readability.</li>
        <li>💌 <strong>Current vibe:</strong> Blending coquette-pastel polish with serious engineering fundamentals.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🎓 Education & Activities

| Milestone / Focus | Institution / Context | Highlights |
| :--- | :--- | :--- |
| **B.Tech in Computer Science & Engineering** | Dr. B. C. Roy Engineering College | Core CS foundations, algorithms, databases, software engineering |
| **Data Analytics & AI/ML** | Academic Projects & Self-Study | Exploratory analysis with Pandas & NumPy, predictive modeling, SQL |
| **Student Developer Community** | Campus & Tech Events | Hands-on coding, collaborative builds, continuous technical upskilling |

---

## 🛠️ Tech Stack

<div align="center">

### Languages & Databases
<img src="https://img.shields.io/badge/Python-fbcfe8?style=for-the-badge&logo=python&logoColor=4a1942" alt="Python"/>
<img src="https://img.shields.io/badge/C-e9d5ff?style=for-the-badge&logo=c&logoColor=3b0764" alt="C"/>
<img src="https://img.shields.io/badge/JavaScript-fde2e4?style=for-the-badge&logo=javascript&logoColor=5c1d3d" alt="JavaScript"/>
<img src="https://img.shields.io/badge/HTML5-f5d0fe?style=for-the-badge&logo=html5&logoColor=4a1942" alt="HTML5"/>
<img src="https://img.shields.io/badge/CSS3-ddd6fe?style=for-the-badge&logo=css3&logoColor=3b0764" alt="CSS3"/>
<img src="https://img.shields.io/badge/MySQL-fce7f3?style=for-the-badge&logo=mysql&logoColor=4a1942" alt="MySQL"/>

### Data Science, Analytics & AI/ML
<img src="https://img.shields.io/badge/Pandas-f3e8ff?style=for-the-badge&logo=pandas&logoColor=3b0764" alt="Pandas"/>
<img src="https://img.shields.io/badge/NumPy-fce7f3?style=for-the-badge&logo=numpy&logoColor=4a1942" alt="NumPy"/>
<img src="https://img.shields.io/badge/Data%20Analytics-fbcfe8?style=for-the-badge&logoColor=4a1942" alt="Data Analytics"/>
<img src="https://img.shields.io/badge/AI%20%2F%20ML-e9d5ff?style=for-the-badge&logoColor=3b0764" alt="AI/ML"/>

</div>

---

## ✨ Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📈 Stock Portfolio Tracker</h3>
      <p>Tracks holdings, performance snapshots, and portfolio metrics in a clean, approachable workflow.</p>
      <p><code>Python</code> <code>Data Tracking</code> <code>Portfolio</code></p>
      <a href="https://github.com/shubhigit25/stock-portfolio-tracker">
        <img src="https://img.shields.io/badge/View%20Repository-ff8ec2?style=flat-square&logo=github&logoColor=ffffff" alt="Stock Portfolio Tracker Repo"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>📊 Sales Forecasting</h3>
      <p>Explores historical sales patterns, seasonality, and trend projections to support demand planning.</p>
      <p><code>Pandas</code> <code>NumPy</code> <code>Forecasting</code></p>
      <a href="https://github.com/shubhigit25">
        <img src="https://img.shields.io/badge/Explore%20on%20GitHub-c084fc?style=flat-square&logo=github&logoColor=ffffff" alt="Sales Forecasting"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⏱️ Stopwatch</h3>
      <p>Precision lap-ready timer built with responsive controls and distraction-free pastel styling.</p>
      <p><code>JavaScript</code> <code>HTML</code> <code>CSS</code></p>
      <a href="https://github.com/shubhigit25">
        <img src="https://img.shields.io/badge/Explore%20on%20GitHub-f472b6?style=flat-square&logo=github&logoColor=ffffff" alt="Stopwatch"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>🎀 Navigation Bar</h3>
      <p>Clean, adaptable navigation bar crafted for smooth layout hierarchy and modern web interfaces.</p>
      <p><code>HTML</code> <code>CSS</code> <code>UI Design</code></p>
      <a href="https://github.com/shubhigit25">
        <img src="https://img.shields.io/badge/Explore%20on%20GitHub-a855f7?style=flat-square&logo=github&logoColor=ffffff" alt="Navigation Bar"/>
      </a>
    </td>
  </tr>
</table>

---

## 🌷 Currently Learning

- 🧠 **Applied AI & Machine Learning:** Feature engineering, model evaluation, and real-world tabular pipelines.
- 📉 **Statistical & Visual Analytics:** Deeper SQL querying paired with clear storytelling in Python.
- 💎 **Interactive Front-End Craft:** Accessible micro-interactions, responsive layouts, and polished component systems.

---

## 🔥 GitHub Streak

<div align="center">

<a href="https://git.io/streak-stats">
  <img
    src="https://streak-stats.demolab.com?user=shubhigit25&theme=radical&background=FFF5FA&border=F3C6DE&stroke=E879F9&ring=EC4899&fire=A855F7&currStreakLabel=7C2D64&sideLabels=6B3FA0&currStreakNum=9D3B7D&sideNums=8B5CF6&dates=9D6B8B"
    alt="Shubhi Pandey GitHub Streak"
  />
</a>

</div>

---

## 💌 Connect With Me

<div align="center">

Whether it's data projects, ML experiments, internships, or collaborative builds — my inbox is always open.

<br/>

<a href="https://www.linkedin.com/in/shubhi-pandey-03a927370/">
  <img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-7c3aed?style=for-the-badge&logo=linkedin&logoColor=ffffff" alt="LinkedIn Profile"/>
</a>
<a href="https://github.com/shubhigit25">
  <img src="https://img.shields.io/badge/Follow%20on%20GitHub-db2777?style=for-the-badge&logo=github&logoColor=ffffff" alt="GitHub Profile"/>
</a>

</div>

<br/>

<div align="center">

<!-- ANIMATED FOOTER RIBBON -->
<svg width="100%" viewBox="0 0 920 115" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Animated pastel footer ribbon">
  <defs>
    <linearGradient id="footGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#ffd6e7"/>
      <stop offset="50%" stop-color="#f3d9ff"/>
      <stop offset="100%" stop-color="#e3d7ff"/>
    </linearGradient>
    <clipPath id="footClip">
      <rect x="0" y="0" width="920" height="115" rx="18"/>
    </clipPath>
  </defs>
  <g clip-path="url(#footClip)">
    <rect width="920" height="115" fill="url(#footGrad)"/>
    <path fill="#ffffff" opacity="0.55">
      <animate attributeName="d" dur="5s" repeatCount="indefinite" values="
        M0,36 C210,10 380,68 590,28 C740,0 845,48 920,26 L920,0 L0,0 Z;
        M0,24 C220,58 395,8 605,44 C750,68 850,14 920,38 L920,0 L0,0 Z;
        M0,36 C210,10 380,68 590,28 C740,0 845,48 920,26 L920,0 L0,0 Z
      "/>
    </path>
    <text x="460" y="64" text-anchor="middle" fill="#6d285a"
          font-family="'Snell Roundhand', 'Brush Script MT', 'Segoe Script', cursive"
          font-size="28" font-style="italic">
      Crafted with curiosity, caffeine &amp; pastel code 🎀
    </text>
    <text x="460" y="92" text-anchor="middle" fill="#7e4a8c"
          font-family="'Trebuchet MS', 'Segoe UI', sans-serif"
          font-size="12.5" letter-spacing="1.8">
      SHUBHI PANDEY · DURGAPUR, INDIA
    </text>
  </g>
  <rect x="1" y="1" width="918" height="113" rx="18" fill="none" stroke="#f0abfc" stroke-width="1.5"/>
</svg>

</div>
