<!DOCTYPE html>
<html lang="hi" data-theme="dark">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Seraj Tutorial – Tech Video Editor</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#EEF0F6;--ink:#15163A;--mute:#575a7d;--blue:#2D3BFF;--sun:#FFD84D;--card:#fff;--line:#d5d8e6;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14152B;--ink:#EEF0FA;--mute:#a3a7c8;--blue:#7B86FF;--card:#1F2140;--line:#33365e}}
:root[data-theme="dark"]{--bg:#14152B;--ink:#EEF0FA;--mute:#a3a7c8;--blue:#7B86FF;--card:#1F2140;--line:#33365e}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'Bricolage Grotesque',system-ui,sans-serif;line-height:1.55}
main{max-width:920px;margin:0 auto;padding:0 20px}
a{color:inherit}
:focus-visible{outline:3px solid var(--blue);outline-offset:3px}
nav{display:flex;gap:20px;padding:20px 0;font-weight:600}
nav a{text-decoration:none}nav a:hover{text-decoration:underline}
.hero{display:grid;grid-template-columns:1fr auto;gap:14px 16px;align-items:start;margin:20px 0 28px}.hero .lead{grid-column:1/-1}
@media (min-width:720px){.hero{gap:18px 32px}.photo{width:440px;grid-column:2;grid-row:1/3}.hero .lead{grid-column:1}}
.photo{margin:0;width:100%;grid-column:1/-1;position:relative}
.photo:before{display:none}
.photo img{display:block;width:100%;height:auto;aspect-ratio:1/1;object-fit:contain;border:0;border-radius:16px}
h1{font-size:clamp(1.7rem,7.5vw,5.6rem);line-height:1;margin:0;font-weight:800;letter-spacing:-.03em}
@media (min-width:720px){h1{font-size:clamp(2.6rem,6vw,4.4rem)}}
.lead{font-size:1.2rem;max-width:34ch;color:var(--mute);margin:0}
.tl{position:relative;background:var(--card);border:1px solid var(--line);border-radius:6px;padding:14px 12px 12px;overflow:hidden;touch-action:none;cursor:ew-resize}
.tl .row{display:flex;gap:4px;margin-bottom:6px;height:34px}
.tl .row i{display:block;border-radius:4px;background:var(--blue)}
.tl .row i.b{background:var(--sun)}.tl .row i.c{background:var(--ink);opacity:.85}.tl .row i.g{background:var(--line)}
.ph{position:absolute;top:0;bottom:0;width:2px;background:#ff3b5c;left:30%}
.ph:before{content:"";position:absolute;top:0;left:-6px;border:7px solid transparent;border-top-color:#ff3b5c}
.tc{font-variant-numeric:tabular-nums;color:var(--mute);font-size:.9rem;margin:8px 0 0}
section{padding:64px 0 0}
h2{font-size:2rem;margin:0 0 20px;letter-spacing:-.02em}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:16px}
.w{display:block;text-decoration:none;background:var(--card);border:1px solid var(--line);border-radius:6px;overflow:hidden}
.w:hover{border-color:var(--blue)}
.th{aspect-ratio:16/9;display:grid;place-items:center;font-size:2.2rem;color:#fff}
.w div.t{padding:12px 14px}.w b{display:block}.w span{color:var(--mute);font-size:.92rem}
.fx{cursor:default}
.fx .th{font-size:1.1rem;font-weight:800;letter-spacing:.02em}
.fx:hover{border-color:var(--blue)}
.eh{font-size:1.35rem;margin:36px 0 6px;letter-spacing:-.01em}
.fq{width:100%;padding:12px 14px;border:1px solid var(--line);border-radius:6px;background:var(--card);color:var(--ink);font:inherit;margin-bottom:16px}
.fxl{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:12px;padding:0;margin:0;list-style:none}
.ef{display:flex;gap:12px;align-items:flex-start;background:var(--card);border:1px solid var(--line);border-radius:6px;padding:12px 14px}
.ef:hover{border-color:var(--blue)}
.ef .n{font-variant-numeric:tabular-nums;font-weight:800;color:var(--blue);min-width:1.6em}
.ef code{display:inline-block;font-family:ui-monospace,Menlo,Consolas,monospace;font-size:.95rem;font-weight:600;color:var(--blue);background:var(--bg);border:1px solid var(--line);border-radius:4px;padding:1px 8px;margin-bottom:4px;word-break:break-all}
.ef div span{display:block;color:var(--mute);font-size:.92rem}
.ef[hidden]{display:none}
.sv{display:grid;gap:12px;padding:0;list-style:none;margin:0}
.sv li{padding:14px 0;border-bottom:1px solid var(--line)}.sv b{display:block;font-size:1.1rem}.sv span{color:var(--mute)}
.btn{display:inline-block;background:var(--ink);color:var(--bg);padding:14px 22px;border-radius:6px;font-weight:600;text-decoration:none;margin:8px 10px 0 0}
.btn.alt{background:none;color:var(--ink);border:2px solid var(--ink)}
footer{padding:64px 0 40px;color:var(--mute);font-size:.9rem}
nav{position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);z-index:5;flex-wrap:wrap}
section{scroll-margin-top:60px}
.photo.no{aspect-ratio:1/1;display:grid;place-items:center;background:var(--blue);color:#fff;font-size:5rem;font-weight:800;border-radius:6px}
.fxl:not(.all) .ef:nth-child(n+13){display:none}
.more{cursor:pointer;font:inherit;font-weight:600;margin-top:16px}
body{background-image:radial-gradient(600px 400px at 90% 0,rgba(45,59,255,.18),transparent),radial-gradient(500px 400px at 0 30%,rgba(224,69,123,.14),transparent);background-attachment:fixed}
h1 .wd{display:inline-block;opacity:0;animation:in .7s cubic-bezier(.2,.8,.2,1) forwards}
h1 .hl{background:linear-gradient(90deg,var(--blue),#e0457b,var(--blue));background-size:200% 100%;-webkit-background-clip:text;background-clip:text;color:transparent}
h1 .wd.hl{animation:in .7s cubic-bezier(.2,.8,.2,1) forwards,shine 4s linear infinite}
@keyframes in{from{opacity:0;transform:translateX(-60px)}to{opacity:1;transform:none}}
@keyframes shine{to{background-position:-200% 0}}
.mq{overflow:hidden;background:var(--ink);color:var(--bg);padding:12px 0;margin-top:40px;font-weight:800;white-space:nowrap}
.mq div{display:inline-block;animation:mq 18s linear infinite}
.mq span{padding-right:28px}
@keyframes mq{to{transform:translateX(-50%)}}
.type{min-height:1.6em;font-weight:800;color:var(--blue);font-size:1.2rem;margin:0 0 16px}
.type:after{content:"|";animation:bl 1s steps(1) infinite}
@keyframes bl{50%{opacity:0}}
.rv{opacity:0;transform:translateY(32px);transition:opacity .6s,transform .6s}
.rv.on{opacity:1;transform:none}
.w,.ef,.btn{box-shadow:0 8px 24px rgba(20,21,60,.08)}
.w{transition:opacity .6s,transform .6s,border-color .2s}
.w.rv.on:hover{transform:translateY(-6px)}
@media (prefers-reduced-motion:reduce){h1 .wd,.mq div,.type:after{animation:none!important;opacity:1}.rv{opacity:1;transform:none;transition:none}}
.photo{max-width:380px;justify-self:center;aspect-ratio:1/1;padding:7px;isolation:isolate}
.photo:before{display:block;content:"";position:absolute;inset:0;border-radius:50%;background:conic-gradient(var(--blue),#e0457b,var(--sun),var(--blue));animation:spin 5s linear infinite;z-index:-1}
.photo img,.photo.no{border-radius:50%;height:100%;object-fit:cover}
@keyframes spin{to{transform:rotate(1turn)}}
@media (prefers-reduced-motion:reduce){.photo:before{animation:none}}
/* heavy */
:root[data-theme="dark"]{--bg:#090a1c;--card:rgba(32,35,78,.55);--line:rgba(140,150,255,.22);--blue:#8b94ff}
body{overflow-x:hidden}
#fx{position:fixed;inset:0;width:100%;height:100%;z-index:-1;pointer-events:none}
body:before{content:"";position:fixed;inset:0;z-index:-2;pointer-events:none;background-image:linear-gradient(rgba(139,148,255,.08) 1px,transparent 1px),linear-gradient(90deg,rgba(139,148,255,.08) 1px,transparent 1px);background-size:44px 44px}
#bar{position:fixed;top:env(safe-area-inset-top,0px);left:0;height:4px;width:0;background:linear-gradient(90deg,#2D3BFF,#e0457b,#FFD84D);z-index:20}
nav{justify-content:center;gap:6px;background:rgba(9,10,28,.8);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);margin:0 -20px;padding:14px 10px;border-bottom:1px solid var(--line)}
nav a{padding:6px 12px;border:1px solid var(--line);border-radius:99px}
nav a:hover{text-decoration:none;background:var(--blue);color:#090a1c}
.photo{filter:drop-shadow(0 0 34px rgba(139,148,255,.5))}
h2{font-size:2.4rem;background:linear-gradient(90deg,#fff,#8b94ff,#ff6fa3);-webkit-background-clip:text;background-clip:text;color:transparent}
h2:after{content:"";display:block;width:70px;height:4px;border-radius:4px;background:linear-gradient(90deg,#2D3BFF,#e0457b);margin-top:6px}
.w,.ef,.tl,.sv li,.fq{backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px)}
.w,.ef{border-radius:16px}
.ef:hover,.w:hover{box-shadow:0 0 28px rgba(139,148,255,.45)}
.th{position:relative;overflow:hidden;background-image:linear-gradient(135deg,rgba(255,255,255,.25),transparent 45%,rgba(0,0,0,.35))}
.th:after{content:"";position:absolute;top:0;bottom:0;width:40%;left:-60%;background:linear-gradient(100deg,transparent,rgba(255,255,255,.4),transparent);animation:sweep 3.5s ease-in-out infinite}
@keyframes sweep{60%,100%{left:140%}}
.sv li{background:var(--card);border:1px solid var(--line);border-left:4px solid #e0457b;border-radius:14px;padding:16px}
.btn{background:linear-gradient(90deg,#2D3BFF,#e0457b);color:#fff;border-radius:99px}
.btn.alt{background:none;color:var(--ink);border:2px solid var(--blue)}
.mq{background:linear-gradient(90deg,#2D3BFF,#e0457b);color:#fff;transform:rotate(-2deg) scale(1.04)}
@media (prefers-reduced-motion:reduce){.th:after{display:none}}
@media (min-width:720px){main{max-width:1040px}.hero{grid-template-columns:minmax(0,1fr) auto;grid-template-rows:auto auto;column-gap:40px;align-items:center;margin-top:40px}
.hero h1{grid-column:1;grid-row:1;align-self:end}.hero .lead{grid-column:1;grid-row:2;align-self:start}
.hero .photo{grid-column:2;grid-row:1/3;width:clamp(280px,34vw,400px);max-width:none}
nav{margin:0;border:1px solid var(--line);border-radius:99px;top:calc(env(safe-area-inset-top,0px) + 10px)}}
</style>
</head>
<body>
<canvas id="fx" aria-hidden="true"></canvas><div id="bar" aria-hidden="true"></div>
<main>
<nav><a href="#work">Kaam</a><a href="#effects">Effects</a><a href="#services">Services</a><a href="#contact">Contact</a></nav>

<header>
<div class="hero">
<h1 aria-label="Seraj Tutorial, tech video editor."><span class="wd">Seraj</span> <span class="wd" style="animation-delay:.15s">Tutorial,</span><br><span class="wd hl" style="animation-delay:.35s">tech</span> <span class="wd hl" style="animation-delay:.5s">video</span> <span class="wd hl" style="animation-delay:.65s">editor.</span></h1>
<figure class="photo"><img src="photo.webp" alt="Seraj Tutorial ki photo" width="1200" height="1200" onerror="this.parentNode.classList.add('no');this.parentNode.textContent='ST'"></figure>
<p class="lead">Tech reviews, unboxing aur tutorial videos ko saaf, tez aur samajhne mein aasan banata hoon.</p>
</div>
<p class="type" id="type" aria-hidden="true">Tech review edit</p>
<div class="tl" id="tl" aria-hidden="true">
<div class="row"><i style="flex:3"></i><i class="b" style="flex:2"></i><i style="flex:4"></i><i class="c" style="flex:2"></i><i style="flex:3"></i></div>
<div class="row"><i class="g" style="flex:2"></i><i class="c" style="flex:4"></i><i class="g" style="flex:1"></i><i class="b" style="flex:3"></i><i class="g" style="flex:4"></i></div>
<div class="ph" id="ph"></div>
</div>
<p class="tc" id="tc">00:00:12:00 – timeline ko khiskao</p>
</header>
<div class="mq" aria-hidden="true"><div><span>TECH REVIEWS</span><span>★</span><span>UNBOXING</span><span>★</span><span>TUTORIALS</span><span>★</span><span>SHORTS &amp; REELS</span><span>★</span><span>TECH REVIEWS</span><span>★</span><span>UNBOXING</span><span>★</span><span>TUTORIALS</span><span>★</span><span>SHORTS &amp; REELS</span><span>★</span><span>TECH REVIEWS</span><span>★</span><span>UNBOXING</span><span>★</span><span>TUTORIALS</span><span>★</span><span>SHORTS &amp; REELS</span><span>★</span><span>TECH REVIEWS</span><span>★</span><span>UNBOXING</span><span>★</span><span>TUTORIALS</span><span>★</span><span>SHORTS &amp; REELS</span><span>★</span></div></div>

<section id="work">
<h2>Kaam</h2>
<div class="grid">
<a class="w" href="https://youtube.com/@serajpicture98" target="_blank" rel="noopener"><div class="th" style="background:#2D3BFF">▶</div><div class="t"><b>Tech review edit</b><span>Unboxing, B-roll, captions, sound</span></div></a>
<a class="w" href="https://youtube.com/@serajpicture98" target="_blank" rel="noopener"><div class="th" style="background:#e0457b">▶</div><div class="t"><b>Tech Shorts &amp; Reels</b><span>Quick tips aur news, 30–60 sec</span></div></a>
<a class="w" href="https://youtube.com/@serajpicture98" target="_blank" rel="noopener"><div class="th" style="background:#15163A">▶</div><div class="t"><b>Tutorial videos</b><span>Screen recording, zoom, step-by-step</span></div></a>
</div>
</section>

<section id="effects">
<h2>Effects</h2>
<div class="grid">
<div class="w fx"><div class="th" style="background:#2D3BFF">TRANSITIONS</div><div class="t"><b>Smooth transitions</b><span>Whip, zoom aur glitch cuts jo flow banaye rakhein.</span></div></div>
<div class="w fx"><div class="th" style="background:#e0457b">COLOR GRADE</div><div class="t"><b>Color grading</b><span>Cinematic look, tech product ke colors pop karte hain.</span></div></div>
<div class="w fx"><div class="th" style="background:#15163A">SPEED RAMP</div><div class="t"><b>Speed ramp &amp; slow-mo</b><span>Beat ke saath fast/slow motion ke effects.</span></div></div>
<div class="w fx"><div class="th" style="background:#0f9d8a">TEXT FX</div><div class="t"><b>Text &amp; captions animation</b><span>Animated titles, auto captions aur lower thirds.</span></div></div>
<div class="w fx"><div class="th" style="background:#7a3df0">GREEN SCREEN</div><div class="t"><b>Green screen &amp; masking</b><span>Background change, cutouts aur object tracking.</span></div></div>
<div class="w fx"><div class="th" style="background:#d98a00">SOUND FX</div><div class="t"><b>Sound design</b><span>Whoosh, hits aur background music ka sahi mix.</span></div></div>
</div>

<h3 class="eh">51 effects</h3>
<p class="lead" style="margin-bottom:14px">Ye naam type karo, ye effect lag jayega.</p>
<input class="fq" id="fq" type="search" placeholder="Effect dhoondo (jaise: orbit)" aria-label="Effect dhoondo">
<ul class="fxl" id="fxl">
<li class="ef"><span class="n">01</span><div><code>noise</code><span>Reels pile up behind your head</span></div></li>
<li class="ef"><span class="n">02</span><div><code>lineup</code><span>Numbered tiles fan out above your head</span></div></li>
<li class="ef"><span class="n">03</span><div><code>locked-on</code><span>Brackets lock onto your face and the camera follows you</span></div></li>
<li class="ef"><span class="n">04</span><div><code>orbit</code><span>Your reels circle your head, behind you at the top</span></div></li>
<li class="ef"><span class="n">05</span><div><code>lean-in</code><span>A quick punch-in on one word</span></div></li>
<li class="ef"><span class="n">06</span><div><code>backdrop-word</code><span>A giant word drops in behind you</span></div></li>
<li class="ef"><span class="n">07</span><div><code>spotlight</code><span>Kill the lights, keep you lit</span></div></li>
<li class="ef"><span class="n">08</span><div><code>the-bill</code><span>Your instructions print out like a receipt</span></div></li>
<li class="ef"><span class="n">09</span><div><code>moody</code><span>A moody colour grade</span></div></li>
<li class="ef"><span class="n">10</span><div><code>swipe</code><span>A before and after slider</span></div></li>
<li class="ef"><span class="n">11</span><div><code>todo</code><span>A checklist beside your head that ticks off as you talk</span></div></li>
<li class="ef"><span class="n">12</span><div><code>comment-box</code><span>An Instagram comment types itself and posts</span></div></li>
<li class="ef"><span class="n">13</span><div><code>tap</code><span>A Follow button flips to Following</span></div></li>
<li class="ef"><span class="n">14</span><div><code>pause-point</code><span>Freeze frame with a hand-drawn arrow</span></div></li>
<li class="ef"><span class="n">15</span><div><code>uninstall</code><span>A glitchy uninstall bar breaks the frame</span></div></li>
<li class="ef"><span class="n">16</span><div><code>reel-frame</code><span>Your video shrinks into a reel card</span></div></li>
<li class="ef"><span class="n">17</span><div><code>shortcut-rain</code><span>Keyboard keys rain down behind you</span></div></li>
<li class="ef"><span class="n">18</span><div><code>reject-stamp</code><span>A big red stamp slams down</span></div></li>
<li class="ef"><span class="n">19</span><div><code>countdown-flip</code><span>A 3, 2, 1 flip clock above your head</span></div></li>
<li class="ef"><span class="n">20</span><div><code>rabbit-hole</code><span>The room tunnels away behind you</span></div></li>
<li class="ef"><span class="n">21</span><div><code>cover-star</code><span>You become a magazine cover</span></div></li>
<li class="ef"><span class="n">22</span><div><code>scribble</code><span>Marker doodles draw themselves around you</span></div></li>
<li class="ef"><span class="n">23</span><div><code>glass-widgets</code><span>Frosted glass widgets and mini artifacts float around your head</span></div></li>
<li class="ef"><span class="n">24</span><div><code>red-collage</code><span>Black and white you, a giant red word behind, three lines slam in</span></div></li>
<li class="ef"><span class="n">25</span><div><code>split-headline</code><span>A headline card slides down and pushes you to the bottom half</span></div></li>
<li class="ef"><span class="n">26</span><div><code>pastel-word</code><span>Lavender room, a giant word behind you, a profile card gets followed</span></div></li>
<li class="ef"><span class="n">27</span><div><code>check-pills</code><span>Grid-paper room, your reels pinned behind you, blue pills get clicked</span></div></li>
<li class="ef"><span class="n">28</span><div><code>timeline</code><span>A dark red film look with an editing timeline and a glowing playhead</span></div></li>
<li class="ef"><span class="n">29</span><div><code>headline-box</code><span>A punch-in with a clean two-line headline</span></div></li>
<li class="ef"><span class="n">30</span><div><code>profile-wall</code><span>Your reels grid fills the wall while a counter ticks up</span></div></li>
<li class="ef"><span class="n">31</span><div><code>tier-list</code><span>A tier list drops in and Claude flies into S tier</span></div></li>
<li class="ef"><span class="n">32</span><div><code>broll-split</code><span>B-roll on top with a price-tag sticker, you below</span></div></li>
<li class="ef"><span class="n">33</span><div><code>phone-fan</code><span>Your reels fan out like a hand of phones</span></div></li>
<li class="ef"><span class="n">34</span><div><code>dot-reveal</code><span>Your shot builds out of glowing dots, then snaps into focus</span></div></li>
<li class="ef"><span class="n">35</span><div><code>headline-wall</code><span>Your headlines pile up behind your head, then a total pops in front</span></div></li>
<li class="ef"><span class="n">36</span><div><code>checklist</code><span>A Claude task list under your chin, each step ticks green</span></div></li>
<li class="ef"><span class="n">37</span><div><code>liquid-glass-graph</code><span>A liquid glass card with a graph that climbs and a number that counts up</span></div></li>
<li class="ef"><span class="n">38</span><div><code>carousel-spin</code><span>Your reels spin around you in a 3D carousel</span></div></li>
<li class="ef"><span class="n">39</span><div><code>match-cut</code><span>News pages cut on one word, locked in place behind your head</span></div></li>
<li class="ef"><span class="n">40</span><div><code>apple-toggles</code><span>iPhone switches flip on under your chin, one line at a time</span></div></li>
<li class="ef"><span class="n">41</span><div><code>led-sign</code><span>The lights drop and a glowing LED sign types itself out behind you</span></div></li>
<li class="ef"><span class="n">42</span><div><code>slow-push</code><span>A slow cinematic push-in while the room melts out of focus</span></div></li>
<li class="ef"><span class="n">43</span><div><code>over-the-shoulder-zoom</code><span>Pushes into one corner, a liquid glass graph pops beside your head, then the other corner with a second graph</span></div></li>
<li class="ef"><span class="n">44</span><div><code>messages</code><span>iMessage notifications pop in one after another with a soft glow</span></div></li>
<li class="ef"><span class="n">45</span><div><code>place-in-grid</code><span>You shrink into the centre of your 3x3 profile grid, your reels pop in around you with view counts</span></div></li>
<li class="ef"><span class="n">46</span><div><code>tape-label</code><span>A strip of yellow tape with your line lands on your chest</span></div></li>
<li class="ef"><span class="n">47</span><div><code>select-resize</code><span>A blue selection box grabs your number and a cursor drags it bigger</span></div></li>
<li class="ef"><span class="n">48</span><div><code>wave-trim</code><span>The silent parts of your voice are trimmed away on screen until only your words are left</span></div></li>
<li class="ef"><span class="n">49</span><div><code>huge-strike</code><span>One huge serif word fills the wall behind you, then a red line crosses it out</span></div></li>
<li class="ef"><span class="n">50</span><div><code>crayon-write</code><span>A red crayon writes your word behind your head, then underlines it</span></div></li>
<li class="ef"><span class="n">51</span><div><code>fan-build</code><span>Your reel covers deal into a fan behind your head, one card at a time</span></div></li>
</ul>
<p class="tc" id="fnone" hidden>Koi effect nahi mila.</p>
<button type="button" class="btn alt more" id="more">Sabhi 51 effects dekhein</button>
</section>

<section id="services">
<h2>Services</h2>
<ul class="sv">
<li><b>Tech review &amp; unboxing</b><span>Product shots, B-roll, text aur graphics ke saath.</span></li>
<li><b>Tutorial &amp; screen recording</b><span>Zoom, highlights aur clear voiceover sync.</span></li>
<li><b>Shorts, Reels &amp; thumbnails</b><span>Tez cuts aur click-worthy thumbnail.</span></li>
</ul>
<p class="lead" style="margin-top:20px">Software: CapCut, Lightroom, Alight Motion, After Effects.</p>
</section>

<section id="contact">
<h2>Kaam karwana hai?</h2>
<a class="btn" href="https://wa.me/919835034814">WhatsApp pe message karein</a>
<a class="btn alt" href="mailto:sa2918637@gmail.com">Email bhejein</a>
</section>

<footer>© 2026 Seraj Tutorial</footer>
</main>
<script>
(function(){
var tl=document.getElementById('tl'),ph=document.getElementById('ph'),tc=document.getElementById('tc');
function move(x){var r=tl.getBoundingClientRect(),p=Math.min(Math.max((x-r.left)/r.width,0),1);
ph.style.left=(p*100)+'%';var s=Math.round(p*120),m=Math.floor(s/60),ss=s%60;
tc.textContent='00:0'+m+':'+(ss<10?'0':'')+ss+':00 – timeline ko khiskao'}
tl.addEventListener('pointermove',function(e){move(e.clientX)});
tl.addEventListener('pointerdown',function(e){move(e.clientX)});
})();
</script>
<script>
(function(){
var q=document.getElementById('fq'),items=document.querySelectorAll('#fxl .ef'),none=document.getElementById('fnone');
if(!q)return;
var list=document.getElementById('fxl'),more=document.getElementById('more');
more.addEventListener('click',function(){var a=list.classList.toggle('all');more.textContent=a?'Kam dikhayein':'Sabhi 51 effects dekhein'});
var open=false;
q.addEventListener('input',function(){var on=q.value.trim()!=='';if(on){list.classList.add('all')}else{list.classList.toggle('all',more.textContent==='Kam dikhayein')}more.hidden=on});
q.addEventListener('input',function(){var v=q.value.trim().toLowerCase(),c=0;
items.forEach(function(li){var ok=li.textContent.toLowerCase().indexOf(v)>-1;li.hidden=!ok;if(ok)c++});
none.hidden=c>0});
})();
</script>
<script>
(function(){
if(window.matchMedia('(prefers-reduced-motion:reduce)').matches)return;
var el=document.getElementById('type'),t=['Tech review edit','Unboxing videos','Shorts aur Reels','Color grading','Motion text'],i=0,n=0,d=false;
(function tick(){var w=t[i];n+=d?-1:1;el.textContent=w.slice(0,n);var ms=d?40:85;
if(!d&&n===w.length){d=true;ms=1400}else if(d&&n===0){d=false;i=(i+1)%t.length;ms=300}setTimeout(tick,ms)})();
if(!('IntersectionObserver' in window))return;
var o=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){e.target.classList.add('on');o.unobserve(e.target)}})});
document.querySelectorAll('section h2,.w,.sv li,.btn:not(.more)').forEach(function(x){x.classList.add('rv');o.observe(x)});
})();
</script>
<script>
(function(){
var bar=document.getElementById('bar');
addEventListener('scroll',function(){var h=document.documentElement.scrollHeight-innerHeight;bar.style.width=(h>0?scrollY/h*100:0)+'%'},{passive:true});
var c=document.getElementById('fx'),x=c.getContext('2d'),W,H,P=[];
function size(){W=c.width=innerWidth;H=c.height=innerHeight}
size();addEventListener('resize',size);
for(var i=0;i<55;i++)P.push({x:Math.random()*W,y:Math.random()*H,a:(Math.random()-.5)*.5,b:(Math.random()-.5)*.5});
var still=matchMedia('(prefers-reduced-motion:reduce)').matches;
(function draw(){x.clearRect(0,0,W,H);
P.forEach(function(p,i){p.x=(p.x+p.a+W)%W;p.y=(p.y+p.b+H)%H;x.fillStyle='rgba(170,178,255,.8)';x.fillRect(p.x,p.y,2,2);
for(var j=i+1;j<P.length;j++){var q=P[j],d=Math.hypot(p.x-q.x,p.y-q.y);if(d<100){x.strokeStyle='rgba(139,148,255,'+(1-d/100)*.35+')';x.beginPath();x.moveTo(p.x,p.y);x.lineTo(q.x,q.y);x.stroke()}}});
if(!still)requestAnimationFrame(draw)})();
})();
</script>
</body>
</html>
