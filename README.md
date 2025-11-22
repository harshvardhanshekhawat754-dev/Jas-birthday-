<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jas Birthday Festival 🎉🌟</title>
  <link href="https://fonts.googleapis.com/css?family=Pacifico|Poppins:400,700&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: "Poppins", sans-serif;
      background: linear-gradient(135deg,#f694c1,#ffe5ad 45%,#ffd6e0 100%);
      overflow-x: hidden;
      transition: background .5s;
    }
    .entrance {
      min-height:100vh; display:flex;flex-direction:column;align-items:center;justify-content:center;
      position:relative;text-align:center;
      overflow:hidden;
      background: radial-gradient(ellipse at center, #ffe5ad 0%, #ff9a9e 100%);
      box-shadow: 0 4px 34px #fad0c477;
    }
    .entrance h1 {
      font-size:3.5rem;font-family:"Pacifico",cursive;color:#fff;margin-bottom:13px;
      text-shadow: 0px 2px 24px #fdc7fa99;
      letter-spacing:.08em;
      transition: color .43s;
    }
    .entrance button {
      font-size:1.3rem;padding:18px 32px;border-radius:22px;
      background:linear-gradient(90deg,#ffd6e0,#fdffbc);color:#6d51bb;font-weight:bold;
      box-shadow:0 8px 19px #a6c1ee44;
      border:none;margin-top:36px;
      cursor:pointer; font-family:"Pacifico",cursive;
      transition:background .31s,transform .16s;
      animation: btnPulse 2.2s infinite;
    }
    @keyframes btnPulse {0%,100%{box-shadow:0 0 28px #ffd6e0bb;}50%{box-shadow:0 0 54px #fdffbc;}}
    .floating-emoji {
      position:absolute;font-size:2.6rem;opacity:.83;pointer-events:none;
      animation: floatEm 11s linear infinite;
    }
    @keyframes floatEm {0%{top:105vh;}80%{top:8vh;}100%{top:-40px;}}
    /* Wishes Tunnel */
    .wishes-tunnel {margin:50px auto;max-width:600px;display:flex;flex-direction:column;align-items:center;gap:19px;}
    .wish-card {
      background:#fff;border-radius:22px;box-shadow:0 2px 12px #fad0c433;
      padding:24px;font-size:1.27rem;margin:0;
      color:#ea36c7;font-family:"Pacifico",cursive;transition:box-shadow .21s;
      opacity:0;animation:wishShow .7s forwards;animation-delay: var(--delay);
    }
    @keyframes wishShow {to{opacity:1;}}
    .wish-card.secret {background:#ffeafa;color:#a87ffe;}
    /* Surprise Bar */
    .surprise-bar {display:flex;gap:17px;justify-content:center;flex-wrap:wrap;margin:40px auto;}
    .surprise-btn {
      background:linear-gradient(90deg,#fbc2eb,#ffd6e0 70%,#f8b500);color:#ea36c7;
      border:none;padding:12px 20px;border-radius:20px;font-size:1.08rem;
      font-family: "Pacifico",cursive; font-weight:600;box-shadow:0 2px 12px #fbc2eb55;cursor:pointer;
      transition:transform .13s;
    }
    .surprise-btn:hover{transform:scale(1.08);}
    /* Memory Wall carousel */
    .memory-wall {margin:38px auto;max-width:620px;background:#fff8ef;padding:27px;border-radius:24px;}
    .memory-polaroid {display:inline-block;padding:0;margin:7px;border-radius:18px;box-shadow: 0 2px 22px #fbc2eb44; transition:transform .21s;}
    .memory-polaroid:hover {transform:scale(1.08);}
    .memory-polaroid img {width:170px;height:170px;object-fit:cover;border-radius:15px;}
    .memory-message {margin-top:12px;font-size:1rem;font-family:"Poppins",cursive;color:#ea36c7;}
    /* Final wishes banner */
    .final-banner {
      font-family:"Pacifico",cursive;font-size:2rem;font-weight:700;
      background:linear-gradient(90deg,#ea36c7,#ffe5ad,#ff9a9e);
      color:#fff;padding:19px 0;
      margin:40px 0;border-radius:18px;box-shadow:0 2px 17px #ea36c777;
      letter-spacing:.06em;
      text-align:center;
      text-shadow: 0 3px 16px #a6c1ee77;
    }
    /* Lucky Wheel */
    .wheel-container {margin:35px auto;}
    .wheel {width:160px;height:160px;border-radius:50%;background:#ffeafa;border:6px solid #ff9a9e;position:relative;box-shadow:0 1px 14px #a6c1ee22;margin:0 auto;}
    .wheel .arrow {position:absolute;top:-16px;left:60px;font-size:2.6rem;color:#ff1781;}
    .wheel .spin-btn {position:absolute;top:120px;left:37px;padding:10px 18px;border-radius:12px;border:none;
      background:#fff;color:#ea36c7;font-family:"Pacifico",cursive;font-weight:bold;cursor:pointer;transition:background .12s;}
    .wheel .spin-btn:hover{background:#ffd6e0;}
    .wheel .result {position:absolute;width:100%;top:70px;left:0;text-align:center;font-size:1.14rem;color:#ea36c7;}
    /* Party Meter */
    .party-meter {margin:30px auto;font-size:1.25rem;font-family:"Pacifico",cursive;color:#fff;background:#ff9a9e;
      padding:11px 33px;border-radius:12px;max-width:300px;box-shadow:0 2px 14px #ffd6e055;}
    .party-bar {width:190px;height:17px;background:#ffe5ad;border-radius:12px;overflow:hidden;margin:7px auto 0 auto;}
    .party-fill {height:17px;background:#ea36c7;border-radius:12px;transition:width .33s;}
    /* Playlist */
    .playlist-zone {margin:39px auto;max-width:340px;background:#fff9ea;border-radius:17px;
      box-shadow:0 2px 11px #f8b50022;padding:22px;}
    .playlist-zone iframe {border-radius:14px;}
    .playlist-zone .note {margin-top:9px;color:#ea36c7;font-family:"Pacifico",cursive;}
    /* Awards */
    .awards-bar {margin:41px auto;display:flex;gap:25px;justify-content:center;flex-wrap:wrap;}
    .award-card {
      background:#fffdea;border-radius:13px;padding:18px;box-shadow:0 2px 8px #ff9a9e11;
      font-size:1.08rem;font-family:'Pacifico',cursive;color:#ea36c7;text-align:center;
      min-width:132px;transition:transform .18s;cursor:pointer;
    }
    .award-card:hover {transform:scale(1.07);background:#ffe5ad;}
    /* Grand Finale */
    .firework-finale {
      margin:45px auto;font-family:'Pacifico',cursive;font-size:2.2rem;color:#ea36c7;
      text-align:center;text-shadow:0 2px 18px #ffd6e0bb;
      animation: finaleAnim .97s infinite;
    }
    @keyframes finaleAnim {
      0%,100%{ color:#ea36c7;}
      50%{ color:#ffd6e0;}
    }
  </style>
</head>
<body>
  <!-- Grand Entrance -->
  <div class="entrance" id="entranceScreen">
    <h1>🎀 Welcome to Jas Birthday Festival! 🎀</h1>
    <button onclick="showMainSite()">Enter The Fest!</button>
    <div class="floating-emoji" style="left:10vw;animation-delay:0s">🎈</div>
    <div class="floating-emoji" style="left:42vw;animation-delay:.9s">🎉</div>
    <div class="floating-emoji" style="left:70vw;animation-delay:2.1s">🌟</div>
    <div class="floating-emoji" style="left:25vw;animation-delay:1.5s">💖</div>
    <div class="floating-emoji" style="left:80vw;animation-delay:.3s">🥳</div>
  </div>
  <!-- Main Site -->
  <div id="mainSite" style="display:none;">
    <!-- Confetti, Balloons, Sparkles will be spawned via JS -->
    <div class="final-banner">Magical Moments, Memories & Surprises Await ~ Scroll Down! 🎈🌟💝</div>
    <!-- Party Meter -->
    <div class="party-meter">Party Meter: <span id="partyMeterVal">0%</span>
      <div class="party-bar"><div class="party-fill" id="partyFill" style="width:0%"></div></div>
    </div>
    <!-- Wishes Tunnel -->
    <div class="wishes-tunnel" id="wishesTunnel"></div>
    <!-- Surprise Bar -->
    <div class="surprise-bar">
      <button class="surprise-btn" onclick="emojiRain()">Emoji Rain</button>
      <button class="surprise-btn" onclick="triggerFireworks()">Fireworks</button>
      <button class="surprise-btn" onclick="showPoem()">Poem</button>
      <button class="surprise-btn" onclick="showAwards()">Jas Awards</button>
      <button class="surprise-btn" onclick="showMemoryWall()">Memory Wall</button>
      <button class="surprise-btn" onclick="showWheel()">Lucky Wheel!</button>
    </div>
    <!-- Surprise Result Area -->
    <div id="surpriseResult"></div>
    <!-- Playlist Zone -->
    <div class="playlist-zone">
      <strong>Birthday Playlist For Jas 🎵</strong>
      <iframe src="https://open.spotify.com/embed/playlist/37i9dQZF1DX3rxVfibe1L0?utm_source=generator" width="95%" height="85" frameborder="0" allow="autoplay; clipboard-write; encrypted-media; picture-in-picture" loading="lazy"></iframe>
      <div class="note" id="playlistNote">Best music, best day!</div>
    </div>
    <!-- Grand Finale -->
    <div class="firework-finale" id="grandFinale"></div>
  </div>
  <script>
    // ENTRANCE transition
    function showMainSite() {
      document.getElementById('entranceScreen').style.display='none';
      document.body.style.background = 'linear-gradient(135deg,#ffe5ad,#fdffbc 50%,#ffd6e0 100%)';
      document.getElementById('mainSite').style.display='';
      confettiExplosion(); // First confetti
      updateMeter(10);
      showWishesTunnel();
      setTimeout(grandFinale,18000);
    }
    // Confetti Animation
    function confettiExplosion() {
      for(let i=0;i<56;i++){
        let c = document.createElement('div');
        c.className = 'floating-emoji';
        c.innerText = ['🎈','🎊','🎉','💖','✨','🥳'][i%6];
        c.style.left = Math.random()*96+'vw';
        c.style.top = Math.random()*7+'vh';
        c.style.animationDelay = (Math.random()*2)+'s';
        document.body.appendChild(c);
        setTimeout(()=>c.remove(),4700+Math.random()*700);
      }
      updateMeter(15);
    }
    // Party Meter
    let partyMeter=0;
    function updateMeter(boost) {
      partyMeter = Math.min(100, partyMeter+boost);
      document.getElementById('partyMeterVal').innerText = partyMeter+"%";
      document.getElementById('partyFill').style.width=partyMeter+"%";
    }
    // Wishes Tunnel Animation
    const wishes=[
      "You bring magic wherever you go, Jas! Happy Birthday! ✨",
      "You make normal days super special—Queen Energy! 👑",
      "None have a heart or laugh like you. Stay awesome. 💗",
      "Your friendship is my endless party. Cheers to you! 🎉",
      "Every moment with you is a favorite memory. 💝",
      "You’re gentle, you’re bold, you’re one-of-a-kind. 🌈",
      "You turn dreams into real life. Shine on, superstar! 🌟",
      "The world is lucky to have you. Happiest Birthday!"
    ];
    function showWishesTunnel() {
      let tunnel=document.getElementById("wishesTunnel"); tunnel.innerHTML='';
      wishes.forEach((wish,i)=>{
        let card=document.createElement("div");
        card.className="wish-card";
        card.style.setProperty('--delay',`${i*0.29+0.7}s`);
        card.innerHTML=wish;
        tunnel.appendChild(card);
        if((i+1)%3===0 && i!==wishes.length-1){
          let sc=document.createElement("div");
          sc.className="wish-card secret";
          sc.innerHTML="Secret: Scroll to unlock a bonus wish!<br>“Jas, you’re simply legendary.”";
          tunnel.appendChild(sc);
        }
      });
      updateMeter(10);
    }
    // Emoji Rain
    function emojiRain() {
      for(let i=0;i<44;i++){
        let span = document.createElement("div");
        span.className="floating-emoji";
        span.innerText = ["💖","✨","🎂","🎉","🥳","❤️","🌸","🌟"][i%8];
        span.style.left = Math.random()*97+"vw";
        span.style.top = Math.random()*5+'vh';
        span.style.animationDelay = (Math.random()*1.8)+'s';
        document.body.appendChild(span);
        setTimeout(()=>span.remove(),4000+Math.random()*400);
      }
      updateMeter(8);
    }

    // Fireworks
    function triggerFireworks() {
      let finale = document.getElementById("grandFinale");
      finale.innerText = '';
      let txt = "🎆 JAS 🎆"; let idx=0;
      let showInt = setInterval(()=>{
        finale.innerText = txt.slice(0,++idx);
        if(idx>txt.length){clearInterval(showInt);}
      },360);updateMeter(20);
    }

    // Poem
    function showPoem() {
      let box = document.getElementById("surpriseResult");
      box.innerHTML = `<div class="poem-popup">
        Roses are red, stars shine blue,<br>
        Jas, the whole world smiles for you.<br>
        Memories, wishes, and endless delight,<br>
        Happy Birthday Queen—shine super bright! 🌟</div>`;
      updateMeter(7);
    }

    // Jas Awards
    const awards = [
      {emoji:"🏆",title:"Best Laugh Award",desc:"Making the world a happier place every day!"},
      {emoji:"🥇",title:"Kindness Queen",desc:"Heart of pure gold."},
      {emoji:"🎶",title:"Playlist Goddess",desc:"Your music brings a vibe like no other."},
      {emoji:"🌼",title:"Always There Award",desc:"Supportive, loyal, and simply the best friend."},
      {emoji:"✨",title:"Magic Maker",desc:"Your energy creates fun every time!"}
    ];
    function showAwards(){
      let box = document.getElementById("surpriseResult"); box.innerHTML='';
      let awardsBar = document.createElement('div'); awardsBar.className="awards-bar";
      awards.forEach(a=>{
        let card=document.createElement('div');card.className="award-card";
        card.innerHTML=`${a.emoji}<br>${a.title}<br><span style="font-size:0.93rem">${a.desc}</span>`;
        awardsBar.appendChild(card);
      });
      box.appendChild(awardsBar);
      updateMeter(7);
    }

    // Memory Wall (carousel, click reveals message)
    function showMemoryWall() {
      let box = document.getElementById("surpriseResult"); box.innerHTML="";
      let wall = document.createElement("div"); wall.className="memory-wall";
      const memories = [
        {img:"https://images.unsplash.com/photo-1517841905240-472988babdf9?auto=format&fit=facearea&w=400&h=400",msg:"Midnight Rooftop Laughs! 🤭"},
        {img:"https://images.unsplash.com/photo-1465101162946-4377e57745c3?auto=format&fit=facearea&w=400&h=400",msg:"That wild music jam—best vibes! 🎵"},
        {img:"https://i.imgur.com/v70nF2m.jpg",msg:"Just being you. Unforgettable."}
      ];
      memories.forEach(({img,msg})=>{
        let pol = document.createElement("div"); pol.className="memory-polaroid";
        pol.innerHTML=`<img src="${img}"/><div class="memory-message"><span class="more-btn" style="cursor:pointer; color:#6d51bb;" onclick="alert('${msg}')">Reveal Story</span></div>`;
        wall.appendChild(pol);
      });
      box.appendChild(wall);
      updateMeter(8);
    }
    // Lucky Wheel
    function showWheel(){
      let box=document.getElementById("surpriseResult"); box.innerHTML="";
      let wheel=document.createElement("div"); wheel.className="wheel";
      wheel.innerHTML='<div class="arrow">▼</div><button class="spin-btn" onclick="spinWheel(this)">Spin!</button><div class="result" id="wheelRes"></div>';
      box.appendChild(wheel);
      updateMeter(5);
    }
    function spinWheel(btn){
      btn.disabled=true; btn.innerText='Spinning...';
      let wishes = ["Super Big Hug! 🤗","Surprise DM incoming! 📱","Epic photo slide coming! 📸","Your favorite snack (in spirit)! 🍫","More confetti on the way! 🎊","A million more happy days! 🌈"];
      setTimeout(()=>{
        let res = wishes[Math.floor(Math.random()*wishes.length)];
        document.getElementById('wheelRes').innerText = res;
        btn.disabled=false;btn.innerText="Spin Again!";
        updateMeter(4);
      },1200);
    }
    // Grand Finale animation
    function grandFinale() {
      let finale=document.getElementById("grandFinale");
      finale.innerText="💖 Happy Birthday Jas! 💖";
      confettiExplosion();
      updateMeter(100);
      setTimeout(()=>{finale.innerText="";},8000);
    }
    // Music note in playlist section
    document.querySelector('.playlist-zone').onmouseover = function(){
      document.getElementById("playlistNote").innerText = "Music just for you, Jas! 🎶";
    }
    document.querySelector('.playlist-zone').onmouseout = function(){
      document.getElementById("playlistNote").innerText = "Best music, best day!";
    }
  </script>
</body>
</html>
