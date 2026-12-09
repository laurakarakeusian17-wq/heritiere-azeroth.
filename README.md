# heritiere-azeroth.
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#111323">
<title>L'Héritière d'Azeroth — Noah</title>
<style>
:root {
  --gold:#e8c77a;
  --night:#111323;
  --panel:#20243a;
  --text:#f4ead5;
  --muted:#b9b1a2;
}
*{box-sizing:border-box}
body{
  margin:0;background:#101322;color:var(--text);
  font-family:Georgia,serif;min-height:100vh;
  background-image:radial-gradient(ellipse at 50% 0%,#394064 0%,transparent 55%),linear-gradient(180deg,#171b30,#090b14);
}
button{font:inherit;cursor:pointer;touch-action:manipulation}
#app{max-width:760px;margin:auto;padding:14px 14px 35px}
header{text-align:center;padding:18px 8px 12px}
.kicker{font-size:11px;letter-spacing:4px;color:var(--gold);text-transform:uppercase}
h1{font-size:clamp(27px,7vw,43px);margin:8px 0;color:#f5d99c;text-shadow:0 3px 15px #000}
.subtitle{color:var(--muted);font-style:italic;font-size:14px}
.topline{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:12px;margin:0 2px 8px}
.scene{
  position:relative;min-height:280px;border:1px solid #806c4c;
  border-radius:14px;overflow:hidden;padding:20px;
  background:radial-gradient(ellipse at 50% 100%,#6e5260 0%,transparent 42%),
  radial-gradient(ellipse at 15% 15%,#52617a 0%,transparent 40%),
  linear-gradient(145deg,#28314c,#151a2c 65%,#30243b);
  box-shadow:0 12px 35px #0008,inset 0 0 50px #090b18;
  display:flex;flex-direction:column;justify-content:space-between;
}
.scene:before{content:"";position:absolute;inset:0;background:linear-gradient(180deg,#0002,transparent 35%,#080914cc);pointer-events:none}
.scene:after{content:"";position:absolute;width:180px;height:180px;border:1px solid #e8c77a33;border-radius:50%;right:-75px;top:-95px;box-shadow:0 0 50px #e8c77a22;pointer-events:none}
.scene>*{position:relative;z-index:1}
.scene-symbol{text-align:center;font-size:76px;filter:drop-shadow(0 5px 12px #0008);margin:12px 0}
.chapter-tag{font-size:11px;letter-spacing:2px;color:var(--gold);text-transform:uppercase}
.scene h2{text-align:center;margin:10px 0 3px;font-size:24px;color:#f8dfad;text-shadow:0 2px 8px #000}
.scene p{text-align:center;margin:5px auto 0;max-width:520px;line-height:1.55;color:#e4d8c6}
.panel{
  margin-top:13px;background:linear-gradient(135deg,#252a40,#191d30);
  border:1px solid #66563f;border-radius:12px;padding:17px;
  box-shadow:0 8px 25px #0005;
}
.panel h3{margin:0 0 10px;color:var(--gold);font-size:17px}
.story{line-height:1.65;font-size:15px;white-space:pre-line}
.comic{
  display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:15px;
}
.comic-panel{
  min-height:125px;border:2px solid #b99b68;border-radius:9px;
  padding:10px;display:flex;flex-direction:column;align-items:center;
  justify-content:center;text-align:center;overflow:hidden;
  box-shadow:inset 0 0 25px #0008,0 3px 8px #0005;
  background:linear-gradient(145deg,#52617a,#20243a);
}
.comic-panel:nth-child(2){background:linear-gradient(145deg,#59476c,#20243a)}
.comic-panel:nth-child(3){background:linear-gradient(145deg,#355b5b,#20243a)}
.comic-panel:nth-child(4){background:linear-gradient(145deg,#685239,#20243a)}
.comic-art{font-size:43px;filter:drop-shadow(0 4px 5px #0008)}
.bubble{
  position:relative;background:#fff0d1;color:#292438;
  border:1px solid #b99b68;border-radius:12px;padding:7px 9px;
  font-size:11px;font-weight:bold;line-height:1.3;margin-top:8px;
}
.bubble:before{
  content:"";position:absolute;top:-6px;left:22px;width:10px;height:10px;
  background:#fff0d1;border-left:1px solid #b99b68;border-top:1px solid #b99b68;
  transform:rotate(45deg);
}
.actions{display:grid;gap:9px;margin-top:15px}
.action{
  width:100%;border:1px solid #a48a5c;border-radius:9px;
  background:linear-gradient(180deg,#46405a,#292b43);
  color:#fff1d6;padding:13px 12px;text-align:left;
  transition:transform .12s,border-color .12s;
}
.action:active{transform:scale(.98)}
.action:hover{border-color:#f1d38f}
.action.primary{background:linear-gradient(180deg,#80623a,#49351f);text-align:center;font-weight:bold}
.action:disabled{opacity:.4}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.stat{background:#111626;border:1px solid #44445a;padding:10px;border-radius:8px}
.stat small{color:var(--muted);display:block;margin-bottom:5px}
.bar{height:8px;background:#090d18;border-radius:8px;overflow:hidden}
.fill{height:100%;background:linear-gradient(90deg,#9c343d,#e77d67);transition:width .3s}
.mana{background:linear-gradient(90deg,#315caa,#79c6f0)}
.inventory{display:flex;flex-wrap:wrap;gap:7px}
.item{border:1px solid #806c4c;background:#171c2d;border-radius:8px;padding:8px 10px;font-size:13px}
.item.empty{opacity:.45;border-style:dashed}
.footer{text-align:center;color:#8f8b91;font-size:11px;margin:20px 0}
#toast{
  position:fixed;bottom:20px;left:50%;transform:translateX(-50%);
  background:#342c22;border:1px solid var(--gold);color:#ffe7b0;
  padding:10px 16px;border-radius:9px;display:none;z-index:10;
  max-width:90%;text-align:center;
}
#miniWrap{
  display:none;margin-top:16px;background:#11182a;
  border:1px solid #a48a5c;border-radius:12px;padding:12px;
}
.mini-heading{display:flex;justify-content:space-between;color:var(--gold);font-size:13px;margin-bottom:9px}
#miniGame{
  height:230px;position:relative;overflow:hidden;border-radius:9px;
  border:1px solid #68718b;
  background:radial-gradient(circle at 80% 15%,#f4d99b 0 17px,transparent 18px),
  linear-gradient(#1b2546,#35425c 65%,#263d3b);
}
#miniGame:before{
  content:"";position:absolute;bottom:0;left:0;right:0;height:45px;
  background:linear-gradient(160deg,#315044,#182d2d);
}
#hero{
  position:absolute;bottom:14px;left:50%;transform:translateX(-50%);
  font-size:36px;z-index:3;transition:left .08s;
  filter:drop-shadow(0 3px 4px #000);
}
#crib{position:absolute;bottom:12px;left:50%;transform:translateX(-50%);font-size:38px;z-index:2}
.cry{
  position:absolute;top:-35px;font-size:28px;
  filter:drop-shadow(0 2px 3px #000);z-index:2;
}
#miniHint{text-align:center;color:#d4c7b2;font-size:12px;line-height:1.5;margin:10px 0}
.mini-controls{display:flex;gap:12px;justify-content:center}
.mini-controls button{
  flex:1;max-width:150px;padding:13px;border-radius:9px;
  border:1px solid #b89a65;background:#34415f;color:white;font-size:23px;
  user-select:none;-webkit-user-select:none;
}
#miniResult{text-align:center;color:#f5d99c;font-size:13px;min-height:20px;margin-top:9px}
@media(min-width:650px){
  #app{padding-top:25px}
  .scene{min-height:320px}
  .actions{grid-template-columns:1fr 1fr}
}
</style>
</head>
<body>
<div id="app">
<header>
  <div class="kicker">Chroniques d'Azeroth</div>
  <h1>L'Héritière d'Azeroth</h1>
  <div class="subtitle">Une légende écrite dans les étoiles — pour Noah</div>
</header>

<div class="topline">
  <span id="chapterProgress">Prologue</span>
  <span id="saveStatus">Sauvegarde automatique</span>
</div>

<div class="scene">
  <div class="chapter-tag" id="sceneTag">Le commencement</div>
  <div class="scene-symbol" id="sceneSymbol">✦</div>
  <div>
    <h2 id="sceneTitle">Une lumière dans la nuit</h2>
    <p id="sceneSubtitle">Toute légende commence quelque part.</p>
  </div>
</div>

<div class="panel">
  <h3 id="storyHeading">Le destin vous appelle</h3>
  <div class="comic" id="comic"></div>
  <div class="story" id="story"></div>
  <div class="actions" id="actions"></div>

  <div id="miniWrap">
    <div class="mini-heading">
      <span>🌙 La garde de Noah</span>
      <span>Temps : <b id="miniTime">30</b> s</span>
    </div>
    <div id="miniGame">
      <div id="crib">🛏️👶🏻</div>
      <div id="hero">🧙🏻‍♂️</div>
    </div>
    <div id="miniHint">
      Déplace Niktam à gauche et à droite pour éviter les vagues de pleurs.
      Tiens 30 secondes pour réussir la garde !
    </div>
    <div class="mini-controls">
      <button id="leftBtn" aria-label="Aller à gauche">◀</button>
      <button id="rightBtn" aria-label="Aller à droite">▶</button>
    </div>
    <div id="miniResult"></div>
  </div>
</div>

<div class="panel">
  <h3>Les héros</h3>
  <div class="stats">
    <div class="stat">
      <small>✦ Niktam — Mage humain</small>
      <div id="hpText">Vie : 100 / 100</div>
      <div class="bar"><div class="fill" id="hpBar" style="width:100%"></div></div>
      <small style="margin-top:8px">Mana</small>
      <div class="bar"><div class="fill mana" id="manaBar" style="width:100%"></div></div>
    </div>
    <div class="stat">
      <small>☾ Lologroslolo — Prêtresse</small>
      <div style="font-size:14px;line-height:1.5">
        Soins sacrés<br>Protection lunaire<br>Force de l'amour
      </div>
    </div>
  </div>
</div>

<div class="panel">
  <h3>Reliques et inventaire</h3>
  <div class="inventory" id="inventory"></div>
</div>

<div class="footer">
  L'amour est la plus ancienne et la plus puissante des magies.<br>
  Progression enregistrée automatiquement sur cet appareil.
</div>
</div>
<div id="toast"></div>

<script>
const chapters = [
{
 tag:"Chapitre I — La prophétie d'octobre", symbol:"🌌",
 title:"La prophétie d'octobre",
 subtitle:"Quand une petite étoile change le destin du monde",
 heading:"Le royaume retient son souffle",
 text:`Depuis des siècles, les mages d'Azeroth étudient les étoiles. Mais jamais ils n'avaient observé un phénomène pareil.

Une lumière nouvelle est apparue dans le ciel. Elle ne brûle pas. Elle ne détruit pas. Elle réchauffe.

Niktam, mage humain au courage parfois supérieur à son bon sens, est convoqué par les anciens.

À ses côtés marche Lologroslolo, prêtresse de la nuit, dont la sagesse n'a d'égale que sa patience.

L'ancien prophète murmure :

« Une enfant viendra. Elle portera une lumière que même les plus grands dragons ne pourront éteindre. Son nom sera Noah. »

Niktam comprend alors que sa plus grande aventure ne sera pas une bataille. Ce sera une promesse.`,
 choices:[
  ["Accepter la prophétie et partir à l'aventure","chapter",1],
  ["Demander à Lologroslolo ce qu'elle en pense","dialogue","Lologroslolo sourit doucement : « Je crois que nous avons déjà tout ce qu'il nous faut. Mais allons chercher ces reliques. Notre petite étoile mérite une légende. »"]
 ]
},
{
 tag:"Chapitre II — Les trois reliques sacrées",symbol:"🗝️",
 title:"Les trois reliques sacrées",
 subtitle:"Trois trésors, trois épreuves, une famille",
 heading:"La quête des reliques",
 text:`Pour protéger la Petite Héritière, trois reliques doivent être réunies.

Le Biberon éternel, source de vitalité et de ravitaillement.

Le Doudou protecteur, rempart contre les cauchemars.

La Couche enchantée, artefact mystérieux capable de contenir les pires catastrophes du royaume.

Les anciens les ont dispersées aux quatre coins du monde.

Lologroslolo lève son bâton : « Nous les trouverons ensemble. »

Niktam ajuste sa robe de mage. Il n'a aucune idée de ce qui l'attend.`,
 choices:[
  ["Récupérer le Biberon éternel 🍼","item","Biberon éternel"],
  ["Trouver le Doudou protecteur 🧸","item","Doudou protecteur"],
  ["Découvrir la Couche enchantée ✨","item","Couche enchantée"],
  ["Continuer vers les terres nocturnes","chapter",2]
 ]
},
{
 tag:"Chapitre III — Les nuits sans fin",symbol:"🌙",
 title:"Les nuits sans fin",
 subtitle:"Le combat que nul grimoire ne peut préparer",
 heading:"L'épreuve des veilleurs",
 text:`La nuit tombe sur Azeroth. Le silence semble enfin revenir.

Puis un cri retentit.

Noah réclame l'attention de ses gardiens. Une heure passe. Puis deux. Puis trois.

Niktam tente une formule ancienne : Somnus Maximus !

Échec critique.

Lologroslolo, les yeux fatigués mais le sourire intact, pose une main sur son épaule.

« Ce n'est pas un combat que l'on gagne seul. On se relaie. On s'aime. Et on recommence demain. »

Le mage découvre alors une vérité que les bibliothèques d'Azeroth n'enseignent pas : le courage, parfois, c'est simplement de se lever une fois de plus.`,
 choices:[
  ["Lancer le sort Somnus Maximus","damage",null],
  ["Laisser Lologroslolo lancer un soin","heal",null],
  ["Prendre son tour de garde auprès de Noah","minigame",null]
 ]
},
{
 tag:"Chapitre IV — Le Seigneur des coliques",symbol:"🐉",
 title:"Le Seigneur des coliques",
 subtitle:"Un adversaire redouté dans tous les royaumes",
 heading:"Le grand affrontement",
 text:`Au cœur d'une vallée oubliée se dresse le Seigneur des coliques.

Son souffle est imprévisible. Ses grognements font trembler les montagnes. Il est capable de transformer une soirée paisible en siège interminable.

« EN GARDE ! » crie Niktam.

Le monstre charge. Lologroslolo prépare une bénédiction. Noah, elle, semble parfaitement décidée à ne pas se laisser impressionner.

Le combat commence.`,
 choices:[
  ["⚡ Éclair arcanique — attaque magique","attack",18],
  ["☾ Lumière lunaire — soin de Lologroslolo","heal",null],
  ["🛡️ Bouclier des parents — encaisser le choc","shield",null]
 ]
},
{
 tag:"Chapitre V — Le berceau des étoiles",symbol:"⭐",
 title:"Le berceau des étoiles",
 subtitle:"La révélation de la Petite Héritière",
 heading:"La véritable magie",
 text:`Le Seigneur des coliques a disparu dans un nuage de fumée. Les trois reliques brillent désormais d'une lumière dorée.

Les étoiles s'ouvrent au-dessus du royaume.

Une voix ancienne résonne :

« Niktam. Lologroslolo. Vous avez traversé les épreuves, affronté les nuits et protégé ce qui compte le plus. Vous cherchiez une héritière. Mais c'est elle qui vous a offert un royaume. »

Noah est la Petite Héritière d'Azeroth.

Son pouvoir n'est ni dans un sceptre, ni dans une armure, ni dans un grimoire. Il est dans les liens qui unissent sa famille.

Niktam regarde sa fille. Lologroslolo serre sa main.

Et pour la première fois depuis le début de l'aventure, le mage n'a plus besoin de lancer de sort.`,
 choices:[
  ["Découvrir le dernier message","ending",null]
 ]
}
];

const comicPanels = [
 [
  ["🧙🏻‍♂️","« Une lumière dans le ciel… »"],
  ["🌌","Une prophétie ancienne"],
  ["🌙🧝🏻‍♀️","« Je suis à tes côtés. »"],
  ["👶🏻✨","« Son nom sera Noah. »"]
 ],
 [
  ["🍼","Le Biberon éternel"],
  ["🧸","Le Doudou protecteur"],
  ["✨","La Couche enchantée"],
  ["🧙🏻‍♂️","« En route ! »"]
 ],
 [
  ["🌙","Une nuit sans fin…"],
  ["👶🏻😭","« Ouin ! Ouin ! »"],
  ["🧙🏻‍♂️","« Somnus Maximus ! »"],
  ["🌙🧝🏻‍♀️","« On se relaie. »"]
 ],
 [
  ["🐉","Le Seigneur approche…"],
  ["🧙🏻‍♂️","« EN GARDE ! »"],
  ["✨","La magie s'éveille"],
  ["🛡️","Le combat commence"]
 ],
 [
  ["⭐","Les étoiles s'ouvrent"],
  ["👶🏻👑","La Petite Héritière"],
  ["🧙🏻‍♂️🌙","Une famille unie"],
  ["💛","L'amour est la magie"]
 ]
];

let state = {
 chapter:0,hp:100,mana:100,inventory:[],bossHp:65,
 shield:false,ending:false,nightGameWon:false
};

let mini = {
 active:false,time:30,x:50,obstacles:[],
 last:0,spawn:0,raf:0
};

function save(){
 try{
  localStorage.setItem("noahAzerothSave",JSON.stringify(state));
  document.getElementById("saveStatus").textContent="✓ Progression sauvegardée";
 }catch(e){
  document.getElementById("saveStatus").textContent="Sauvegarde indisponible";
 }
}

function load(){
 try{
  const s=localStorage.getItem("noahAzerothSave");
  if(s)state={...state,...JSON.parse(s)};
 }catch(e){}
}

function toast(t){
 const el=document.getElementById("toast");
 el.textContent=t;
 el.style.display="block";
 setTimeout(()=>el.style.display="none",2200);
}

function updateStats(){
 document.getElementById("hpText").textContent=`Vie : ${state.hp} / 100`;
 document.getElementById("hpBar").style.width=state.hp+"%";
 document.getElementById("manaBar").style.width=state.mana+"%";
 document.getElementById("inventory").innerHTML=
  ["Biberon éternel","Doudou protecteur","Couche enchantée"].map(x=>
   `<span class="item ${state.inventory.includes(x)?"":"empty"}">${state.inventory.includes(x)?"✦ ":"○ "}${x}</span>`
  ).join("");
}

function renderComic(){
 const panels=comicPanels[state.chapter]||comicPanels[0];
 document.getElementById("comic").innerHTML=panels.map(p=>
  `<div class="comic-panel"><div class="comic-art">${p[0]}</div><div class="bubble">${p[1]}</div></div>`
 ).join("");
}

function render(){
 updateStats();

 if(state.ending){showEnding();return;}

 const c=chapters[state.chapter];
 document.getElementById("chapterProgress").textContent=`Aventure — ${state.chapter+1} / 5`;
 document.getElementById("sceneTag").textContent=c.tag;
 document.getElementById("sceneSymbol").textContent=c.symbol;
 document.getElementById("sceneTitle").textContent=c.title;
 document.getElementById("sceneSubtitle").textContent=c.subtitle;
 document.getElementById("storyHeading").textContent=c.heading;
 document.getElementById("story").textContent=c.text;
 renderComic();

 document.getElementById("miniWrap").style.display="none";
 const a=document.getElementById("actions");
 a.style.display="grid";
 a.innerHTML="";

 c.choices.forEach(([label,type,arg])=>{
  const b=document.createElement("button");
  b.className="action";
  b.textContent=label;
  b.onclick=()=>act(type,arg);
  a.appendChild(b);
 });

 if(state.chapter===1 && state.inventory.length===3){
  const b=document.createElement("button");
  b.className="action primary";
  b.textContent="Les trois reliques sont réunies — continuer";
  b.onclick=()=>go(2);
  a.appendChild(b);
 }

 if(state.chapter===2 && state.nightGameWon){
  const b=document.createElement("button");
  b.className="action primary";
  b.textContent="Épreuve réussie — poursuivre l'aventure";
  b.onclick=()=>go(3);
  a.appendChild(b);
 }

 if(state.chapter===3){
  const boss=document.createElement("div");
  boss.className="stat";
  boss.innerHTML=`<small>Seigneur des coliques — ${state.bossHp} PV</small>
  <div class="bar"><div class="fill" style="width:${Math.max(0,state.bossHp/65*100)}%"></div></div>`;
  a.prepend(boss);
 }
}

function go(n){
 stopMini();
 state.chapter=n;
 save();
 render();
 window.scrollTo({top:0,behavior:"smooth"});
}

function act(type,arg){
 if(type==="chapter"){go(arg);return;}

 if(type==="dialogue"){
  document.getElementById("story").textContent=arg;
  toast("Un conseil précieux.");
  return;
 }

 if(type==="item"){
  if(!state.inventory.includes(arg)){
   state.inventory.push(arg);
   toast(arg+" obtenu !");
  }
  if(state.inventory.length===3)toast("Les trois reliques sont réunies !");
  save();render();return;
 }

 if(type==="minigame"){startMini();return;}

 if(type==="damage"){
  state.mana=Math.max(0,state.mana-20);
  state.hp=Math.max(0,state.hp-5);
  toast("Le sort échoue... mais l'expérience est acquise !");
 }

 if(type==="heal"){
  state.hp=Math.min(100,state.hp+25);
  state.mana=Math.min(100,state.mana+10);
  toast("Lologroslolo vous rend 25 points de vie.");
 }

 if(type==="attack"){
  if(state.mana<10){toast("Pas assez de mana !");return;}
  state.mana-=10;
  state.bossHp-=arg;
  toast("Éclair arcanique ! Le boss perd "+arg+" PV.");
  if(state.bossHp<=0){
   toast("Victoire ! Le Seigneur est vaincu.");
   go(4);return;
  }
  state.hp=Math.max(0,state.hp-(state.shield?3:12));
  state.shield=false;
 }

 if(type==="shield"){
  state.shield=true;
  state.hp=Math.max(0,state.hp-2);
  toast("Bouclier des parents activé !");
 }

 if(state.hp<=0){
  state.hp=50;
  toast("Lologroslolo vous relève. L'aventure continue.");
 }

 save();render();
}

function startMini(){
 const wrap=document.getElementById("miniWrap");
 wrap.style.display="block";
 document.getElementById("miniResult").textContent="";
 document.getElementById("actions").style.display="none";

 mini={
  active:true,time:30,x:50,obstacles:[],
  last:performance.now(),spawn:0,raf:0
 };

 document.getElementById("hero").style.left="50%";
 document.getElementById("miniTime").textContent="30";
 document.getElementById("miniGame").querySelectorAll(".cry").forEach(e=>e.remove());

 const tick=(now)=>{
  if(!mini.active)return;

  const dt=Math.min((now-mini.last)/1000,0.05);
  mini.last=now;
  mini.time-=dt;
  mini.spawn-=dt;

  if(mini.spawn<=0){
   mini.obstacles.push({
    x:8+Math.random()*84,
    y:-35,
    speed:90+Math.random()*55
   });
   mini.spawn=.55+Math.random()*.35;
  }

  mini.obstacles.forEach(o=>o.y+=o.speed*dt);
  mini.obstacles=mini.obstacles.filter(o=>o.y<255);

  const heroX=mini.x;
  const heroY=190;

  const collision=mini.obstacles.some(o=>
   Math.abs(o.x-heroX)<9 && o.y>heroY-15 && o.y<heroY+23
  );

  const game=document.getElementById("miniGame");
  game.querySelectorAll(".cry").forEach(e=>e.remove());

  mini.obstacles.forEach(o=>{
   const e=document.createElement("div");
   e.className="cry";
   e.textContent="💧";
   e.style.left=o.x+"%";
   e.style.top=o.y+"px";
   game.appendChild(e);
  });

  document.getElementById("hero").style.left=mini.x+"%";
  document.getElementById("miniTime").textContent=Math.max(0,Math.ceil(mini.time));

  if(collision){
   mini.active=false;
   document.getElementById("miniResult").textContent="Aïe ! Une vague de pleurs a touché Niktam. Réessaie !";
   document.getElementById("actions").style.display="grid";
   return;
  }

  if(mini.time<=0){
   mini.active=false;
   state.nightGameWon=true;
   save();
   document.getElementById("actions").style.display="grid";
   render();
   document.getElementById("miniWrap").style.display="block";
   document.getElementById("miniResult").textContent="Bravo ! Niktam a tenu toute la garde. Noah s'apaise, les étoiles brillent !";
   return;
  }

  mini.raf=requestAnimationFrame(tick);
 };

 mini.raf=requestAnimationFrame(tick);
}

function shiftHero(dir){
 if(!mini.active)return;
 mini.x=Math.max(8,Math.min(92,mini.x+dir*9));
 document.getElementById("hero").style.left=mini.x+"%";
}

function stopMini(){
 mini.active=false;
 if(mini.raf)cancelAnimationFrame(mini.raf);
}

document.getElementById("leftBtn").addEventListener("pointerdown",e=>{
 e.preventDefault();shiftHero(-1);
});
document.getElementById("rightBtn").addEventListener("pointerdown",e=>{
 e.preventDefault();shiftHero(1);
});

window.addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft"){e.preventDefault();shiftHero(-1);}
 if(e.key==="ArrowRight"){e.preventDefault();shiftHero(1);}
});

function showEnding(){
 stopMini();
 document.getElementById("chapterProgress").textContent="Épilogue — Pour toujours";
 document.getElementById("sceneTag").textContent="Le berceau des étoiles";
 document.getElementById("sceneSymbol").textContent="👑";
 document.getElementById("sceneTitle").textContent="La Petite Héritière";
 document.getElementById("sceneSubtitle").textContent="Noah, lumière éternelle d'Azeroth";
 document.getElementById("storyHeading").textContent="Une dernière chose, Niktam…";
 document.getElementById("story").textContent=
 `« Tu as cherché des trésors dans les royaumes lointains.
Tu as affronté des monstres, traversé des nuits sans fin et découvert des pouvoirs oubliés.

Mais regarde bien devant toi.

Ton plus grand trésor est là. Dans les bras de ceux que tu aimes. Dans chaque sourire, chaque réveil, chaque instant partagé.

Noah n'a pas besoin de conquérir Azeroth. Elle a déjà conquis vos cœurs. »

`;

 const quote=document.createElement("div");
 quote.style.cssText="text-align:center;color:#f3d48f;font-size:21px;font-style:italic;line-height:1.5;margin:20px 0";
 quote.textContent="« Votre plus grande magie était déjà là : votre amour. »";
 document.getElementById("story").appendChild(quote);

 renderComic();

 const a=document.getElementById("actions");
 a.style.display="grid";
 a.innerHTML="";
 const b=document.createElement("button");
 b.className="action primary";
 b.textContent="Revivre cette aventure";
 b.onclick=()=>{
  state={
   chapter:0,hp:100,mana:100,inventory:[],
   bossHp:65,shield:false,ending:false,nightGameWon:false
  };
  save();render();
 };
 a.appendChild(b);
}

function ending(){
 state.ending=true;
 save();
 render();
}

const originalAct=act;
act=function(type,arg){
 if(type==="ending"){ending();return;}
 originalAct(type,arg);
};

load();
render();
</script>
</body>
</html>

