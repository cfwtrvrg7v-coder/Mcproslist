
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MC PRO LIST</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #101510;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  background: #17251a;
  padding: 25px;
  text-align: center;
  border-bottom: 3px solid #36d653;
}

header h1 {
  color: #36d653;
  font-size: 35px;
}

.hero {
  text-align: center;
  padding: 35px 15px;
}

input {
  width: 90%;
  max-width: 450px;
  padding: 14px;
  border-radius: 9px;
  border: 2px solid #36d653;
  background: #1b251d;
  color: white;
  font-size: 16px;
}

.player-list {
  max-width: 750px;
  margin: auto;
  padding: 15px;
}

.player {
  display: flex;
  align-items: center;
  gap: 15px;
  background: #1b251d;
  border: 1px solid #344536;
  border-radius: 12px;
  padding: 15px;
  margin-bottom: 12px;
}

.avatar {
  font-size: 38px;
}

.info { flex: 1; }

.info h3 { margin: 0 0 7px; }

.info p {
  color: #aaa;
  margin: 0;
}

.rank {
  color: #36d653;
  font-weight: bold;
}

footer {
  text-align: center;
  padding: 25px;
  background: #17251a;
  color: #aaa;
  margin-top: 30px;
}

footer strong { color: #36d653; }
</style>
</head>

<body>

<header>
  <h1>MC PRO LIST</h1>
  <p>The Minecraft Pro Players</p>
</header>

<section class="hero">
  <h2>Minecraft Pro Players</h2>
  <p>En iyi Minecraft oyuncularını keşfet!</p>
  <input id="search" placeholder="Oyuncu ara..." oninput="searchPlayers()">
</section>

<main class="player-list">

  <div class="player" data-name="dream">
    <div class="avatar">🟢</div>
    <div class="info">
      <h3>Dream</h3>
      <p>Minecraft içerik üreticisi</p>
    </div>
    <span class="rank">PRO</span>
  </div>

  <div class="player" data-name="technoblade">
    <div class="avatar">🐷</div>
    <div class="info">
      <h3>Technoblade</h3>
      <p>Minecraft PvP oyuncusu</p>
    </div>
    <span class="rank">PRO</span>
  </div>

  <div class="player" data-name="fruitberries">
    <div class="avatar">🍎</div>
    <div class="info">
      <h3>Fruitberries</h3>
      <p>Parkur ve rekabetçi Minecraft</p>
    </div>
    <span class="rank">PRO</span>
  </div>

  <div class="player" data-name="illumina">
    <div class="avatar">⚡</div>
    <div class="info">
      <h3>Illumina</h3>
      <p>Speedrunning oyuncusu</p>
    </div>
    <span class="rank">PRO</span>
  </div>

  <div class="player" data-name="purpled">
    <div class="avatar">💜</div>
    <div class="info">
      <h3>Purpled</h3>
      <p>Rekabetçi Minecraft oyuncusu</p>
    </div>
    <span class="rank">PRO</span>
  </div>

  <div class="player" data-name="clownpierce">
    <div class="avatar">🤡</div>
    <div class="info">
      <h3>ClownPierce</h3>
      <p>Minecraft PvP oyuncusu</p>
    </div>
    <span class="rank">PRO</span>
  </div>

</main>

<footer>
  <h3>MC PRO LIST</h3>
  <p>Created by <strong>MEKAEDGAR</strong></p>
  <p>Founder & Developer: MEKAEDGAR</p>
  <p>© 2026</p>
</footer>

<script>
function searchPlayers() {
  const search = document.getElementById("search").value.toLowerCase();
  const players = document.querySelectorAll(".player");

  players.forEach(player => {
    player.style.display =
      player.dataset.name.includes(search) ? "flex" : "none";
  });
}
</script>

</body>
</html>
