<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Surpresa para Andreza</title>
<style>
  body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background-color: #0a0f1f;
    color: #e0e6ff;
    overflow-x: hidden;
    background-image: radial-gradient(circle at 50% 50%, #101935 0%, #05070f 100%);
  }
  header {
    text-align: center;
    padding: 20px;
    background-color: rgba(10,15,31,0.8);
    border-bottom: 2px solid #1a3cff;
  }
  h1 {
    color: #ff3c3c;
    text-shadow: 0 0 10px #ff0000;
  }
  .scene {
    max-width: 900px;
    margin: 20px auto;
    padding: 20px;
    background-color: rgba(20,30,50,0.8);
    border-radius: 10px;
    box-shadow: 0 0 20px rgba(255,0,0,0.3);
  }
  .pistas {
    display: flex;
    justify-content: space-around;
    margin-top: 20px;
    flex-wrap: wrap;
  }
  .pista {
    width: 150px;
    height: 150px;
    background-color: rgba(255,0,0,0.1);
    border: 2px solid #ff3c3c;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    margin: 10px;
    text-align: center;
    transition: 0.3s;
  }
  .pista:hover {
    background-color: rgba(255,0,0,0.3);
    transform: scale(1.05);
  }
  #mensagem {
    margin-top: 20px;
    min-height: 80px;
    font-size: 18px;
    color: #ffffff;
  }
  #final, #revelacao {
    display: none;
    margin-top: 20px;
    background-color: rgba(10,30,60,0.9);
    padding: 20px;
    border-radius: 10px;
    text-align: center;
    animation: fadein 1s;
  }
  @keyframes fadein {
    from {opacity: 0;}
    to {opacity: 1;}
  }
</style>
</head>
<body>
<header>
  <h1>Andreza...</h1>
  <p>Eu sabia que você abriria isso. Vamos brincar?</p>
</header>

<audio id="chuva" src="https://cdn.pixabay.com/audio/2022/03/15/audio_0a54ab7d41.mp3" autoplay loop></audio>
<audio id="piano" src="https://cdn.pixabay.com/audio/2022/03/15/audio_79f8d74ab4.mp3"></audio>
<audio id="igor" src="https://cdn.pixabay.com/audio/2022/03/15/audio_d1f1532fd1.mp3"></audio>

<div class="scene">
  <p><b>Cena do crime:</b><br>
  Eduardo Viana foi encontrado morto na sala de jantar.<br>
  - Carta de suicídio na mesa<br>
  - Piano tocando nota contínua<br>
  - Pegadas molhadas que desaparecem<br>
  - Porta trancada por dentro
  </p>

  <div class="pistas">
    <div class="pista" onclick="verPista('carta')">📜 Carta</div>
    <div class="pista" onclick="verPista('pegadas')">👣 Pegadas</div>
    <div class="pista" onclick="verPista('piano')">🎹 Piano</div>
  </div>

  <div id="mensagem"></div>

  <div id="final">
    <h2>🔒 Você encontrou o armário secreto!</h2>
    <p>O armário está trancado com uma senha de 3 dígitos.<br>
       Dica: a senha está escondida nas pistas que você analisou.</p>
    <input id="senha" type="text" placeholder="Digite a senha">
    <button onclick="verificarSenha()">Abrir Armário</button>
    <p id="resultadoSenha"></p>
  </div>

  <div id="revelacao">
    <h2>🩸 Olá, Andreza...</h2>
    <p>
      Igor entrou pelo duto de manutenção atrás do armário.<br>
      Molhou os sapatos na pia para criar pegadas falsas.<br>
      Colocou uma xícara no piano e reproduziu o som por uma caixa de som escondida.<br>
      A carta de suicídio era impressa com caligrafia falsa.<br>
      Eduardo foi envenenado no licor.<br><br>
      <b>Agora você sabe demais...</b>
    </p>
  </div>
</div>

<script>
  window.onload = () => {
    document.getElementById("igor").play();
  }

  let pistasVistas = { carta: false, pegadas: false, piano: false };

  function verPista(pista) {
    let msg = document.getElementById("mensagem");
    pistasVistas[pista] = true;

    if (pista === "carta") {
      msg.innerHTML = "A carta parece de Eduardo, mas <b>não tem pressão de caneta</b>. Anote o número 3.";
    }
    if (pista === "pegadas") {
      msg.innerHTML = "As pegadas molhadas <b>somem diante de um tapete velho</b>. Anote o número 7.";
    }
    if (pista === "piano") {
