
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shadow Blade 3D v4 — Hit-Stop & Scoreboard</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #070b12;
      color: #e2e8f0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      overflow: hidden;
      user-select: none;
    }
    #toolbar {
      position: fixed;
      top: 14px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 20;
      display: flex;
      gap: 8px;
      align-items: center;
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid rgba(148, 163, 184, 0.25);
      padding: 6px 10px;
      border-radius: 10px;
      backdrop-filter: blur(8px);
    }
    button {
      background: #1e293b;
      color: #e2e8f0;
      border: 1px solid #334155;
      border-radius: 7px;
      padding: 5px 11px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }
    button:hover { background: #334155; }
    button.active { background: #0284c7; border-color: #38bdf8; color: #fff; }

    #hud {
      position: fixed;
      top: 60px;
      left: 16px;
      right: 16px;
      z-index: 15;
      display: flex;
      justify-content: space-between;
      pointer-events: none;
      gap: 16px;
    }
    .panel {
      background: rgba(15, 23, 42, 0.78);
      border: 1px solid rgba(148, 163, 184, 0.25);
      border-radius: 10px;
      padding: 9px 13px;
      min-width: 260px;
      backdrop-filter: blur(6px);
    }
    .label {
      font-size: 12px;
      font-weight: 700;
      margin-bottom: 5px;
      display: flex;
      justify-content: space-between;
    }
    .bar-bg {
      height: 11px;
      background: rgba(2, 6, 23, 0.9);
      border-radius: 6px;
      overflow: hidden;
      margin-bottom: 5px;
    }
    .bar-hp-p { height: 100%; width: 100%; background: #22c55e; }
    .bar-hp-e { height: 100%; width: 100%; background: #ef4444; }
    .bar-en   { height: 6px;  width: 100%; background: #38bdf8; border-radius: 4px; }
    .bar-en-2 { height: 6px;  width: 100%; background: #fb923c; border-radius: 4px; }
    .ult-ready {
      font-size: 11px;
      font-weight: 800;
      color: #38bdf8;
      margin-top: 4px;
      min-height: 14px;
    }
    .ult-ready.p2 { color: #fb923c; }
    .scores {
      margin-top: 4px;
      font-size: 11.5px;
      color: #cbd5e1;
      display: flex;
      justify-content: space-between;
      gap: 10px;
    }

    #split-divider {
      position: fixed;
      top: 0;
      bottom: 0;
      left: 50%;
      width: 2px;
      background: rgba(56, 189, 248, 0.55);
      z-index: 10;
      display: none;
      pointer-events: none;
    }
    #center-msg {
      position: fixed;
      inset: 0;
      z-index: 25;
      display: none;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      gap: 10px;
      background: rgba(2, 6, 23, 0.72);
      font-size: 36px;
      font-weight: 900;
      pointer-events: none;
      text-align: center;
    }
    #center-msg span { font-size: 15px; color: #cbd5e1; font-weight: 600; }
    #hint {
      position: fixed;
      bottom: 10px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 15;
      background: rgba(15, 23, 42, 0.82);
      border: 1px solid rgba(148, 163, 184, 0.2);
      padding: 6px 14px;
      border-radius: 8px;
      font-size: 12px;
      color: #cbd5e1;
      white-space: nowrap;
      pointer-events: none;
    }
  </style>
</head>
<body>
  <div id="toolbar">
    <button id="btn1p" class="active">1P vs AI</button>
    <button id="btn2p">2P Split</button>
    <button id="btnCam">Cam: Follow</button>
    <button id="btnSound">Sound: ON</button>
    <button id="btnRestart">Restart (R)</button>
    <button id="btnResetScores">Reset Scores</button>
  </div>

  <div id="hud">
    <div class="panel">
      <div class="label"><span id="p1Title">P1 NINJA</span><span id="waveText">WAVE 1</span></div>
      <div class="bar-bg"><div id="p1HpBar" class="bar-hp-p"></div></div>
      <div class="bar-en" id="p1EnBar"></div>
      <div class="ult-ready" id="p1UltText"></div>
      <div class="scores">
        <span id="scoreText">SCORE: 0</span>
        <span id="bestText">BEST: 0 (W1)</span>
      </div>
      <div id="comboText" style="font-size:11.5px;color:#fde047;font-weight:800;margin-top:2px;"></div>
    </div>
    <div class="panel">
      <div class="label"><span id="p2Title">RIVAL SAMURAI</span><span id="p2HpText">100</span></div>
      <div class="bar-bg"><div id="p2HpBar" class="bar-hp-e"></div></div>
      <div class="bar-en-2" id="p2EnBar"></div>
      <div class="ult-ready p2" id="p2UltText"></div>
      <div class="scores">
        <span id="duelWinsText"></span>
      </div>
    </div>
  </div>

  <div id="split-divider"></div>

  <div id="center-msg">
    <div id="msgTitle">DEFEATED</div>
    <span id="msgSub">Press R to Restart</span>
  </div>

  <div id="hint">
    <b>P1:</b> WASD • Jump: Space • Aim: Mouse • Slash: J/L-Click • Shuriken: K/R-Click • Dash: Shift • <b>Ult: Q</b> &nbsp;|&nbsp;
    <b>P2:</b> Arrows • Jump: Enter • Slash: Num1// • Shuriken: Num2/. • Dash: Num3 • <b>Ult: \</b>
  </div>

  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.169.0/build/three.module.js"
      }
    }
  </script>

  <script type="module">
    import * as THREE from "three";

    // --- Local Storage Scoreboard ---
    const SCORE_KEY = "shadow_blade_3d_scores_v1";
    function loadScores() {
      try {
        const parsed = JSON.parse(localStorage.getItem(SCORE_KEY) || "{}");
        return {
          bestScore: Number(parsed.bestScore) || 0,
          bestWave: Number(parsed.bestWave) || 1,
          p1Wins: Number(parsed.p1Wins) || 0,
          p2Wins: Number(parsed.p2Wins) || 0
        };
      } catch {
        return { bestScore: 0, bestWave: 1, p1Wins: 0, p2Wins: 0 };
      }
    }
    let records = loadScores();
    function saveScores() {
      try { localStorage.setItem(SCORE_KEY, JSON.stringify(records)); } catch {}
    }

    // --- Web Audio SFX ---
    let audioCtx = null;
    let soundEnabled = true;

    function ensureAudio() {
      if (!soundEnabled) return null;
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        if (AC) audioCtx = new AC();
      }
      if (audioCtx && audioCtx.state === "suspended") audioCtx.resume().catch(() => {});
      return audioCtx;
    }

    function playTone(freq, endFreq, dur, type = "triangle", gainVal = 0.09, pan = 0) {
      const actx = ensureAudio();
      if (!actx) return;
      const now = actx.currentTime;
      const osc = actx.createOscillator();
      const g = actx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, now);
      osc.frequency.exponentialRampToValueAtTime(Math.max(30, endFreq), now + dur);
      g.gain.setValueAtTime(gainVal, now);
      g.gain.exponentialRampToValueAtTime(0.001, now + dur);

      if (actx.createStereoPanner) {
        const panner = actx.createStereoPanner();
        panner.pan.value = Math.max(-1, Math.min(1, pan));
        osc.connect(g);
        g.connect(panner);
        panner.connect(actx.destination);
      } else {
        osc.connect(g);
        g.connect(actx.destination);
      }
      osc.start(now);
      osc.stop(now + dur);
    }

    const sfx = {
      jump: (pan) => playTone(250, 540, 0.1, "sine", 0.07, pan),
      slash: (pan) => playTone(560, 140, 0.1, "sawtooth", 0.075, pan),
      shuriken: (pan) => playTone(940, 420, 0.07, "square", 0.05, pan),
      dash: (pan) => playTone(380, 960, 0.11, "triangle", 0.08, pan),
      hit: (pan) => playTone(170, 52, 0.14, "sawtooth", 0.12, pan),
      ult: (pan) => {
        playTone(140, 520, 0.35, "sawtooth", 0.14, pan);
        playTone(720, 90, 0.5, "square", 0.1, pan);
      },
      ko: () => playTone(220, 42, 0.45, "sawtooth", 0.15, 0)
    };

    // --- Scene & Renderer ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x0b1020);
    scene.fog = new THREE.FogExp2(0x0b1020, 0.02);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setScissorTest(true);
    renderer.shadowMap.enabled = true;
    document.body.appendChild(renderer.domElement);

    const cam1 = new THREE.PerspectiveCamera(55, window.innerWidth / window.innerHeight, 0.1, 120);
    const cam2 = new THREE.PerspectiveCamera(55, window.innerWidth / 2 / window.innerHeight, 0.1, 120);

    // Lighting
    scene.add(new THREE.HemisphereLight(0x93c5fd, 0x1e1b4b, 0.95));
    const dirLight = new THREE.DirectionalLight(0xf8fafc, 1.8);
    dirLight.position.set(10, 18, 12);
    dirLight.castShadow = true;
    scene.add(dirLight);

    // Arena
    const arenaRadius = 13.5;
    const floor = new THREE.Mesh(
      new THREE.CylinderGeometry(arenaRadius, arenaRadius + 0.6, 1, 48),
      new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.8 })
    );
    floor.position.y = -0.5;
    floor.receiveShadow = true;
    scene.add(floor);

    const ring = new THREE.Mesh(
      new THREE.RingGeometry(arenaRadius - 0.35, arenaRadius, 48),
      new THREE.MeshBasicMaterial({ color: 0x38bdf8, side: THREE.DoubleSide })
    );
    ring.rotation.x = -Math.PI / 2;
    ring.position.y = 0.02;
    scene.add(ring);

    for (let i = 0; i < 8; i++) {
      const a = (i / 8) * Math.PI * 2;
      const p = new THREE.Mesh(
        new THREE.BoxGeometry(0.9, 5.5, 0.9),
        new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.7 })
      );
      p.position.set(Math.cos(a) * (arenaRadius + 1.4), 2.75, Math.sin(a) * (arenaRadius + 1.4));
      p.castShadow = true;
      scene.add(p);
    }

    const aimReticle = new THREE.Mesh(
      new THREE.RingGeometry(0.35, 0.58, 24),
      new THREE.MeshBasicMaterial({ color: 0x38bdf8, side: THREE.DoubleSide })
    );
    aimReticle.rotation.x = -Math.PI / 2;
    aimReticle.position.y = 0.05;
    scene.add(aimReticle);

    function createNinjaMesh(bodyColor, accentColor, isBoss = false) {
      const group = new THREE.Group();
      const s = isBoss ? 1.35 : 1;

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(1.1 * s, 1.5 * s, 0.7 * s),
        new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.5 })
      );
      body.position.y = 1.25 * s;
      body.castShadow = true;
      group.add(body);

      const head = new THREE.Mesh(
        new THREE.BoxGeometry(0.85 * s, 0.85 * s, 0.85 * s),
        new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.4 })
      );
      head.position.y = 2.45 * s;
      head.castShadow = true;
      group.add(head);

      const band = new THREE.Mesh(
        new THREE.BoxGeometry(0.92 * s, 0.18 * s, 0.92 * s),
        new THREE.MeshStandardMaterial({ color: accentColor, emissive: accentColor, emissiveIntensity: 0.35 })
      );
      band.position.y = 2.62 * s;
      group.add(band);

      const swordPivot = new THREE.Group();
      swordPivot.position.set(0.65 * s, 1.55 * s, 0.2 * s);
      const blade = new THREE.Mesh(
        new THREE.BoxGeometry(0.12 * s, 0.12 * s, 2.2 * s),
        new THREE.MeshStandardMaterial({ color: 0xe2e8f0, metalness: 0.85, roughness: 0.2 })
      );
      blade.position.z = 1.1 * s;
      swordPivot.add(blade);
      group.add(swordPivot);

      return { group, swordPivot };
    }

    // --- State & UI ---
    let mode = "1p";
    let camMode = "follow";
    let orbitYaw = 0, orbitPitch = 0.55, orbitDist = 16;
    let isDraggingOrbit = false;
    let lastMouse = { x: 0, y: 0 };

    const raycaster = new THREE.Raycaster();
    const pointerNDC = new THREE.Vector2();
    const groundPlane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0);
    const aimPoint = new THREE.Vector3(5, 0, 0);

    const btn1p = document.getElementById("btn1p");
    const btn2p = document.getElementById("btn2p");
    const btnCam = document.getElementById("btnCam");
    const btnSound = document.getElementById("btnSound");
    const btnRestart = document.getElementById("btnRestart");
    const btnResetScores = document.getElementById("btnResetScores");

    function syncButtons() {
      btn1p.classList.toggle("active", mode === "1p");
      btn2p.classList.toggle("active", mode === "2p");
      btnCam.textContent = `Cam: ${camMode === "follow" ? "Follow" : "Orbit"}`;
      btnSound.textContent = `Sound: ${soundEnabled ? "ON" : "OFF"}`;
      document.getElementById("split-divider").style.display = mode === "2p" ? "block" : "none";
      aimReticle.visible = mode === "1p";
    }

    function setMode(m) { mode = m; syncButtons(); resetGame(); }

    btn1p.onclick = () => setMode("1p");
    btn2p.onclick = () => setMode("2p");
    btnCam.onclick = () => { camMode = camMode === "follow" ? "orbit" : "follow"; syncButtons(); };
    btnSound.onclick = () => { soundEnabled = !soundEnabled; syncButtons(); };
    btnRestart.onclick = () => resetGame();
    btnResetScores.onclick = () => {
      records = { bestScore: 0, bestWave: 1, p1Wins: 0, p2Wins: 0 };
      saveScores();
      updateHUD();
    };

    const keys = {};
    window.addEventListener("keydown", (e) => {
      keys[e.code] = true;
      if (["Space", "ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight"].includes(e.code)) e.preventDefault();
      if (e.code === "KeyR") resetGame();
      if (e.code === "KeyM") setMode(mode === "1p" ? "2p" : "1p");
      if (e.code === "KeyC") { camMode = camMode === "follow" ? "orbit" : "follow"; syncButtons(); }
      if (e.code === "KeyN") { soundEnabled = !soundEnabled; syncButtons(); }
      if (gameOver) return;

      if (e.code === "Space") tryJump(p1);
      if (e.code === "KeyJ") trySlash(p1, p2);
      if (e.code === "KeyK") tryShuriken(p1);
      if (e.code === "ShiftLeft") tryDash(p1);
      if (e.code === "KeyQ") tryUltimate(p1, p2);

      if (mode === "2p") {
        if (e.code === "Enter" || e.code === "Numpad0") tryJump(p2);
        if (e.code === "Numpad1" || e.code === "Slash") trySlash(p2, p1);
        if (e.code === "Numpad2" || e.code === "Period") tryShuriken(p2);
        if (e.code === "Numpad3") tryDash(p2);
        if (e.code === "Backslash") tryUltimate(p2, p1);
      }
    });
    window.addEventListener("keyup", (e) => { keys[e.code] = false; });
    window.addEventListener("contextmenu", (e) => e.preventDefault());

    renderer.domElement.addEventListener("mousedown", (e) => {
      lastMouse = { x: e.clientX, y: e.clientY };
      if (camMode === "orbit" && e.button === 1) { isDraggingOrbit = true; return; }
      if (gameOver || mode !== "1p") return;
      if (e.button === 0) trySlash(p1, p2);
      if (e.button === 2) tryShuriken(p1);
    });
    window.addEventListener("mouseup", () => { isDraggingOrbit = false; });
    window.addEventListener("mousemove", (e) => {
      if (isDraggingOrbit) {
        orbitYaw -= (e.clientX - lastMouse.x) * 0.008;
        orbitPitch = Math.max(0.2, Math.min(1.25, orbitPitch + (e.clientY - lastMouse.y) * 0.006));
      }
      lastMouse = { x: e.clientX, y: e.clientY };
      pointerNDC.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointerNDC.y = -(e.clientY / window.innerHeight) * 2 + 1;
    });
    window.addEventListener("wheel", (e) => {
      if (camMode === "orbit") orbitDist = Math.max(8, Math.min(28, orbitDist + e.deltaY * 0.01));
    }, { passive: true });

    let p1, p2, projectiles, slashes, shockwaves, wave, score, gameOver, combo, comboTimer, shake, hitStop;

    function makeFighter(slot, waveNum = 1) {
      const isP1 = slot === 1;
      const isBoss = !isP1 && mode === "1p" && waveNum % 3 === 0;
      const meshData = createNinjaMesh(
        isP1 ? 0x1e293b : (isBoss ? 0x4c0519 : 0x7f1d1d),
        isP1 ? 0x38bdf8 : (isBoss ? 0xf43f5e : 0xf97316),
        isBoss
      );
      scene.add(meshData.group);
      const hp = isP1 ? 120 : (mode === "2p" ? 120 : (isBoss ? 200 + (waveNum - 3) * 25 : 85 + (waveNum - 1) * 14));
      return {
        slot, isP1, isBoss, ...meshData,
        pos: new THREE.Vector3(isP1 ? -5 : 5, 0, 0),
        vel: new THREE.Vector3(),
        yaw: isP1 ? Math.PI / 2 : -Math.PI / 2,
        hp, maxHp: hp, energy: 40, jumps: 2,
        slashTimer: 0, slashCd: 0, shurikenCd: 0, dashTimer: 0, dashCd: 0, invuln: 0,
        aiTimer: 0, aiMode: "chase"
      };
    }

    function clearEntities() {
      if (p1) scene.remove(p1.group);
      if (p2) scene.remove(p2.group);
      (projectiles || []).forEach((p) => scene.remove(p.mesh));
      (slashes || []).forEach((s) => scene.remove(s.mesh));
      (shockwaves || []).forEach((w) => scene.remove(w.mesh));
    }

    function resetGame() {
      clearEntities();
      wave = 1; score = 0; combo = 0; comboTimer = 0; shake = 0; hitStop = 0; gameOver = false;
      projectiles = []; slashes = []; shockwaves = [];
      p1 = makeFighter(1, wave);
      p2 = makeFighter(2, wave);
      document.getElementById("center-msg").style.display = "none";
      syncButtons();
      updateHUD();
    }

    resetGame();

    const panOf = (f) => (f.pos.x / arenaRadius) * 0.8;

    function triggerHitStop(duration) {
      hitStop = Math.max(hitStop, duration);
    }

    function tryJump(f) {
      if (f.jumps > 0) { f.vel.y = 11.5; f.jumps--; sfx.jump(panOf(f)); }
    }
    function tryDash(f) {
      if (f.dashCd > 0 || f.energy < 25) return;
      f.energy -= 25; f.dashTimer = 0.16; f.dashCd = 0.75; f.invuln = 0.25;
      const dir = new THREE.Vector3(Math.sin(f.yaw), 0, Math.cos(f.yaw));
      f.vel.x = dir.x * 26; f.vel.z = dir.z * 26;
      sfx.dash(panOf(f));
    }
    function trySlash(attacker, defender) {
      if (attacker.slashCd > 0) return;
      attacker.slashTimer = 0.18;
      attacker.slashCd = attacker.isBoss ? 0.52 : 0.38;
      sfx.slash(panOf(attacker));

      const arc = new THREE.Mesh(
        new THREE.TorusGeometry(attacker.isBoss ? 2.1 : 1.55, 0.12, 8, 18, Math.PI * 0.9),
        new THREE.MeshBasicMaterial({ color: attacker.isP1 ? 0x7dd3fc : 0xfb7185 })
      );
      arc.position.copy(attacker.pos).add(new THREE.Vector3(0, 1.5, 0));
      arc.rotation.y = attacker.yaw - Math.PI / 2;
      arc.rotation.x = Math.PI / 2;
      scene.add(arc);
      slashes.push({ mesh: arc, life: 0.16 });

      const forward = new THREE.Vector3(Math.sin(attacker.yaw), 0, Math.cos(attacker.yaw));
      const toDef = defender.pos.clone().sub(attacker.pos);
      const dist = toDef.length();
      toDef.y = 0; toDef.normalize();
      if (dist < (attacker.isBoss ? 4.2 : 3.2) && forward.dot(toDef) > 0.2 && Math.abs(attacker.pos.y - defender.pos.y) < 2.4) {
        damageFighter(attacker, defender, attacker.isBoss ? 22 : (attacker.isP1 ? 16 : 11), forward.multiplyScalar(attacker.isBoss ? 12 : 8), 0.065);
      }
    }
    function tryShuriken(f) {
      if (f.shurikenCd > 0 || f.energy < 18) return;
      f.energy -= 18; f.shurikenCd = f.isBoss ? 0.75 : 0.48;
      sfx.shuriken(panOf(f));

      const forward = new THREE.Vector3(Math.sin(f.yaw), 0, Math.cos(f.yaw));
      const angles = f.isBoss ? [-0.22, 0, 0.22] : [0];
      angles.forEach((a) => {
        const dir = forward.clone().applyAxisAngle(new THREE.Vector3(0, 1, 0), a);
        const mesh = new THREE.Mesh(
          new THREE.OctahedronGeometry(0.32, 0),
          new THREE.MeshStandardMaterial({ color: f.isP1 ? 0xe0f2fe : 0xfda4af, emissive: 0x38bdf8, emissiveIntensity: 0.2 })
        );
        mesh.position.copy(f.pos).add(new THREE.Vector3(0, 1.5, 0)).addScaledVector(dir, 1.3);
        scene.add(mesh);
        projectiles.push({ mesh, vel: dir.multiplyScalar(22), owner: f.slot, dmg: f.isBoss ? 14 : (f.isP1 ? 11 : 8), life: 1.8 });
      });
    }

    function tryUltimate(attacker, defender) {
      if (attacker.energy < 100) return;
      attacker.energy = 0;
      attacker.invuln = 0.55;
      sfx.ult(panOf(attacker));
      shake = Math.max(shake, 0.75);
      triggerHitStop(0.11);

      const color = attacker.isP1 ? 0x38bdf8 : 0xfb923c;
      const ringGeo = new THREE.TorusGeometry(1.1, 0.26, 12, 42);
      const ringMat = new THREE.MeshBasicMaterial({ color, transparent: true, opacity: 0.95 });
      const waveMesh = new THREE.Mesh(ringGeo, ringMat);
      waveMesh.rotation.x = Math.PI / 2;
      waveMesh.position.set(attacker.pos.x, 0.85, attacker.pos.z);
      scene.add(waveMesh);
      shockwaves.push({ mesh: waveMesh, owner: attacker.slot, radius: 1.1, maxRadius: 8.5, life: 0.55, hitDone: false });
    }

    function damageFighter(attacker, defender, amount, knock, freeze = 0.045) {
      if (defender.invuln > 0) return;
      defender.hp = Math.max(0, defender.hp - amount);
      defender.invuln = 0.22;
      defender.vel.x += knock.x; defender.vel.z += knock.z;
      shake = Math.max(shake, attacker && attacker.isBoss ? 0.45 : 0.22);
      triggerHitStop(freeze);
      sfx.hit(panOf(defender));
      if (attacker && attacker.isP1) {
        combo++;
        comboTimer = 2.2;
        attacker.energy = Math.min(100, attacker.energy + 12);
        score += amount * 10 * Math.max(1, combo);
        if (score > records.bestScore) records.bestScore = score;
        if (wave > records.bestWave) records.bestWave = wave;
        saveScores();
      }
    }

    function updateMove(f, dt, up, down, left, right, faceMouse = false) {
      if (f.dashTimer > 0) return;
      let mx = 0, mz = 0;
      if (keys[up]) mz -= 1;
      if (keys[down]) mz += 1;
      if (keys[left]) mx -= 1;
      if (keys[right]) mx += 1;

      if (mx !== 0 || mz !== 0) {
        const dir = new THREE.Vector3(mx, 0, mz).normalize();
        f.vel.x = THREE.MathUtils.lerp(f.vel.x, dir.x * 8.4, dt * 14);
        f.vel.z = THREE.MathUtils.lerp(f.vel.z, dir.z * 8.4, dt * 14);
        if (!faceMouse) f.yaw = Math.atan2(dir.x, dir.z);
      } else {
        f.vel.x *= Math.pow(0.02, dt);
        f.vel.z *= Math.pow(0.02, dt);
      }

      if (faceMouse && mode === "1p") {
        raycaster.setFromCamera(pointerNDC, cam1);
        if (raycaster.ray.intersectPlane(groundPlane, aimPoint)) {
          aimReticle.position.set(aimPoint.x, 0.05, aimPoint.z);
          const dx = aimPoint.x - f.pos.x;
          const dz = aimPoint.z - f.pos.z;
          if (dx * dx + dz * dz > 0.2) f.yaw = Math.atan2(dx, dz);
        }
      }
    }

    function updateAI(dt) {
      const toP = p1.pos.clone().sub(p2.pos);
      const dist = toP.length();
      p2.yaw = Math.atan2(toP.x, toP.z);
      p2.aiTimer -= dt;
      if (p2.aiTimer <= 0) {
        p2.aiTimer = p2.isBoss ? 0.35 : 0.55;
        if (p2.energy >= 100 && dist < 7.5) p2.aiMode = "ult";
        else if (dist < (p2.isBoss ? 3.9 : 3.0)) p2.aiMode = "slash";
        else if (dist < 10 && Math.random() < 0.42) p2.aiMode = "shuriken";
        else p2.aiMode = "chase";
      }
      if (p2.dashTimer <= 0) {
        if (p2.aiMode === "ult") { tryUltimate(p2, p1); p2.aiMode = "chase"; }
        else if (p2.aiMode === "chase") {
          const dir = toP.clone().setY(0).normalize();
          const sp = p2.isBoss ? 5.2 : 5.8 + wave * 0.25;
          p2.vel.x = THREE.MathUtils.lerp(p2.vel.x, dir.x * sp, dt * 8);
          p2.vel.z = THREE.MathUtils.lerp(p2.vel.z, dir.z * sp, dt * 8);
        } else if (p2.aiMode === "slash") { trySlash(p2, p1); p2.aiMode = "chase"; }
        else if (p2.aiMode === "shuriken") { tryShuriken(p2); p2.aiMode = "chase"; }
      }
    }

    function stepFighter(f, dt) {
      f.pos.addScaledVector(f.vel, dt);
      f.vel.y -= 28 * dt;
      if (f.pos.y <= 0) { f.pos.y = 0; f.vel.y = 0; f.jumps = 2; }
      const r = Math.hypot(f.pos.x, f.pos.z);
      const maxR = arenaRadius - 1.1;
      if (r > maxR) { f.pos.x = (f.pos.x / r) * maxR; f.pos.z = (f.pos.z / r) * maxR; }
      f.energy = Math.min(100, f.energy + 18 * dt);
      ["slashTimer", "slashCd", "shurikenCd", "dashTimer", "dashCd", "invuln"].forEach((k) => { f[k] = Math.max(0, f[k] - dt); });
      f.group.position.copy(f.pos);
      f.group.rotation.y = f.yaw;
      f.swordPivot.rotation.x = f.slashTimer > 0 ? 1.35 : -0.35;
    }

    function updateHUD() {
      document.getElementById("p1HpBar").style.width = `${(p1.hp / p1.maxHp) * 100}%`;
      document.getElementById("p1EnBar").style.width = `${p1.energy}%`;
      document.getElementById("p2HpBar").style.width = `${(p2.hp / p2.maxHp) * 100}%`;
      document.getElementById("p2EnBar").style.width = `${p2.energy}%`;
      document.getElementById("waveText").textContent = mode === "1p" ? (p2.isBoss ? `BOSS WAVE ${wave}` : `WAVE ${wave}`) : "2P DUEL";
      document.getElementById("p2Title").textContent = mode === "2p" ? "P2 NINJA" : (p2.isBoss ? "BOSS: SHOGUN" : "RIVAL SAMURAI");
      document.getElementById("p2HpText").textContent = `${p2.hp}`;
      document.getElementById("p1UltText").textContent = p1.energy >= 100 ? "SHADOW-WAVE READY! (Press Q)" : "";
      document.getElementById("p2UltText").textContent = mode === "2p" && p2.energy >= 100 ? "SHADOW-WAVE READY! (Press \\)" : "";
      document.getElementById("scoreText").textContent = `SCORE: ${score}`;
      document.getElementById("bestText").textContent = `BEST: ${records.bestScore} (W${records.bestWave})`;
      document.getElementById("duelWinsText").textContent = mode === "2p" ? `WINS — P1: ${records.p1Wins} | P2: ${records.p2Wins}` : "";
      document.getElementById("comboText").textContent = combo > 1 ? `${combo}x COMBO!` : "";
    }

    function positionCamera(cam, targetFighter, dt) {
      let desired;
      if (camMode === "orbit") {
        desired = new THREE.Vector3(
          targetFighter.pos.x + Math.sin(orbitYaw) * Math.cos(orbitPitch) * orbitDist,
          targetFighter.pos.y + Math.sin(orbitPitch) * orbitDist,
          targetFighter.pos.z + Math.cos(orbitYaw) * Math.cos(orbitPitch) * orbitDist
        );
      } else {
        desired = targetFighter.pos.clone().add(new THREE.Vector3(0, 9.2, 13.5));
      }
      cam.position.lerp(desired, dt * 6);
      if (shake > 0.01) {
        cam.position.x += (Math.random() - 0.5) * shake;
        cam.position.y += (Math.random() - 0.5) * shake;
      }
      cam.lookAt(targetFighter.pos.clone().add(new THREE.Vector3(0, 1.4, 0)));
    }

    const clock = new THREE.Clock();
    function animate() {
      requestAnimationFrame(animate);
      const rawDt = Math.min(clock.getDelta(), 0.05);

      if (hitStop > 0) {
        hitStop = Math.max(0, hitStop - rawDt);
      } else {
        const dt = rawDt;
        if (!gameOver) {
          updateMove(p1, dt, "KeyW", "KeyS", "KeyA", "KeyD", true);
          if (mode === "2p") updateMove(p2, dt, "ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", false);
          else updateAI(dt);

          stepFighter(p1, dt);
          stepFighter(p2, dt);

          if (comboTimer > 0) { comboTimer -= dt; if (comboTimer <= 0) combo = 0; }

          for (let i = projectiles.length - 1; i >= 0; i--) {
            const p = projectiles[i];
            p.mesh.position.addScaledVector(p.vel, dt);
            p.mesh.rotation.y += 16 * dt;
            p.life -= dt;
            const target = p.owner === 1 ? p2 : p1;
            if (p.mesh.position.distanceTo(target.pos.clone().add(new THREE.Vector3(0, 1.4, 0))) < (target.isBoss ? 1.7 : 1.25)) {
              damageFighter(p.owner === 1 ? p1 : p2, target, p.dmg, p.vel.clone().normalize().multiplyScalar(6), 0.04);
              scene.remove(p.mesh); projectiles.splice(i, 1); continue;
            }
            if (p.life <= 0) { scene.remove(p.mesh); projectiles.splice(i, 1); }
          }

          for (let i = shockwaves.length - 1; i >= 0; i--) {
            const w = shockwaves[i];
            w.life -= dt;
            const progress = 1 - Math.max(0, w.life / 0.55);
            const scale = 1 + progress * w.maxRadius;
            w.mesh.scale.set(scale, scale, 1);
            w.mesh.material.opacity = Math.max(0, 1 - progress);

            if (!w.hitDone) {
              const attacker = w.owner === 1 ? p1 : p2;
              const defender = w.owner === 1 ? p2 : p1;
              const dist = Math.hypot(defender.pos.x - w.mesh.position.x, defender.pos.z - w.mesh.position.z);
              if (dist <= scale * 1.15) {
                const push = defender.pos.clone().sub(w.mesh.position).setY(0).normalize().multiplyScalar(18);
                damageFighter(attacker, defender, 36, push, 0.11);
                w.hitDone = true;
              }
            }
            if (w.life <= 0) { scene.remove(w.mesh); shockwaves.splice(i, 1); }
          }

          if (mode === "1p") {
            if (p2.hp <= 0) {
              sfx.ko();
              score += p2.isBoss ? 600 : 200;
              if (score > records.bestScore) records.bestScore = score;
              scene.remove(p2.group); wave++;
              if (wave > records.bestWave) records.bestWave = wave;
              saveScores();
              p2 = makeFighter(2, wave);
              p1.hp = Math.min(p1.maxHp, p1.hp + 30);
            }
            if (p1.hp <= 0) {
              sfx.ko(); gameOver = true;
              if (score > records.bestScore) records.bestScore = score;
              if (wave > records.bestWave) records.bestWave = wave;
              saveScores();
              document.getElementById("msgTitle").textContent = `DEFEATED ON WAVE ${wave}`;
              document.getElementById("msgSub").textContent = `Score: ${score} • Best: ${records.bestScore} (W${records.bestWave}) — Press R`;
              document.getElementById("center-msg").style.display = "flex";
            }
          } else if (p1.hp <= 0 || p2.hp <= 0) {
            sfx.ko(); gameOver = true;
            const p1Won = p1.hp > 0;
            if (p1Won) records.p1Wins++; else records.p2Wins++;
            saveScores();
            document.getElementById("msgTitle").textContent = p1Won ? "PLAYER 1 WINS!" : "PLAYER 2 WINS!";
            document.getElementById("msgSub").textContent = `Total Wins — P1: ${records.p1Wins} | P2: ${records.p2Wins} — Press R`;
            document.getElementById("center-msg").style.display = "flex";
          }
        }

        for (let i = slashes.length - 1; i >= 0; i--) {
          slashes[i].life -= dt; slashes[i].mesh.scale.multiplyScalar(1.06);
          if (slashes[i].life <= 0) { scene.remove(slashes[i].mesh); slashes.splice(i, 1); }
        }
        if (shake > 0.01) shake *= Math.pow(0.03, dt);
      }

      const w = window.innerWidth, h = window.innerHeight;
      if (mode === "2p") {
        const hw = Math.floor(w / 2);
        cam1.aspect = hw / h; cam1.updateProjectionMatrix();
        cam2.aspect = (w - hw) / h; cam2.updateProjectionMatrix();
        positionCamera(cam1, p1, rawDt);
        positionCamera(cam2, p2, rawDt);

        renderer.setViewport(0, 0, hw, h);
        renderer.setScissor(0, 0, hw, h);
        renderer.render(scene, cam1);

        renderer.setViewport(hw, 0, w - hw, h);
        renderer.setScissor(hw, 0, w - hw, h);
        renderer.render(scene, cam2);
      } else {
        cam1.aspect = w / h; cam1.updateProjectionMatrix();
        positionCamera(cam1, p1, rawDt);
        renderer.setViewport(0, 0, w, h);
        renderer.setScissor(0, 0, w, h);
        renderer.render(scene, cam1);
      }

      updateHUD();
    }

    window.addEventListener("resize", () => { renderer.setSize(window.innerWidth, window.innerHeight); });
    animate();
  </script>
</body>
</html>
