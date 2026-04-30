<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Website Gue</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
      color: white;
      text-align: center;
    }

    header {
      padding: 50px 20px;
    }

    header h1 {
      font-size: 40px;
      color: #00ffd5;
    }

    header p {
      opacity: 0.8;
    }

    .card {
      background: rgba(255,255,255,0.1);
      margin: 20px auto;
      padding: 20px;
      width: 80%;
      max-width: 500px;
      border-radius: 15px;
      backdrop-filter: blur(10px);
      transition: 0.3s;
    }

    .card:hover {
      transform: scale(1.05);
    }

    button {
      margin-top: 15px;
      padding: 10px 20px;
      border: none;
      border-radius: 10px;
      background: #00ffd5;
      color: black;
      cursor: pointer;
      font-weight: bold;
    }

    footer {
      margin-top: 40px;
      padding: 20px;
      font-size: 14px;
      opacity: 0.7;
    }
  </style>
</head>
<body>

  <header>
    <h1> PADLI SEPTA WIGUNA</h1>
    <p>[ ANAK SMP 43 KOTA BEKASI]</p>
  </header>

  <div class="card">
    <h2>Gua suka main Bola</h2>
    <p>Gua suka Codding dan lagi belajar Skill Codding.</p>
  </div>

  <div class="card">
    <h2>Skill</h2>
    <p>• Main game 🎮</p>
    <p>• Editing 🎬</p>
    <p>• Ngoding dikit 😎</p>
  </div>

  <div class="card">
    <h2>Kontak</h2>
    <p>Instagram: @padly_wiguna</p>
    <button onclick="alert('DM aja bro 😎')">Hubungi Gue</button>
  </div>

  <footer>
    © 2026 Website by Gue
  </footer>

</body>
</html>