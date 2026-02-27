<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dos Recuerdos — Two Memories, One Evening</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400;1,500;1,600&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,400&display=swap" rel="stylesheet">
<style>
/* ════════════════════════════════════════
   RESET & VARIABLES
   ════════════════════════════════════════ */
:root {
  --midnight: #0e0824;
  --deep: #1a1040;
  --purple: #2d1b69;
  --violet: #3d2880;
  --amethyst: #5c3d99;
  --lavender: #8b6cc0;
  --crimson: #c2185b;
  --ember: #d84315;
  --gold: #c9a84c;
  --gold-soft: #d4b76a;
  --cream: #f5f0e8;
  --warm: #faf7f2;
  --parchment: #eee9e0;
  --charcoal: #1a1a1a;
  --text: #2c2c2c;
  --muted: #6b6470;
  --ghost: rgba(255,255,255,0.5);
  --light: rgba(255,255,255,0.72);
  --bright: rgba(255,255,255,0.92);
}

*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth;overflow-x:hidden}
body{
  font-family:'DM Sans',sans-serif;
  background:var(--midnight);
  color:var(--text);
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
  overflow-x:hidden;
}
img{display:block;max-width:100%}
a{color:inherit;text-decoration:none}

/* ════════════════════════════════════════
   GRAIN OVERLAY — cinematic texture
   ════════════════════════════════════════ */
body::after{
  content:'';
  position:fixed;
  inset:0;
  pointer-events:none;
  z-index:9999;
  opacity:0.035;
  background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  background-size:256px;
}

/* ════════════════════════════════════════
   NAVIGATION
   ════════════════════════════════════════ */
.nav{
  position:fixed;top:0;left:0;right:0;z-index:100;
  padding:28px 48px;
  display:flex;justify-content:space-between;align-items:center;
  transition:all 0.6s cubic-bezier(0.16,1,0.3,1);
}
.nav.scrolled{
  padding:18px 48px;
  background:rgba(14,8,36,0.92);
  backdrop-filter:blur(16px);
  -webkit-backdrop-filter:blur(16px);
}
.nav-logo{
  font-family:'Cormorant Garamond',serif;
  font-size:17px;font-weight:500;letter-spacing:0.5px;
  color:white;
}
.nav-links{display:flex;gap:36px;list-style:none}
.nav-links a{
  font-size:11px;font-weight:500;letter-spacing:2px;text-transform:uppercase;
  color:var(--ghost);transition:color 0.3s;
}
.nav-links a:hover{color:white}
.nav-contact{
  font-size:11px;font-weight:500;letter-spacing:1.5px;text-transform:uppercase;
  color:var(--gold);border:1px solid rgba(201,168,76,0.35);
  padding:10px 24px;transition:all 0.3s;
}
.nav-contact:hover{
  background:var(--gold);color:var(--midnight);
  border-color:var(--gold);
}

/* ════════════════════════════════════════
   HERO
   ════════════════════════════════════════ */
.hero{
  position:relative;min-height:100vh;min-height:100svh;
  display:flex;flex-direction:column;justify-content:flex-end;
  padding:0 48px 100px;
  background:var(--midnight);overflow:hidden;
}
.hero-glow{
  position:absolute;top:0;left:0;right:0;bottom:0;
  background:
    radial-gradient(ellipse 80% 60% at 65% 40%, rgba(45,27,105,0.45) 0%, transparent 70%),
    radial-gradient(ellipse 50% 50% at 25% 70%, rgba(194,24,91,0.12) 0%, transparent 60%),
    radial-gradient(ellipse 40% 40% at 80% 80%, rgba(92,61,153,0.15) 0%, transparent 50%);
  pointer-events:none;
}
.hero-line{
  position:absolute;top:0;left:48px;width:1px;height:0;
  background:linear-gradient(to bottom,transparent,var(--gold),transparent);
  animation:heroLine 2.5s 0.5s cubic-bezier(0.16,1,0.3,1) forwards;
}
@keyframes heroLine{to{height:40vh}}

.hero-content{position:relative;z-index:2;max-width:900px}

