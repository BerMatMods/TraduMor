
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=1, minimum-scale=1, maximum-scale=5" />
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <title>Script HTML para ti</title>
  <meta name="description" content="HTML Feeldream Repl Co">

  <!-- Fuentes -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Itim&family=Caveat&display=swap" rel="stylesheet">

  <!-- Librerías -->
  <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11.0.19/dist/sweetalert2.all.min.js"></script>
  <script src="https://unpkg.com/typeit@8.7.0/dist/index.umd.js"></script>

  <style>
    /* Fondo de galaxia */
    #galaxyCanvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: -2;
      background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
    }

    #particles {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: -1;
      pointer-events: none;
    }

    body {
      margin: 0;
      padding: 20px 25px;
      font-family: 'Itim', cursive;
      color: #fff;
      overflow: hidden;
      -webkit-user-select: none;
      -ms-user-select: none;
      user-select: none;
      background: transparent;
    }

    a { text-decoration: none; color: inherit; }

    ::-webkit-scrollbar { display: none; }

    #bodyblur {
      opacity: 0;
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.3);
      transition: all 1s ease;
      z-index: 10;
    }

    #wallpaper {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transform: scale(1);
      transition: all 1.7s ease;
    }

    #Content {
      position: relative;
      opacity: 0;
      margin-top: 50px;
      width: 100%;
      height: 180px;
      transition: all 0.7s ease;
      z-index: 20;
    }

    #Content > * {
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      margin-top: 1px;
    }

    #ftAwal img {
      width: 130px;
      height: 130px;
      margin-bottom: 30px;
      border-radius: 15px;
    }

    .lovein {
      background: #fff;
      border: 2px solid #ff2b4f;
      border-radius: 50%;
      width: 40px;
      height: 40px;
      padding: 10px;
      font-size: 30px;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.3s ease;
      cursor: pointer;
    }

    .lovein:hover {
      transform: scale(1.1);
    }

    .lovein svg {
      stroke: #ff0000;
      stroke-width: 1.3;
      fill: none;
      width: 35px;
      height: 35px;
    }

    #ket {
      font-size: 16px;
      font-weight: 400;
      opacity: 0.8;
      margin-top: 20px;
      color: #fff;
    }

    #pergeseran {
      margin-top: 40px;
      opacity: 0;
      transform: scale(0);
      transition: all 1s ease;
      display: flex;
      max-width: 500px;
      padding: 0 20px;
      overflow-x: auto;
      scroll-behavior: smooth;
      scroll-snap-type: x mandatory;
      -webkit-overflow-scrolling: touch;
    }

    #pergeseran p {
      background: rgba(0, 0, 0, 0.4);
      border: 2px solid #ff2b4f;
      border-radius: 30px;
      padding: 10px 15px 25px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      flex: 0 0 90%;
      height: 150px;
      margin: 0 15px 0 0;
      scroll-snap-align: start;
      color: white;
    }

    #pergeseran img {
      width: 70px;
      height: 70px;
      border-radius: 50%;
      margin-bottom: 15px;
      border: 2px solid #ff2b4f;
    }

    .dots {
      position: relative;
      bottom: -150px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      justify-content: center;
      align-items: center;
      width: 100%;
      z-index: 20;
      opacity: 0;
      transition: all 0.8s ease;
    }

    .dot {
      height: 8px;
      width: 8px;
      border-radius: 50%;
      margin: 0 5px;
      background-color: #aaa;
      cursor: pointer;
      opacity: 0.7;
    }

    .dot.active {
      background-color: #ff2b4f;
      opacity: 1;
    }

    #keterangan {
      position: relative;
      bottom: -100px;
      font-size: 15px;
      opacity: 0;
      transition: all 0.7s ease;
      color: #fff;
    }

    blockquote {
      position: absolute;
      opacity: 0;
      visibility: hidden;
      transform: scale(0.1);
      transition: all 0.7s ease;
      width: 90%;
      max-width: 400px;
      text-align: center;
      line-height: 1.5em;
      margin: 0 auto;
      color: white;
    }

    #teksnim {
      font-family: 'Caveat', cursive;
      font-size: 22px;
      font-weight: 700;
      margin: 20px auto;
    }

    #kalimat {
      font-size: 18px;
      line-height: 1.6em;
    }

    #kalimat .ft {
      font-family: 'Caveat', cursive;
      font-weight: 700;
      font-size: 20px;
    }

    #gift {
      position: fixed;
      top: 25%;
      left: 50%;
      transform: translate(-50%, -30%) scale(0);
      width: 120px;
      height: 100px;
      z-index: 1000;
      opacity: 1;
    }

    #teksgift {
      position: fixed;
      top: 45%;
      left: 50%;
      transform: translate(-50%, -55%) scale(0);
      color: white;
      font-family: 'Caveat', cursive;
      font-size: 18px;
      font-weight: 700;
      z-index: 1001;
    }

    .animate {
      animation: appear 0.5s ease-out forwards, shake-rotate 0.6s infinite alternate ease-in-out 0.4s, drop 1s ease-in-out forwards 1.5s;
    }

    .textanimate {
      animation: textappear 0.5s ease-out forwards, drop 1s ease-in-out forwards 1.5s;
    }

    @keyframes appear {
      from { transform: translate(-50%, -30%) scale(0); }
      to { transform: translate(-50%, -30%) scale(1.5); }
    }

    @keyframes textappear {
      from { transform: translate(-50%, -55%) scale(0); }
      to { transform: translate(-50%, -55%) scale(1.2); }
    }

    @keyframes shake-rotate {
      0% { transform: translate(-50%, -30%) scale(1.5) rotate(0deg); }
      50% { transform: translate(-50%, -30%) scale(1.5) rotate(-5deg); }
      100% { transform: translate(-50%, -30%) scale(1.5) rotate(5deg); }
    }

    @keyframes drop {
      to { transform: translate(-50%, calc(100vh - 30%)); }
    }

    .heart-container {
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .heart-btn {
      width: 100%;
      height: 100%;
      border: none;
      background: transparent;
      display: grid;
      place-items: center;
    }

    .heart svg {
      width: 100%;
      height: 100%;
      overflow: visible;
    }

    .core {
      fill: url(#g);
      filter: drop-shadow(0 0 20px rgba(255, 43, 79, 0.6));
    }

    .shine {
      fill: rgba(255, 255, 255, 0.35);
      mix-blend-mode: screen;
    }

    .vheart {
      position: fixed;
      width: 22px;
      height: 22px;
      opacity: 0.8;
      animation: float 7s ease-in-out forwards;
      z-index: 999;
    }

    @keyframes float {
      0% { transform: translateY(100vh); opacity: 0.65; }
      100% { transform: translateY(-100vh); opacity: 0; }
    }

    .vheart svg {
      width: 100%;
      height: 100%;
      fill: none;
      stroke: #ff2b4f;
    }

    /* Créditos */
    #creditos {
      position: fixed;
      bottom: 15px;
      left: 50%;
      transform: translateX(-50%);
      font-family: 'Pacifico', cursive;
      font-size: 22px;
      color: #ff2b4f;
      text-shadow:
        0 0 8px rgba(255, 43, 79, 0.8),
        0 0 16px rgba(255, 43, 79, 0.6),
        0 0 24px rgba(255, 43, 79, 0.4);
      z-index: 9999;
      text-align: center;
      width: 100%;
      pointer-events: none;
    }

    /* SweetAlert personalizado */
    .swal2-modal {
      background: rgba(10, 5, 30, 0.85) !important;
      backdrop-filter: blur(8px);
      border: 2px solid #ff2b4f;
      border-radius: 20px;
      color: white !important;
    }

    .swal2-title {
      color: white !important;
    }

    .swal2-confirm, .swal2-cancel {
      background: #ff2b4f !important;
      border: 2px solid white !important;
      color: white !important;
    }
  </style>
</head>
<body>

  <!-- Fondo de galaxia -->
  <canvas id="galaxyCanvas"></canvas>
  <div id="particles"></div>

  <!-- Audio (opcional) -->
  <!-- <audio id="linkmp3" src="https://feeldreams.github.io/audio/foreveryoung.mp3" preload="auto"></audio> -->

  <div id="bodyblur">
    <img src="https://htmlku.com/0/wp2.jpg" id="wallpaper" alt="Fondo">
  </div>

  <div id="Content">
    <div id="ftAwal">
      <img src="https://feeldreams.github.io/pandaputih.gif" id="ftoAwal">
    </div>
    <div id="loveIn">
      <div class="lovein" id="heartButton">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
          <g transform="translate(2.550170, 3.550158)">
            <path d="M0.371729633,8.89614246 C-0.701270367,5.54614246 0.553729633,1.38114246 4.07072963,0.249142462 C5.92072963,-0.347857538 8.20372963,0.150142462 9.50072963,1.93914246 C10.7237296,0.0841424625 13.0727296,-0.343857538 14.9207296,0.249142462 C18.4367296,1.38114246 19.6987296,5.54614246 18.6267296,8.89614246 C16.9567296,14.2061425 11.1297296,16.9721425 9.50072963,16.9721425 C7.87272963,16.9721425 2.09772963,14.2681425 0.371729633,8.89614246 Z"/>
            <path d="M13.23843,4.013842 C14.44543,4.137842 15.20043,5.094842 15.15543,6.435842"/>
          </g>
        </svg>
      </div>
    </div>
    <p id="ket">¡Toca mi corazón!</p>

    <div id="pergeseran">
      <p><b><img src="https://htmlku.com/0/panda/pusn3.gif"><br><span>¡Hola <span id="namaKamu">Tú</span> 🫣</span></b></p>
      <p><b><img src="https://htmlku.com/0/panda/bunga2.gif"><br><span>Tengo...</span></b></p>
      <p><b><img src="https://htmlku.com/0/panda/panah.gif"><br><span>Un mensaje 💌</span></b></p>
      <p><b><img src="https://feeldreams.github.io/cilukba.gif"><br><span>Un pequeño detalle 🫶</span></b></p>
      <p><b><img src="https://feeldreams.github.io/pandamuter.gif"><br><span>¡Para ti! 🫵🌺</span></b></p>
    </div>

    <div class="dots" id="dots-container"></div>
    <p id="keterangan">¡Haz clic para deslizar! 👉</p>

    <div id="gift" class="heart-container">
      <button class="heart-btn">
        <span class="heart">
          <svg viewBox="0 0 200 180" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <radialGradient id="g" cx="50%" cy="40%" r="70%">
                <stop offset="0%" stop-color="#ff5f7a"/>
                <stop offset="40%" stop-color="#ff2b4f"/>
                <stop offset="100%" stop-color="#c91534"/>
              </radialGradient>
            </defs>
            <path class="core" d="M100,162.2C17.7,99.5,6,77.5,6,52.3C6,27.1,27.1,6,52.3,6c15.4,0,30.8,7.7,40,20.6l7.7,9.6l7.7-9.6 c9.2-12.9,24.6-20.6,40-20.6c25.2,0,46.3,21.1,46.3,46.3c0,25.2-11.7,47.2-94,109.9L100,162.2L100,162.2z"/>
            <path class="shine" d="M73 47c-12 0-23 6-29 16-2 3-1 7 2 9 3 2 7 1 9-2 4-7 12-11 20-11 4 0 7-3 7-7s-3-5-9-5Z"/>
          </svg>
        </span>
      </button>
    </div>
    <p id="teksgift">¡Léelo! 🫶</p>

    <blockquote id="bq">
      <p id="teksnim">¡Te quiero más! 🌺💘</p>
      <p id="kalimat">
        Gracias por estar aquí, y<br>
        tú eres lo mejor. Espero que<br>
        siempre seas feliz, y yo siempre<br>
        estaré para ti 💫<br><br>
        <span class="ft">¡Tengo mucha suerte de tenerte! 🫰💐</span>
      </p>
    </blockquote>
  </div>

  <!-- Créditos -->
  <div id="creditos">By AnthZz Berrocal BerMatMods</div>

  <script>
    // === FONDO DE GALAXIA ===
    const canvas = document.getElementById('galaxyCanvas');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    const stars = [];
    const numStars = 200;

    for (let i = 0; i < numStars; i++) {
      stars.push({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        radius: Math.random() * 1.5,
        alpha: Math.random(),
        speed: Math.random() * 0.02 + 0.005
      });
    }

    function drawGalaxy() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Nebulosa suave
      const gradient = ctx.createRadialGradient(
        canvas.width / 2, canvas.height / 2, 0,
        canvas.width / 2, canvas.height / 2, Math.max(canvas.width, canvas.height) / 2
      );
      gradient.addColorStop(0, 'rgba(100, 50, 180, 0.1)');
      gradient.addColorStop(1, 'rgba(10, 5, 30, 0)');
      ctx.fillStyle = gradient;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      // Estrellas parpadeantes
      stars.forEach(star => {
        star.alpha += star.speed;
        const opacity = 0.3 + Math.abs(Math.sin(star.alpha)) * 0.7;
        ctx.beginPath();
        ctx.arc(star.x, star.y, star.radius, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 255, 255, ${opacity})`;
        ctx.fill();
      });

      requestAnimationFrame(drawGalaxy);
    }

    drawGalaxy();

    window.addEventListener('resize', () => {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    });

    // === PARTÍCULAS (luciérnagas) ===
    const particlesContainer = document.getElementById('particles');
    const particleCount = 30;

    for (let i = 0; i < particleCount; i++) {
      const particle = document.createElement('div');
      particle.style.position = 'absolute';
      particle.style.width = Math.random() * 6 + 2 + 'px';
      particle.style.height = particle.style.width;
      particle.style.background = 'rgba(255, 255, 255, 0.7)';
      particle.style.borderRadius = '50%';
      particle.style.left = Math.random() * 100 + 'vw';
      particle.style.top = Math.random() * 100 + 'vh';
      particle.style.boxShadow = '0 0 10px 2px rgba(255, 215, 0, 0.8)';
      particle.style.animation = `float ${Math.random() * 10 + 10}s infinite ease-in-out`;
      particle.style.opacity = Math.random() * 0.6 + 0.2;
      particlesContainer.appendChild(particle);

      // Animación CSS dinámica
      const style = document.createElement('style');
      style.innerHTML = `
        @keyframes float {
          0%, 100% { transform: translateY(0) translateX(0); }
          25% { transform: translateY(-20px) translateX(10px); }
          50% { transform: translateY(-40px) translateX(-10px); }
          75% { transform: translateY(-20px) translateX(5px); }
        }
      `;
      document.head.appendChild(style);
    }

    // === LÓGICA PRINCIPAL ===
    let fungsiAwal = 0;
    let thisgeser = 1;
    let aktigeser = 0;
    let poinjwb = 1;
    let ftganti = 0;

    const Content = document.getElementById('Content');
    const loveIn = document.getElementById('loveIn');
    const ftAwal = document.getElementById('ftAwal');
    const ket = document.getElementById('ket');
    const pergeseran = document.getElementById('pergeseran');
    const keterangan = document.getElementById('keterangan');
    const dotsContainer = document.getElementById('dots-container');
    const bq = document.getElementById('bq');
    const teksnim = document.getElementById('teksnim');
    const kalimat = document.getElementById('kalimat');
    const gift = document.getElementById('gift');
    const teksgift = document.getElementById('teksgift');
    const fotostiker = document.querySelector('.kumpulanstiker img:first-child');
    const namaKamu = document.getElementById('namaKamu');

    // Inicial
    Content.style.opacity = "1";
    Content.style.marginTop = "14vh";

    // Dots
    const totalSlide = pergeseran.children.length;
    for (let i = 0; i < totalSlide; i++) {
      const dot = document.createElement('div');
      dot.className = 'dot';
      if (i === 0) dot.classList.add('active');
      dotsContainer.appendChild(dot);
    }

    function moveToNextDot() {
      const active = document.querySelector('.dot.active');
      if (!active) return;
      active.classList.remove('active');
      const next = active.nextElementSibling || dotsContainer.firstElementChild;
      next.classList.add('active');
    }

    // Corazón principal
    document.getElementById('heartButton').onclick = function() {
      if (fungsiAwal === 0) {
        loveIn.style.opacity = "0";
        ftAwal.style.opacity = "0";
        ket.style.opacity = "0";
        fungsiAwal = 1;
        setTimeout(() => {
          ftAwal.style.display = "none";
          loveIn.style.display = "none";
          ket.style.display = "none";
          Content.style.marginTop = "9vh";
          pgmuncul();
        }, 300);
      }
    };

    function pgmuncul() {
      pergeseran.style.opacity = "1";
      pergeseran.style.transform = "scale(1)";
      keterangan.style.opacity = "1";
      dotsContainer.style.opacity = "1";
      aktigeser = 1;
    }

    document.addEventListener('click', function() {
      if (aktigeser === 1) {
        if (thisgeser < totalSlide) {
          pergeseran.scrollBy({ left: 300, behavior: 'smooth' });
          thisgeser++;
          moveToNextDot();
          if (thisgeser === totalSlide) {
            setTimeout(aksiakhir, 800);
          }
        }
      }
    });

    function aksiakhir() {
      pergeseran.style.display = "none";
      keterangan.style.opacity = "0";
      dotsContainer.style.opacity = "0";
      setTimeout(() => {
        gift.classList.add("animate");
        teksgift.classList.add("textanimate");
        setTimeout(bqmuncul, 2000);
      }, 600);
    }

    function bqmuncul() {
      document.getElementById('bodyblur').style.opacity = "0.4";
      bq.style.opacity = "1";
      bq.style.visibility = "visible";
      bq.style.transform = "scale(1)";
      bq.style.position = "relative";
      kalimat.innerHTML = "";
      new TypeIt("#kalimat", {
        strings: [`Gracias por estar aquí, y<br>tú eres lo mejor. Espero que<br>siempre seas feliz, y yo siempre<br>estaré para ti 💫<br><br><span class="ft">¡Tengo mucha suerte de tenerte! 🫰💐</span>`],
        speed: 30,
        waitUntilVisible: true,
        afterComplete: () => {
          setInterval(berjatuhan, 300);
          teksnim.style.opacity = "1";
          teksnim.style.transform = "scale(1)";
        }
      }).go();
    }

    function berjatuhan() {
      const heart = document.createElement('div');
      heart.className = 'vheart';
      heart.innerHTML = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><g transform="translate(2.550170, 3.550158)"><path d="M0.371729633,8.89614246 C-0.701270367,5.54614246 0.553729633,1.38114246 4.07072963,0.249142462 C5.92072963,-0.347857538 8.20372963,0.150142462 9.50072963,1.93914246 C10.7237296,0.0841424625 13.0727296,-0.343857538 14.9207296,0.249142462 C18.4367296,1.38114246 19.6987296,5.54614246 18.6267296,8.89614246 C16.9567296,14.2061425 11.1297296,16.9721425 9.50072963,16.9721425 C7.87272963,16.9721425 2.09772963,14.2681425 0.371729633,8.89614246 Z"/><path d="M13.23843,4.013842 C14.44543,4.137842 15.20043,5.094842 15.15543,6.435842"/></g></svg>`;
      heart.style.left = Math.random() * 100 + 'vw';
      heart.addEventListener('animationend', () => heart.remove());
      document.body.appendChild(heart);
    }
  </script>
</body>
</html>
