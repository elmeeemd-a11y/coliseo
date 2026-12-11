<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Coliseum Arena</title>
<style>
  * { box-sizing: border-box; touch-action: manipulation; -webkit-tap-highlight-color: transparent; }
  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    background: #111111;
    color: #ffffff;
    font-family: Arial, sans-serif;
    overflow: hidden;
    user-select: none;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }
  .game-wrap {
    width: 100%;
    max-width: 920px;
    padding: 6px;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  canvas {
    width: 100%;
    max-height: 74vh;
    aspect-ratio: 16 / 9;
    border: 4px solid #5c3a21;
    border-radius: 6px;
    background: #8ecae6;
    display: block;
  }
  .bar {
    margin-top: 8px;
    display: none;
    gap: 6px;
    justify-content: center;
    flex-wrap: wrap;
    width: 100%;
  }
  button {
    padding: 10px 13px;
    font-weight: bold;
    font-size: 13px;
    border: 0;
    border-radius: 6px;
    background: #e6b85c;
    color: #111111;
    cursor: pointer;
  }
  button:active { transform: scale(0.95); }
  .hint {
    margin-top: 6px;
    font-size: 12px;
    color: #cccccc;
    text-align: center;
  }
</style>
</head>
<body>
<div class="game-wrap">
  <canvas id="c" width="800" height="450"></canvas>
  <div class="bar" id="bar">
    <button type="button" id="bL">&lt;-</button>
    <button type="button" id="bR">-&gt;</button>
    <button type="button" id="bJ">SALTO</button>
    <button type="button" id="bP" style="background:#f59e0b">PUNO</button>
    <button type="button" id="bK" style="background:#38bdf8">PATADA</button>
    <button type="button" id="bS" style="background:#a3e635">ESCUDO</button>
    <button type="button" id="bM" style="background:#8b5a2b;color:#fff">MENU</button>
  </div>
  <div class="hint" id="h">Toca PLAY o MULTIPLAYER para empezar</div>
</div>

<script>
var c = document.getElementById("c"), ctx = c.getContext("2d");
var scr = "menu", p1, p2, ens = [], kills = 0, sp = 60, k = {}, win = "";
var mBtns = [
  { id: "solo", t: "PLAY", y: 120 },
  { id: "pvp", t: "MULTIPLAYER", y: 190 },
  { id: "opt", t: "OPTIONS", y: 260 },
  { id: "quit", t: "QUIT", y: 330 }
];

function mk(x, d, col) {
  return { x: x, y: 300, vy: 0, g: 1, d: d, wk: 0, hp: 100, col: col, act: "idle", t: 0, hit: 0, sh: 0, inv: 0 };
}

function ui() {
  document.getElementById("bar").style.display = (scr === "solo" || scr === "pvp") ? "flex" : "none";
  document.getElementById("h").textContent = scr === "pvp"
    ? "J1: A/D, W salto, F puno, G patada, S escudo | J2: Flechas, K puno, L patada, M escudo"
    : "A/D o Flechas: mover | W/Espacio: salto | F/ClicIzq: puno | G/ClicDer: patada | S: escudo";
}

function go(m) {
  scr = m; win = ""; kills = 0; sp = 60;
  if (m === "solo") {
    p1 = mk(370, 1, "#fff"); p2 = null;
    ens = [{ x: 40, y: 300, d: 1, hp: 110, wk: 0, cd: 0, fl: 0 }, { x: 700, y: 300, d: -1, hp: 110, wk: 0, cd: 0, fl: 0 }];
  } else {
    p1 = mk(180, 1, "#fff"); p2 = mk(560, -1, "#38bdf8"); ens = [];
  }
  ui();
}

function act(p, type) {
  if (!p || p.hp <= 0) return;
  if (type === "j" && p.g) { p.vy = -14; p.g = 0; p.act = "jump"; p.t = 16; }
  if (type === "p") { p.act = "punch"; p.t = 12; p.hit = 0; p.x += p.d * 10; }
  if (type === "k") { p.act = "kick"; p.t = 16; p.hit = 0; p.x += p.d * 14; }
  if (type === "s") { p.act = "shield"; p.t = 24; p.sh = 24; }
}

function wBtn(x, y, w, h, t, ic) {
  ctx.fillStyle = "#111"; ctx.fillRect(x, y + 4, w, h - 8); ctx.fillRect(x + 4, y, w - 8, h);
  ctx.fillStyle = "#9c5c23"; ctx.fillRect(x + 4, y + 4, w - 8, h - 8);
  ctx.fillStyle = "#4d7c0f"; ctx.fillRect(x + 4, y + 4, 18, 9); ctx.fillRect(x + w - 22, y + h - 13, 18, 9);
  ctx.fillStyle = "#84cc16"; ctx.fillRect(x + 5, y + 4, 11, 5); ctx.fillRect(x + w - 16, y + h - 9, 11, 5);
  if (ic === "x") {
    ctx.fillStyle = "#111"; ctx.fillRect(x + 14, y + 14, w - 28, 6); ctx.fillRect(x + w / 2 - 3, y + 10, 6, w - 20);
  } else if (t) {
    ctx.fillStyle = "#1a120b"; ctx.fillRect(x + 18, y + 13, w - 36, h - 26);
    ctx.fillStyle = "#fff"; ctx.font = "bold 16px monospace"; ctx.textAlign = "center"; ctx.textBaseline = "middle";
    ctx.fillText(t, x + w / 2, y + h / 2 + 1);
  }
}

c.oncontextmenu = function (e) { e.preventDefault(); };
c.onpointerdown = function (e) {
  var r = c.getBoundingClientRect(), mx = (e.clientX - r.left) * (800 / r.width), my = (e.clientY - r.top) * (450 / r.height);
  if (scr === "menu") {
    for (var i = 0; i < mBtns.length; i++) {
      if (mx >= 270 && mx <= 530 && my >= mBtns[i].y && my <= mBtns[i].y + 54) {
        if (mBtns[i].id === "solo" || mBtns[i].id === "pvp") go(mBtns[i].id);
        else { scr = mBtns[i].id; ui(); }
        return;
      }
    }
    return;
  }
  if (scr === "opt" || scr === "quit") { if (my >= 240) go("menu"); return; }
  if (mx >= 740 && my <= 95) { go("menu"); return; }
  if (e.button === 2) act(p1, "k"); else act(p1, "p");
};

window.onkeydown = function (e) {
  var x = e.key.toLowerCase(); k[x] = 1; k[e.code] = 1;
  if (scr === "solo") {
    if (e.code === "Space" || x === "w" || e.key === "ArrowUp") { e.preventDefault(); act(p1, "j"); }
    if (x === "f") act(p1, "p"); if (x === "g") act(p1, "k"); if (x === "s" || x === "h") act(p1, "s");
  }
  if (scr === "pvp") {
    if (x === "w" || e.code === "Space") { e.preventDefault(); act(p1, "j"); }
    if (x === "f") act(p1, "p"); if (x === "g") act(p1, "k"); if (x === "s") act(p1, "s");
    if (e.key === "ArrowUp") { e.preventDefault(); act(p2, "j"); }
    if (x === "k" || e.key === "Enter") act(p2, "p"); if (x === "l") act(p2, "k"); if (x === "m") act(p2, "s");
  }
};
window.onkeyup = function (e) { k[e.key.toLowerCase()] = 0; k[e.code] = 0; };

function bindHold(id, keyName) {
  var el = document.getElementById(id);
  el.addEventListener("pointerdown", function (e) { e.preventDefault(); k[keyName] = 1; });
  el.addEventListener("pointerup", function () { k[keyName] = 0; });
  el.addEventListener("pointercancel", function () { k[keyName] = 0; });
  el.addEventListener("pointerleave", function () { k[keyName] = 0; });
}
bindHold("bL", "a");
bindHold("bR", "d");
document.getElementById("bJ").addEventListener("pointerdown", function (e) { e.preventDefault(); act(p1, "j"); });
document.getElementById("bP").addEventListener("pointerdown", function (e) { e.preventDefault(); act(p1, "p"); });
document.getElementById("bK").addEventListener("pointerdown", function (e) { e.preventDefault(); act(p1, "k"); });
document.getElementById("bS").addEventListener("pointerdown", function (e) { e.preventDefault(); act(p1, "s"); });
document.getElementById("bM").addEventListener("click", function () { go("menu"); });

function guy(p, pl) {
  var sw = Math.sin(p.wk) * 7, bo = Math.abs(Math.cos(p.wk)) * 3;
  var col = pl ? (p.hp <= 0 ? "#9ca3af" : (p.inv > 0 && p.inv % 4 < 2 ? "#fecaca" : p.col)) : (p.fl > 0 ? "#fff" : "#dc2626");
  ctx.save(); ctx.translate(p.x + 25, p.y + 50); if (!p.g) ctx.translate(0, -6); ctx.scale(p.d, 1);
  ctx.fillStyle = col; ctx.strokeStyle = "#000"; ctx.lineWidth = 4;
  if (pl && p.act === "kick" && p.t > 0) {
    ctx.fillRect(-14, 14, 10, 24); ctx.strokeRect(-14, 14, 10, 24); ctx.fillRect(6, -6, 38, 12); ctx.strokeRect(6, -6, 38, 12);
    ctx.fillRect(-16, -14, 24, 30); ctx.strokeRect(-16, -14, 24, 30); ctx.beginPath(); ctx.arc(-4, -32, 18, 0, 6.28); ctx.fill(); ctx.stroke();
    ctx.fillStyle = "#2563eb"; ctx.beginPath(); ctx.moveTo(42, -22); ctx.lineTo(74, -18); ctx.lineTo(62, 0); ctx.lineTo(78, 8); ctx.lineTo(54, 22); ctx.lineTo(42, 14); ctx.closePath(); ctx.fill();
    ctx.fillStyle = "#e0f2fe"; ctx.fillRect(45, -10, 18, 14);
  } else {
    ctx.fillRect(-10 - sw, 16 - bo, 10, 24); ctx.strokeRect(-10 - sw, 16 - bo, 10, 24); ctx.fillRect(2 + sw, 16 - bo, 10, 24); ctx.strokeRect(2 + sw, 16 - bo, 10, 24);
    ctx.fillRect(-12, -12 - bo, 24, 30); ctx.strokeRect(-12, -12 - bo, 24, 30); ctx.beginPath(); ctx.arc(0, -30 - bo, 18, 0, 6.28); ctx.fill(); ctx.stroke();
    if (pl && p.act === "punch" && p.t > 0) {
      ctx.fillRect(6, -10 - bo, 34, 12); ctx.strokeRect(6, -10 - bo, 34, 12); ctx.lineWidth = 3;
      ctx.beginPath(); ctx.moveTo(45, -16 - bo); ctx.lineTo(54, -22 - bo); ctx.moveTo(47, -4 - bo); ctx.lineTo(56, -4 - bo); ctx.stroke();
    } else if (!pl) { ctx.fillStyle = "#fef08a"; ctx.fillRect(4, -34 - bo, 5, 5); ctx.fillRect(11, -34 - bo, 5, 5); }
    if (pl && (p.act === "shield" || p.sh > 0)) {
      ctx.fillStyle = "#1f2937"; ctx.lineWidth = 3; ctx.fillRect(14, -22 - bo, 18, 34); ctx.strokeRect(14, -22 - bo, 18, 34);
    }
  }
  ctx.restore();
}

function phys(p, l, r) {
  var m = 0; if (p.inv) p.inv--; if (p.sh) p.sh--; if (p.t) { p.t--; if (!p.t && p.g) p.act = "idle"; }
  if (p.hp > 0) { if (l) { p.x -= 5; p.d = -1; m = 1; } if (r) { p.x += 5; p.d = 1; m = 1; } }
  p.y += p.vy; if (!p.g) p.vy += 0.7; if (p.y >= 300) { p.y = 300; p.vy = 0; p.g = 1; if (p.act === "jump") p.act = "idle"; }
  p.x = Math.max(20, Math.min(730, p.x)); p.wk = (m && p.g) ? p.wk + 0.25 : 0;
}

function hurt(t, d, kb) {
  if (!t || t.hp <= 0) return;
  var fd = t.sh ? Math.max(2, Math.round(d * 0.25)) : d;
  t.hp = Math.max(0, t.hp - fd); if (t.fl !== undefined) t.fl = 6; if (t.inv !== undefined) t.inv = 14;
  t.x = Math.max(20, Math.min(730, t.x + kb));
}

function hit(a, t) {
  if (!a || !t || t.hp <= 0 || a.hit) return 0;
  var dx = t.x - a.x, ok = (a.d === 1 ? dx >= -10 && dx <= 95 : dx <= 10 && dx >= -95) && Math.abs(t.y - a.y) < 65;
  if (a.act === "punch" && a.t >= 3 && a.t <= 9 && ok) { hurt(t, 18, a.d * 16); a.hit = 1; return 1; }
  if (a.act === "kick" && a.t >= 4 && a.t <= 12 && ok) { hurt(t, 30, a.d * 26); a.hit = 1; return 1; }
  return 0;
}

function step() {
  if (scr === "solo") {
    phys(p1, k.a || k.ArrowLeft, k.d || k.ArrowRight);
    for (var i = ens.length - 1; i >= 0; i--) if (hit(p1, ens[i]) && ens[i].hp === 0) { ens.splice(i, 1); kills++; }
    if (--sp <= 0 && ens.length < 3 && p1.hp > 0) { var lf = Math.random() < 0.5; ens.push({ x: lf ? 30 : 720, y: 300, d: lf ? 1 : -1, hp: 110, wk: 0, cd: 0, fl: 0 }); sp = 180; }
    for (var i = 0; i < ens.length; i++) {
      var e = ens[i]; if (e.fl) e.fl--; if (e.cd) e.cd--;
      if (p1.hp > 0) { var df = p1.x - e.x; if (Math.abs(df) > 24) { e.d = df > 0 ? 1 : -1; e.x += e.d * 1.8; } e.wk += 0.18; if (Math.abs(e.x - p1.x) < 38 && Math.abs(e.y - p1.y) < 55 && !e.cd) { hurt(p1, 6, e.d * 10); e.cd = 45; } }
    }
  } else if (scr === "pvp") {
    phys(p1, k.a, k.d); phys(p2, k.ArrowLeft, k.ArrowRight); hit(p1, p2); hit(p2, p1);
    if (p1.hp <= 0 && !win) win = "GANA JUGADOR 2 (AZUL)!";
    if (p2.hp <= 0 && !win) win = "GANA JUGADOR 1 (BLANCO)!";
  }
}

function hpB(x, y, hp, lb, col) {
  ctx.fillStyle = "rgba(0,0,0,0.75)"; ctx.fillRect(x - 4, y - 4, 228, 32); ctx.fillStyle = "#3b1212"; ctx.fillRect(x, y, 220, 24);
  ctx.fillStyle = col; ctx.fillRect(x, y, Math.round((hp / 100) * 220), 24); ctx.strokeStyle = "#fff"; ctx.lineWidth = 2; ctx.strokeRect(x, y, 220, 24);
  ctx.fillStyle = "#fff"; ctx.font = "bold 13px Arial"; ctx.textAlign = "center"; ctx.fillText(lb + ": " + hp + "/100", x + 110, y + 17);
}

function draw() {
  ctx.fillStyle = "#8ecae6"; ctx.fillRect(0, 0, 800, 220); ctx.fillStyle = "#d8b482"; ctx.fillRect(0, 75, 800, 235);
  ctx.fillStyle = "#5c4028"; for (var x = 30; x < 800; x += 80) { ctx.fillRect(x, 95, 40, 55); ctx.fillRect(x, 235, 40, 65); }
  ctx.fillStyle = "#9c7246"; ctx.fillRect(0, 155, 800, 75); ctx.fillStyle = "#b91c1c"; ctx.fillRect(110, 115, 42, 85); ctx.fillRect(650, 115, 42, 85);
  ctx.fillStyle = "#e0b376"; ctx.fillRect(0, 300, 800, 150);
  if (scr === "menu") {
    ctx.fillStyle = "rgba(0,0,0,0.45)"; ctx.fillRect(0, 0, 800, 450); ctx.fillStyle = "#facc15"; ctx.font = "bold 38px monospace"; ctx.textAlign = "center";
    ctx.fillText("COLISEUM ARENA", 400, 72);
    for (var i = 0; i < mBtns.length; i++) wBtn(270, mBtns[i].y, 260, 54, mBtns[i].t, null);
    return;
  }
  if (scr === "opt") {
    ctx.fillStyle = "rgba(0,0,0,0.8)"; ctx.fillRect(90, 60, 620, 330); ctx.fillStyle = "#facc15"; ctx.font = "bold 24px monospace"; ctx.textAlign = "center";
    ctx.fillText("J1: A/D, W salto, F puno, G patada, S escudo", 400, 150);
    ctx.fillText("J2: Flechas, K puno, L patada, M escudo", 400, 195);
    wBtn(270, 250, 260, 54, "VOLVER", null);
    return;
  }
  if (scr === "quit") {
    ctx.fillStyle = "rgba(0,0,0,0.8)"; ctx.fillRect(0, 0, 800, 450); ctx.fillStyle = "#fff"; ctx.font = "bold 30px monospace"; ctx.textAlign = "center";
    ctx.fillText("SALISTE", 400, 180); wBtn(270, 240, 260, 54, "PLAY", null);
    return;
  }
  wBtn(742, 54, 44, 44, "", "x");
  if (scr === "solo") {
    for (var i = 0; i < ens.length; i++) { var e = ens[i]; ctx.fillStyle = "#ef4444"; ctx.fillRect(e.x, e.y - 12, Math.round((e.hp / 110) * 50), 7); guy(e, 0); }
    guy(p1, 1); hpB(20, 18, p1.hp, "VIDA", "#e52521");
    ctx.fillStyle = "rgba(0,0,0,0.75)"; ctx.fillRect(610, 14, 170, 32); ctx.fillStyle = "#fff"; ctx.font = "bold 13px Arial"; ctx.textAlign = "right";
    ctx.fillText("KILLS: " + kills, 768, 35);
    if (p1.hp <= 0) { ctx.fillStyle = "rgba(0,0,0,0.65)"; ctx.fillRect(0, 0, 800, 450); ctx.fillStyle = "#ff4d4d"; ctx.font = "bold 34px Arial"; ctx.textAlign = "center"; ctx.fillText("HAS CAIDO!", 400, 220); }
  } else if (scr === "pvp") {
    guy(p1, 1); guy(p2, 1); hpB(20, 18, p1.hp, "J1 BLANCO", "#e52521"); hpB(560, 18, p2.hp, "J2 AZUL", "#0284c7");
    if (win) { ctx.fillStyle = "rgba(0,0,0,0.65)"; ctx.fillRect(0, 0, 800, 450); ctx.fillStyle = "#facc15"; ctx.font = "bold 34px Arial"; ctx.textAlign = "center"; ctx.fillText(win, 400, 220); }
  }
}

function loop() { step(); draw(); requestAnimationFrame(loop); }
ui(); draw(); loop();
</script>
</body>
</html>