.hero-eyebrow{
  font-size:11px;font-weight:500;letter-spacing:3.5px;text-transform:uppercase;
  color:var(--gold-soft);margin-bottom:32px;
  opacity:0;animation:revealUp 1s 0.8s cubic-bezier(0.16,1,0.3,1) forwards;
}
.hero-title{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(56px,9vw,130px);font-weight:300;
  color:white;line-height:0.88;letter-spacing:-3px;
  margin-bottom:28px;
  opacity:0;animation:revealUp 1.2s 1s cubic-bezier(0.16,1,0.3,1) forwards;
}
.hero-title em{font-weight:400;font-style:italic}
.hero-tagline{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(17px,2.2vw,24px);font-weight:300;font-style:italic;
  color:var(--light);line-height:1.55;max-width:560px;
  opacity:0;animation:revealUp 1s 1.3s cubic-bezier(0.16,1,0.3,1) forwards;
}

.hero-scroll{
  position:absolute;bottom:36px;left:50%;transform:translateX(-50%);
  display:flex;flex-direction:column;align-items:center;gap:10px;
  opacity:0;animation:revealUp 1s 2s cubic-bezier(0.16,1,0.3,1) forwards;
}
.hero-scroll span{
  font-size:9px;font-weight:500;letter-spacing:2.5px;text-transform:uppercase;
  color:rgba(255,255,255,0.25);
}
.hero-scroll-line{
  width:1px;height:40px;background:rgba(255,255,255,0.15);
  position:relative;overflow:hidden;
}
.hero-scroll-line::after{
  content:'';position:absolute;top:-100%;left:0;
  width:1px;height:100%;background:var(--gold);
  animation:scrollPulse 2s infinite;
}
@keyframes scrollPulse{
  0%{top:-100%}50%{top:100%}100%{top:100%}
}
@keyframes revealUp{
  from{opacity:0;transform:translateY(28px)}
  to{opacity:1;transform:translateY(0)}
}

/* ════════════════════════════════════════
   SECTION SHARED
   ════════════════════════════════════════ */
.section-dark{
  background:var(--midnight);
  position:relative;
}
.section-light{
  background:var(--cream);
}
.section-warm{
  background:var(--warm);
}
.pad{padding:140px 48px}
.pad-lg{padding:180px 48px}
.inner{max-width:1100px;margin:0 auto}

.label{
  font-size:11px;font-weight:500;letter-spacing:3px;text-transform:uppercase;
  margin-bottom:16px;display:block;
}
.label-gold{color:var(--gold-soft)}
.label-purple{color:var(--amethyst)}

.heading{
  font-family:'Cormorant Garamond',serif;
  line-height:1.08;letter-spacing:-1.5px;
}
.heading-lg{font-size:clamp(38px,5.5vw,64px);font-weight:300}
.heading-md{font-size:clamp(30px,4vw,48px);font-weight:400}
.heading em{font-style:italic;font-weight:inherit}

.text-white{color:white}
.text-white em{color:var(--lavender)}
.text-dark{color:var(--charcoal)}
.text-dark em{color:var(--amethyst)}

.body-text{
  font-size:15px;font-weight:400;line-height:1.85;
}
.body-light{color:var(--light)}
.body-muted{color:var(--muted)}

/* ════════════════════════════════════════
   INTRO — "who we are" in one breath
   ════════════════════════════════════════ */
.intro{
  position:relative;overflow:hidden;
}
.intro-glow{
  position:absolute;right:-15%;top:-20%;width:50%;height:140%;
  background:radial-gradient(ellipse,rgba(194,24,91,0.08) 0%,transparent 70%);
  pointer-events:none;
}
.intro-grid{
  display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center;
}
.intro-quote{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(26px,3.2vw,38px);font-weight:300;font-style:italic;
  color:var(--bright);line-height:1.45;
  padding-left:28px;
  border-left:1px solid var(--gold);
}
.intro-body{
  display:flex;flex-direction:column;gap:20px;
}
.intro-body p{
  font-size:15px;line-height:1.9;color:var(--light);
}

/* ════════════════════════════════════════
   TRANSITION MOMENTS — poetic pauses
   ════════════════════════════════════════ */
.moment{
  padding:100px 48px;text-align:center;
  background:var(--midnight);position:relative;overflow:hidden;
}
.moment::before{
  content:'';position:absolute;inset:0;
  background:radial-gradient(ellipse at 50% 50%,rgba(45,27,105,0.2) 0%,transparent 60%);
}
.moment-text{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(20px,3vw,30px);font-weight:300;font-style:italic;
  color:var(--ghost);position:relative;z-index:2;
  max-width:600px;margin:0 auto;line-height:1.5;
}

