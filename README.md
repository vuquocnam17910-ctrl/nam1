<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Trò chơi Đuổi Bắt</title>
  <style>
    :root{--bg:#0f172a;--panel:#0b1220;--player:#10b981;--chaser:#ef4444;--coin:#f59e0b;--text:#e6eef8}
    html,body{height:100%;margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial}
    body{background:linear-gradient(180deg,#071026 0%, #051023 100%);display:flex;align-items:center;justify-content:center;color:var(--text)}
    .wrap{width:900px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:12px;padding:14px;box-shadow:0 8px 30px rgba(2,6,23,0.6)}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}
    h1{font-size:18px;margin:0}
    .info{font-size:13px;color:rgba(230,238,248,0.85)}
    canvas{display:block;background:linear-gradient(180deg,#06223a,#05202f);border-radius:8px;width:880px;height:560px}
    .controls{margin-top:8px;display:flex;gap:8px;align-items:center}
    button{background:#0b1220;color:var(--text);padding:8px 12px;border-radius:8px;border:1px solid rgba(255,255,255,0.02);cursor:pointer}
    .small{font-size:13px;color:rgba(230,238,248,0.85)}
    .overlay{position:absolute;left:50%;top:48%;transform:translate(-50%,-50%);background:rgba(3,7,18,0.7);padding:18px;border-radius:10px;text-align:center;color:var(--text)}
    .footer{margin-top:8px;font-size:13px;color:rgba(230,238,248,0.75)}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>🎯 Trò chơi Đuổi Bắt</h1>
      <div class="info">Mục tiêu: né kẻ đuổi. Thu thập tiền vàng để tăng tốc. <strong id="status">Sẵn sàng</strong></div>
    </header>

    <div style="position:relative">
      <canvas id="game" width="880" height="560"></canvas>
      <div id="overlay" class="overlay" style="display:none"></div>
    </div>

    <div class="controls">
      <div class="small">Điều khiển: W/A/S/D hoặc phím mũi tên</div>
      <button id="start">Bắt đầu</button>
      <button id="restart">Chơi lại</button>
      <div style="flex:1"></div>
      <div class="small">Thời gian: <strong id="time">0</strong>s • Điểm: <strong id="score">0</strong></div>
    </div>
    <div class="footer">Ghi chú: Kẻ đuổi càng theo bạn lâu càng tăng tốc. Nhấn <kbd>Space</kbd> để bật tạm thời "dash" (tăng tốc) nếu có đủ tiền vàng.</div>
  </div>

  <script>
    // --- CẤU HÌNH ---
    const cfg = {
      playerRadius: 12,
      chaserRadius: 16,
      playerSpeed: 180, // px/s
      chaserBaseSpeed: 110,
      coinRadius: 7,
      coinCount: 5,
      dashSpeedMultiplier: 2.8,
      dashCost: 3, // coins
      dashDuration: 0.35, // seconds
      coinRespawnTime: 6 // seconds
    }

    // --- THỐNG KÊ ---
    let canvas = document.getElementById('game');
    let ctx = canvas.getContext('2d');
    let W = canvas.width, H = canvas.height;
    let keys = {};
    let last = 0; // last time
    let running = false;
    let elapsed = 0;
    let score = 0;
    let coins = [];
    let coinTimers = [];

    // Entity: player & chaser
    let player = {x: W/2-100, y: H/2, vx:0, vy:0, r: cfg.playerRadius, coins:0, dashing:false, dashTime:0}
    let chaser = {x: W/2+100, y: H/2, r: cfg.chaserRadius, speed: cfg.chaserBaseSpeed}

    const statusEl = document.getElementById('status')
    const overlay = document.getElementById('overlay')
    const timeEl = document.getElementById('time')
    const scoreEl = document.getElementById('score')

    function rand(min,max){return Math.random()*(max-min)+min}

    function spawnCoins(n){
      coins = [];
      coinTimers = [];
      for(let i=0;i<n;i++){
        coins.push({x:rand(40,W-40), y:rand(40,H-40), r: cfg.coinRadius, alive:true});
        coinTimers.push(0);
      }
    }

    function resetGame(){
      elapsed = 0; score = 0;
      player.x = W/2-150; player.y = H/2; player.coins=0; player.dashing=false; player.dashTime=0;
      chaser.x = W/2+150; chaser.y = H/2; chaser.speed = cfg.chaserBaseSpeed;
      spawnCoins(cfg.coinCount);
      updateUI();
    }

    function startGame(){ running = true; last = performance.now(); statusEl.textContent = 'Đang chơi'; overlay.style.display='none'; }
    function endGame(reason){ running = false; statusEl.textContent = 'Kết thúc'; overlay.style.display='block'; overlay.innerHTML = `<h2>${reason}</h2><p>Thời gian: ${Math.floor(elapsed)}s • Điểm: ${score}</p><p><button onclick="location.reload()">Tải lại trang</button></p>` }

    // input
    window.addEventListener('keydown', e=>{ keys[e.key.toLowerCase()] = true; if(e.key===' '){ e.preventDefault(); tryDash(); } });
    window.addEventListener('keyup', e=>{ keys[e.key.toLowerCase()] = false; });

    function tryDash(){
      if(!running) return;
      if(player.coins >= cfg.dashCost && !player.dashing){
        player.coins -= cfg.dashCost; player.dashing = true; player.dashTime = cfg.dashDuration; score += 1; updateUI();
      }
    }

    function updateUI(){ timeEl.textContent = Math.floor(elapsed); scoreEl.textContent = score; }

    // physics & ai
    function step(dt){
      // player movement
      let inputX = 0, inputY = 0;
      if(keys['arrowup'] || keys['w']) inputY -= 1;
      if(keys['arrowdown'] || keys['s']) inputY += 1;
      if(keys['arrowleft'] || keys['a']) inputX -= 1;
      if(keys['arrowright'] || keys['d']) inputX += 1;

      // normalize
      let len = Math.hypot(inputX,inputY);
      if(len>0){ inputX/=len; inputY/=len; }

      let speed = cfg.playerSpeed * (player.dashing ? cfg.dashSpeedMultiplier : 1);
      player.vx = inputX * speed; player.vy = inputY * speed;

      player.x += player.vx * dt; player.y += player.vy * dt;
      // clamp
      player.x = Math.max(player.r, Math.min(W-player.r, player.x));
      player.y = Math.max(player.r, Math.min
