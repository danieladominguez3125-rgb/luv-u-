<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Para ti ❤️</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap');

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #ffe6eb 0%, #ffb3c6 100%);
      color: #4a1c28;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      overflow-x: hidden;
    }

    .card {
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(10px);
      max-width: 480px;
      width: 100%;
      border-radius: 25px;
      padding: 35px 25px;
      text-align: center;
      box-shadow: 0 15px 35px rgba(214, 51, 108, 0.2);
      position: relative;
      z-index: 10;
    }

    h1 {
      font-family: 'Dancing Script', cursive;
      font-size: 2.8rem;
      color: #d6336c;
      margin-bottom: 10px;
    }

    .subtitle {
      font-size: 0.95rem;
      color: #7a3e4d;
      margin-bottom: 25px;
    }

    .photo-frame {
      width: 220px;
      height: 220px;
      margin: 0 auto 25px;
      border-radius: 50%;
      padding: 6px;
      background: linear-gradient(45deg, #ff4d6d, #ff8fa3);
      box-shadow: 0 8px 20px rgba(255, 77, 109, 0.3);
    }

    .photo-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 50%;
      display: block;
    }

    .counter-box {
      background: #fff0f3;
      border-radius: 18px;
      padding: 20px 15px;
      margin-bottom: 25px;
      border: 1px solid #ffccd5;
    }

    .counter-title {
      font-size: 0.9rem;
      font-weight: 600;
      color: #c9184a;
      margin-bottom: 12px;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .timer {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }

    .time-unit {
      background: #ffffff;
      padding: 10px 5px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.04);
    }

    .time-unit span {
      display: block;
      font-size: 1.4rem;
      font-weight: 600;
      color: #d6336c;
    }

    .time-unit small {
      font-size: 0.7rem;
      color: #805b65;
    }

    .message {
      font-size: 0.95rem;
      line-height: 1.7;
      color: #592533;
      margin-bottom: 25px;
      text-align: center;
    }

    .btn-song {
      display: inline-block;
      background: linear-gradient(45deg, #ff4d6d, #d6336c);
      color: white;
      text-decoration: none;
      padding: 12px 26px;
      border-radius: 50px;
      font-weight: 600;
      font-size: 0.95rem;
      box-shadow: 0 6px 15px rgba(214, 51, 108, 0.35);
      transition: transform 0.2s ease;
    }

    .btn-song:hover {
      transform: scale(1.05);
    }

    .heart {
      position: fixed;
      bottom: -20px;
      color: #ff4d6d;
      font-size: 20px;
      animation: floatUp 6s linear infinite;
      opacity: 0.7;
      z-index: 1;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity: 0.8; }
      100% { transform: translateY(-110vh) scale(1.4); opacity: 0; }
    }
  </style>
</head>
<body>

  <div class="card">
    <!-- 1. CAMBIA EL TÍTULO AQUÍ -->
    <h1>Para el amor de mi vida</h1>
    <p class="subtitle">Un pequeño rincón hecho solo para ti ✨</p>

    <!-- 2. CAMBIA EL NOMBRE DE TU FOTO AQUÍ (ej. foto1.jpg) -->
    <div class="photo-frame">
      <img src="imagen.png" alt="Nosotros" onerror="this.src='https://images.unsplash.com/photo-1518199266791-5375a83190b7?w=500'">
    </div>

    <div class="counter-box">
      <div class="counter-title">Tiempo juntos ❤️</div>
      <div class="timer">
        <div class="time-unit"><span id="days">0</span><small>Días</small></div>
        <div class="time-unit"><span id="hours">0</span><small>Horas</small></div>
        <div class="time-unit"><span id="minutes">0</span><small>Min</small></div>
        <div class="time-unit"><span id="seconds">0</span><small>Seg</small></div>
      </div>
    </div>

    <!-- 3. ESCRIBE TU DEDICATORIA AQUÍ -->
    <p class="message">
      Desde el día en que llegaste a mi vida, todo tiene más color y sentido. 
      Gracias por cada risa, por tu paciencia y por hacerme tan feliz. 
      Quería hacerte este detalle para recordarte lo mucho que te amo y que 
      cada segundo a tu lado vale oro.
    </p>

    <!-- 4. PEGA EL LINK DE SU CANCIÓN EN YOUTUBE O SPOTIFY -->
    <a href="https://open.spotify.com/intl-es/track/0x7VKOWpEJflK0gvy3hTmk?si=2c31c3bc25474226" target="_blank" class="btn-song">🎵 Escucha nuestra canción</a>
  </div>

  <script>
    // 5. CAMBIA LA FECHA EN QUE EMPEZARON (Formato: AÑO-MES-DÍA)
    const startDate = new Date("2024-09-11T00:00:00");

    function updateCounter() {
      const now = new Date();
      const diff = now - startDate;

      const days = Math.floor(diff / (1000 * 60 * 60 * 24));
      const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
      const minutes = Math.floor((diff / 1000 / 60) % 60);
      const seconds = Math.floor((diff / 1000) % 60);

      document.getElementById("days").textContent = days;
      document.getElementById("hours").textContent = hours;
      document.getElementById("minutes").textContent = minutes;
      document.getElementById("seconds").textContent = seconds;
    }

    setInterval(updateCounter, 1000);
    updateCounter();

    // Corazones flotantes
    function createHeart() {
      const heart = document.createElement("div");
      heart.classList.add("heart");
      heart.innerHTML = "❤️";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.animationDuration = (Math.random() * 3 + 4) + "s";
      heart.style.fontSize = (Math.random() * 15 + 12) + "px";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 7000);
    }
    setInterval(createHeart, 600);
  </script>

</body>
</html>
