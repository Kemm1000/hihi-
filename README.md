<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Thư tỏ tình</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { height: 100%; overflow: hidden; }
  body { font-family: 'Segoe UI', Tahoma, sans-serif; background: radial-gradient(ellipse at top, #3b1a5c 0%, #1a0a2e 60%, #0b0415 100%); }
  #scene { position: fixed; inset: 0; overflow: hidden; }

  .sao { position: absolute; width: 3px; height: 3px; background: #fff; border-radius: 50%; z-index: 0; animation: nhay 2.5s ease-in-out infinite alternate; }
  @keyframes nhay { from { opacity: .15; } to { opacity: 1; } }

  #thienthan { position: absolute; left: 12%; bottom: 22%; z-index: 3; font-size: 64px; user-select: none; filter: drop-shadow(0 0 12px #ffe27a); animation: lo 2.4s ease-in-out infinite alternate; }
  #thienthan.keo { animation: lo 2.4s ease-in-out infinite alternate, keo .35s ease; }
  @keyframes lo { to { transform: translateY(-14px); } }
  @keyframes keo { 50% { scale: 1.2; } }

  #tho { position: absolute; right: 12%; top: 30%; z-index: 2; width: 124px; height: 86px; background: #fff3f6; border-radius: 8px; box-shadow: 0 0 26px #ff7eb3; transition: opacity .4s; }
  #tho::before { content: ''; position: absolute; left: 0; right: 0; top: 0; height: 52%; background: #ffd1e0; clip-path: polygon(0 0, 100% 0, 50% 100%); border-radius: 8px 8px 0 0; }
  #tho::after { content: '❤'; position: absolute; left: 50%; top: 58%; transform: translate(-50%, -50%); color: #ff3d7f; font-size: 22px; }
  #tho.rung { animation: rung .5s; }
  @keyframes rung { 20% { transform: rotate(-8deg); } 40% { transform: rotate(8deg); } 60% { transform: rotate(-5deg); } 80% { transform: rotate(4deg); } }

  .mui { position: absolute; z-index: 1; width: 90px; height: 4px; border-radius: 2px; background: linear-gradient(90deg, #c9a06a, #ffe0a3); transform-origin: 0 50%; }
  .mui::after { content: ''; position: absolute; right: -14px; top: -7px; border-left: 16px solid #ff4d79; border-top: 9px solid transparent; border-bottom: 9px solid transparent; }

  #the { position: absolute; left: 50%; top: 50%; z-index: 5; width: min(86vw, 340px); padding: 28px 22px 24px; border-radius: 20px; background: rgba(255,245,250,.97); color: #3b1a3f; text-align: center; box-shadow: 0 0 40px #ff7eb3; opacity: 0; pointer-events: none; transform: translate(-50%, -50%) scale(.6); transition: opacity .5s, transform .6s cubic-bezier(.2,.9,.3,1.2); }
  #the.hien { opacity: 1; pointer-events: auto; transform: translate(-50%, -50%) scale(1); }
  #the h2 { font-size: 24px; line-height: 1.3; margin-bottom: 24px; }
  .nut { display: flex; justify-content: center; align-items: center; gap: 18px; min-height: 60px; }
  .nut button { border: 0; border-radius: 30px; padding: 12px 24px; font-size: 18px; font-weight: bold; cursor: pointer; transition: transform .3s; }
  #khong { background: #e9e0ee; color: #5a4a63; }
  #khong.an { display: none; }
  #co { background: #ff4d79; color: #fff; box-shadow: 0 6px 16px rgba(255,77,121,.4); }
  #goi { height: 22px; margin-top: 14px; font-size: 14px; color: #a0607f; }
  #hihi { margin-top: 18px; font-size: 28px; font-weight: bold; color: #ff4d79; opacity: 0; transform: translateY(10px); transition: all .6s; }
  #hihi.hien { opacity: 1; transform: none; }

  .tim { position: fixed; top: -40px; font-size: 22px; pointer-events: none; animation: roi 2.8s linear forwards; }
  @keyframes roi { to { transform: translateY(110vh) rotate(360deg); opacity: .2; } }
</style>
</head>
<body>
<div id="scene">
  <div id="thienthan">👼</div>
  <div id="tho"></div>
  <div id="the">
    <h2>Bạn có quý tôi không?</h2>
    <div class="nut">
      <button id="khong">1. Không</button>
      <button id="co">2. Có</button>
    </div>
    <div id="goi"></div>
    <div id="hihi">hihi!:3</div>
  </div>
</div>

<script>
const scene = document.getElementById('scene');
const angel = document.getElementById('thienthan');
const tho = document.getElementById('tho');
const the = document.getElementById('the');
const khong = document.getElementById('khong');
const co = document.getElementById('co');
const goi = document.getElementById('goi');
const hihi = document.getElementById('hihi');

// ===== Chỉnh ở đây =====
// dx, dy: lệch so với giữa thư. Lần trượt thì để lệch, lần trúng thì để 0
const CAC_LAN = [
  { dx: 80,   dy: 120,  trung: false },   // lần 1: trượt
  { dx: -120, dy: -100, trung: false },   // lần 2: trượt
  { dx: 0,    dy: 0,    trung: true }     // lần 3: trúng
];
// lời nhắc mỗi lần bấm "Không"
const LOI_GOI = ['Chắc chưa? 🥺', 'Suy nghĩ lại nha...', 'Đừng mà mà 😢'];
// ========================

// sao lấp lánh
for (let k = 0; k < 60; k++) {
  const s = document.createElement('span');
  s.className = 'sao';
  s.style.left = Math.random() * 100 + '%';
  s.style.top = Math.random() * 100 + '%';
  s.style.animationDelay = (-Math.random() * 2.5) + 's';
  s.style.animationDuration = (1.5 + Math.random() * 2) + 's';
  scene.appendChild(s);
}

// tọa độ tâm của một phần tử, tính trong khung scene
function tam(el) {
  const a = scene.getBoundingClientRect(), r = el.getBoundingClientRect();
  return { x: r.left - a.left + r.width / 2, y: r.top - a.top + r.height / 2 };
}

// bắn một mũi tên từ thiên thần tới điểm (tx, ty)
function ban(tx, ty, trung) {
  const A = tam(angel);
  const dx = tx - A.x, dy = ty - A.y;
  const goc = Math.atan2(dy, dx) * 180 / Math.PI;
  const d = Math.hypot(dx, dy);
  const quang = trung ? Math.max(0, d - 95) : d + 220;

  const mui = document.createElement('div');
  mui.className = 'mui';
  mui.style.left = A.x + 'px';
  mui.style.top = (A.y - 2) + 'px';
  scene.appendChild(mui);

  const anim = mui.animate([
    { transform: `rotate(${goc}deg) translateX(0px)` },
    { transform: `rotate(${goc}deg) translateX(${quang}px)` }
  ], { duration: 650, easing: 'ease-in', fill: 'forwards' });
  return { mui, anim };
}

let lan = 0;
function banLan() {
  if (lan >= CAC_LAN.length) return;
  const s = CAC_LAN[lan++];

  angel.classList.remove('keo');
  void angel.offsetWidth;
  angel.classList.add('keo');

  setTimeout(() => {
    const t = tam(tho);
    const { mui, anim } = ban(t.x + s.dx, t.y + s.dy, s.trung);

    if (s.trung) {
      // trúng: thư rung, rồi mở ra câu hỏi
      anim.finished.then(() => {
        tho.classList.add('rung');
        setTimeout(() => {
          tho.style.opacity = 0;
          mui.remove();
          the.classList.add('hien');
        }, 600);
      });
    } else {
      // trượt: mũi tên bay qua rồi mờ đi, lần sau bắn tiếp
      anim.finished.then(() => {
        mui.animate([{ opacity: 1 }, { opacity: 0 }], { duration: 250, fill: 'forwards' })
          .finished.then(() => mui.remove());
      });
      setTimeout(banLan, 1300);
    }
  }, 300);
}
setTimeout(banLan, 800);

// ===== nút Không: nhỏ dần, bấm đủ 4 lần thì biến mất =====
let bamKhong = 0;
khong.addEventListener('click', () => {
  bamKhong++;
  if (bamKhong >= 4) {
    khong.classList.add('an');
    goi.textContent = 'Hết lựa chọn rồi nè 💖';
    return;
  }
  khong.style.transform = `scale(${1 - bamKhong * 0.25})`;
  goi.textContent = LOI_GOI[bamKhong - 1];
});

// ===== nút Có: hiện dòng hihi và tim bay =====
co.addEventListener('click', () => {
  khong.disabled = true;
  co.disabled = true;
  co.style.transform = 'scale(1.15)';
  goi.textContent = '';
  hihi.classList.add('hien');
  for (let k = 0; k < 18; k++) {
    const t = document.createElement('span');
    t.className = 'tim';
    t.textContent = ['💖', '💕', '💗'][k % 3];
    t.style.left = Math.random() * 100 + 'vw';
    t.style.animationDelay = Math.random() + 's';
    t.addEventListener('animationend', () => t.remove());
    document.body.appendChild(t);
  }
});
</script>
</body>
</html>
