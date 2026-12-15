<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Akshat Singh | AI/ML Researcher & Software Engineer</title>
<style>
  :root {
    --bg: #07111f;
    --panel: #0b1727;
    --line: #1c2c45;
    --text: #cbd5e1;
    --muted: #94a3b8;
    --accent: #55f2c2;
    --violet: #8b7cff;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    line-height: 1.6;
  }
  a { color: var(--accent); text-decoration: none; }
  a:hover { text-decoration: underline; }
  strong { color: #fff; }

  /* Hero */
  .hero {
    text-align: center;
    padding: 100px 20px 80px;
    background: linear-gradient(135deg, #07111f 0%, #102a43 35%, #243b70 70%, #5b2c83 100%);
    position: relative;
    overflow: hidden;
  }
  .hero::before, .hero::after {
    content: "";
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    opacity: .35;
    animation: float 9s ease-in-out infinite;
  }
  .hero::before { width: 280px; height: 280px; background: var(--accent); top: -80px; left: -60px; }
  .hero::after { width: 320px; height: 320px; background: var(--violet); bottom: -120px; right: -80px; animation-delay: -4s; }
  @keyframes float { 50% { transform: translate(30px, 20px); } }
  .hero > * { position: relative; z-index: 1; }
  .hero h1 { font-size: clamp(2.2rem, 7vw, 4rem); color: #fff; letter-spacing: 3px; }
  .hero p.role { color: #e2e8f0; margin-top: 8px; font-size: 1.1rem; }
  .typing {
    font-family: "JetBrains Mono", Consolas, monospace;
    color: var(--accent);
    margin-top: 18px;
    min-height: 1.6em;
  }
  .typing::after { content: "▌"; animation: blink 1s steps(1) infinite; }
  @keyframes blink { 50% { opacity: 0; } }

  .links { margin-top: 28px; display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; }
  .btn {
    padding: 10px 22px;
    border-radius: 8px;
    font-weight: 600;
    color: #fff;
    transition: transform .2s, box-shadow .2s;
  }
  .btn:hover { transform: translateY(-3px); text-decoration: none; box-shadow: 0 8px 20px rgba(0,0,0,.35); }
  .btn.gh { background: #111827; border: 1px solid #374151; }
  .btn.li { background: #0a66c2; }
  .btn.pf { background: #7c3aed; }

  /* Layout */
  main { max-width: 1000px; margin: 0 auto; padding: 0 20px 60px; }
  section { padding: 50px 0 40px; border-bottom: 1px solid var(--line); }
  section:last-of-type { border-bottom: none; }
  h2 {
    font-family: "JetBrains Mono", Consolas, monospace;
    color: var(--accent);
    font-size: 1.2rem;
    margin-bottom: 20px;
  }
  h2 span { color: var(--muted); }

  ul.about { padding-left: 20px; margin-top: 14px; }
  ul.about li { margin-bottom: 6px; }

  /* Tech stack */
  .stack-group { margin-bottom: 18px; }
  .stack-group h3 { font-size: .85rem; color: var(--muted); margin-bottom: 8px; text-transform: uppercase; letter-spacing: 1px; }
  .chips { display: flex; flex-wrap: wrap; gap: 8px; }
  .chip {
    background: var(--panel);
    border: 1px solid var(--line);
    padding: 6px 14px;
    border-radius: 999px;
    font-size: .9rem;
    transition: border-color .2s, color .2s;
  }
  .chip:hover { border-color: var(--accent); color: #fff; }

  /* GitHub stats */
  .stat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 14px; margin-bottom: 22px; }
  .stat {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 18px;
    text-align: center;
  }
  .stat b { display: block; font-size: 1.9rem; color: var(--accent); font-family: "JetBrains Mono", Consolas, monospace; }
  .stat small { color: var(--muted); text-transform: uppercase; letter-spacing: 1px; font-size: .72rem; }
  .repo-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 12px; }
  .repo {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 14px 16px;
    font-size: .92rem;
  }
  .repo a { font-weight: 600; }
  .repo p { color: var(--muted); font-size: .85rem; margin-top: 4px; }
  .note { color: var(--muted); font-size: .85rem; margin-top: 14px; }

  /* Projects */
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 18px; }
  .card {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 22px;
    transition: transform .2s, border-color .2s;
  }
  .card:hover { transform: translateY(-4px); border-color: var(--violet); }
  .card h3 { color: #fff; font-size: 1.1rem; margin-bottom: 8px; }
  .card p { font-size: .95rem; margin-bottom: 12px; }
  .tag {
    display: inline-block;
    font-size: .75rem;
    padding: 2px 10px;
    border-radius: 4px;
    background: #1e1b4b;
    color: #c4b5fd;
    margin: 0 4px 10px 0;
  }

  /* Table */
  .table-wrap { overflow-x: auto; border-radius: 12px; border: 1px solid var(--line); }
  table { width: 100%; border-collapse: collapse; background: var(--panel); }
  th, td { text-align: left; padding: 14px 18px; border-bottom: 1px solid var(--line); }
  th { color: var(--accent); font-size: .8rem; text-transform: uppercase; letter-spacing: 1px; }
  tr:last-child td { border-bottom: none; }

  /* Footer */
  footer { text-align: center; padding: 60px 20px; background: linear-gradient(0deg, #5b2c83, #102a43 50%, #07111f); }
  footer h3 { font-family: "JetBrains Mono", Consolas, monospace; color: #fff; letter-spacing: 2px; }
  footer em { display: block; margin: 10px 0 18px; }
  footer a { margin: 0 8px; color: #fff; }
</style>
</head>
<body>

<header class="hero">
  <h1>AKSHAT SINGH</h1>
  <p class="role">AI/ML Researcher | Software Engineer</p>
  <div class="typing" id="typing"></div>
  <div class="links">
    <a class="btn gh" href="https://github.com/akshat-collab" target="_blank" rel="noopener">GitHub</a>
    <a class="btn li" href="https://www.linkedin.com/in/akshat-singh-1103a0370/" target="_blank" rel="noopener">LinkedIn</a>
    <a class="btn pf" href="https://portfolio-akshat-henna.vercel.app" target="_blank" rel="noopener">Portfolio</a>
  </div>
</header>

<main>
  <section>
    <h2><span>01 /</span> About</h2>
    <p>I'm a B.Tech student interested in the intersection of <strong>Artificial Intelligence, Machine Learning, and Software Engineering</strong>. I enjoy exploring research ideas, building practical tools, and turning complex problems into useful products.</p>
    <ul class="about">
      <li>Exploring <strong>Federated Learning, Generative AI, and Reinforcement Learning</strong></li>
      <li>Interested in <strong>neuro-symbolic AI</strong> and computational neuroscience</li>
      <li>Building across the ML and software development stack</li>
      <li>Always learning, experimenting, and improving through projects</li>
    </ul>
  </section>

  <section>
    <h2><span>02 /</span> Tech Stack</h2>
    <div class="stack-group"><h3>Languages</h3>
      <div class="chips"><span class="chip">Python</span><span class="chip">Java</span><span class="chip">C++</span><span class="chip">JavaScript</span></div></div>
    <div class="stack-group"><h3>AI / Machine Learning</h3>
      <div class="chips"><span class="chip">PyTorch</span><span class="chip">TensorFlow</span><span class="chip">scikit-learn</span></div></div>
    <div class="stack-group"><h3>Development</h3>
      <div class="chips"><span class="chip">React</span><span class="chip">Node.js</span><span class="chip">HTML</span><span class="chip">CSS</span></div></div>
    <div class="stack-group"><h3>Tools &amp; Cloud</h3>
      <div class="chips"><span class="chip">Git</span><span class="chip">GitHub</span><span class="chip">Docker</span><span class="chip">AWS</span><span class="chip">PostgreSQL</span><span class="chip">Linux</span></div></div>
  </section>

  <section>
    <h2><span>03 /</span> GitHub Telemetry</h2>
    <div class="stat-grid">
      <div class="stat"><b id="s-repos">–</b><small>Public repos</small></div>
      <div class="stat"><b id="s-followers">–</b><small>Followers</small></div>
      <div class="stat"><b id="s-following">–</b><small>Following</small></div>
      <div class="stat"><b id="s-stars">–</b><small>Total stars</small></div>
    </div>
    <div class="repo-list" id="repo-list"></div>
    <p class="note" id="gh-note">Loading live data from GitHub… <a href="https://github.com/akshat-collab" target="_blank" rel="noopener">View full profile ↗</a></p>
  </section>

  <section>
    <h2><span>04 /</span> Selected Projects</h2>
    <div class="grid">
      <div class="card">
        <h3>Federated Generative AI with GPT-2</h3>
        <p>Exploring federated learning workflows for generative language models.</p>
        <span class="tag">Python</span><span class="tag">PyTorch</span><span class="tag">Flower</span><br />
        <a href="https://github.com/akshat-collab/Fedrate-learning-project" target="_blank" rel="noopener">View repository ↗</a>
      </div>
      <div class="card">
        <h3>Dopamine-Modulated Reinforcement Learning</h3>
        <p>A computational neuroscience project exploring Q-learning with dopamine-modulated learning mechanisms.</p>
        <span class="tag">Python</span><span class="tag">Reinforcement Learning</span><br />
        <a href="https://github.com/akshat-collab/Nueroscience-with-RL" target="_blank" rel="noopener">View repository ↗</a>
      </div>
      <div class="card">
        <h3>Multi-Function AI Assistant</h3>
        <p>A collection of AI-assisted workflows and practical developer utilities.</p>
        <span class="tag">AI</span><span class="tag">Python</span><br />
        <a href="https://github.com/akshat-collab?tab=repositories" target="_blank" rel="noopener">Explore repositories ↗</a>
      </div>
      <div class="card">
        <h3>Career AI Advisor</h3>
        <p>An AI-focused project exploring personalized career guidance and recommendation workflows.</p>
        <span class="tag">Generative AI</span><span class="tag">Python</span><br />
        <a href="https://github.com/akshat-collab?tab=repositories" target="_blank" rel="noopener">Explore repositories ↗</a>
      </div>
    </div>
  </section>

  <section>
    <h2><span>05 /</span> Research Radar</h2>
    <div class="table-wrap">
      <table>
        <thead><tr><th>Research area</th><th>Current interest</th></tr></thead>
        <tbody>
          <tr><td>Federated Learning</td><td>Distributed and privacy-aware model training</td></tr>
          <tr><td>Neuro-symbolic AI</td><td>Combining learning with structured reasoning</td></tr>
          <tr><td>Reinforcement Learning</td><td>Learning, decision-making, and adaptive systems</td></tr>
          <tr><td>Generative AI</td><td>Language models and generative applications</td></tr>
          <tr><td>Computational Neuroscience</td><td>Learning mechanisms inspired by the brain</td></tr>
        </tbody>
      </table>
    </div>
  </section>
</main>

<footer>
  <h3>BUILD • LEARN • RESEARCH • REPEAT</h3>
  <em>"The best way to understand an idea is to build something with it."</em>
  <a href="https://github.com/akshat-collab">GitHub</a> ·
  <a href="https://www.linkedin.com/in/akshat-singh-1103a0370/">LinkedIn</a> ·
  <a href="https://portfolio-akshat-henna.vercel.app">Portfolio</a>
</footer>

<script>
  // Typing animation
  const lines = [
    "Building intelligent systems",
    "Exploring Federated & Generative AI",
    "Turning research into real-world products",
    "Learning, building, and shipping"
  ];
  const el = document.getElementById("typing");
  let line = 0, char = 0, deleting = false;
  function tick() {
    const text = lines[line];
    el.textContent = text.slice(0, char);
    if (!deleting && char < text.length) { char++; setTimeout(tick, 60); }
    else if (!deleting) { deleting = true; setTimeout(tick, 1200); }
    else if (char > 0) { char--; setTimeout(tick, 30); }
    else { deleting = false; line = (line + 1) % lines.length; setTimeout(tick, 300); }
  }
  tick();

  // Live GitHub data (falls back gracefully)
  const USER = "akshat-collab";
  const esc = s => String(s ?? "").replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));

  async function loadGitHub() {
    const note = document.getElementById("gh-note");
    try {
      const [uRes, rRes] = await Promise.all([
        fetch(`https://api.github.com/users/${USER}`),
        fetch(`https://api.github.com/users/${USER}/repos?sort=updated&per_page=100`)
      ]);
      if (!uRes.ok || !rRes.ok) throw new Error("API unavailable");
      const user = await uRes.json();
      const repos = await rRes.json();

      document.getElementById("s-repos").textContent = user.public_repos;
      document.getElementById("s-followers").textContent = user.followers;
      document.getElementById("s-following").textContent = user.following;
      document.getElementById("s-stars").textContent =
        repos.reduce((n, r) => n + (r.stargazers_count || 0), 0);

      document.getElementById("repo-list").innerHTML = repos
        .filter(r => !r.fork)
        .slice(0, 6)
        .map(r => `
          <div class="repo">
            <a href="${esc(r.html_url)}" target="_blank" rel="noopener">${esc(r.name)}</a>
            <p>${esc(r.description || "No description")}${r.language ? " · " + esc(r.language) : ""}</p>
          </div>`).join("");

      note.innerHTML = `Recently updated repositories · <a href="https://github.com/${USER}" target="_blank" rel="noopener">View full profile ↗</a>`;
    } catch (e) {
      note.innerHTML = `Live stats are unavailable right now (GitHub API limit or offline). <a href="https://github.com/${USER}" target="_blank" rel="noopener">View my GitHub profile ↗</a>`;
    }
  }
  loadGitHub();
</script>
</body>
</html>
