
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NEON DODGE</title>
<style>
* { box-sizing: border-box; }
:root { color-scheme: dark; }

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px 12px;
  color: #eaf5ff;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
  background:
    radial-gradient(ellipse at 50% 0%, rgba(48,76,156,.34), transparent 55%),
    radial-gradient(ellipse at 10% 90%, rgba(126,46,179,.18), transparent 45%),
    #050713;
}

#game { width: min(1000px, 100vw); padding: 16px; }

h1 {
  margin: 0 0 18px;
  text-align: center;
  color: #e8f7ff;
  font-size: clamp(25px, 4vw, 38px);
  font-weight: 900;
  letter-spacing: .22em;
  text-shadow: 0 0 10px #55cfff, 0 0 30px rgba(65,125,255,.65);
}

#hud {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  padding: 13px;
  margin-bottom: 12px;
  border: 1px solid rgba(112,174,255,.35);
  border-radius: 14px;
  background: linear-gradient(135deg, rgba(19,31,65,.94), rgba(10,16,38,.94));
  box-shadow: 0 8px 30px rgba(0,0,0,.28), inset 0 1px rgba(255,255,255,.06);
}

#hud span {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 5px 9px;
  color: #8fa9d7;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: .16em;
}

#hud b {
  color: #f0f7ff;
  font-size: clamp(14px, 2vw, 18px);
  letter-spacing: .04em;
}

#hud span:last-child b {
  color: #ffd77a;
  text-shadow: 0 0 12px rgba(255,193,82,.5);
}

canvas {
  display: block;
  width: 100%;
  height: auto;
  border: 1px solid rgba(103,174,255,.7);
  border-radius: 12px;
  background: #080d22;
  box-shadow: 0 0 0 4px rgba(45,82,155,.13), 0 18px 55px rgba(0,0,0,.55), 0 0 35px rgba(53,125,255,.15);
}

#status {
  margin-top: 12px;
  text-align: center;
  padding: 11px 14px;
  border-radius: 10px;
  color: #a9c8ee;
  background: rgba(17,27,57,.72);
  border: 1px solid rgba(105,153,220,.2);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: .12em;
}

#overlay {
  position: fixed;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 5;
  padding: 18px;
  background: rgba(3,6,18,.78);
  backdrop-filter: blur(12px);
}

.panel {
  width: min(440px, 92vw);
  text-align: center;
  padding: 36px 32px;
  border: 1px solid rgba(120,192,255,.55);
  border-radius: 22px;
  background: linear-gradient(145deg, rgba(22,36,78,.98), rgba(9,14,35,.98));
  box-shadow: 0 25px 90px rgba(0,0,0,.65), 0 0 45px rgba(67,133,255,.2), inset 0 1px rgba(255,255,255,.1);
}