/* ════════════════════════════════════════
   ARTISTS
   ════════════════════════════════════════ */
.artists-header{margin-bottom:80px}
.artist-cards{display:flex;flex-direction:column;gap:1px}

.artist-card{
  display:grid;grid-template-columns:1fr 1fr;
  background:rgba(255,255,255,0.02);
  transition:background 0.5s;
  position:relative;
}
.artist-card:hover{background:rgba(255,255,255,0.04)}

.artist-visual{
  height:480px;position:relative;overflow:hidden;
}
.artist-visual-bg{
  position:absolute;inset:0;
  transition:transform 8s cubic-bezier(0.16,1,0.3,1);
}
.artist-card:hover .artist-visual-bg{transform:scale(1.04)}

.artist-info{
  padding:60px 56px;display:flex;flex-direction:column;justify-content:center;
}
.artist-name{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(32px,4vw,44px);font-weight:400;
  color:white;line-height:1.05;letter-spacing:-1px;
  margin-bottom:8px;
}
.artist-role{
  font-family:'Cormorant Garamond',serif;
  font-size:16px;font-weight:400;font-style:italic;
  color:var(--gold-soft);margin-bottom:28px;
}
.artist-bio{
  font-size:14px;line-height:1.85;color:var(--light);
  max-width:420px;
}
.artist-detail{
  margin-top:24px;display:flex;gap:20px;
}
.artist-tag{
  font-size:10px;font-weight:500;letter-spacing:1.5px;text-transform:uppercase;
  color:var(--ghost);padding:6px 14px;
  border:1px solid rgba(255,255,255,0.1);
}

.artist-card.reverse{direction:rtl}
.artist-card.reverse > *{direction:ltr}

/* Magdalena — special treatment */
.artist-special{
  margin-top:64px;
  padding:56px;
  background:rgba(255,255,255,0.02);
  border:1px solid rgba(255,255,255,0.05);
  display:grid;grid-template-columns:auto 1fr;gap:48px;align-items:center;
}
.artist-special-accent{
  width:4px;height:100%;min-height:120px;
  background:linear-gradient(to bottom,var(--crimson),var(--purple));
  border-radius:2px;
}
.artist-special-content{}
.artist-special-label{
  font-size:10px;font-weight:500;letter-spacing:2.5px;text-transform:uppercase;
  color:var(--crimson);margin-bottom:14px;
}
.artist-special h3{
  font-family:'Cormorant Garamond',serif;
  font-size:28px;font-weight:400;color:white;margin-bottom:6px;
}
.artist-special .role{
  font-family:'Cormorant Garamond',serif;
  font-size:15px;font-style:italic;color:var(--gold-soft);margin-bottom:18px;
}
.artist-special p{
  font-size:14px;line-height:1.85;color:var(--light);max-width:600px;
}

/* ════════════════════════════════════════
   FORMATS — two paths
   ════════════════════════════════════════ */
.formats-intro{
  max-width:560px;margin-bottom:72px;
}
.format-cards{
  display:grid;grid-template-columns:1fr 1fr;gap:32px;
}
.format-card{
  padding:52px 44px;
  background:white;
  border-radius:2px;
  position:relative;
  overflow:hidden;
  transition:transform 0.4s cubic-bezier(0.16,1,0.3,1),box-shadow 0.4s;
}
.format-card:hover{
  transform:translateY(-4px);
  box-shadow:0 20px 60px rgba(0,0,0,0.08);
}
.format-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:3px;
}
.format-card.duo::before{background:var(--purple)}
.format-card.trio::before{background:linear-gradient(90deg,var(--purple),var(--crimson))}

.format-number{
  font-family:'Cormorant Garamond',serif;
  font-size:64px;font-weight:300;
  color:var(--parchment);line-height:1;
  margin-bottom:16px;
}
.format-title{
  font-family:'Cormorant Garamond',serif;
  font-size:30px;font-weight:500;
  color:var(--charcoal);line-height:1.15;
  margin-bottom:6px;letter-spacing:-0.5px;
}
.format-subtitle{
  font-family:'Cormorant Garamond',serif;
  font-size:16px;font-style:italic;
  color:var(--amethyst);margin-bottom:24px;
}
.format-body{
  font-size:14px;line-height:1.85;color:var(--muted);
  margin-bottom:28px;
}

