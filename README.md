<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CodeWay – Code help for everyone</title>
<style>
:root{--bg:#f6f7fb;--card:#fff;--ink:#14213d;--mute:#5b6478;--line:#d9deea;--accent:#0f8f7e;--accent-ink:#fff;--sun:#ffc857;--bad:#c93a4e;--good:#1a8a4a;--code:#101828;--codeink:#e6edf7}
@media (prefers-color-scheme:dark){:root{--bg:#0e1424;--card:#171f35;--ink:#eef1f8;--mute:#9aa4bb;--line:#2a3550;--accent:#35c4af;--accent-ink:#06201b;--bad:#ff7487;--good:#4fd68a}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.55 "Segoe UI",system-ui,sans-serif}
header{display:flex;flex-wrap:wrap;align-items:center;gap:12px 24px;padding:14px 20px;border-bottom:2px solid var(--ink);background:var(--card)}
.logo{font:700 22px ui-monospace,Menlo,Consolas,monospace;margin-right:auto}
.logo b{background:var(--sun);color:#14213d;padding:0 6px;border-radius:4px}
nav{display:flex;gap:6px;flex-wrap:wrap}
nav a{color:var(--ink);text-decoration:none;padding:8px 14px;border-radius:8px;font-weight:600}
nav a:hover{background:var(--bg)}
nav a.on{background:var(--ink);color:var(--card)}
a:focus-visible,button:focus-visible,textarea:focus-visible,input:focus-visible{outline:3px solid var(--sun);outline-offset:2px}
main{max-width:860px;margin:0 auto;padding:28px 20px 60px}
.page{display:none}.page.on{display:block}
h1{font-size:clamp(30px,6vw,46px);line-height:1.1;margin:.2em 0 .3em}
h2{margin:1.2em 0 .4em}
p.lead{font-size:19px;color:var(--mute);max-width:60ch}
.levels{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:14px;margin:22px 0}
.lv{text-align:left;border:2px solid var(--line);background:var(--card);color:var(--ink);border-radius:12px;padding:16px;cursor:pointer;font:inherit}
.lv strong{display:block;font-size:20px}
.lv span{color:var(--mute);font-size:15px}
.lv[aria-pressed=true]{border-color:var(--accent);box-shadow:6px 6px 0 var(--accent)}
.row{display:flex;flex-wrap:wrap;gap:12px;align-items:center;margin:12px 0}
.seg{display:inline-flex;border:2px solid var(--ink);border-radius:10px;overflow:hidden}
.seg button{border:0;background:var(--card);color:var(--ink);padding:10px 16px;font:600 16px inherit;cursor:pointer}
.seg button[aria-pressed=true]{background:var(--ink);color:var(--card)}
.btn{background:var(--accent);color:var(--accent-ink);border:0;border-radius:10px;padding:11px 18px;font:700 16px inherit;cursor:pointer}
.btn.alt{background:var(--card);color:var(--ink);border:2px solid var(--ink)}
.box{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:18px;margin:14px 0}
textarea,input[type=text]{width:100%;border:2px solid var(--line);border-radius:10px;background:var(--card);color:var(--ink);padding:12px;font:15px/1.5 ui-monospace,Menlo,Consolas,monospace}
textarea.code{background:var(--code);color:var(--codeink);min-height:150px;border-color:var(--code)}
pre{background:var(--code);color:var(--codeink);padding:14px;border-radius:10px;overflow-x:auto;margin:10px 0}
.res{margin-top:12px;padding:12px;border-radius:10px;font-weight:600}
.res.ok{background:rgba(26,138,74,.16);color:var(--good)}.res.no{background:rgba(201,58,78,.14);color:var(--bad)}
.hint{border-left:5px solid var(--sun);padding:8px 14px;margin:12px 0;background:var(--card)}
.nohelp{color:var(--mute);font-style:italic}
.chat{max-height:360px;overflow:auto;display:flex;flex-direction:column;gap:10px;padding:4px}
.msg{padding:10px 14px;border-radius:12px;max-width:85%;white-space:pre-wrap}
.msg.me{align-self:flex-end;background:var(--ink);color:var(--card)}
.msg.ai{align-self:flex-start;background:var(--card);border:1px solid var(--line)}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
.chip{border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:99px;padding:6px 12px;cursor:pointer;font:inherit;font-size:14px}
.rev{border-left:6px solid var(--line)}.rev.good{border-color:var(--good)}.rev.bad{border-color:var(--bad)}
.stars button{background:none;border:0;font-size:30px;cursor:pointer;color:var(--line);padding:0 2px}.stars button.on{color:#e8a400}
.meta{color:var(--mute);font-size:14px}
</style>
</head>
<body>
<header>
  <div class="logo">Code<b>Way</b></div>
  <nav aria-label="Main">
    <a href="#home">Home</a><a href="#learn">Practice</a><a href="#helper">AI Helper</a><a href="#reviews">Reviews</a>
  </nav>
</header>
<main>

<section id="home" class="page">
  <h1>Learn to code your way.</h1>
  <p class="lead">Pick your level. Choose whether you want help or want to try alone. Everyone starts somewhere, and everyone is welcome.</p>
  <h2>1. Choose your level</h2>
  <div class="levels" id="levels"></div>
  <h2>2. Choose your help</h2>
  <div class="seg" id="helpSeg" role="group" aria-label="Help setting">
    <button data-h="on">Help me</button><button data-h="off">No help</button>
  </div>
  <p class="meta" id="helpNote"></p>
  <div class="row"><a class="btn" href="#learn" style="text-decoration:none">Start practicing</a></div>
</section>

<section id="learn" class="page">
  <h1 id="lTitle"></h1>
  <div class="row"><span class="meta" id="lMeta"></span><button class="btn alt" id="toggleHelp"></button></div>
  <div class="box">
    <p id="task"></p>
    <label for="code" class="meta">Write your JavaScript here:</label>
    <textarea id="code" class="code" spellcheck="false"></textarea>
    <div class="row">
      <button class="btn" id="run">Check my code</button>
      <button class="btn alt" id="hintBtn">Show a hint</button>
      <button class="btn alt" id="solBtn">Show solution</button>
    </div>
    <div id="res" aria-live="polite"></div>
    <div id="helpArea"></div>
  </div>
</section>

<section id="helper" class="page">
  <h1>AI Helper</h1>
  <p class="lead">Ask a coding question. It answers for your level and runs right in your browser. No account needed.</p>
  <div class="box">
    <div class="chat" id="chat" aria-live="polite"></div>
    <div class="chips" id="chips"></div>
    <div class="row"><input type="text" id="q" placeholder="Ask about loops, functions, arrays, bugs..." aria-label="Your question" style="flex:1;font-family:inherit"><button class="btn" id="ask">Ask</button></div>
  </div>
  <p class="meta" id="aiNote"></p>
</section>

<section id="reviews" class="page">
  <h1>Reviews</h1>
  <p class="lead">Tell us what's good and what's bad. Both help us improve.</p>
  <div class="box">
    <div class="seg" id="kind" role="group" aria-label="Type of review">
      <button data-k="good" aria-pressed="true">Good</button><button data-k="bad" aria-pressed="false">Bad</button>
    </div>
    <div class="stars" id="stars" aria-label="Rating"></div>
    <label for="rtext" class="meta">What did you think?</label>
    <textarea id="rtext" rows="3" style="font-family:inherit" placeholder="The hints were clear... / The Perfect level was too hard..."></textarea>
    <div class="row"><button class="btn" id="post">Post review</button><span id="rmsg" class="meta" aria-live="polite"></span></div>
  </div>
  <div class="row"><strong id="avg"></strong>
    <div class="seg" id="filter"><button data-f="all" aria-pressed="true">All</button><button data-f="good" aria-pressed="false">Good</button><button data-f="bad" aria-pressed="false">Bad</button></div>
  </div>
  <div id="list"></div>
  <p class="meta">Reviews are saved only in this browser on this device.</p>
</section>

</main>
<script>
const $=s=>document.querySelector(s);
const store={get(k,d){try{const v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return d}},set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}};
const LEVELS={
 Beginner:{blurb:"New to code. Small steps.",task:"Write a function named double that takes a number n and returns n times 2.",start:"function double(n) {\n  // your code\n}",hint:"A function sends back an answer with the word return. Try: return n * 2;",sol:"function double(n) {\n  return n * 2;\n}",test:f=>f(4)===8&&f(0)===0&&f(-3)===-6,fn:"double"},
 Pro:{blurb:"You know basics. Work with arrays.",task:"Write a function named sum that takes an array of numbers and returns their total.",start:"function sum(arr) {\n  // your code\n}",hint:"Use arr.reduce((total, x) => total + x, 0).",sol:"function sum(arr) {\n  return arr.reduce((t, x) => t + x, 0);\n}",test:f=>f([1,2,3])===6&&f([])===0&&f([-1,1,5])===5,fn:"sum"},
 Great:{blurb:"Strings and logic.",task:"Write a function named isPalindrome that returns true if a string reads the same backward, ignoring case and non-letters.",start:"function isPalindrome(s) {\n  // your code\n}",hint:"Clean the string with s.toLowerCase().replace(/[^a-z0-9]/g, ''). Then compare it to its reverse.",sol:"function isPalindrome(s) {\n  const c = s.toLowerCase().replace(/[^a-z0-9]/g, '');\n  return c === [...c].reverse().join('');\n}",test:f=>f('Racecar')===true&&f('A man, a plan, a canal: Panama')===true&&f('hello')===false,fn:"isPalindrome"},
 Perfect:{blurb:"Speed and clean design.",task:"Write a function named fib that returns the nth Fibonacci number (fib(0)=0, fib(1)=1). It must handle fib(60) instantly.",start:"function fib(n) {\n  // your code\n}",hint:"Plain recursion is far too slow. Loop from 0 to n and keep the last two values.",sol:"function fib(n) {\n  let a = 0, b = 1;\n  for (let i = 0; i < n; i++) [a, b] = [b, a + b];\n  return a;\n}",test:f=>f(0)===0&&f(1)===1&&f(10)===55&&f(60)===1548008755920,fn:"fib"}
};
let level=store.get('level','Beginner'), help=store.get('help','on');
function setLevel(l){level=l;store.set('level',l);renderHome();loadTask()}
function setHelp(h){help=h;store.set('help',h);renderHome();renderHelp()}
function renderHome(){
 $('#levels').innerHTML=Object.keys(LEVELS).map(l=>`<button class="lv" data-l="${l}" aria-pressed="${l===level}"><strong>${l}</strong><span>${LEVELS[l].blurb}</span></button>`).join('');
 document.querySelectorAll('#levels .lv').forEach(b=>b.onclick=()=>setLevel(b.dataset.l));
 document.querySelectorAll('#helpSeg button').forEach(b=>{b.setAttribute('aria-pressed',b.dataset.h===help);b.onclick=()=>setHelp(b.dataset.h)});
 $('#helpNote').textContent=help==='on'?'Help is on: you get hints, solutions and the AI Helper.':'Help is off: you try alone. You only see pass or fail.';
}
function loadTask(){
 const L=LEVELS[level];$('#lTitle').textContent=level+' challenge';$('#lMeta').textContent='Help is '+help;
 $('#task').textContent=L.task;$('#code').value=L.start;$('#res').innerHTML='';$('#helpArea').innerHTML='';renderHelp();
}
function renderHelp(){
 $('#lMeta').textContent='Help is '+help;
 $('#toggleHelp').textContent=help==='on'?'Turn help off':'Turn help on';
 $('#hintBtn').hidden=$('#solBtn').hidden=help!=='on';
 if(help!=='on')$('#helpArea').innerHTML='<p class="nohelp">No help mode. You can do this.</p>';else if($('#helpArea').querySelector('.nohelp'))$('#helpArea').innerHTML='';
}
$('#toggleHelp').onclick=()=>setHelp(help==='on'?'off':'on');
$('#hintBtn').onclick=()=>{$('#helpArea').innerHTML='<div class="hint"><strong>Hint:</strong> '+LEVELS[level].hint+'</div>'};
$('#solBtn').onclick=()=>{const p=document.createElement('pre');p.textContent=LEVELS[level].sol;$('#helpArea').innerHTML='<p><strong>One solution:</strong></p>';$('#helpArea').appendChild(p)};
$('#run').onclick=()=>{
 const L=LEVELS[level],out=$('#res');
 try{
  const f=new Function($('#code').value+'\nreturn typeof '+L.fn+'==="function"?'+L.fn+':null;')();
  if(!f){out.innerHTML='<div class="res no">Define a function named '+L.fn+'.</div>';return}
  const t0=performance.now(),ok=L.test(f),ms=performance.now()-t0;
  if(ok&&ms<1500)out.innerHTML='<div class="res ok">Passed. Nice work!</div>';
  else out.innerHTML='<div class="res no">'+(ok?'Correct but too slow. Make it faster.':'Not yet. Some tests failed.')+(help==='on'?' Try the hint.':'')+'</div>';
 }catch(e){const d=document.createElement('div');d.className='res no';d.textContent='Error: '+e.message+(help==='on'?' Check for typos and missing brackets.':'');out.innerHTML='';out.appendChild(d)}
};

/* AI helper: built-in, rule-based */
const KB=[
 {k:['loop','for ','while','repeat'],a:{Beginner:"A loop repeats code. Example:\nfor (let i = 0; i < 3; i++) {\n  console.log(i);\n}\nThis prints 0, 1, 2.",Pro:"Use for...of for arrays and .map/.filter for transforming data. Avoid changing an array while looping over it.",Great:"Pick the right tool: for...of for side effects, map/filter/reduce for data. Watch for off-by-one errors in the loop bounds.",Perfect:"Prefer O(n) single passes. Replace nested loops with a Map or Set lookup to drop O(n²) to O(n)."}},
 {k:['function','return','parameter'],a:{Beginner:"A function is a reusable recipe:\nfunction add(a, b) {\n  return a + b;\n}\nCall it with add(2, 3).",Pro:"Arrow functions are shorter: const add = (a, b) => a + b. Use default values like (a, b = 0).",Great:"Keep functions small and single-purpose. Return early to avoid deep nesting.",Perfect:"Make functions pure where possible: same input, same output, no hidden side effects. That makes them easy to test."}},
 {k:['array','list'],a:{Beginner:"An array is an ordered list: const nums = [1, 2, 3]. Use nums[0] for the first item and nums.push(4) to add one.",Pro:"Learn map, filter and reduce. nums.map(x => x * 2) makes a new array with each item doubled.",Great:"Know which methods mutate (push, sort, splice) and which return new arrays (map, filter, slice). Use [...arr] to copy.",Perfect:"Sorting is O(n log n). For repeated lookups, convert to a Set or Map first."}},
 {k:['bug','error','undefined','not working','fix'],a:{Beginner:"Read the red error message first. It names the line. Common causes: missing bracket, a typo in a name, or a missing return.",Pro:"Use console.log to inspect values, and the browser DevTools debugger to step through the code.",Great:"Reproduce the bug with the smallest input you can. Then check your assumptions one by one.",Perfect:"Write a failing test first, fix it, and keep the test. Check edge cases: empty, null, huge, negative."}},
 {k:['variable','const','let','var'],a:{Beginner:"A variable stores a value. Use const when it won't change and let when it will: const name = 'Sam'; let score = 0;",Pro:"Prefer const by default. Avoid var because it is function-scoped and hoisted.",Great:"Understand block scope: a let inside { } does not exist outside it.",Perfect:"Minimize mutable state. Immutable data makes bugs far easier to track down."}},
 {k:['recursion','recursive','fibonacci'],a:{Beginner:"Recursion means a function calls itself. It needs a stopping case so it doesn't run forever.",Pro:"Every recursive function needs a base case and a step that moves toward it.",Great:"Recursion can overflow the call stack on deep input. A loop may be safer.",Perfect:"Use memoization or iteration to avoid repeating work. Naive fib is O(2^n); a loop is O(n)."}}
];
const chips=['How do loops work?','Explain functions','Help with arrays','I have a bug','What is recursion?'];
function say(t,who){const d=document.createElement('div');d.className='msg '+who;d.textContent=t;$('#chat').appendChild(d);$('#chat').scrollTop=1e9}
function answer(q){
 if(help!=='on')return "Help is turned off. Turn it on from the Home page to get answers.";
 const s=q.toLowerCase(),m=KB.find(e=>e.k.some(w=>s.includes(w.trim())));
 return m?m.a[level]:"I don't know that one yet. Try asking about loops, functions, arrays, variables, bugs or recursion. Short, specific questions work best.";
}
function ask(q){q=q.trim();if(!q)return;say(q,'me');say(answer(q),'ai');$('#q').value=''}
$('#ask').onclick=()=>ask($('#q').value);
$('#q').onkeydown=e=>{if(e.key==='Enter')ask(e.target.value)};
$('#chips').innerHTML=chips.map(c=>`<button class="chip">${c}</button>`).join('');
document.querySelectorAll('.chip').forEach(c=>c.onclick=()=>ask(c.textContent));
function helperOpen(){$('#aiNote').textContent='Answering at '+level+' level. Help is '+help+'.';if(!$('#chat').children.length)say("Hi! I'm the CodeWay helper. Ask me anything about beginner coding.",'ai')}

/* Reviews */
let reviews=store.get('reviews',[]),kind='good',rating=5,filt='all';
function stars(){$('#stars').innerHTML=[1,2,3,4,5].map(n=>`<button class="${n<=rating?'on':''}" data-n="${n}" aria-label="${n} stars">★</button>`).join('');document.querySelectorAll('#stars button').forEach(b=>b.onclick=()=>{rating=+b.dataset.n;stars()})}
document.querySelectorAll('#kind button').forEach(b=>b.onclick=()=>{kind=b.dataset.k;document.querySelectorAll('#kind button').forEach(x=>x.setAttribute('aria-pressed',x===b))});
document.querySelectorAll('#filter button').forEach(b=>b.onclick=()=>{filt=b.dataset.f;document.querySelectorAll('#filter button').forEach(x=>x.setAttribute('aria-pressed',x===b));renderReviews()});
$('#post').onclick=()=>{
 const t=$('#rtext').value.trim();
 if(!t){$('#rmsg').textContent='Write a few words first.';return}
 reviews.unshift({id:Date.now(),kind,rating,t,level,when:new Date().toLocaleDateString()});
 store.set('reviews',reviews);$('#rtext').value='';$('#rmsg').textContent='Thanks! Review posted.';renderReviews();
};
function renderReviews(){
 const g=reviews.filter(r=>r.kind==='good').length,b=reviews.length-g;
 const avg=reviews.length?(reviews.reduce((s,r)=>s+r.rating,0)/reviews.length).toFixed(1):'–';
 $('#avg').textContent=`${avg} average · ${g} good · ${b} bad`;
 const L=reviews.filter(r=>filt==='all'||r.kind===filt);
 $('#list').innerHTML=L.length?'':'<p class="meta">No reviews here yet. Be the first.</p>';
 L.forEach(r=>{const d=document.createElement('div');d.className='box rev '+r.kind;
  const h=document.createElement('strong');h.textContent=(r.kind==='good'?'Good':'Bad')+' · '+'★'.repeat(r.rating);
  const p=document.createElement('p');p.textContent=r.t;
  const m=document.createElement('div');m.className='meta';m.textContent=r.level+' level · '+r.when+' ';
  const x=document.createElement('button');x.className='chip';x.textContent='Delete';x.onclick=()=>{reviews=reviews.filter(y=>y.id!==r.id);store.set('reviews',reviews);renderReviews()};
  m.appendChild(x);d.append(h,p,m);$('#list').appendChild(d)});
}

/* Router */
function route(){
 const p=(location.hash||'#home').slice(1),id=['home','learn','helper','reviews'].includes(p)?p:'home';
 document.querySelectorAll('.page').forEach(s=>s.classList.toggle('on',s.id===id));
 document.querySelectorAll('nav a').forEach(a=>a.classList.toggle('on',a.getAttribute('href')==='#'+id));
 if(id==='learn')loadTask();if(id==='helper')helperOpen();window.scrollTo(0,0);
}
addEventListener('hashchange',route);
renderHome();stars();renderReviews();route();
</script>
</body>
</html>
