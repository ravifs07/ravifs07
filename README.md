<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ravi Shah — GitHub Profile</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Fira+Code:wght@400;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0d1117;
    --surface: #161b22;
    --surface2: #1c2128;
    --border: #21262d;
    --text: #e6edf3;
    --muted: #8b949e;
    --accent: #38bdf8;
    --accent2: #818cf8;
    --accent3: #34d399;
    --accent4: #fb923c;
    --red: #f87171;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    min-height: 100vh;
    padding: 0;
  }

  .page {
    max-width: 860px;
    margin: 0 auto;
    padding: 32px 24px 64px;
  }

  /* Header */
  .hero {
    display: flex;
    align-items: center;
    gap: 28px;
    margin-bottom: 40px;
    padding-bottom: 32px;
    border-bottom: 1px solid var(--border);
  }

  .avatar-wrap {
    flex-shrink: 0;
    position: relative;
  }

  .avatar {
    width: 90px;
    height: 90px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 36px;
    font-weight: 700;
    color: #0d1117;
    letter-spacing: -1px;
  }

  .status-dot {
    position: absolute;
    bottom: 4px;
    right: 4px;
    width: 18px;
    height: 18px;
    background: var(--accent3);
    border-radius: 50%;
    border: 3px solid var(--bg);
  }

  .hero-info { flex: 1; }

  .hero-name {
    font-size: 28px;
    font-weight: 700;
    color: var(--text);
    letter-spacing: -0.5px;
    line-height: 1.1;
    margin-bottom: 4px;
  }

  .hero-handle {
    font-family: 'Fira Code', monospace;
    font-size: 14px;
    color: var(--accent);
    margin-bottom: 10px;
  }

  .typing-line {
    font-family: 'Fira Code', monospace;
    font-size: 15px;
    color: var(--accent);
    font-weight: 600;
    margin-bottom: 12px;
    min-height: 24px;
  }

  .typing-cursor {
    display: inline-block;
    width: 2px;
    height: 1em;
    background: var(--accent);
    margin-left: 2px;
    vertical-align: middle;
    animation: blink 1s step-end infinite;
  }

  @keyframes blink { 50% { opacity: 0; } }

  .hero-meta {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    font-size: 13px;
    color: var(--muted);
  }

  .meta-item {
    display: flex;
    align-items: center;
    gap: 5px;
  }

  .meta-item svg { flex-shrink: 0; }

  /* Section */
  .section {
    margin-bottom: 36px;
  }

  .section-title {
    font-size: 15px;
    font-weight: 600;
    color: var(--text);
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .section-title::after {
    content: '';
    flex: 1;
    height: 1px;
    background: var(--border);
  }

  /* About */
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }

  .about-item {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    font-size: 14px;
    color: var(--muted);
    line-height: 1.5;
  }

  .about-item .icon { font-size: 16px; flex-shrink: 0; }

  .about-item strong { color: var(--text); font-weight: 500; }

  /* Badges */
  .badge-group {
    margin-bottom: 12px;
  }

  .badge-label {
    font-size: 11px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--muted);
    margin-bottom: 8px;
  }

  .badges {
    display: flex;
    flex-wrap: wrap;
    gap: 7px;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 5px 11px;
    border-radius: 6px;
    font-size: 12px;
    font-weight: 600;
    font-family: 'Inter', sans-serif;
    letter-spacing: 0.01em;
  }

  .badge-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: currentColor;
    opacity: 0.7;
  }

  /* Project table */
  .projects { width: 100%; border-collapse: collapse; }

  .projects th {
    text-align: left;
    font-size: 11px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--muted);
    padding: 0 12px 10px 0;
    border-bottom: 1px solid var(--border);
  }

  .projects td {
    padding: 12px 12px 12px 0;
    border-bottom: 1px solid var(--border);
    vertical-align: top;
    font-size: 13.5px;
  }

  .projects tr:last-child td { border-bottom: none; }

  .proj-name {
    font-weight: 600;
    color: var(--accent);
    display: flex;
    align-items: center;
    gap: 6px;
    white-space: nowrap;
  }

  .proj-desc { color: var(--muted); line-height: 1.5; }

  .proj-tech {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
  }

  .tech-pill {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 2px 9px;
    font-size: 11.5px;
    color: var(--muted);
    white-space: nowrap;
  }

  /* Stats */
  .stats-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
  }

  .stat-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 18px;
    text-align: center;
  }

  .stat-num {
    font-size: 26px;
    font-weight: 700;
    color: var(--text);
    font-family: 'Fira Code', monospace;
    line-height: 1;
    margin-bottom: 4px;
  }

  .stat-num span {
    color: var(--accent);
  }

  .stat-label {
    font-size: 12px;
    color: var(--muted);
    font-weight: 500;
  }

  /* Socials */
  .socials {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }

  .social-btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 16px;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 600;
    text-decoration: none;
    transition: opacity 0.15s;
    cursor: default;
  }

  /* Quote */
  .quote {
    text-align: center;
    padding: 28px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    position: relative;
    overflow: hidden;
  }

  .quote::before {
    content: '"';
    position: absolute;
    top: -20px;
    left: 20px;
    font-size: 120px;
    color: var(--accent);
    opacity: 0.07;
    font-family: Georgia, serif;
    line-height: 1;
    pointer-events: none;
  }

  .quote-text {
    font-size: 15px;
    color: var(--muted);
    font-style: italic;
    line-height: 1.6;
    max-width: 540px;
    margin: 0 auto;
  }

  .quote-text strong { color: var(--accent); font-style: normal; }

  /* Lang bars */
  .lang-row {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 10px;
  }

  .lang-name {
    font-size: 13px;
    font-weight: 500;
    color: var(--text);
    width: 110px;
    flex-shrink: 0;
  }

  .lang-bar-bg {
    flex: 1;
    height: 7px;
    background: var(--surface2);
    border-radius: 10px;
    overflow: hidden;
  }

  .lang-bar {
    height: 100%;
    border-radius: 10px;
    transition: width 1s ease;
  }

  .lang-pct {
    font-family: 'Fira Code', monospace;
    font-size: 12px;
    color: var(--muted);
    width: 38px;
    text-align: right;
    flex-shrink: 0;
  }

  @media (max-width: 600px) {
    .hero { flex-direction: column; align-items: flex-start; gap: 16px; }
    .about-grid { grid-template-columns: 1fr; }
    .stats-grid { grid-template-columns: 1fr 1fr; }
    .hero-name { font-size: 22px; }
  }
