# Slysie.github.io
<!doctype html><meta charset=utf-8><meta name=viewport content="width=device-width,initial-scale=1"><title>A-level Maths revision</title>
<style>:root{--b:#f6f7f9;--c:#fff;--t:#1c2030;--a:#4656d8}.d{--b:#12141b;--c:#1d202b;--t:#e8eaf2;--a:#97a3ff}
body{margin:auto;max-width:860px;padding:16px;background:var(--b);color:var(--t);font:16px system-ui}
button,select,input{font:inherit;padding:7px 11px;border-radius:8px;border:1px solid #8886;background:var(--c);color:var(--t);cursor:pointer;margin:2px}
.card{background:var(--c);border-radius:12px;padding:12px;margin:8px 0}img{width:100%;background:#fff;border-radius:6px;margin:4px 0}a{color:var(--a)}progress{width:100%}small{opacity:.7}</style>
<nav><button data-v=home>Progress</button><button data-v=list>Questions</button><button data-v=due>Mistakes</button><button data-v=timed>Timed set</button><button id=dk>Dark mode</button><button id=bk>Back up</button><button id=rs>Restore</button><input type=file id=f accept=.json hidden></nav><main id=m></main>
<script src=data.js></script><script>
const K='rev1',DAY=864e5;let S={r:{},dark:false},ok=true,timer,f={t:'',s:'',q:''};
try{S=JSON.parse(localStorage.getItem(K))||S}catch(e){ok=false}
const save=()=>{try{localStorage.setItem(K,JSON.stringify(S))}catch(e){ok=false;alert('Could not save. Use Back up.')}};
const theme=()=>document.body.parentElement.classList.toggle('d',S.dark);
const topics=[...new Set(Q.map(q=>q.topic))],isDue=q=>S.r[q.id]?.due<=Date.now();
const row=q=>{const r=S.r[q.id];return`<div class=card><button data-q=${q.id}>${q.name}</button> <small>${q.topic} · ${q.m?q.m+' marks':'no printed marks'} · ${r?'last '+r.got+'/'+r.of:'not tried'}</small></div>`};
const pct=t=>{const a=Q.filter(q=>q.topic==t&&S.r[q.id]);return a.length?a.reduce((s,q)=>s+S.r[q.id].got/S.r[q.id].of,0)/a.length:null};
function show(v){clearInterval(timer);const M=m;
if(v=='home'){M.innerHTML='<h2>Weakest topics first</h2>'+(ok?'':'<p><b>Saving is blocked in this browser.</b></p>')+topics.map(t=>[t,pct(t)]).sort((a,b)=>(a[1]??2)-(b[1]??2)).map(([t,p])=>`<div class=card><button data-t="${t}">${t}</button> ${p==null?'not tried yet':Math.round(p*100)+'%'} <small>${Q.filter(q=>q.topic==t&&S.r[q.id]).length} of ${Q.filter(q=>q.topic==t).length} tried</small><progress value=${p||0}></progress></div>`).join('')}
if(v=='list'){M.innerHTML=`<p><small>Source: Core Pure 1 textbook › Chapter 6 Matrices</small><br><input id=sq placeholder=Search value="${f.q}"><select id=st><option value="">All topics${topics.map(t=>`<option ${f.t==t?'selected':''}>${t}`).join('')}</select><select id=ss>${[['','Any status'],['new','Not tried'],['bad','Dropped marks']].map(([a,b])=>`<option value="${a}" ${f.s==a?'selected':''}>${b}`).join('')}</select><div id=L></div>`;
const up=()=>{f={q:sq.value,t:st.value,s:ss.value};L.innerHTML=Q.filter(q=>(q.name+q.topic).toLowerCase().includes(f.q.toLowerCase())&&(!f.t||q.topic==f.t)&&(!f.s||(f.s=='new'?!S.r[q.id]:S.r[q.id]&&S.r[q.id].got<S.r[q.id].of))).map(row).join('')||'Nothing matches.'};sq.oninput=st.onchange=ss.onchange=up;up()}
if(v=='due'){const all=Q.filter(q=>S.r[q.id]?.due);M.innerHTML='<h2>Due now</h2>'+(all.filter(isDue).map(row).join('')||'Nothing due.')+'<h2>Coming back later</h2>'+all.filter(q=>!isDue(q)).map(q=>row(q)+`<small>due ${new Date(S.r[q.id].due).toLocaleDateString()}</small>`).join('')}
if(v=='timed'){const set=Q.filter(q=>q.m).sort(()=>Math.random()-.5).slice(0,5),n=set.reduce((s,q)=>s+q.m,0);let left=Math.round(n*72);
M.innerHTML=`<h2>${n} marks · <span id=clk></span></h2><p>Work on paper. Mark afterwards.</p>`+set.map(q=>`<div class=card>${q.img.map(i=>`<img src="${i}">`).join('')}<button data-q=${q.id}>Finish and mark this one</button></div>`).join('');
const tick=()=>{clk.textContent=left>0?Math.floor(left/60)+':'+String(left%60).padStart(2,'0'):'Time up';left--};tick();timer=setInterval(tick,1000)}}
function open_(id){clearInterval(timer);const q=Q.find(x=>x.id==id),imgs=a=>a.map(i=>`<img src="${i}">`).join('');
m.innerHTML=`<h2>${q.name}</h2><small>Core Pure 1, printed page ${q.pp} (PDF page ${q.page})</small>${imgs(q.img)}<button id=rv>Show answer</button><div id=an hidden><p><b>Textbook answer</b> (not a mark scheme)</p>${imgs(q.ans)}${id=="mx13"?"<div class=card><b>AI-generated</b> answer to 13b (the book’s answer page omits it): the three planes meet in one common line (a sheaf).</div>":""}<p><a target=_blank href="${q.url}">Worked solutions: SolutionBank on PMT</a> (needs internet)</p><div class=card>I got <input id=g type=number min=0 size=4> out of <input id=o type=number min=1 size=4 value="${q.m||''}"> <button id=lg>Save mark</button></div></div>`;
rv.onclick=()=>an.hidden=false;
lg.onclick=()=>{const got=+g.value,of=+o.value;if(g.value===''||!(of>0)||got<0||got>of)return alert('Enter a mark from 0 up to the total.');const old=S.r[id],r={got,of};
if(got<of)Object.assign(r,{stage:0,due:Date.now()+DAY});else if(old?.due){const s=old.due<=Date.now()?old.stage+1:old.stage;if(s<3)Object.assign(r,{stage:s,due:s==old.stage?old.due:Date.now()+[1,3,7][s]*DAY})}
S.r[id]=r;save();show('home')};scrollTo(0,0)}
document.onclick=e=>{const d=e.target.dataset;if(d.v)show(d.v);if(d.q)open_(d.q);if(d.t){f={q:'',s:'',t:d.t};show('list')}};
dk.onclick=()=>{S.dark=!S.dark;theme();save()};
bk.onclick=()=>{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify(S)]));a.download='revision-backup.json';a.click()};
rs.onclick=()=>document.getElementById('f').click();
document.getElementById('f').onchange=async e=>{try{const d=JSON.parse(await e.target.files[0].text());if(!d.r)throw 0;S=d;save();theme();show('home')}catch(x){alert('That is not a backup file.')}};
theme();show('home');
</script>
