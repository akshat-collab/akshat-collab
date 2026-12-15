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
  body {
    background: var(--bg);
    color: var(--text);
    font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    line-height: 1.6;
  }
  a { color: var(--accent); text-decoration: none; }
  a:hover { text-decoration: underline; }

  .hero {
    text-align: center;
    padding: 90px 20px 70px;
    background: linear-gradient(135deg, #07111f 0%, #102a43 35%, #243b70 70%, #5b2c83 100%);
  }
  .hero h1 {
    font-size: clamp(2.2rem, 7vw, 4rem);
    color: #fff;
    letter-spacing: 2px;
  }
  .hero p.role { color: #e2e8f0; margin-top: 8px; font-size: 1.1rem; }
  .typing {
    font-family: "JetBrains Mono", Consolas, monospace;
    color: var(--accent);
    margin-top: 18px;
    min-height: 1.6em;
    font-size: 1rem;
  }
  .typing::after { content: "▌"; animation: blink 1s steps(1) infinite; }
  @keyframes blink { 50% { opacity: 0; } }

  .links { margin-top: 26px; display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; }
  .btn {
    padding: 10px 20px;
    border-radius: 8px;
    font-weight: 600;
    color: #fff;
    transition: transform .2s;
  }
  .btn:hover { transform: translateY(-3px); text-decoration: none; }
  .btn.gh { background: #111827; border: 1px solid #374151; }
  .btn.li { background: #0a66c2; }
  .btn.pf { background: #7c3aed; }

  main { max-width: 1000px; margin: 0 auto; padding: 0 20px 60px; }
  section { padding: 50px 0 10px; border-bottom: 1px solid var(--line); }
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
  strong { color: #fff; }

  .stack-group { margin-bottom: 18px; }
  .stack-group h3 { font-size: .9rem; color: var(--muted); margin-bottom: 8px; text-transform: uppercase; letter-spacing: 1px; }
  .chips { display: flex; flex-wrap: wrap; gap: 8px; }
  .chip {
    background: var(--panel);
    border: 1px solid var(--line);
    padding: 6px 14px;
    border-radius: 999px;
    font-size: .9rem;
  }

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
  .card p { color: var(--text); font-size: .95rem; margin-bottom: 12px; }
  .tag {
    display: inline-block;
    font-size: .75rem;
    padding: 2px 10px;
    border-radius: 4px;
    background: #1e1b4b;
    color: #c4b5fd;
    margin: 0 4px 10px 0;
  }

  table { width: 100%; border-collapse: collapse; background: var(--panel); border-radius: 12px; overflow: hidden; }
  th, td { text-align: left; padding: 14px 18px; border-bottom: 1px solid var(--line); }
  th { color: var(--accent); font-size: .85rem; text-transform: uppercase; letter-spacing: 1px; }
  tr:last-child td { border-bottom: none; }

  .stats { display: flex; flex-wrap: wrap; gap: 16px; justify-content: center; }
  .stats img { max-width: 100%; }

  footer { text-align: center; padding: 50px 20px; background: linear-gradient(0deg, #5b2c83, #102a43 50%, #07111f); }
  footer h3 { font-family: "JetBrains Mono", Consolas, monospace; color: #fff; letter-spacing: 2px; }
  footer em { display: block; margin: 10px 0 18px; color: var(--text); }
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
    <div class="stack-group">
      <h3>Languages</h3>
      <div class="chips"><span class="chip">Python</span><span class="chip">Java</span><span class="chip">C++</span><span class="chip">JavaScript</span></div>
    </div>
    <div class="stack-group">
      <h3>AI / Machine Learning</h3>
      <div class="chips"><span class="chip">PyTorch</span><span class="chip">TensorFlow</span><span class="chip">scikit-learn</span></div>
    </div>
    <div class="stack-group">
      <h3>Development</h3>
      <div class="chips"><span class="chip">React</span><span class="chip">Node.js</span><span class="chip">HTML</span><span class="chip">CSS</span></div>
    </div>
    <div class="stack-group">
      <h3>Tools &amp; Cloud</h3>
      <div class="chips"><span class="chip">Git</span><span class="chip">GitHub</span><span class="chip">Docker</span><span class="chip">AWS</span><span class="chip">PostgreSQL</span><span class="chip">Linux</span></div>
    </div>
  </section>

  <section>
    <h2><span>03 /</span> GitHub Telemetry</h2>
    <div class="stats">
      <img height="170" src="https://github-readme-stats.vercel.app/api?username=akshat-collab&show_icons=true&hide_border=true&bg_color=07111F&title_color=55F2C2&icon_color=8B7CFF&text_color=CBD5E1&rank_icon=github" alt="GitHub statistics" />
      <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=akshat-collab&layout=compact&hide_border=true&bg_color=07111F&title_color=55F2C2&text_color=CBD5E1" alt="Most used languages" />
      <img width="100%" style="max-width:500px" src="https://streak-stats.demolab.com?user=akshat-collab&hide_border=true&background=07111F&ring=55F2C2&fire=FFB86B&currStreakLabel=55F2C2&sideLabels=CBD5E1&dates=94A3B8&currStreakNum=FFFFFF&sideNums=FFFFFF" alt="GitHub contribution streak" />
    </div>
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
    if (!deleting && char < text.length) {
      char++; setTimeout(tick, 60);
    } else if (!deleting) {
      deleting = true; setTimeout(tick, 1200);
    } else if (char > 0) {
      char--; setTimeout(tick, 30);
    } else {
      deleting = false; line = (line + 1) % lines.length; setTimeout(tick, 300);
    }
  }
  tick();
</script>
</body>
</html>
