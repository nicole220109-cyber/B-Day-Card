<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Happy Birthday Card</title>
<style>
  :root{
    --kraft:#b9895f;
    --kraft-dark:#a5754c;
    --paper:#f3ead6;
    --denim:#33507a;
    --orange:#e8703a;
    --pink:#e69bb0;
  }

  *{ box-sizing:border-box; }

  html,body{
    margin:0;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    background:
      radial-gradient(circle at 15% 20%, rgba(255,255,255,.06), transparent 55%),
      radial-gradient(circle at 85% 80%, rgba(0,0,0,.08), transparent 55%),
      var(--kraft);
    font-family: 'Comic Sans MS', 'Segoe UI', sans-serif;
    overflow:hidden;
  }

  /* scattered background stars for scrapbook flair */
  .confetti{
    position:fixed; inset:0; pointer-events:none; z-index:0;
  }
  .confetti span{
    position:absolute;
    font-size: 22px;
    color: rgba(255,255,255,.35);
    animation: twinkle 3s ease-in-out infinite;
  }
  @keyframes twinkle{ 0%,100%{opacity:.25} 50%{opacity:.7} }

  .scene{
    position:relative;
    width: 700px;
    height: 460px;
    max-width: 94vw;
    max-height: 80vh;
    z-index:1;
  }

  .anchor{
    position:absolute;
    top:50%; left:50%;
  }

  /* ---------- COVER ---------- */
  .cover{
    position:absolute;
    top:50%; left:50%;
    width: 320px;
    height: 440px;
    transform: translate(-50%,-50%) rotateY(0deg) scale(1);
    transform-origin: center center;
    transition: transform .8s cubic-bezier(.6,-0.1,.3,1.3), opacity .6s ease;
    cursor: pointer;
    border-radius: 6px;
    box-shadow: 0 18px 40px rgba(0,0,0,.4);
    overflow:hidden;
    z-index: 3;
    border: 0;
    padding: 0;
    background: transparent;
  }
  .cover img{
    width:100%; height:100%; object-fit:cover; display:block;
    pointer-events:none;
  }
  .cover .hint{
    position:absolute; bottom:10px; left:0; right:0;
    text-align:center;
    color:#fff;
    font-size:13px;
    text-shadow:0 1px 3px rgba(0,0,0,.6);
    background: rgba(0,0,0,.25);
    padding:6px 0;
  }

  .scene.is-open .cover{
    transform: translate(-50%,-50%) rotateY(-95deg) scale(.9);
    opacity: 0;
    pointer-events: none;
  }

  /* focus styles for keyboard users */
  .cover:focus-visible{
    outline: 3px solid rgba(255,255,255,.25);
    outline-offset: 6px;
    border-radius: 8px;
  }

  /* ---------- SPREAD ---------- */
  .spread{
    position:absolute;
    top:50%; left:50%;
    width: 660px;
    height: 440px;
    transform: translate(-50%,-50%) scale(.85);
    opacity:0;
    pointer-events:none;
    transition: transform .7s ease .15s, opacity .5s ease .15s;
    display:flex;
    box-shadow: 0 20px 50px rgba(0,0,0,.45);
    border-radius: 8px;
    overflow:hidden;
    z-index:2;
  }
  .scene.is-open .spread{
    transform: translate(-50%,-50%) scale(1);
    opacity:1;
    pointer-events:auto;
  }

  .page{
    position:relative;
    width:50%;
    height:100%;
    overflow:hidden;
    background: var(--paper);
  }
  .page-left{ border-right: 1px solid rgba(0,0,0,.08); }

  .hinge-shadow{
    position:absolute;
    top:0; left:50%;
    width:18px; height:100%;
    margin-left:-9px;
    background: linear-gradient(to right, rgba(0,0,0,.25), transparent 40%, transparent 60%, rgba(0,0,0,.25));
    z-index:5;
    pointer-events:none;
  }

  /* ---------- LEFT PAGE: envelope + letter ---------- */
  .envelope-bg{
    position:absolute; inset:0;
    width:100%; height:100%;
    object-fit:cover;
    display:block;
    z-index:1;
  }

  .letter{
    position:absolute;
    top: 8%;
    left: 6%;
    width: 42%;
    height: 55%;
    background: var(--paper);
    border-radius: 3px;
    box-shadow: 0 4px 10px rgba(0,0,0,.25);
    z-index: 2;
    cursor: pointer;
    overflow:hidden;
    transform: rotate(-2deg);
    transition: all .5s cubic-bezier(.5,0,.2,1.3);
  }
  .letter:hover{ filter: brightness(1.03); }

  .letter.revealed{
    top: 8%;
    left: 8%;
    width: 84%;
    height: 84%;
    transform: rotate(0deg);
    z-index: 6;
    box-shadow: 0 14px 30px rgba(0,0,0,.4);
  }

  .letter-text{
    position:absolute; inset:0;
    padding: 22px 20px;
    overflow-y:auto;
    font-size: 12.5px;
    line-height: 1.55;
    color:#2b2b2b;
    opacity: 0;
    transition: opacity .35s ease .15s;
  }
  .letter.revealed .letter-text{ opacity: 1; }

  .letter-text p{ margin: 0 0 12px 0; }
  .letter-text .sig{ margin-top: 14px; }

  .letter .peek-label{
    position:absolute; inset:0;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:11px;
    color:#8a8a8a;
    opacity:.8;
    transition: opacity .3s;
    text-align:center;
    padding: 0 8px;
  }
  .letter.revealed .peek-label{ opacity:0; }

  .letter:focus-visible{
    outline: 3px solid rgba(0,0,0,.12);
    outline-offset: 4px;
    border-radius: 4px;
  }

  /* ---------- RIGHT PAGE: cake + floating balloons ---------- */
  .cake-bg{
    position:absolute; inset:0;
    width:100%; height:100%;
    object-fit:cover;
    display:block;
    z-index:1;
  }

  .balloons{
    position:absolute; inset:0;
    z-index: 3;
    pointer-events:none;
  }
  .balloon-cluster{ position:absolute; width: 60px; }
  .cluster-left{ top: 6%; left: 4%; animation: floatY 4.2s ease-in-out infinite; }
  .cluster-right{ top: 4%; right: 4%; animation: floatY 3.6s ease-in-out infinite .4s; }

  @keyframes floatY{
    0%,100%{ transform: translateY(0); }
    50%{ transform: translateY(-14px); }
  }

  .balloon{
    position:relative;
    margin-bottom: 14px;
  }
  .balloon svg{ width:100%; display:block; filter: drop-shadow(0 3px 4px rgba(0,0,0,.2)); }
  .balloon .string{
    position:absolute;
    bottom:-40px; left:50%;
    width:1px; height:40px;
    background: rgba(60,40,20,.35);
  }
  .balloon:nth-child(2){ margin-left: 22px; transform: scale(.8); }
  .balloon:nth-child(3){ margin-left: -14px; transform: scale(.65); }

  /* ---------- BACK TO COVER BUTTON ---------- */
  .back-btn{
    position:absolute;
    bottom: 14px; left: 50%;
    transform: translateX(-50%);
    z-index: 10;
    background: var(--orange);
    color:#fff;
    border:none;
    border-radius: 20px;
    padding: 8px 18px;
    font-size: 13px;
    font-family: inherit;
    cursor:pointer;
    box-shadow: 0 4px 10px rgba(0,0,0,.3);
    opacity:0;
    transition: opacity .4s ease .3s;
  }
  .scene.is-open .back-btn{ opacity:1; }
  .back-btn:hover{ background:#d9622b; }

  /* prefers-reduced-motion: reduce animations/transitions for users who request it */
  @media (prefers-reduced-motion: reduce){
    *{
      animation-duration: 0.001ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.001ms !important;
      scroll-behavior: auto !important;
    }
  }

  /* small-screen adjustment */
  @media (max-width:520px){
    .cover{ width: 86vw; height: calc(86vw * 1.375); }
    .spread{ width: 92vw; height: calc(92vw * 0.667); transform: translate(-50%,-50%) scale(.78); }
    .letter.revealed{ width: 86%; left: 6%; }
  }
</style>
</head>
<body>

<div class="confetti" aria-hidden="true">
  <span style="top:8%;left:10%">★</span>
  <span style="top:15%;left:85%">✦</span>
  <span style="top:80%;left:8%">✦</span>
  <span style="top:85%;left:90%">★</span>
  <span style="top:50%;left:3%">✦</span>
  <span style="top:45%;left:95%">★</span>
</div>

<div class="scene" id="scene">
  <div class="anchor">

    <!-- PAGE 1: COVER -->
    <button class="cover" id="cover" aria-expanded="false" aria-label="Open birthday card">
      <img src="cover.jpg" alt="Card cover" loading="lazy" />
      <div class="hint">Tap to open ✨</div>
    </button>

    <!-- OPEN SPREAD -->
    <div class="spread" id="spread" aria-hidden="true">

      <!-- PAGE 2 / 3: LEFT — envelope + letter -->
      <div class="page page-left">
        <img class="envelope-bg" src="envelope.jpg" alt="Envelope with letter" loading="lazy" />
        <div class="letter" id="letter" role="button" tabindex="0" aria-expanded="false" aria-label="Read the letter">
          <div class="peek-label">Tap the letter to read it</div>
          <div class="letter-text">
            <p><strong>Happy birthday my loveee &lt;3</strong></p>
            <p>I'm very thankful to have you in my life, you make my days better. I love talking with you about anything and I am veryyy glad you asked me to be your girlfriend!</p>
            <p>Even though I'm not there to celebrate with you, I still wish for you to have an amazing birthday!!!</p>
            <p>Just know that I am always here to support you and encourage you to do the things your heart desires. I wish for you to continue being amazing, full of joy, successful and healthy :)</p>
            <p>I also hope I can continue being in your life so we can spend some good moments sometime in the future! Happy birthday~</p>
            <p class="sig">From,<br>the one and only NIKI 🐱</p>
          </div>
        </div>
      </div>

      <div class="hinge-shadow" aria-hidden="true"></div>

      <!-- PAGE 4: RIGHT — cake + floating balloons -->
      <div class="page page-right">
        <img class="cake-bg" src="cake.jpg" alt="Birthday cake with balloons" loading="lazy" />
        <div class="balloons" aria-hidden="true">
          <div class="balloon-cluster cluster-left">
            <div class="balloon">
              <svg viewBox="0 0 100 100" aria-hidden="true"><path d="M50 15 C20 15 5 45 25 65 C35 75 45 85 50 95 C55 85 65 75 75 65 C95 45 80 15 50 15 Z" fill="#ffffff" stroke="#e69bb0" stroke-width="4"/><path d="M50 35 L55 50 L70 50 L58 60 L62 75 L50 65 L38 75 L42 60 L30 50 L45 50 Z" fill="#e8c26a"/></svg>
              <div class="string"></div>
            </div>
            <div class="balloon">
              <svg viewBox="0 0 100 100" aria-hidden="true"><path d="M50 15 C20 15 5 45 25 65 C35 75 45 85 50 95 C55 85 65 75 75 65 C95 45 80 15 50 15 Z" fill="#ffffff" stroke="#e69bb0" stroke-width="4"/><path d="M50 35 L55 50 L70 50 L58 60 L62 75 L50 65 L38 75 L42 60 L30 50 L45 50 Z" fill="#e8c26a"/></svg>
            </div>
          </div>
          <div class="balloon-cluster cluster-right">
            <div class="balloon">
              <svg viewBox="0 0 100 100" aria-hidden="true"><path d="M50 15 C20 15 5 45 25 65 C35 75 45 85 50 95 C55 85 65 75 75 65 C95 45 80 15 50 15 Z" fill="#ffffff" stroke="#e69bb0" stroke-width="4"/><path d="M50 35 L55 50 L70 50 L58 60 L62 75 L50 65 L38 75 L42 60 L30 50 L45 50 Z" fill="#e8c26a"/></svg>
              <div class="string"></div>
            </div>
            <div class="balloon">
              <svg viewBox="0 0 100 100" aria-hidden="true"><path d="M50 15 C20 15 5 45 25 65 C35 75 45 85 50 95 C55 85 65 75 75 65 C95 45 80 15 50 15 Z" fill="#ffffff" stroke="#e69bb0" stroke-width="4"/><path d="M50 35 L55 50 L70 50 L58 60 L62 75 L50 65 L38 75 L42 60 L30 50 L45 50 Z" fill="#e8c26a"/></svg>
            </div>
          </div>
        </div>
      </div>

      <button class="back-btn" id="backBtn" aria-label="Close card">← Back to cover</button>
    </div>
  </div>