.format-options{display:flex;flex-direction:column;gap:16px}
.format-option{
  padding:18px 22px;
  background:var(--cream);
  border-radius:2px;
  display:flex;justify-content:space-between;align-items:center;
}
.format-option-name{
  font-size:13px;font-weight:500;color:var(--charcoal);
}
.format-option-detail{
  font-size:12px;color:var(--muted);font-style:italic;
}

/* ════════════════════════════════════════
   TESTIMONIALS
   ════════════════════════════════════════ */
.testimonials{position:relative;overflow:hidden}
.testimonials-glow{
  position:absolute;left:-10%;top:0;width:40%;height:100%;
  background:radial-gradient(ellipse,rgba(92,61,153,0.12) 0%,transparent 70%);
  pointer-events:none;
}
.testimonial-list{
  display:flex;flex-direction:column;gap:64px;
  max-width:700px;
}
.testimonial{}
.testimonial-quote{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(22px,2.8vw,28px);font-weight:400;font-style:italic;
  color:var(--bright);line-height:1.5;
  margin-bottom:20px;
}
.testimonial-quote::before{
  content:'"';display:block;
  font-family:'Cormorant Garamond',serif;
  font-size:60px;font-weight:300;color:var(--gold);
  line-height:0.5;margin-bottom:16px;
}
.testimonial-author{
  font-size:13px;font-weight:500;color:var(--light);
}
.testimonial-role{
  font-size:12px;color:var(--ghost);margin-top:2px;
}

/* ════════════════════════════════════════
   VIDEO
   ════════════════════════════════════════ */
.video-section{background:var(--deep)}
.video-grid{
  display:grid;grid-template-columns:repeat(2,1fr);gap:20px;
  margin-top:48px;
}
.video-card{
  position:relative;aspect-ratio:16/9;
  border-radius:2px;overflow:hidden;
  background:var(--midnight);
  cursor:pointer;
}
.video-card iframe{
  width:100%;height:100%;border:none;
  pointer-events:none;
}
.video-card::after{
  content:'▶';
  position:absolute;inset:0;
  display:flex;align-items:center;justify-content:center;
  font-size:24px;color:white;
  background:rgba(14,8,36,0.5);
  transition:background 0.3s;
  pointer-events:none;
}
.video-card:hover::after{
  background:rgba(14,8,36,0.3);
}

/* ════════════════════════════════════════
   CONTACT
   ════════════════════════════════════════ */
.contact{
  text-align:center;
  background:var(--midnight);
  position:relative;overflow:hidden;
}
.contact::before{
  content:'';position:absolute;inset:0;
  background:
    radial-gradient(ellipse at 50% 80%,rgba(45,27,105,0.3) 0%,transparent 60%);
}
.contact-inner{position:relative;z-index:2}
.contact .heading{margin-bottom:20px}
.contact-subtitle{
  font-family:'Cormorant Garamond',serif;
  font-size:18px;font-style:italic;color:var(--ghost);
  margin-bottom:56px;
}
.contact-links{
  display:flex;justify-content:center;gap:48px;align-items:center;
}
.contact-link{
  font-size:14px;font-weight:400;color:var(--light);
  transition:color 0.3s;
  display:flex;align-items:center;gap:10px;
}
.contact-link:hover{color:white}
.contact-link .dot{
  width:5px;height:5px;border-radius:50%;
  background:var(--gold);
}

/* ════════════════════════════════════════
   FOOTER
   ════════════════════════════════════════ */
footer{
  padding:32px 48px;
  background:var(--midnight);
  border-top:1px solid rgba(255,255,255,0.04);
  display:flex;justify-content:space-between;align-items:center;
}
footer .f-logo{
  font-family:'Cormorant Garamond',serif;
  font-size:14px;font-weight:400;color:var(--ghost);
}
footer .f-copy{
  font-size:11px;color:rgba(255,255,255,0.2);letter-spacing:0.5px;
}

/* ════════════════════════════════════════
   DIVIDER
   ════════════════════════════════════════ */
.divider{
  height:1px;
  background:linear-gradient(90deg,transparent,rgba(255,255,255,0.06),transparent);
}
.divider-light{
  height:1px;
  background:linear-gradient(90deg,transparent,rgba(0,0,0,0.06),transparent);
}

/* ════════════════════════════════════════
   SCROLL REVEAL
   ════════════════════════════════════════ */
