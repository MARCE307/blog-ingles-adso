<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Blog de Inglés - ADSO</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; background: #f4f4f4; }
    header { background: #2c3e50; color: white; padding: 15px; text-align: center; }
    nav { display: flex; justify-content: center; background: #34495e; }
    nav button { background: none; border: none; color: white; padding: 15px 20px; cursor: pointer; font-size: 16px; }
    nav button:hover { background: #2c3e50; }
    .container { padding: 20px; }
    .section { display: none; }
    .active { display: block; }
    .card { background: white; padding: 15px; margin: 10px 0; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
  </style>
</head>
<body>

<header>
  <h1>Blog de Inglés</h1>
  <p>Análisis y Desarrollo de Software (ADSO)</p>
</header>

<nav>
  <button onclick="showSection('audios')">Audios</button>
  <button onclick="showSection('videos')">Videos</button>
  <button onclick="showSection('trabajos')">Trabajos Escritos</button>
</nav>

<div class="container">
  <div id="audios" class="section active">
    <h2>Audios</h2>
    <div class="card">
      <p>Audio 1: Presentación personal</p>
      <audio controls>
        <source src="audio1.mp3" type="audio/mpeg">
      </audio>
    </div>
  </div>

  <div id="videos" class="section">
    <h2>Videos</h2>
    <div class="card">
      <p>Video 1: Presentación en inglés</p>
      <video width="320" controls>
        <source src="video1.mp4" type="video/mp4">
      </video>
    </div>
  </div>

  <div id="trabajos" class="section">
    <h2>Trabajos Escritos</h2>
    <div class="card">
      <h3>Trabajo 1</h3>
      <p>Descripción del trabajo en inglés...</p>
    </div>
  </div>
</div>

<script>
  function showSection(sectionId) {
    const sections = document.querySelectorAll('.section');
    sections.forEach(sec => sec.classList.remove('active'));
    document.getElementById(sectionId).classList.add('active');
  }
</script>

</body>
</html>
