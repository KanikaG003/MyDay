<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#7c5cff">
<link rel="preconnect" href="https://fonts.googleapis.com"><link href="https://fonts.googleapis.com/css2?family=Nunito:wght@500;700;800;900&display=swap" rel="stylesheet">
<title>My Daily Tracker</title>
<link rel="manifest" href="manifest.webmanifest">
<link rel="icon" href="icon-192.png">
<link rel="apple-touch-icon" href="icon-192.png">
<style>
:root{--bg:#f4f0e8;--paper:#fffdf8;--ink:#37372f;--muted:#858477;--line:#e8e2d6;--sage:#81917a;--sage2:#e8eee4;--sand:#eee7da}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.45 system-ui,-apple-system,Segoe UI,sans-serif}
.app{max-width:720px;margin:auto;padding:22px 16px 50px}.top{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:18px}
.eyebrow{font-size:11px;letter-spacing:.16em;color:var(--muted);font-weight:700}.title{font-family:Georgia,serif;font-size:32px;margin:3px 0}.date{color:var(--muted);font-size:13px}
.pill{background:var(--sage2);color:#53634f;padding:7px 11px;border-radius:30px;font-size:12px;font-weight:650}
.card{background:var(--paper);border:1px solid var(--line);border-radius:18px;padding:17px;margin:12px 0;box-shadow:0 3px 12px #51442b08}
.progress-head{display:flex;justify-content:space-between;align-items:center}.percent{font:28px Georgia,serif}.track{height:8px;border-radius:20px;background:var(--sand);overflow:hidden;margin:12px 0 7px}.fill{height:100%;background:var(--sage);width:0;transition:width .2s}
h2{font:20px Georgia,serif;margin:0 0 4px}.sub{color:var(--muted);font-size:12px;margin-bottom:12px}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}.stat{background:#f8f5ee;border-radius:13px;padding:12px}.stat b{display:block;font:21px Georgia,serif}.stat span{font-size:12px;color:var(--muted)}
.item{display:flex;align-items:center;gap:10px;padding:9px 0;border-top:1px solid #f0ece4}.item:first-of-type{border-top:0}.item input{width:19px;height:19px;accent-color:var(--sage);flex-shrink:0}.item label{flex:1}.hint{display:block;color:var(--muted);font-size:12px}
.water{display:flex;align-items:center;justify-content:space-between;gap:12px}.water strong{font:28px Georgia,serif}.buttons{display:flex;gap:8px}.btn{border:1px solid var(--line);background:var(--paper);border-radius:11px;padding:9px 13px;color:var(--ink);font-weight:650}.btn.primary{background:var(--sage);color:white;border-color:var(--sage)}.btn:active{transform:scale(.98)}
input[type=number],select,textarea{border:1px solid var(--line);background:#fffefa;border-radius:10px;padding:10px;color:var(--ink);font:inherit}textarea{width:100%;min-height:90px;resize:vertical}
.row{display:flex;align-items:center;gap:10px;flex-wrap:wrap}.row label{font-size:13px;color:var(--muted)}
.rem{display:flex;align-items:center;gap:10px;padding:8px 0;border-top:1px solid #f0ece4}.rem:first-child{border-top:0}
.rem time{font:16px Georgia,serif;min-width:76px}.rem span{flex:1}.rem small{display:block;color:var(--muted);font-size:12px}
.rem.next time{color:#53634f;font-weight:700}.rem.off span,.rem.off time{opacity:.45}
.sw{position:relative;width:44px;height:26px;flex-shrink:0}.sw input{opacity:0;position:absolute;inset:0;margin:0;cursor:pointer;width:100%;height:100%}
.sw i{position:absolute;inset:0;border-radius:20px;background:var(--sand);transition:.2s;pointer-events:none}.sw i:after{content:"";position:absolute;width:20px;height:20px;border-radius:50%;background:#fff;top:3px;left:3px;transition:.2s;box-shadow:0 1px 3px #0002}
.sw input:checked+i{background:var(--sage)}.sw input:checked+i:after{left:21px}
a.btn{text-decoration:none;display:inline-block}.alertbox{background:var(--sage2);border-radius:12px;padding:11px;font-size:13px;margin-top:12px}
.toast{position:fixed;top:12px;left:50%;transform:translateX(-50%);background:#37372f;color:#fff;padding:12px 16px;border-radius:13px;display:none;z-index:9;max-width:92vw;font-size:14px}.toast.show{display:block}
footer{text-align:center;color:var(--muted);font-size:11px;padding:14px}
#historyList{display:grid;gap:8px}.history-entry{background:#f8f5ee;border-radius:12px;padding:11px;font-size:13px;display:flex;justify-content:space-between;gap:12px}
@media(min-width:600px){.app{padding-top:34px}.grid{grid-template-columns:repeat(4,1fr)}}

/* ---- Lively theme ---- */
:root{--bg:#f7f3ff;--paper:#ffffff;--ink:#2b2540;--muted:#7a7290;--line:#eee8fb;--sage:#22c55e;--sage2:#e9fbef;--sand:#f1ecfb;--vio:#7c5cff;--pink:#ff5fa2;--sun:#ffb020;--sky:#2bb3ff;--mint:#19c39a}
body{font-family:Nunito,system-ui,sans-serif;background:linear-gradient(180deg,#efe9ff 0,#fff4ec 60%,#f7f3ff 100%);background-attachment:fixed}
.title,h2,.percent,.stat b,.water strong,.rem time{font-family:Nunito,system-ui,sans-serif;font-weight:900}
.top{background:linear-gradient(135deg,var(--vio),var(--pink) 60%,var(--sun));color:#fff;border-radius:26px;padding:22px 20px;box-shadow:0 12px 30px #7c5cff40;position:relative;overflow:hidden}
.top:before,.top:after{content:"";position:absolute;border-radius:50%;background:#ffffff22}.top:before{width:160px;height:160px;right:-40px;top:-60px}.top:after{width:90px;height:90px;right:70px;bottom:-50px}
.top .eyebrow{color:#ffffffd9;letter-spacing:.02em;font-size:15px;font-weight:800}.top .title{font-size:30px;line-height:1.1}.top .date{color:#ffffffcc}
.top{align-items:flex-start}.pill{white-space:nowrap;align-self:flex-start;background:#ffffff30;color:#fff;backdrop-filter:blur(4px);position:relative;z-index:1;font-size:13px}
.card{border:0;box-shadow:0 6px 22px #2b254012;border-radius:22px;border-top:5px solid var(--c,var(--vio));animation:rise .5s both}
.card:nth-of-type(2){--c:var(--vio)}.card:nth-of-type(3){--c:var(--sun)}.card:nth-of-type(4){--c:var(--sky)}.card:nth-of-type(5){--c:var(--pink)}.card:nth-of-type(6){--c:var(--mint)}.card:nth-of-type(7){--c:var(--sky)}.card:nth-of-type(8){--c:var(--vio)}.card:nth-of-type(9){--c:var(--sun)}.card:nth-of-type(10){--c:var(--pink)}.card:nth-of-type(11){--c:var(--mint)}
h2{color:var(--c,var(--ink))}
.fill{background:linear-gradient(90deg,var(--vio),var(--pink),var(--sun));background-size:200% 100%;animation:flow 3s linear infinite;transition:width .5s cubic-bezier(.3,1.4,.5,1)}
.track{height:12px}.percent{font-size:34px;background:linear-gradient(135deg,var(--vio),var(--pink));-webkit-background-clip:text;background-clip:text;color:transparent}
.stat{background:var(--sand);border-radius:16px}.stat:nth-child(4n+1){background:#fff4dc}.stat:nth-child(4n+2){background:#e5f6ff}.stat:nth-child(4n+3){background:#ffe8f2}.stat:nth-child(4n+4){background:#e6fbf4}
.item{padding:11px 0}.item input{appearance:none;-webkit-appearance:none;width:26px;height:26px;border-radius:50%;border:2.5px solid #cfc6e6;display:grid;place-items:center;cursor:pointer;transition:.2s}
.item input:checked{background:var(--c,var(--sage));border-color:var(--c,var(--sage));animation:pop .35s}
.item input:checked:after{content:"✓";color:#fff;font-weight:900;font-size:15px}
.item input:checked+label{color:var(--muted);text-decoration:line-through;text-decoration-color:var(--c,var(--sage))}
.item label{cursor:pointer;font-weight:700}.hint{font-weight:500}
.btn{border-radius:14px;font-weight:800;min-height:44px}.btn.primary{background:linear-gradient(135deg,var(--vio),var(--pink));border:0;color:#fff;box-shadow:0 6px 16px #7c5cff40}
.glasses{display:flex;gap:6px;flex-wrap:wrap;margin-top:12px}.glasses b{font-size:22px;filter:grayscale(1) opacity(.3);transition:.3s}.glasses b.on{filter:none;animation:pop .4s}
.rem.next{background:linear-gradient(90deg,#efe9ff,transparent);border-radius:12px;padding-left:8px}.rem.next time{color:var(--vio)}
.sw input:checked+i{background:linear-gradient(135deg,var(--vio),var(--pink))}
.alertbox{background:linear-gradient(135deg,#efe9ff,#ffe8f2)}
.quote{font-weight:800;color:var(--vio);font-size:15px;margin-top:10px}
.conf{position:fixed;top:-20px;width:10px;height:14px;z-index:30;border-radius:3px;animation:fall 2.6s ease-in forwards;pointer-events:none}
@keyframes pop{50%{transform:scale(1.3)}}@keyframes flow{to{background-position:-200% 0}}
@keyframes rise{from{opacity:0;transform:translateY(14px)}}@keyframes fall{to{transform:translateY(105vh) rotate(720deg);opacity:.9}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<main class="app">
<header class="top">
 <div><div class="eyebrow" id="greet">Hello Kanika ✨</div><div class="title">My Daily Tracker</div><div class="date" id="todayLabel"></div></div>
 <div class="pill" id="streakPill">🔥 Day 1</div>
</header>
<section class="card">
 <div class="progress-head"><div><b>Today's progress</b><div class="sub" id="progressText">0 of 20 habits completed</div></div><div class="percent" id="percent">0%</div></div>
 <div class="track"><div class="fill" id="progressFill"></div></div>
 <div class="quote" id="quote"></div>
 <div class="grid" style="margin-top:12px">
  <div class="stat"><b>7:30 AM</b><span>Wake up</span></div><div class="stat"><b>8:20 AM</b><span>Leave for office</span></div>
  <div class="stat"><b>7:45 PM</b><span>Room workout</span></div><div class="stat"><b>10:30 PM</b><span>Sleep target</span></div>
 </div>
</section>
<section class="card"><h2>⏰ Reminders</h2><div class="sub" id="nextText">Your routine alerts</div>
 <div id="remList"></div>
 <div class="alertbox"><b>Phone alarms that ring even when locked:</b> tap below once, open the downloaded file and choose <b>Samsung Calendar → Save</b>. All the reminders go in at once.
  <div class="row" style="margin-top:10px"><a class="btn primary" href="my-routine-reminders.ics" download>Add all to Samsung Calendar</a><button class="btn" id="notifBtn">Turn on app alerts</button></div>
  <div class="hint" id="notifState" style="margin-top:6px"></div></div>
</section>
<section class="card" data-section="morning"><h2>01 — Morning routine</h2><div class="sub">7:30 AM – 8:20 AM</div>
 <div class="item"><input type="checkbox" id="m1"><label for="m1">Wake up & drink water</label></div>
 <div class="item"><input type="checkbox" id="m2"><label for="m2">Freshen up and bath</label></div>
 <div class="item"><input type="checkbox" id="m3"><label for="m3">Morning skincare + sunscreen</label></div>
 <div class="item"><input type="checkbox" id="m4"><label for="m4">Hair care / combing</label></div>
 <div class="item"><input type="checkbox" id="m5"><label for="m5">Breakfast</label></div>
</section>
<section class="card"><h2>02 — Office & meals</h2><div class="sub">8:20 AM – 7:30 PM</div>
 <div class="grid"><div class="stat"><b>11:00 AM</b><span>Fruit / snack</span></div><div class="stat"><b>1–2 PM</b><span>Lunch</span></div><div class="stat"><b>4:30 PM</b><span>Tea & snack</span></div><div class="stat"><b>7:30 PM</b><span>Reach home</span></div></div>
</section>
<section class="card" data-section="workout"><h2>03 — Evening workout</h2><div class="sub">7:45 PM – 8:05 PM · Go at your own pace</div>
 <div class="item"><input type="checkbox" id="w1"><label for="w1">Jumping jacks <span class="hint">50 normally · up to 100 if comfortable</span></label></div>
 <div class="item"><input type="checkbox" id="w2"><label for="w2">Side bends <span class="hint">20 repetitions (10 each side)</span></label></div>
 <div class="item"><input type="checkbox" id="w3"><label for="w3">Arm raises <span class="hint">20 repetitions</span></label></div>
 <div class="item"><input type="checkbox" id="w4"><label for="w4">Jumps <span class="hint">15–20, only if comfortable</span></label></div>
 <div class="item"><input type="checkbox" id="w5"><label for="w5">Cool-down stretches <span class="hint">3–5 minutes</span></label></div>
</section>
<section class="card" data-section="care"><h2>04 — Skincare & haircare</h2><div class="sub">Evening self-care</div>
 <div class="item"><input type="checkbox" id="c1"><label for="c1">Night face wash</label></div>
 <div class="item"><input type="checkbox" id="c2"><label for="c2">Night moisturiser / skincare</label></div>
 <div class="item"><input type="checkbox" id="c3"><label for="c3">Under-eye care</label></div>
 <div class="item"><input type="checkbox" id="c4"><label for="c4">Hair care as needed</label></div>
 <div class="item"><input type="checkbox" id="c5"><label for="c5">Scalp / hair wash as scheduled</label></div>
</section>
<section class="card"><h2>05 — Water tracker</h2><div class="sub">A gentle reminder to hydrate; adjust your goal to your needs.</div>
 <div class="water"><div><strong><span id="waterCount">0</span> / 8</strong><div class="hint">glasses</div></div><div class="buttons"><button class="btn" id="waterMinus">−</button><button class="btn primary" id="waterPlus">+ Add glass</button></div></div>
 <div class="glasses" id="glasses"></div>
 <div class="track"><div class="fill" id="waterFill"></div></div>
</section>
<section class="card" data-section="habits"><h2>06 — Daily habits</h2>
 <div class="item"><input type="checkbox" id="h1"><label for="h1">Eat proper meals</label></div>
 <div class="item"><input type="checkbox" id="h2"><label for="h2">Take a little walk / movement</label></div>
 <div class="item"><input type="checkbox" id="h3"><label for="h3">Read or write something</label></div>
 <div class="item"><input type="checkbox" id="h4"><label for="h4">Personal growth / learning</label></div>
 <div class="item"><input type="checkbox" id="h5"><label for="h5">Avoid unnecessary late-night scrolling</label></div>
</section>
<section class="card"><h2>07 — Sleep tracker</h2><div class="sub">Aim for around 7.5–8 hours when possible.</div>
 <div class="row"><label for="sleepHours">Hours slept last night</label><select id="sleepHours"><option value="">Select</option><option>5</option><option>6</option><option>7</option><option>7.5</option><option>8</option><option>8.5</option><option>9</option></select></div>
</section>
<section class="card"><h2>08 — A note to myself</h2><div class="sub">What went well today? What can I improve tomorrow?</div><textarea id="journal" placeholder="Write a few thoughts about your day..."></textarea></section>
<section class="card"><h2>09 — Daily history</h2><div class="sub">Your completed days are saved on this device.</div><div id="historyList"><div class="hint">Your saved days will appear here.</div></div></section>
<div class="row" style="justify-content:space-between;margin:16px 2px"><button class="btn" id="saveDay">Save today's summary</button><button class="btn" id="resetDay">Reset today's checks</button></div>
<footer>Your routine, your pace. Progress over perfection. ♡<br>Data is stored in this browser on this device.</footer>
</main>
<div class="toast" id="toast"></div>
<script>
const ids=[...document.querySelectorAll('input[type=checkbox]')].map(x=>x.id);
const key='myDailyTracker.v1', today=()=>new Date().toLocaleDateString('en-CA');
let state={date:today(),checks:{},water:0,sleep:'',journal:''};
function load(){try{const all=JSON.parse(localStorage.getItem(key)||'{}');const saved=all[state.date];if(saved)state={...state,...saved};}catch(e){}}
function allData(){try{return JSON.parse(localStorage.getItem(key)||'{}')}catch(e){return {}}}
function persist(){const all=allData();all[state.date]={...state};localStorage.setItem(key,JSON.stringify(all));render()}
function render(){
 ids.forEach(id=>{document.getElementById(id).checked=!!state.checks[id]});
 document.getElementById('waterCount').textContent=state.water;
 document.getElementById('waterFill').style.width=Math.min(100,state.water/8*100)+'%';
 document.getElementById('sleepHours').value=state.sleep;
 document.getElementById('journal').value=state.journal;
 const n=ids.filter(id=>state.checks[id]).length,p=Math.round(n/ids.length*100);
 document.getElementById('percent').textContent=p+'%';
 document.getElementById('progressText').textContent=n+' of '+ids.length+' habits completed';
 document.getElementById('progressFill').style.width=p+'%';
 showHistory();lively(p);
}
function showHistory(){const el=document.getElementById('historyList'),all=allData(),entries=Object.entries(all).sort((a,b)=>b[0].localeCompare(a[0])).slice(0,14);
 el.innerHTML=entries.length?'':'<div class="hint">Your saved days will appear here.</div>';
 entries.forEach(([date,s])=>{const done=ids.filter(id=>s.checks&&s.checks[id]).length;const div=document.createElement('div');div.className='history-entry';const a=document.createElement('span');a.textContent=date;const b=document.createElement('b');b.textContent=done+'/'+ids.length+' habits · '+(s.water||0)+' glasses';div.append(a,b);el.append(div)});
}
ids.forEach(id=>document.getElementById(id).addEventListener('change',e=>{state.checks[id]=e.target.checked;persist()}));
document.getElementById('waterPlus').onclick=()=>{state.water=Math.min(30,state.water+1);persist()};
document.getElementById('waterMinus').onclick=()=>{state.water=Math.max(0,state.water-1);persist()};
document.getElementById('sleepHours').onchange=e=>{state.sleep=e.target.value;persist()};
document.getElementById('journal').oninput=e=>{state.journal=e.target.value;const all=allData();all[state.date]={...state};localStorage.setItem(key,JSON.stringify(all))};
document.getElementById('saveDay').onclick=()=>{persist();toast("Saved! 🎉 Today's summary is stored on this phone.")};
document.getElementById('resetDay').onclick=()=>{if(confirm("Clear today's checkmarks, water and journal? Saved history for earlier days will remain.")){state={date:today(),checks:{},water:0,sleep:'',journal:''};persist()}};
// ---- Lively bits ----
const QUOTES=['Small steps every day 🌱','You’ve got this, Kanika 💪','Progress over perfection ✨','One tick at a time ✅','Drink water, glow up 💧','Future you says thank you 🙌'];
let lastP=null;
function lively(p){
 const h=new Date().getHours();document.getElementById('greet').textContent=(h<12?'Good morning':h<17?'Good afternoon':h<21?'Good evening':'Good night')+', Kanika '+(h<12?'☀️':h<17?'🌤️':h<21?'🌇':'🌙');
 document.getElementById('quote').textContent=p===100?'Perfect day! 🎉 Every habit done.':p>=50?'More than halfway there — keep going! 🚀':QUOTES[new Date().getDate()%QUOTES.length];
 const g=document.getElementById('glasses');g.innerHTML='';for(let i=0;i<8;i++){const b=document.createElement('b');b.textContent='💧';if(i<state.water)b.className='on';g.append(b)}
 const all=allData();let st=0;const d=new Date();for(;;){const k=d.toLocaleDateString('en-CA');const s=all[k];const n=s&&s.checks?Object.values(s.checks).filter(Boolean).length:0;if(n>0){st++;d.setDate(d.getDate()-1)}else if(k===today()&&st===0){d.setDate(d.getDate()-1)}else break}
 document.getElementById('streakPill').textContent='🔥 '+st+' day'+(st===1?'':'s')+' streak';
 if(lastP!==null&&p===100&&lastP<100)confetti();lastP=p}
function confetti(){if(matchMedia('(prefers-reduced-motion: reduce)').matches)return;const cs=['#7c5cff','#ff5fa2','#ffb020','#2bb3ff','#19c39a'];
 for(let i=0;i<70;i++){const c=document.createElement('i');c.className='conf';c.style.left=Math.random()*100+'vw';c.style.background=cs[i%5];c.style.animationDelay=Math.random()*.6+'s';c.style.animationDuration=2+Math.random()*1.5+'s';document.body.append(c);setTimeout(()=>c.remove(),4500)}
 try{navigator.vibrate&&navigator.vibrate([60,40,60,40,120])}catch(e){}}
// ---- Reminders ----
const REMS=[
 {id:'r1',t:'07:30',name:'Wake up & drink water',days:'Daily'},
 {id:'r2',t:'08:00',name:'Breakfast',days:'Daily'},
 {id:'r3',t:'08:20',name:'Leave for office',days:'Mon–Sat'},
 {id:'r4',t:'11:00',name:'Fruit / snack + water',days:'Daily'},
 {id:'r5',t:'13:00',name:'Lunch break',days:'Daily'},
 {id:'r6',t:'16:30',name:'Tea & snack + water',days:'Daily'},
 {id:'r7',t:'19:45',name:'Room workout (20 min)',days:'Daily'},
 {id:'r8',t:'22:00',name:'Night skincare & haircare',days:'Daily'},
 {id:'r9',t:'22:15',name:'Phone down – wind down',days:'Daily'},
 {id:'r10',t:'22:30',name:'Sleep',days:'Daily'}];
const rkey='myDailyTracker.reminders';
let remOff={};try{remOff=JSON.parse(localStorage.getItem(rkey)||'{}')}catch(e){}
const fmt=t=>{let[h,m]=t.split(':').map(Number);const ap=h>=12?'PM':'AM';h=h%12||12;return h+':'+String(m).padStart(2,'0')+' '+ap};
const activeToday=r=>r.days==='Daily'||new Date().getDay()!==0;
function nextRem(){const n=new Date(),hm=String(n.getHours()).padStart(2,'0')+':'+String(n.getMinutes()).padStart(2,'0');return REMS.find(r=>!remOff[r.id]&&activeToday(r)&&r.t>hm)}
function renderRems(){const nx=nextRem(),el=document.getElementById('remList');el.innerHTML='';
 REMS.forEach(r=>{const d=document.createElement('div');d.className='rem'+(remOff[r.id]?' off':'')+(nx&&nx.id===r.id?' next':'');
  const tm=document.createElement('time');tm.textContent=fmt(r.t);const sp=document.createElement('span');sp.textContent=r.name;const sm=document.createElement('small');sm.textContent=r.days+(nx&&nx.id===r.id?' · next up':'');sp.append(sm);
  const sw=document.createElement('label');sw.className='sw';sw.setAttribute('aria-label','Reminder on/off: '+r.name);const cb=document.createElement('input');cb.type='checkbox';cb.checked=!remOff[r.id];cb.onchange=()=>{if(cb.checked)delete remOff[r.id];else remOff[r.id]=1;try{localStorage.setItem(rkey,JSON.stringify(remOff))}catch(e){}renderRems()};sw.append(cb,document.createElement('i'));
  d.append(tm,sp,sw);el.append(d)});
 document.getElementById('nextText').textContent=nx?'Next: '+nx.name+' at '+fmt(nx.t):'All done for today ✦';
 const st=('Notification' in window)?Notification.permission:'unsupported';
 document.getElementById('notifState').textContent=st==='granted'?'App alerts are on (they pop up while the app is open or recently used).':st==='denied'?'App alerts are blocked — allow notifications for this site in Chrome settings.':st==='unsupported'?'App alerts aren\'t supported in this browser.':'App alerts are off.';
 document.getElementById('notifBtn').style.display=st==='default'?'':'none'}
let swReg=null;const fired={};
function toast(m){const t=document.getElementById('toast');t.textContent=m;t.classList.add('show');clearTimeout(toast.h);toast.h=setTimeout(()=>t.classList.remove('show'),6000)}
function ring(r){toast('⏰ '+fmt(r.t)+' — '+r.name);try{navigator.vibrate&&navigator.vibrate([300,150,300])}catch(e){}
 try{if(Notification.permission==='granted'){const o={body:fmt(r.t)+' · My Daily Tracker',icon:'icon-192.png',badge:'icon-192.png',tag:r.id,vibrate:[300,150,300]};swReg?swReg.showNotification(r.name,o):new Notification(r.name,o)}}catch(e){}}
function tick(){const n=new Date();
 if(state.date!==today()){state={date:today(),checks:{},water:0,sleep:'',journal:''};load();render()}
 REMS.forEach(r=>{if(remOff[r.id]||!activeToday(r))return;const[h,m]=r.t.split(':').map(Number);const due=new Date();due.setHours(h,m,0,0);const k=r.id+today();const diff=n-due;if(diff>=0&&diff<5*60000&&!fired[k]){fired[k]=1;ring(r)}});
 renderRems()}
document.getElementById('notifBtn').onclick=()=>{try{Notification.requestPermission().then(renderRems)}catch(e){toast('Alerts not available here')}};
setInterval(tick,20000);document.addEventListener('visibilitychange',()=>{if(!document.hidden)tick()});
document.getElementById('todayLabel').textContent=new Date().toLocaleDateString(undefined,{weekday:'long',day:'numeric',month:'long',year:'numeric'});
load();render();tick();
if('serviceWorker' in navigator && location.protocol.startsWith('http'))navigator.serviceWorker.register('./sw.js').then(r=>swReg=r).catch(()=>{});
</script>
</body></html>
