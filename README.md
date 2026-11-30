<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#102a43">
<title>IA Consciente</title>
<style>
:root{--navy:#102a43;--blue:#1769aa;--sky:#39a9db;--bg:#f3f8fc;--ink:#18344d;--muted:#647d91;--line:#dce8f1;--white:#fff;--green:#16865b;--orange:#a65a08}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Segoe UI",sans-serif;padding-bottom:calc(82px + env(safe-area-inset-bottom))}
button,textarea{font:inherit}button{cursor:pointer}.app{max-width:760px;margin:auto;min-height:100vh;background:var(--bg)}
.top{background:linear-gradient(145deg,#102a43,#1769aa);color:white;padding:20px 20px 28px;border-radius:0 0 26px 26px}
.topline{display:flex;align-items:center;justify-content:space-between;gap:10px}
.logo{display:inline-flex;align-items:center;gap:9px;font-weight:900;letter-spacing:.7px;font-size:1.02rem}
.logo-mark{width:36px;height:36px;border-radius:11px;background:#ffffff1c;border:1px solid #ffffff38;display:grid;place-items:center;flex-shrink:0;overflow:hidden}
.logo-mark img{width:100%;height:100%;object-fit:cover;display:block}
.logo span{color:#9ee7ff}
.points{background:#ffffff20;border:1px solid #ffffff35;padding:7px 11px;border-radius:30px;font-weight:750;font-size:.85rem;white-space:nowrap}
.welcome{margin-top:28px}.eyebrow{font-size:.72rem;letter-spacing:1.5px;text-transform:uppercase;color:#a9e7ff;font-weight:800}.welcome h1{font-size:2.15rem;line-height:1.08;margin:8px 0 10px}.welcome p{color:#e1f2fc;margin:0;max-width:520px;font-size:.96rem}
main{padding:18px 16px 28px}.screen{display:none;animation:fade .22s ease}.screen.active{display:block}@keyframes fade{from{opacity:.4;transform:translateY(5px)}to{opacity:1;transform:none}}
.section-title{font-size:1.32rem;color:var(--navy);margin:5px 0}.sub{font-size:.9rem;color:var(--muted);margin:0 0 16px}
.card{background:white;border:1px solid var(--line);border-radius:19px;padding:18px;margin:12px 0;box-shadow:0 5px 18px #102a4309}.hero-card{background:linear-gradient(130deg,#e5f4fc,#fff);border:1px solid #cfe7f5}.row{display:flex;align-items:center;gap:12px}.grow{flex:1}.emoji{width:46px;height:46px;display:grid;place-items:center;background:#eaf5fc;border-radius:15px;font-size:1.45rem;flex-shrink:0}.muted{color:var(--muted);font-size:.87rem}.card h3{margin:0 0 5px;color:var(--navy);font-size:1.02rem}.card p{margin:0;color:var(--muted);font-size:.9rem;line-height:1.5}
.btn{border:0;background:var(--blue);color:white;padding:12px 16px;border-radius:13px;font-weight:750;min-height:46px}.btn:active{transform:scale(.98)}.btn.full{width:100%}.btn.secondary{background:#eaf5fc;color:var(--blue)}.btn.ghost{background:white;color:var(--blue);border:1px solid var(--line)}
.pill{display:inline-block;background:#eaf5fc;color:var(--blue);font-size:.72rem;font-weight:800;padding:5px 9px;border-radius:20px}.progress{height:9px;background:#e7eef4;border-radius:20px;overflow:hidden;margin:10px 0}.progress span{display:block;height:100%;background:linear-gradient(90deg,var(--blue),var(--sky));width:0;transition:.25s}
.statgrid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}.stat{background:#f7fbfe;border:1px solid var(--line);border-radius:15px;padding:13px}.stat strong{font-size:1.45rem;color:var(--blue);display:block}.stat span{font-size:.78rem;color:var(--muted)}
.nav{position:fixed;bottom:0;left:0;right:0;z-index:5;background:#ffffffed;backdrop-filter:blur(12px);border-top:1px solid var(--line);padding:8px 7px calc(8px + env(safe-area-inset-bottom));display:flex;justify-content:center}.navinner{width:min(760px,100%);display:grid;grid-template-columns:repeat(5,1fr);gap:3px}.nav button{border:0;background:transparent;color:#71869a;border-radius:12px;padding:7px 2px 5px;font-size:.68rem;font-weight:700}.nav button .ni{display:block;font-size:1.25rem;margin-bottom:2px}.nav button.active{background:#eaf5fc;color:var(--blue)}
.choice{width:100%;text-align:left;background:#f8fbfd;border:1.5px solid var(--line);border-radius:13px;padding:13px;margin:6px 0;color:var(--ink);font-size:.9rem}.choice:focus,.choice:hover{border-color:var(--sky)}.choice.selected{border-color:var(--blue);background:#eaf5fc}.feedback{display:none;border-radius:13px;padding:13px;margin-top:10px;font-size:.9rem}.feedback.show{display:block}.feedback.good{background:#e7f7ef;color:#126341}.feedback.bad{background:#fff2e4;color:#8a4b08}
.tasktop{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px}.dots{display:flex;gap:5px}.dots i{width:8px;height:8px;background:#d9e5ed;border-radius:50%}.dots i.done{background:var(--blue)}
textarea{width:100%;border:1px solid #cbdce8;border-radius:13px;padding:13px;min-height:115px;resize:vertical;color:var(--ink);background:#fbfdff}textarea:focus{outline:2px solid #b5e1f5}
.flip{min-height:180px;display:grid;place-items:center;text-align:center;background:linear-gradient(145deg,#e8f5fc,#fff);border:1px solid #cfe7f5;border-radius:20px;padding:25px}.flip strong{font-size:1.18rem;color:var(--navy)}.flip p{color:var(--muted);margin:10px 0 0}.toast{position:fixed;left:50%;transform:translateX(-50%);bottom:95px;background:#102a43;color:white;padding:10px 15px;border-radius:30px;font-size:.86rem;opacity:0;pointer-events:none;transition:.2s;z-index:9;white-space:nowrap}.toast.show{opacity:1}
footer{text-align:center;color:#7b91a4;font-size:.76rem;padding:20px 12px;line-height:1.55}
footer .copy{color:#4b677e;font-weight:700;margin-top:4px}
@media(min-width:600px){.top{padding:25px 28px 35px}.welcome h1{font-size:2.7rem}main{padding:24px 24px 40px}.nav{padding-left:20px;padding-right:20px}}
</style></head>
<body><div class="app">
<header class="top"><div class="topline">
<div class="logo">
  <span class="logo-mark">
    <!-- Pon aquí la ruta o URL de tu imagen en src="" -->
    <img src="logo.png" alt="Logo IA Consciente" onerror="this.style.display='none'">
  </span>
  <span>IA <span>CONSCIENTE</span></span>
</div>
<div class="points">⭐ <span id="points">0</span> puntos</div></div>
<div class="welcome"><div class="eyebrow">Tu espacio para aprender mejor</div><h1>La IA te ayuda.<br>Tu mente decide.</h1><p>Aprende, juega y practica cómo usar la inteligencia artificial sin dejar de pensar por ti mismo.</p></div></header>
<main>
<section class="screen active" id="home">
 <div class="card hero-card"><div class="pill">TU PROGRESO</div><h2 class="section-title" style="margin-top:10px">¡Vamos paso a paso!</h2><p class="sub">Completa las actividades y gana puntos mientras aprendes a utilizar la IA responsablemente.</p><div class="progress"><span id="homeProgress"></span></div><div class="muted" id="homeProgressText">0 de 4 actividades completadas</div><button class="btn full" style="margin-top:15px" onclick="go('learn')">Comenzar a aprender →</button></div>
 <div class="statgrid"><div class="stat"><strong id="completedStat">0/4</strong><span>Actividades listas</span></div><div class="stat"><strong id="levelStat">Principiante</strong><span>Tu nivel actual</span></div></div>
 <h2 class="section-title" style="margin-top:22px">Tu ruta de aprendizaje</h2>
 <div class="card row" onclick="go('learn')"><div class="emoji">💡</div><div class="grow"><h3>1. Aprende</h3><p>Consejos para usar la IA como apoyo.</p></div><span>›</span></div>
 <div class="card row" onclick="go('quiz')"><div class="emoji">🎯</div><div class="grow"><h3>2. Pon a prueba tu criterio</h3><p>Resuelve situaciones de la vida escolar.</p></div><span>›</span></div>
 <div class="card row" onclick="go('check')"><div class="emoji">🔍</div><div class="grow"><h3>3. Verifica</h3><p>Comprueba antes de confiar en una respuesta.</p></div><span>›</span></div>
 <div class="card row" onclick="go('reflect')"><div class="emoji">✍️</div><div class="grow"><h3>4. Reflexiona</h3><p>Define cómo quieres utilizar la IA.</p></div><span>›</span></div>
</section>

<section class="screen" id="learn"><div class="pill">ACTIVIDAD 1 · APRENDE</div><h2 class="section-title">La IA como compañera de estudio</h2><p class="sub">Toca cada tarjeta para descubrir una recomendación.</p>
 <div class="flip" id="flash"><div><div style="font-size:2rem">💡</div><strong id="flashTitle">Pide pistas, no solo respuestas</strong><p id="flashBody">En vez de pedir que resuelva todo, solicita una pista o una explicación para intentarlo tú.</p></div></div>
 <div style="display:flex;gap:9px;margin-top:12px"><button class="btn secondary" style="flex:1" id="prevFlash">← Anterior</button><button class="btn" style="flex:1" id="nextFlash">Siguiente →</button></div>
 <div class="card" style="margin-top:18px"><h3>Recuerda estos 3 pasos</h3><p>1. Intenta resolverlo por tu cuenta.<br>2. Usa la IA para aclarar tus dudas.<br>3. Comprueba y explica el resultado.</p></div>
 <button class="btn full" onclick="complete('learn');go('quiz')">Terminé de aprender · Continuar</button>
</section>

<section class="screen" id="quiz"><div class="tasktop"><div class="pill">ACTIVIDAD 2 · DESAFÍO</div><div class="muted" id="qCount">Pregunta 1 de 4</div></div><div class="dots" id="qDots"></div><h2 class="section-title" style="margin-top:15px">¿Qué harías tú?</h2><p class="sub">Lee cada situación y elige la opción más responsable.</p>
 <div class="card"><div class="muted" id="scenario">SITUACIÓN 1</div><h3 id="question" style="font-size:1.1rem;margin:8px 0 14px"></h3><div id="answers"></div><div class="feedback" id="qFeedback"></div><button class="btn full" id="nextQuestion" style="margin-top:14px" disabled>Siguiente pregunta</button></div>
</section>

<section class="screen" id="check"><div class="pill">ACTIVIDAD 3 · VERIFICA</div><h2 class="section-title">Checklist inteligente</h2><p class="sub">Antes de entregar un trabajo apoyado por IA, revisa estos puntos.</p>
 <div class="card" id="checkCard">
 <label class="row" style="align-items:flex-start;padding:9px 0"><input type="checkbox" class="verify" style="margin-top:5px;accent-color:#1769aa"><span><strong>Entiendo lo que voy a entregar</strong><div class="muted">Puedo explicarlo con mis propias palabras.</div></span></label>
 <label class="row" style="align-items:flex-start;padding:9px 0"><input type="checkbox" class="verify" style="margin-top:5px;accent-color:#1769aa"><span><strong>Comprobé los datos</strong><div class="muted">Contrasté la información con fuentes confiables.</div></span></label>
 <label class="row" style="align-items:flex-start;padding:9px 0"><input type="checkbox" class="verify" style="margin-top:5px;accent-color:#1769aa"><span><strong>Revisé si hay errores o sesgos</strong><div class="muted">No acepté la respuesta automáticamente.</div></span></label>
 <label class="row" style="align-items:flex-start;padding:9px 0"><input type="checkbox" class="verify" style="margin-top:5px;accent-color:#1769aa"><span><strong>Protegí mis datos</strong><div class="muted">No compartí contraseñas ni información confidencial.</div></span></label>
 <label class="row" style="align-items:flex-start;padding:9px 0"><input type="checkbox" class="verify" style="margin-top:5px;accent-color:#1769aa"><span><strong>Reconocí el apoyo de IA</strong><div class="muted">Respeté las indicaciones de mi profesor.</div></span></label>
 <div class="progress"><span id="verifyProgress"></span></div><div class="muted" id="verifyText">0 de 5 revisiones</div></div>
 <button class="btn full" id="finishCheck" disabled>Completar verificación</button>
</section>

<section class="screen" id="reflect"><div class="pill">ACTIVIDAD 4 · REFLEXIONA</div><h2 class="section-title">Tu compromiso digital</h2><p class="sub">Piensa en tus hábitos y escribe una acción concreta que puedas aplicar desde hoy.</p>
 <div class="card"><h3>Completa esta frase:</h3><p style="margin:8px 0 13px">“Voy a utilizar la inteligencia artificial de manera responsable cuando…”</p><textarea id="reflection" placeholder="Escribe tu compromiso aquí..."></textarea><button class="btn full" style="margin-top:12px" id="saveReflection">Guardar mi compromiso</button><div class="feedback" id="reflectFeedback"></div></div>
 <div class="card"><div class="emoji">🏆</div><h3>Tu meta</h3><p>Que la IA trabaje contigo, no que piense en tu lugar.</p></div>
 <button class="btn secondary full" onclick="go('home')">Volver al inicio</button>
</section>
<footer>
  <div>IA CONSCIENTE · Prototipo académico de uso responsable de la inteligencia artificial</div>
  <div class="copy">© 2026 Marco Antonio Aparicio Montes. Todos los derechos reservados.</div>
</footer>
</main>
<nav class="nav"><div class="navinner">
<button class="active" data-go="home"><span class="ni">🏠</span>Inicio</button>
<button data-go="learn"><span class="ni">💡</span>Aprende</button>
<button data-go="quiz"><span class="ni">🎯</span>Desafío</button>
<button data-go="check"><span class="ni">🔍</span>Verifica</button>
<button data-go="reflect"><span class="ni">✍️</span>Reflexiona</button>
</div></nav><div class="toast" id="toast"></div></div>
<script>
const state={points:0,done:{},quizIndex:0,quizCorrect:[],flashIndex:0};
const flashcards=[
['Pide pistas, no solo respuestas','En vez de pedir que resuelva todo, solicita una pista o una explicación para intentarlo tú.'],
['Comprueba la información','La IA puede equivocarse. Contrasta datos importantes con libros, apuntes o fuentes confiables.'],
['Cuida tu privacidad','No compartas contraseñas, datos personales ni información privada de otras personas.'],
['Reconoce la ayuda recibida','Sigue las reglas de tu clase y explica cuándo utilizaste herramientas de IA.']
];
const questions=[
{q:'Una IA te da un código para tu tarea, pero no entiendes cómo funciona. ¿Qué haces?',a:['Lo entrego porque parece correcto.','Le pido que explique el código, lo pruebo y después lo explico con mis palabras.','Cambio el nombre de las variables y lo entrego.'],c:1,why:'¡Bien! Comprender, probar y explicar el código fortalece tu aprendizaje y autonomía.'},
{q:'La IA te proporciona una definición con una fuente que no conoces. ¿Qué conviene hacer?',a:['Copiarla directamente.','Comprobar que la fuente exista y contrastar la definición.','Suponer que es cierta porque está bien redactada.'],c:1,why:'Exacto. Una respuesta convincente también puede contener errores o referencias inexistentes.'},
{q:'Necesitas ayuda con un ejercicio difícil. ¿Cuál es un uso responsable?',a:['Pedir una pista y después intentar resolverlo.','Pedir todas las respuestas sin leerlas.','Entregar lo primero que genere la IA.'],c:0,why:'¡Correcto! Las pistas pueden ayudarte a avanzar sin quitarte la oportunidad de pensar.'},
{q:'Un compañero te comparte datos personales para que los pongas en una IA. ¿Qué haces?',a:['Los comparto para terminar rápido.','Los publico en el grupo.','Evito compartirlos y protejo su privacidad.'],c:2,why:'Muy bien. La privacidad también forma parte del uso ético de la tecnología.'}
];
function load(){try{let s=JSON.parse(localStorage.getItem('iac-state')||'{}');state.points=s.points||0;state.done=s.done||{};state.quizCorrect=s.quizCorrect||[];document.getElementById('reflection').value=s.reflection||'';}catch(e){}}
function persist(){try{localStorage.setItem('iac-state',JSON.stringify({...state,reflection:document.getElementById('reflection')?.value||''}));}catch(e){}}
function toast(t){let el=document.getElementById('toast');el.textContent=t;el.classList.add('show');setTimeout(()=>el.classList.remove('show'),1800)}
function go(id){document.querySelectorAll('.screen').forEach(s=>s.classList.toggle('active',s.id===id));document.querySelectorAll('.nav button').forEach(b=>b.classList.toggle('active',b.dataset.go===id));window.scrollTo({top:0,behavior:'smooth'});if(id==='quiz')renderQuestion();updateHome();}
document.querySelectorAll('.nav button').forEach(b=>b.addEventListener('click',()=>go(b.dataset.go)));
function complete(id){if(!state.done[id]){state.done[id]=true;state.points+=10;persist();toast('¡Actividad completada! +10 puntos ⭐');}updateHome();}
function updateHome(){let n=Object.keys(state.done).filter(k=>state.done[k]).length;document.getElementById('points').textContent=state.points;document.getElementById('completedStat').textContent=n+'/4';document.getElementById('homeProgress').style.width=(n/4*100)+'%';document.getElementById('homeProgressText').textContent=n+' de 4 actividades completadas';document.getElementById('levelStat').textContent=n===4?'Experto':n>=2?'En progreso':'Principiante';}
function renderFlash(){let f=flashcards[state.flashIndex];document.getElementById('flashTitle').textContent=f[0];document.getElementById('flashBody').textContent=f[1];}
document.getElementById('nextFlash').onclick=()=>{state.flashIndex=(state.flashIndex+1)%flashcards.length;renderFlash();};
document.getElementById('prevFlash').onclick=()=>{state.flashIndex=(state.flashIndex-1+flashcards.length)%flashcards.length;renderFlash();};
function renderQuestion(){let i=state.quizIndex,q=questions[i];document.getElementById('qCount').textContent='Pregunta '+(i+1)+' de '+questions.length;document.getElementById('scenario').textContent='SITUACIÓN '+(i+1);document.getElementById('question').textContent=q.q;document.getElementById('qDots').innerHTML=questions.map((_,j)=>'<i class="'+(j<=i?'done':'')+'"></i>').join('');document.getElementById('qFeedback').className='feedback';document.getElementById('qFeedback').textContent='';document.getElementById('nextQuestion').disabled=true;document.getElementById('nextQuestion').textContent=i===questions.length-1?'Terminar desafío':'Siguiente pregunta';document.getElementById('answers').innerHTML='';q.a.forEach((a,j)=>{let b=document.createElement('button');b.className='choice';b.textContent=a;b.onclick=()=>answer(j);document.getElementById('answers').appendChild(b);});}
function answer(j){let q=questions[state.quizIndex],buttons=[...document.querySelectorAll('.choice')];if(buttons.some(b=>b.disabled))return;buttons.forEach(b=>b.disabled=true);buttons[j].classList.add('selected');let ok=j===q.c;if(ok){state.quizCorrect[state.quizIndex]=true;document.getElementById('qFeedback').className='feedback show good';document.getElementById('qFeedback').textContent=q.why;}else{document.getElementById('qFeedback').className='feedback show bad';document.getElementById('qFeedback').textContent='No pasa nada. La opción más responsable es: '+q.a[q.c]+ ' '+q.why;}document.getElementById('nextQuestion').disabled=false;}
document.getElementById('nextQuestion').onclick=()=>{if(state.quizIndex<questions.length-1){state.quizIndex++;renderQuestion();}else{let score=state.quizCorrect.filter(Boolean).length;if(score>=3)complete('quiz');else toast('Puedes volver a intentarlo para mejorar tu resultado');state.quizIndex=0;state.quizCorrect=[];persist();go('home');}};
const verify=[...document.querySelectorAll('.verify')];function updateVerify(){let n=verify.filter(x=>x.checked).length;document.getElementById('verifyProgress').style.width=n/5*100+'%';document.getElementById('verifyText').textContent=n+' de 5 revisiones';document.getElementById('finishCheck').disabled=n!==5;}verify.forEach(x=>x.addEventListener('change',updateVerify));
document.getElementById('finishCheck').onclick=()=>{complete('check');toast('¡Excelente! Revisaste todos los puntos.');};
document.getElementById('saveReflection').onclick=()=>{let v=document.getElementById('reflection').value.trim(),f=document.getElementById('reflectFeedback');if(v.length<12){f.className='feedback show bad';f.textContent='Escribe un poco más para definir un compromiso concreto.';return;}f.className='feedback show good';f.textContent='¡Compromiso guardado! Cada pequeño cambio cuenta.';complete('reflect');persist();};
load();updateHome();renderFlash();renderQuestion();updateVerify();
</script></body></html>