</div>

<script>
  const scene = document.getElementById('scene');
  const cover = document.getElementById('cover');
  const letter = document.getElementById('letter');
  const backBtn = document.getElementById('backBtn');
  const spread = document.getElementById('spread');

  function openCard(){
    scene.classList.add('is-open');
    spread.setAttribute('aria-hidden','false');
    cover.setAttribute('aria-expanded','true');
    // move focus to back button for keyboard users
    backBtn.focus();
  }

  function closeCard(){
    scene.classList.remove('is-open');
    spread.setAttribute('aria-hidden','true');
    cover.setAttribute('aria-expanded','false');
    // ensure letter is closed
    letter.classList.remove('revealed');
    letter.setAttribute('aria-expanded','false');
    // return focus to cover
    cover.focus();
  }

  cover.addEventListener('click', openCard);
  cover.addEventListener('keydown', (e) => {
    if(e.key === 'Enter' || e.key === ' '){
      e.preventDefault();
      openCard();
    }
  });

  letter.addEventListener('click', (e) => {
    e.stopPropagation();
    const opened = letter.classList.toggle('revealed');
    letter.setAttribute('aria-expanded', opened ? 'true' : 'false');
    // if revealed, move focus to the letter content for screen readers
    if(opened){
      const text = letter.querySelector('.letter-text');
      if(text) text.focus?.();
    }
  });

  letter.addEventListener('keydown', (e) => {
    if(e.key === 'Enter' || e.key === ' '){
      e.preventDefault();
      letter.click();
    }
    // Escape closes a revealed letter
    if(e.key === 'Escape' && letter.classList.contains('revealed')){
      letter.classList.remove('revealed');
      letter.setAttribute('aria-expanded','false');
      letter.focus();
    }
  });

  backBtn.addEventListener('click', (e) => {
    e.stopPropagation();
    closeCard();
  });

  backBtn.addEventListener('keydown', (e) => {
    // make Escape close too
    if(e.key === 'Escape'){
      e.preventDefault();
      closeCard();
    }
  });

  // ensure clicking outside resets letter (optional)
  scene.addEventListener('click', () => {
    if(scene.classList.contains('is-open')){
      // do nothing (keeps spread open)
    }
  });
</script>

</body>
</html>
