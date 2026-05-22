<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Belajar Membuat Game</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background: linear-gradient(to bottom, #1e90ff, #ffffff);
      height:100vh;
      overflow:hidden;
      display:flex;
      justify-content:center;
      align-items:center;
    }

    .container{
      width:90%;
      max-width:600px;
      background:white;
      padding:40px;
      border-radius:25px;
      text-align:center;
      box-shadow:0 10px 30px rgba(0,0,0,0.2);
      position:relative;
    }

    h1{
      color:#0077ff;
      margin-bottom:15px;
      font-size:35px;
    }

    p{
      color:#444;
      margin-bottom:25px;
      font-size:18px;
    }

    .sticker{
      font-size:80px;
      margin-bottom:20px;
      animation: float 2s infinite ease-in-out;
    }

    @keyframes float{
      0%{transform:translateY(0);}
      50%{transform:translateY(-10px);}
      100%{transform:translateY(0);}
    }

    .buttons{
      position:relative;
      height:150px;
    }

    button{
      padding:15px 30px;
      border:none;
      border-radius:15px;
      font-size:18px;
      cursor:pointer;
      transition:0.3s;
    }

    #yesBtn{
      background:#0077ff;
      color:white;
      margin-right:20px;
    }

    #yesBtn:hover{
      background:#005fd1;
      transform:scale(1.05);
    }

    #noBtn{
      background:#e3f2fd;
      color:#0077ff;
      position:absolute;
    }

    .message{
      margin-top:25px;
      font-size:22px;
      color:#0077ff;
      font-weight:bold;
      min-height:40px;
    }
  </style>
</head>

<body>

  <div class="container">
    <div class="sticker">🎮💻✨</div>

    <h1>Belajar Membuat Game</h1>

    <p>
      Apakah kamu ingin belajar membuat game interaktif dengan HTML, CSS, dan JavaScript?
    </p>

    <div class="buttons">
      <button id="yesBtn">Iya 🚀</button>
      <button id="noBtn">Tidak 😅</button>
    </div>

    <div class="message" id="message"></div>
  </div>

  <script>
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");
    const message = document.getElementById("message");

    yesBtn.addEventListener("click", () => {
      message.innerHTML =
        "🔥 Hebat! Kamu siap menjadi developer game masa depan! Terus belajar dan jangan menyerah 🎮✨";
    });

    noBtn.addEventListener("mouseover", () => {
      const maxX = window.innerWidth - noBtn.offsetWidth - 20;
      const maxY = window.innerHeight - noBtn.offsetHeight - 20;

      const randomX = Math.floor(Math.random() * maxX);
      const randomY = Math.floor(Math.random() * maxY);

      noBtn.style.left = randomX + "px";
      noBtn.style.top = randomY + "px";
    });
  </script>

</body>
</html>
