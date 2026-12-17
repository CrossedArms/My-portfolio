<!DOCTYPE html>
<html lang="en-GB">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Venzyl Mascarenhas | Cyber Security Student</title>
<meta name="description" content="Portfolio of Venzyl Mascarenhas, BSc Cyber Security student at Nottingham Trent University with IT support experience.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Public+Sans:wght@400;600&family=Source+Serif+4:wght@500;700&display=swap" rel="stylesheet">
<style>
  :root {
    --paper: #f6f7f5;
    --ink: #17222b;
    --muted: #55626d;
    --brand: #0f4c5c;
    --signal: #c8641b;
    --line: #d5dad8;
    --panel: #ffffff;
    --serif: "Source Serif 4", Georgia, "Times New Roman", serif;
    --sans: "Public Sans", "Segoe UI", Arial, sans-serif;
  }
  * { box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body {
    margin: 0;
    background: var(--paper);
    color: var(--ink);
    font: 1.05rem/1.65 var(--sans);
  }
  a { color: var(--brand); }
  a:focus-visible, summary:focus-visible { outline: 3px solid var(--signal); outline-offset: 3px; }
  .wrap { max-width: 62rem; margin: 0 auto; padding: 0 1.25rem; }

  header.site { border-bottom: 1px solid var(--line); background: var(--panel); }
  header.site .wrap { display: flex; flex-wrap: wrap; gap: .5rem 2rem; align-items: center; justify-content: space-between; padding-top: .9rem; padding-bottom: .9rem; }
  .brand { font-family: var(--serif); font-weight: 700; font-size: 1.15rem; color: var(--ink); text-decoration: none; }
  nav ul { list-style: none; display: flex; flex-wrap: wrap; gap: .25rem 1.5rem; margin: 0; padding: 0; }
  nav a { text-decoration: none; font-weight: 600; font-size: .95rem; color: var(--ink); padding: .25rem 0; border-bottom: 2px solid transparent; }
  nav a:hover { border-bottom-color: var(--signal); }

  .hero { padding: 4.5rem 0 3.5rem; }
  .hero h1 { font-family: var(--serif); font-size: clamp(2.4rem, 6vw, 4rem); line-height: 1.1; margin: 0 0 1rem; max-width: 18ch; color: var(--brand); }
  .hero p.lead { font-size: 1.25rem; max-width: 40rem; margin: 0 0 1.5rem; }
  .facts { display: flex; flex-wrap: wrap; gap: .5rem 1.5rem; padding: 0; margin: 0; list-style: none; color: var(--muted); font-size: .95rem; }

  section { padding: 3rem 0; border-top: 1px solid var(--line); }
  h2 { font-family: var(--serif); font-size: 1.9rem; margin: 0 0 1.25rem; color: var(--brand); }
  h3 { font-family: var(--serif); font-size: 1.25rem; margin: 0 0 .4rem; }
  .prose { max-width: 40rem; }
  .prose p { margin: 0 0 1rem; }

  table { width: 100%; border-collapse: collapse; background: var(--panel); border: 1px solid var(--line); }
  th, td { text-align: left; vertical-align: top; padding: .8rem 1rem; border-bottom: 1px solid var(--line); }
  th { background: #e9eeed; font-size: .9rem; }
  .scroll { overflow-x: auto; }
  .todo { color: var(--signal); font-weight: 600; }

  .project { background: var(--panel); border: 1px solid var(--line); border-left: 5px solid var(--brand); padding: 1.25rem 1.5rem; margin-bottom: 1.25rem; }
  .project dl { margin: .75rem 0 0; display: grid; grid-template-columns: 9rem 1fr; gap: .4rem 1rem; }
  .project dt { font-weight: 600; }
  .project dd { margin: 0; }
  @media (max-width: 36rem) { .project dl { grid-template-columns: 1fr; } .project dd { margin-bottom: .5rem; } }

  footer { border-top: 1px solid var(--line); padding: 2rem 0 3rem; color: var(--muted); font-size: .95rem; }
</style>
</head>
<body>

<header class="site">
  <div class="wrap">
    <a class="brand" href="#top">Venzyl Mascarenhas</a>
    <nav aria-label="Main">
      <ul>
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#log">Learning log</a></li>
      </ul>
    </nav>
  </div>
</header>

<main id="top">

  <div class="hero">
    <div class="wrap">
      <h1>Cyber security student who started in IT support.</h1>
      <p class="lead">I study BSc (Hons) Cyber Security at Nottingham Trent University. I want to build a security career on a solid base of helping real users and looking after real systems.</p>
      <ul class="facts">
        <li>Nottingham, UK</li>
        <li>English and Portuguese (fluent)</li>
        <li><a href="mailto:18mascarenhas@gmail.com">18mascarenhas@gmail.com</a></li>
      </ul>
    </div>
  </div>

  <section id="about">
    <div class="wrap">
      <h2>About me</h2>
      <div class="prose">
        <p>I came into cyber security through IT support. I completed a T Level in Digital Support Services at Leicester College (Merit), then did a work placement at Trelleborg, where I set up laptops, desktops and printers, installed and updated software, and followed data protection and confidentiality procedures.</p>
        <p>I want to work in cyber security, starting from a strong foundation in supporting users and systems. I understand how everyday IT problems feel for the people who have them, and I take care with company data. My work in a school, a restaurant and a care home has taught me to communicate clearly, work in a team and stay organised when things are busy.</p>
        <p class="todo">[Add 2–3 sentences on your values, for example integrity, care for others and continuous learning, and the area of cyber security you want to move into.]</p>
      </div>
    </div>
  </section>

  <section id="skills">
    <div class="wrap">
      <h2>Skills and achievements</h2>
      <div class="scroll">
        <table>
          <thead>
            <tr><th scope="col">Skill</th><th scope="col">Where I have shown it</th></tr>
          </thead>
          <tbody>
            <tr><td>Helping users with IT problems</td><td>IT support placement at Trelleborg. <span class="todo">[Add a specific example of a problem you solved.]</span></td></tr>
            <tr><td>Setting up computers, laptops and printers</td><td>Set up laptops, desktops and printers during my Trelleborg placement.</td></tr>
            <tr><td>Installing and updating software</td><td>Installed software, ran updates and did routine maintenance at Trelleborg.</td></tr>
            <tr><td>Microsoft Office 365</td><td>Word, Excel, Outlook and Teams. <span class="todo">[Link to a document or spreadsheet you made, if you can share one.]</span></td></tr>
            <tr><td>Basic system administration</td><td><span class="todo">[Describe where, or link to a project below.]</span></td></tr>
            <tr><td>Data security and confidentiality</td><td>Followed data protection, confidentiality and health and safety rules on placement.</td></tr>
            <tr><td>Communication and teamwork</td><td>Front of house at Shrimp &amp; Co, supporting residents at Hayes Park Nursing Home, and assisting in the classroom at Taylor Road Primary School.</td></tr>
            <tr><td>Time management and organisation</td><td><span class="todo">[Add an example, such as balancing part-time work with study.]</span></td></tr>
          </tbody>
        </table>
      </div>

      <h3 style="margin-top:2rem">Achievements</h3>
      <ul>
        <li>T Level in Digital Support Services, Leicester College: Merit (equivalent to BBB)</li>
        <li>GCSE Information Technology: Distinction (2023)</li>
        <li class="todo">[Add any CPD certificates or badges as you earn them.]</li>
      </ul>
    </div>
  </section>

  <section id="projects">
    <div class="wrap">
      <h2>Projects and examples</h2>
      <p class="prose">Each project shows one or more of the skills above. Copy this block for each one.</p>

      <article class="project">
        <h3>[Project title]</h3>
        <dl>
          <dt>Goal</dt><dd class="todo">[What were you trying to do, and why?]</dd>
          <dt>What I did</dt><dd class="todo">[The steps you took, in your own words.]</dd>
          <dt>Tools used</dt><dd class="todo">[Software, hardware, languages.]</dd>
          <dt>Result</dt><dd class="todo">[What worked, with a screenshot or link.]</dd>
          <dt>What I learned</dt><dd class="todo">[What you would do differently next time.]</dd>
          <dt>Skills shown</dt><dd class="todo">[Which rows of the skills table this supports.]</dd>
        </dl>
      </article>
    </div>
  </section>

  <section id="log">
    <div class="wrap">
      <h2>Learning log</h2>
      <p class="prose">Reflections on my continuing professional development (CPD) activities. The full reflective log is submitted alongside this portfolio.</p>
      <div class="scroll">
        <table>
          <thead>
            <tr><th scope="col">Date</th><th scope="col">Activity</th><th scope="col">Hours</th><th scope="col">What I learned and what I will do next</th></tr>
          </thead>
          <tbody>
            <tr>
              <td class="todo">[Date]</td>
              <td class="todo">[Activity]</td>
              <td class="todo">[0]</td>
              <td class="todo">[Short reflection]</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>

</main>

<footer>
  <div class="wrap">
    <p>Venzyl Sucorro Mascarenhas · BSc (Hons) Cyber Security, Nottingham Trent University</p>
  </div>
</footer>

</body>
</html>