.reveal{
  opacity:0;transform:translateY(24px);
  transition:opacity 0.9s cubic-bezier(0.16,1,0.3,1),
             transform 0.9s cubic-bezier(0.16,1,0.3,1);
}
.reveal.visible{opacity:1;transform:translateY(0)}
.reveal-d1{transition-delay:0.1s}
.reveal-d2{transition-delay:0.2s}
.reveal-d3{transition-delay:0.3s}
.reveal-d4{transition-delay:0.4s}

/* ════════════════════════════════════════
   RESPONSIVE
   ════════════════════════════════════════ */
@media(max-width:900px){
  .pad{padding:100px 28px}
  .pad-lg{padding:120px 28px}
  .nav{padding:20px 28px}
  .nav.scrolled{padding:14px 28px}
  .nav-links{display:none}
  .hero{padding:0 28px 80px}
  .intro-grid{grid-template-columns:1fr;gap:48px}
  .artist-card{grid-template-columns:1fr}
  .artist-card.reverse{direction:ltr}
  .artist-visual{height:320px}
  .artist-info{padding:40px 32px}
  .format-cards{grid-template-columns:1fr}
  .video-grid{grid-template-columns:1fr}
  .contact-links{flex-direction:column;gap:24px}
  .artist-special{grid-template-columns:1fr;gap:24px;padding:36px}
  .artist-special-accent{width:100%;height:4px;min-height:auto}
  footer{flex-direction:column;gap:12px;text-align:center}
}
</style>
</head>
<body>

<!-- ═══ NAVIGATION ═══ -->
<nav class="nav" id="nav">
  <a href="#" class="nav-logo">dos recuerdos</a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#artists">Artists</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#listen">Listen</a></li>
  </ul>
  <a href="#contact" class="nav-contact">Book a Concert</a>
</nav>

<!-- ═══ HERO ═══ -->
<section class="hero">
  <div class="hero-glow"></div>
  <div class="hero-line"></div>
  <div class="hero-content">
    <div class="hero-eyebrow">Guitar · Flamenco · Live Performance</div>
    <h1 class="hero-title">dos<br><em>recuerdos</em></h1>
    <p class="hero-tagline">There are concerts you come home from.<br>And there are concerts you keep coming back to&thinsp;—&thinsp;in your mind.</p>
  </div>
  <div class="hero-scroll">
    <span>Scroll</span>
    <div class="hero-scroll-line"></div>
  </div>
</section>

<!-- ═══ INTRO ═══ -->
<section class="section-dark intro pad-lg" id="about">
  <div class="intro-glow"></div>
  <div class="inner">
    <div class="intro-grid">
      <div class="intro-quote reveal">
        Two memories. Two guitars. Classical precision meeting flamenco fire&thinsp;—&thinsp;in a single evening.
      </div>
      <div class="intro-body">
        <p class="reveal reveal-d1">Dos Recuerdos is a guitar project built on original compositions where Spanish tradition meets Latin American rhythm, jazz harmony, and the depth of early music.</p>
        <p class="reveal reveal-d2">Depending on the occasion, the duo can be expanded into a full flamenco trio with dance and vocals&thinsp;—&thinsp;transforming the concert into a complete stage experience.</p>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ═══ MOMENT ═══ -->
<div class="moment">
  <p class="moment-text reveal">because music can be an experience</p>
</div>

<div class="divider"></div>

