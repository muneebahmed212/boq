<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy New Year 2027 ❤️</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  html,body{width:100%;height:100%;overflow:hidden}
  body{
    font-family:Georgia,'Times New Roman',serif;
    color:#fff;
    background:radial-gradient(ellipse at 50% 110%,#142d68 0%,#080d2b 48%,#02030d 100%);
  }
  canvas{position:fixed;inset:0;width:100%;height:100%;z-index:0}
  .glow{
    position:fixed;inset:0;z-index:1;pointer-events:none;
    background:radial-gradient(circle at center,rgba(255,70,160,.10),transparent 52%);
  }
  .content{
    position:relative;z-index:2;height:100%;width:100%;
    display:flex;flex-direction:column;align-items:center;justify-content:center;
    text-align:center;padding:28px 20px;pointer-events:none;
  }
  .eyebrow{
    color:#ffc6e2;letter-spacing:5px;text-transform:uppercase;
    font:600 12px Arial,sans-serif;margin-bottom:22px;
    text-shadow:0 0 15px #ff4eaa;
    animation:fade 2s ease both;
  }
  h1{
    font-size:clamp(43px,10vw,94px);line-height:1.05;
    color:#fff1f8;font-weight:normal;
    text-shadow:0 0 12px #ff72bb,0 0 34px #ff2d91,0 0 70px #8a4dff;
    animation:rise 1.5s ease both;
  }
  .year{
    margin-top:8px;font:800 clamp(56px,13vw,118px)/1 Arial,sans-serif;
    letter-spacing:8px;color:#ffd4ec;
    -webkit-text-stroke:1px rgba(255,255,255,.7);
    text-shadow:0 0 15px #ff3f9d,0 0 45px #b14cff,0 0 85px #6c6bff;
    animation:pulse 2.4s ease-in-out infinite;
  }
  .wish{
    max-width:650px;margin-top:28px;
    font-size:clamp(17px,3.2vw,25px);line-height:1.65;
    color:#ffe8f4;text-shadow:0 0 16px rgba(255,111,190,.8);
    animation:fade 2.2s ease both;
  }
  .signature{
    margin-top:26px;color:#ffc1df;font:italic 20px Georgia,serif;
    text-shadow:0 0 18px #ff3f9d;animation:fade 3s ease both;
  }
  .hint{
    position:fixed;bottom:18px;left:0;right:0;z-index:3;text-align:center;
    color:rgba(255,255,255,.48);font:10px Arial,sans-serif;letter-spacing:2px;
  }
  @keyframes pulse{0%,100%{transform:scale(1);filter:brightness(1)}50%{transform:scale(1.035);filter:brightness(1.25)}}
  @keyframes rise{from{opacity:0;transform:translateY(28px)}to{opacity:1;transform:translateY(0)}}
  @keyframes fade{from{opacity:0}to{opacity:1}}
</style>
</head>
<body>
<canvas id="fireworks"></canvas><div class="glow"></div>
<main class="content">
  <div class="eyebrow">A little wish, a sky full of magic</div>
  <h1>Happy New Year</h1>
  <div class="year">2027</div>
  <p class="wish">May this year bring you endless happiness, beautiful surprises, peaceful days and countless reasons to smile. Keep shining, keep smiling, and may all your wishes come true. ❤️</p>
  <div class="signature">With love, Muneeb</div>
</main>
<div class="hint">A SKY FULL OF WISHES ✨</div>
<script>
const canvas=document.getElementById('fireworks'),ctx=canvas.getContext('2d');
let W,H,rockets=[],particles=[];
function resize(){W=canvas.width=innerWidth*devicePixelRatio;H=canvas.height=innerHeight*devicePixelRatio;ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);W=innerWidth;H=innerHeight}
addEventListener('resize',resize);resize();
const colors=['#ff4fa3','#ffd166','#7df9ff','#b68cff','#ffffff','#ff795e','#8cff98','#62a8ff'];
function launch(x=Math.random()*W,y=H+10){
 const targetY=H*(.12+Math.random()*.48);
 rockets.push({x,y,vx:(Math.random()-.5)*2,vy:-(7+Math.random()*4),targetY,color:colors[Math.floor(Math.random()*colors.length)]});
}
function burst(x,y,color){
 const count=85+Math.floor(Math.random()*75);
 for(let i=0;i<count;i++){
  const a=Math.random()*Math.PI*2,s=1+Math.random()*6.2;
  particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,life:55+Math.random()*45,max:100,
    color:Math.random()<.18?'#ffffff':color,size:1+Math.random()*2.4,gravity:.045+Math.random()*.035});
 }
}
let last=0;
function frame(t){
 ctx.fillStyle='rgba(2,3,13,.19)';ctx.fillRect(0,0,W,H);
 if(t-last>210){launch();if(Math.random()>.45)launch(Math.random()*W);last=t}
 for(let i=rockets.length-1;i>=0;i--){
  const r=rockets[i];r.x+=r.vx;r.y+=r.vy;r.vy+=.035;
  ctx.beginPath();ctx.arc(r.x,r.y,2.2,0,Math.PI*2);ctx.fillStyle=r.color;ctx.shadowBlur=18;ctx.shadowColor=r.color;ctx.fill();ctx.shadowBlur=0;
  if(r.y<=r.targetY||r.vy>=-1){burst(r.x,r.y,r.color);rockets.splice(i,1)}
 }
 for(let i=particles.length-1;i>=0;i--){
  const p=particles[i];p.x+=p.vx;p.y+=p.vy;p.vx*=.985;p.vy=p.vy*.985+p.gravity;p.life--;
  const alpha=Math.max(0,p.life/p.max);
  ctx.globalAlpha=alpha;ctx.fillStyle=p.color;ctx.shadowBlur=12;ctx.shadowColor=p.color;
  ctx.beginPath();ctx.arc(p.x,p.y,p.size,0,Math.PI*2);ctx.fill();ctx.shadowBlur=0;
  if(p.life<=0)particles.splice(i,1);
 }
 ctx.globalAlpha=1;requestAnimationFrame(frame);
}
for(let i=0;i<9;i++)setTimeout(()=>launch(Math.random()*W),i*170);
requestAnimationFrame(frame);
</script>
</body>
</html>