.panel h1 { margin-bottom: 16px; }
.panel p { color: #d2e5ff; line-height: 1.8; }

button {
  margin-top: 10px;
  padding: 14px 32px;
  border: 0;
  border-radius: 10px;
  cursor: pointer;
  color: #071426;
  font-size: 14px;
  font-weight: 900;
  letter-spacing: .14em;
  background: linear-gradient(135deg, #8df4ff, #6b9dff);
  box-shadow: 0 6px 24px rgba(78,174,255,.35), inset 0 1px rgba(255,255,255,.8);
  transition: transform .18s ease, filter .18s ease, box-shadow .18s ease;
}

button:hover {
  transform: translateY(-2px);
  filter: brightness(1.12);
  box-shadow: 0 10px 30px rgba(78,174,255,.48);
}

button:active { transform: translateY(1px) scale(.98); }

.small {
  color: #9db7df !important;
  font-size: 12px;
  line-height: 1.9;
}

@media (max-width: 560px) {
  #game { padding: 5px; }
  #hud { grid-template-columns: repeat(2, 1fr); gap: 4px; padding: 8px; }
  #hud span { padding: 5px; }
  .panel { padding: 28px 20px; }
}
</style>
</head>

<body>
<div id="game">
  <h1>NEON DODGE</h1>

  <div id="hud">
    <span>TIME <b id="time">03:00</b></span>
    <span>ITEM <b id="item">NONE</b></span>
    <span>LEVEL <b id="level">1</b></span>
    <span>SCORE <b id="score">0</b></span>
  </div>

  <canvas id="canvas" width="960" height="600"></canvas>

  <div id="status">WASD / ARROW KEYS : MOVE | SURVIVE 180 SECONDS</div>
</div>

<div id="overlay">
  <div class="panel">
    <h1 id="title">NEON DODGE</h1>
    <p id="message">3분 동안 살아남아라!</p>
    <p class="small">
      WASD 또는 방향키 : 이동<br>
      화면 사방에서 날아오는 투사체를 피하세요.<br>
      아이템을 획득하면 특별한 능력을 얻습니다.<br><br>
      한 번 맞으면 게임 오버!
    </p>
    <button id="start">GAME START</button>
  </div>
</div>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

ctx.imageSmoothingEnabled = true;

const W = canvas.width;
const H = canvas.height;
const $ = id => document.getElementById(id);

const keys = {};

let running = false;
let lastTime = 0;
let elapsed = 0;
let score = 0;

let projectiles = [];
let particles = [];
let item = null;

let itemTimer = 0;
let spawnTimer = 0;

const player = {
  x: W / 2,
  y: H / 2,
  size: 16,
  speed: 230,
  effect: null,
  effectTime: 0,
  shield: false
};

const itemTypes = [
  { name: "SPEED UP", color: "#50d9ff", duration: 5 },
  { name: "SHIELD", color: "#66f4a0", duration: 0 },
  { name: "SLOW", color: "#c18aff", duration: 5 },
  { name: "FREEZE", color: "#e4f7ff", duration: 3 }
];

function startGame() {
  elapsed = 0;
  score = 0;
  projectiles = [];
  particles = [];
  item = null;
  itemTimer = 3;
  spawnTimer = 0;

  player.x = W / 2;
  player.y = H / 2;
  player.effect = null;
  player.effectTime = 0;
  player.shield = false;

  Object.keys(keys).forEach(k => keys[k] = false);

  $("title").textContent = "NEON DODGE";
  $("start").textContent = "RESTART";

  running = true;
  lastTime = performance.now();

  $("overlay").style.display = "none";
  requestAnimationFrame(loop);
}

function finishGame(win) {
  if (!running) return;

  running = false;

  $("title").textContent = win ? "VICTORY!" : "GAME OVER";

  $("message").textContent = win
    ? "180초 생존 성공! SCORE: " + Math.floor(score)
    : "투사체에 맞았습니다! SCORE: " + Math.floor(score);

  $("start").textContent = "RESTART";
  $("overlay").style.display = "flex";

  Object.keys(keys).forEach(k => keys[k] = false);
}

function getDifficulty() {
  return Math.min(6, 1 + Math.floor(elapsed / 30));
}

function spawnProjectile() {
  const side = Math.floor(Math.random() * 4);
  let x, y;

  if (side === 0) {
    x = Math.random() * W;
    y = -12;
  } else if (side === 1) {
    x = W + 12;
    y = Math.random() * H;
  } else if (side === 2) {
    x = Math.random() * W;
    y = H + 12;
  } else {
    x = -12;
    y = Math.random() * H;
  }

  const dx = player.x - x;
  const dy = player.y - y;
  const angle = Math.atan2(dy, dx);
  const speed = 135 + getDifficulty() * 25;

  projectiles.push({
    x, y,
    vx: Math.cos(angle) * speed,
    vy: Math.sin(angle) * speed,
    radius: 6,
    color: "#ffcb69"
  });
}

function spawnItem() {
  if (item || player.effect || player.shield) return;

  const type = itemTypes[Math.floor(Math.random() * itemTypes.length)];

  item = {
    x: 45 + Math.random() * (W - 90),
    y: 45 + Math.random() * (H - 90),
    ...type
  };
}

function collectItem() {
  if (!item || player.effect || player.shield) return;

  const dx = player.x - item.x;
  const dy = player.y - item.y;

  if (Math.hypot(dx, dy) < 23) {
    player.effect = item.name;
    player.effectTime = item.duration;
    score += 100;

    if (item.name === "SHIELD") {
      player.shield = true;
    }

    item = null;
    burst(player.x, player.y, "#c9f4a0");
  }
}

function burst(x, y, color) {
  for (let i = 0; i < 12; i++) {
    particles.push({
      x, y,
      vx: (Math.random() - .5) * 130,
      vy: (Math.random() - .5) * 130,
      life: .5,
      color
    });
  }
}

function update(dt) {
  elapsed += dt;
  score += dt * 10;

  if (elapsed >= 180) {
    elapsed = 180;
    finishGame(true);
    return;
  }

  // 플레이어 이동
  let dx = 0;
  let dy = 0;

  if (keys["w"] || keys["arrowup"]) dy--;
  if (keys["s"] || keys["arrowdown"]) dy++;
  if (keys["a"] || keys["arrowleft"]) dx--;
  if (keys["d"] || keys["arrowright"]) dx++;

  if (dx && dy) {
    dx *= Math.SQRT1_2;
    dy *= Math.SQRT1_2;
  }

  let speed = player.speed;

  if (player.effect === "SPEED UP") {
    speed *= 1.5;
  }

  player.x += dx * speed * dt;
  player.y += dy * speed * dt;

  player.x = Math.max(12, Math.min(W - 12, player.x));
  player.y = Math.max(12, Math.min(H - 12, player.y));

  // 아이템 효과
  if (player.effect && player.effect !== "SHIELD") {
    player.effectTime -= dt;

    if (player.effectTime <= 0) {
      player.effect = null;
      player.effectTime = 0;
    }
  }

  // 투사체 생성
  spawnTimer -= dt;

  const difficulty = getDifficulty();
  const intervals = [0.65, 0.50, 0.40, 0.32, 0.27, 0.22];
  const interval = intervals[difficulty - 1];

  if (spawnTimer <= 0) {
    spawnProjectile();
    spawnTimer = interval;
  }

  // 아이템 생성
  itemTimer -= dt;

  if (
    itemTimer <= 0 &&
    !item &&
    !player.effect &&
    !player.shield
  ) {
    spawnItem();
    itemTimer = 7 + Math.random() * 4;
  }

  // 투사체 업데이트
  const frozen = player.effect === "FREEZE";
  const slowed = player.effect === "SLOW";

  for (let i = projectiles.length - 1; i >= 0; i--) {
    const p = projectiles[i];

    if (!frozen) {
      const factor = slowed ? .5 : 1;
      p.x += p.vx * factor * dt;
      p.y += p.vy * factor * dt;
    }

    const distance = Math.hypot(player.x - p.x, player.y - p.y);

    if (distance < player.size / 2 + p.radius) {
      if (player.shield) {
        player.shield = false;
        player.effect = null;
        player.effectTime = 0;
        burst(p.x, p.y, "#65f4ae");
        projectiles.splice(i, 1);
        continue;
      }

      finishGame(false);
      return;
    }

    if (
      p.x < -40 || p.x > W + 40 ||
      p.y < -40 || p.y > H + 40
    ) {
      projectiles.splice(i, 1);
    }
  }

  collectItem();

  // 파티클
  for (let i = particles.length - 1; i >= 0; i--) {
    const p = particles[i];

    p.x += p.vx * dt;
    p.y += p.vy * dt;
    p.life -= dt;

    if (p.life <= 0) {
      particles.splice(i, 1);
    }
  }
}

function drawBackground() {
  const t = performance.now() * 0.00015;

  const bg = ctx.createLinearGradient(0, 0, W, H);
  bg.addColorStop(0, "#080f2a");
  bg.addColorStop(.52, "#101735");
  bg.addColorStop(1, "#090b20");

  ctx.fillStyle = bg;
  ctx.fillRect(0, 0, W, H);

  for (let i = 0; i < 5; i++) {
    const x = W * (.15 + i * .19) + Math.sin(t * 2 + i) * 35;
    const y = H * (.2 + (i % 3) * .28);
    const g = ctx.createRadialGradient(x, y, 0, x, y, 210);

    g.addColorStop(0, i % 2
      ? "rgba(40,117,220,.12)"
      : "rgba(151,66,226,.10)");

    g.addColorStop(1, "rgba(10,15,40,0)");

    ctx.fillStyle = g;
    ctx.fillRect(0, 0, W, H);
  }

  ctx.save();
  ctx.strokeStyle = "rgba(94,151,255,.10)";
  ctx.lineWidth = 1;

  for (let x = 0; x <= W; x += 40) {
    ctx.beginPath();
    ctx.moveTo(x, 0);
    ctx.lineTo(x, H);
    ctx.stroke();
  }

  for (let y = 0; y <= H; y += 40) {
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(W, y);
    ctx.stroke();
  }

  ctx.strokeStyle = "rgba(94,151,255,.18)";
  ctx.strokeRect(14, 14, W - 28, H - 28);
  ctx.restore();

  for (let i = 0; i < 70; i++) {
    const x = (i * 173 + 41) % W;
    const y = (i * 97 + 23) % H;
    const pulse = .35 + .35 * Math.sin(performance.now() * .0015 + i);

    ctx.globalAlpha = pulse;
    ctx.fillStyle = i % 3 === 0 ? "#ff8be8" : "#8edfff";

    ctx.beginPath();
    ctx.arc(x, y, i % 8 === 0 ? 1.8 : 1, 0, Math.PI * 2);
    ctx.fill();
  }

  ctx.globalAlpha = 1;

  const vignette = ctx.createRadialGradient(
    W / 2, H / 2, 120,
    W / 2, H / 2, 650
  );

  vignette.addColorStop(0, "rgba(0,0,0,0)");
  vignette.addColorStop(1, "rgba(0,0,10,.62)");

  ctx.fillStyle = vignette;
  ctx.fillRect(0, 0, W, H);
}

function drawPlayer() {
  const x = player.x;
  const y = player.y;
  const bob = Math.sin(performance.now() * .008) * 1.5;

  ctx.save();
  ctx.translate(x, y + bob);

  ctx.fillStyle = "rgba(0,0,0,.38)";
  ctx.beginPath();
  ctx.ellipse(0, 17, 17, 6, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.shadowBlur = 24;
  ctx.shadowColor = player.shield ? "#63ffc1" : "#54cfff";
  ctx.strokeStyle = player.shield
    ? "rgba(99,255,193,.95)"
    : "rgba(89,205,255,.55)";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.ellipse(0, 12, 18, 7, 0, 0, Math.PI * 2);
  ctx.stroke();

  if (player.shield) {
    ctx.strokeStyle = "rgba(100,255,190,.8)";
    ctx.lineWidth = 2.5;
    ctx.beginPath();
    ctx.arc(0, -2, 27, 0, Math.PI * 2);
    ctx.stroke();

    ctx.fillStyle = "rgba(80,255,190,.07)";
    ctx.fill();
  }

  ctx.shadowBlur = 10;
  ctx.shadowColor = "#263c82";
  ctx.fillStyle = "#253b78";

  ctx.beginPath();
  ctx.moveTo(-8, -3);
  ctx.lineTo(-13, 12);
  ctx.lineTo(0, 8);
  ctx.lineTo(10, 12);
  ctx.lineTo(7, -4);
  ctx.closePath();
  ctx.fill();

  const robe = ctx.createLinearGradient(-9, -5, 9, 12);
  robe.addColorStop(0, "#e8f6ff");
  robe.addColorStop(.55, "#9bb9e9");
  robe.addColorStop(1, "#4567a8");

  ctx.fillStyle = robe;
  ctx.shadowBlur = 8;
  ctx.shadowColor = "#8acfff";

  ctx.beginPath();
  ctx.moveTo(-8, -5);
  ctx.quadraticCurveTo(-11, 3, -8, 12);
  ctx.lineTo(8, 12);
  ctx.quadraticCurveTo(11, 3, 8, -5);
  ctx.closePath();
  ctx.fill();

  ctx.fillStyle = "#ffbd68";
  ctx.fillRect(-8, 4, 16, 3);

  ctx.fillStyle = "#fff0bd";
  ctx.fillRect(-2, 4, 4, 3);

  ctx.shadowBlur = 0;
  ctx.fillStyle = "#f2c9a4";

  ctx.beginPath();
  ctx.roundRect(-6, -17, 12, 13, 4);
  ctx.fill();

  ctx.fillStyle = "#18213d";
  ctx.fillRect(-5, -12, 10, 3);

  ctx.fillStyle = "#71eaff";
  ctx.fillRect(-3, -11, 2, 1);
  ctx.fillRect(2, -11, 2, 1);

  ctx.fillStyle = "#293c7b";

  ctx.beginPath();
  ctx.moveTo(-8, -15);
  ctx.quadraticCurveTo(0, -25, 9, -15);
  ctx.lineTo(7, -12);
  ctx.lineTo(-7, -12);
  ctx.closePath();
  ctx.fill();

  ctx.fillStyle = "#ff668f";

  ctx.beginPath();
  ctx.moveTo(7, -17);
  ctx.lineTo(15, -13);
  ctx.lineTo(8, -11);
  ctx.fill();

  ctx.strokeStyle = "#d8f4ff";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.moveTo(9, 1);
  ctx.lineTo(15, 7);
  ctx.stroke();

  ctx.restore();
}

function drawProjectiles() {
  for (const p of projectiles) {
    const angle = Math.atan2(p.vy, p.vx);

    ctx.save();
    ctx.translate(p.x, p.y);
    ctx.rotate(angle);

    const trail = ctx.createLinearGradient(-28, 0, 5, 0);
    trail.addColorStop(0, "rgba(255,91,120,0)");
    trail.addColorStop(1, "rgba(255,125,105,.72)");

    ctx.fillStyle = trail;
    ctx.fillRect(-30, -3, 34, 6);

    ctx.shadowBlur = 22;
    ctx.shadowColor = "#ff765f";

    const g = ctx.createRadialGradient(-2, -2, 1, 0, 0, 9);
    g.addColorStop(0, "#fff8d8");
    g.addColorStop(.35, "#ffd36b");
    g.addColorStop(1, "#ff5b70");

    ctx.fillStyle = g;
    ctx.beginPath();
    ctx.arc(0, 0, 7, 0, Math.PI * 2);
    ctx.fill();

    ctx.shadowBlur = 0;
    ctx.strokeStyle = "rgba(255,235,190,.8)";
    ctx.lineWidth = 1;

    ctx.beginPath();
    ctx.arc(0, 0, 9, 0, Math.PI * 2);
    ctx.stroke();

    ctx.restore();
  }
}

function drawItem() {
  if (!item) return;

  const t = performance.now() * .002;
  const pulse = 1 + Math.sin(t * 2.4) * .10;

  ctx.save();
  ctx.translate(item.x, item.y);
  ctx.rotate(t * .65);
  ctx.scale(pulse, pulse);

  ctx.shadowBlur = 28;
  ctx.shadowColor = item.color;
  ctx.fillStyle = item.color;
  ctx.globalAlpha = .18;

  ctx.beginPath();
  ctx.arc(0, 0, 25, 0, Math.PI * 2);
  ctx.fill();

  ctx.globalAlpha = 1;
  ctx.rotate(Math.PI / 4);

  const g = ctx.createLinearGradient(-12, -12, 12, 12);
  g.addColorStop(0, "#ffffff");
  g.addColorStop(.35, item.color);
  g.addColorStop(1, "#536bff");

  ctx.fillStyle = g;
  ctx.fillRect(-10, -10, 20, 20);

  ctx.strokeStyle = "rgba(255,255,255,.9)";
  ctx.lineWidth = 2;
  ctx.strokeRect(-10, -10, 20, 20);

  ctx.fillStyle = "#fff";
  ctx.fillRect(-3, -3, 6, 6);

  ctx.restore();
}

function drawParticles() {
  for (const p of particles) {
    ctx.save();

    ctx.globalAlpha = Math.max(0, Math.min(1, p.life * 2));
    ctx.shadowBlur = 12;
    ctx.shadowColor = p.color;
    ctx.fillStyle = p.color;

    ctx.beginPath();
    ctx.arc(p.x, p.y, 2.5, 0, Math.PI * 2);
    ctx.fill();

    ctx.restore();
  }
}

function draw() {
  drawBackground();
  drawItem();
  drawProjectiles();
  drawPlayer();
  drawParticles();

  const remaining = Math.ceil(180 - elapsed);

  $("time").textContent =
    String(Math.floor(remaining / 60)).padStart(2, "0") +
    ":" +
    String(remaining % 60).padStart(2, "0");

  $("level").textContent = getDifficulty();
  $("score").textContent = Math.floor(score);

  $("item").textContent =
    player.shield ? "SHIELD" :
    player.effect
      ? player.effect + " " + player.effectTime.toFixed(1) + "s"
      : "NONE";

  $("status").textContent =
    player.shield
      ? "SHIELD ACTIVE - 1 HIT PROTECTED"
      : player.effect
        ? player.effect + " ACTIVE"
        : "WASD / ARROW KEYS : MOVE | DODGE THE PROJECTILES";
}

function loop(now) {
  if (!running) return;

  const dt = Math.min((now - lastTime) / 1000, 0.04);
  lastTime = now;

  update(dt);

  if (running) {
    draw();
    requestAnimationFrame(loop);
  }
}

// 키보드 입력 처리
// WASD 및 방향키 지원

const keyMap = {
  KeyW: "w",
  KeyA: "a",
  KeyS: "s",
  KeyD: "d",
  ArrowUp: "arrowup",
  ArrowDown: "arrowdown",
  ArrowLeft: "arrowleft",
  ArrowRight: "arrowright"
};

window.addEventListener("keydown", function(e) {
  const key = keyMap[e.code];

  if (key) {
    keys[key] = true;
    e.preventDefault();
  }
});

window.addEventListener("keyup", function(e) {
  const key = keyMap[e.code];

  if (key) {
    keys[key] = false;
    e.preventDefault();
  }
});

window.addEventListener("blur", function() {
  Object.keys(keys).forEach(key => {
    keys[key] = false;
  });
});

// 시작 버튼
$("start").addEventListener("click", startGame);

// 초기 화면
drawBackground();
drawPlayer();

</script>
</body>
</html>