<!-- ═══ ARTISTS ═══ -->
<section class="section-dark pad-lg" id="artists">
  <div class="inner">
    <div class="artists-header">
      <span class="label label-gold reveal">The Artists</span>
      <h2 class="heading heading-lg text-white reveal reveal-d1">Two voices,<br><em>one conversation</em></h2>
    </div>

    <!-- Wojciech -->
    <div class="artist-card reveal">
      <div class="artist-visual">
        <div class="artist-visual-bg" style="background:linear-gradient(135deg,var(--purple) 0%,var(--crimson) 100%)"></div>
      </div>
      <div class="artist-info">
        <h3 class="artist-name">Wojciech Szulc</h3>
        <div class="artist-role">Flamenco Guitar</div>
        <p class="artist-bio">Over 25 years on stage, shaped by the tradition of Paco de Lucía and Vicente Amigo. His playing is built on rhythm, precision, and an instinct for dialogue&thinsp;—&thinsp;bringing the raw pulse of flamenco into every performance.</p>
        <div class="artist-detail">
          <span class="artist-tag">Flamenco Nuevo</span>
          <span class="artist-tag">25+ Years</span>
        </div>
      </div>
    </div>

    <!-- Adam -->
    <div class="artist-card reverse reveal">
      <div class="artist-info">
        <h3 class="artist-name">Adam Pietkiewicz</h3>
        <div class="artist-role">Classical & Flamenco Guitar</div>
        <p class="artist-bio">First Prize laureate at the International Guitar Competition in Templin, Germany. A classical foundation refined toward flamenco and Spanish music. He shapes the lyrical layer, the musical architecture, and the artistic cohesion of every programme.</p>
        <div class="artist-detail">
          <span class="artist-tag">Classical Foundation</span>
          <span class="artist-tag">International Laureate</span>
        </div>
      </div>
      <div class="artist-visual">
        <div class="artist-visual-bg" style="background:linear-gradient(135deg,var(--deep) 0%,var(--violet) 100%)"></div>
      </div>
    </div>

    <!-- Magdalena -->
    <div class="artist-special reveal">
      <div class="artist-special-accent"></div>
      <div class="artist-special-content">
        <div class="artist-special-label">Flamenco Trio Extension</div>
        <h3>Magdalena Jędrzejewska</h3>
        <div class="role">Flamenco Dance & Vocals</div>
        <p>A graduate of the Academy of Music in Gdańsk, with years of training in Spain. When the concert calls for a full stage experience&thinsp;—&thinsp;music, rhythm, and movement as a single force&thinsp;—&thinsp;she transforms the performance into something you don't just hear, but feel.</p>
      </div>
    </div>

  </div>
</section>

<!-- ═══ MOMENT ═══ -->
<div class="moment">
  <p class="moment-text reveal">a sound that lets you listen&thinsp;—&thinsp;and simply be</p>
</div>

<div class="divider"></div>

<!-- ═══ FORMATS ═══ -->
<section class="section-light pad-lg" id="experience">
  <div class="inner">
    <span class="label label-purple reveal">The Experience</span>
    <h2 class="heading heading-lg text-dark reveal reveal-d1">Two ways to <em>listen</em></h2>

    <div class="formats-intro reveal reveal-d2">
      <p class="body-text body-muted">Every event has its own rhythm. The concert adapts to match&thinsp;—&thinsp;as the centrepiece of the evening, or as an atmosphere that lets the occasion breathe.</p>
    </div>

    <div class="format-cards">
      <!-- Duo -->
      <div class="format-card duo reveal reveal-d2">
        <div class="format-number">I</div>
        <h3 class="format-title">Guitar Duo</h3>
        <div class="format-subtitle">intimate & elegant</div>
        <p class="format-body">Two guitars in dialogue — building tension, creating space for musical narrative. Original compositions alongside works inspired by the great flamenco masters.</p>
        <div class="format-options">
          <div class="format-option">
            <span class="format-option-name">Concert format</span>
            <span class="format-option-detail">~75 minutes</span>
          </div>
          <div class="format-option">
            <span class="format-option-name">Ambient accompaniment</span>
            <span class="format-option-detail">2 × ~70 minutes</span>
          </div>
        </div>
      </div>

      <!-- Trio -->
      <div class="format-card trio reveal reveal-d3">
        <div class="format-number">II</div>
        <h3 class="format-title">Flamenco Trio</h3>
        <div class="format-subtitle">guitar, dance & song</div>
        <p class="format-body">Music, rhythm, and movement responding to each other in real time. Traditional flamenco forms — rumba, tangos, bulería, farruca — in original arrangements with improvisation.</p>
        <div class="format-options">
          <div class="format-option">
            <span class="format-option-name">Concert format</span>
            <span class="format-option-detail">60–75 minutes</span>
          </div>
          <div class="format-option">
            <span class="format-option-name">Event sets</span>
            <span class="format-option-detail">2 × 35–40 minutes</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider-light"></div>