</style>
</head>
<body>
<div class="page">

  <!-- HERO -->
  <div class="hero">
    <div class="avatar-wrap">
      <div class="avatar">RS</div>
      <div class="status-dot"></div>
    </div>
    <div class="hero-info">
      <div class="hero-name">Ravi Shah</div>
      <div class="hero-handle">@ravifs07</div>
      <div class="typing-line" id="typing"></div>
      <div class="hero-meta">
        <span class="meta-item">
          <svg width="13" height="13" viewBox="0 0 16 16" fill="var(--muted)"><path d="M8 0C3.58 0 0 3.58 0 8c0 4.42 3.58 8 8 8s8-3.58 8-8c0-4.42-3.58-8-8-8zm4.78 11.75l-1.42.78c-.32.18-.68.27-1.05.27H5.69c-.37 0-.73-.09-1.05-.27l-1.42-.78C2.68 11.23 2 10.26 2 9.19V6.81c0-1.07.68-2.04 1.72-2.56L5 3.69c.42-.23.9-.19 1.28.1L8 4.92l1.72-1.13c.38-.29.86-.33 1.28-.1l1.28.56C13.32 4.77 14 5.74 14 6.81v2.38c0 1.07-.68 2.04-1.72 2.56h.5z"/></svg>
          Bangalore, India
        </span>
        <span class="meta-item">
          <svg width="13" height="13" viewBox="0 0 16 16" fill="var(--muted)"><path d="M5.026 15c6.038 0 9.341-5.003 9.341-9.334q.002-.211-.006-.422A6.7 6.7 0 0 0 16 3.542a6.7 6.7 0 0 1-1.889.518 3.3 3.3 0 0 0 1.447-1.817 6.5 6.5 0 0 1-2.087.793A3.286 3.286 0 0 0 7.875 6.03a9.32 9.32 0 0 1-6.767-3.429 3.29 3.29 0 0 0 1.018 4.382A3.3 3.3 0 0 1 .64 6.575v.045a3.29 3.29 0 0 0 2.632 3.218 3.2 3.2 0 0 1-.865.115 3 3 0 0 1-.614-.057 3.28 3.28 0 0 0 3.067 2.277A6.6 6.6 0 0 1 .78 13.58a6 6 0 0 1-.78-.045A9.34 9.34 0 0 0 5.026 15"/></svg>
          @Vinit3153104
        </span>
        <span class="meta-item">
          <svg width="13" height="13" viewBox="0 0 16 16" fill="var(--muted)"><path d="M0 1.146C0 .513.526 0 1.175 0h13.65C15.474 0 16 .513 16 1.146v13.708c0 .633-.526 1.146-1.175 1.146H1.175C.526 16 0 15.487 0 14.854zm4.943 12.248V6.169H2.542v7.225zm-1.2-8.212c.837 0 1.358-.554 1.358-1.248-.015-.709-.52-1.248-1.342-1.248S2.4 3.226 2.4 3.934c0 .694.521 1.248 1.327 1.248zm4.908 8.212V9.359c0-.216.016-.432.08-.586.173-.431.568-.878 1.232-.878.869 0 1.216.662 1.216 1.634v3.865h2.401V9.25c0-2.22-1.184-3.252-2.764-3.252-1.274 0-1.845.7-2.165 1.193v.025h-.016l.016-.025V6.169h-2.4c.03.678 0 7.225 0 7.225z"/></svg>
          ravi-shah-667663204
        </span>
        <span class="meta-item">
          <svg width="13" height="13" viewBox="0 0 16 16" fill="var(--muted)"><path d="M2 2a2 2 0 0 0-2 2v8.01A2 2 0 0 0 2 14h5.5a.5.5 0 0 0 0-1H2a1 1 0 0 1-.966-.741l5.64-3.471L8 9.583l7-4.2V8.5a.5.5 0 0 0 1 0V4a2 2 0 0 0-2-2zm3.708 6.208L1 11.105V5.383zM1 4.217V4a1 1 0 0 1 1-1h12a1 1 0 0 1 1 1v.217l-7 4.2z"/></svg>
          ravishah3461@gmail.com
        </span>
      </div>
    </div>
  </div>

  <!-- ABOUT -->
  <div class="section">
    <div class="section-title">🧠 About Me</div>
    <div class="about-grid">
      <div class="about-item"><span class="icon">🔭</span><span>Currently learning at <strong>Learnbay</strong>, sharpening ML & AI expertise</span></div>
      <div class="about-item"><span class="icon">💡</span><span>Passionate about <strong>Machine Learning, Deep Learning & NLP</strong></span></div>
      <div class="about-item"><span class="icon">📊</span><span>Skilled in <strong>Power BI, Tableau & Excel</strong> for storytelling with data</span></div>
      <div class="about-item"><span class="icon">🤝</span><span>Open to collaborations on <strong>data science & analytics</strong> projects</span></div>
      <div class="about-item"><span class="icon">🌱</span><span>Exploring <strong>Time Series forecasting</strong> and <strong>Computer Vision</strong></span></div>
      <div class="about-item"><span class="icon">💬</span><span>Ask me anything about <strong>Data Science, Python & SQL</strong></span></div>
    </div>
  </div>

  <!-- TECH STACK -->
  <div class="section">
    <div class="section-title">🛠️ Tech Stack</div>

    <div class="badge-group">
      <div class="badge-label">Languages & Core</div>
      <div class="badges">
        <span class="badge" style="background:#1a3a5c;color:#38bdf8;border:1px solid #1e4976"><span class="badge-dot" style="color:#38bdf8"></span>Python</span>
        <span class="badge" style="background:#1a2e44;color:#60a5fa;border:1px solid #1e3a5a"><span class="badge-dot" style="color:#60a5fa"></span>SQL</span>
        <span class="badge" style="background:#1a2238;color:#818cf8;border:1px solid #262d50"><span class="badge-dot" style="color:#818cf8"></span>C</span>
      </div>
    </div>

    <div class="badge-group">
      <div class="badge-label">Machine Learning & AI</div>
      <div class="badges">
        <span class="badge" style="background:#1a3028;color:#34d399;border:1px solid #1e3d32"><span class="badge-dot" style="color:#34d399"></span>Scikit-Learn</span>
        <span class="badge" style="background:#2a1f10;color:#fb923c;border:1px solid #3a2a14"><span class="badge-dot" style="color:#fb923c"></span>TensorFlow</span>
        <span class="badge" style="background:#2a1515;color:#f87171;border:1px solid #3a1a1a"><span class="badge-dot" style="color:#f87171"></span>Keras</span>
        <span class="badge" style="background:#1a3028;color:#34d399;border:1px solid #1e3d32"><span class="badge-dot" style="color:#34d399"></span>Pandas</span>
        <span class="badge" style="background:#1a2238;color:#818cf8;border:1px solid #262d50"><span class="badge-dot" style="color:#818cf8"></span>NumPy</span>
        <span class="badge" style="background:#1a3a5c;color:#38bdf8;border:1px solid #1e4976"><span class="badge-dot" style="color:#38bdf8"></span>Statistics</span>
      </div>
    </div>

    <div class="badge-group">
      <div class="badge-label">Visualization & BI</div>
      <div class="badges">
        <span class="badge" style="background:#2a2010;color:#fbbf24;border:1px solid #3a2d14"><span class="badge-dot" style="color:#fbbf24"></span>Power BI</span>
        <span class="badge" style="background:#2a1f10;color:#fb923c;border:1px solid #3a2a14"><span class="badge-dot" style="color:#fb923c"></span>Tableau</span>
        <span class="badge" style="background:#1a3028;color:#34d399;border:1px solid #1e3d32"><span class="badge-dot" style="color:#34d399"></span>Excel</span>
        <span class="badge" style="background:#1a2238;color:#818cf8;border:1px solid #262d50"><span class="badge-dot" style="color:#818cf8"></span>Matplotlib</span>
      </div>
    </div>

    <div class="badge-group">
      <div class="badge-label">Databases & Cloud</div>
      <div class="badges">
        <span class="badge" style="background:#1a3a5c;color:#38bdf8;border:1px solid #1e4976"><span class="badge-dot" style="color:#38bdf8"></span>MySQL</span>
        <span class="badge" style="background:#1a3028;color:#34d399;border:1px solid #1e3d32"><span class="badge-dot" style="color:#34d399"></span>MongoDB</span>
        <span class="badge" style="background:#2a1515;color:#f87171;border:1px solid #3a1a1a"><span class="badge-dot" style="color:#f87171"></span>Oracle</span>
        <span class="badge" style="background:#2a2010;color:#fbbf24;border:1px solid #3a2d14"><span class="badge-dot" style="color:#fbbf24"></span>AWS</span>
        <span class="badge" style="background:#1a2e44;color:#60a5fa;border:1px solid #1e3a5a"><span class="badge-dot" style="color:#60a5fa"></span>MS SQL Server</span>
      </div>
    </div>
  </div>

  <!-- TOP LANGUAGES -->
  <div class="section">
    <div class="section-title">📈 Top Languages</div>
    <div id="langs">
      <div class="lang-row">
        <div class="lang-name">Jupyter NB</div>
        <div class="lang-bar-bg"><div class="lang-bar" style="width:72%;background:linear-gradient(90deg,#f97316,#fb923c)"></div></div>
        <div class="lang-pct">72%</div>
      </div>
      <div class="lang-row">
        <div class="lang-name">Python</div>
        <div class="lang-bar-bg"><div class="lang-bar" style="width:20%;background:linear-gradient(90deg,#3b82f6,#60a5fa)"></div></div>
        <div class="lang-pct">20%</div>
      </div>
      <div class="lang-row">
        <div class="lang-name">Other</div>
        <div class="lang-bar-bg"><div class="lang-bar" style="width:8%;background:linear-gradient(90deg,#8b5cf6,#a78bfa)"></div></div>
        <div class="lang-pct">8%</div>
      </div>
    </div>
  </div>

  <!-- PROJECTS -->
  <div class="section">
    <div class="section-title">📌 Featured Projects</div>
    <table class="projects">
      <thead>
        <tr>
          <th>Project</th>
          <th>Description</th>
          <th>Stack</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><span class="proj-name">🔬 Data Science Projects</span></td>
          <td class="proj-desc">End-to-end projects covering EDA, feature engineering & model deployment</td>
          <td><div class="proj-tech"><span class="tech-pill">Python</span><span class="tech-pill">Jupyter</span></div></td>
        </tr>
        <tr>
          <td><span class="proj-name">🤖 Machine Learning</span></td>
          <td class="proj-desc">Supervised & unsupervised algorithms on real-world datasets</td>
          <td><div class="proj-tech"><span class="tech-pill">Scikit-Learn</span><span class="tech-pill">Pandas</span></div></td>
        </tr>
        <tr>
          <td><span class="proj-name">🧬 Deep Learning</span></td>
          <td class="proj-desc">CNNs, RNNs & NLP models using modern frameworks</td>
          <td><div class="proj-tech"><span class="tech-pill">TensorFlow</span><span class="tech-pill">Keras</span></div></td>
        </tr>
        <tr>
          <td><span class="proj-name">🐍 Python Mini Projects</span></td>
          <td class="proj-desc">Fun, practical Python scripts and automation tools</td>
          <td><div class="proj-tech"><span class="tech-pill">Python</span></div></td>
        </tr>
        <tr>
          <td><span class="proj-name">🐢 Turtle Tricks</span></td>
          <td class="proj-desc">Creative visual coding with Python Turtle</td>
          <td><div class="proj-tech"><span class="tech-pill">Python</span></div></td>
        </tr>
      </tbody>
    </table>
  </div>

  <!-- STATS -->
  <div class="section">
    <div class="section-title">📊 GitHub Stats</div>
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-num"><span>10</span></div>
        <div class="stat-label">Repositories</div>
      </div>
      <div class="stat-card">
        <div class="stat-num"><span>6</span></div>
        <div class="stat-label">Followers</div>
      </div>
      <div class="stat-card">
        <div class="stat-num"><span>5</span></div>
        <div class="stat-label">Following</div>
      </div>
    </div>
  </div>

  <!-- SOCIALS -->
  <div class="section">
    <div class="section-title">🌐 Connect</div>
    <div class="socials">
      <span class="social-btn" style="background:#0077b5;color:#fff">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="currentColor"><path d="M0 1.146C0 .513.526 0 1.175 0h13.65C15.474 0 16 .513 16 1.146v13.708c0 .633-.526 1.146-1.175 1.146H1.175C.526 16 0 15.487 0 14.854zm4.943 12.248V6.169H2.542v7.225zm-1.2-8.212c.837 0 1.358-.554 1.358-1.248-.015-.709-.52-1.248-1.342-1.248S2.4 3.226 2.4 3.934c0 .694.521 1.248 1.327 1.248zm4.908 8.212V9.359c0-.216.016-.432.08-.586.173-.431.568-.878 1.232-.878.869 0 1.216.662 1.216 1.634v3.865h2.401V9.25c0-2.22-1.184-3.252-2.764-3.252-1.274 0-1.845.7-2.165 1.193v.025h-.016l.016-.025V6.169h-2.4c.03.678 0 7.225 0 7.225z"/></svg>
        LinkedIn
      </span>
      <span class="social-btn" style="background:#1da1f2;color:#fff">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="currentColor"><path d="M5.026 15c6.038 0 9.341-5.003 9.341-9.334q.002-.211-.006-.422A6.7 6.7 0 0 0 16 3.542a6.7 6.7 0 0 1-1.889.518 3.3 3.3 0 0 0 1.447-1.817 6.5 6.5 0 0 1-2.087.793A3.286 3.286 0 0 0 7.875 6.03a9.32 9.32 0 0 1-6.767-3.429 3.29 3.29 0 0 0 1.018 4.382A3.3 3.3 0 0 1 .64 6.575v.045a3.29 3.29 0 0 0 2.632 3.218 3.2 3.2 0 0 1-.865.115 3 3 0 0 1-.614-.057 3.28 3.28 0 0 0 3.067 2.277A6.6 6.6 0 0 1 .78 13.58a6 6 0 0 1-.78-.045A9.34 9.34 0 0 0 5.026 15"/></svg>
        Twitter
      </span>
      <span class="social-btn" style="background:linear-gradient(45deg,#f09433,#e6683c,#dc2743,#cc2366,#bc1888);color:#fff">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="currentColor"><path d="M8 0C5.829 0 5.556.01 4.703.048 3.85.088 3.269.222 2.76.42a3.9 3.9 0 0 0-1.417.923A3.9 3.9 0 0 0 .42 2.76C.222 3.268.087 3.85.048 4.7.01 5.555 0 5.827 0 8.001c0 2.172.01 2.444.048 3.297.04.852.174 1.433.372 1.942.205.526.478.972.923 1.417.444.445.89.719 1.416.923.51.198 1.09.333 1.942.372C5.555 15.99 5.827 16 8 16s2.444-.01 3.298-.048c.851-.04 1.434-.174 1.943-.372a3.9 3.9 0 0 0 1.416-.923c.445-.445.718-.891.923-1.417.197-.509.332-1.09.372-1.942C15.99 10.445 16 10.173 16 8s-.01-2.445-.048-3.299c-.04-.851-.175-1.433-.372-1.941a3.9 3.9 0 0 0-.923-1.417A3.9 3.9 0 0 0 13.24.42c-.51-.198-1.092-.333-1.943-.372C10.443.01 10.172 0 7.998 0zm-.717 1.442h.718c2.136 0 2.389.007 3.232.046.78.035 1.204.166 1.486.275.373.145.64.319.92.599s.453.546.598.92c.11.281.24.705.275 1.485.039.843.047 1.096.047 3.231s-.008 2.389-.047 3.232c-.035.78-.166 1.203-.275 1.485a2.5 2.5 0 0 1-.599.919c-.28.28-.546.453-.92.598-.28.11-.704.24-1.485.276-.843.038-1.096.047-3.232.047s-2.39-.009-3.233-.047c-.78-.036-1.203-.166-1.485-.276a2.5 2.5 0 0 1-.92-.598 2.5 2.5 0 0 1-.6-.92c-.109-.281-.24-.705-.275-1.485-.038-.843-.046-1.096-.046-3.233s.008-2.388.046-3.231c.036-.78.166-1.204.276-1.486.145-.373.319-.64.599-.92s.546-.453.92-.598c.282-.11.705-.24 1.485-.276.738-.034 1.024-.044 2.515-.045zm4.988 1.328a.96.96 0 1 0 0 1.92.96.96 0 0 0 0-1.92m-4.27 1.122a4.109 4.109 0 1 0 0 8.217 4.109 4.109 0 0 0 0-8.217m0 1.441a2.667 2.667 0 1 1 0 5.334 2.667 2.667 0 0 1 0-5.334"/></svg>
        Instagram
      </span>
      <span class="social-btn" style="background:#20beff;color:#fff">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="currentColor"><path d="M8 0C3.584 0 0 3.584 0 8s3.584 8 8 8c4.408 0 8-3.584 8-8S12.408 0 8 0zm5.904 5.288H11.44c-.256-1.032-.608-2.008-1.064-2.896 1.464.52 2.68 1.544 3.528 2.896zM8 1.44c.624.904 1.12 1.936 1.44 3.016H6.56C6.88 3.376 7.376 2.344 8 1.44zM1.44 9.6C1.312 9.072 1.248 8.544 1.248 8s.064-1.072.192-1.6H4.16c-.072.528-.112 1.056-.112 1.6s.04 1.072.112 1.6H1.44zm.656 1.248h2.464c.256 1.032.608 2.008 1.064 2.896-1.464-.52-2.68-1.544-3.528-2.896zm2.464-6.56H2.096C2.944 2.88 4.16 1.856 5.624 1.336 5.168 2.224 4.816 3.2 4.56 4.232zM8 14.56c-.624-.904-1.12-1.936-1.44-3.016h2.88C9.12 12.624 8.624 13.656 8 14.56zm1.76-4.264H6.24c-.08-.528-.128-1.056-.128-1.696s.048-1.168.128-1.696h3.52c.08.528.128 1.056.128 1.696s-.048 1.168-.128 1.696zm.192 4.112c.456-.888.808-1.864 1.064-2.896h2.464c-.848 1.352-2.064 2.376-3.528 2.896zm1.344-4.112c.072-.528.112-1.056.112-1.6s-.04-1.072-.112-1.6h2.72c.128.528.192 1.056.192 1.6s-.064 1.072-.192 1.6H11.296z"/></svg>
        Kaggle
      </span>
      <span class="social-btn" style="background:#00ea64;color:#1a1a1a">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="currentColor"><path d="M14.166 1.429a1.33 1.33 0 0 1 .708 1.213l-.01 7.666a1.33 1.33 0 0 1-.695 1.164L8.9 14.293a1.33 1.33 0 0 1-1.802-.49l-.622-1.047 1.57-.807.344.526.1.085.11.027.108-.014.1-.056 4.496-2.655.038-.035.025-.046.012-.056V4.912l-.01-.056-.03-.049-.043-.038L8.8 2.115l-.11-.027-.108.014-.1.056L4 4.783l-.013.064v5.329l1.498-.883V7.797l-.012-.056-.033-.048-.093-.061-.084-.012-.086.021-.07.049-1.498.883-.01-5.6a1.33 1.33 0 0 1 .68-1.165L9.56.408a1.33 1.33 0 0 1 1.293.025z"/></svg>
        HackerRank
      </span>
    </div>
  </div>

  <!-- QUOTE -->
  <div class="quote">
    <div class="quote-text">
      "Data is the new oil — but like oil, it's valuable only when <strong>refined</strong>."
    </div>
  </div>

</div>

<script>
  // Typing animation
  const phrases = [
    "Data Scientist | ML Engineer",
    "Python · SQL · Deep Learning",
    "Turning data into decisions",
    "NLP · Time Series · Computer Vision"
  ];
  let pIdx = 0, cIdx = 0, deleting = false;
  const el = document.getElementById('typing');

  function type() {
    const current = phrases[pIdx];
    if (!deleting) {
      el.innerHTML = current.slice(0, cIdx + 1) + '<span class="typing-cursor"></span>';
      cIdx++;
      if (cIdx === current.length) {
        deleting = true;
        setTimeout(type, 1800);
        return;
      }
    } else {
      el.innerHTML = current.slice(0, cIdx - 1) + '<span class="typing-cursor"></span>';
      cIdx--;
      if (cIdx === 0) {
        deleting = false;
        pIdx = (pIdx + 1) % phrases.length;
      }
    }
    setTimeout(type, deleting ? 45 : 70);
  }
  type();
</script>
</body>
</html>
