<!DOCTYPE html>
<html lang="zh-Hant" translate="no">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="google" content="notranslate">
<title>C++ while 與 do while 迴圈互動教室</title>
<style>
:root{--bg:#f4f7f6;--card:#fff;--tx:#25303b;--mut:#6b7885;--pri:#2980b9;--acc:#e67e22;--ok:#1e9e55;--bad:#c0392b;--bd:#d9e1e8;--hl:#fef3e2;--code:#1e2227;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14181c;--card:#1f252b;--tx:#e6ebef;--mut:#9aa7b3;--pri:#5dade2;--acc:#f0a04b;--ok:#4cd387;--bad:#ff7b6b;--bd:#35404a;--hl:#3a2d1c;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#14181c;--card:#1f252b;--tx:#e6ebef;--mut:#9aa7b3;--pri:#5dade2;--acc:#f0a04b;--ok:#4cd387;--bad:#ff7b6b;--bd:#35404a;--hl:#3a2d1c;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.6 'Segoe UI','Microsoft JhengHei',system-ui,sans-serif}
header{background:linear-gradient(135deg,#2c3e50,#2980b9);color:#fff;padding:10px 18px;display:flex;justify-content:space-between;align-items:center;gap:8px;position:sticky;top:env(safe-area-inset-top,0px);z-index:5}
header b{font-size:1.05rem}
main{max-width:1180px;margin:18px auto;padding:0 14px}
.slide{display:none;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:22px}
.slide.on{display:block}
h1,h2{margin:0 0 10px}h2{border-bottom:3px solid var(--pri);padding-bottom:6px}
h3{color:var(--acc);margin:14px 0 6px}
code{font-family:Consolas,monospace;background:var(--hl);padding:1px 6px;border-radius:4px}
.cover{text-align:center;padding:30px 8px}
.btn{border:0;border-radius:8px;padding:8px 16px;font-weight:700;color:#fff;background:var(--pri);cursor:pointer;font-size:.95rem}
.btn.g{background:var(--ok)}.btn.o{background:var(--acc)}.btn.m{background:#7f8c8d}.btn:disabled{opacity:.4;cursor:not-allowed}
.fmt{font:1.1rem Consolas,monospace;background:var(--code);color:#d8dee9;padding:16px;border-radius:10px;overflow-x:auto;white-space:pre;line-height:1.9}
.fmt b{padding:1px 4px;border-radius:4px;color:#111}.a{background:#7fc8f8}.b{background:#f9d56e}.c{background:#c4a1f0}.d{background:#8de0b0}
.grid4{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:12px 0}
.st{border:2px solid var(--bd);border-radius:8px;padding:8px;text-align:center;font-size:.9rem}
.st b{display:block;color:var(--pri)}
.tbl{overflow-x:auto}table{width:100%;border-collapse:collapse;margin:8px 0}th,td{border:1px solid var(--bd);padding:8px 10px;text-align:left}th{background:var(--pri);color:#fff}
.dbg{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:10px}
.dbg>div{min-width:0}
.card{border:1px solid var(--bd);border-radius:10px;padding:12px;background:var(--card);min-width:0}
.stk .card{margin-bottom:12px}
.ttl{font-weight:700;margin-bottom:8px;display:flex;justify-content:space-between;gap:6px;flex-wrap:wrap}
.ctl{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin:8px 0}
.ctl span{margin-left:auto;color:var(--acc);font-weight:700;font-size:.9rem}
.code{background:var(--code);color:#d8dee9;border-radius:8px;padding:8px 0;font:.92rem Consolas,monospace;overflow-x:auto}
.ln{white-space:pre;padding:2px 12px 2px 0;border-left:4px solid transparent}
.ln i{display:inline-block;width:32px;text-align:right;margin-right:12px;color:#7a8594;font-style:normal}
.ln.on{background:rgba(230,126,34,.3);border-left-color:#f39c12;color:#fff;font-weight:700}
.watch{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:10px 0}
.watch div{border:1px solid var(--bd);border-radius:6px;padding:6px;text-align:center}
.watch small{display:block;color:var(--mut)}.watch b{font:700 1.1rem Consolas,monospace}
.note{background:var(--hl);border-left:4px solid var(--acc);padding:8px 10px;border-radius:0 6px 6px 0;font-size:.92rem;min-height:3.4em}
.con{background:#111417;color:#2ecc71;font:.95rem Consolas,monospace;border-radius:8px;padding:8px 12px;margin-top:10px;min-height:56px}
.con small{display:block;color:#95a5a6;border-bottom:1px solid #2c3e50;margin-bottom:4px}
svg{width:100%;max-width:400px;display:block;margin:0 auto;font-size:12px}
svg .nd rect,svg .nd polygon{fill:var(--card);stroke:var(--mut);stroke-width:1.6}
svg .nd.on rect,svg .nd.on polygon{fill:var(--hl);stroke:var(--acc);stroke-width:3}
svg text{fill:var(--tx);text-anchor:middle;dominant-baseline:central}
svg .e{fill:none;stroke:var(--mut);stroke-width:1.5}
svg .l{fill:var(--pri);font-weight:700}
.q{margin:10px 0}.q pre{background:var(--code);color:#d8dee9;padding:10px;border-radius:8px;overflow-x:auto;margin:8px 0}
.tag{background:var(--acc);color:#fff;border-radius:10px;padding:1px 8px;font-size:.8rem;margin-left:6px}
.opt{display:block;width:100%;text-align:left;margin:6px 0;padding:8px 12px;border:2px solid var(--bd);border-radius:8px;background:var(--card);color:var(--tx);cursor:pointer;font-size:.95rem}
.opt:hover:not(:disabled){border-color:var(--pri)}.opt.ok{border-color:var(--ok);background:rgba(39,174,96,.15)}.opt.bad{border-color:var(--bad);background:rgba(192,57,43,.15)}
.exp{font-size:.9rem;color:var(--mut)}
.score{text-align:center;padding:18px;border:3px solid var(--acc);border-radius:12px;margin-top:12px}
.score strong{font-size:2.4rem;color:var(--acc)}
nav{position:sticky;bottom:0;background:var(--card);border-top:1px solid var(--bd);padding:8px 14px calc(8px + env(safe-area-inset-bottom,0px));display:flex;justify-content:center;align-items:center;gap:12px}
.dots{display:flex;gap:6px}.dots i{width:10px;height:10px;border-radius:50%;background:var(--bd);cursor:pointer}.dots i.on{background:var(--acc)}
@media(max-width:900px){.dbg{grid-template-columns:1fr}.grid4{grid-template-columns:1fr 1fr}}
</style>
</head>
<body>
<header><b>C++ while 與 do while 迴圈互動教室</b><span id="pg"></span></header>
<main>

<section class="slide cover">
  <h1>🔁 while 與 do while 迴圈</h1>
  <p>格式 → 逐步除錯 → while 與 do while 比較 → for 與 while 比較 → 課後練習</p>
  <div class="card" style="max-width:760px;margin:16px auto;text-align:left">
    <h3 style="margin-top:0">👋 學習引導</h3>
    <p>當我們「不確定要重複幾次」（例如：一直輸入直到猜對、密碼錯就重輸）時，<code>while</code> 與 <code>do while</code> 比 <code>for</code> 更自然。每個範例都有<b>左：流程圖、右：程式碼與變數</b>，請多按「下一步」，看橘色高亮如何同步移動。</p>
  </div>
  <button class="btn o" onclick="go(1)">👉 開始學習</button>
</section>

<section class="slide">
  <h2>1. while 迴圈：先判斷，再執行</h2>
  <div class="fmt"><b class="a">① 初始設定（寫在迴圈外）</b>
while ( <b class="b">② 條件判斷</b> ) {
    <b class="d">③ 迴圈主體</b>
    <b class="c">④ 更新變數（寫在主體內）</b>
}</div>
  <div class="grid4">
    <div class="st"><b>① 初始設定</b>int i = 1;<br>迴圈外，只做一次</div>
    <div class="st"><b>② 條件判斷</b>i &lt;= 5<br>true 進入；false 結束</div>
    <div class="st"><b>③ 迴圈主體</b>{ } 內的指令</div>
    <div class="st"><b>④ 更新變數</b>i++;<br>寫在主體最後，再回 ②</div>
  </div>
  <p><b>重點：</b>while 是「先判斷、後執行」。若一開始條件就不成立，主體<b>一次都不會執行</b>。</p>
  <p class="exp">⚠️ 與 for 不同，while 的更新變數要自己寫在主體裡；忘了寫 <code>i++</code>，條件永遠成立，就會變成<b>無窮迴圈</b>。</p>
</section>

<section class="slide">
  <h2>2. 範例①：while 迴圈 — 輸出 1 到 5</h2>
  <p>看看 <b>i++ 在主體內執行後，會回到 while 重新判斷條件</b>。</p>
  <div data-dbg data-k="while" data-s="1" data-l="5" data-title="while 範例 逐步除錯"></div>
</section>

<section class="slide">
  <h2>3. do while 迴圈：先執行，再判斷</h2>
  <div class="fmt"><b class="a">① 初始設定（寫在迴圈外）</b>
do {
    <b class="d">② 迴圈主體（一定先執行一次）</b>
    <b class="c">③ 更新變數</b>
} while ( <b class="b">④ 條件判斷</b> )<b class="b">;</b>   ← 結尾要加分號</div>
  <div class="grid4">
    <div class="st"><b>① 初始設定</b>迴圈外，只做一次</div>
    <div class="st"><b>② 執行主體</b>不管條件，直接做</div>
    <div class="st"><b>③ 更新變數</b>i++;</div>
    <div class="st"><b>④ 條件判斷</b>true 回到 ②；false 結束</div>
  </div>
  <p><b>重點：</b>do while 是「先執行、後判斷」，所以主體<b>至少會執行一次</b>。常用在「先輸入一次，再檢查對不對」的情境（如輸入密碼、選單）。</p>
</section>

<section class="slide">
  <h2>4. 範例②：do while 迴圈 — 輸出 1 到 3</h2>
  <p>注意流程圖：條件判斷在<b>主體之後</b>，true 時往回走到主體。</p>
  <div data-dbg data-k="do" data-s="1" data-l="3" data-title="do while 範例 逐步除錯"></div>
</section>

<section class="slide">
  <h2>5. while 與 do while 並排比較</h2>
  <div class="tbl"><table><thead><tr><th></th><th>while</th><th>do while</th></tr></thead><tbody>
  <tr><td>判斷時機</td><td>先判斷，再執行主體</td><td>先執行主體，再判斷</td></tr>
  <tr><td>最少執行次數</td><td>0 次（條件一開始不成立）</td><td>1 次（一定先做一次）</td></tr>
  <tr><td>語法結尾</td><td><code>}</code></td><td><code>} while (條件);</code> 要加分號</td></tr></tbody></table></div>
  <p>兩邊都從 <code>i = 10</code> 開始，條件是 <code>i &lt;= 5</code>（一開始就不成立）。按一次「下一步」兩邊同時前進：</p>
  <div id="c1-ctl"></div>
  <div class="dbg" id="c1"></div>
</section>

<section class="slide">
  <h2>6. for 與 while 並排比較（同樣輸出 1 到 5）</h2>
  <div class="tbl"><table><thead><tr><th></th><th>for</th><th>while</th></tr></thead><tbody>
  <tr><td>初始設定／更新</td><td>都集中寫在標頭一行</td><td>初始設定在迴圈外，更新寫在主體內</td></tr>
  <tr><td>適合情境</td><td>已知要跑幾次（1 到 N）</td><td>次數不確定，依條件決定（輸入到 0 為止）</td></tr>
  <tr><td>常見錯誤</td><td><code>)</code> 後誤加分號</td><td>忘記更新變數 → 無窮迴圈</td></tr></tbody></table></div>
  <p>左右流程圖幾乎相同，差別在「初始設定」與「更新」寫在哪裡。按「下一步」同步觀察：</p>
  <div id="c2-ctl"></div>
  <div class="dbg" id="c2"></div>
</section>

<section class="slide">
  <h2>7. 課後練習（5 題觀念 ＋ 1 題素養導向）</h2>
  <p class="exp">前 5 題每題 15 分，素養題 25 分，共 100 分。</p>
  <div id="quiz"></div>
</section>

</main>
<nav><button class="btn m" id="prev">◀ 上一頁</button><div class="dots" id="dots"></div><button class="btn" id="next">下一頁 ▶</button></nav>

<script>
const esc=s=>s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
const codeOf=({k,s,L})=>k==='for'?[`for (int i = ${s}; i <= ${L}; i++) {`,'    cout << i << " ";','}','cout << "完成";']
 :k==='while'?[`int i = ${s};`,`while (i <= ${L}) {`,'    cout << i << " ";','    i++;','}','cout << "完成";']
 :[`int i = ${s};`,'do {','    cout << i << " ";','    i++;',`} while (i <= ${L});`,'cout << "完成";'];

function trace(c){
  const{k,s,L}=c,S=[];let out='',i=s;
  const P=(node,line,note)=>S.push({node,line,i,out,note});
  const A=k==='for'?{cond:0,body:1,upd:0,end:3}:k==='while'?{cond:1,body:2,upd:3,end:5}:{cond:4,body:2,upd:3,end:5};
  const ok=()=>i<=L;
  P('init',0,k==='for'?`初始設定：宣告 i 並設為 ${s}（只做一次）。`:`先在迴圈外宣告 i 並設為 ${s}（只做一次）。`);
  if(k==='do'){
    do{
      out+=i+' ';P('body',2,`執行主體：輸出 ${i}${S.length===1?'（do while 不先判斷，一定先執行一次）':''}。`);
      i++;P('update',3,`執行 i++，i 變成 ${i}。`);
      P('cond',4,`主體之後才判斷 ${i} <= ${L} → ${ok()?'true，回到 do 再執行主體':'false，離開迴圈'}。`);
    }while(ok());
  }else while(true){
    P('cond',A.cond,`判斷 ${i} <= ${L} → ${ok()?'true，進入迴圈':'false，離開迴圈（主體一次都沒執行）'}。`);
    if(!ok())break;
    out+=i+' ';P('body',A.body,`執行主體：輸出 ${i}。`);
    i++;P('update',A.upd,k==='for'?`執行更新運算式 i++，i 變成 ${i}，回到條件判斷。`:`執行主體內的 i++，i 變成 ${i}，回到 while 重新判斷。`);
  }
  out+='完成';P('end',A.end,'迴圈結束，執行迴圈後的敘述：輸出「完成」。');
  return S;
}
const STAGE={init:'初始設定',cond:'條件判斷',body:'執行主體',update:'更新 i++',end:'迴圈結束'};

function flow(uid,c){
  const{k,s,L}=c;
  const rect=(q,x,y,t,w=130)=>`<g class="nd" data-k="${q}"><rect x="${x-w/2}" y="${y-15}" width="${w}" height="30" rx="6"/><text x="${x}" y="${y}">${t}</text></g>`;
  const dia=(q,x,y,t)=>`<g class="nd" data-k="${q}"><polygon points="${x},${y-24} ${x+64},${y} ${x},${y+24} ${x-64},${y}"/><text x="${x}" y="${y}">${t}</text></g>`;
  const T=k==='for'?[`① i = ${s}`,`② i &lt;= ${L} ?`,'③ 輸出 i','④ i++']:k==='while'?[`i = ${s}（迴圈外）`,`i &lt;= ${L} ?`,'輸出 i','i++（主體內）']:[`i = ${s}`,'輸出 i','i++',`i &lt;= ${L} ?`];
  let n,E;
  if(k==='do'){
    n=rect('init',110,28,T[0])+rect('body',110,92,T[1])+rect('update',110,160,T[2])+dia('cond',110,236,T[3])+rect('end',262,236,'結束迴圈',100);
    E=[['M110 43V77'],['M110 107V145'],['M110 175V212'],['M174 236H212','False',193,226],['M46 236H14V92H45','True',31,222]];
  }else{
    n=rect('init',110,28,T[0])+dia('cond',110,92,T[1])+rect('body',110,170,T[2])+rect('update',110,244,T[3])+rect('end',262,92,'結束迴圈',100);
    E=[['M110 43V68'],['M110 116V155','True',128,138],['M110 185V229'],['M45 244H14V92H46'],['M174 92H212','False',193,82]];
  }
  const ed=E.map(e=>`<path class="e" d="${e[0]}" marker-end="url(#${uid}-ar)"/>`+(e[1]?`<text class="l" x="${e[2]}" y="${e[3]}">${e[1]}</text>`:'')).join('');
  return `<svg id="${uid}-svg" viewBox="0 0 330 275"><defs><marker id="${uid}-ar" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0L8 4L0 8z" style="fill:var(--mut)"/></marker></defs>${ed}${n}</svg>`;
}
const ctrlHTML=p=>`<div class="ctl"><button class="btn m" id="${p}-reset">⏮ 重置</button><button class="btn" id="${p}-step">⏭ 下一步</button><button class="btn g" id="${p}-auto">▶ 自動播放</button><span id="${p}-cnt"></span></div>`;
function panel(uid,c,chart,title,ctrl){
  const right=`<div class="card"><div class="ttl">🐞 ${title}</div>${ctrl?ctrlHTML(uid):''}<div class="code" id="${uid}-code"></div>
  <div class="watch"><div><small>變數 i</small><b id="${uid}-i"></b></div><div><small>目前階段</small><b id="${uid}-st" style="font-size:.95rem"></b></div></div>
  <div class="note" id="${uid}-note"></div><div class="con"><small>💻 Console 輸出 (cout)</small><span id="${uid}-out"></span></div></div>`;
  return chart?`<div class="card"><div class="ttl">📊 流程圖（對照右側）</div>${flow(uid,c)}</div>`+right:right;
}
function Dbg(uid,c){
  const T=trace(c),C=codeOf(c),$=s=>document.getElementById(uid+'-'+s);
  return{n:T.length,show(i){
    const s=i<0?null:T[i];
    $('code').innerHTML=C.map((l,x)=>`<div class="ln${s&&s.line===x?' on':''}"><i>${x+1}</i>${esc(l)}</div>`).join('');
    $('i').textContent=s?s.i:'未宣告';
    $('st').textContent=s?STAGE[s.node]:'準備開始';
    $('note').textContent=s?s.note:'按「下一步」開始追蹤。';
    $('out').textContent=s?s.out:'';
    document.querySelectorAll(`#${uid}-svg .nd`).forEach(e=>e.classList.toggle('on',!!s&&e.dataset.k===s.node));
  }};
}
const timers=[];
function Ctl(p,ds){
  let idx=-1,t=null;const len=Math.max(...ds.map(d=>d.n)),$=s=>document.getElementById(p+'-'+s);
  const stop=()=>{if(t){clearInterval(t);t=null}$('auto').textContent='▶ 自動播放'};
  function go(n){
    idx=Math.max(-1,Math.min(len-1,n));
    ds.forEach(d=>d.show(idx<0?-1:Math.min(idx,d.n-1)));
    $('cnt').textContent=`步驟：${idx+1} / ${len}`;$('step').disabled=idx>=len-1;
    if(idx>=len-1)stop();
  }
  $('reset').onclick=()=>{stop();go(-1)};
  $('step').onclick=()=>{stop();go(idx+1)};
  $('auto').onclick=()=>{if(t){stop();return}if(idx>=len-1)go(-1);$('auto').textContent='⏸ 暫停';t=setInterval(()=>go(idx+1),900)};
  timers.push(stop);go(-1);
}
document.querySelectorAll('[data-dbg]').forEach((el,x)=>{
  const c={k:el.dataset.k,s:+el.dataset.s,L:+el.dataset.l},uid='d'+x;
  el.className='dbg';
  el.innerHTML=`<div class="stk">`+'<div class="card"><div class="ttl">📊 流程圖（對照右側）</div>'+flow(uid,c)+'</div></div><div class="stk">'+panel(uid,c,false,el.dataset.title,true)+'</div>';
  Ctl(uid,[Dbg(uid,c)]);
});
(function(){
  const W={k:'while',s:10,L:5},D={k:'do',s:10,L:5};
  document.getElementById('c1-ctl').innerHTML=ctrlHTML('c1');
  document.getElementById('c1').innerHTML='<div class="stk"><h3 style="margin-top:0">🔵 while（先判斷）</h3>'+panel('w1',W,false,'while 逐步',false)+'</div><div class="stk"><h3 style="margin-top:0">🟠 do while（先執行）</h3>'+panel('w2',D,false,'do while 逐步',false)+'</div>';
  Ctl('c1',[Dbg('w1',W),Dbg('w2',D)]);
  const F={k:'for',s:1,L:5},V={k:'while',s:1,L:5};
  document.getElementById('c2-ctl').innerHTML=ctrlHTML('c2');
  document.getElementById('c2').innerHTML='<div class="stk"><h3 style="margin-top:0">🔵 for 版本</h3>'+panel('f1',F,true,'for 逐步',false)+'</div><div class="stk"><h3 style="margin-top:0">🟠 while 版本</h3>'+panel('f2',V,true,'while 逐步',false)+'</div>';
  Ctl('c2',[Dbg('f1',F),Dbg('f2',V)]);
})();

/* ---------- 課後練習 ---------- */
const Q=[
{q:'關於 while 迴圈，下列敘述何者正確？',c:'',o:['先執行主體，再判斷條件','先判斷條件，成立才執行主體；一開始不成立就一次都不執行','一定至少執行一次','執行次數必須事先固定'],a:1,e:'while 是「先判斷、後執行」，所以最少可能執行 0 次。'},
{q:'執行下列程式，會輸出什麼？',c:'int i = 10;\ndo {\n    cout << i << " ";\n    i++;\n} while (i <= 5);',o:['沒有任何輸出','10 11','10','無窮迴圈'],a:2,e:'do while 先執行：輸出 10，i 變 11，再判斷 11 <= 5 為 false 就結束。'},
{q:'下列程式會發生什麼事？',c:'int i = 1;\nwhile (i <= 3) {\n    cout << i << " ";\n}',o:['無窮迴圈：主體內忘了更新 i，條件永遠成立','輸出 1 2 3','沒有任何輸出','編譯錯誤'],a:0,e:'while 要自己在主體內寫 i++；沒有更新，i 永遠是 1，條件永遠為 true。'},
{q:'下列哪一種 do while 的寫法是正確的？',c:'',o:['do { ... } while (i <= 5)','while { ... } do (i <= 5);','do (i <= 5) { ... }','do { ... } while (i <= 5);'],a:3,e:'do while 的條件在後面，而且 while (條件) 後面一定要加分號。'},
{q:'執行下列程式，輸出的 sum 是多少？',c:'int n = 3, sum = 0;\nwhile (n > 0) {\n    sum += n;\n    n--;\n}\ncout << sum;',o:['5','6','3','0'],a:1,e:'n = 3、2、1 各加一次：3 + 2 + 1 = 6，n 變 0 時條件不成立而結束。'},
{tag:1,q:'【素養題】小明為班上設計「猜數字遊戲」：電腦先想好一個數字，玩家「至少要猜一次」，猜錯就繼續猜，直到猜對為止。最適合使用哪種寫法，理由是什麼？',c:'',o:['for 迴圈，因為猜的次數是固定的','while 迴圈，因為一開始就要先判斷玩家是否猜對','do while 迴圈，因為必須先猜一次，才有答案可以判斷是否猜對','不需要迴圈，寫一次猜測就好'],a:2,e:'玩家還沒猜之前，沒有答案可判斷，所以要「先執行（猜）、後判斷（對不對）」。這與 ATM 先輸入密碼再驗證是同樣的邏輯。'}];
const PT=i=>Q[i].tag?25:15;
let ans=[];
function quiz(){
  ans=[];
  document.getElementById('quiz').innerHTML=Q.map((q,qi)=>`<div class="card q"><b>第 ${qi+1} 題</b>${q.tag?'<span class="tag">🌟 素養導向</span>':''}　${q.q}${q.c?`<pre>${esc(q.c)}</pre>`:''}${q.o.map((o,oi)=>`<button class="opt" data-q="${qi}" data-o="${oi}">${'ABCD'[oi]}. ${esc(o)}</button>`).join('')}<div class="exp" id="ex${qi}"></div></div>`).join('')+'<div id="res"></div>';
}
document.getElementById('quiz').addEventListener('click',e=>{
  const b=e.target.closest('.opt');
  if(b){
    const qi=+b.dataset.q,oi=+b.dataset.o;if(ans[qi]!==undefined)return;
    ans[qi]=oi;const q=Q[qi];
    document.querySelectorAll(`.opt[data-q="${qi}"]`).forEach((x,k)=>{x.disabled=true;if(k===q.a)x.classList.add('ok');else if(k===oi)x.classList.add('bad')});
    document.getElementById('ex'+qi).textContent=(oi===q.a?'✅ 答對了！':'❌ 答錯了。')+q.e;
    if(Q.every((_,k)=>ans[k]!==undefined)){
      const n=Q.filter((q,k)=>ans[k]===q.a).length,sc=Q.reduce((t,q,k)=>t+(ans[k]===q.a?PT(k):0),0);
      document.getElementById('res').innerHTML=`<div class="score"><div>🎉 測驗完成</div><strong>${sc} 分</strong><div>答對 ${n} / ${Q.length} 題</div><p>${sc>=85?'太棒了，觀念非常紮實！':sc>=60?'不錯！回到前面的逐步除錯再追蹤幾次會更熟。':'沒關係，建議重看範例的逐步除錯與比較頁。'}</p><button class="btn o" id="retry">🔁 重新作答</button></div>`;
      document.getElementById('res').scrollIntoView({behavior:'smooth',block:'center'});
    }
  }
  if(e.target.id==='retry')quiz();
});
quiz();

/* ---------- 簡報導覽 ---------- */
const S=[...document.querySelectorAll('.slide')];let cur=0;
const dots=document.getElementById('dots');
dots.innerHTML=S.map((_,i)=>`<i data-i="${i}"></i>`).join('');
dots.onclick=e=>{if(e.target.dataset.i)go(+e.target.dataset.i)};
function go(n){
  timers.forEach(f=>f());cur=Math.max(0,Math.min(S.length-1,n));
  S.forEach((s,i)=>s.classList.toggle('on',i===cur));
  [...dots.children].forEach((d,i)=>d.classList.toggle('on',i===cur));
  document.getElementById('pg').textContent=`第 ${cur+1} / ${S.length} 頁`;
  document.getElementById('prev').disabled=cur===0;document.getElementById('next').disabled=cur===S.length-1;
  window.scrollTo({top:0});
}
document.getElementById('prev').onclick=()=>go(cur-1);
document.getElementById('next').onclick=()=>go(cur+1);
document.addEventListener('keydown',e=>{if(e.key==='ArrowRight')go(cur+1);if(e.key==='ArrowLeft')go(cur-1)});
go(0);
</script>
</body>
</html>