<!-- ═══ TESTIMONIALS ═══ -->
<section class="section-dark testimonials pad-lg">
  <div class="testimonials-glow"></div>
  <div class="inner">
    <span class="label label-gold reveal">Trusted By</span>
    <h2 class="heading heading-lg text-white reveal reveal-d1" style="margin-bottom:64px">What they <em>say</em></h2>

    <div class="testimonial-list">
      <div class="testimonial reveal">
        <div class="testimonial-quote">Working with Dos Recuerdos is always a pleasure — their music creates a unique atmosphere that perfectly matches the fine dining experience at ARCO.</div>
        <div class="testimonial-author">Antonio Arcieri</div>
        <div class="testimonial-role">ARCO by Paco Pérez</div>
      </div>
      <div class="testimonial reveal">
        <div class="testimonial-quote">A proven events partner, distinguished by a high artistic standard and an authentically Spanish character.</div>
        <div class="testimonial-author">Maciej Dobrzyniecki</div>
        <div class="testimonial-role">Consul of Spain</div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ═══ VIDEO ═══ -->
<section class="video-section pad" id="listen">
  <div class="inner">
    <span class="label label-gold reveal">Listen</span>
    <h2 class="heading heading-md text-white reveal reveal-d1">See for <em>yourself</em></h2>
    <div class="video-grid">
      <div class="video-card reveal reveal-d1" onclick="this.querySelector('iframe').src+='&autoplay=1'; this.style.pointerEvents='none'; this.querySelector('iframe').style.pointerEvents='auto'; this.querySelector('.video-card::after')">
        <iframe src="https://www.youtube.com/embed/Uod3AVZmQfA" title="Dos Recuerdos — Performance 1" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>
      </div>
      <div class="video-card reveal reveal-d2" onclick="this.querySelector('iframe').src+='&autoplay=1'; this.style.pointerEvents='none'; this.querySelector('iframe').style.pointerEvents='auto';">
        <iframe src="https://www.youtube.com/embed/x0qsDL9cddo" title="Dos Recuerdos — Performance 2" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>
      </div>
      <div class="video-card reveal reveal-d3" onclick="this.querySelector('iframe').src+='&autoplay=1'; this.style.pointerEvents='none'; this.querySelector('iframe').style.pointerEvents='auto';">
        <iframe src="https://www.youtube.com/embed/yg1u78GSIt8" title="Dos Recuerdos — Performance 3" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>
      </div>
      <div class="video-card reveal reveal-d4" onclick="this.querySelector('iframe').src+='&autoplay=1'; this.style.pointerEvents='none'; this.querySelector('iframe').style.pointerEvents='auto';">
        <iframe src="https://www.youtube.com/embed/AFqpmFjzx1M" title="Dos Recuerdos — Performance 4" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ═══ CONTACT ═══ -->
<section class="contact pad-lg" id="contact">
  <div class="contact-inner">
    <span class="label label-gold reveal">Get in Touch</span>
    <h2 class="heading heading-lg text-white reveal reveal-d1" style="margin-bottom:8px">Let's talk about<br><em>your evening</em></h2>
    <p class="contact-subtitle reveal reveal-d2">Every event begins with a conversation.</p>
    <div class="contact-links reveal reveal-d3">
      <a href="tel:+48531603663" class="contact-link">
        <span class="dot"></span>+48 531 603 663
      </a>
      <a href="mailto:contact.dosrecuerdos@gmail.com" class="contact-link">
        <span class="dot"></span>contact.dosrecuerdos@gmail.com
      </a>
    </div>
  </div>
</section>

<!-- ═══ FOOTER ═══ -->
<footer>
  <span class="f-logo">dos recuerdos</span>
  <span class="f-copy">Two memories, one evening</span>
</footer>

<!-- ═══ SCRIPTS ═══ -->
<script>
// Navigation scroll effect
const nav = document.getElementById('nav');
window.addEventListener('scroll', () => {
  nav.classList.toggle('scrolled', window.scrollY > 60);
});

// Scroll reveal
const reveals = document.querySelectorAll('.reveal');
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('visible');
      revealObserver.unobserve(e.target);
    }
  });
}, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });
reveals.forEach(el => revealObserver.observe(el));

// Video cards — activate iframe on click
document.querySelectorAll('.video-card').forEach(card => {
  card.addEventListener('click', function() {
    const iframe = this.querySelector('iframe');
    const src = iframe.getAttribute('src');
    if (!src.includes('autoplay=1')) {
      iframe.src = src + (src.includes('?') ? '&' : '?') + 'autoplay=1';
    }
    iframe.style.pointerEvents = 'auto';
    this.style.cssText += 'pointer-events:auto;';
    // Remove overlay
    this.classList.add('active');
  });
});
</script>

<style>
.video-card.active::after{display:none}
</style>

</body>
</html>
