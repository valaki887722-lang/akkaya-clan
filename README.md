<!doctype html>
<html lang="hu">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Akkaya Clan — FK rangok</title>
  <style>
    :root{--bg:#0f1724;--card:#111827;--accent:#7c3aed;--muted:#94a3b8;--glass:rgba(255,255,255,0.03)}
    html,body{height:100%;margin:0;font-family:Inter,ui-sans-serif,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial}
    body{background:linear-gradient(180deg,#071021 0%, #071827 60%);color:#e6eef8;display:flex;align-items:center;justify-content:center;padding:32px}
    .wrap{width:100%;max-width:1100px}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:20px}
    .brand{display:flex;gap:14px;align-items:center}
    .logo{width:64px;height:64px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#06b6d4);display:flex;align-items:center;justify-content:center;font-weight:700;color:white;font-size:20px;box-shadow:0 6px 20px rgba(0,0,0,0.5)}
    h1{margin:0;font-size:20px}
    p.lead{margin:0;color:var(--muted)}
    nav a{color:var(--muted);text-decoration:none;margin-left:12px}

    .grid{display:grid;grid-template-columns:1fr 360px;gap:20px}

    .card{background:var(--card);padding:18px;border-radius:12px;box-shadow:0 6px 30px rgba(2,6,23,0.6);}
    .ranks{display:flex;flex-direction:column;gap:10px}
    .rank{display:flex;align-items:center;gap:12px;padding:10px;border-radius:10px;background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);}
    .rank .badge{width:56px;height:56px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-weight:700}
    .rank h3{margin:0;font-size:16px}
    .rank p{margin:0;color:var(--muted);font-size:13px}

    .controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
    input,select,button,textarea{font-family:inherit}
    input,select,textarea{background:var(--glass);border:1px solid rgba(255,255,255,0.04);color:inherit;padding:8px;border-radius:8px;outline:none;width:100%}
    button{background:var(--accent);border:0;padding:10px 12px;border-radius:10px;color:white;cursor:pointer}
    small{color:var(--muted)}

    aside .card{position:sticky;top:20px}
    .download-link{display:inline-block;margin-top:12px;padding:8px 10px;border-radius:8px;background:#0ea5a3;color:#042d2d;text-decoration:none}

    footer{margin-top:18px;color:var(--muted);font-size:13px;text-align:center}

    @media(max-width:880px){.grid{grid-template-columns:1fr}aside{order:2}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo">A</div>
        <div>
          <h1>Akkaya Clan</h1>
          <p class="lead">FK rangok &amp; tagok — egyszerű, reszponzív oldal</p>
        </div>
      </div>
      <nav>
        <a href="#rangs">Rangok</a>
        <a href="#ujrang">Új rang</a>
        <a href="#link">Link létrehozása</a>
      </nav>
    </header>

    <main class="grid">
      <section>
        <div class="card">
          <h2 id="rangs">FK rangok</h2>
          <p class="lead" style="margin-bottom:12px">Az alábbi lista példa rangokat tartalmaz. Kattints a "Megjelenítés" gombra, vagy add hozzá a saját rangjaid az űrlappal.</p>

          <div class="ranks" id="ranksList">
            <!-- Példa rangok -->
            <div class="rank" data-rank="Vezér">
              <div class="badge" style="background:linear-gradient(135deg,#0ea5a3,#06b6d4)">V</div>
              <div>
                <h3>Vezér</h3>
                <p>Legmagasabb rang — döntéshozó, szabályalkotó.</p>
              </div>
            </div>
            <div class="rank" data-rank="Tábornok">
              <div class="badge" style="background:linear-gradient(135deg,#7c3aed,#a78bfa)">T</div>
              <div>
                <h3>Tábornok</h3>
                <p>Felső vezetés — koordináció, csapatirányítás.</p>
              </div>
            </div>
            <div class="rank" data-rank="Harcos">
              <div class="badge" style="background:linear-gradient(135deg,#ef4444,#fb923c)">H</div>
              <div>
                <h3>Harcos</h3>
                <p>Aktív tag — küldetések, harcok, események.</p>
              </div>
            </div>
            <div class="rank" data-rank="Újonc">
              <div class="badge" style="background:linear-gradient(135deg,#64748b,#94a3b8)">Ú</div>
              <div>
                <h3>Újonc</h3>
                <p>Új belépő — tanulás, próbaidő.</p>
              </div>
            </div>
          </div>

          <div class="controls">
            <button id="showJSON">JSON megjelenítése</button>
            <button id="clearRanks">Összes törlése</button>
            <button id="resetExample">Példa visszaállítása</button>
          </div>

          <pre id="jsonOut" style="margin-top:12px;display:none;background:rgba(8,10,15,0.6);padding:10px;border-radius:8px;color:#cfe9ff;overflow:auto"></pre>
        </div>

        <div class="card" style="margin-top:14px">
          <h3>Megjegyzés</h3>
          <p class="lead">Ha megadod a pontos rangneveket, leírásokat és sorrendet, én frissítem az oldalt a kívánt tartalommal — szóval küldd át a részleteket!</p>
        </div>
      </section>

      <aside>
        <div class="card">
          <h3 id="ujrang">Új rang hozzáadása</h3>
          <p class="lead">Töltsd ki az űrlapot, és a rang megjelenik a listában.</p>
          <div style="margin-top:10px;display:grid;gap:8px">
            <input id="rankName" placeholder="Rang neve (pl. Harcos)" />
            <input id="rankShort" placeholder="Rövid jelölés (1-2 karakter)" maxlength="2" />
            <textarea id="rankDesc" placeholder="Rang leírása" rows="3"></textarea>
            <button id="addRank">Hozzáadás</button>
            <hr style="border:none;border-top:1px solid rgba(255,255,255,0.04)">
            <h4>Link / letöltés</h4>
            <p class="lead" style="margin-bottom:8px">Kattints a gombra, hogy letöltsd az oldal HTML fájlját (ezt feltöltheted egy tárhelyre / GitHub Pages-re) — vagy másold át a kódot.</p>
            <button id="createLink">HTML letöltés előállítása</button>
            <a id="downloadLink" class="download-link" href="#" download="akkaya_clan.html" style="display:none">Letöltés: akkaya_clan.html</a>
          </div>
        </div>
      </aside>
    </main>

    <footer>
      &copy; <span id="year"></span> Akkaya Clan — oldal generátor • Személyre szabható
    </footer>
  </div>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();

    const ranksList = document.getElementById('ranksList');
    const jsonOut = document.getElementById('jsonOut');

    function rankToObject(el){
      return {name: el.dataset.rank, desc: el.querySelector('p')?.textContent || ''}
    }

    document.getElementById('showJSON').addEventListener('click', ()=>{
      const items = Array.from(ranksList.querySelectorAll('.rank')).map(rankToObject);
      jsonOut.style.display = jsonOut.style.display === 'none' ? 'block' : 'none';
      jsonOut.textContent = JSON.stringify(items, null, 2);
    });

    document.getElementById('clearRanks').addEventListener('click', ()=>{ranksList.innerHTML='';});
    document.getElementById('resetExample').addEventListener('click', ()=>{location.reload();});

    document.getElementById('addRank').addEventListener('click', ()=>{
      const name = document.getElementById('rankName').value.trim();
      const short = document.getElementById('rankShort').value.trim() || name.charAt(0);
      const desc = document.getElementById('rankDesc').value.trim() || '';
      if(!name) return alert('Adj meg egy rangnevet!');
      const div = document.createElement('div'); div.className='rank'; div.dataset.rank = name;
      div.innerHTML = `<div class="badge" style="background:linear-gradient(135deg,#334155,#64748b)">${short}</div><div><h3>${name}</h3><p>${desc}</p></div>`;
      ranksList.appendChild(div);
      document.getElementById('rankName').value='';document.getElementById('rankShort').value='';document.getElementById('rankDesc').value='';
    });

    // Create downloadable HTML file of this page
    document.getElementById('createLink').addEventListener('click', ()=>{
      const html = `<!doctype html>\n${document.documentElement.outerHTML}`;
      const blob = new Blob([html], {type:'text/html'});
      const url = URL.createObjectURL(blob);
      const a = document.getElementById('downloadLink');
      a.href = url; a.style.display='inline-block';
      // Inform user
      alert('A letöltési link elkészült — kattints a "Letöltés" gombra.');
    });
  </script>
</body>
</html>
