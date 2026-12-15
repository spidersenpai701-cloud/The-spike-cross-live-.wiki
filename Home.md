Welcome to the The-spike-cross-live- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>THE SPIKE CROSS LIVE — 2D Volleyball</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#07111f;color:#eef6ff;font-family:Arial,sans-serif;display:flex;justify-content:center}
.wrap{width:min(100%,980px);padding:14px}.top{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
h1{font-size:clamp(20px,4vw,32px);margin:6px 0;color:#ffdf5d;letter-spacing:1px}.sub{color:#9fb5cc;font-size:13px}
.panel{background:#10243a;border:1px solid #25425f;border-radius:14px;padding:12px;margin:10px 0}
.score{display:flex;justify-content:space-around;align-items:center;text-align:center}.team{font-weight:bold;font-size:14px;color:#b9d8ff}.points{font-size:36px;font-weight:900}.vs{color:#8da7c2}
canvas{display:block;width:100%;height:auto;background:#9bdcff;border-radius:12px;border:2px solid #2d5274;touch-action:none}
.stats{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;font-size:14px}.stats b{color:#ffdf5d}
.controls{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:10px}
button{border:0;border-radius:12px;padding:14px 8px;background:#1d4770;color:white;font-weight:bold;font-size:15px;box-shadow:0 3px 0 #102b46;touch-action: manipulation}
button:active{transform:translateY(2px);box-shadow:0 1px 0 #102b46;background:#28649a}
.actions{display:flex;gap:8px;flex-wrap:wrap}.actions button{flex:1}
.hint{font-size:12px;color:#9fb5cc;line-height:1.5}
@media(min-width:700px){.controls{max-width:620px;margin:12px auto 0}}
</style>
</head>
<body><main class="wrap">
<div class="top"><div><h1>THE SPIKE CROSS LIVE</h1><div class="sub">2D ARCADE VOLLEYBALL • LOCAL PRACTICE MATCH</div></div><div class="sub">FIRST TO 5 POINTS</div></div>
<section class="panel score">
 <div><div class="team">BLUE TEAM</div><div class="points" id="blue">0</div></div>
 <div class="vs">SET 1<br><b id="status">READY</b></div>
 <div><div class="team">RED TEAM</div><div class="points" id="red">0</div></div>
</section>
<canvas id="game" width="900" height="480" aria-label="2D volleyball game"></canvas>
<section class="panel stats">
 <span>Spike speed: <b id="speed">0 km/h</b></span>
 <span>Rally: <b id="rally">0</b></span>
 <span>Controls: <b>Move • Jump • Spike</b></span>
</section>
<div class="controls">
 <button data-key="left">◀ LEFT</button><button data-key="right">RIGHT ▶</button>
 <button data-key="jump">⬆ JUMP</button><button data-key="hit">⚡ SPIKE</button>
</div>
<div class="actions" style="margin-top:12px"><button id="serve">SERVE / NEXT RALLY</button><button id="reset">RESET MATCH</button></div>
<p class="hint">How to play: Control the blue player with the buttons or keyboard (A/D or ←/→, W/↑ to jump, Space to spike). Serve to start a rally. This is an original playable demo; it does not connect to The Spike Cross game servers or provide official live match data.</p>
</main>
<script>
const c=document.getElementById('game'),ctx=c.getContext('2d');
const $=id=>document.getElementById(id);
const keys={left:false,right:false,jump:false,hit:false};
let blue=0,red=0,rally=0,playing=false,last=0,serveWait=true,spikeSpeed=0,flash=0;
const floor=405, netX=450;
const p1={x:220,y:floor-58,vx:0,vy:0,w:34,h:58,color:'#1266c5',face:1,on:false,cool:0};
const p2={x:680,y:floor-58,vx:0,vy:0,w:34,h:58,color:'#d44758',face:-1,on:false,cool:0};
const ball={x:250,y:290,vx:0,vy:0,r:12};
function drawCourt(){
 ctx.fillStyle='#9bdcff';ctx.fillRect(0,0,900,480);
 ctx.fillStyle='#eaf8ff';ctx.fillRect(0,0,900,65);
 ctx.fillStyle='#72c7ef';ctx.fillRect(0,65,900,340);
 for(let i=0;i<12;i++){ctx.fillStyle=i%2?'#63b9e5':'#5ab0dd';ctx.fillRect(i*75,330,75,75)}
 ctx.fillStyle='#fff';ctx.fillRect(0,floor,900,7);
 ctx.fillStyle='#fff';ctx.fillRect(netX-4,190,8,215);
 ctx.fillStyle='#e8f2fa';ctx.fillRect(netX-12,184,24,8);
 ctx.strokeStyle='rgba(255,255,255,.35)';ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(30,260);ctx.lineTo(870,260);ctx.stroke();
}
function player(p){
 ctx.fillStyle='rgba(0,0,0,.18)';ctx.beginPath();ctx.ellipse(p.x+p.w/2,floor+3,25,6,0,0,Math.PI*2);ctx.fill();
 ctx.fillStyle=p.color;ctx.fillRect(p.x,p.y+20,p.w,p.h-20);
 ctx.fillStyle='#ffd5b5';ctx.beginPath();ctx.arc(p.x+p.w/2,p.y+12,13,0,Math.PI*2);ctx.fill();
 ctx.fillStyle='#17283b';ctx.fillRect(p.x+5,p.y+3,24,7);
 ctx.fillStyle='#fff';ctx.fillRect(p.x+5,p.y+38,9,18);ctx.fillRect(p.x+21,p.y+38,9,18);
}
function draw(){
 drawCourt();player(p1);player(p2);
 ctx.fillStyle='#f8fbff';ctx.beginPath();ctx.arc(ball.x,ball.y,ball.r,0,Math.PI*2);ctx.fill();
 ctx.strokeStyle='#ff9d32';ctx.lineWidth=3;ctx.beginPath();ctx.arc(ball.x,ball.y,ball.r-3,-1,1.5);ctx.stroke();
 if(serveWait){ctx.fillStyle='rgba(4,18,35,.68)';ctx.fillRect(250,125,400,54);ctx.fillStyle='white';ctx.textAlign='center';ctx.font='bold 22px Arial';ctx.fillText('PRESS SERVE TO START',450,160)}
 if(flash>0){ctx.fillStyle='rgba(255,255,255,.7)';ctx.fillRect(0,0,900,480);flash--}
}
function update(dt){
 if(!playing){draw();return}
 const step=dt/16.67;
 p1.vx=(keys.left?-4.3:0)+(keys.right?4.3:0);p1.x=Math.max(8,Math.min(410-p1.w,p1.x+p1.vx*step));
 if(keys.jump&&p1.on){p1.vy=-11.8;p1.on=false}
 p1.vy+=.48*step;p1.y+=p1.vy*step;if(p1.y+p1.h>=floor){p1.y=floor-p1.h;p1.vy=0;p1.on=true}
 p2.x+=Math.sin(Date.now()/430)*1.3*step;p2.x=Math.max(485,Math.min(855,p2.x));
 p2.y=floor-p2.h;
 ball.vy+=.32*step;ball.x+=ball.vx*step;ball.y+=ball.vy*step;
 if(ball.x<ball.r||ball.x>900-ball.r){ball.vx*=-.8;ball.x=Math.max(ball.r,Math.min(900-ball.r,ball.x))}
 if(ball.y<ball.r){ball.y=ball.r;ball.vy*=-.8}
 // Player contact
 for(const p of [p1,p2]){
  const near=ball.x>p.x-8&&ball.x<p.x+p.w+8&&ball.y>p.y-12&&ball.y<p.y+p.h+8;
  if(near&&ball.vy>0){ball.vy=-7.5;ball.vx=(ball.x-(p.x+p.w/2))*.16+(p===p1?2:-2);rally++}
 }
 if(keys.hit&&p1.cool<=0&&Math.abs(ball.x-(p1.x+17))<90&&Math.abs(ball.y-(p1.y+10))<100){
  ball.vx=10.5;ball.vy=-10.5;spikeSpeed=Math.round(Math.hypot(ball.vx,ball.vy)*11);p1.cool=25;keys.hit=false;flash=2;
 }
 p1.cool=Math.max(0,p1.cool-step);
 if(ball.y+ball.r>=floor){
  ball.y=floor-ball.r;
  const winner=ball.x<netX?'red':'blue';
  if(winner==='blue')blue++;else red++;
  $('blue').textContent=blue;$('red').textContent=red;$('status').textContent=winner.toUpperCase()+' POINT';
  playing=false;serveWait=true;ball.vx=0;ball.vy=0;
  if(blue>=5||red>=5)$('status').textContent=(blue>red?'BLUE':'RED')+' WINS';
 }
 $('speed').textContent=spikeSpeed+' km/h';$('rally').textContent=rally;
 draw();
}
function serve(){if(blue>=5||red>=5){reset()}playing=true;serveWait=false;rally=0;spikeSpeed=0;ball.x=250;ball.y=260;ball.vx=5.5;ball.vy=-5.5;$('status').textContent='LIVE'}
function reset(){blue=red=0;$('blue').textContent='0';$('red').textContent='0';$('status').textContent='READY';p1.x=220;p1.y=floor-p1.h;serveWait=true;playing=false;ball.x=250;ball.y=290;ball.vx=ball.vy=0;spikeSpeed=0;rally=0;draw()}
let prev=performance.now();function loop(now){update(Math.min(34,now-prev));prev=now;requestAnimationFrame(loop)}requestAnimationFrame(loop);
document.querySelectorAll('[data-key]').forEach(b=>{
 const k=b.dataset.key;
 b.addEventListener('pointerdown',e=>{e.preventDefault();keys[k]=true});
 ['pointerup','pointerleave','pointercancel'].forEach(ev=>b.addEventListener(ev,()=>keys[k]=false));
});
window.addEventListener('keydown',e=>{if(['ArrowLeft','a','A'].includes(e.key))keys.left=true;if(['ArrowRight','d','D'].includes(e.key))keys.right=true;if(['ArrowUp','w','W'].includes(e.key))keys.jump=true;if(e.code==='Space')keys.hit=true});
window.addEventListener('keyup',e=>{if(['ArrowLeft','a','A'].includes(e.key))keys.left=false;if(['ArrowRight','d','D'].includes(e.key))keys.right=false;if(['ArrowUp','w','W'].includes(e.key))keys.jump=false;if(e.code==='Space')keys.hit=false});
$('serve').onclick=serve;$('reset').onclick=reset;draw();
</script></body></html>