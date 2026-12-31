<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>Apex 3D — 100 Level Browser Racing</title>
<style>
  :root {
    --bg: #060811;
    --panel: rgba(12, 18, 34, 0.84);
    --border: rgba(255, 255, 255, 0.16);
    --text: #f4f7ff;
    --muted: #9aa7c7;
    --accent: #00f0ff;
    --accent2: #ff2e93;
    --gold: #ffd166;
    --ok: #2ee59d;
    --danger: #ff4d6d;
  }
  * { box-sizing: border-box; user-select: none; -webkit-tap-highlight-color: transparent; }
  html, body {
    margin: 0; padding: 0; width: 100%; height: 100%;
    overflow: hidden; background: var(--bg); color: var(--text);
    font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
  }
  #stage { position: fixed; inset: 0; width: 100%; height: 100%; }
  canvas { display: block; width: 100%; height: 100%; }

  .hud {
    position: fixed; top: 12px; left: 50%; transform: translateX(-50%);
    width: min(920px, calc(100% - 24px));
    display: flex; justify-content: space-between; gap: 8px; flex-wrap: wrap;
    z-index: 10; pointer-events: none;
  }
  .hud-group { display: flex; gap: 8px; flex-wrap: wrap; }
  .pill {
    background: var(--panel); border: 1px solid var(--border);
    backdrop-filter: blur(8px); border-radius: 12px;
    padding: 6px 12px; font-size: 11px; line-height: 1.25;
  }
  .pill b { display: block; font-size: 14px; color: var(--accent); }
  .pill.gold b { color: var(--gold); }
  .pill.hp b { color: var(--ok); }
  .pill.hp.low b { color: var(--danger); }

  .top-btns {
    position: fixed; top: 74px; right: 14px;
    display: flex; flex-direction: column; gap: 8px; z-index: 12;
  }
  button.icon-btn {
    background: var(--panel); border: 1px solid var(--border);
    color: var(--text); border-radius: 10px; padding: 8px 11px;
    font-size: 12px; font-weight: 700; cursor: pointer;
  }
  button.icon-btn:hover { border-color: var(--accent); }

  .progress-wrap {
    position: fixed; bottom: 14px; left: 50%; transform: translateX(-50%);
    width: min(680px, calc(100% - 32px)); height: 10px;
    background: rgba(255,255,255,0.14); border-radius: 999px;
    overflow: hidden; border: 1px solid var(--border); z-index: 10; pointer-events: none;
  }
  .progress-fill {
    height: 100%; width: 0%;
    background: linear-gradient(90deg, var(--accent), var(--accent2), var(--gold));
  }

  .overlay {
    position: fixed; inset: 0; z-index: 20;
    background: rgba(4, 7, 15, 0.82); backdrop-filter: blur(8px);
    display: flex; align-items: center; justify-content: center; padding: 18px;
  }
  .overlay.hidden { display: none; }
  .card {
    width: min(470px, 100%); background: #0d1426;
    border: 1px solid var(--border); border-radius: 20px;
    padding: 24px; text-align: center;
  }
  .card h1 { margin: 0 0 6px; font-size: 28px; }
  .sub { color: var(--muted); font-size: 13px; margin-bottom: 18px; }
  .stats-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 18px;
  }
  .stat-box {
    background: rgba(255,255,255,0.04); border: 1px solid var(--border);
    border-radius: 12px; padding: 10px;
  }
  .stat-box span { display: block; font-size: 11px; color: var(--muted); }
  .stat-box strong { font-size: 18px; color: var(--gold); }
  .btn-row { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; }
  .btn {
    border: none; border-radius: 12px; padding: 12px 18px;
    font-size: 14px; font-weight: 700; cursor: pointer;
    background: linear-gradient(135deg, var(--accent), #4d7cff); color: #040711;
  }
  .btn.secondary {
    background: rgba(255,255,255,0.09); color: var(--text);
    border: 1px solid var(--border);
  }

  .drawer {
    position: fixed; inset: 0; z-index: 30;
    background: rgba(4, 7, 15, 0.93); backdrop-filter: blur(10px);
    display: flex; flex-direction: column; padding: 18px;
  }
  .drawer.hidden { display: none; }
  .drawer-head {
    display: flex; justify-content: space-between; align-items: center;
    max-width: 780px; width: 100%; margin: 0 auto 12px; gap: 10px; flex-wrap: wrap;
  }
  .tiers { display: flex; gap: 6px; flex-wrap: wrap; }
  .tier-btn {
    background: rgba(255,255,255,0.07); color: var(--text);
    border: 1px solid var(--border); border-radius: 8px;
    padding: 6px 10px; font-size: 12px; cursor: pointer;
  }
  .tier-btn.active { background: var(--accent); color: #040711; font-weight: 700; }
  .lvl-grid {
    max-width: 780px; width: 100%; margin: 0 auto;
    display: grid; grid-template-columns: repeat(auto-fill, minmax(66px, 1fr));
    gap: 8px; overflow-y: auto; padding-bottom: 24px;
  }
  .lvl-btn {
    border: 1px solid var(--border); border-radius: 10px;
    background: rgba(255,255,255,0.05); color: var(--text);
    padding: 8px 4px; cursor: pointer; text-align: center; font-size: 12px;
  }
  .lvl-btn.locked { opacity: 0.4; cursor: not-allowed; }
  .lvl-btn.boss { border-color: var(--accent2); }
  .lvl-btn .stars { color: var(--gold); font-size: 10px; display: block; margin-top: 2px; }

  .touch {
    position: fixed; bottom: 38px; left: 50%; transform: translateX(-50%);
    width: min(920px, calc(100% - 24px));
    display: none; justify-content: space-between; align-items: flex-end;
    z-index: 15; pointer-events: none;
  }
  .touch button {
    pointer-events: auto; width: 66px; height: 66px; border-radius: 18px;
    border: 1px solid var(--border); background: rgba(12,18,34,0.78);
    color: var(--text); font-size: 20px; font-weight: 700;
  }
  .touch-pair { display: flex; gap: 10px; }
  @media (pointer: coarse), (max-width: 720px) {
    .touch { display: flex; }
  }
</style>
<script src="https://unpkg.com/three@0.160.0/build/three.min.js"></script>
</head>
<body>
<div id="stage"></div>

<div class="hud">
  <div class="hud-group">
    <div class="pill">LVL <b id="hudLvl">1/100</b></div>
    <div class="pill gold">STARS <b id="hudStars">0/300</b></div>
    <div class="pill hp" id="hpPill">SHIELD <b id="hudHp">100%</b></div>
  </div>
  <div class="hud-group">
    <div class="pill">NITRO <b id="hudNitro">100%</b></div>
    <div class="pill">BIOME <b id="hudBiome">NEON</b></div>
    <div class="pill">MODE <b id="hudMode">3D</b></div>
  </div>
</div>

<div class="top-btns">
  <button class="icon-btn" id="openLevelsBtn">100 LVLS</button>
  <button class="icon-btn" id="soundBtn">SFX: ON</button>
  <button class="icon-btn" id="pauseBtn">PAUSE</button>
</div>

<div class="progress-wrap"><div class="progress-fill" id="progressBar"></div></div>

<div class="touch">
  <div class="touch-pair">
    <button id="btnLeft">◀</button>
    <button id="btnRight">▶</button>
  </div>
  <button id="btnNitro">⚡</button>
</div>

<div class="overlay" id="overlay">
  <div class="card">
    <h1 id="ovTitle">APEX 3D</h1>
    <div class="sub" id="ovSub">100 levels • Arrows/WASD to steer • Shift/Space for Nitro</div>
    <div class="stats-grid">
      <div class="stat-box"><span>UNLOCKED</span><strong id="ovUnlocked">1</strong></div>
      <div class="stat-box"><span>TOTAL STARS</span><strong id="ovStars">0</strong></div>
      <div class="stat-box"><span>BEST LVL</span><strong id="ovBest">1</strong></div>
    </div>
    <div class="btn-row">
      <button class="btn" id="startBtn">PLAY LEVEL 1</button>
      <button class="btn secondary" id="ovLevelsBtn">SELECT LEVEL</button>
    </div>
  </div>
</div>

<div class="drawer hidden" id="drawer">
  <div class="drawer-head">
    <h2 style="margin:0">Select Level (1–100)</h2>
    <div class="tiers" id="tiers"></div>
    <button class="icon-btn" id="closeDrawerBtn">CLOSE</button>
  </div>
  <div class="lvl-grid" id="lvlGrid"></div>
</div>

<script>
(() => {
  const SAVE_KEY = 'apex3d_save_v1';
  const BIOMES = [
    { name: 'NEON', sky: 0x090d1e, road: 0x151c33, stripe: 0x00f0ff, edge: 0xff2e93, pillar: 0x1c2b52 },
    { name: 'CANYON', sky: 0x261411, road: 0x3b241d, stripe: 0xffb703, edge: 0xfb5607, pillar: 0x5c2c1d },
    { name: 'CYBER', sky: 0x07171c, road: 0x102830, stripe: 0x2ee59d, edge: 0x00bbf9, pillar: 0x16424f },
    { name: 'ARCTIC', sky: 0x102038, road: 0x223654, stripe: 0xe0fbfc, edge: 0x72efdd, pillar: 0x3a5a85 },
    { name: 'LAVA', sky: 0x1c080c, road: 0x2e1218, stripe: 0xff5400, edge: 0xffbd00, pillar: 0x5e191f },
    { name: 'HYPER', sky: 0x120826, road: 0x221242, stripe: 0xf72585, edge: 0x4cc9f0, pillar: 0x3b1e75 },
  ];

  const defaultSave = () => ({ unlocked: 1, stars: {}, best: 1, sfx: true });
  let save = (() => {
    try { return { ...defaultSave(), ...JSON.parse(localStorage.getItem(SAVE_KEY) || '{}') }; }
    catch { return defaultSave(); }
  })();
  const persist = () => { try { localStorage.setItem(SAVE_KEY, JSON.stringify(save)); } catch {} };

  let audioCtx = null;
  function beep(freq, dur, type = 'sine', vol = 0.06) {
    if (!save.sfx) return;
    try {
      audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
      const o = audioCtx.createOscillator();
      const g = audioCtx.createGain();
      o.type = type; o.frequency.value = freq;
      g.gain.value = vol;
      o.connect(g); g.connect(audioCtx.destination);
      o.start();
      g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + dur);
      o.stop(audioCtx.currentTime + dur);
    } catch {}
  }

  function levelConfig(lvl) {
    const biome = BIOMES[Math.floor((lvl - 1) / 17) % BIOMES.length];
    const lanes = lvl >= 75 ? 5 : lvl >= 35 ? 4 : 3;
    const isBoss = lvl % 10 === 0;
    const targetDist = 2600 + lvl * 110 + (isBoss ? 900 : 0);
    const baseSpeed = 36 + lvl * 0.42 + (isBoss ? 7 : 0);
    const spawnInterval = Math.max(0.34, 1.05 - lvl * 0.0065);
    return { lvl, biome, lanes, isBoss, targetDist, baseSpeed, spawnInterval };
  }

  const state = {
    mode: 'menu',
    cfg: levelConfig(1),
    x: 0, hp: 100, nitro: 100, dist: 0, hits: 0, shake: 0,
    spawnTimer: 0.4,
    traffic: [], pickups: [],
    keys: { left: false, right: false, nitro: false }
  };

  // Setup Three.js with 2D fallback
  const stage = document.getElementById('stage');
  const hasThree = typeof THREE !== 'undefined';
  document.getElementById('hudMode').textContent = hasThree ? '3D' : '2D';

  let scene, camera, renderer, roadMesh, playerGroup, flameMesh, stripes = [], pillars = [];
  let fallbackCanvas, fallbackCtx;

  if (hasThree) {
    scene = new THREE.Scene();
    camera = new THREE.PerspectiveCamera(64, innerWidth / innerHeight, 0.1, 260);
    camera.position.set(0, 5.2, 10.5);
    camera.lookAt(0, 1.2, -14);

    renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(innerWidth, innerHeight);
    renderer.setPixelRatio(Math.min(devicePixelRatio || 1, 2));
    stage.appendChild(renderer.domElement);

    scene.add(new THREE.AmbientLight(0xffffff, 0.75));
    const dir = new THREE.DirectionalLight(0xffffff, 1.1);
    dir.position.set(10, 22, 12);
    scene.add(dir);

    roadMesh = new THREE.Mesh(
      new THREE.BoxGeometry(16, 0.4, 240),
      new THREE.MeshStandardMaterial({ color: 0x151c33, roughness: 0.7 })
    );
    roadMesh.position.set(0, -0.2, -95);
    scene.add(roadMesh);

    playerGroup = new THREE.Group();
    const body = new THREE.Mesh(
      new THREE.BoxGeometry(1.75, 0.75, 3.6),
      new THREE.MeshStandardMaterial({ color: 0x00f0ff, metalness: 0.5, roughness: 0.25 })
    );
    body.position.y = 0.6;
    playerGroup.add(body);

    const cabin = new THREE.Mesh(
      new THREE.BoxGeometry(1.3, 0.55, 1.7),
      new THREE.MeshStandardMaterial({ color: 0x090d1a, metalness: 0.8, roughness: 0.15 })
    );
    cabin.position.set(0, 1.15, -0.2);
    playerGroup.add(cabin);

    flameMesh = new THREE.Mesh(
      new THREE.ConeGeometry(0.32, 1.5, 8),
      new THREE.MeshBasicMaterial({ color: 0xff2e93 })
    );
    flameMesh.rotation.x = Math.PI / 2;
    flameMesh.position.set(0, 0.55, 2.4);
    flameMesh.visible = false;
    playerGroup.add(flameMesh);
    scene.add(playerGroup);

    for (let i = 0; i < 28; i++) {
      const m = new THREE.Mesh(
        new THREE.BoxGeometry(0.18, 0.04, 3.2),
        new THREE.MeshBasicMaterial({ color: 0x00f0ff })
      );
      m.position.set(0, 0.03, -i * 8);
      scene.add(m);
      stripes.push(m);
    }
    for (let i = 0; i < 24; i++) {
      const side = i % 2 === 0 ? -1 : 1;
      const p = new THREE.Mesh(
        new THREE.BoxGeometry(0.9, 6 + (i % 4) * 2.5, 0.9),
        new THREE.MeshStandardMaterial({ color: 0x1c2b52 })
      );
      p.position.set(side * 9.8, 3, -Math.floor(i / 2) * 18);
      scene.add(p);
      pillars.push(p);
    }
  } else {
    fallbackCanvas = document.createElement('canvas');
    fallbackCanvas.width = innerWidth; fallbackCanvas.height = innerHeight;
    fallbackCtx = fallbackCanvas.getContext('2d');
    stage.appendChild(fallbackCanvas);
  }

  function applyBiome() {
    const b = state.cfg.biome;
    if (!hasThree) return;
    scene.background = new THREE.Color(b.sky);
    scene.fog = new THREE.FogExp2(b.sky, 0.011);
    roadMesh.material.color.setHex(b.road);
    stripes.forEach(s => s.material.color.setHex(b.stripe));
    pillars.forEach(p => p.material.color.setHex(b.pillar));
  }

  function laneX(lanes, lane) {
    const roadW = 12.6;
    return -roadW / 2 + (roadW / lanes) * (lane + 0.5);
  }

  function clearEntities() {
    if (hasThree) {
      state.traffic.forEach(t => scene.remove(t.mesh));
      state.pickups.forEach(p => scene.remove(p.mesh));
    }
    state.traffic = [];
    state.pickups = [];
  }

  function startLevel(lvl) {
    lvl = Math.max(1, Math.min(100, lvl));
    clearEntities();
    state.cfg = levelConfig(lvl);
    state.mode = 'playing';
    state.x = 0; state.hp = 100; state.nitro = 100;
    state.dist = 0; state.hits = 0; state.shake = 0;
    state.spawnTimer = 0.4;
    applyBiome();
    document.getElementById('overlay').classList.add('hidden');
    document.getElementById('drawer').classList.add('hidden');
    beep(540, 0.12, 'triangle', 0.07);
    updateHud();
  }

  function spawnEntities() {
    const { lanes, baseSpeed, isBoss, lvl } = state.cfg;
    const lane = Math.floor(Math.random() * lanes);
    const x = laneX(lanes, lane);
    const z = -135;

    if (Math.random() < 0.18) {
      const type = Math.random() < 0.6 ? 'nitro' : 'shield';
      let mesh = null;
      if (hasThree) {
        mesh = new THREE.Mesh(
          new THREE.OctahedronGeometry(0.75, 0),
          new THREE.MeshStandardMaterial({ color: type === 'nitro' ? 0x00f0ff : 0x2ee59d, emissive: type === 'nitro' ? 0x005577 : 0x0b4f33 })
        );
        mesh.position.set(x, 1.0, z);
        scene.add(mesh);
      }
      state.pickups.push({ x, z, type, mesh });
      return;
    }

    const weaver = lvl >= 12 && Math.random() < (isBoss ? 0.55 : 0.25);
    const speed = baseSpeed * (0.48 + Math.random() * 0.26);
    const colorHex = isBoss ? 0xff2e93 : [0xff595e, 0xffca3a, 0x8ac926, 0x1982c4, 0xb5179e][lane % 5];
    let mesh = null;
    if (hasThree) {
      mesh = new THREE.Mesh(
        new THREE.BoxGeometry(1.75, 0.9, 3.6),
        new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.4 })
      );
      mesh.position.set(x, 0.65, z);
      scene.add(mesh);
    }
    state.traffic.push({ x, z, speed, weaver, dir: Math.random() < 0.5 ? -1 : 1, colorHex, mesh });
  }

  function totalStars() { return Object.values(save.stars).reduce((a, b) => a + b, 0); }

  function finishLevel(won) {
    state.mode = won ? 'win' : 'lose';
    const lvl = state.cfg.lvl;
    let earned = 0;
    if (won) {
      earned = state.hits === 0 ? 3 : state.hits <= 2 ? 2 : 1;
      save.stars[lvl] = Math.max(save.stars[lvl] || 0, earned);
      if (lvl >= save.unlocked && lvl < 100) save.unlocked = lvl + 1;
      save.best = Math.max(save.best, lvl);
      persist();
      beep(800, 0.22, 'triangle', 0.08);
    } else {
      beep(140, 0.35, 'sawtooth', 0.09);
    }
    document.getElementById('ovTitle').textContent = won ? `LEVEL ${lvl} CLEAR! ${'★'.repeat(earned)}` : 'SHIELD DEPLETED';
    document.getElementById('ovSub').textContent = won
      ? (lvl === 100 ? 'You beat all 100 levels of Apex 3D!' : `Biome: ${state.cfg.biome.name} • Hits: ${state.hits}`)
      : `Reached ${Math.round((state.dist / state.cfg.targetDist) * 100)}% of Level ${lvl}`;
    const btn = document.getElementById('startBtn');
    btn.textContent = won && lvl < 100 ? `NEXT LEVEL (${lvl + 1})` : `RETRY LEVEL ${lvl}`;
    btn.onclick = () => startLevel(won && lvl < 100 ? lvl + 1 : lvl);
    refreshStats();
    document.getElementById('overlay').classList.remove('hidden');
  }

  function refreshStats() {
    document.getElementById('ovUnlocked').textContent = save.unlocked;
    document.getElementById('ovStars').textContent = totalStars();
    document.getElementById('ovBest').textContent = save.best;
  }

  function updateHud() {
    const lvl = state.cfg.lvl;
    document.getElementById('hudLvl').textContent = `${lvl}/100`;
    document.getElementById('hudStars').textContent = `${totalStars()}/300`;
    document.getElementById('hudHp').textContent = `${Math.max(0, Math.round(state.hp))}%`;
    document.getElementById('hudNitro').textContent = `${Math.round(state.nitro)}%`;
    document.getElementById('hudBiome').textContent = state.cfg.biome.name + (state.cfg.isBoss ? '!' : '');
    document.getElementById('hpPill').classList.toggle('low', state.hp < 35);
    document.getElementById('progressBar').style.width = `${Math.min(100, (state.dist / state.cfg.targetDist) * 100)}%`;
  }

  function update(dt) {
    if (state.mode !== 'playing') return;
    const { lanes, baseSpeed, spawnInterval, targetDist } = state.cfg;
    const boosting = state.keys.nitro && state.nitro > 2;
    if (boosting) state.nitro = Math.max(0, state.nitro - 38 * dt);
    else state.nitro = Math.min(100, state.nitro + 12 * dt);

    const speed = baseSpeed * (boosting ? 1.45 : 1);
    state.dist += speed * dt * 2.2;
    state.shake = Math.max(0, state.shake - dt * 24);

    const steer = (state.keys.right ? 1 : 0) - (state.keys.left ? 1 : 0);
    state.x += steer * 13.5 * dt;
    state.x = Math.max(-6.4, Math.min(6.4, state.x));

    if (hasThree) {
      playerGroup.position.x = state.x;
      playerGroup.rotation.z = -steer * 0.14;
      flameMesh.visible = boosting;
      camera.fov += ((boosting ? 76 : 64) - camera.fov) * Math.min(1, dt * 8);
      camera.updateProjectionMatrix();
      camera.position.x = state.x * 0.65 + (Math.random() - 0.5) * state.shake * 0.08;
      camera.position.y = 5.2 + (Math.random() - 0.5) * state.shake * 0.08;

      stripes.forEach(s => {
        s.position.z += speed * dt;
        if (s.position.z > 14) s.position.z -= 224;
      });
      pillars.forEach(p => {
        p.position.z += speed * dt;
        if (p.position.z > 18) p.position.z -= 216;
      });
    }

    state.spawnTimer -= dt;
    if (state.spawnTimer <= 0) {
      spawnEntities();
      state.spawnTimer = spawnInterval * (0.75 + Math.random() * 0.5);
    }

    for (let i = state.traffic.length - 1; i >= 0; i--) {
      const t = state.traffic[i];
      t.z += (speed - t.speed * 0.45) * dt;
      if (t.weaver) {
        t.x += t.dir * 3.8 * dt;
        if (t.x < -6.2 || t.x > 6.2) t.dir *= -1;
      }
      if (t.mesh) { t.mesh.position.set(t.x, 0.65, t.z); }
      if (Math.abs(t.x - state.x) < 1.65 && Math.abs(t.z) < 3.1) {
        state.hp -= boosting ? 14 : 26;
        state.hits++; state.shake = 10;
        beep(170, 0.16, 'square', 0.08);
        if (t.mesh && hasThree) scene.remove(t.mesh);
        state.traffic.splice(i, 1);
        if (state.hp <= 0) { finishLevel(false); return; }
        continue;
      }
      if (t.z > 22) {
        if (t.mesh && hasThree) scene.remove(t.mesh);
        state.traffic.splice(i, 1);
      }
    }

    for (let i = state.pickups.length - 1; i >= 0; i--) {
      const p = state.pickups[i];
      p.z += speed * 0.75 * dt;
      if (p.mesh) { p.mesh.position.set(p.x, 1.0, p.z); p.mesh.rotation.y += dt * 3; }
      if (Math.abs(p.x - state.x) < 1.6 && Math.abs(p.z) < 2.6) {
        if (p.type === 'nitro') state.nitro = Math.min(100, state.nitro + 35);
        else state.hp = Math.min(100, state.hp + 25);
        beep(660, 0.1, 'sine', 0.06);
        if (p.mesh && hasThree) scene.remove(p.mesh);
        state.pickups.splice(i, 1);
        continue;
      }
      if (p.z > 20) {
        if (p.mesh && hasThree) scene.remove(p.mesh);
        state.pickups.splice(i, 1);
      }
    }

    updateHud();
    if (state.dist >= targetDist) finishLevel(true);
  }

  function render() {
    if (hasThree) {
      renderer.render(scene, camera);
      return;
    }
    const c = fallbackCtx, w = fallbackCanvas.width, h = fallbackCanvas.height;
    c.fillStyle = '#0b1020'; c.fillRect(0, 0, w, h);
    const px = w / 2 + (state.x / 7) * (w * 0.36);
    c.fillStyle = '#00f0ff'; c.fillRect(px - 22, h - 150, 44, 80);
    c.fillStyle = '#ff2e93';
    state.traffic.forEach(t => {
      const tx = w / 2 + (t.x / 7) * (w * 0.36);
      const ty = h - 150 + t.z * 5;
      c.fillRect(tx - 22, ty, 44, 80);
    });
  }

  // Drawer
  const drawer = document.getElementById('drawer');
  const lvlGrid = document.getElementById('lvlGrid');
  const tiersEl = document.getElementById('tiers');
  let activeTier = 0;

  function buildDrawer() {
    tiersEl.innerHTML = '';
    for (let t = 0; t < 5; t++) {
      const b = document.createElement('button');
      b.className = 'tier-btn' + (t === activeTier ? ' active' : '');
      b.textContent = `${t * 20 + 1}-${t * 20 + 20}`;
      b.onclick = () => { activeTier = t; buildDrawer(); };
      tiersEl.appendChild(b);
    }
    lvlGrid.innerHTML = '';
    for (let i = activeTier * 20 + 1; i <= activeTier * 20 + 20; i++) {
      const unlocked = i <= save.unlocked;
      const stars = save.stars[i] || 0;
      const btn = document.createElement('button');
      btn.className = 'lvl-btn' + (!unlocked ? ' locked' : '') + (i % 10 === 0 ? ' boss' : '');
      btn.innerHTML = `<b>${i}</b><span class="stars">${'★'.repeat(stars)}${'☆'.repeat(3 - stars)}</span>`;
      btn.disabled = !unlocked;
      btn.onclick = () => startLevel(i);
      lvlGrid.appendChild(btn);
    }
  }

  function openDrawer() {
    if (state.mode === 'playing') state.mode = 'paused';
    activeTier = Math.floor((save.unlocked - 1) / 20);
    buildDrawer();
    drawer.classList.remove('hidden');
  }

  window.addEventListener('resize', () => {
    if (hasThree) {
      camera.aspect = innerWidth / innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(innerWidth, innerHeight);
    } else {
      fallbackCanvas.width = innerWidth; fallbackCanvas.height = innerHeight;
    }
  });

  window.addEventListener('keydown', e => {
    if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') state.keys.left = true;
    if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') state.keys.right = true;
    if (e.key === 'Shift' || e.key === ' ') state.keys.nitro = true;
  });
  window.addEventListener('keyup', e => {
    if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') state.keys.left = false;
    if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') state.keys.right = false;
    if (e.key === 'Shift' || e.key === ' ') state.keys.nitro = false;
  });

  const bindHold = (id, key) => {
    const el = document.getElementById(id);
    const on = e => { e.preventDefault(); state.keys[key] = true; };
    const off = e => { e.preventDefault(); state.keys[key] = false; };
    el.addEventListener('pointerdown', on); el.addEventListener('pointerup', off);
    el.addEventListener('pointerleave', off); el.addEventListener('pointercancel', off);
  };
  bindHold('btnLeft', 'left'); bindHold('btnRight', 'right'); bindHold('btnNitro', 'nitro');

  document.getElementById('startBtn').onclick = () => startLevel(save.unlocked);
  document.getElementById('openLevelsBtn').onclick = openDrawer;
  document.getElementById('ovLevelsBtn').onclick = openDrawer;
  document.getElementById('closeDrawerBtn').onclick = () => {
    drawer.classList.add('hidden');
    if (state.mode === 'paused') state.mode = 'playing';
  };
  document.getElementById('soundBtn').onclick = e => {
    save.sfx = !save.sfx; persist();
    e.target.textContent = `SFX: ${save.sfx ? 'ON' : 'OFF'}`;
  };
  document.getElementById('pauseBtn').onclick = e => {
    if (state.mode === 'playing') { state.mode = 'paused'; e.target.textContent = 'RESUME'; }
    else if (state.mode === 'paused') { state.mode = 'playing'; e.target.textContent = 'PAUSE'; }
  };

  applyBiome();
  refreshStats();
  updateHud();
  let last = performance.now();
  function loop(now) {
    const dt = Math.min(0.05, (now - last) / 1000);
    last = now;
    update(dt);
    render();
    requestAnimationFrame(loop);
  }
  requestAnimationFrame(loop);
})();
</script>
</body>
</html>
