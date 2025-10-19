
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Squid Game — Fan Homepage</title>
  <link href="https://fonts.gstatic.com" rel="preconnect" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;700;900&family=Montserrat:wght@300;500;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#071821; /* deep teal/near-black */
      --panel:#0f3b34; /* dark green panel */
      --accent:#e63946; /* red accent */
      --muted:#9fb8b4;
      --glass: rgba(255,255,255,0.04);
      --card: rgba(255,255,255,0.03);
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Montserat, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;color:#e6f6f5;background:linear-gradient(180deg,var(--bg) 0%, #032026 100%);}

    /* Header */
    header{display:flex;align-items:center;justify-content:space-between;padding:20px 32px;border-bottom:1px solid rgba(255,255,255,0.03)}
    .brand{display:flex;align-items:center;gap:14px}
    .logo-shape{width:56px;height:56px;border-radius:8px;background:linear-gradient(135deg,var(--panel),#052e2a);display:flex;align-items:center;justify-content:center;position:relative;box-shadow:0 6px 18px rgba(0,0,0,0.6)}
    .logo-shape svg{width:34px;height:34px;fill:var(--muted)}
    h1{font-family: 'Kanit', sans-serif;color:var(--muted);font-weight:900;letter-spacing:1px;margin:0;font-size:20px}
    .nav{display:flex;gap:12px;align-items:center}
    .nav a{color:var(--muted);text-decoration:none;padding:8px 12px;border-radius:8px;font-weight:600}
    .nav a:hover{background:var(--glass)}

    /* Hero */
    .hero{display:grid;grid-template-columns:1fr 420px;gap:28px;padding:40px 32px;align-items:center}
    .hero-left{padding:28px;border-radius:16px;background:linear-gradient(180deg,var(--card),transparent);box-shadow:0 10px 30px rgba(0,0,0,0.6);backdrop-filter: blur(6px)}
    .kicker{display:flex;gap:12px;align-items:center;margin-bottom:18px}
    .kicker .ci{width:44px;height:44px;border-radius:10px;background:rgba(0,0,0,0.18);display:flex;align-items:center;justify-content:center}
    .kicker span{font-weight:700;color:var(--muted)}
    .hero-left h2{font-family:'Kanit',sans-serif;font-size:44px;margin:6px 0;color:#fff}
    .hero-left p{color:var(--muted);line-height:1.5}
    .cta-row{display:flex;gap:12px;margin-top:18px}
    .btn{padding:12px 18px;border-radius:12px;font-weight:700;cursor:pointer;border:0}
    .btn-start{background:var(--accent);color:white}
    .btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}

    /* Right card */
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:14px;}
    .countdown{display:flex;gap:10px;justify-content:space-between}
    .countdown .unit{flex:1;background:rgba(0,0,0,0.25);padding:12px;border-radius:10px;text-align:center}
    .unit .num{font-family:'Kanit',sans-serif;font-size:28px;color:#fff}
    .unit .lbl{color:var(--muted);font-size:12px}

    /* shapes background */
    .shapes{position:absolute;inset:0;pointer-events:none;opacity:0.08}
    .shape{position:absolute}
    .shape.triangle{left:6%;top:12%;transform:rotate(8deg)}
    .shape.circle{right:8%;top:20%}
    .shape.square{left:25%;bottom:10%;}

    /* grid of links */
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:18px}
    .tile{padding:12px;border-radius:10px;background:rgba(0,0,0,0.22);display:flex;flex-direction:column;gap:8px}
    .tile h4{margin:0;color:#fff}
    .tile p{margin:0;color:var(--muted);font-size:13px}

    footer{padding:18px 32px;border-top:1px solid rgba(255,255,255,0.03);display:flex;justify-content:space-between;align-items:center}

    /* modal */
    .modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,0.6);display:flex;align-items:center;justify-content:center;z-index:60}
    .modal{width:420px;background:linear-gradient(180deg,#052e2a 0%, #073935 100%);padding:18px;border-radius:12px;color:var(--muted);box-shadow:0 12px 40px rgba(0,0,0,0.7)}
    .field{display:flex;flex-direction:column;gap:6px;margin-bottom:12px}
    .field label{font-size:13px}
    .field input{padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.05);background:transparent;color:#fff}

    /* responsive */
    @media (max-width:900px){
      .hero{grid-template-columns:1fr;}
      .hero-right{order:2}
      header{padding:14px}
    }
  </style>
</head>
<body>
  <div class="shapes" aria-hidden>
    <svg class="shape triangle" width="120" height="120" viewBox="0 0 100 100"><polygon points="50,0 100,100 0,100" fill="currentColor" style="color:#e63946" /></svg>
    <svg class="shape circle" width="120" height="120" viewBox="0 0 100 100"><circle cx="50" cy="50" r="48" fill="currentColor" style="color:#f4a261" /></svg>
    <svg class="shape square" width="90" height="90" viewBox="0 0 100 100"><rect width="80" height="80" x="10" y="10" rx="12" fill="currentColor" style="color:#2a9d8f" /></svg>
  </div>

  <header>
    <div class="brand">
      <div class="logo-shape" aria-hidden>
        <!-- symbolic shapes inspired by the show's glyphs (triangle, circle, square) -->
        <svg viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="symbol"><g><circle cx="24" cy="14" r="4"></circle><polygon points="24,22 32,40 16,40"></polygon><rect x="10" y="10" width="6" height="28" rx="1"></rect></g></svg>
      </div>
      <div>
        <h1>Squid — Fan Homepage</h1>
        <div style="font-size:12px;color:var(--muted);">A minimal fan-made landing experience</div>
      </div>
    </div>

    <nav class="nav">
      <a href="#">Overview</a>
      <a href="#">Games</a>
      <a href="#">Characters</a>
      <a href="#" id="loginBtn">Sign in</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="hero-left">
        <div class="kicker">
          <div class="ci">⭘ △ ◻</div>
          <span style="color:var(--muted)">Limited access • Join the queue</span>
        </div>
        <h2>The Game Begins</h2>
        <p>Welcome to a fan-created homepage inspired by the iconic aesthetic — geometric symbols, stark contrasts and suspenseful rhythm. Explore game modes, characters, and fan challenges. This is not an official site.</p>
        <div class="cta-row">
          <button class="btn btn-start" id="startBtn">Enter the Queue</button>
          <button class="btn btn-ghost" id="watchBtn">View Gallery</button>
        </div>

        <div class="grid">
          <div class="tile">
            <h4>Classic Games</h4>
            <p>Red Light / Green Light, Tug of War, Glass Bridge — play in browser demos.</p>
          </div>
          <div class="tile">
            <h4>Challenges</h4>
            <p>Time-limited community challenges and leaderboards.</p>
          </div>
          <div class="tile">
            <h4>Community</h4>
            <p>Fan art, theories and roleplay threads.</p>
          </div>
        </div>
      </div>

      <aside class="card hero-right">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
          <div>
            <div style="font-size:12px;color:var(--muted)">Next Event</div>
            <div style="font-weight:800;color:#fff">Queue Opening</div>
          </div>
          <div style="font-size:12px;color:var(--muted)">Seats left <strong style="color:#fff">24</strong></div>
        </div>

        <div class="countdown" aria-hidden>
          <div class="unit"><div class="num" id="d">00</div><div class="lbl">Days</div></div>
          <div class="unit"><div class="num" id="h">00</div><div class="lbl">Hours</div></div>
          <div class="unit"><div class="num" id="m">00</div><div class="lbl">Minutes</div></div>
        </div>

        <div style="margin-top:16px;color:var(--muted);font-size:13px">Game Modes</div>
        <div style="display:flex;gap:8px;margin-top:10px">
          <button class="btn btn-ghost" style="flex:1">Solo</button>
          <button class="btn btn-ghost" style="flex:1">Team</button>
        </div>

      </aside>
    </section>
  </main>

  <footer>
    <div style="color:var(--muted);font-size:13px">Fan project — not affiliated with any official production.</div>
    <div style="color:var(--muted);font-size:13px">© Fanmade • Crafted with CSS & JS</div>
  </footer>

  <!-- modal (hidden by default) -->
  <div id="modalRoot" style="display:none"></div>

  <script>
    // Countdown example: target 3 days from now
    const target = new Date();
    target.setDate(target.getDate() + 3);

    function pad(v){return String(v).padStart(2,'0')}
    function tick(){
      const now = new Date();
      let diff = Math.max(0, target - now);
      const days = Math.floor(diff / (1000*60*60*24)); diff -= days*(1000*60*60*24);
      const hours = Math.floor(diff / (1000*60*60)); diff -= hours*(1000*60*60);
      const mins = Math.floor(diff / (1000*60));
      document.getElementById('d').textContent = pad(days);
      document.getElementById('h').textContent = pad(hours);
      document.getElementById('m').textContent = pad(mins);
    }
    tick(); setInterval(tick,1000*30);

    // Modal login
    function showModal(){
      const root = document.getElementById('modalRoot');
      root.style.display = 'block';
      root.innerHTML = `
        <div class="modal-backdrop" id="mb">
          <div class="modal" role="dialog" aria-modal="true">
            <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
              <div style="font-weight:800;color:#fff">Sign in to Queue</div>
              <button id="closeX" style="background:transparent;border:0;color:var(--muted);font-size:18px;cursor:pointer">✕</button>
            </div>
            <div class="field"><label>Player Code</label><input id="code" placeholder="Enter 6-digit code" maxlength="6" /></div>
            <div class="field"><label>Nickname</label><input id="nick" placeholder="Your alias" /></div>
            <div style="display:flex;gap:8px;margin-top:8px"><button class="btn btn-start" id="confirm">Join</button><button class="btn btn-ghost" id="cancel">Cancel</button></div>
            <div style="margin-top:12px;font-size:12px;color:var(--muted)">Note: This demo does not store credentials. It's a local mock for visual effect.</div>
          </div>
        </div>
      `;

      document.getElementById('closeX').addEventListener('click', hideModal);
      document.getElementById('cancel').addEventListener('click', hideModal);
      document.getElementById('confirm').addEventListener('click', ()=>{
        const code = document.getElementById('code').value.trim();
        const nick = document.getElementById('nick').value.trim() || 'Player';
        if(!/^[0-9]{6}$/.test(code)){
          alert('Enter a 6-digit numeric code to continue.'); return;
        }
        hideModal();
        alert(`Welcome ${nick}! You are now in the queue. (demo)`);
      });
    }
    function hideModal(){ document.getElementById('modalRoot').style.display='none'; document.getElementById('modalRoot').innerHTML=''; }

    document.getElementById('loginBtn').addEventListener('click', (e)=>{ e.preventDefault(); showModal(); });
    document.getElementById('startBtn').addEventListener('click', showModal);
    document.getElementById('watchBtn').addEventListener('click', ()=>{ alert('Gallery demo — not implemented in this single-file preview.'); });
  </script>
</body>
</html>


Done — I created a single-file homepage in the canvas titled "Squid Game Homepage - Single File". It’s a fan-made, single-file HTML demo (no official assets) with responsive layout, animated countdown, symbolic glyphs, a mock sign-in modal, and interactive buttons.

Open the file in the canvas to preview and test. Tell me any changes you want (colors, fonts, add images, make it a React component, add more pages, or export as a downloadable HTML).

