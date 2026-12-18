[Семь_трасс_iPhone_звуки.html](https://github.com/user-attachments/files/36534026/_._iPhone_.html)
<!doctype html>
<html lang="ru">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<style>body{margin:0}[hidden]{display:none!important}
/* исправления: кнопки действий в окнах всегда видны, шестерёнка не перекрывается кнопками, тост учитывает вырез */
#setup .box>.go,#sclose,#qclose,#finish .box>.go{position:sticky;bottom:0;z-index:2}
#sclose,#qclose{background:#222839}
#toast{top:max(14px,calc(env(safe-area-inset-top,0px) + 6px))}
@media (pointer:coarse) and (orientation:landscape){#app #gear{right:auto;left:calc(50% + 86px);bottom:8px;min-width:54px;padding:4px 8px}}
/* Дополнительная адаптация для iPhone: безопасные зоны, динамическая высота и крупные кнопки */
html{height:100%;height:100dvh}
body,#app{height:100%;height:100dvh}
button{-webkit-tap-highlight-color:transparent;touch-action:manipulation}
#menu,.modal,.box{overscroll-behavior:contain}
#touch button{min-width:58px;min-height:58px}
@media (max-width:760px) and (orientation:portrait){
  #menu{top:34%;bottom:env(safe-area-inset-bottom,0px)}
  .scroll{padding-top:14px;padding-bottom:10px;gap:12px}
  #info{top:max(10px,env(safe-area-inset-top,0px));font-size:11px}
  #info b{font-size:20px}
  #mini{top:58px;right:max(10px,env(safe-area-inset-right,0px));width:82px;height:82px}
  #lead{top:104px;max-width:105px;font-size:10px}
  #tools{top:max(10px,env(safe-area-inset-top,0px));gap:5px}
  #tools button{padding:6px 8px}
  #touch{bottom:max(86px,calc(env(safe-area-inset-bottom,0px) + 78px));padding-left:max(12px,env(safe-area-inset-left,0px));padding-right:max(12px,env(safe-area-inset-right,0px))}
  #touch div{gap:7px}
  #touch button{width:58px;height:58px;font-size:18px}
  #touch .nit,#touch .br{font-size:10px}
  #speed{bottom:max(8px,env(safe-area-inset-bottom,0px));min-width:94px;padding:5px 8px}
  #speed b{font-size:24px}
  #gear{bottom:max(8px,env(safe-area-inset-bottom,0px));min-width:54px}
  #gear b{font-size:20px}
  #big{top:20%;font-size:40px}
  .modal{padding:max(10px,env(safe-area-inset-top,0px)) 10px max(10px,env(safe-area-inset-bottom,0px))}
  .box{padding:14px;gap:8px}
}
@media (orientation:landscape) and (max-height:560px){
  #touch{padding-left:max(12px,env(safe-area-inset-left,0px));padding-right:max(12px,env(safe-area-inset-right,0px))}
  #mini{right:max(10px,env(safe-area-inset-right,0px))}
  #speed{bottom:max(8px,env(safe-area-inset-bottom,0px))}
}

</style>
<title>Семь трасс</title>
<meta name="claude:search" content="3D гонки в браузере на русском языке. Игрок выбирает одну из двенадцати машин и цвет, одну из семи трасс (ночной город, пустыня, снежный перевал, тропический остров, осенний лес, вулкан, бесконечное прямое шоссе). На шести кольцевых трассах едет несколько кругов против пяти соперников, на четвёртой катается без соперников и финиша. Аркадный racing game с видом сзади, нитро и мини-картой.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Unbounded:wght@600;800&family=Golos+Text:wght@400;600&display=swap">
<style>
/* Layout: полноэкранная сцена, поверх неё гараж (панель справа / снизу) и приборы */
:root{color-scheme:dark;--bg:#10131c;--panel:rgba(16,19,28,.88);--line:#2c3346;--fg:#eef1f8;--mute:#9aa3b8;--accent:#ffd21f;--ink:#151200;--nitro:#35d6ff;
--disp:"Unbounded","Segoe UI",sans-serif;--body:"Golos Text",system-ui,sans-serif}
html,body{height:100%}
body{background:var(--bg);color:var(--fg);font-family:var(--body);overflow:hidden;user-select:none;-webkit-user-select:none}
#app{position:relative;height:100%;overflow:hidden}
#gl{position:absolute;inset:0;width:100%;height:100%;display:block;touch-action:none}
button{font:inherit;color:inherit;cursor:pointer;background:#1b2030;border:2px solid var(--line);border-radius:10px;padding:8px 12px}
button:focus-visible{outline:3px solid var(--nitro);outline-offset:2px}
button[aria-pressed="true"]{border-color:var(--accent)}
h1,h2{font-family:var(--disp);margin:0;text-wrap:balance}
#menu{position:absolute;top:0;bottom:0;right:0;width:min(440px,100%);box-sizing:border-box;background:var(--panel);display:flex;flex-direction:column;border-left:1px solid var(--line)}
.scroll{overflow-y:auto;min-height:0;flex:1;padding:18px max(16px,env(safe-area-inset-right,0px)) 12px max(16px,env(safe-area-inset-left,0px));display:flex;flex-direction:column;gap:16px}
.foot{padding:10px max(16px,env(safe-area-inset-right,0px)) 14px max(16px,env(safe-area-inset-left,0px));border-top:1px solid var(--line)}
h1{font-size:26px;font-weight:800}
h2{font-size:13px;font-weight:600;margin-bottom:8px}
.grid{display:grid;gap:8px}
#cars{grid-template-columns:repeat(4,1fr)}
#cars button{padding:8px 2px;font-size:13px;min-width:0;overflow:hidden;text-overflow:ellipsis}
#maps{grid-template-columns:repeat(2,1fr)}
#maps button{padding:8px;display:flex;flex-direction:column;align-items:center;gap:4px;min-width:0;font-size:13px;line-height:1.2}
#maps canvas{width:44%;aspect-ratio:1;max-width:100%}
#maps small{color:var(--mute);font-size:11px}
#colors,#levels,#laps,#modes,#cups,#stakes,#weathers,#tods{display:flex;gap:8px;flex-wrap:wrap}#modes button,#cups button,#stakes button,#weathers button,#tods button{flex:1 1 auto;font-size:13px}
#colors button{width:32px;height:32px;padding:0;border-radius:50%}
#colors button[aria-pressed="true"]{border-width:4px;border-color:#fff}
#levels button,#laps button{flex:1;font-size:13px}
.stat{display:grid;grid-template-columns:96px 1fr;align-items:center;gap:8px;font-size:12px;color:var(--mute);margin-bottom:5px}
.bar{height:7px;background:#242a3b;border-radius:4px;overflow:hidden}
.bar i{display:block;height:100%;background:var(--accent)}
.trow{display:grid;grid-template-columns:84px 1fr;align-items:center;gap:8px;font-size:13px;margin-bottom:6px}.tbtns{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}.tbtns button{padding:6px 2px;font-size:12px;color:var(--accent)}.tbtns button:first-child{color:var(--mute)}
.box.wide{width:min(560px,100%)}@media (orientation:landscape){#setup #maps{grid-template-columns:repeat(4,1fr)}}
.go{width:100%;background:var(--accent);color:var(--ink);border-color:var(--accent);font-family:var(--disp);font-weight:800;font-size:18px;padding:13px}
.hint{font-size:12px;color:var(--mute);margin:8px 0 0;text-align:center}
#hud{position:absolute;inset:0;pointer-events:none;font-variant-numeric:tabular-nums}
.chip{position:absolute;background:var(--panel);border-radius:12px;padding:8px 12px}
#info{left:max(12px,env(safe-area-inset-left,0px));top:12px;font-size:13px;line-height:1.5}
#info b{font-family:var(--disp);font-size:24px;display:block}
#mini{position:absolute;right:max(12px,env(safe-area-inset-right,0px));top:58px;width:120px;height:120px;background:var(--panel);border-radius:12px}
#tools{position:absolute;right:max(12px,env(safe-area-inset-right,0px));top:12px;display:flex;gap:8px;pointer-events:auto}
#tools button{font-size:12px;padding:6px 10px;background:var(--panel)}
#speed{left:50%;transform:translateX(-50%);bottom:14px;text-align:center;min-width:120px}
#speed b{font-family:var(--disp);font-size:30px}
#nbar{width:110px;margin:4px auto 0}#nbar i{background:var(--nitro)}
#big{position:absolute;left:0;right:0;top:26%;text-align:center;font-family:var(--disp);font-weight:800;font-size:64px;text-shadow:0 4px 18px #000}
#touch{position:absolute;left:0;right:0;bottom:92px;display:flex;justify-content:space-between;align-items:flex-end;padding:0 max(14px,env(safe-area-inset-right,0px)) 0 max(14px,env(safe-area-inset-left,0px))}
#touch div{display:flex;gap:10px;pointer-events:auto}
#touch button{width:70px;height:70px;border-radius:50%;background:var(--panel);font-size:22px;touch-action:none;padding:0}
#touch button.on{background:var(--accent);color:var(--ink)}
#touch .nit{border-color:var(--nitro);font-size:12px;font-weight:600}
#touch .br{font-size:12px}
.modal{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;padding:16px;background:rgba(8,10,16,.6)}
.box{background:#161a27;border:1px solid var(--line);border-radius:16px;padding:20px;width:min(380px,100%);max-height:100%;overflow:auto;display:flex;flex-direction:column;gap:10px}
table{border-collapse:collapse;width:100%;font-size:14px;font-variant-numeric:tabular-nums}
td{padding:6px 4px;border-bottom:1px solid var(--line)}td:last-child{text-align:right}
tr.me td{color:var(--accent);font-weight:600}
@media (max-width:760px) and (orientation:portrait){#menu{top:36%;width:100%;border-left:0;border-top:1px solid var(--line)}#mini{width:92px;height:92px}#big{font-size:48px}}
@media (orientation:landscape) and (max-height:560px){
#menu{width:min(360px,46%)}.scroll{padding-top:10px;gap:10px}h1{font-size:20px}h2{font-size:12px;margin-bottom:5px}.go{font-size:15px;padding:9px}.hint{font-size:11px;margin-top:5px}.foot{padding-top:8px;padding-bottom:8px}
#cars button{padding:5px 2px;font-size:12px}#maps canvas{width:34%}.stat{margin-bottom:2px}
#mini{width:88px;height:88px;top:52px}#info{top:8px}#info b{font-size:18px}#tools{top:8px}
#touch{bottom:10px}#touch button{width:62px;height:62px}#speed{bottom:8px;padding:4px 10px}#speed b{font-size:22px}
#big{top:18%;font-size:44px}.modal{padding:8px}.box{padding:14px;gap:8px}}

#toast{position:absolute;left:50%;top:14px;transform:translateX(-50%);background:var(--accent);color:var(--ink);font-weight:600;font-size:14px;padding:10px 16px;border-radius:12px;z-index:9;max-width:90%;text-align:center}
.wallet{font-family:var(--disp);font-size:13px;color:var(--accent);margin-top:6px}
.tgrid{display:grid;grid-template-columns:1fr 1fr;gap:4px 12px;font-size:12px}.tp{display:flex;justify-content:space-between;border-bottom:1px solid var(--line);padding:3px 0}.tp b{color:var(--accent);font-weight:600}
.row2{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.row2 button{font-size:13px;position:relative}
.badge{display:inline-block;min-width:18px;padding:0 5px;border-radius:9px;background:#e8322d;color:#fff;font-size:11px;line-height:18px;margin-left:4px}
.tabs{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}.tabs button{font-size:12px;padding:7px 2px}
.item{display:grid;grid-template-columns:1fr auto;gap:2px 10px;align-items:center;padding:8px 10px;border:1px solid var(--line);border-radius:10px;background:#1b2030;font-size:13px}
.item small{color:var(--mute);font-size:11px;grid-column:1}
.item button{grid-row:1/3;grid-column:2;font-size:12px;padding:6px 10px;white-space:nowrap}
.item button.buy{background:var(--accent);color:var(--ink);border-color:var(--accent);font-weight:600}
.item button:disabled{opacity:.45;cursor:default}
.item .bar{grid-column:1;margin-top:3px}
.list{display:flex;flex-direction:column;gap:8px}
.sw{display:flex;gap:6px;flex-wrap:wrap;grid-column:1}.sw button{width:26px;height:26px;padding:0;border-radius:50%;grid-row:auto;grid-column:auto}
.sw button[aria-pressed="true"]{border-color:#fff;border-width:3px}.sw button.lock{opacity:.4}
.prize{font-family:var(--disp);color:var(--accent);font-size:16px}
.qdone{color:#6fe38b;font-size:13px}
#lead{left:max(12px,env(safe-area-inset-left,0px));top:150px;font-size:12px;line-height:1.45;padding:6px 10px}
#lead div.me{color:var(--accent);font-weight:600}
#gear{position:absolute;right:max(12px,env(safe-area-inset-right,0px));bottom:14px;font-size:12px;text-align:center;min-width:70px}
#gear b{font-family:var(--disp);font-size:26px;display:block}
#drift{position:absolute;left:0;right:0;top:36%;text-align:center;font-family:var(--disp);font-size:22px;color:#ffd21f;text-shadow:0 2px 10px #000}
#cash{font-size:12px;color:var(--accent)}
@media (orientation:landscape) and (max-height:560px){#lead{top:124px;font-size:11px}#gear b{font-size:18px}}
</style>

<div id="app">
<canvas id="gl"></canvas>

<div id="menu">
  <div class="scroll">
    <h1>Семь трасс</h1><div class="wallet" id="wallet"></div>
    <div class="row2"><button id="msnd">Звук: вкл</button><button id="mmus">Музыка: вкл</button></div>
    <div class="row2"><button id="openShop">Магазин</button><button id="openQuests">Задания и награды<span class="badge" id="qbadge" hidden></span></button></div>
    <section><h2>Машина</h2><div class="grid" id="cars"></div></section>
    <section id="stats"></section>
    <section><h2>Цвет</h2><div id="colors"></div></section>
    <section><h2>Тюнинг</h2><div id="tune"></div></section>
  </div>
  <div class="foot"><button class="go" id="start">Поехали</button>
  <p class="hint">Клавиши: стрелки или WASD, пробел включает нитро, Esc ставит паузу. Занос: долгий крутой поворот на скорости или тормоз вместе с поворотом</p></div>
</div>

<div id="hud" hidden>
  <div class="chip" id="info"></div>
  <div id="tools"><button id="snd">Звук: вкл</button><button id="pbtn">Пауза</button></div>
  <canvas id="mini" width="240" height="240"></canvas>
  <div id="big"></div><div id="drift"></div>
  <div class="chip" id="lead"></div>
  <div class="chip" id="gear"><b id="gnum">N</b><div class="bar" id="rpm"><i id="rfill"></i></div><div class="bar" id="dbar" title="Повреждения" style="margin-top:3px"><i id="dfill" style="background:#e8322d;width:0"></i></div></div>
  <div id="touch">
    <div><button data-k="left" aria-label="Влево">◀</button><button data-k="right" aria-label="Вправо">▶</button></div>
    <div><button class="br" data-k="down">Тормоз</button><button class="nit" data-k="nitro">Нитро</button></div>
  </div>
  <div class="chip" id="speed"><b id="kmh">0</b> км/ч<div class="bar" id="nbar"><i id="nfill"></i></div></div>
</div>

<div class="modal" id="pause" hidden><div class="box"><h2>Пауза</h2><div id="pdist"></div><button class="go" id="resume">Продолжить</button><button id="quit">В гараж</button></div></div>
<div class="modal" id="setup" hidden><div class="box wide"><h2>Выбор заезда</h2><section id="modesec"><h2>Режим</h2><div id="modes"></div></section><section id="cupsec" hidden><h2>Турнир</h2><div id="cups"></div></section><section id="mapsec"><h2>Трасса</h2><div class="grid" id="maps"></div></section><section id="lapsec"><h2>Круги</h2><div id="laps"></div></section><section id="rivals"><h2>Соперники</h2><div id="levels"></div></section><section id="stakesec" hidden><h2>Ставка на дуэль</h2><div id="stakes"></div></section><section><h2>Погода</h2><div id="weathers"></div></section><section><h2>Время суток</h2><div id="tods"></div></section><section id="bonus"><h2>Бонусы на заезд</h2><div id="bonuses" style="display:flex;gap:8px;flex-wrap:wrap"></div></section><button class="go" id="go2">Старт</button><button id="back2">Назад в гараж</button></div></div>
<div class="modal" id="finish" hidden><div class="box"><h2 id="ftitle"></h2><div id="fbest"></div><div id="fprize"></div><table id="ftable"></table><button class="go" id="again">Ещё раз</button><button id="back">В гараж</button></div></div>
<div class="modal" id="shop" hidden><div class="box wide"><h2>Магазин <span id="cash"></span></h2><div class="tabs" id="stabs"></div><div class="list" id="slist"></div><button id="cheat" type="button">+1 000 000 ₽ (бесплатные деньги)</button><button id="sclose">Закрыть</button></div></div>
<div class="modal" id="quests" hidden><div class="box wide"><h2>Награды <span id="qcash"></span></h2><div class="tabs" id="qtabs"></div><div class="list" id="qlist"></div><button id="qclose">Закрыть</button></div></div>
<div id="toast" hidden></div>
<div class="modal" id="nogl" hidden><div class="box">Не удалось запустить 3D-графику. Откройте страницу в свежем Chrome, Safari или Firefox.</div></div>
</div>

<script>
"use strict";
const $=id=>document.getElementById(id);
const TAU=Math.PI*2, clamp=(v,a,b)=>v<a?a:v>b?b:v;
let seed=1; const rnd=()=>(seed=(seed*16807)%2147483647)/2147483647;
const rgb=h=>[(h>>16&255)/255,(h>>8&255)/255,(h&255)/255];

/* ---------- WebGL ---------- */
const canvas=$("gl");
const gl=canvas.getContext("webgl",{antialias:true,alpha:true,preserveDrawingBuffer:false});
if(!gl){$("nogl").hidden=false;$("menu").hidden=true;throw new Error("no webgl");}
function sh(t,s){const o=gl.createShader(t);gl.shaderSource(o,s);gl.compileShader(o);if(!gl.getShaderParameter(o,gl.COMPILE_STATUS))throw new Error(gl.getShaderInfoLog(o));return o}
const prog=gl.createProgram();
gl.attachShader(prog,sh(gl.VERTEX_SHADER,`attribute vec3 p,n,c;attribute float e;uniform mat4 vp,m;varying vec3 vN,vC,vP;varying float vE;
void main(){vec4 w=m*vec4(p,1.);vP=w.xyz;vN=mat3(m)*n;vC=c;vE=e;gl_Position=vp*w;}`));
gl.attachShader(prog,sh(gl.FRAGMENT_SHADER,`#ifdef GL_FRAGMENT_PRECISION_HIGH
precision highp float;
#else
precision mediump float;
#endif
varying vec3 vN,vC,vP;varying float vE;uniform vec3 eye,sun,amb,fog;uniform float dens;
void main(){vec3 n=normalize(vN);vec3 v=eye-vP;if(dot(n,v)<0.)n=-n;vec3 l=normalize(vec3(.4,.85,.3));
vec3 col=vC*(amb+sun*max(dot(n,l),0.));col=mix(col,vC*1.15,vE);float d=length(v);float f=1.-exp(-d*d*dens*dens);
gl_FragColor=vec4(mix(col,fog,f*(1.-vE*.5)),1.);}`));
gl.linkProgram(prog);gl.useProgram(prog);
const loc={};["p","n","c","e"].forEach(a=>{loc[a]=gl.getAttribLocation(prog,a);gl.enableVertexAttribArray(loc[a])});
["vp","m","eye","sun","amb","fog","dens"].forEach(u=>loc[u]=gl.getUniformLocation(prog,u));
gl.enable(gl.DEPTH_TEST);

/* матрицы (по столбцам) */
function mul(a,b){const r=new Float32Array(16);for(let c=0;c<4;c++)for(let w=0;w<4;w++)r[c*4+w]=a[w]*b[c*4]+a[4+w]*b[c*4+1]+a[8+w]*b[c*4+2]+a[12+w]*b[c*4+3];return r}
const trans=(x,y,z)=>new Float32Array([1,0,0,0,0,1,0,0,0,0,1,0,x,y,z,1]);
const rotY=a=>{const c=Math.cos(a),s=Math.sin(a);return new Float32Array([c,0,-s,0,0,1,0,0,s,0,c,0,0,0,0,1])};
const rotX=a=>{const c=Math.cos(a),s=Math.sin(a);return new Float32Array([1,0,0,0,0,c,s,0,0,-s,c,0,0,0,0,1])};
const IDENT=trans(0,0,0);
function persp(fov,asp,n,f,ox,oy){const t=1/Math.tan(fov/2);return new Float32Array([t/asp,0,0,0,0,t,0,0,-ox,-oy,(f+n)/(n-f),-1,0,0,2*f*n/(n-f),0])}
function look(e,t){let zx=e[0]-t[0],zy=e[1]-t[1],zz=e[2]-t[2],l=Math.hypot(zx,zy,zz);zx/=l;zy/=l;zz/=l;let xx=zz,xz=-zx;l=Math.hypot(xx,xz);xx/=l;xz/=l;
 const yx=zy*xz,yy=zz*xx-zx*xz,yz=-zy*xx;
 return new Float32Array([xx,yx,zx,0,0,yy,zy,0,xz,yz,zz,0,-(xx*e[0]+xz*e[2]),-(yx*e[0]+yy*e[1]+yz*e[2]),-(zx*e[0]+zy*e[1]+zz*e[2]),1])}

/* ---------- построение сеток ---------- */
class Mesh{
 constructor(){this.a=[]}
 tri(p,q,r,c,e=0){const ux=q[0]-p[0],uy=q[1]-p[1],uz=q[2]-p[2],vx=r[0]-p[0],vy=r[1]-p[1],vz=r[2]-p[2];
  const nx=uy*vz-uz*vy,ny=uz*vx-ux*vz,nz=ux*vy-uy*vx,l=Math.hypot(nx,ny,nz)||1;
  for(const s of[p,q,r])this.a.push(s[0],s[1],s[2],nx/l,ny/l,nz/l,c[0],c[1],c[2],e)}
 quad(a,b,c,d,col,e){this.tri(a,b,c,col,e);this.tri(a,c,d,col,e)}
 box(x,y,z,sx,sy,sz,col,yaw=0,e=0){const co=Math.cos(yaw),si=Math.sin(yaw);
  const P=(i,j,k)=>{const a=i*sx/2,b=k*sz/2;return[x+a*co+b*si,y+j*sy/2,z-a*si+b*co]};
  const F=[[[1,-1,-1],[1,1,-1],[1,1,1],[1,-1,1]],[[-1,-1,-1],[-1,-1,1],[-1,1,1],[-1,1,-1]],[[-1,1,-1],[-1,1,1],[1,1,1],[1,1,-1]],[[-1,-1,1],[1,-1,1],[1,1,1],[-1,1,1]],[[-1,-1,-1],[-1,1,-1],[1,1,-1],[1,-1,-1]]];
  for(const f of F)this.quad(...f.map(v=>P(...v)),col,e)}
 cone(x,y,z,r,h,n,col,r2=0,e=0){for(let i=0;i<n;i++){const a=i/n*TAU,b=(i+1)/n*TAU;
  const p=[x+Math.cos(a)*r,y,z+Math.sin(a)*r],q=[x+Math.cos(b)*r,y,z+Math.sin(b)*r];
  const s=[x+Math.cos(a)*r2,y+h,z+Math.sin(a)*r2],t=[x+Math.cos(b)*r2,y+h,z+Math.sin(b)*r2];
  this.tri(p,q,t,col,e);if(r2){this.tri(p,t,s,col,e);this.tri([x,y+h,z],s,t,col,e)}}}
 /* боковой профиль [z,y], выдавленный по ширине; w может сужаться кверху */
 extrude(pts,w,col,top=w,e=0){const ys=pts.map(p=>p[1]),lo=Math.min(...ys),hi=Math.max(...ys);
  const half=y=>(w+(top-w)*(y-lo)/(hi-lo||1))/2;
  const V=(p,s)=>[s*half(p[1]),p[1],p[0]];
  for(let i=0;i<pts.length;i++){const a=pts[i],b=pts[(i+1)%pts.length];this.quad(V(a,-1),V(b,-1),V(b,1),V(a,1),col,e)}
  for(const t of earcut(pts))for(const s of[-1,1])this.tri(V(t[0],s),V(t[1],s),V(t[2],s),col,e)}
 done(){const b=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,b);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array(this.a),gl.STATIC_DRAW);const n=this.a.length/10;this.a=null;return{b,n}}
}
function earcut(pts){const P=pts.slice(),out=[];let area=0;for(let i=0;i<P.length;i++){const a=P[i],b=P[(i+1)%P.length];area+=a[0]*b[1]-b[0]*a[1]}
 const sg=Math.sign(area),cr=(a,b,c)=>((b[0]-a[0])*(c[1]-a[1])-(b[1]-a[1])*(c[0]-a[0]))*sg;
 let guard=200;while(P.length>3&&guard--){for(let i=0;i<P.length;i++){const n=P.length,a=P[(i+n-1)%n],b=P[i],c=P[(i+1)%n];
  if(cr(a,b,c)<=0)continue;if(P.some(q=>q!==a&&q!==b&&q!==c&&cr(a,b,q)>=0&&cr(b,c,q)>=0&&cr(c,a,q)>=0))continue;
  out.push([a,b,c]);P.splice(i,1);break}}
 out.push([P[0],P[1],P[2]]);return out}
function draw(mesh,m){gl.bindBuffer(gl.ARRAY_BUFFER,mesh.b);
 gl.vertexAttribPointer(loc.p,3,gl.FLOAT,false,40,0);gl.vertexAttribPointer(loc.n,3,gl.FLOAT,false,40,12);
 gl.vertexAttribPointer(loc.c,3,gl.FLOAT,false,40,24);gl.vertexAttribPointer(loc.e,1,gl.FLOAT,false,40,36);
 gl.uniformMatrix4fv(loc.m,false,m);gl.drawArrays(gl.TRIANGLES,0,mesh.n)}

/* ---------- машины ---------- */
const CARS=[
 {name:"Стриж",kind:"Спорткупе",top:66,acc:24,turn:1.75,grip:8.5,w:2,r:.42,axle:[1.45,-1.45],
  body:[[-2.2,.35],[2.25,.35],[2.3,.7],[1.4,.95],[-1.7,1.05],[-2.25,.95]],cab:[[-1.5,1],[.9,.95],[.1,1.5],[-.85,1.5]],spoiler:1},
 {name:"Молния",kind:"Суперкар",top:76,acc:27,turn:1.6,grip:8,w:2.15,r:.45,axle:[1.5,-1.45],
  body:[[-2.25,.3],[2.4,.3],[2.4,.45],[.9,.9],[-1.6,1.1],[-2.3,1]],cab:[[-1.3,.98],[1,.85],[0,1.3],[-.5,1.3]],spoiler:2},
 {name:"Бизон",kind:"Маслкар",top:70,acc:29,turn:1.45,grip:6.5,w:2.15,r:.48,axle:[1.6,-1.55],
  body:[[-2.45,.42],[2.45,.42],[2.5,1],[.8,1.15],[-2.4,1.18]],cab:[[-1.6,1.12],[.55,1.12],[-.05,1.68],[-1.05,1.68]],stripes:1},
 {name:"Шустрик",kind:"Хэтчбек",top:59,acc:25,turn:2.05,grip:10,w:1.9,r:.4,axle:[1.2,-1.2],
  body:[[-1.75,.35],[1.85,.35],[1.9,.85],[.9,1.05],[-1.8,1.15]],cab:[[-1.75,1.1],[.85,1.02],[.2,1.75],[-1.6,1.75]]},
 {name:"Тайга",kind:"Внедорожник",top:58,acc:22,turn:1.7,grip:10.5,w:2.1,r:.58,axle:[1.45,-1.4],off:.8,
  body:[[-2.1,.65],[2.15,.65],[2.2,1.3],[1,1.45],[-2.15,1.45]],cab:[[-2.05,1.4],[.9,1.4],[.45,2.25],[-1.95,2.25]],rack:1},
 {name:"Мамонт",kind:"Пикап",top:61,acc:23,turn:1.55,grip:9,w:2.2,r:.6,axle:[1.65,-1.6],off:.7,
  body:[[-2.6,.7],[2.4,.7],[2.45,1.35],[1.3,1.5],[-2.6,1.45]],cab:[[-.55,1.45],[1.2,1.45],[.7,2.25],[-.45,2.25]]},
 {name:"Комета",kind:"Болид",top:80,acc:30,turn:1.95,grip:9.5,w:.95,r:.46,axle:[1.65,-1.45],open:1,
  body:[[-1.9,.3],[2.6,.3],[2.6,.45],[.7,.8],[-.3,1.05],[-1.9,.9]],cab:[[-.5,.95],[.2,.85],[-.1,1.3],[-.35,1.3]]},
 {name:"Гром",kind:"Бигфут",top:55,acc:26,turn:1.6,grip:9,w:2,r:.95,axle:[1.55,-1.5],off:.95,
  body:[[-2,1.35],[2.1,1.35],[2.15,2],[1.1,2.15],[-2,2.15]],cab:[[-1.1,2.1],[1,2.1],[.55,2.85],[-.95,2.85]]},
 {name:"Вихрь",kind:"Раллийный",top:63,acc:27,turn:1.9,grip:10.2,w:1.95,r:.46,axle:[1.3,-1.3],off:.6,spoiler:1,stripes:1,
  body:[[-2,.4],[2.05,.4],[2.1,.8],[1,1.02],[-1.95,1.1]],cab:[[-1.9,1.05],[.9,1],[.3,1.68],[-1.75,1.68]]},
 {name:"Призрак",kind:"Гиперкар",top:84,acc:31,turn:1.7,grip:8.2,w:2.1,r:.44,axle:[1.55,-1.5],spoiler:2,
  body:[[-2.3,.3],[2.45,.3],[2.5,.5],[1.2,.82],[-1.9,1.05],[-2.35,.95]],cab:[[-1.2,1],[.9,.84],[.1,1.32],[-.7,1.32]]},
 {name:"Скорпион",kind:"Багги",top:57,acc:28,turn:1.9,grip:10.5,w:1.9,r:.55,axle:[1.3,-1.3],off:.85,rack:1,
  body:[[-1.9,.5],[1.9,.5],[1.95,.95],[.6,1.05],[-1.9,1.1]],cab:[[-.9,1.05],[.7,1.05],[.35,1.75],[-.7,1.75]]},
 {name:"Титан",kind:"Грузовик",top:60,acc:21,turn:1.4,grip:9,w:2.3,r:.66,axle:[1.7,-1.7],off:.8,
  body:[[-2.5,.62],[2.5,.62],[2.55,1.3],[1.4,1.45],[-2.5,1.4]],cab:[[-1.3,1.4],[1.3,1.4],[.85,2.3],[-1.2,2.3]]},
 {name:"Стрела",kind:"Мотоцикл",top:78,acc:33,turn:2.4,grip:7.5,w:.55,r:.42,axle:[.95,-.95],bike:1,body:[[-1.1,.5],[1.1,.5],[1.15,.8],[.2,.95],[-1.05,.95]],cab:[[-.6,.95],[.2,.95],[0,1.45],[-.5,1.35]]},
 {name:"Кросс",kind:"Мотоцикл",top:52,acc:29,turn:2.5,grip:10,off:.8,w:.5,r:.5,axle:[.95,-.95],bike:1,body:[[-1.1,.5],[1.1,.5],[1.15,.8],[.2,.95],[-1.05,.95]],cab:[[-.6,.95],[.2,.95],[0,1.45],[-.5,1.35]]},
];
const COLORS=[0xe8322d,0xff8a1c,0xffd21f,0x2fbf4a,0x16b8c9,0x2563eb,0x8b3fe0,0xf04f9b,0xf1f3f6,0x23252c];
const carCache=new Map();
const L0={rim:0,neon:-1,spoil:-1,stripe:-1,tint:0};
function carMesh(i,color,look){const L=Object.assign({},L0,look),key=i+"_"+color+"_"+Object.values(L).join(".");if(carCache.has(key))return carCache.get(key);
 const c=CARS[i],m=new Mesh(),col=rgb(color),dark=rgb(0x14161d),glass=rgb(L.tint?0x0a0f18:0x27384f),grey=rgb(0x8c93a3);
 const hw=c.w/2, zs=c.body.map(p=>p[0]), ys=c.body.map(p=>p[1]);
 const front=Math.max(...zs), back=Math.min(...zs), floor=Math.min(...ys);
 if(c.bike){const rd=rgb(0x23252c),ch=rgb(0xc9cfdb);
  m.box(0,.78,.15,.3,.3,1.1,col);m.box(0,.8,-.55,.26,.12,.75,dark);m.box(0,.5,.2,.32,.36,.6,grey);m.box(0,.9,.9,.08,.9,.1,ch,0);
  m.box(0,1.32,.82,.9,.06,.06,dark);m.box(0,1.05,.98,.4,.4,.16,col);m.box(0,1.05,1.08,.22,.16,.05,rgb(0xfff6c8),0,1);m.box(0,.9,-1.05,.2,.08,.05,rgb(0xe8322d),0,1);
  m.box(.19,.42,-.7,.09,.09,.9,ch);m.box(0,1.28,-.25,.42,.7,.3,rd);m.box(0,1.85,-.12,.3,.3,.34,col);m.box(0,1.85,.03,.26,.12,.05,glass);
  for(const sd of[-1,1]){m.box(sd*.3,1.4,.3,.1,.1,.75,rd);m.box(sd*.2,.88,-.15,.12,.42,.5,rd)}}
 else m.extrude(c.body,c.w,col,c.w*.92);
 if(c.bike){}else if(c.open){m.extrude(c.cab,.55,dark);
  m.box(0,.38,2.55,2.3,.1,.55,col);m.box(0,1.35,-1.95,2,.12,.6,col);
  for(const s of[-1,1]){m.box(s*.95,1.05,-1.95,.08,.7,.65,dark);m.box(s*.75,.55,-.3,.55,.5,1.6,col);
   for(const z of c.axle)m.box(s*.75,.5,z,.9,.08,.12,grey)}
  m.box(0,1.38,-.3,.42,.3,.42,rgb(0xf4f4f4));}
 else{m.extrude(c.cab,c.w*.9,glass,c.w*.72);
  const top=Math.max(...c.cab.map(p=>p[1])),roof=c.cab.filter(p=>p[1]===top).map(p=>p[0]),a=Math.min(...roof),b=Math.max(...roof);
  m.box(0,top+.04,(a+b)/2,c.w*.74,.1,b-a+.08,col);
  const hoodY=z=>{let y=0;for(let k=1;k<c.body.length-1;k++){const p=c.body[k],q=c.body[k+1];if(z>=Math.min(p[0],q[0])&&z<=Math.max(p[0],q[0])&&p[0]!==q[0])y=Math.max(y,p[1]+(q[1]-p[1])*(z-p[0])/(q[0]-p[0]))}return y};
  if(c.stripes||L.stripe>=0){const sc=rgb(L.stripe>=0?STRIPES[L.stripe]:0xf4f4f4),hz=front-1.3;for(const s of[-.35,.35]){m.box(s,top+.1,(a+b)/2,.24,.03,b-a,sc);m.box(s,hoodY(hz)+.04,hz,.24,.03,1.5,sc);m.box(s,hoodY(back+.6)+.04,back+.6,.24,.03,1,sc)}}
  if(c.rack){for(const s of[-.6,.6])m.box(s,top+.22,(a+b)/2,.08,.1,b-a,dark);for(let z=a+.2;z<b;z+=.55)m.box(0,top+.3,z,1.4,.07,.09,dark);m.box(0,1.45,back-.2,.8,.8,.3,dark)}
  const spl=L.spoil>=0?L.spoil+1:c.spoiler||0;
  if(spl){const ry=c.body[c.body.length-1][1],y=Math.max(ry+.3+(spl>1?.15:0),c.spoiler?(c.spoiler>1?1.5:1.35):0);m.box(0,y,back+.25,c.w*.95,.09,spl>1?.55:.45,spl>1?dark:col);for(const s of[-.6,.6])m.box(s,(y+ry)/2,back+.3,.1,y-ry,.16,dark)}
  const fy=floor+.3;
  const chrome=rgb(0xc9cfdb),ca=c.cab,cz0=Math.min(...ca.map(p=>p[0])),cz1=Math.max(...ca.map(p=>p[0])),cy0=Math.min(...ca.map(p=>p[1])),cy1=Math.max(...ca.map(p=>p[1])),mid=(cz0+cz1)/2;
  for(const s of[-1,1]){m.box(s*(hw-.4),fy+.1,front+.01,.5,.2,.07,rgb(0xfff6c8),0,1);m.box(s*(hw-.4),fy+.1,front-.02,.54,.24,.04,chrome);
   m.box(s*(hw-.4),fy+.2,back-.02,.55,.18,.06,rgb(0xff2a2a),0,1);m.box(s*hw*.45,floor+.12,back-.05,.14,.12,.18,chrome);m.box(s*hw*.5,fy-.08,front+.01,.22,.09,.06,rgb(0xfff6c8),0,1);
   for(const z of c.axle)m.box(s*(hw-.03),c.r*.95,z,.1,c.r*1.45,c.r*2.5,dark);
   m.box(s*(c.w*.46+.1),cy0+.14,cz1-.15,.2,.12,.22,col);m.box(s*(c.w*.46+.03),cy0+.14,cz1-.15,.06,.04,.3,dark);
   m.box(s*c.w*.4,(cy0+cy1)/2,mid,.08,cy1-cy0,.1,dark);m.box(s*hw,(floor+cy0)/2+.05,mid,.04,Math.max(.2,cy0-floor-.25),.04,dark);m.box(s*hw,cy0-.02,mid+.5,.05,.05,.35,chrome)}
  m.box(0,fy+.1,front+.01,c.w*.3,.18,.07,dark);m.box(0,fy+.1,front+.02,c.w*.3,.03,.05,chrome);m.box(0,floor+.14,front+.02,.5,.14,.05,rgb(0xf4f4f4));m.box(0,floor+.14,back-.02,.5,.14,.05,rgb(0xf4f4f4));m.box(0,fy+.2,back-.02,c.w*.5,.05,.05,rgb(0xff2a2a),0,1);
  m.box(0,floor+.08,front,c.w*.85,.2,.12,dark);m.box(0,floor+.08,back,c.w*.85,.2,.12,dark);
  for(let k=0;k<3;k++)m.box(0,fy+.04+k*.06,front+.035,c.w*.28,.02,.03,chrome);
  for(const s of[-1,1]){m.box(s*hw*.5,floor+.13,back-.12,.17,.17,.3,chrome);m.box(s*hw*.5,floor+.13,back-.28,.1,.1,.04,dark);
   m.box(s*hw*.97,floor+.08,(front+back)/2,.08,.14,(front-back)-1.8,dark);
   for(const dz of[-.9,.25])m.box(s*hw*.95,(cy0+floor+.35)/2+.1,mid+dz,.06,Math.max(.3,cy0-floor-.4),.03,dark)}
  if(!c.rack&&!c.stripes){m.box(hw*.6,top+.32,back+.7,.03,.62,.03,dark);m.box(0,hoodY(front-1.1)+.03,front-1.1,.7,.025,.55,dark)}
  m.box(0,.025,(front+back)/2,c.w*1.04,.02,(front-back)*1.02,rgb(0x0a0a10));}
 if(c.open)m.box(0,.025,(front+back)/2,c.w*1.5,.02,(front-back)*1.02,rgb(0x0a0a10));
 if(L.neon>=0){const nc=rgb(NEONS[L.neon]);m.box(0,.07,(front+back)/2,c.w*1.22,.04,(front-back)*.92,nc,0,1);for(const s of[-1,1])m.box(s*(c.w*.62+.05),.1,(front+back)/2,.06,.1,(front-back)*.9,nc,0,1)}
 if(c.r>.7)for(const z of c.axle){m.box(0,c.r,z,c.w,.22,.22,grey);m.box(0,(c.r+floor)/2,z,.3,floor-c.r,.3,dark)}
 const w=new Mesh(),ww=c.r>.7?.85:c.r*.95;
 const ring=(x,r,a)=>[x,Math.cos(a)*r,Math.sin(a)*r];
 const rim=rgb(RIMS[L.rim]),tire=rgb(0x1a1b20),tire2=rgb(0x24262e),side=rgb(0x2a2c34),hub=rgb(0x4a5060),NS=24;
 for(let k=0;k<NS;k++){const a=k/NS*TAU,b=(k+1)/NS*TAU,h=ww/2,R=c.r;
  w.quad(ring(-h*.9,R,a),ring(h*.9,R,a),ring(h*.9,R,b),ring(-h*.9,R,b),k&1?tire:tire2);
  for(const s of[-1,1]){const x=s*h;
   w.quad(ring(s*h*.9,R,a),ring(s*h*.9,R,b),ring(x,R*.86,b),ring(x,R*.86,a),tire);
   w.quad(ring(x,R*.86,a),ring(x,R*.86,b),ring(x,R*.66,b),ring(x,R*.66,a),side);
   w.quad(ring(x,R*.66,a),ring(x,R*.66,b),ring(x*1.03,R*.62,b),ring(x*1.03,R*.62,a),rim);
   w.tri([x*1.03,0,0],ring(x*1.03,R*.62,a),ring(x*1.03,R*.62,b),hub)}}
 for(const s of[-1,1]){const x=s*ww/2;for(let k=0;k<NS;k++){const a=k/NS*TAU,b=(k+1)/NS*TAU;w.quad(ring(x*.99,c.r*.6,a),ring(x*.99,c.r*.6,b),ring(x*.99,c.r*.5,b),ring(x*.99,c.r*.5,a),rgb(0x6d7384))}
  w.quad(ring(x*.995,c.r*.52,.3),ring(x*.995,c.r*.52,.8),ring(x*.995,c.r*.6,.8),ring(x*.995,c.r*.6,.3),rgb(0xe8322d));
  for(let k=0;k<5;k++){const a=k/5*TAU+.3;w.quad(ring(x*1.07,c.r*.17,a-.1),ring(x*1.07,c.r*.17,a+.1),ring(x*1.07,c.r*.24,a+.1),ring(x*1.07,c.r*.24,a-.1),grey)}}
 for(const s of[-1,1])for(let k=0;k<6;k++){const a=k/6*TAU,x=s*ww/2*1.06,d=.13;
  w.quad(ring(x,c.r*.14,a-d),ring(x,c.r*.14,a+d),ring(x,c.r*.62,a+d*.5),ring(x,c.r*.62,a-d*.5),rim)}
 const res={body:m.done(),wheel:w.done(),track:c.bike?.1:c.open?1.08:hw+(c.r>.7?.3:-.05)};carCache.set(key,res);return res}
const rotZ=a=>{const c=Math.cos(a),s=Math.sin(a);return new Float32Array([c,s,0,0,-s,c,0,0,0,0,1,0,0,0,0,1])};
function drawCar(i,color,x,z,h,steer,spin,look){const c=CARS[i],g=carMesh(i,color,look),M=c.bike?mul(mul(trans(x,0,z),rotY(h)),rotZ(-steer*.38)):mul(trans(x,0,z),rotY(h));
 draw(g.body,M);
 c.axle.forEach((az,f)=>{for(const s of[-1,1])draw(g.wheel,mul(M,mul(trans(s*g.track,c.r,az),mul(rotY(f===0?steer*.4:0),rotX(spin/c.r)))))})}

const RAINN=matchMedia("(pointer:coarse)").matches?70:130;
const SNOWN=matchMedia("(pointer:coarse)").matches?70:150;
const smoke=[];
const puff=(()=>{const m=new Mesh();const c=rgb(0xdfe3ea);m.cone(0,0,0,.6,.45,6,c);m.cone(0,0,0,.6,-.45,6,c);return m.done()})();
const scaled=(x,y,z,k)=>new Float32Array([k,0,0,0,0,k,0,0,0,0,k,0,x,y,z,1]);

/* ---------- трассы ---------- */
const HALF=9, WALL=13.5;
const MAPS=[
 {name:"Ночной город",note:"Широкие прямые",grip:1,fog:0x1b1440,dens:.0026,sun:0x6a6fae,amb:0x8a82b4,ground:0x1c1d2b,road:0x3a3d4c,k1:0xff3d8b,k2:0xf2f2ff,wall:0x2ce6ff,glow:1,
  sky:"radial-gradient(circle at 78% 22%,#fff 0 16px,rgba(200,210,255,.5) 18px,transparent 70px),radial-gradient(circle at 12% 12%,#fff 0 1px,transparent 2px),radial-gradient(circle at 30% 26%,#fff 0 1px,transparent 2px),radial-gradient(circle at 48% 8%,#fff 0 1px,transparent 2px),radial-gradient(circle at 63% 30%,#fff 0 1px,transparent 2px),radial-gradient(circle at 90% 10%,#fff 0 1px,transparent 2px),radial-gradient(circle at 5% 33%,#fff 0 1px,transparent 2px),linear-gradient(#05041a 0%,#1b1440 42%,#6b2a78 52%,#1b1440 60%)",
  pts:[[0,-200],[140,-200],[230,-150],[230,-20],[140,20],[130,110],[210,170],[180,240],[40,240],[-30,160],[-120,170],[-220,220],[-270,120],[-220,40],[-270,-60],[-230,-180],[-120,-200]]},
 {name:"Пустыня",note:"Быстрые дуги",grip:.92,fog:0xf2c690,dens:.0019,sun:0xfff0d0,amb:0x8d7f78,ground:0xd99a55,road:0x55504e,k1:0xc8372d,k2:0xf6e7cf,wall:0xa9653a,glow:0,
  sky:"radial-gradient(circle at 24% 30%,#fffbe0 0 20px,rgba(255,240,180,.45) 22px,transparent 110px),linear-gradient(#3f8fd8 0%,#a9d4ee 35%,#f2c690 52%)",
  pts:[[0,-220],[180,-230],[280,-130],[230,-20],[300,90],[250,220],[100,210],[20,100],[-80,90],[-130,220],[-260,230],[-310,90],[-220,-10],[-300,-130],[-200,-230]]},
 {name:"Снежный перевал",note:"Скользко и извилисто",grip:.55,fog:0xc4d5e8,dens:.0032,sun:0xd8e2f4,amb:0x8b97ae,ground:0xe9f0f8,road:0x6d7789,k1:0x1f5fbf,k2:0xffffff,wall:0x7fa8d8,glow:0,
  sky:"radial-gradient(circle at 70% 26%,#fff 0 18px,rgba(255,255,255,.4) 20px,transparent 100px),linear-gradient(#5f7ba6 0%,#c4d5e8 50%)",
  pts:[[0,-180],[120,-190],[180,-110],[110,-40],[180,30],[260,110],[200,200],[90,160],[10,220],[-90,180],[-80,80],[-180,60],[-260,130],[-300,30],[-220,-40],[-250,-150],[-130,-200]]},
 {name:"Бесконечное шоссе",note:"Прямо, без соперников",endless:1,grip:1,fog:0xe98a6b,dens:.0024,sun:0xffc890,amb:0x8a7088,ground:0x7d6a4a,road:0x45414c,k1:0xffb02e,k2:0xfff2dc,wall:0x8b6f8f,glow:0,
  sky:"linear-gradient(#2d2a6e 0%,#8a4b8f 28%,#e98a6b 52%)"},
 {name:"Тропический остров",note:"Пляжи и пальмы",grip:1,fog:0xbfe6ea,dens:.0017,sun:0xfff4d8,amb:0x93a6a4,ground:0x2aa9bd,road:0x4b4a55,k1:0x18b7c9,k2:0xffffff,wall:0xf0e2b8,glow:0,
  sky:"radial-gradient(circle at 70% 24%,#fffbe0 0 20px,rgba(255,244,190,.45) 22px,transparent 110px),linear-gradient(#2a9fe0 0%,#8fd8ee 38%,#d6f1f0 52%)",
  pts:[[0,-210],[130,-220],[250,-160],[280,-40],[200,40],[250,130],[200,230],[70,215],[0,130],[-100,150],[-190,230],[-290,170],[-240,60],[-300,-50],[-240,-170],[-120,-200]]},
 {name:"Осенний лес",note:"Узкие повороты",grip:.9,fog:0xe0b283,dens:.0026,sun:0xffe0b0,amb:0x8a7566,ground:0x7a5430,road:0x403c3c,k1:0xd9622b,k2:0xf5e6c8,wall:0x6b4426,glow:0,
  sky:"radial-gradient(circle at 30% 30%,#ffe9b0 0 16px,rgba(255,200,120,.4) 18px,transparent 90px),linear-gradient(#6a8fb8 0%,#e8c496 50%)",
  pts:[[0,-200],[100,-230],[200,-190],[235,-110],[165,-45],[245,25],[260,130],[170,170],[110,100],[30,150],[60,240],[-60,260],[-120,180],[-60,100],[-160,60],[-250,110],[-290,20],[-200,-50],[-260,-130],[-160,-190]]},
 {name:"Вулкан",note:"Лава и жара",grip:.8,fog:0x3a1511,dens:.003,sun:0xff9a60,amb:0x7a4a44,ground:0x241618,road:0x2f2b2e,k1:0xff5a1f,k2:0xffd27a,wall:0xff4a1a,glow:1,
  sky:"radial-gradient(circle at 50% 54%,rgba(255,110,40,.55),transparent 55%),linear-gradient(#120808 0%,#3a1511 50%,#7a2a14 56%)",
  pts:[[0,-180],[140,-200],[250,-140],[210,-40],[110,0],[130,100],[250,130],[270,230],[150,260],[30,210],[-60,250],[-170,230],[-190,130],[-110,70],[-190,0],[-290,40],[-310,-70],[-210,-130],[-110,-100],[-90,-180]]},
];
const SEG=600;
function sample(pts){const n=pts.length,dense=[];
 for(let i=0;i<n;i++){const p=[0,1,2,3].map(k=>pts[(i+k-1+n)%n]);
  for(let j=0;j<40;j++){const t=j/40,t2=t*t,t3=t2*t;
   dense.push([0,1].map(d=>.5*(2*p[1][d]+(p[2][d]-p[0][d])*t+(2*p[0][d]-5*p[1][d]+4*p[2][d]-p[3][d])*t2+(3*p[1][d]-p[0][d]-3*p[2][d]+p[3][d])*t3)))}}
 let len=0;const acc=[0];for(let i=1;i<=dense.length;i++){const a=dense[i-1],b=dense[i%dense.length];len+=Math.hypot(b[0]-a[0],b[1]-a[1]);acc.push(len)}
 const N=Math.round(len/2),ds=len/N,S=[];let j=0;
 for(let i=0;i<N;i++){const s=i*ds;while(acc[j+1]<s)j++;const a=dense[j],b=dense[(j+1)%dense.length],t=(s-acc[j])/(acc[j+1]-acc[j]||1);S.push({x:a[0]+(b[0]-a[0])*t,z:a[1]+(b[1]-a[1])*t})}
 S.forEach((p,i)=>{const a=S[(i-1+N)%N],b=S[(i+1)%N];p.h=Math.atan2(b.x-a.x,b.z-a.z);p.nx=Math.cos(p.h);p.nz=-Math.sin(p.h)});
 S.forEach((p,i)=>{const d=S[(i+4)%N].h-S[(i-4+N)%N].h;p.k=Math.abs(Math.atan2(Math.sin(d),Math.cos(d)))/(8*ds)});
 return{S,N,ds,len}}
const TRACKS=MAPS.map(m=>m.endless?{S:[{x:0,z:0},{x:0,z:100}],N:2,ds:50,len:100}:sample(m.pts));
const worlds=[];
/* отрезок шоссе длиной SEG, который повторяется без швов; горы и солнце едут вместе с игроком */
let horizon=null;
function buildEndless(map){const m=new Mesh(),f=new Mesh();seed=4242;
 const road=rgb(map.road),k1=rgb(map.k1),k2=rgb(map.k2),wall=rgb(map.wall);
 const flat=(x1,x2,z1,z2,y,c,e=0)=>m.quad([x1,y,z1],[x2,y,z1],[x2,y,z2],[x1,y,z2],c,e);
 flat(-800,800,0,SEG,-.12,rgb(map.ground));
 for(let z=0;z<SEG;z+=4){flat(-HALF,HALF,z,z+4,0,road);
  for(const d of[-1,1]){flat(d*HALF,d*(HALF+1.3),z,z+4,.04,(z/4)&1?k1:k2);flat(d*(HALF-.6),d*(HALF-.3),z,z+4,.03,k2);
   m.quad([d*WALL,0,z],[d*WALL,0,z+4],[d*WALL,1.1,z+4],[d*WALL,1.1,z],(z/8|0)&1?wall:wall.map(v=>v*.72))}}
 for(let z=0;z<SEG;z+=12)for(const x of[-3,3])flat(x-.15,x+.15,z,z+5,.03,k2);
 const trunk=rgb(0x6a4630),leaf=rgb(0x2f6b4a);
 for(let z=10;z<SEG;z+=30)for(const d of[-1,1]){const x=d*(WALL+3+rnd()*2),h=6+rnd()*3;m.cone(x,0,z,.45,h,6,trunk,.25);
  for(let i=0;i<6;i++){const a=i/6*TAU+rnd(),c=Math.cos(a),q=Math.sin(a);
   m.tri([x,h,z],[x+c*2-q*.7,h+.8,z+q*2+c*.7],[x+c*4,h-.9,z+q*4],leaf);m.tri([x,h,z],[x+c*4,h-.9,z+q*4],[x+c*2+q*.7,h+.8,z+q*2-c*.7],leaf)}}
 for(let i=0;i<150;i++){const d=rnd()<.5?-1:1,x=d*(24+rnd()*120),z=8+rnd()*(SEG-16),r=1+rnd()*3;
  m.cone(x,0,z,r,r*(.5+rnd()),6,rgb([0x8f5f45,0x4f6b42,0x7a5138][rnd()*3|0]),r*.35)}
 /* арка на стыке отрезков */
 for(const d of[-1,1])m.box(d*12,4,1,.8,8,.8,rgb(0x3b2f4a));m.box(0,8.2,1,25,1.2,.8,rgb(0x3b2f4a));m.box(0,8.2,.55,18,.4,.1,k1,0,.9);
 for(const d of[-1,1])for(let i=0;i<9;i++){const x=d*(260+rnd()*240),z=-300+i*150+rnd()*60,r=90+rnd()*80;f.cone(x,0,z,r,45+rnd()*75,6,rgb(0x6d4a72),r*.2)}
 for(let i=0;i<30;i++){const a=i/30*TAU,b=(i+1)/30*TAU;f.tri([0,45,1150],[Math.cos(a)*95,45+Math.sin(a)*95,1150],[Math.cos(b)*95,45+Math.sin(b)*95,1150],rgb(0xfff0a8),1)}
 horizon=f.done();return m.done()}
function buildWorld(mi){if(worlds[mi])return worlds[mi];
 if(MAPS[mi].endless)return worlds[mi]=buildEndless(MAPS[mi]);
 const map=MAPS[mi],{S,N}=TRACKS[mi],m=new Mesh();seed=77+mi*991;
 const at=(p,o,y)=>[p.x+p.nx*o,y,p.z+p.nz*o];
 const strip=(o1,o2,y1,y2,col,e,i)=>{const a=S[i],b=S[(i+1)%N];m.quad(at(a,o1,y1),at(a,o2,y2),at(b,o2,y2),at(b,o1,y1),col,e)};
 m.quad([-1500,-.12,-1500],[1500,-.12,-1500],[1500,-.12,1500],[-1500,-.12,1500],rgb(map.ground));
 const road=rgb(map.road),k1=rgb(map.k1),k2=rgb(map.k2),wall=rgb(map.wall);
 for(let i=0;i<N;i++){
  strip(-HALF,HALF,0,0,road,0,i);
  for(const s of[-1,1]){strip(s*HALF,s*(HALF+1.3),.04,.04,(i>>1)&1?k1:k2,map.glow*.5,i);
   strip(s*(HALF-.6),s*(HALF-.3),.03,.03,k2,map.glow*.6,i);
   strip(s*WALL,s*WALL,0,map.glow?.55:1.1,(i>>2)&1?wall:wall.map(v=>v*.72),map.glow,i)}
  if(i%5<2)strip(-.18,.18,.03,.03,k2,map.glow*.6,i);
 }
 const s0=S[0],yaw=s0.h;
 for(let r=0;r<2;r++)for(let k=0;k<12;k++){const p=S[(r*1)%N],o=-HALF+1.5*k+.75;m.box(p.x+p.nx*o,.05,p.z+p.nz*o,1.5,.02,2,(k+r)&1?rgb(0x111111):rgb(0xffffff),yaw)}
 for(const s of[-1,1])m.box(s0.x+s0.nx*s*11.5,4,s0.z+s0.nz*s*11.5,.8,8,.8,rgb(0x40465a),yaw);
 for(let k=0;k<23;k++)for(let r=0;r<2;r++){const o=-11+k;m.box(s0.x+s0.nx*o,7.4+r,s0.z+s0.nz*o,1,1,.5,(k+r)&1?rgb(0x111111):rgb(0xffffff),yaw,.4)}
 const clear=(x,z,d)=>S.every((p,i)=>i%3||(p.x-x)**2+(p.z-z)**2>d*d);
 const place=(count,minD,maxD,rad,fn)=>{let done=0,tries=0;while(done<count&&tries++<count*30){const p=S[rnd()*N|0],s=rnd()<.5?-1:1,d=minD+rnd()*(maxD-minD),x=p.x+p.nx*s*d,z=p.z+p.nz*s*d;
  if(clear(x,z,WALL+rad+1)){fn(x,z,p);done++}}};
 if(mi===0){
  const lights=[0xffd98a,0x8fe9ff,0xff8fd0].map(rgb);
  place(190,24,110,11,(x,z)=>{const w=9+rnd()*9,h=12+rnd()*rnd()*65,c=rgb([0x2a2c4a,0x1f2340,0x362a52][rnd()*3|0]),lc=lights[rnd()*3|0];
   m.box(x,h/2,z,w,h,w,c);m.box(x,h+.2,z,w+.3,.4,w+.3,lc,0,.7);
   for(let y=3;y<h-2;y+=3.4)for(let u=-w/2+1.6;u<w/2-1;u+=2.6)for(const s of[-1,1]){
    if(rnd()<.38)m.box(x+u,y,z+s*(w/2+.06),1.3,1.6,.05,lc,0,.85);
    if(rnd()<.38)m.box(x+s*(w/2+.06),y,z+u,.05,1.6,1.3,lc,0,.85)}});
  for(let i=0;i<N;i+=18){const p=S[i],s=(i/18)&1?1:-1,x=p.x+p.nx*s*15,z=p.z+p.nz*s*15;m.box(x,3.5,z,.3,7,.3,rgb(0x4b5070));m.box(x-p.nx*s*1.2,7,z-p.nz*s*1.2,2.6,.25,.5,rgb(0xffe9a8),p.h,1)}
 }else if(mi===1){
  const green=rgb(0x3f8a4a);
  place(230,17,80,2,(x,z)=>{const h=3+rnd()*4;m.cone(x,0,z,.55,h,7,green,.45);
   for(const s of[-1,1])if(rnd()<.75){const y=h*(.35+rnd()*.25);m.box(x+s*.9,y,z,1.4,.5,.5,green);m.cone(x+s*1.5,y,z,.3,1.6,6,green,.25)}});
  place(160,17,100,4,(x,z)=>{const r=1+rnd()*3;m.cone(x,0,z,r,r*(.5+rnd()*.7),6,rgb([0xb06a3c,0x9a5634,0xc07c46][rnd()*3|0]),r*.4)});
  place(34,70,190,30,(x,z)=>{const r=14+rnd()*16,h=18+rnd()*30;m.cone(x,0,z,r,h,7,rgb(0xb65f38),r*.7);m.cone(x,h,z,r*.7,4,7,rgb(0xd98452),r*.55)});
 }else if(mi===2){
  const trunk=rgb(0x5b3f2c),g=rgb(0x1f5c47),snow=rgb(0xf6faff);
  place(620,16,90,3,(x,z)=>{const s=.8+rnd()*.9;m.cone(x,0,z,.35*s,1.4*s,5,trunk,.3*s);m.cone(x,1.2*s,z,2.6*s,3.4*s,7,g);m.cone(x,2.9*s,z,2*s,3*s,7,g);m.cone(x,4.5*s,z,1.3*s,2.4*s,7,snow)});
  place(90,17,60,2,(x,z)=>{m.cone(x,0,z,1+rnd()*2,.7+rnd(),7,snow,.5)});
 }else if(mi===4){
  const sand=rgb(0xeed9a2),trunk=rgb(0x7a5a38),leaf=rgb(0x2f9a4a),leaf2=rgb(0x3dbb5c),red=rgb(0xe8322d),wh=rgb(0xf6f6f6),wood=rgb(0xb08a58);
  for(let i=0;i<N;i++)for(const sd of[-1,1])strip(sd*(WALL+.1),sd*(WALL+22),.01,.01,sand,0,i);
  place(260,16,32,2,(x,z)=>{const h=5+rnd()*3;m.cone(x,0,z,.4,h,6,trunk,.22);for(let i=0;i<6;i++){const a=i/6*TAU+rnd(),c=Math.cos(a),q=Math.sin(a);
   m.tri([x,h,z],[x+c*2-q*.7,h+.8,z+q*2+c*.7],[x+c*4,h-.9,z+q*4],leaf);m.tri([x,h,z],[x+c*4,h-.9,z+q*4],[x+c*2+q*.7,h+.8,z+q*2-c*.7],leaf2)}});
  place(45,16,32,2,(x,z)=>{m.box(x,1.1,z,.1,2.2,.1,wh);m.cone(x,2.1,z,1.6,.5,8,rnd()<.5?red:wh,0)});
  place(18,20,32,4,(x,z)=>{m.box(x,1.3,z,4,2.6,4,wood);m.cone(x,2.6,z,3.2,1.3,4,red,0)});
  place(36,45,150,10,(x,z)=>{const y=rnd()*3;m.box(x,.3,z,4,.7,1.5,wh,y);m.box(x,.75,z,3.2,.1,1.3,red,y);m.cone(x,1,z,1.1,3.5,3,wh,0)});
 }else if(mi===5){
  const trunk=rgb(0x4a3322),cols=[0xd9622b,0xe8a02a,0xb8401f,0xf0c040,0x8a5a2a].map(rgb),wood=rgb(0x8a6a44),rk=rgb(0x7d7770),cap=rgb(0xd7322d),st=rgb(0xf0e8d8);
  place(720,16,95,3,(x,z)=>{const sc=.8+rnd()*1;m.cone(x,0,z,.35*sc,2.2*sc,5,trunk,.3*sc);m.cone(x,1.6*sc,z,2.4*sc,3*sc,7,cols[rnd()*5|0],.4*sc);m.cone(x,3.2*sc,z,1.7*sc,2.4*sc,7,cols[rnd()*5|0],.2*sc)});
  place(40,16,40,2,(x,z)=>m.box(x,.4,z,.8,.8,3.5,trunk,rnd()*3));
  place(80,17,90,3,(x,z)=>{const r=.8+rnd()*2;m.cone(x,0,z,r,r*.7,6,rk,r*.45)});
  place(45,16,40,1.5,(x,z)=>{m.cone(x,0,z,.12,.5,6,st,.12);m.cone(x,.5,z,.45,.25,7,cap,.05)});
  for(let i=0;i<N;i+=2)for(const sd of[-1,1]){const p=S[i],x=p.x+p.nx*sd*(WALL+1.3),z=p.z+p.nz*sd*(WALL+1.3);m.box(x,.7,z,.14,1.4,.14,wood,p.h);m.box(x+Math.sin(p.h)*2,.55,z+Math.cos(p.h)*2,.08,.1,4.1,wood,p.h);m.box(x+Math.sin(p.h)*2,1,z+Math.cos(p.h)*2,.08,.1,4.1,wood,p.h)}
 }else if(mi===6){
  const rock=[0x2b2224,0x3a2c2e,0x1c1618].map(rgb),lava=rgb(0xff5a1f),lava2=rgb(0xffb030);
  place(260,16,100,4,(x,z)=>{const r=1+rnd()*3.5;m.cone(x,0,z,r,r*(.8+rnd()*1.2),6,rock[rnd()*3|0],r*.25)});
  place(40,19,75,8,(x,z)=>{const r=3+rnd()*6;m.cone(x,.03,z,r,.02,10,lava,r,1);m.cone(x,.06,z,r*.55,.02,10,lava2,r*.55,1)});
  place(34,17,80,3,(x,z)=>{m.box(x,2.5,z,1,5,1,rock[0]);m.box(x,5.1,z,1.3,.5,1.3,lava2,0,1)});
 }

 /* общая детализация: столбики, фонари, шиныые барьеры, знаки поворотов, трибуны, билборды, облака */
 {const snow0=rgb(0xf6faff),white=rgb(0xf4f4f4),red=rgb(0xd7322d),dk=rgb(0x2b2e3a),yel=rgb(0xffc928),blk=rgb(0x15161c);
  for(let i=0;i<N;i+=6){const p=S[i];for(const sd of[-1,1]){const x=p.x+p.nx*sd*(WALL+.4),z=p.z+p.nz*sd*(WALL+.4);m.box(x,.7,z,.16,1.4,.16,white,p.h);m.box(x,1.2,z,.17,.25,.17,red,p.h,map.glow?.8:.25)}}
  if(mi>0)for(let i=7;i<N;i+=26){const p=S[i],sd=(i/26|0)&1?1:-1,x=p.x+p.nx*sd*17,z=p.z+p.nz*sd*17;
   m.box(x,4,z,.25,8,.25,mi===2?rgb(0x4a5062):rgb(0x6a4a30),p.h);
   if(mi===1){m.box(x,7.3,z,.2,.2,3,rgb(0x6a4a30),p.h);m.box(x,6.7,z,.2,.2,2.2,rgb(0x6a4a30),p.h)}
   else{m.box(x-p.nx*sd*1,8,z-p.nz*sd*1,2.2,.3,.5,rgb(0xfff2c0),p.h,1);if(mi===2)m.box(x,8.25,z,.7,.15,.7,snow0,p.h)}}
  for(let i=5;i<N;i+=40){const p=S[i],dh=Math.atan2(Math.sin(S[(i+4)%N].h-S[(i-4+N)%N].h),Math.cos(S[(i+4)%N].h-S[(i-4+N)%N].h));
   if(p.k>.009){const inner=Math.sign(dh)||1,o=-inner;
    for(let r=0;r<3;r++){const q=S[(i+r*2)%N],x=q.x+q.nx*inner*(WALL-1),z=q.z+q.nz*inner*(WALL-1);for(let t=0;t<3;t++)m.cone(x,t*.5,z,.55,.5,8,(t+r)&1?red:white,.55)}
    for(let r=0;r<3;r++){const q=S[(i+r*3)%N],x=q.x+q.nx*o*(WALL+1.6),z=q.z+q.nz*o*(WALL+1.6);m.box(x,.9,z,.15,1.8,.15,dk,q.h);m.box(x,2,z,2.6,1.2,.12,yel,q.h,.35);m.box(x+q.nx*o*.1,2,z+q.nz*o*.1,.5,.9,.14,blk,q.h+Math.PI/4*o)}}}
  /* трибуны у старта */
  const crowd=[0xe8322d,0xffd21f,0x2563eb,0xf1f3f6,0x2fbf4a,0xf04f9b].map(rgb);
  for(const sd of[-1,1])for(let j=0;j<3;j++){const off=WALL+5+j*2.4,h=(j+1)*1.5,x=s0.x+s0.nx*sd*off,z=s0.z+s0.nz*sd*off+0;
   m.box(x+s0.h*0,h/2,z,2.4,h,44,rgb(0x3a4054),yaw);
   for(let u=-20;u<=20;u+=1.3)if(rnd()<.85)m.box(x+Math.sin(yaw)*u,h+.45,z+Math.cos(yaw)*u,.55,.9,.5,crowd[rnd()*6|0],yaw)}
  for(const sd of[-1,1])m.box(s0.x+s0.nx*sd*(WALL+9.5),4,s0.z+s0.nz*sd*(WALL+9.5),1,8,46,rgb(0x23273a),yaw);
  /* билборды */
  const bb=[0xff3d8b,0x2ce6ff,0xffc928,0x2fbf4a].map(rgb);
  for(let i=20;i<N;i+=90){const p=S[i],sd=(i/90|0)&1?1:-1,x=p.x+p.nx*sd*24,z=p.z+p.nz*sd*24;
   for(const u of[-3.5,3.5])m.box(x+Math.sin(p.h)*u,3,z+Math.cos(p.h)*u,.3,6,.3,dk,p.h);
   m.box(x,7,z,.4,4,10,rgb(0x1a1d2a),p.h);m.box(x-p.nx*sd*.25,7,z-p.nz*sd*.25,.1,3.2,9,bb[(i/90|0)%4],p.h,.8)}
  if(mi===0)for(let i=60;i<N-30;i+=130){const p=S[i];for(const sd of[-1,1])m.box(p.x+p.nx*sd*12,4,p.z+p.nz*sd*12,.7,8,.7,rgb(0x2a2e44),p.h);
   m.box(p.x,8.2,p.z,.9,.9,25,rgb(0x2a2e44),p.h);m.box(p.x-Math.sin(p.h)*0,7.2,p.z,.15,1.6,9,bb[(i/130|0)%4],p.h,1)}
  if(mi>0&&mi!==6)for(let i=0;i<26;i++){const a=rnd()*TAU,d=160+rnd()*380,x=Math.cos(a)*d,z=Math.sin(a)*d;if(!clear(x,z,40))continue;const r=18+rnd()*26;m.cone(x,70+rnd()*60,z,r,5,7,rgb(0xffffff),r*.75)}
  if(mi===2)place(22,18,70,3,(x,z)=>{const sn=rgb(0xf6faff);m.cone(x,0,z,1,1.2,8,sn,.75);m.cone(x,1.2,z,.72,.9,8,sn,.5);m.cone(x,2.1,z,.46,.6,8,sn,.4);m.box(x+.4,2.4,z,.5,.12,.12,rgb(0xff8a1c))})}
 for(let i=0;i<34;i++){const a=i/34*TAU+rnd()*.1,d=520+rnd()*90,x=Math.cos(a)*d,z=Math.sin(a)*d,h=50+rnd()*100,r=80+rnd()*60;
  if(mi===6){m.cone(x,0,z,r,h,6,rgb(0x2a1a1c),r*.3);m.cone(x,h,z,r*.3,6,6,rgb(0xff5a1f),r*.12,1)}else if(mi===4)m.cone(x,0,z,r,h*.5,6,rgb(0x3f9a6a),r*.4);else if(mi===5)m.cone(x,0,z,r,h*.5,6,rgb(0x8a5a38),r*.4);
  else if(mi===2){m.cone(x,0,z,r,h,6,rgb(0x6b7f9f),r*.35);m.cone(x,h,z,r*.35,h*.45,6,rgb(0xf6faff))}else if(mi===1)m.cone(x,0,z,r,h*.6,5,rgb(0xa8623f),r*.4)}
 return worlds[mi]=m.done()}
const podium=(()=>{const m=new Mesh();m.cone(0,-.6,0,4.4,.6,40,rgb(0x2c3346),4.2);m.cone(0,-.62,0,4.6,.3,40,rgb(0xffd21f),4.6);m.cone(0,-1,0,40,.35,40,rgb(0x171b28),39);return m.done()})();

/* ---------- состояние ---------- */
const store={get(k){try{return JSON.parse(localStorage.getItem("tri-trassy:"+k))}catch(e){return null}},set(k,v){try{localStorage.setItem("tri-trassy:"+k,JSON.stringify(v))}catch(e){}}};
const sel=Object.assign({car:0,color:0,map:0,level:1,laps:2},store.get("sel")||{});
delete sel.tune;
const LEVELS=[["Легко",.86],["Нормально",.97],["Сложно",1.06]];
/* ---------- экономика, тюнинг, задания ---------- */
const save=Object.assign({money:3000,owned:[0,3],tunes:{},looks:{},items:{nitro:0,sponsor:0,launch:0},use:{},stats:{},claimed:{}},store.get("save")||{});
const persist=()=>store.set("save",save);
const money=n=>Math.round(n).toLocaleString("ru-RU").replace(/[\u00a0\u202f]/g," ")+" ₽";
const PRICE=[0,26000,15000,0,13000,16000,45000,32000,20000,70000,22000,38000,30000,18000];
const PRIZE=[0,4000,2500,1500],CONSOL=300,MAPMULT=[1,1.1,1.25,0,1.15,1.2,1.35],LVLMULT=[.7,1,1.4];
const PARTS=[
 {k:"eng",n:"Двигатель",d:"+4% к скорости и +6% к разгону за уровень",b:900},
 {k:"tire",n:"Шины",d:"+6% сцепления и +4% управления",b:700},
 {k:"nit",n:"Нитро",d:"Нитро дольше работает и быстрее заряжается",b:800},
 {k:"trb",n:"Турбонаддув",d:"Сильнее разгон и выше скорость на нитро",b:1000},
 {k:"brk",n:"Тормоза",d:"Короче тормозной путь, лучше занос",b:600},
 {k:"wgt",n:"Облегчение",d:"+4% разгона и +2% управления",b:650},
 {k:"aero",n:"Аэродинамика",d:"+2% скорости и +3% сцепления",b:750},
 {k:"susp",n:"Подвеска",d:"Управление, бездорожье, мягче удары о стену",b:700}];
const partCost=(p,l)=>Math.round(p.b*[1,2.4,4.5][l]/50)*50;
const tuneOf=ci=>Object.assign({eng:0,tire:0,nit:0,trb:0,brk:0,wgt:0,aero:0,susp:0},save.tunes[ci]);
const tuneSum=()=>CARS.reduce((a,_,i)=>a+Object.values(tuneOf(i)).reduce((x,y)=>x+y,0),0);
function tuned(ci){const c=CARS[ci],t=tuneOf(ci);
 return{...c,t,top:c.top*(1+.04*t.eng+.02*t.aero),acc:c.acc*(1+.06*t.eng+.04*t.wgt),grip:c.grip*(1+.06*t.tire+.03*t.aero),turn:c.turn*(1+.04*t.tire+.02*t.wgt+.03*t.susp),
  off:Math.min(1,(c.off||0)+(c.off?.08:.05)*t.susp),brake:42*(1+.15*t.brk),brkDrift:9*(1+.1*t.brk),nitDrain:.35/(1+.3*t.nit),nitRegen:.06*(1+.4*t.nit),
  boostAcc:1.7+.15*t.trb,boostTop:1.25+.015*t.trb,wallK:1-.12*t.susp}}
/* внешний вид */
const RIMS=[0xd5dae6,0xffd21f,0xe8322d,0x2ce6ff,0x2b2d36,0xf04f9b],NEONS=[0x2ce6ff,0xff3d8b,0x7dff4a,0xffd21f,0xa86bff],STRIPES=[0xf4f4f4,0x151515,0xe8322d,0x2563eb,0xffd21f];
const SPOIL=["Нет","Спорт","Гоночный"];
const LOOKP={rim:400,neon:1500,spoil:1200,stripe:900,tint:600};
const lookOf=ci=>{const l=save.looks[ci]=save.looks[ci]||{cur:{},own:{}};l.cur=Object.assign({rim:0,neon:-1,spoil:-1,stripe:-1,tint:0},l.cur);return l};
const hex=c=>"#"+c.toString(16).padStart(6,"0");
/* задания */
const QUESTS=[
 ["Первый старт","Проведите 1 заезд","races",1,500],["Золото","Победите в заезде","wins",1,2000],["Призёр","Попадите на подиум 3 раза","podiums",3,1500],
 ["Серия побед","Одержите 5 побед","wins",5,5000],["Король города","Победите 2 раза в Ночном городе","win_0",2,3000],["Хозяин пустыни","Победите 2 раза в Пустыне","win_1",2,3000],
 ["Покоритель перевала","Победите 2 раза на Снежном перевале","win_2",2,4000],["Дрифтер","Суммарно 60 секунд в заносе","driftSec",60,1500],["Мастер заноса","Суммарно 300 секунд в заносе","driftSec",300,5000],
 ["Нитро-маньяк","Суммарно 60 секунд на нитро","nitroSec",60,1500],["Обгонщик","Совершите 25 обгонов","passes",25,2000],["Чистая гонка","Финишируйте без единого касания","clean",1,1500],
 ["Марафонец","Проедьте 50 км","km",50,3000],["Скоростной демон","Разгонитесь до 250 км/ч","topSpeed",250,2500],["Шоссе: 5 км","Проедьте 5 км за один заезд по шоссе","endBest",5,2500],
 ["Шоссе: 20 км","Проедьте 20 км за один заезд по шоссе","endBest",20,4000],["Механик","Установите 8 улучшений","tuneSum",8,2000],["Полный тюнинг","Установите 24 улучшения","tuneSum",24,8000],
 ["Коллекционер","Купите машины: в гараже 4","ownedN",4,3000],["Автопарк","Соберите все 14 машин","ownedN",14,15000],["Рекордсмен","Побейте 3 рекорда трасс","records",3,2500],["Стиляга","Купите 3 элемента внешнего вида","lookBuys",3,1000],
 ["Островной чемпион","Победите на Тропическом острове","win_4",1,3500],["Осенний гонщик","Победите в Осеннем лесу","win_5",1,4000],["Укротитель вулкана","Победите на Вулкане","win_6",1,5000],["Все трассы","Победите на всех шести трассах","winMaps",6,8000]];
const qstat=k=>k==="winMaps"?[0,1,2,4,5,6].filter(i=>save.stats["win_"+i]>0).length:k==="tuneSum"?tuneSum():k==="ownedN"?save.owned.length:save.stats[k]||0;
const qdone=i=>qstat(QUESTS[i][2])>=QUESTS[i][3],qready=()=>QUESTS.reduce((a,_,i)=>a+(qdone(i)&&!save.claimed[i]?1:0),0);
function toast(t){const e=$("toast");e.textContent=t;e.hidden=false;clearTimeout(toast.h);toast.h=setTimeout(()=>e.hidden=true,2600)}
/* рекорд свой для каждого числа кругов; для трёх кругов ключ прежний */
/* ---------- режимы, погода, время суток, повреждения, достижения, награды ---------- */
Object.assign(save,{dmg:save.dmg||{},ach:save.ach||{},daily:save.daily||{last:"",streak:0},hist:save.hist||[]});
for(const[k,v]of[["mode",0],["weather",0],["tod",0],["stake",0],["cup",0]])if(sel[k]==null)sel[k]=v;
const earn=n=>{save.money+=n;save.stats.earned=(save.stats.earned||0)+n};
const mixc=(a,b,t)=>{const f=(a>>16&255)*(1-t)+(b>>16&255)*t,g=(a>>8&255)*(1-t)+(b>>8&255)*t,h=(a&255)*(1-t)+(b&255)*t;return(Math.round(f)<<16)|(Math.round(g)<<8)|Math.round(h)};
const MODES=["Гонка","На время","Дуэль","Турнир"],WEATHERS=["Ясно","Дождь","Туман","Случайно"],TODS=["По трассе","День","Вечер","Ночь"],STAKES=[0,1000,3000,10000];
const CUPS=[["Кубок городов",[0,1,2]],["Кубок природы",[4,5,6]],["Гран-при",[0,1,2,4,5,6]]],CUPPTS=[10,6,4,3,2,1],CUPPRIZE=[10000,6000,3500];
const MAP_ORDER=[0,1,2,4,5,6,3];
const SKY_DAY="radial-gradient(circle at 70% 24%,#fffbe0 0 20px,rgba(255,244,190,.45) 22px,transparent 110px),linear-gradient(#2a9fe0 0%,#8fd8ee 38%,#d6f1f0 52%)";
const SKY_EVE="radial-gradient(circle at 20% 53%,#ffe2b0 0 18px,rgba(255,170,90,.5) 20px,transparent 120px),linear-gradient(#3b3a7a 0%,#c9638a 40%,#f6a96b 54%)";
const OVER={1:"linear-gradient(#6f7a86 0%,#b9c1c8 52%)",2:"linear-gradient(#4a4458 0%,#c49a88 52%)",3:"linear-gradient(#070a16 0%,#1c2238 52%)"};
function makeEnv(map,tod,wea){
 const eff=tod||(map===MAPS[0]?3:1),tags=[];let e={sun:map.sun,amb:map.amb,fog:map.fog,dens:map.dens,sky:map.sky,gripK:1};
 if(tod===1)e={...e,sun:0xfff2d8,amb:0x9aa4b8,fog:0xbcd0e6,dens:Math.min(map.dens,.002),sky:SKY_DAY};
 if(tod===2)e={...e,sun:0xffb070,amb:0x8a6a80,fog:mixc(map.fog,0xe0906a,.55),sky:SKY_EVE};
 if(tod===3)e={...e,sun:0x6a7fb8,amb:0x39406a,fog:0x0b0f24,dens:Math.max(map.dens,.0024),sky:MAPS[0].sky};
 if(tod)tags.push(TODS[tod]);
 const dark=eff===3;
 if(wea===1){e.sun=mixc(e.sun,0x6b7480,.5);e.amb=mixc(e.amb,0x6a7480,.35);e.fog=mixc(e.fog,dark?0x1a2030:0x7f8a96,.6);e.dens=e.dens*1.5+.0006;e.sky=OVER[eff];e.gripK=.82;tags.push("Дождь")}
 if(wea===2){e.fog=mixc(e.fog,dark?0x2a3040:0xc4ccd2,.75);e.dens=e.dens*2.4+.0008;e.sky=OVER[eff];tags.push("Туман")}
 e.rain=wea===1;e.label=tags.join(" · ");return e}
const rainM=(()=>{const m=new Mesh();m.box(0,0,0,.025,1.3,.025,rgb(0xcfe3f5));return m.done()})();
const dmgOf=ci=>save.dmg[ci]||0;
/* достижения */
const ACH=[
 ["Новичок","Проведите первый заезд",()=>qstat("races")>=1,300],["Победитель","Выиграйте заезд",()=>qstat("wins")>=1,500],
 ["Чемпион","Выиграйте 10 заездов",()=>qstat("wins")>=10,3000],["Призрак побеждён","Обгоните своего призрака в заезде на время",()=>qstat("ghostBeats")>=1,1500],
 ["Дуэлянт","Выиграйте 3 дуэли",()=>qstat("duelWins")>=3,2000],["Чемпион кубка","Выиграйте турнир",()=>qstat("cups")>=1,5000],
 ["Под дождём","Победите в дождь",()=>qstat("rainWins")>=1,1500],["В тумане","Победите в тумане",()=>qstat("fogWins")>=1,1500],
 ["Ночной гонщик","Победите ночью",()=>qstat("nightWins")>=1,1500],["Без царапин","Финишируйте без касаний 3 раза",()=>qstat("clean")>=3,2500],
 ["Автослесарь","Почините машину 3 раза",()=>qstat("repairs")>=3,1000],["Байкер","Победите на мотоцикле",()=>qstat("bikeWins")>=1,2500],
 ["Постоянство","Получайте награду дня 7 дней подряд",()=>(save.daily.best||0)>=7,4000],["Король заносов","Проведите в заносе 5 минут суммарно",()=>qstat("driftSec")>=300,2000],
 ["Богач","Заработайте 50 000 ₽",()=>qstat("earned")>=50000,2000],["Миллионер","Заработайте 500 000 ₽",()=>qstat("earned")>=500000,10000],
 ["Гараж мечты","Соберите все 14 машин",()=>save.owned.length>=14,5000]];
function checkAch(){const out=[];ACH.forEach((a,i)=>{if(!save.ach[i]&&a[2]()){save.ach[i]=1;earn(a[3]);out.push(a[0]+" +"+money(a[3]))}});if(out.length){persist();toast("Достижение: "+out.join(", "));sfx("ach")}return out}
/* награда дня */
const DAILY=[500,800,1200,1800,2500,3500,6000];
const dayStr=d=>{d=d||new Date();return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0")};
const dailyReady=()=>save.daily.last!==dayStr();
function dailyNext(){const y=new Date();y.setDate(y.getDate()-1);return save.daily.last===dayStr(y)?(save.daily.streak||0)+1:1}
function claimDaily(){if(!dailyReady())return;const n=dailyNext(),r=DAILY[(n-1)%7];save.daily={last:dayStr(),streak:n,best:Math.max(save.daily.best||0,n)};earn(r);persist();toast("Награда дня: +"+money(r));sfx("ach");checkAch();renderHub()}
function repairCar(ci){const d=Math.round(dmgOf(ci)),cost=d*15;if(!d)return;if(!pay(cost))return;save.dmg[ci]=0;save.stats.repairs=(save.stats.repairs||0)+1;persist();toast("Машина отремонтирована");sfx("repair");checkAch()}

const bestKey=(mi,laps)=>"best"+mi+(MAPS[mi].endless||laps===3?"":"_"+laps);
let cup=null,mode="menu",race=null,paused=false,time=0;
const keys={};

/* ---------- меню ---------- */
function choices(el,items,key,render){$(el).innerHTML="";items.forEach((it,i)=>{const b=document.createElement("button");b.type="button";render(b,it,i);b.setAttribute("aria-pressed",sel[key]===i);
 b.onclick=()=>{sel[key]=i;store.set("sel",sel);[...$(el).children].forEach((c,j)=>c.setAttribute("aria-pressed",j===i));showStats();if(key==="laps")mapChoices();if(key==="car")tuneUI()};$(el).appendChild(b)})}
const effMode=()=>MAPS[sel.map].endless&&sel.mode!==3?0:sel.mode;
function showStats(){const c=tuned(sel.car),t=c.t,own=save.owned.includes(sel.car);{const en=!!MAPS[sel.map].endless,m=sel.mode;$("modesec").hidden=en&&m!==3;$("mapsec").hidden=m===3;$("cupsec").hidden=m!==3;$("stakesec").hidden=effMode()!==2;$("rivals").hidden=effMode()===1||(en&&m!==3);$("lapsec").hidden=en&&m!==3}
 $("stats").innerHTML=`<h2>${c.name} · ${c.kind}${own?"":" · 🔒 "+money(PRICE[sel.car])}${dmgOf(sel.car)?" · урон "+Math.round(dmgOf(sel.car))+"%":""}</h2>`+[["Скорость",(c.top-40)/40],["Разгон",(c.acc-15)/15],["Управление",(c.turn-1)/1.1],["Сцепление",(c.grip-6)/6],["Нитро",(1+t.nit*.6+t.trb*.4)/3.2],["Тормоза",(1+t.brk)/4],["Бездорожье",Math.max(.3,c.off)]]
 .map(([n,v])=>`<div class="stat"><span>${n}</span><div class="bar"><i style="width:${clamp(v,0,1)*100|0}%"></i></div></div>`).join("");
 $("start").textContent=own?"Поехали":"Купить за "+money(PRICE[sel.car]);updWallet()}
function updWallet(){$("wallet").textContent="Кошелёк: "+money(save.money);const n=qready()+(dailyReady()?1:0);$("qbadge").hidden=!n;$("qbadge").textContent=n;
 for(const id of["cash","qcash"])$(id).textContent="· "+money(save.money)}
function outline(cv,T,color,width){const g=cv.getContext("2d"),W=cv.width,xs=T.S.map(p=>p.x),zs=T.S.map(p=>p.z);
 const x0=Math.min(...xs),x1=Math.max(...xs),z0=Math.min(...zs),z1=Math.max(...zs),k=(W-28)/Math.max(x1-x0,z1-z0);
 const P=(x,z)=>[W/2-(x-(x0+x1)/2)*k,W/2-(z-(z0+z1)/2)*k];
 g.clearRect(0,0,W,W);g.strokeStyle=color;g.lineWidth=width;g.lineJoin="round";g.beginPath();T.S.forEach((p,i)=>g[i?"lineTo":"moveTo"](...P(p.x,p.z)));g.closePath();g.stroke();return[g,P]}
function mapChoices(){const box=$("maps");box.innerHTML="";const cols=["#2ce6ff","#ffa14a","#cfe3ff","#ff8a6b","#3fe0d0","#ff9a3c","#ff5a1f"];
 MAP_ORDER.forEach(i=>{const m=MAPS[i],b=document.createElement("button");b.type="button";const cv=document.createElement("canvas");cv.width=cv.height=160;outline(cv,TRACKS[i],cols[i],9);
  const best=store.get(bestKey(i,sel.laps+1));const sm=document.createElement("small");sm.textContent=best?"Рекорд "+(m.endless?km(best):fmt(best)):m.note;b.append(cv,m.name,sm);
  b.setAttribute("aria-pressed",sel.map===i);b.onclick=()=>{sel.map=i;store.set("sel",sel);[...box.children].forEach(c=>c.setAttribute("aria-pressed",c===b));showStats()};box.appendChild(b)})}
function tuneUI(){const t=tuneOf(sel.car),own=save.owned.includes(sel.car),L=lookOf(sel.car).cur;
 $("tune").innerHTML=`<div class="tgrid">`+PARTS.map(p=>`<div class="tp"><span>${p.n}</span><b>${t[p.k]?"★".repeat(t[p.k]):"сток"}</b></div>`).join("")+`</div><button type="button" id="toShop" style="width:100%;margin-top:8px">Тюнинг и магазин</button>`;
 $("toShop").onclick=()=>openShop(own?1:0)}
function buildMenu(){
 choices("cars",CARS,"car",(b,c,i)=>{b.textContent=(save.owned.includes(i)?"":"🔒 ")+c.name});
 choices("colors",COLORS,"color",(b,c,i)=>{b.style.background=hex(c);b.setAttribute("aria-label","Цвет "+(i+1))});
 mapChoices();
 choices("laps",[1,2,3,4,5],"laps",(b,n)=>b.textContent=n);
 choices("levels",LEVELS,"level",(b,l)=>b.textContent=l[0]);tuneUI();
 choices("modes",MODES,"mode",(b,t)=>b.textContent=t);choices("cups",CUPS,"cup",(b,c)=>b.textContent=c[0]+" ("+c[1].length+")");
 choices("stakes",STAKES,"stake",(b,v)=>b.textContent=v?money(v):"Без ставки");choices("weathers",WEATHERS,"weather",(b,t)=>b.textContent=t);choices("tods",TODS,"tod",(b,t)=>b.textContent=t);
 showStats()}
/* ---------- магазин и задания ---------- */
const ITEMS=[["nitro","Нитро-баллон","Нитро расходуется вдвое медленнее в одном заезде",400],["sponsor","Контракт спонсора","+50% к призовым за один заезд",700],["launch","Стартовый рывок","Первые 5 секунд разгон сильнее на 40%",300]];
let shopTab=0;
const SHOPTABS=["Машины","Детали","Вид","Бонусы"];
function openShop(t){shopTab=t??shopTab;$("shop").hidden=false;renderShop()}
function pay(n){if(save.money<n){toast("Не хватает "+money(n-save.money));sfx("error");return false}save.money-=n;sfx("coin");return true}
function buyCar(i){if(save.owned.includes(i))return;if(!pay(PRICE[i]))return;save.owned.push(i);sel.car=i;checkAch();store.set("sel",sel);persist();toast("Куплено: "+CARS[i].name);buildMenu();renderShop()}
function carPick(box){const r=document.createElement("div");r.className="sw";r.style.cssText="gap:6px";save.owned.forEach(i=>{const b=document.createElement("button");b.type="button";b.style.cssText="width:auto;height:auto;border-radius:10px;padding:5px 9px;font-size:12px";b.textContent=CARS[i].name;b.setAttribute("aria-pressed",sel.car===i);b.onclick=()=>{sel.car=i;store.set("sel",sel);buildMenu();renderShop()};r.appendChild(b)});box.appendChild(r)}
function renderShop(){updWallet();const tb=$("stabs");tb.innerHTML="";SHOPTABS.forEach((n,i)=>{const b=document.createElement("button");b.type="button";b.textContent=n;b.setAttribute("aria-pressed",shopTab===i);b.onclick=()=>{shopTab=i;renderShop()};tb.appendChild(b)});
 const L=$("slist");L.innerHTML="";
 const row=(title,sub,btn,extra)=>{const d=document.createElement("div");d.className="item";d.innerHTML=`<span>${title}</span><small>${sub||""}</small>`;if(btn)d.appendChild(btn);if(extra)d.appendChild(extra);L.appendChild(d);return d};
 const button=(txt,fn,buy,dis)=>{const b=document.createElement("button");b.type="button";b.textContent=txt;if(buy)b.className="buy";b.disabled=!!dis;b.onclick=fn;return b};
 if(shopTab===0)CARS.forEach((c,i)=>{const own=save.owned.includes(i),tc=tuned(i);
  row(`<b>${c.name}</b> · ${c.kind}`,`${Math.round(tc.top*3.6)} км/ч · разгон ${c.acc} · управление ${c.turn}`,own?button(sel.car===i?"Выбрана":"Выбрать",()=>{sel.car=i;store.set("sel",sel);buildMenu();renderShop()},0,sel.car===i):button(money(PRICE[i]),()=>buyCar(i),1,save.money<PRICE[i]))});
 else if(shopTab===1){carPick(L);const t=tuneOf(sel.car);
  {const dm=Math.round(dmgOf(sel.car));row("Кузов "+(dm?`<span style="color:#e8322d">−${dm}%</span>`:'<span style="color:#6fe38b">как новый</span>'),dm?"Повреждения снижают скорость, разгон и управление":"Повреждений нет",button(dm?"Ремонт "+money(dm*15):"Исправен",()=>{repairCar(sel.car);showStats();renderShop()},1,!dm||save.money<dm*15))}
  PARTS.forEach(p=>{const l=t[p.k],full=l>=3,cost=full?0:partCost(p,l);
   const d=row(`${p.n} <span style="color:var(--accent)">${"★".repeat(l)+"☆".repeat(3-l)}</span>`,p.d,button(full?"Макс.":money(cost),()=>{if(!pay(cost))return;save.tunes[sel.car]=Object.assign(tuneOf(sel.car),{[p.k]:l+1});persist();toast(p.n+": уровень "+(l+1));tuneUI();showStats();renderShop()},1,full||save.money<cost));
   const bar=document.createElement("div");bar.className="bar";bar.innerHTML=`<i style="width:${l/3*100|0}%"></i>`;d.appendChild(bar)})}
 else if(shopTab===2){carPick(L);const c=CARS[sel.car],cur=lookOf(sel.car).cur;
  const cat=(key,title,vals,render,defv,extra)=>{const d=row(title,extra||"");const w=document.createElement("div");w.className="sw";
   [defv,...vals.map((_,i)=>i)].forEach((v,k)=>{if(k&&v===defv)return;const b=document.createElement("button");b.type="button";const l=lookOf(sel.car),own=v===defv||l.own[key+v];
    render(b,v);if(!own)b.classList.add("lock");b.setAttribute("aria-pressed",cur[key]===v);b.title=own?"":money(LOOKP[key]);b.onclick=()=>setLook(key,v,defv);w.appendChild(b)});d.appendChild(w)};
  const sw=(b,col)=>{b.style.background=hex(col)};
  cat("rim","Диски · "+money(LOOKP.rim),RIMS,(b,v)=>sw(b,RIMS[v]),0,"Нажмите на цвет, чтобы купить или выбрать");
  cat("neon","Неоновая подсветка · "+money(LOOKP.neon),NEONS,(b,v)=>{if(v<0){b.textContent="✕";b.style.fontSize="11px"}else sw(b,NEONS[v])},-1);
  if(!c.open){cat("stripe","Гоночные полосы · "+money(LOOKP.stripe),STRIPES,(b,v)=>{if(v<0){b.textContent="✕";b.style.fontSize="11px"}else sw(b,STRIPES[v])},-1);
   cat("spoil","Спойлер · "+money(LOOKP.spoil),SPOIL.slice(1),(b,v)=>{b.style.cssText="width:auto;height:auto;border-radius:10px;padding:4px 8px;font-size:11px";b.textContent=v<0?"Сток":SPOIL[v+1]},-1);
   cat("tint","Тонировка стёкол · "+money(LOOKP.tint),["Стандарт","Тонировка"],(b,v)=>{b.style.cssText="width:auto;height:auto;border-radius:10px;padding:4px 8px;font-size:11px";b.textContent=v?"Тонировка":"Стандарт"},0)}}
 else ITEMS.forEach(([k,n,d,c])=>row(`${n} <span style="color:var(--mute)">· есть ${save.items[k]||0}</span>`,d,button(money(c),()=>{if(!pay(c))return;save.items[k]=(save.items[k]||0)+1;persist();renderShop();toast("Куплено: "+n)},1,save.money<c)))}
function setLook(key,v,defv){const l=lookOf(sel.car);if(v!==defv&&!l.own[key+v]){if(!pay(LOOKP[key]))return;l.own[key+v]=1;save.stats.lookBuys=(save.stats.lookBuys||0)+1}l.cur[key]=v;persist();renderShop()}
let hubTab=0;const HUBTABS=["Задания","Достижения","Рекорды","Награда дня"];
function renderHub(){updWallet();const tb=$("qtabs");tb.innerHTML="";HUBTABS.forEach((n,i)=>{const b=document.createElement("button");b.type="button";b.textContent=n+((i===0&&qready())||(i===3&&dailyReady())?" ●":"");b.setAttribute("aria-pressed",hubTab===i);b.onclick=()=>{hubTab=i;renderHub()};tb.appendChild(b)});
 [renderQuests,renderAch,renderRecords,renderDaily][hubTab]()}
function hubRow(L,title,sub,right){const d=document.createElement("div");d.className="item";d.innerHTML=`<span>${title}</span><small>${sub||""}</small>`;if(right)d.appendChild(right);L.appendChild(d);return d}
function renderAch(){const L=$("qlist");L.innerHTML="";const n=ACH.filter((_,i)=>save.ach[i]).length;hubRow(L,`Открыто ${n} из ${ACH.length}`,"Награда выдаётся сразу при получении достижения");
 ACH.forEach((a,i)=>{const ok=save.ach[i],r=document.createElement("span");r.className=ok?"qdone":"";r.style.cssText="grid-row:1/3;grid-column:2;font-size:12px;color:"+(ok?"":"var(--mute)");r.textContent=ok?"✓ получено":"+"+money(a[3]);hubRow(L,a[0],a[1],r)})}
function renderRecords(){const L=$("qlist");L.innerHTML="";const S=save.stats,f=v=>v?v:0;
 hubRow(L,"Моя статистика",`Заездов: ${f(S.races)} · побед: ${f(S.wins)} · подиумов: ${f(S.podiums)} · проехано ${(S.km||0).toFixed(1)} км · макс. скорость ${Math.round(S.topSpeed||0)} км/ч · заработано ${money(S.earned||0)}`);
 MAP_ORDER.forEach(i=>{const m=MAPS[i];let sub;if(m.endless){const b=store.get("best"+i);sub=b?"Рекорд дистанции: "+km(b):"Ещё не ездили"}
  else{const t=[1,2,3,4,5].map(n=>[n,store.get(bestKey(i,n))]).filter(x=>x[1]).map(x=>`${x[0]} кр. ${fmt(x[1])}`),lp=store.get("lap"+i),g=store.get("ghost"+i);
   sub=(t.length?t.join(" · "):"Ещё не ездили")+(lp?` · лучший круг ${fmt(lp)}`:"")+(g?` · призрак: ${CARS[g.car].name}`:"")}
  hubRow(L,m.name,sub)});
 hubRow(L,"Последние заезды",save.hist.length?"":"Пока пусто");
 save.hist.slice(0,10).forEach(h=>hubRow(L,`${h.d} · ${MODES[h.em]||"Гонка"} · ${MAPS[h.mi].name}`,`${h.em===1?"":h.place+" место · "}${fmt(h.t)} · ${h.car}${h.w?" · "+h.w:""}`))}
function renderDaily(){const L=$("qlist");L.innerHTML="";const rdy=dailyReady(),n=rdy?dailyNext():save.daily.streak||0,idx=((Math.max(1,n)-1)%7)+1;
 hubRow(L,"Серия: "+(rdy?(n>1?n-1:0):n)+" дн.",rdy?"Заходите каждый день: награда растёт до 7-го дня, потом цикл повторяется. Пропуск дня сбрасывает серию.":"Сегодняшняя награда получена. Возвращайтесь завтра.");
 DAILY.forEach((r,k)=>{const day=k+1,got=!rdy?day<=idx:day<idx,cur=rdy&&day===idx;let right;
  if(cur){right=document.createElement("button");right.type="button";right.className="buy";right.textContent="Получить";right.onclick=claimDaily}
  else{right=document.createElement("span");right.style.cssText="grid-row:1/3;grid-column:2;font-size:12px";right.className=got?"qdone":"";right.textContent=got?"✓":"";}
  hubRow(L,`День ${day} <span style="color:var(--accent)">+${money(r)}</span>`,day===7?"Главный приз цикла":"",right)})}
function renderQuests(){updWallet();const L=$("qlist");L.innerHTML="";
 const order=QUESTS.map((_,i)=>i).sort((a,b)=>((qdone(b)&&!save.claimed[b])-(qdone(a)&&!save.claimed[a]))||((!!save.claimed[a])-(!!save.claimed[b]))||a-b);
 order.forEach(i=>{const[n,d,k,g,r]=QUESTS[i],v=Math.min(g,qstat(k)),done=qdone(i),cl=save.claimed[i];
  const e=document.createElement("div");e.className="item";e.innerHTML=`<span>${n} <span style="color:var(--accent)">+${money(r)}</span></span><small>${d} · ${k==="km"||k==="endBest"?v.toFixed(1):Math.floor(v)}/${g}</small><div class="bar"><i style="width:${v/g*100|0}%"></i></div>`;
  if(cl){const b=document.createElement("span");b.className="qdone";b.style.cssText="grid-row:1/3;grid-column:2";b.textContent="✓ получено";e.appendChild(b)}
  else if(done){const b=document.createElement("button");b.type="button";b.className="buy";b.textContent="Забрать";b.onclick=()=>{save.claimed[i]=1;earn(r);persist();toast("Награда: +"+money(r));sfx("coin");checkAch();renderHub()};e.appendChild(b)}
  L.appendChild(e)})}
function renderBonus(){const B=$("bonuses");B.innerHTML="";let any=false;ITEMS.forEach(([k,n,d])=>{if(!(save.items[k]>0))return;any=true;const b=document.createElement("button");b.type="button";b.textContent=`${n} ×${save.items[k]}`;b.title=d;b.setAttribute("aria-pressed",!!save.use[k]);b.onclick=()=>{save.use[k]=!save.use[k];persist();b.setAttribute("aria-pressed",!!save.use[k])};B.appendChild(b)});
 if(!any)B.innerHTML='<small style="color:var(--mute)">Нет бонусов. Их можно купить в магазине.</small>'}
const km=m=>(m/1000).toFixed(2).replace(".",",")+" км";
const fmt=t=>`${t/60|0}:${(t%60).toFixed(2).padStart(5,"0")}`;

/* ---------- звук ---------- */
let ac=null,osc,osc2,gain,efl,mg,mb,nb,muted=!!store.get("muted");const SN={};
function noiseLoop(dst,type,freq,q){const src=ac.createBufferSource();src.buffer=nb;src.loop=true;const f=ac.createBiquadFilter();f.type=type;f.frequency.value=freq;f.Q.value=q||1;const g=ac.createGain();g.gain.value=0;src.connect(f).connect(g).connect(dst);src.start();return g}
function audio(){if(ac){ac.resume();return}try{ac=new (window.AudioContext||window.webkitAudioContext)();
 mg=ac.createGain();mg.gain.value=muted?0:1;mg.connect(ac.destination);mb=ac.createGain();mb.gain.value=.55;mb.connect(mg);
 nb=ac.createBuffer(1,ac.sampleRate*2,ac.sampleRate);{const d=nb.getChannelData(0);for(let k=0;k<d.length;k++)d[k]=Math.random()*2-1}
 osc=ac.createOscillator();osc.type="sawtooth";osc2=ac.createOscillator();osc2.type="square";efl=ac.createBiquadFilter();efl.type="lowpass";efl.frequency.value=520;
 gain=ac.createGain();gain.gain.value=0;osc.connect(efl);osc2.connect(efl);efl.connect(gain).connect(mg);osc.start();osc2.start();
 SN.screech=noiseLoop(mg,"bandpass",1700,4);SN.wind=noiseLoop(mg,"lowpass",520);SN.rain=noiseLoop(mg,"highpass",2600);SN.nitro=noiseLoop(mg,"bandpass",1100,.7);
 MUS.next=ac.currentTime+.1;clearInterval(MUS.t);MUS.t=setInterval(musicTick,30)}catch(e){ac=null}}
/* короткие звуки */
function tone(f,d,type,v,t0,f2,bus){const o=ac.createOscillator(),g=ac.createGain(),t=ac.currentTime+(t0||0);o.type=type||"sine";o.frequency.setValueAtTime(f,t);if(f2)o.frequency.exponentialRampToValueAtTime(f2,t+d);
 g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g).connect(bus||mg);o.start(t);o.stop(t+d+.03)}
function burst(d,v,f,type,t0,bus){const src=ac.createBufferSource();src.buffer=nb;const fl=ac.createBiquadFilter();fl.type=type||"lowpass";fl.frequency.value=f;const g=ac.createGain(),t=ac.currentTime+(t0||0);
 g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+d);src.connect(fl).connect(g).connect(bus||mg);src.start(t,Math.random());src.stop(t+d+.03)}
function beep(freq,dur){if(!ac||muted)return;tone(freq,dur,"sine",.12)}
function sfx(n,a){if(!ac||muted)return;
 if(n==="click")tone(700,.05,"square",.04);
 else if(n==="coin"){tone(988,.08,"square",.07);tone(1319,.2,"square",.07,.07)}
 else if(n==="ach")[523,659,784,1047].forEach((f,k)=>tone(f,.25,"triangle",.1,k*.09));
 else if(n==="crash"){const k=clamp((a||20)/30,.3,1);burst(.28,.3*k,700);tone(80,.3,"sine",.35*k,0,38)}
 else if(n==="bump"){burst(.12,.14,900);tone(120,.1,"triangle",.12)}
 else if(n==="lap"){tone(660,.12,"square",.07);tone(880,.22,"square",.07,.11)}
 else if(n==="fin"){[523,659,784].forEach((f,k)=>tone(f,.3,"triangle",.12,k*.12));tone(1047,.9,"triangle",.14,.4);tone(784,.9,"triangle",.1,.4)}
 else if(n==="lose")tone(330,.5,"sawtooth",.07,0,170);
 else if(n==="error")tone(160,.18,"square",.07);
 else if(n==="repair")for(let k=0;k<4;k++){burst(.05,.15,2500,"bandpass",k*.1);tone(300+k*60,.06,"square",.04,k*.1)}
 else if(n==="thunder"){burst(1.8,.28,260);tone(55,1.4,"sine",.2,0,30)}}
/* шум двигателя и погоды */
function engine(v,on){if(!ac)return;const gear=(v%17)/17,f=48+v*1.5+gear*45,t=ac.currentTime;osc.frequency.setTargetAtTime(f,t,.05);osc2.frequency.setTargetAtTime(f/2,t,.05);efl.frequency.setTargetAtTime(380+v*11,t,.08);gain.gain.setTargetAtTime(on&&!muted?.05:0,t,.08)}
function raceAudio(R){if(!ac)return;const t=ac.currentTime,set=(g,v)=>g.gain.setTargetAtTime(v,t,.07);
 if(!R){for(const k in SN)set(SN[k],0);return}
 const pl=R.pl,sp=Math.abs(pl.v),skid=pl.drift>.25&&pl.slip>5||(keys.down&&sp>25);
 set(SN.screech,skid?clamp((pl.slip||sp*.3)/25,.25,1)*.06:0);set(SN.wind,clamp(sp/80,0,1)*.05);set(SN.rain,R.env.rain?.03:0);set(SN.nitro,keys.nitro&&pl.nitro>0&&sp>5?.08:0);
 if(R.env.rain&&Math.random()<.0008)sfx("thunder")}
/* музыка: простая генеративная петля (меню спокойнее, гонка быстрее) */
const MUS={on:!store.get("nomusic"),next:0,step:0,t:0};
const CH=[[220,261.6,329.6],[174.6,220,261.6],[261.6,329.6,392],[196,246.9,293.7]],RT=[110,87.3,130.8,98];
function musicTick(){if(!ac)return;const now=ac.currentTime;if(muted||!MUS.on||document.hidden||(mode==="race"&&paused)){MUS.next=now+.1;return}
 const race=mode==="race",spb=60/(race?132:92)/4;
 while(MUS.next<now+.15){const i=MUS.step++,bar=(i>>4)&3,st=i&15,t0=MUS.next-now,ch=CH[bar];
  if(st%(race?2:4)===0)tone(RT[bar],spb*(race?1.8:3.6),race?"sawtooth":"triangle",race?.07:.09,t0,0,mb);
  if(race){if(st%4===0)tone(130,.13,"sine",.2,t0,45,mb);if(st%2===1)burst(.03,.05,7000,"highpass",t0,mb);if(st===4||st===12)burst(.1,.08,1800,"bandpass",t0,mb);tone(ch[(st>>1)%3]*(st%8>=4?2:1),.11,"square",.03,t0,0,mb)}
  else{if(st===0)ch.forEach(f=>tone(f,spb*14,"sine",.05,t0,0,mb));if(st%4===2)tone(ch[(st>>2)%3]*2,.4,"triangle",.04,t0,0,mb)}
  MUS.next+=spb}}
const sndLabel=()=>{$("snd").textContent=$("msnd").textContent="Звук: "+(muted?"выкл":"вкл");$("mmus").textContent="Музыка: "+(MUS.on?"вкл":"выкл")};

/* ---------- гонка ---------- */
function startRace(){
 audio();const em=effMode();
 if(em===2&&STAKES[sel.stake]>save.money){toast("Не хватает денег на ставку");return false}
 if(em===3){if(!cup)cup={def:CUPS[sel.cup],i:0,pts:{},wins:0}}else cup=null;
 const mi=em===3?cup.def[1][cup.i]:sel.map;
 buildWorld(mi);const T=TRACKS[mi],map=MAPS[mi],skill=LEVELS[sel.level][1];seed=Date.now()%2147483646+1;
 const wea=sel.weather===3?[0,0,1,2][Math.random()*4|0]:sel.weather,env=makeEnv(map,sel.tod,wea),stake=em===2&&!cup?STAKES[sel.stake]:0;
 if(stake){save.money-=stake;persist()}
 const me=tuned(sel.car),items={};for(const[k]of ITEMS)if(save.use[k]&&save.items[k]>0){items[k]=1;save.items[k]--;if(!save.items[k])save.use[k]=false}persist();
 const pool=CARS.map((_,i)=>i).filter(i=>i!==sel.car).sort(()=>rnd()-.5);
 const cols=COLORS.filter((_,i)=>i!==sel.color).sort(()=>rnd()-.5);
 const names=["Артём","Вика","Тимур","Лера","Максим"];
 const slot=i=>({s:-8-i*7,o:i%2?4:-4});
 const nAI=map.endless||em===1?0:em===2?1:5,ai=names.slice(0,nAI).map((name,i)=>{const car=pool[i],c=CARS[car],g=slot(i);
  /* скорость соперников подтянута к машине игрока, чтобы гонка была честной для любого выбора */
  const ref=CARS[sel.car].top*(1+.35*(me.top/CARS[sel.car].top-1)),top=(c.top*.35+ref*.65)*skill*(1.01-i*.012),lat=(48+c.turn*14)*skill*(map.grip*env.gripK*.5+.5);
  const prof=T.S.map(p=>Math.min(top,Math.sqrt(lat/(p.k+1e-4))));
  for(let r=0;r<2;r++)for(let j=T.N-1;j>=0;j--)prof[j]=Math.min(prof[j],Math.sqrt(prof[(j+1)%T.N]**2+2*26*T.ds));
  return{name,car,color:cols[i],s:g.s,o:g.o,home:g.o,v:0,prof,acc:(CARS[sel.car].acc*(1+.35*(me.acc/CARS[sel.car].acc-1)))*skill*(1-i*.02),spin:0,x:0,z:0,h:0,steer:0,done:null}});
 const g=map.endless?{s:0,o:0}:slot(nAI),idx=((Math.round(g.s/T.ds)%T.N)+T.N)%T.N,p=T.S[idx];
 const pl={name:"Вы",look:{...lookOf(sel.car).cur},car:sel.car,color:COLORS[sel.color],x:p.x+p.nx*g.o,z:p.z+p.nz*g.o,h:p.h,vx:0,vz:0,v:0,idx,s:g.s,spin:0,steer:0,nitro:1,drift:0,slip:0,hold:0,done:null,lapStart:0,lap:1,bestLap:null};
 if(map.endless)Object.assign(pl,{x:0,z:0,h:0,idx:0});
 smoke.length=0;
 race={me,items,level:sel.level,hits:0,rank:nAI+1,ds:0,dg:0,q:{driftSec:0,nitroSec:0,m:0,passes:0,topSpeed:0},laps:sel.laps+1,best:store.get("best"+mi)||0,saveT:0,T,map,mi,env,wea,em,tod:sel.tod,cup,stake,dmg:dmgOf(sel.car),dmg0:dmgOf(sel.car),ghost:em===1?store.get("ghost"+mi):null,gs:[],gt:0,gbeat:false,pl,ai,t:-3.4,count:4,camH:pl.h,shown:false,wrong:0,msg:"",msgT:0};
 ai.forEach(a=>placeAI(a));
 mode="race";paused=false;for(const k in keys)keys[k]=false;
 $("menu").hidden=true;$("finish").hidden=true;$("pause").hidden=true;$("hud").hidden=false;$("mini").hidden=!!map.endless;$("pdist").textContent="";sndLabel();
 if(document.activeElement)document.activeElement.blur();return true}
function placeAI(a){const{T}=race,u=((a.s/T.ds)%T.N+T.N)%T.N,i=u|0,f=u-i,p=T.S[i],q=T.S[(i+1)%T.N];
 const nh=p.h+Math.atan2(Math.sin(q.h-p.h),Math.cos(q.h-p.h))*f;
 a.steer=clamp(Math.atan2(Math.sin(T.S[(i+8)%T.N].h-nh),Math.cos(T.S[(i+8)%T.N].h-nh))*2,-1,1);
 a.x=p.x+(q.x-p.x)*f+p.nx*a.o;a.z=p.z+(q.z-p.z)*f+p.nz*a.o;a.h=nh}
function step(dt){
 const R=race,{T,pl,ai,map}=R,c=R.me;
 R.t+=dt;R.msgT-=dt;
 const count=Math.ceil(-R.t);if(R.t<0&&count<=3&&count<R.count){R.count=count;beep(440,.2)}
 if(R.t>=0&&R.count>0){R.count=0;beep(880,.5);R.msg="Старт!";R.msgT=.9}
 const go=R.t>=0,auto=matchMedia("(pointer:coarse)").matches;
 const gas=go&&!pl.done&&(keys.up||(auto&&!keys.down)),brake=go&&(keys.down||pl.done);
 const want=(keys.left?1:0)-(keys.right?1:0);pl.steer+=clamp(want-pl.steer,-dt*5,dt*5);
 const fx=Math.sin(pl.h),fz=Math.cos(pl.h);
 const speed=pl.vx*fx+pl.vz*fz;
 /* занос: тормоз + поворот, либо долгий крутой поворот на скорости; сцепление возвращается плавно после отпускания */
 const braking=brake&&!pl.done&&Math.abs(pl.steer)>.25&&speed>(pl.drift>.2?9:15);
 pl.hold=go&&!pl.done&&Math.abs(pl.steer)>.9&&speed>28?pl.hold+dt:0;
 const hard=pl.hold>.4||(pl.drift>.3&&Math.abs(pl.steer)>.6&&speed>20);
 const target=braking?1:hard?.75:0;
 pl.drift+=clamp(target-pl.drift,-dt*2.2,dt*(braking?6:3));
 if(go){pl.h+=(1+.2*pl.drift)*pl.steer*c.turn*(1-.0018*R.dmg)*clamp(Math.abs(speed)/14,0,1)*(1-.3*clamp(speed/c.top,0,1))*(speed<-.5?-1:1)*dt}
 const hx=Math.sin(pl.h),hz=Math.cos(pl.h);
 let vf=pl.vx*hx+pl.vz*hz,lx=pl.vx-hx*vf,lz=pl.vz-hz*vf;
 const edge=()=>map.endless?{x:0,z:pl.z,h:0,nx:1,nz:0}:T.S[pl.idx],z0=pl.z;
 const near=()=>{if(map.endless)return 0;let best=1e9,bi=pl.idx;for(let k=-12;k<=12;k++){const i=(pl.idx+k+T.N)%T.N,p=T.S[i],d=(p.x-pl.x)**2+(p.z-pl.z)**2;if(d<best){best=d;bi=i}}return bi};
 let p=edge(),lat=(pl.x-p.x)*p.nx+(pl.z-p.z)*p.nz;
 const off=Math.abs(lat)>HALF+1;
 const boost=gas&&keys.nitro&&pl.nitro>0;
 const top=c.top*(boost?c.boostTop:1)*(off?.5+.45*c.off:1)*(1-.0025*R.dmg);
 if(boost)pl.nitro=Math.max(0,pl.nitro-dt*c.nitDrain*(R.items.nitro?.5:1));else if(go)pl.nitro=Math.min(1,pl.nitro+dt*c.nitRegen);
 if(gas&&vf<top)vf+=c.acc*(1-.002*R.dmg)*(boost?c.boostAcc:1)*(R.items.launch&&R.t<5?1.4:1)*(1-.65*clamp(vf/top,0,1))*dt;
 if(brake)vf=vf>0?Math.max(0,vf-(braking?c.brkDrift:c.brake)*dt):(pl.done?0:Math.max(-12,vf-12*dt));
 if(!gas&&!brake)vf-=Math.sign(vf)*Math.min(Math.abs(vf),7*dt);
 if(vf>top)vf-=Math.min(vf-top,28*dt);
 const sp0=Math.hypot(vf,lx,lz),damp=Math.exp(-c.grip*map.grip*R.env.gripK*(1-.83*pl.drift)*dt);lx*=damp;lz*=damp;
 let slip=Math.hypot(lx,lz);
 /* в заносе сохраняем большую часть инерции */
 if(pl.drift>.05&&vf>0)vf+=Math.max(0,sp0-Math.hypot(vf,slip))*.75*pl.drift;
 /* угол заноса ограничен, чтобы машину не разворачивало */
 if(pl.drift>.05&&vf>0&&slip>vf*.8){const sp=Math.hypot(vf,slip),k=sp*.625/slip;vf=sp*.781;lx*=k;lz*=k;slip=sp*.625}
 pl.slip=slip;
 pl.vx=hx*vf+lx;pl.vz=hz*vf+lz;
 if(go){pl.x+=pl.vx*dt;pl.z+=pl.vz*dt}
 const old=pl.idx;pl.idx=near();let d=pl.idx-old;if(d>T.N/2)d-=T.N;if(d<-T.N/2)d+=T.N;pl.s+=d*T.ds;
 p=edge();lat=(pl.x-p.x)*p.nx+(pl.z-p.z)*p.nz;
 const lim=WALL-1.3;
 if(Math.abs(lat)>lim){const s=Math.sign(lat),push=Math.abs(lat)-lim;pl.x-=p.nx*s*push;pl.z-=p.nz*s*push;
  const vn=(pl.vx*p.nx+pl.vz*p.nz)*s;if(vn>0){pl.vx-=p.nx*s*vn*1.3;pl.vz-=p.nz*s*vn*1.3;const k=1-clamp(vn/80,.01,.4)*c.wallK;pl.vx*=k;pl.vz*=k;if(vn>8){sfx("crash",vn);R.hits++;R.dmg=Math.min(100,R.dmg+vn*.22*c.wallK)}}
  /* вдоль стены нос сам выравнивается по трассе */
  const along=Math.cos(pl.h-p.h)>=0?p.h:p.h+Math.PI;pl.h+=Math.atan2(Math.sin(along-pl.h),Math.cos(along-pl.h))*Math.min(1,dt*3)}
 pl.v=pl.vx*hx+pl.vz*hz;pl.spin+=pl.v*dt;
 for(const q of smoke)q.t+=dt;while(smoke.length&&smoke[0].t>.7)smoke.shift();
 if(pl.drift>.3&&pl.slip>6)for(const side of[-1,1]){const az=c.axle[1],o=side*c.w*.5;
  smoke.push({x:pl.x+hx*az-hz*o+(Math.random()-.5)*.6,z:pl.z+hz*az+hx*o+(Math.random()-.5)*.6,t:Math.random()*.1})}
 if(R.dmg>45&&Math.random()<(R.dmg-40)/150)smoke.push({x:pl.x+hx*c.axle[0]*.9+(Math.random()-.5)*.5,z:pl.z+hz*c.axle[0]*.9+(Math.random()-.5)*.5,t:Math.random()*.1});
 if(smoke.length>90)smoke.splice(0,smoke.length-90);
 if(map.endless){pl.s+=pl.z-z0;const w=((pl.z%SEG)+SEG)%SEG;for(const q of smoke)q.z+=w-pl.z;pl.z=w;R.saveT+=dt;if(R.saveT>3){R.saveT=0;saveDist()}}
 if(go&&!pl.done&&R.em===1){R.gt+=dt;if(R.gt>=.1){R.gt-=.1;R.gs.push(+pl.x.toFixed(1),+pl.z.toFixed(1),+pl.h.toFixed(2))}}
 const Q=R.q,drifting=pl.drift>.3&&pl.slip>6;
 if(go&&!pl.done){if(drifting)Q.driftSec+=dt;if(boost&&pl.v>5)Q.nitroSec+=dt;Q.m+=Math.max(0,pl.v)*dt;Q.topSpeed=Math.max(Q.topSpeed,pl.v*3.6)}
 if(drifting){R.ds+=dt;R.dg=.5}else{R.dg-=dt;if(R.dg<=0)R.ds=0}
 for(const a of ai){
  const i=((Math.round(a.s/T.ds)%T.N)+T.N)%T.N;
  let target=a.prof[i];const gap=a.s-pl.s;if(gap>60)target*=.95;else if(gap<-90)target*=1.04;
  if(a.done)target=25;
  if(go){a.v+=clamp(target-a.v,-40*dt,a.acc*(1-.6*clamp(a.v/(target+1),0,1))*dt);a.s+=a.v*dt;a.spin+=a.v*dt}
  a.o+=(a.home*.8-a.o)*dt*.4;
  for(const b of ai)if(b!==a&&Math.abs(a.s-b.s)<5.5&&Math.abs(a.o-b.o)<2.8)a.o+=(a.o>=b.o?1:-1)*dt*5;
  a.o=clamp(a.o,-HALF+1.5,HALF-1.5);placeAI(a);
  const dx=pl.x-a.x,dz=pl.z-a.z,dist=Math.hypot(dx,dz);
  if(dist<3.4&&dist>.01){const nx=dx/dist,nz=dz/dist,push=3.4-dist;pl.x+=nx*push*.7;pl.z+=nz*push*.7;
   a.o=clamp(a.o-(nx*T.S[i].nx+nz*T.S[i].nz)*push*.5,-HALF+1.5,HALF-1.5);
   const rel=(pl.vx-Math.sin(a.h)*a.v)*nx+(pl.vz-Math.cos(a.h)*a.v)*nz;
   if(rel<0){pl.vx-=nx*rel*.8;pl.vz-=nz*rel*.8;a.v*=nx*Math.sin(a.h)+nz*Math.cos(a.h)<0?.97:1;if(rel<-6){sfx("bump");R.hits++;R.dmg=Math.min(100,R.dmg-rel*.12)}}}
  if(!a.done&&a.s>=T.len*R.laps)a.done=R.t;
 }
 const lap=map.endless?1:Math.floor(pl.s/T.len)+1;
 if(lap>pl.lap&&!pl.done){const lt=R.t-pl.lapStart;pl.lapStart=R.t;pl.lap=lap;pl.bestLap=pl.bestLap?Math.min(pl.bestLap,lt):lt;
  if(R.em===1){const G=store.get("ghost"+R.mi);if(R.ghost&&lt<R.ghost.t)R.gbeat=true;if(!G||lt<G.t)store.set("ghost"+R.mi,{t:lt,car:pl.car,color:pl.color,s:R.gs.slice()});R.gs=[];R.gt=0}
  {const L=store.get("lap"+R.mi);if(!L||lt<L)store.set("lap"+R.mi,lt)}
  if(lap<=R.laps){R.msg=lap===R.laps?"Последний круг":"Круг "+lap;R.msgT=1.6;sfx("lap")}}
 if(!map.endless&&!pl.done&&pl.s>=T.len*R.laps){pl.done=R.t;R.msg="Финиш!";R.msgT=2;sfx("fin")}
 R.wrong=go&&!pl.done&&Math.cos(pl.h-p.h)<-.3&&pl.v>4?R.wrong+dt:0;
 if(pl.done&&!R.shown&&R.t-pl.done>1.6)finish()}
function saveDist(){const R=race;if(R&&R.map.endless&&R.pl.s>R.best){R.best=R.pl.s;store.set("best"+R.mi,Math.round(R.best))}}
const ranking=()=>[race.pl,...race.ai].sort((a,b)=>a.done&&b.done?a.done-b.done:a.done?-1:b.done?1:b.s-a.s);
function flush(R){if(R.flushed)return[];R.flushed=true;const before=QUESTS.map((_,i)=>qdone(i)),S=save.stats,Q=R.q,add=(k,v)=>S[k]=(S[k]||0)+v;
 add("driftSec",Q.driftSec);add("nitroSec",Q.nitroSec);add("km",Q.m/1000);add("passes",Q.passes);S.topSpeed=Math.max(S.topSpeed||0,Q.topSpeed);
 if(R.map.endless)S.endBest=Math.max(S.endBest||0,R.pl.s/1000);
 if(R.extra)R.extra(S,add);save.dmg[R.pl.car]=Math.round(R.dmg);persist();
 return QUESTS.filter((_,i)=>!before[i]&&qdone(i)).map(q=>q[0])}
function finish(){const R=race,pl=R.pl,em=R.em;R.shown=true;
 const total=R.T.len*R.laps;
 const rows=[pl,...R.ai].map(c=>({c,t:c.done||R.t+(total-c.s)/Math.max(30,c.v)})).sort((a,b)=>a.t-b.t);
 const place=rows.findIndex(r=>r.c===pl)+1,key=bestKey(R.mi,R.laps),best=store.get(key),rec=!best||pl.done<best;
 if(rec)store.set(key,pl.done);
 const clean=R.hits===0,beat=rec&&best,ranked=em!==1,won=ranked&&place===1,night=R.tod===3||(R.tod===0&&R.mi===0),bike=!!CARS[pl.car].bike;
 R.extra=(S,add)=>{add("races",1);if(ranked&&place<=3)add("podiums",1);if(won){add("wins",1);add("win_"+R.mi,1);if(R.env.rain)add("rainWins",1);if(R.wea===2)add("fogWins",1);if(night)add("nightWins",1);if(bike)add("bikeWins",1);if(em===2)add("duelWins",1)}
  if(clean)add("clean",1);if(beat)add("records",1);if(R.gbeat)add("ghostBeats",1)};
 const mult=MAPMULT[R.mi]*(.6+.2*R.laps)*LVLMULT[R.level],r50=v=>Math.round(v/50)*50,parts=[];let prize=0;
 if(em===0||em===3){prize=r50((PRIZE[place]||CONSOL)*mult*(em===3?.7:1));parts.push(`${place} место: ${money(prize)}`)}
 else if(em===2){if(R.stake){if(won){prize=R.stake*2;parts.push(`ставка ${money(R.stake)} ×2`)}else parts.push(`ставка ${money(R.stake)} проиграна`)}else{prize=won?r50(600*mult):100;parts.push(won?"победа в дуэли":"поражение в дуэли")}}
 else{prize=beat||!best?r50(400*mult):100;parts.push(rec?"новый рекорд круга":"заезд на время")}
 if(R.items.sponsor){prize=Math.round(prize*1.5);parts.push("спонсор ×1,5")}
 if(beat&&em!==1){prize+=500;parts.push("рекорд +500")}if(clean){prize+=300;parts.push("без касаний +300")}if(R.gbeat){prize+=500;parts.push("обогнали призрака +500")}
 /* турнир: очки и итог кубка */
 let cupHtml="",final=false;
 if(em===3&&cup){rows.forEach((r,i)=>cup.pts[r.c.name]=(cup.pts[r.c.name]||0)+CUPPTS[i]);cup.i++;final=cup.i>=cup.def[1].length;
  const st=Object.entries(cup.pts).sort((a,b)=>b[1]-a[1]);cupHtml=`<small style="color:var(--mute)">${cup.def[0]}, очки: ${st.map(e=>e[0]+" "+e[1]).join(", ")}</small>`;
  if(final){const rk=st.findIndex(e=>e[0]==="Вы")+1;if(rk===1)save.stats.cups=(save.stats.cups||0)+1;const b=CUPPRIZE[rk-1]||0;if(b){prize+=b;parts.push(`кубок: ${rk} место +${money(b)}`)}cupHtml+=`<div class="qdone">Турнир завершён: ${rk} место</div>`}}
 earn(prize);if(ranked&&place>3)sfx("lose");const done=flush(R),ach=checkAch();
 save.hist.unshift({d:dayStr(),mi:R.mi,em,place,t:pl.done,car:CARS[pl.car].name,w:R.env.label||""});save.hist.length=Math.min(save.hist.length,30);
 $("ftitle").textContent=em===1?"Заезд завершён":["","🥇 Победа!","🥈 Второе место","🥉 Третье место"][place]||`Ваше место: ${place} из ${rows.length}`;
 $("fbest").textContent=(rec?"Новый рекорд трассы: "+fmt(pl.done):"Рекорд трассы: "+fmt(best))+(pl.bestLap?`. Лучший круг: ${fmt(pl.bestLap)}`:"")+(R.gbeat?". Призрак побеждён!":"");
 $("fprize").innerHTML=`<span class="prize">${prize?"+"+money(prize):"Без награды"}</span><br><small style="color:var(--mute)">${parts.join(" · ")}</small>`+cupHtml
  +(R.dmg>=15?`<div><small style="color:var(--mute)">Повреждения: ${Math.round(R.dmg)}%. Ремонт: «Магазин → Детали»</small></div>`:"")
  +(done.length?`<div class="qdone">Задание выполнено: ${done.join(", ")}</div>`:"")+(ach.length?`<div class="qdone">Достижение: ${ach.join(", ")}</div>`:"")+(qready()?`<small style="color:var(--mute)">Награды ждут в разделе «Задания»</small>`:"");
 persist();
 $("again").hidden=em===3&&final;$("again").textContent=em===3&&!final?"Следующий этап: "+MAPS[cup.def[1][cup.i]].name:"Ещё раз";
 $("ftable").innerHTML=rows.map((r,i)=>`<tr class="${r.c===pl?"me":""}"><td>${i+1}</td><td>${r.c.name}</td><td>${CARS[r.c.car].name}</td><td>${fmt(r.t)}</td></tr>`).join("");
 $("finish").hidden=false}
function toMenu(){cup=null;if(race){const R=race;if(R.map.endless&&!R.paid&&R.pl.s>0){R.paid=1;const e=Math.floor(R.pl.s*.4/50)*50;earn(e);if(e)toast("Заработано на шоссе: "+money(e))}
 const d=flush(R);if(d.length)toast("Задание выполнено: "+d.join(", "));persist()}
 saveDist();mode="menu";race=null;paused=false;engine(0,false);$("hud").hidden=true;$("finish").hidden=true;$("pause").hidden=true;$("menu").hidden=false;buildMenu()}
function setPause(v){if(mode!=="race"||race.shown)return;paused=v;$("pause").hidden=!v;if(v&&race.map.endless){saveDist();$("pdist").textContent=`Пройдено ${km(race.pl.s)}. Рекорд ${km(race.best)}. За выход: ${money(Math.floor(Math.max(0,race.pl.s)*.4/50)*50)}`}if(v)engine(0,false);for(const k in keys)keys[k]=false}

/* ---------- ввод ---------- */
const MAP_KEYS={ArrowUp:"up",KeyW:"up",ArrowDown:"down",KeyS:"down",ArrowLeft:"left",KeyA:"left",ArrowRight:"right",KeyD:"right",Space:"nitro",ShiftLeft:"nitro"};
addEventListener("keydown",e=>{if(mode!=="race")return;if(e.code==="Escape"){setPause(!paused);return}const k=MAP_KEYS[e.code];if(k&&!paused&&!race.shown){keys[k]=true;e.preventDefault()}});
addEventListener("keyup",e=>{const k=MAP_KEYS[e.code];if(k)keys[k]=false});
addEventListener("blur",()=>{for(const k in keys)keys[k]=false});
document.addEventListener("visibilitychange",()=>{if(document.hidden)setPause(true)});
document.querySelectorAll("#touch button").forEach(b=>{const set=v=>{keys[b.dataset.k]=v;b.classList.toggle("on",v)};
 b.addEventListener("pointerdown",e=>{e.preventDefault();b.setPointerCapture(e.pointerId);set(true)});
 for(const ev of["pointerup","pointercancel","lostpointercapture"])b.addEventListener(ev,()=>set(false));
 b.addEventListener("contextmenu",e=>e.preventDefault())});
if(!matchMedia("(pointer:coarse)").matches)$("touch").hidden=true;else document.querySelector(".hint").textContent="На телефоне газ автоматический. Поворот — кнопки слева, тормоз и нитро — справа. Занос: поворот на скорости или тормоз";
const goLand=()=>{if(matchMedia("(pointer:coarse)").matches){try{Promise.resolve(document.documentElement.requestFullscreen?.()).then(()=>screen.orientation?.lock?.("landscape")).catch(()=>{})}catch(e){}}};
$("start").onclick=()=>{if(!save.owned.includes(sel.car)){buyCar(sel.car);return}goLand();mapChoices();showStats();renderBonus();$("setup").hidden=false};$("openShop").onclick=()=>openShop(0);$("cheat").onclick=()=>{save.money+=1000000;persist();renderShop();toast("+1 000 000 ₽")};$("sclose").onclick=()=>{$("shop").hidden=true;buildMenu()};$("openQuests").onclick=()=>{$("quests").hidden=false;renderHub()};$("qclose").onclick=()=>{$("quests").hidden=true;updWallet()};$("go2").onclick=()=>{$("setup").hidden=true;if(startRace()===false)$("setup").hidden=false};$("back2").onclick=()=>{$("setup").hidden=true};$("again").onclick=startRace;$("back").onclick=toMenu;$("quit").onclick=toMenu;
$("resume").onclick=()=>setPause(false);$("pbtn").onclick=()=>setPause(!paused);
const toggleSnd=()=>{muted=!muted;store.set("muted",muted);if(mg)mg.gain.setTargetAtTime(muted?0:1,ac.currentTime,.03);sndLabel();document.activeElement&&document.activeElement.blur()};
$("snd").onclick=toggleSnd;$("msnd").onclick=toggleSnd;$("mmus").onclick=()=>{MUS.on=!MUS.on;store.set("nomusic",!MUS.on);audio();sndLabel()};
addEventListener("pointerdown",()=>audio(),{once:true});addEventListener("keydown",()=>audio(),{once:true});
document.addEventListener("click",e=>{if(e.target.closest&&e.target.closest("button"))sfx("click")});sndLabel();

/* ---------- кадр ---------- */
function frame(vp,eye,map){gl.uniformMatrix4fv(loc.vp,false,vp);gl.uniform3fv(loc.eye,eye);gl.uniform3fv(loc.sun,rgb(map.sun));gl.uniform3fv(loc.amb,rgb(map.amb));gl.uniform3fv(loc.fog,rgb(map.fog));gl.uniform1f(loc.dens,map.dens)}
let last=0,shownSky="";
function loop(now){
 requestAnimationFrame(loop);
 const dt=Math.min(.05,(now-last)/1000||0);last=now;time+=dt;
 const dpr=Math.min(2,devicePixelRatio||1),cw=canvas.clientWidth,ch=canvas.clientHeight;
 if(canvas.width!==Math.round(cw*dpr)||canvas.height!==Math.round(ch*dpr)){canvas.width=Math.round(cw*dpr);canvas.height=Math.round(ch*dpr);gl.viewport(0,0,canvas.width,canvas.height)}
 const asp=cw/ch||1;
 const sky=mode==="race"?race.env.sky:"radial-gradient(circle at 35% 40%,#2b3350,#10131c 70%)";
 if(sky!==shownSky){canvas.style.background=sky;shownSky=sky}
 gl.clearColor(0,0,0,0);gl.clear(gl.COLOR_BUFFER_BIT|gl.DEPTH_BUFFER_BIT);
 if(mode==="menu"){
  raceAudio(null);
  const narrow=cw<=760&&ch>cw,mw=$("menu").offsetWidth,ox=narrow?0:-mw/cw,oy=narrow?.64:0;
  const vis=narrow?asp:(cw-mw)/ch,dist=Math.max(11,narrow?18/Math.max(.7,asp*1.3):13/Math.min(1.2,vis));
  const eye=[0,dist*.34,dist];
  const vp=mul(persp(.75,asp,.5,200,ox,oy),look(eye,[0,.9,0]));
  frame(vp,eye,{sun:0xd8d8e8,amb:0x808498,fog:0x171b28,dens:.012});
  draw(podium,IDENT);drawCar(sel.car,COLORS[sel.color],0,0,time*.6+.7,0,0,lookOf(sel.car).cur);
  return}
 const R=race,pl=R.pl;
 if(!paused){step(dt/2);step(dt/2)}
 const boost=keys.nitro&&pl.nitro>0&&pl.v>5;
 const va=Math.hypot(pl.vx,pl.vz)>5&&pl.v>0?Math.atan2(pl.vx,pl.vz):pl.h,aim=pl.h+Math.atan2(Math.sin(va-pl.h),Math.cos(va-pl.h))*.75*pl.drift;
 R.camH+=Math.atan2(Math.sin(aim-R.camH),Math.cos(aim-R.camH))*Math.min(1,dt*5);
 const fx=Math.sin(R.camH),fz=Math.cos(R.camH),c=CARS[pl.car],back=c.r>.7?14:11.5;
 const eye=[pl.x-fx*back,c.r>.7?6.5:4.8,pl.z-fz*back];
 const fov=(asp<1?1.25:1)+(boost?.14:0)+clamp(pl.v/400,0,.18);
 const vp=mul(persp(fov,asp,.8,1400,0,0),look(eye,[pl.x+fx*8,1.4,pl.z+fz*8]));
  frame(vp,eye,R.env);
 if(R.map.endless){for(let k=-1;k<=2;k++)draw(worlds[R.mi],trans(0,0,k*SEG));draw(horizon,trans(0,0,pl.z))}
 else draw(worlds[R.mi],IDENT);
 if(R.ghost&&R.t>=0&&!pl.done){const G=R.ghost,gt=(R.t-pl.lapStart)*10,gi=Math.floor(gt),f=gt-gi,n=G.s.length/3;
  if(gi+1<n){const a=gi*3,b=a+3,gh=G.s[a+2]+Math.atan2(Math.sin(G.s[b+2]-G.s[a+2]),Math.cos(G.s[b+2]-G.s[a+2]))*f;drawCar(G.car,0x9fe8ff,G.s[a]+(G.s[b]-G.s[a])*f,G.s[a+1]+(G.s[b+1]-G.s[a+1])*f,gh,0,gt*4)}}
 drawCar(pl.car,pl.color,pl.x,pl.z,pl.h,pl.steer,pl.spin,pl.look);
 for(const a of R.ai)drawCar(a.car,a.color,a.x,a.z,a.h,a.steer,a.spin);
 for(const q of smoke)draw(puff,scaled(q.x,.3+q.t*1.6,q.z,(.25+q.t*.9)*(q.t>.5?(0.75-q.t)*4:1)));
 if(R.env.rain)for(let k=0;k<RAINN;k++){const rx=pl.x+(k*37.3)%40-20+fx*12,rz=pl.z+(k*57.1)%46-14+fz*12,ry=18-((time*24+k*3.7)%18);draw(rainM,trans(rx,ry,rz))}
 if(R.mi===2)for(let k=0;k<SNOWN;k++){const u=(k*53.7)%50-25,w=(k*31.3)%50-25,y=14-((time*2.4+k*1.37)%14);draw(puff,scaled(pl.x+u+Math.sin(time*.8+k)*.8+fx*14,y,pl.z+w+fz*14,.07))}
 if(!paused)engine(Math.abs(pl.v),!R.shown);raceAudio(paused||R.shown&&pl.done&&R.t-pl.done>1?null:R);
 const tag=R.env.label?`<br><small>${R.env.label}</small>`:"";
 if(R.map.endless)$("info").innerHTML=`<b>${km(Math.max(0,pl.s))}</b>Рекорд ${km(Math.max(R.best,pl.s))}<br>${fmt(Math.max(0,R.t))}${tag}`;
 else $("info").innerHTML=`<b>${R.em===1?"На время":ranking().indexOf(pl)+1+"/"+(R.ai.length+1)}</b>Круг ${clamp(pl.lap,1,R.laps)}/${R.laps}<br>${fmt(pl.done||Math.max(0,R.t))}${R.ghost?`<br><small>Призрак ${fmt(R.ghost.t)}</small>`:""}${tag}`;
 $("dfill").style.width=R.dmg+"%";
 $("kmh").textContent=Math.round(Math.abs(pl.v)*3.6);$("nfill").style.width=pl.nitro*100+"%";
 {const kmh=Math.abs(pl.v)*3.6,step=R.me.top*3.6/6,g=clamp(Math.ceil(kmh/step),1,6);$("gnum").textContent=kmh<2?"N":pl.v<-.5?"R":g;$("rfill").style.width=(kmh<2?8+pl.nitro*0:clamp(((kmh-(g-1)*step)/step)*70+25,8,100))+"%";
  $("drift").textContent=R.ds>.8?"Занос "+R.ds.toFixed(1)+" с":"";
  $("lead").hidden=!!R.map.endless||R.em===1;
  if(!R.map.endless){const rl=ranking(),r=rl.indexOf(pl)+1;if(R.t>1&&!pl.done&&!paused&&r<R.rank)R.q.passes+=R.rank-r;R.rank=r;
   const h=rl.map((c,i)=>`<div class="${c===pl?"me":""}">${i+1}. ${c.name}</div>`).join("");if(h!==R.leadH){R.leadH=h;$("lead").innerHTML=h}}}
 $("big").textContent=R.t<0?(R.count<=3?R.count:"Приготовьтесь"):R.wrong>.8?"Не туда!":R.msgT>0?R.msg:"";
 $("big").style.fontSize=R.t<0&&R.count>3?"30px":R.msg==="Последний круг"&&R.msgT>0?"32px":"";
 if(R.map.endless)return;
 const[g,P]=outline($("mini"),R.T,"#8791ab",7);
 for(const a of[...R.ai,pl]){g.fillStyle="#"+a.color.toString(16).padStart(6,"0");g.strokeStyle="#000";g.lineWidth=a===pl?4:2;g.beginPath();g.arc(...P(a.x,a.z),a===pl?10:7,0,TAU);if(a===pl)g.strokeStyle="#fff";g.fill();g.stroke()}
}
buildMenu();if(dailyReady())setTimeout(()=>toast("Награда дня ждёт: «Задания и награды»"),900);
requestAnimationFrame(loop);
</script>
</html>
