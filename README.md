# Mitnezzek-
<!doctype html>
<html lang="hu">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mitnézzek? — Last Christmas Week</title>
  <style>
    :root {
      --bg: #0b0d14;
      --card: #121622;
      --text: #f3f5f8;
      --muted: #9aa3b2;
      --amber: #ffb703;
      --cyan: #22d3ee;
      --pink: #fb7185;
      --border: rgba(255,255,255,0.1);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 16px;
    }
    .wrap { max-width: 680px; margin: 0 auto; }
    .top {
      display: flex; justify-content: space-between; align-items: center; gap: 12px;
      background: var(--card); border: 1px solid var(--border); border-radius: 14px;
      padding: 14px 16px; margin-bottom: 14px;
    }
    h1 { margin: 0; font-size: 20px; color: var(--amber); }
    .sub { font-size: 12px; color: var(--muted); }
    .xp { font-weight: 700; color: var(--cyan); white-space: nowrap; }
    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 14px;
      padding: 14px 16px; margin-bottom: 12px;
    }
    input, textarea, button {
      width: 100%; border-radius: 10px; border: 1px solid var(--border);
      padding: 10px 12px; font-size: 14px; margin-top: 8px;
    }
    input, textarea { background: #0b0d14; color: var(--text); }
    button {
      background: var(--amber); color: #0b0d14; font-weight: 700; cursor: pointer; border: none;
    }
    button.secondary { background: rgba(34,211,238,0.15); color: var(--cyan); border: 1px solid var(--cyan); }
    .task { display: flex; align-items: center; gap: 10px; padding: 8px 0; border-bottom: 1px solid var(--border); }
    .task:last-child { border-bottom: none; }
    .task input { width: auto; margin: 0; }
    .badge {
      display: inline-block; padding: 4px 10px; border-radius: 999px;
      font-size: 12px; margin: 4px 4px 0 0; background: rgba(251,113,133,0.15); color: var(--pink);
    }
    .movie { border-bottom: 1px solid var(--border); padding: 10px 0; }
    .movie:last-child { border-bottom: none; }
    .row { display: flex; gap: 8px; }
    .row button { margin-top: 0; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="top">
      <div>
        <h1>MITNÉZZEK?</h1>
        <div class="sub" id="userLabel">Nincs bejelentkezve</div>
      </div>
      <div class="xp" id="xpLabel">0 XP</div>
    </div>

    <div class="card" id="authBox">
      <strong>Belépés / Regisztráció</strong>
      <input id="email" type="email" placeholder="E-mail cím" />
      <input id="password" type="password" placeholder="Jelszó" />
      <input id="username" type="text" placeholder="Felhasználónév (első belépésnél)" />
      <button onclick="login()">Belépés</button>
    </div>

    <div class="card" id="appBox" style="display:none;">
      <div class="row" style="margin-bottom:10px;">
        <button class="secondary" onclick="logout()">Kilépés</button>
      </div>

      <strong>Last Christmas Week kihívás (+20 XP / film)</strong>
      <div id="tasks"></div>
      <div id="badges" style="margin-top:8px;"></div>
    </div>

    <div class="card">
      <strong>Ajánlások & értékelés</strong>
      <div id="movies"></div>
      <input id="movieTitle" type="text" placeholder="Új film címe (pl. Karácsony Artúr)" />
      <textarea id="movieNote" rows="2" placeholder="Rövid vélemény / ajánló"></textarea>
      <button onclick="addMovie()">Film ajánlása (+30 XP)</button>
    </div>
  </div>

  <script>
    const KEY = "mitnezzek_v1";
    const defaultState = {
      user: null,
      xp: 0,
      tasks: [
        { id: 1, title: "A fiú, akit Karácsonynak hívnak", done: false },
        { id: 2, title: "Csendes éj (2021)", done: false },
        { id: 3, title: "Tokiói keresztapák", done: false
