<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>Painel FF - Mobile</title>
  <style>
    :root{
      --bg:#0b1220; --card:#020617; --primary:#22c55e; --text:#e5e7eb; --muted:#94a3b8;
    }
    *{ box-sizing:border-box; }
    body{
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      background:linear-gradient(180deg,#020617,#0b1220);
      color:var(--text); margin:0; min-height:100vh;
    }
    header{
      position:sticky; top:0; z-index:10;
      background:#020617cc; backdrop-filter: blur(8px);
      padding:14px 12px; text-align:center; border-bottom:1px solid #0f172a;
    }
    header h1{ font-size:1.25rem; margin:0; }
    header p{ font-size:.85rem; margin:4px 0 0; color:var(--muted); }
    main{ padding:12px; max-width:720px; margin:auto; }
    .card{
      background:var(--card); border-radius:16px; padding:14px; margin-bottom:12px;
      box-shadow:0 12px 24px rgba(0,0,0,.35);
    }
    h2{ font-size:1.05rem; margin:0 0 8px; }
    label{ font-size:.85rem; color:var(--muted); }
    input, button{
      width:100%; padding:12px; border-radius:12px; border:none; font-size:1rem;
    }
    input{ background:#020617; color:var(--text); border:1px solid #0f172a; margin:8px 0; }
    button{
      background:var(--primary); color:#022c22; font-weight:700; cursor:pointer;
      transition:transform .05s ease, opacity .15s ease;
    }
    button:active{ transform:scale(.98); }
    .links a{
      display:block; padding:10px; margin:6px 0; border-radius:10px;
      background:#020617; border:1px solid #0f172a; color:#38bdf8; text-decoration:none;
    }
    .grid{ display:grid; grid-template-columns:1fr; gap:8px; }
    @media(min-width:640px){ .grid{ grid-template-columns:1fr 1fr; } }
    footer{ text-align:center; padding:14px; color:var(--muted); font-size:.8rem; }
  </style>
</head>
<body>
  <header>
    <h1>Painel FF</h1>
    <p>Mobile • Informativo • Sem hacks</p>
  </header>

  <main>
    <div class="card">
      <h2>Consultar Jogador</h2>
      <label for="uid">UID do jogador</label>
      <input id="uid" inputmode="numeric" placeholder="Ex: 123456789" />
      <button onclick="consultar()">Consultar</button>
      <div id="links" class="links" style="margin-top:10px"></div>
    </div>

    <div class="card">
      <h2>Ferramentas</h2>
      <div class="grid">
        <a class="links" href="https://ff-radar.vercel.app" target="_blank">FF Radar (Stats)</a>
        <a class="links" href="https://www.freefirecommunity.com/free-fire-player-information/" target="_blank">Info do Jogador</a>
        <a class="links" href="https://www.freefire.com" target="_blank">Site Oficial</a>
        <a class="links" href="https://ff.garena.com/download" target="_blank">Download Oficial</a>
      </div>
    </div>
  </main>

  <footer>
    <p>Painel visual para celular • Não oficial • Não altera o jogo</p>
  </footer>

  <script>
    function consultar(){
      const uid = document.getElementById('uid').value.trim();
      if(!uid){ alert('Digite um UID válido'); return; }
      document.getElementById('links').innerHTML = `
        <a href="https://ff-radar.vercel.app/?uid=${uid}" target="_blank">Ver estatísticas (FF Radar)</a>
        <a href="https://www.freefirecommunity.com/free-fire-player-information/?uid=${uid}" target="_blank">Informações do jogador</a>
      `;
    }
  </script>
</body>
</html>