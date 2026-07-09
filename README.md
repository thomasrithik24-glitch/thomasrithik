[index (4).html](https://github.com/user-attachments/files/29860163/index.4.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Thomas Rithik L — Video Editor & Visual Storyteller</title>
<meta name="description" content="Video Editor & Visual Storyteller — Chennai. Portfolio of Thomas Rithik L.">

<!-- ============================================================
     EDIT ME FIRST: search for "EDIT:" comments throughout this file
     to quickly update contact info, jobs, links and copy.
     ============================================================ -->

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Anton&family=Space+Grotesk:wght@400;500;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">

<style>
/* =================== TOKENS =================== */
:root{
  --bg:            #0a0b0d;
  --bg-raised:     #131519;
  --bg-raised-2:   #1a1d22;
  --ink:           #edeae2;
  --ink-dim:       #8b8d93;
  --ink-faint:     #55585f;
  --teal:          #22c7b4;
  --teal-dim:      #17766c;
  --amber:         #ff8a3d;
  --amber-dim:     #a85a26;
  --rec:           #ff4433;
  --line:          rgba(237,234,226,0.10);
  --line-strong:   rgba(237,234,226,0.20);

  --display: 'Anton', sans-serif;
  --body:    'Space Grotesk', sans-serif;
  --mono:    'JetBrains Mono', monospace;

  --edge: clamp(20px, 5vw, 64px);
}

*{ margin:0; padding:0; box-sizing:border-box; }
html{ scroll-behavior:smooth; }
body{
  background:var(--bg);
  color:var(--ink);
  font-family:var(--body);
  overflow-x:hidden;
  cursor:default;
}
::selection{ background:var(--amber); color:#0a0b0d; }

a{ color:inherit; text-decoration:none; }
button{ font-family:inherit; background:none; border:none; color:inherit; cursor:pointer; }
img{ max-width:100%; display:block; }

.eyebrow{
  font-family:var(--mono);
  font-size:11px;
  letter-spacing:.18em;
  text-transform:uppercase;
  color:var(--teal);
  display:flex;
  align-items:center;
  gap:10px;
}
.eyebrow::before{
  content:'';
  width:16px; height:1px;
  background:var(--teal);
  display:inline-block;
}

h1,h2,h3{ font-family:var(--display); font-weight:400; text-transform:uppercase; letter-spacing:.01em; line-height:0.95; }

.section{ padding:120px var(--edge); position:relative; }
@media(max-width:720px){ .section{ padding:80px var(--edge); } }
.section-head{ display:flex; justify-content:space-between; align-items:flex-end; gap:24px; margin-bottom:64px; flex-wrap:wrap; }
.section-title{ font-size:clamp(38px,6vw,72px); }
.tc{ font-family:var(--mono); font-size:12px; color:var(--ink-faint); letter-spacing:.08em; }

/* film grain overlay */
.grain{
  position:fixed; inset:0; z-index:9998; pointer-events:none;
  opacity:.05; mix-blend-mode:overlay;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  animation:grain 1s steps(4) infinite;
}
@keyframes grain{ 0%,100%{transform:translate(0,0)} 50%{transform:translate(-2%,2%)} }

/* progress scrub bar */
.scrub{ position:fixed; top:0; left:0; width:100%; height:3px; z-index:9999; background:var(--line); }
.scrub-fill{ height:100%; width:0%; background:linear-gradient(90deg,var(--teal),var(--amber)); transform-origin:left; position:relative; }
.scrub-fill::after{
  content:''; position:absolute; right:-5px; top:-4px; width:0;height:0;
  border-left:5px solid transparent; border-right:5px solid transparent; border-top:8px solid var(--amber);
}

/* custom cursor */
.cursor{
  position:fixed; width:28px; height:28px; border:1px solid var(--ink);
  border-radius:50%; pointer-events:none; z-index:9999;
  transform:translate(-50%,-50%); transition:width .2s,height .2s,border-color .2s,background .2s;
  mix-blend-mode:difference;
  display:none;
}
@media(hover:hover) and (pointer:fine){ .cursor{ display:block; } }
.cursor.hover{ width:52px; height:52px; background:var(--ink); }

/* =================== NAV =================== */
.nav{
  position:fixed; top:0; left:0; width:100%; z-index:900;
  display:flex; justify-content:space-between; align-items:center;
  padding:20px var(--edge); font-family:var(--mono); font-size:12px;
  letter-spacing:.1em; text-transform:uppercase;
  background:linear-gradient(to bottom, rgba(10,11,13,.85), transparent);
  backdrop-filter:blur(2px);
}
.nav-logo{ font-family:var(--display); font-size:20px; letter-spacing:.05em; }
.nav-logo span{ color:var(--amber); }
.nav-links{ display:flex; gap:28px; }
.nav-links a{ color:var(--ink-dim); position:relative; padding-bottom:4px; }
.nav-links a:hover{ color:var(--ink); }
.nav-links a::after{
  content:''; position:absolute; left:0; bottom:0; width:0; height:1px; background:var(--amber); transition:width .25s;
}
.nav-links a:hover::after{ width:100%; }
.rec{ display:flex; align-items:center; gap:6px; color:var(--ink-dim); }
.rec-dot{ width:7px; height:7px; border-radius:50%; background:var(--rec); animation:blink 1.4s infinite; }
@keyframes blink{ 0%,100%{opacity:1} 50%{opacity:.25} }
@media(max-width:720px){ .nav-links{ display:none; } }

/* =================== LEADER / INTRO =================== */
.leader{
  position:fixed; inset:0; background:#000; z-index:10000;
  display:flex; align-items:center; justify-content:center;
  transition:opacity .6s ease, visibility .6s;
}
.leader.hide{ opacity:0; visibility:hidden; pointer-events:none; }
.leader-circle{
  width:min(46vw,260px); height:min(46vw,260px); border-radius:50%;
  border:1px solid var(--ink-faint); position:relative;
  display:flex; align-items:center; justify-content:center;
}
.leader-circle::before, .leader-circle::after{
  content:''; position:absolute; inset:0; border-radius:50%;
}
.leader-circle::before{ border-top:1px solid var(--teal); animation:spin 4s linear infinite; }
.leader-num{ font-family:var(--mono); font-size:15vw; max-font-size:96px; color:var(--ink); font-weight:700; }
@media(min-width:600px){ .leader-num{ font-size:72px; } }
@keyframes spin{ to{ transform:rotate(360deg); } }
.leader-skip{
  position:absolute; bottom:32px; right:32px; font-family:var(--mono); font-size:11px;
  letter-spacing:.1em; color:var(--ink-dim); border:1px solid var(--line-strong); padding:8px 14px; border-radius:2px;
}
.leader-skip:hover{ color:var(--ink); border-color:var(--ink-dim); }
.leader-tc{ position:absolute; top:32px; left:32px; font-family:var(--mono); font-size:11px; color:var(--ink-faint); letter-spacing:.1em; }

/* =================== HERO =================== */
.hero{
  min-height:100vh; display:flex; flex-direction:column; justify-content:center;
  padding:140px var(--edge) 80px; position:relative; border-bottom:1px solid var(--line);
}
.hero-frame{
  position:absolute; inset:24px; border:1px solid var(--line); pointer-events:none;
}
.hero-frame::before, .hero-frame::after{
  content:''; position:absolute; width:14px; height:14px; border:1px solid var(--ink-faint);
}
.hero-frame::before{ top:-1px; left:-1px; border-right:none; border-bottom:none; }
.hero-frame::after{ bottom:-1px; right:-1px; border-left:none; border-top:none; }
.hero-eyebrow{ margin-bottom:28px; }
.hero-name{
  font-size:clamp(52px, 11vw, 168px);
  letter-spacing:-.01em;
}
.hero-name .line{ overflow:hidden; }
.hero-name .line span{ display:inline-block; transform:translateY(110%); }
.hero-role{
  font-family:var(--mono); font-size:clamp(14px,2vw,20px); color:var(--ink-dim);
  margin-top:24px; letter-spacing:.02em; max-width:640px;
}
.hero-role .amber{ color:var(--amber); }
.hero-meta{
  display:flex; gap:40px; margin-top:56px; flex-wrap:wrap;
  font-family:var(--mono); font-size:12px; color:var(--ink-faint); letter-spacing:.06em;
}
.hero-meta strong{ display:block; color:var(--ink); font-family:var(--body); font-size:20px; font-weight:700; margin-bottom:2px; }
.hero-scroll{
  position:absolute; bottom:48px; left:var(--edge);
  display:flex; align-items:center; gap:12px; font-family:var(--mono); font-size:11px;
  color:var(--ink-dim); letter-spacing:.14em;
}
.hero-scroll-bar{ width:1px; height:36px; background:var(--line-strong); position:relative; overflow:hidden; }
.hero-scroll-bar::after{
  content:''; position:absolute; top:-100%; left:0; width:100%; height:100%; background:var(--amber);
  animation:scrollbar 1.8s ease-in-out infinite;
}
@keyframes scrollbar{ 0%{top:-100%} 60%{top:100%} 100%{top:100%} }
.timecode-live{ position:absolute; top:140px; right:var(--edge); font-family:var(--mono); font-size:12px; color:var(--ink-faint); letter-spacing:.08em; }

/* =================== SHOW REEL (video slots) =================== */
/* 6-col grid: horizontal slots span 3 (two per row, 16:9),
   vertical slots span 2 (three per row, 9:16) */
.reel-grid{ display:grid; grid-template-columns:repeat(6,1fr); gap:24px; }
.reel-slot{
  position:relative; background:var(--bg-raised); display:block;
  border:1px solid var(--line-strong); border-radius:4px; overflow:hidden;
}
.reel-slot.horizontal{ grid-column:span 3; aspect-ratio:16/9; }
.reel-slot.vertical{ grid-column:span 2; aspect-ratio:9/16; }
@media(max-width:900px){
  .reel-grid{ grid-template-columns:repeat(2,1fr); }
  .reel-slot.horizontal{ grid-column:span 2; }
  .reel-slot.vertical{ grid-column:span 1; }
}
@media(max-width:560px){
  .reel-grid{ grid-template-columns:1fr; }
  .reel-slot.horizontal, .reel-slot.vertical{ grid-column:span 1; }
}
.reel-poster{ position:absolute; inset:0; width:100%; height:100%; object-fit:cover; display:block; transition:transform .4s ease, filter .4s ease; }
.reel-slot:hover .reel-poster{ transform:scale(1.03); filter:brightness(.75); }
.reel-play{
  position:absolute; top:50%; left:50%; transform:translate(-50%,-50%);
  width:60px; height:60px; border-radius:50%; z-index:2;
  background:rgba(10,11,13,.55); border:1px solid var(--line-strong); color:var(--ink);
  display:flex; align-items:center; justify-content:center; font-size:20px;
  backdrop-filter:blur(2px); transition:background .25s, transform .25s, border-color .25s;
}
.reel-slot:hover .reel-play{ background:var(--amber); border-color:var(--amber); color:#0a0b0d; transform:translate(-50%,-50%) scale(1.08); }
.reel-slot.is-playing .reel-poster,
.reel-slot.is-playing .reel-play,
.reel-slot.is-playing .reel-cap{ display:none; }
.reel-cap{
  position:absolute; left:0; bottom:0; width:100%; padding:10px 16px; z-index:2;
  display:flex; justify-content:space-between; align-items:center;
  background:linear-gradient(to top, rgba(0,0,0,.85), transparent);
  font-family:var(--mono); font-size:11px; letter-spacing:.08em; pointer-events:none;
}
.reel-cap-title{ color:var(--ink); text-transform:uppercase; }
.reel-cap-tag{ color:var(--amber); text-transform:uppercase; }
.reel-note{ margin-top:28px; max-width:760px; color:var(--ink-dim); font-size:14px; line-height:1.7; }
.reel-embed{ position:absolute; inset:0; width:100%; height:100%; border:0; background:#000; }

/* =================== ABOUT / REEL =================== */
.about{ display:grid; grid-template-columns:1.1fr .9fr; gap:80px; }
@media(max-width:900px){ .about{ grid-template-columns:1fr; gap:48px; } }
.about-copy p{ font-size:clamp(17px,2vw,21px); line-height:1.6; color:var(--ink); }
.about-copy p + p{ margin-top:20px; color:var(--ink-dim); font-size:16px; }
.wave{ display:flex; align-items:flex-end; gap:3px; height:120px; margin:36px 0; }
.wave i{
  flex:1; background:linear-gradient(180deg,var(--teal),var(--teal-dim)); border-radius:2px;
  animation:wave 1.6s ease-in-out infinite;
}
@keyframes wave{ 0%,100%{ transform:scaleY(.3);} 50%{ transform:scaleY(1);} }
.about-stats{ display:flex; flex-direction:column; gap:0; border-top:1px solid var(--line); }
.stat{ display:flex; justify-content:space-between; align-items:center; padding:22px 0; border-bottom:1px solid var(--line); }
.stat-label{ font-family:var(--mono); font-size:12px; color:var(--ink-dim); letter-spacing:.08em; text-transform:uppercase; }
.stat-value{ font-family:var(--display); font-size:32px; color:var(--amber); }

/* =================== TIMELINE / EXPERIENCE (signature) =================== */
.timeline-wrap{ position:relative; }
.track{
  display:grid; grid-template-columns:120px 1fr; border-top:1px solid var(--line);
}
.track:last-child{ border-bottom:1px solid var(--line); }
.track-label{
  font-family:var(--mono); font-size:12px; color:var(--ink-faint); letter-spacing:.1em;
  padding:28px 16px 28px 0; display:flex; flex-direction:column; justify-content:center; gap:6px;
}
.track-label b{ color:var(--ink-dim); font-size:20px; font-family:var(--display); font-weight:400; }
.track-lane{ position:relative; min-height:112px; padding:14px 0; }
.clip{
  background:var(--bg-raised); border:1px solid var(--line-strong); border-left:3px solid var(--teal);
  border-radius:2px; padding:20px 24px; cursor:pointer; position:relative; transition:background .25s, border-color .25s;
}
.clip:hover, .clip.open{ background:var(--bg-raised-2); border-left-color:var(--amber); }
.clip-top{ display:flex; justify-content:space-between; align-items:baseline; gap:16px; flex-wrap:wrap; }
.clip-role{ font-size:22px; font-family:var(--display); letter-spacing:.01em; }
.clip-tc{ font-family:var(--mono); font-size:11px; color:var(--ink-faint); letter-spacing:.06em; white-space:nowrap; }
.clip-co{ font-family:var(--mono); font-size:13px; color:var(--teal); margin-top:4px; letter-spacing:.03em; }
.clip-body{
  max-height:0; overflow:hidden; transition:max-height .4s ease, margin-top .4s ease;
}
.clip.open .clip-body{ max-height:260px; margin-top:16px; }
.clip-body ul{ list-style:none; display:flex; flex-direction:column; gap:8px; }
.clip-body li{ font-size:14px; color:var(--ink-dim); line-height:1.5; padding-left:16px; position:relative; }
.clip-body li::before{ content:'▸'; position:absolute; left:0; color:var(--amber); }
.clip-toggle{ font-family:var(--mono); font-size:11px; color:var(--ink-faint); letter-spacing:.08em; }
.playhead{
  position:absolute; top:0; left:0; width:2px; height:100%; background:var(--amber);
  box-shadow:0 0 12px var(--amber); opacity:0; transition:opacity .3s;
}
@media(max-width:720px){
  .track{ grid-template-columns:1fr; }
  .track-label{ padding:20px 0 6px; flex-direction:row; justify-content:space-between; }
}

/* =================== SKILLS / TOOLKIT =================== */
.skill-groups{ display:grid; grid-template-columns:repeat(3,1fr); gap:40px; }
@media(max-width:900px){ .skill-groups{ grid-template-columns:1fr 1fr; } }
@media(max-width:600px){ .skill-groups{ grid-template-columns:1fr; } }
.skill-group h4{ font-family:var(--mono); font-size:11px; letter-spacing:.12em; color:var(--teal); text-transform:uppercase; margin-bottom:14px; }

/* =================== HIGHLIGHT REEL / ACHIEVEMENTS =================== */
.achieve-grid{ display:grid; grid-template-columns:repeat(4,1fr); gap:24px; }
@media(max-width:1100px){ .achieve-grid{ grid-template-columns:repeat(2,1fr); } }
@media(max-width:560px){ .achieve-grid{ grid-template-columns:1fr; } }
.frame{
  border:1px solid var(--line-strong); border-radius:2px; padding:32px 26px; position:relative;
  background:var(--bg-raised); overflow:hidden;
}
.frame::before, .frame::after{
  content:''; position:absolute; left:0; width:100%; height:10px;
  background-image:repeating-linear-gradient(90deg, var(--bg) 0 6px, transparent 6px 16px);
  background-color:#000;
}
.frame::before{ top:0; } .frame::after{ bottom:0; }
.frame-num{ font-family:var(--mono); font-size:11px; color:var(--amber); letter-spacing:.1em; }
.frame p{ margin-top:18px; font-size:16px; line-height:1.6; color:var(--ink); }

/* =================== EDUCATION =================== */
.edu-strip{ display:flex; flex-direction:column; }
.edu-item{
  display:grid; grid-template-columns:140px 1fr 100px; gap:24px; align-items:center;
  padding:26px 0; border-top:1px solid var(--line);
}
.edu-item:last-child{ border-bottom:1px solid var(--line); }
.edu-year{ font-family:var(--mono); color:var(--ink-faint); font-size:13px; letter-spacing:.06em; }
.edu-name b{ font-size:18px; font-weight:500; display:block; }
.edu-name span{ font-size:13px; color:var(--ink-dim); }
.edu-score{ text-align:right; }
.edu-score-bar{ width:100%; height:4px; background:var(--line); border-radius:2px; overflow:hidden; margin-bottom:6px; }
.edu-score-fill{ height:100%; background:var(--teal); width:0; transition:width 1s ease; }
.edu-score em{ font-style:normal; font-family:var(--mono); font-size:11px; color:var(--ink-faint); }
@media(max-width:720px){ .edu-item{ grid-template-columns:1fr; gap:8px; } .edu-score{ text-align:left; } }

/* extras row: languages / hobbies / internship */
.extras{ display:grid; grid-template-columns:repeat(3,1fr); gap:40px; margin-top:64px; }
@media(max-width:900px){ .extras{ grid-template-columns:1fr; gap:32px; } }
.extra-card h4{ font-family:var(--mono); font-size:11px; letter-spacing:.12em; color:var(--ink-faint); text-transform:uppercase; margin-bottom:14px; }
.extra-card p{ font-size:15px; color:var(--ink-dim); line-height:1.6; }
.chip-row{ display:flex; flex-wrap:wrap; gap:8px; }
.chip{ border:1px solid var(--line-strong); border-radius:20px; padding:6px 14px; font-size:13px; color:var(--ink-dim); }

/* =================== CONTACT / CREDITS =================== */
.credits{ text-align:center; position:relative; }
.credits-roll{ overflow:hidden; height:1px; }
.credits h2{ font-size:clamp(40px,9vw,120px); }
.credits-sub{ font-family:var(--mono); color:var(--ink-dim); margin:24px auto 56px; max-width:520px; font-size:14px; letter-spacing:.03em; }
.contact-grid{ display:flex; flex-wrap:wrap; justify-content:center; gap:14px; margin-bottom:64px; }
.contact-pill{
  display:flex; align-items:center; gap:10px; border:1px solid var(--line-strong); border-radius:30px;
  padding:14px 26px; font-family:var(--mono); font-size:13px; color:var(--ink); transition:border-color .25s, color .25s;
}
.contact-pill:hover{ border-color:var(--amber); color:var(--amber); }
.footer-cred{ font-family:var(--mono); font-size:11px; color:var(--ink-faint); letter-spacing:.08em; padding:32px var(--edge); border-top:1px solid var(--line); display:flex; justify-content:space-between; flex-wrap:wrap; gap:8px; }

/* reveal utility */
.reveal{ opacity:0; transform:translateY(36px); transition:opacity .8s ease, transform .8s ease; }
.reveal.in{ opacity:1; transform:translateY(0); }

@media (prefers-reduced-motion:reduce){
  html{ scroll-behavior:auto; }
  .grain, .leader-circle::before, .hero-scroll-bar::after, .wave i{ animation:none !important; }
  .reveal{ transition:none; opacity:1; transform:none; }
}
</style>
</head>
<body>

<!-- ============== FILM LEADER INTRO ============== -->
<div class="leader" id="leader">
  <div class="leader-tc">SEQ_01 · REEL START</div>
  <div class="leader-circle"><div class="leader-num" id="leaderNum">3</div></div>
  <button class="leader-skip" id="skipBtn">SKIP ▶</button>
</div>

<div class="grain"></div>
<div class="cursor" id="cursor"></div>
<div class="scrub"><div class="scrub-fill" id="scrubFill"></div></div>

<!-- ============== NAV ============== -->
<nav class="nav">
  <div class="nav-logo">TR<span>.</span></div>
  <div class="nav-links">
    <a href="#reel">Reel</a>
    <a href="#about">Story</a>
    <a href="#experience">Timeline</a>
    <a href="#achievements">Achievements</a>
    <a href="#toolkit">Toolkit</a>
    <a href="#education">Education</a>
    <a href="#contact">Credits</a>
  </div>
  <div class="rec"><span class="rec-dot"></span> LIVE / CHENNAI</div>
</nav>

<!-- ============== HERO ============== -->
<header class="hero" id="top">
  <div class="hero-frame"></div>
  <div class="timecode-live" id="liveTC">00:00:00:00</div>
  <h1 class="hero-name">
    <div class="line"><span>THOMAS</span></div>
    <div class="line"><span>RITHIK L</span></div>
  </h1>
  <p class="hero-tagline eyebrow" style="margin-bottom:4px">Video Editor • Motion Graphics Artist • Visual Storyteller</p>
  <p class="hero-role">Create compelling visual stories across <span class="amber">diverse industries</span>—from concept and production to editing, <span class="amber">motion graphics</span>, and final color grading.</p>
  <div class="hero-meta">
    <div><strong>3+ yrs</strong>on set &amp; in the timeline</div>
    <div><strong>3</strong>production houses</div>
    <div><strong>Chennai</strong>based, open to remote</div>
  </div>
  <div class="hero-scroll"><div class="hero-scroll-bar"></div>SCROLL TO PLAY</div>
</header>

<!-- ============================================================
     EDIT: SHOW REEL — tap-to-play cards, thumbnail first, embed loads on click.
     1. Keep thumbnail files in the "videos" folder next to this HTML file.
     2. To swap a video: change data-embed to the new YouTube "embed" URL,
        change the poster src to your thumbnail, and update the caption text.
     3. Use class "horizontal" for 16:9 landscape videos and "vertical" for
        9:16 portrait / Shorts / Reels. Add more slots by copying a whole
        <div class="reel-slot ...">...</div> block.
     ============================================================ -->
<section class="section" id="reel">
  <div class="section-head">
    <div>
      <div class="eyebrow">Sequence 01</div>
      <h2 class="section-title reveal">Show Reel</h2>
    </div>
    <div class="tc">5 SLOTS — TAP TO PLAY</div>
  </div>

  <div class="reel-grid reveal">

    <a class="reel-slot horizontal" href="https://youtu.be/odDPq39gXsE" target="_blank" rel="noopener" aria-label="Watch Two Hearts, One Forever on YouTube">
      <img class="reel-poster" src="thumb-two-hearts.png" alt="Two Hearts, One Forever — Wedding Film">
      <span class="reel-play" aria-hidden="true">▶</span>
      <div class="reel-cap">
        <span class="reel-cap-title">Two Hearts, One Forever</span>
        <span class="reel-cap-tag">Wedding Film</span>
      </div>
    </a>

    <a class="reel-slot horizontal" href="https://youtu.be/zKDx3fWkk58" target="_blank" rel="noopener" aria-label="Watch BPO to Billionaire on YouTube">
      <img class="reel-poster" src="thumb-bpo-billionaire.png" alt="BPO to Billionaire">
      <span class="reel-play" aria-hidden="true">▶</span>
      <div class="reel-cap">
        <span class="reel-cap-title">BPO to Billionaire</span>
        <span class="reel-cap-tag">YouTube</span>
      </div>
    </a>

    <a class="reel-slot vertical" href="https://youtube.com/shorts/csq9hhgtc8E?feature=share" target="_blank" rel="noopener" aria-label="Watch Black Swan Event on YouTube">
      <img class="reel-poster" src="thumb-black-swan.png" alt="The Black Swan Event">
      <span class="reel-play" aria-hidden="true">▶</span>
      <div class="reel-cap">
        <span class="reel-cap-title">Black Swan Event</span>
        <span class="reel-cap-tag">YouTube Short</span>
      </div>
    </a>

    <a class="reel-slot vertical" href="https://youtube.com/shorts/NTE4sW0nmrE?feature=share" target="_blank" rel="noopener" aria-label="Watch Chennai History, Royapuram on YouTube">
      <img class="reel-poster" src="thumb-royapuram.png" alt="Chennai History, Royapuram">
      <span class="reel-play" aria-hidden="true">▶</span>
      <div class="reel-cap">
        <span class="reel-cap-title">Chennai History, Royapuram</span>
        <span class="reel-cap-tag">YouTube Short</span>
      </div>
    </a>

    <a class="reel-slot vertical" href="https://youtube.com/shorts/FxklcSVaO6A?feature=share" target="_blank" rel="noopener" aria-label="Watch Traders on YouTube">
      <img class="reel-poster" src="thumb-traders.png" alt="Traders">
      <span class="reel-play" aria-hidden="true">▶</span>
      <div class="reel-cap">
        <span class="reel-cap-title">Traders</span>
        <span class="reel-cap-tag">YouTube Short</span>
      </div>
    </a>

  </div>

  <p class="reel-note">The 5 videos featured in this portfolio are selected to showcase different types of projects I've worked on. They are not necessarily my "best" work, but a representation of my editing style, versatility, and creative approach.<br>I've worked on many more videos across various formats, and every project receives the same dedication, attention to detail, and commitment to quality.</p>
</section>
<section class="section" id="about">
  <div class="section-head">
    <div>
      <div class="eyebrow">Sequence 02</div>
      <h2 class="section-title reveal">The Story</h2>
    </div>
    <div class="tc">00:01:24:00 — SUMMARY.MOV</div>
  </div>
  <div class="about">
    <div class="about-copy reveal">
      <p>Video Editor and Visual Storyteller with 3+ years of experience across television broadcasting, financial media, corporate marketing and digital content.</p>
      <p>Skilled in editing, motion graphics, color grading and AI-assisted production workflows using Premiere Pro, After Effects and Photoshop. Delivered 250+ marketing and educational videos, collaborated with producers and marketing teams, and consistently improved production turnaround while maintaining high creative standards.</p>
    </div>
    <div>
      <div class="wave" id="wave"></div>
      <div class="about-stats">
        <div class="stat"><span class="stat-label">Languages</span><span class="stat-value" style="font-size:16px;font-family:var(--mono);color:var(--ink-dim)">EN · TA · ML</span></div>
        <div class="stat"><span class="stat-label">Base</span><span class="stat-value" style="font-size:20px">Chennai, IN</span></div>
        <div class="stat"><span class="stat-label">Status</span><span class="stat-value" style="font-size:20px;color:var(--teal)">Employed</span></div>
      </div>
    </div>
  </div>
</section>

<!-- ============== EXPERIENCE TIMELINE ============== -->
<section class="section" id="experience">
  <div class="section-head">
    <div>
      <div class="eyebrow">Sequence 03</div>
      <h2 class="section-title reveal">On the Timeline</h2>
    </div>
    <div class="tc">4 TRACKS — CLICK A CLIP TO EXPAND</div>
  </div>

  <div class="timeline-wrap reveal">
    <!-- Track V3 -->
    <div class="track">
      <div class="track-label"><b>V3</b>2025 — Present</div>
      <div class="track-lane">
        <div class="clip open" data-clip>
          <div class="clip-top">
            <div>
              <div class="clip-role">Video Editor</div>
              <div class="clip-co">Navia Markets — Chennai</div>
            </div>
            <div class="clip-tc">MAY 2025 → PRESENT <span class="clip-toggle">[ − ]</span></div>
          </div>
          <div class="clip-body">
            <ul>
              <li>Produced and edited 250+ marketing and educational videos for finance and stock-market campaigns.</li>
              <li>Created AI-assisted presenter videos using HeyGen and other generative media tools.</li>
              <li>Directed indoor and outdoor video shoots, including shot planning and production coordination.</li>
              <li>Designed motion graphics, explainers and promotional assets in After Effects.</li>
              <li>Collaborated with marketing and design teams to deliver content aligned with campaign goals.</li>
              <li>Reduced editing turnaround time by streamlining the production workflow.</li>
              <li>Promoted from Executive to Senior Executive within one year for strong performance and delivery.</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
    <!-- Track V2 -->
    <div class="track">
      <div class="track-label"><b>V2</b>2024 — 2025</div>
      <div class="track-lane">
        <div class="clip" data-clip>
          <div class="clip-top">
            <div>
              <div class="clip-role">Video Editor</div>
              <div class="clip-co">ZEBU Share &amp; Wealth Managements Pvt — Chennai</div>
            </div>
            <div class="clip-tc">AUG 2024 → APR 2025 <span class="clip-toggle">[ + ]</span></div>
          </div>
          <div class="clip-body">
            <ul>
              <li>Edited promotional and educational videos for digital marketing campaigns.</li>
              <li>Improved production workflows to support faster delivery without compromising quality.</li>
              <li>Worked closely with creative and marketing teams on content planning and execution.</li>
              <li>Performed color correction, audio cleanup and motion graphic enhancements.</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
    <!-- Track V1 -->
    <div class="track">
      <div class="track-label"><b>V1</b>2022 — 2024</div>
      <div class="track-lane">
        <div class="clip" data-clip>
          <div class="clip-top">
            <div>
              <div class="clip-role">Video Editor</div>
              <div class="clip-co">Madha TV — Chennai</div>
            </div>
            <div class="clip-tc">DEC 2022 → JUL 2024 <span class="clip-toggle">[ + ]</span></div>
          </div>
          <div class="clip-body">
            <ul>
              <li>Edited broadcast-quality television content with a strong focus on pacing and storytelling.</li>
              <li>Worked directly with producers, directors and creators to finalize episodes and promotional material.</li>
              <li>Managed multi-format media, audio synchronization and delivery for broadcast requirements.</li>
              <li>Developed a strong foundation in deadline-driven post-production workflows.</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
    <!-- Track A1 - internship -->
    <div class="track">
      <div class="track-label"><b>A1</b>Internship</div>
      <div class="track-lane">
        <div class="clip" data-clip>
          <div class="clip-top">
            <div>
              <div class="clip-role">Storyboard Intern</div>
              <div class="clip-co">Thalaimai Seyalagam — Web Series</div>
            </div>
            <div class="clip-tc">EARLY CAREER <span class="clip-toggle">[ + ]</span></div>
          </div>
          <div class="clip-body">
            <ul>
              <li>Assisted in storyboard creation and visual planning under director Vasanthabalan.</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============== ACHIEVEMENTS ============== -->
<section class="section" id="achievements">
  <div class="section-head">
    <div>
      <div class="eyebrow">Sequence 04</div>
      <h2 class="section-title reveal">Achievements</h2>
    </div>
    <div class="tc">4 SELECTS</div>
  </div>
  <div class="achieve-grid">
    <div class="frame reveal"><div class="frame-num">SELECT 01</div><p>Promoted from Executive to Senior Executive at Navia Markets within one year.</p></div>
    <div class="frame reveal"><div class="frame-num">SELECT 02</div><p>Produced 250+ videos spanning finance, corporate, educational and promotional content.</p></div>
    <div class="frame reveal"><div class="frame-num">SELECT 03</div><p>Experienced in broadcast television, financial media and digital marketing production.</p></div>
    <div class="frame reveal"><div class="frame-num">SELECT 04</div><p>Recognised for creative problem-solving, storytelling and reliable project delivery.</p></div>
  </div>
</section>

<!-- ============== TOOLKIT ============== -->
<section class="section" id="toolkit">
  <div class="section-head">
    <div>
      <div class="eyebrow">Sequence 05</div>
      <h2 class="section-title reveal">The Toolkit</h2>
    </div>
    <div class="tc">SKILLS.PROJ — SOFTWARE.PROJ</div>
  </div>
  <div class="skill-groups">
    <div class="skill-group reveal">
      <h4>Editing &amp; Post-Production</h4>
      <div class="chip-row">
        <span class="chip">Adobe Premiere Pro</span><span class="chip">Final Cut Pro</span>
        <span class="chip">Multi-camera Editing</span><span class="chip">Broadcast Delivery</span>
      </div>
    </div>
    <div class="skill-group reveal">
      <h4>Motion &amp; Design</h4>
      <div class="chip-row">
        <span class="chip">Adobe After Effects</span><span class="chip">Adobe Photoshop</span>
        <span class="chip">Motion Graphics</span><span class="chip">Typography</span><span class="chip">Social Media Creatives</span>
      </div>
    </div>
    <div class="skill-group reveal">
      <h4>Production</h4>
      <div class="chip-row">
        <span class="chip">Storyboarding</span><span class="chip">Video Shooting</span>
        <span class="chip">Film Direction</span><span class="chip">Interview Setups</span><span class="chip">Production Coordination</span>
      </div>
    </div>
    <div class="skill-group reveal">
      <h4>Finishing</h4>
      <div class="chip-row">
        <span class="chip">Color Grading</span><span class="chip">Audio Cleanup</span>
        <span class="chip">Sound Synchronization</span><span class="chip">Export Optimization</span>
      </div>
    </div>
    <div class="skill-group reveal">
      <h4>AI Tools</h4>
      <div class="chip-row">
        <span class="chip">HeyGen</span><span class="chip">AI-assisted Video Production</span><span class="chip">Generative Media Workflows</span>
      </div>
    </div>
  </div>
</section>

<!-- ============== EDUCATION ============== -->
<section class="section" id="education">
  <div class="section-head">
    <div>
      <div class="eyebrow">Sequence 06</div>
      <h2 class="section-title reveal">Education</h2>
    </div>
    <div class="tc">3 ENTRIES</div>
  </div>
  <div class="extras">
    <div class="extra-card reveal" style="grid-column:1/-1">
      <div class="edu-strip">
        <div class="edu-item"><div class="edu-year">2019–2022</div><div class="edu-name"><b>B.Sc. Visual Communication</b><span>St. Peters Institute of Higher Education &amp; Research</span></div><div class="edu-score"><div class="edu-score-bar"><div class="edu-score-fill" data-w="70.7"></div></div><em>70.70%</em></div></div>
        <div class="edu-item"><div class="edu-year">2019</div><div class="edu-name"><b>Higher Secondary — Class XII</b><span>Vijayantha Higher Secondary School</span></div><div class="edu-score"><div class="edu-score-bar"><div class="edu-score-fill" data-w="55.8"></div></div><em>55.80%</em></div></div>
        <div class="edu-item"><div class="edu-year">2017</div><div class="edu-name"><b>Secondary — Class X, CBSE</b><span>Vijayantha Senior Secondary School</span></div><div class="edu-score"><div class="edu-score-bar"><div class="edu-score-fill" data-w="55.1"></div></div><em>55.10%</em></div></div>
      </div>
    </div>
    <div class="extra-card reveal">
      <h4>Languages</h4>
      <div class="chip-row"><span class="chip">English</span><span class="chip">Tamil</span><span class="chip">Malayalam</span></div>
      <h4 style="margin-top:28px">Hobbies</h4>
      <div class="chip-row"><span class="chip">Storyboarding</span><span class="chip">Creative Arts</span><span class="chip">Photography</span></div>
    </div>
    <div class="extra-card reveal">
      <h4>Currently</h4>
      <p>Building AI-assisted video pipelines at Navia Markets while keeping a hand-cut, story-first eye on every frame that goes out the door.</p>
    </div>
  </div>
</section>

<!-- ============== CONTACT / CREDITS ============== -->
<section class="section credits" id="contact">
  <div class="eyebrow" style="justify-content:center">Roll Credits</div>
  <h2 class="reveal">Let's Cut<br>Something Great</h2>
  <p class="credits-sub">Open to freelance, remote and full-time video editing work — reach out and let's talk about the project.</p>
  <div class="contact-grid reveal">
    <a class="contact-pill" href="mailto:thomasrithik24@gmail.com">✉ thomasrithik24@gmail.com</a>
    <a class="contact-pill" href="tel:+919345352672">☎ +91 93453 52672</a>
    <a class="contact-pill" href="#top">📍 Avadi, Chennai 600065</a>
  </div>
</section>

<footer class="footer-cred">
  <span>DIRECTED &amp; EDITED BY THOMAS RITHIK L</span>
  <span id="year">© 2026 — ALL FRAMES RESERVED</span>
</footer>

<!-- ============== SCRIPTS ============== -->
<script>
(function(){
  var reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  /* ---- film leader intro ---- */
  var leader = document.getElementById('leader');
  var leaderNum = document.getElementById('leaderNum');
  function endLeader(){ leader.classList.add('hide'); }
  if(reduced){ endLeader(); }
  else{
    var n = 3;
    var iv = setInterval(function(){
      n--;
      if(n <= 0){ clearInterval(iv); endLeader(); }
      else{ leaderNum.textContent = n; }
    }, 650);
    document.getElementById('skipBtn').addEventListener('click', function(){ clearInterval(iv); endLeader(); });
  }

  /* ---- hero name letter-line reveal ---- */
  window.addEventListener('DOMContentLoaded', function(){
    setTimeout(function(){
      document.querySelectorAll('.hero-name .line span').forEach(function(el, i){
        el.style.transition = 'transform .8s cubic-bezier(.2,.8,.2,1)';
        el.style.transitionDelay = (i*0.12)+'s';
        requestAnimationFrame(function(){ el.style.transform = 'translateY(0)'; });
      });
    }, reduced ? 0 : 2100);
  });

  /* ---- scrub progress bar ---- */
  var scrubFill = document.getElementById('scrubFill');
  function onScroll(){
    var h = document.documentElement;
    var pct = (h.scrollTop) / (h.scrollHeight - h.clientHeight) * 100;
    scrubFill.style.width = pct + '%';
  }
  document.addEventListener('scroll', onScroll, {passive:true});
  onScroll();

  /* ---- custom cursor ---- */
  var cursor = document.getElementById('cursor');
  window.addEventListener('mousemove', function(e){
    cursor.style.left = e.clientX + 'px';
    cursor.style.top = e.clientY + 'px';
  });
  document.querySelectorAll('a, button, [data-clip]').forEach(function(el){
    el.addEventListener('mouseenter', function(){ cursor.classList.add('hover'); });
    el.addEventListener('mouseleave', function(){ cursor.classList.remove('hover'); });
  });

  /* ---- live running timecode ---- */
  var liveTC = document.getElementById('liveTC');
  var start = Date.now();
  function pad(n){ return String(n).padStart(2,'0'); }
  function tickTC(){
    var elapsed = Date.now() - start;
    var totalSec = Math.floor(elapsed/1000);
    var mm = Math.floor(totalSec/60);
    var ss = totalSec % 60;
    var ff = Math.floor((elapsed % 1000) / 41.6); // ~24fps
    liveTC.textContent = pad(mm)+':'+pad(ss)+':'+pad(ff)+':00';
    requestAnimationFrame(tickTC);
  }
  if(!reduced) requestAnimationFrame(tickTC); else liveTC.textContent = '00:00:00:00 — LIVE';

  /* ---- waveform bars ---- */
  var wave = document.getElementById('wave');
  for(var i=0;i<48;i++){
    var bar = document.createElement('i');
    bar.style.animationDelay = (Math.random()*1.6)+'s';
    bar.style.height = (20+Math.random()*80)+'%';
    wave.appendChild(bar);
  }

  /* ---- clip accordion ---- */
  document.querySelectorAll('[data-clip]').forEach(function(clip){
    clip.addEventListener('click', function(){
      var toggle = clip.querySelector('.clip-toggle');
      clip.classList.toggle('open');
      if(toggle) toggle.textContent = clip.classList.contains('open') ? '[ − ]' : '[ + ]';
    });
  });

  /* ---- reveal on scroll + eq bars + edu bars ---- */
  var revealEls = document.querySelectorAll('.reveal');
  var eqFills = document.querySelectorAll('.eq-fill');
  var eduFills = document.querySelectorAll('.edu-score-fill');

  var io = new IntersectionObserver(function(entries){
    entries.forEach(function(entry){
      if(entry.isIntersecting){
        entry.target.classList.add('in');
        if(entry.target.id === 'eq' || entry.target.contains(eqFills[0])){
          eqFills.forEach(function(f){ f.style.width = f.getAttribute('data-w') + '%'; });
        }
      }
    });
  }, {threshold:0.2});
  revealEls.forEach(function(el){ io.observe(el); });

  var ioEdu = new IntersectionObserver(function(entries){
    entries.forEach(function(entry){
      if(entry.isIntersecting){
        eduFills.forEach(function(f){ f.style.width = f.getAttribute('data-w') + '%'; });
        ioEdu.disconnect();
      }
    });
  }, {threshold:0.2});
  var eduStrip = document.querySelector('.edu-strip');
  if(eduStrip) ioEdu.observe(eduStrip);

})();
</script>
</body>
</html>
