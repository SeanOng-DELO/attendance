<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">
<meta name="theme-color" content="#f2f2f7">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="DELO SGP">
<title>DELO SGP Office</title>
<style>
  :root {
    /* ===== DELO BRAND – replace with official values ===== */
    --delo-primary: #00529b;
    --delo-font: "Helvetica Neue", Helvetica, Arial, sans-serif;
    /* ===================================================== */
    --bg: #f2f2f7; --card: #ffffff; --text: #1c1c1e; --text-secondary: #8e8e93;
    --separator: rgba(60,60,67,.18); --bar-bg: rgba(249,249,249,.8); --track: #e5e5ea;
    --shadow: 0 1px 2px rgba(0,0,0,.06), 0 4px 14px rgba(0,0,0,.05);
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #000; --card: #1c1c1e; --text: #fff; --text-secondary: #98989f;
      --separator: rgba(84,84,88,.55); --bar-bg: rgba(28,28,30,.8); --track: #38383a;
      --shadow: none; --delo-primary: #2f86d6;
    }
  }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; user-select: none; -webkit-user-select: none; }
  body { margin: 0; font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", var(--delo-font);
         background: var(--bg); color: var(--text); -webkit-font-smoothing: antialiased;
         padding-bottom: env(safe-area-inset-bottom); }
  header { position: sticky; top: 0; z-index: 10;
           padding: calc(12px + env(safe-area-inset-top)) calc(20px + env(safe-area-inset-right)) 14px calc(20px + env(safe-area-inset-left));
           background: var(--bar-bg); -webkit-backdrop-filter: saturate(180%) blur(20px); backdrop-filter: saturate(180%) blur(20px);
           border-bottom: .5px solid var(--separator); }
  .header-row { display: flex; justify-content: space-between; align-items: flex-end; gap: 12px; max-width: 1100px; margin: 0 auto; }
  .brand { font-size: .75rem; font-weight: 700; letter-spacing: .12em; color: var(--delo-primary); text-transform: uppercase; }
  header h1 { margin: 2px 0 0; font-size: 2rem; font-weight: 700; letter-spacing: -.02em; line-height: 1.1; }
  #date { margin-top: 4px; font-size: .95rem; color: var(--text-secondary); }
  #clock { font-variant-numeric: tabular-nums; font-weight: 600; color: var(--text); }
  .counter { text-align: right; }
  #count { font-size: 2rem; font-weight: 700; letter-spacing: -.02em; line-height: 1.1; color: var(--delo-primary); font-variant-numeric: tabular-nums; }
  .counter small { display: block; font-size: .8rem; color: var(--text-secondary); }
  .progress { max-width: 1100px; margin: 12px auto 0; height: 6px; border-radius: 3px; background: var(--track); overflow: hidden; }
  #bar { height: 100%; width: 0; border-radius: 3px; background: var(--delo-primary); transition: width .35s cubic-bezier(.25,.1,.25,1); }
  #warn { display: none; max-width: 1100px; margin: 10px auto 0; font-size: .8rem; color: #ff9500; }
  #grid { display: grid; gap: 12px; max-width: 1100px; margin: 0 auto;
          padding: 16px calc(16px + env(safe-area-inset-right)) 24px calc(16px + env(safe-area-inset-left));
          grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); }
  .tile { position: relative; min-height: 88px; padding: 12px; display: flex; align-items: center; justify-content: center; text-align: center;
          background: var(--card); color: var(--text); border-radius: 16px; box-shadow: var(--shadow);
          font-size: 1.15rem; font-weight: 600; letter-spacing: .01em; cursor: pointer;
          transition: transform .15s ease, background-color .25s ease, color .25s ease, box-shadow .25s ease; }
  .tile:active { transform: scale(.95); }
  .tile::after { content: ""; position: absolute; top: 10px; right: 10px; width: 20px; height: 20px; border-radius: 50%;
                 border: 1.5px solid var(--text-secondary); opacity: .5; transition: all .2s ease; }
  .tile.present { background: var(--delo-primary); color: #fff; box-shadow: 0 4px 14px rgba(0,82,155,.35); }
  .tile.present::after { content: "✓"; display: flex; align-items: center; justify-content: center;
                         background: #fff; color: var(--delo-primary); border-color: #fff; opacity: 1; font-size: 12px; font-weight: 800; }
  @media (prefers-reduced-motion: reduce) { * { transition: none !important; } }
</style>
</head>
<body>
<header>
  <div class="header-row">
    <div>
      <div class="brand">DELO</div>
      <h1>SGP Office</h1>
      <div id="date"><span id="dateText"></span> · <span id="clock"></span></div>
    </div>
    <div class="counter">
      <div id="count"></div>
      <small>Present today</small>
    </div>
  </div>
  <div class="progress"><div id="bar"></div></div>
  <div id="warn">⚠ Storage unavailable – attendance will be lost if this page is closed.</div>
</header>
<div id="grid"></div>

<script>
  // ====== EDIT NAMES HERE (27 entries) ======
  const employees = [
    "MHR","RDL","FRIGO","CHGUI","GAYAP","WACHI",
    "LOSOH","SELIM","WAMOK","SOANG","AMONG","CELIM",
    "HOSIA","AAHER","XIANG","SICHU","NANAZ","SUYOI",
    "HILEE","LYLIM","KIONG","JSE","KHCHN","NANUA",
    "MOPHA","SHCHE","DANHER"
  ];
  // ==========================================

  // Home-screen icon (generated, so no separate file is needed)
  (function () {
    try {
      const c = document.createElement("canvas"); c.width = c.height = 180;
      const x = c.getContext("2d");
      x.fillStyle = "#00529b"; x.fillRect(0, 0, 180, 180);
      x.fillStyle = "#fff"; x.font = "bold 52px Helvetica, Arial, sans-serif";
      x.textAlign = "center"; x.textBaseline = "middle"; x.fillText("DELO", 90, 90);
      const l = document.createElement("link");
      l.rel = "apple-touch-icon"; l.href = c.toDataURL("image/png");
      document.head.appendChild(l);
    } catch (e) {}
  })();

  const KEY = "attendance-v1";
  const today = () => {
    const d = new Date();
    return d.getFullYear() + "-" + String(d.getMonth()+1).padStart(2,"0") + "-" + String(d.getDate()).padStart(2,"0");
  };

  let storageOK = true;
  function load() {
    try { return JSON.parse(localStorage.getItem(KEY)); }
    catch (e) { storageOK = false; return null; }
  }
  function save() {
    try { localStorage.setItem(KEY, JSON.stringify(state)); }
    catch (e) { storageOK = false; document.getElementById("warn").style.display = "block"; }
  }

  let state = { date: today(), present: [] };
  const saved = load();
  if (saved && saved.date === today()) state = saved;
  if (!storageOK) document.getElementById("warn").style.display = "block";

  const grid = document.getElementById("grid");
  const countEl = document.getElementById("count");
  const barEl = document.getElementById("bar");
  const dateTextEl = document.getElementById("dateText");
  const clockEl = document.getElementById("clock");

  function toggle(i) {
    const idx = state.present.indexOf(i);
    if (idx >= 0) state.present.splice(idx, 1); else state.present.push(i);
    if (navigator.vibrate) navigator.vibrate(10);
    save(); render();
  }

  function render() {
    grid.innerHTML = "";
    const order = employees.map((n, i) => i).sort((a, b) => {
      const pa = state.present.includes(a) ? 0 : 1;
      const pb = state.present.includes(b) ? 0 : 1;
      return pa - pb || a - b;
    });
    order.forEach(i => {
      const on = state.present.includes(i);
      const t = document.createElement("div");
      t.className = "tile" + (on ? " present" : "");
      t.textContent = employees[i];
      t.setAttribute("role", "button");
      t.setAttribute("aria-pressed", on);
      t.onclick = () => toggle(i);
      grid.appendChild(t);
    });
    countEl.textContent = state.present.length + " / " + employees.length;
    barEl.style.width = (state.present.length / employees.length * 100) + "%";
  }

  // Live date and time (uses the tablet's clock and time zone)
  function updateClock() {
    const now = new Date();
    dateTextEl.textContent = now.toLocaleDateString(undefined,
      { weekday: "long", year: "numeric", month: "long", day: "numeric" });
    clockEl.textContent = now.toLocaleTimeString(undefined,
      { hour: "2-digit", minute: "2-digit", second: "2-digit", hour12: false });
  }
  updateClock();
  setInterval(updateClock, 1000);

  // Daily reset when the date changes
  function checkNewDay() {
    if (state.date !== today()) { state = { date: today(), present: [] }; save(); render(); }
  }
  setInterval(checkNewDay, 10000);

  // Keep screen awake where supported, and re-check the date after waking up
  if ("wakeLock" in navigator) {
    const lock = () => navigator.wakeLock.request("screen").catch(() => {});
    lock();
    document.addEventListener("visibilitychange", () => { if (!document.hidden) { lock(); checkNewDay(); updateClock(); } });
  } else {
    document.addEventListener("visibilitychange", () => { if (!document.hidden) { checkNewDay(); updateClock(); } });
  }

  render();
</script>
</body>
</html>
