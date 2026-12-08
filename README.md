
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>OPEN WORLD 3D</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#101820;font-family:Arial,sans-serif;color:white}
canvas{display:block}
#startScreen{
 position:fixed;inset:0;z-index:10;display:flex;flex-direction:column;
 align-items:center;justify-content:center;
 background:linear-gradient(135deg,#101923,#263b4c,#101923);
}
#startScreen h1{font-size:54px;letter-spacing:8px;margin:0 0 12px}
#startScreen p{color:#bdcbd5}
button{
 border:0;padding:15px 42px;background:#16a085;color:white;
 font-size:20px;border-radius:7px;cursor:pointer;margin-top:20px
}
button:hover{background:#1abc9c}
#hud{display:none;position:fixed;inset:0;pointer-events:none}
#topLeft{position:absolute;top:18px;left:18px;background:#101820bb;padding:14px 18px;border-radius:8px}
#topLeft div{margin:5px 0}
#bottom{position:absolute;bottom:20px;left:50%;transform:translateX(-50%);text-align:center;
 background:#101820bb;padding:10px 20px;border-radius:8px;min-width:280px}
#crosshair{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);font-size:25px}
#message{position:absolute;top:22%;left:50%;transform:translateX(-50%);font-size:22px;
 background:#101820cc;padding:12px 20px;border-radius:8px;opacity:0;transition:opacity .2s}
#help{position:absolute;right:18px;top:18px;text-align:right;line-height:1.7;
 background:#101820bb;padding:12px;border-radius:8px;font-size:13px}
#loadingError{position:fixed;bottom:10px;left:10px;color:#ffb4a8;background:#300d0d;
 padding:8px;z-index:30;display:none;max-width:90%}
#ammo{color:#7fffd4;font-weight:bold}
</style>
</head>
<body>

<div id="startScreen">
 <h1>OPEN WORLD</h1>
 <p>3D CITY · FREE ROAM · NPC PHYSICS</p>
 <p>第三人称开放世界体验</p>
 <button id="startButton">进入游戏</button>
 <p style="font-size:12px">建议使用电脑浏览器游玩</p>
</div>

<div id="hud">
 <div id="topLeft">
  <div>🌆 OPEN WORLD</div>
  <div>任务：<span id="mission">前往绿色任务标记</span></div>
  <div>状态：<span id="status">自由探索</span></div>
  <div>能量：<span id="ammo">∞</span></div>
 </div>
 <div id="help">
  WASD：移动<br>
  鼠标：转动视角<br>
  鼠标右键：瞄准视角<br>
  鼠标左键：发射能量弹<br>
  E：进入 / 离开汽车<br>
  空格：跳跃<br>
  ESC：释放鼠标
 </div>
 <div id="crosshair">+</div>
 <div id="message"></div>
 <div id="bottom">点击游戏画面锁定鼠标 · 探索城市</div>
</div>
<div id="loadingError"></div>

<script>
const startButton=document.getElementById("startButton");
const startScreen=document.getElementById("startScreen");
const hud=document.getElementById("hud");
startButton.addEventListener("click",()=>{
 startScreen.style.display="none";
 hud.style.display="block";
 window.dispatchEvent(new Event("start-open-world"));
});
</script>

<script type="module">
import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js";

const errorBox=document.getElementById("loadingError");
try{
const scene=new THREE.Scene();
scene.background=new THREE.Color(0x91b7d0);
scene.fog=new THREE.Fog(0x91b7d0,100,330);

const camera=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,.1,700);
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.7));
renderer.shadowMap.enabled=false;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff,0x647080,2));
const sun=new THREE.DirectionalLight(0xffffff,2);
sun.position.set(60,100,40);
scene.add(sun);

const clock=new THREE.Clock();
const keys={};
let gameStarted=false,aiming=false,inCar=false,jumpVelocity=0;
let yaw=0,pitch=.12,shotCooldown=0,taskDone=false;
let ammo=Infinity;
const raycaster=new THREE.Raycaster();
const center=new THREE.Vector2(0,0);
const tempV=new THREE.Vector3();

function mat(color,roughness=1){
 return new THREE.MeshStandardMaterial({color,roughness});
}
function box(w,h,d,color,x,y,z,parent=scene){
 const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),mat(color));
 m.position.set(x,y,z);parent.add(m);return m;
}
function sphere(r,color,x,y,z,parent=scene){
 const m=new THREE.Mesh(new THREE.SphereGeometry(r,12,10),mat(color));
 m.position.set(x,y,z);parent.add(m);return m;
}

// 地面和道路
const ground=box(600,1,600,0x65765f,0,-.55,0);
for(let i=-5;i<=5;i++){
 box(13,.08,600,0x30343a,i*42,.02,0);
 box(600,.08,13,0x30343a,0,.02,i*42);
}
for(let i=-5;i<=5;i++){
 for(let j=-5;j<=5;j++){
  if(Math.abs(i)%2===0){
   box(1,.1,600,0xe6d68a,i*42+7,.08,0);
  }
  if(Math.abs(j)%2===0){
   box(600,.1,1,0xe6d68a,0,.08,j*42+7);
  }
 }
}

// 城市建筑
const buildingColors=[0x8a9299,0x9eaaad,0x777f8c,0xb2a99a,0x657887,0x8c8279];
for(let x=-5;x<=5;x++){
 for(let z=-5;z<=5;z++){
  if(Math.abs(x)%2===0&&Math.abs(z)%2===0)continue;
  const h=10+Math.random()*32;
  const w=12+Math.random()*8;
  const d=12+Math.random()*8;
  const bx=x*42+(Math.random()-.5)*5;
  const bz=z*42+(Math.random()-.5)*5;
  const color=buildingColors[Math.floor(Math.random()*buildingColors.length)];
  box(w,h,d,color,bx,h/2,bz);
  // 简单窗户
  for(let yy=4;yy<h-2;yy+=4){
   for(let xx=-w/2+2;xx<w/2-1;xx+=3){
    const win=box(1.2,1.6,.08,0x8fc5df,bx+xx,yy,bz+d/2+.05);
    win.material.emissive=new THREE.Color(0x183448);
   }
  }
 }
}

// 树木
for(let i=0;i<85;i++){
 const x=(Math.random()-.5)*390,z=(Math.random()-.5)*390;
 if(Math.abs(x%42)<9||Math.abs(z%42)<9)continue;
 box(.7,3,.7,0x76533a,x,1.5,z);
 sphere(2.3,0x32734a,x,4,z);
}

// 路灯
for(let i=-4;i<=4;i++){
 for(let j=-4;j<=4;j++){
  if(Math.abs(i)%2===0&&Math.abs(j)%2===0)continue;
  const x=i*42+10,z=j*42+10;
  box(.25,6,.25,0x343a40,x,3,z);
  box(2,.2,.6,0x343a40,x+0.8,6,z);
  const lamp=sphere(.3,0xfff1b5,x+1.5,5.8,z);
  lamp.material.emissive=new THREE.Color(0xffd36b);
 }
}

// 角色模型
function createCharacter(color=0x3478c7){
 const g=new THREE.Group();
 const body=box(1,1.5,.55,color,0,1.65,0,g);
 const head=sphere(.38,0xe5bd9c,0,2.65,0,g);
 const armL=box(.28,1,.3,color,-.72,1.7,0,g);
 const armR=box(.28,1,.3,color,.72,1.7,0,g);
 const legL=box(.35,1,.4,0x202b38,-.27,.5,0,g);
 const legR=box(.35,1,.4,0x202b38,.27,.5,0,g);
 g.userData.parts=[body,head,armL,armR,legL,legR];
 g.userData.baseColor=color;
 scene.add(g);
 return g;
}

const player=createCharacter(0x2779c9);
player.position.set(0,0,0);
player.userData.speed=0;

// NPC
const npcs=[];
for(let i=0;i<18;i++){
 const npc=createCharacter([0xb56c43,0x477d64,0x8763a5,0xb0a14e][i%4]);
 npc.position.set((Math.random()-.5)*150,0,(Math.random()-.5)*150);
 npc.userData.isNPC=true;
 npc.userData.walkAngle=Math.random()*Math.PI*2;
 npc.userData.walkTimer=0;
 npc.userData.ragdoll=false;
 npc.userData.parts=[];
 npcs.push(npc);
}

// 汽车
function createCar(x,z,color=0xc33b35){
 const g=new THREE.Group();
 box(2.6,.8,5,color,0,.9,0,g);
 box(2.1,.8,2.3,0x9cc2d0,0,1.65,-.3,g);
 for(const wx of [-1.35,1.35]){
  for(const wz of [-1.6,1.6]){
   const wheel=new THREE.Mesh(new THREE.CylinderGeometry(.42,.42,.25,14),mat(0x151515));
   wheel.rotation.z=Math.PI/2;
   wheel.position.set(wx,.48,wz);
   g.add(wheel);
  }
 }
 g.position.set(x,0,z);
 scene.add(g);
 return g;
}
const cars=[createCar(8,5),createCar(45,-20,0x2877b8),createCar(-40,45,0x2f9b68)];
let currentCar=null;
let carSpeed=0;

// 任务标记
const marker=new THREE.Group();
const markerRing=new THREE.Mesh(new THREE.TorusGeometry(2,.18,8,30),mat(0x22ff88));
markerRing.rotation.x=Math.PI/2;
marker.add(markerRing);
const markerBeam=new THREE.Mesh(new THREE.CylinderGeometry(.12,.12,5,8),
 new THREE.MeshBasicMaterial({color:0x22ff88,transparent:true,opacity:.5}));
markerBeam.position.y=2.5;marker.add(markerBeam);
marker.position.set(25,0,-25);scene.add(marker);

// 射击特效：虚构能量脉冲
const pulses=[];
function firePulse(){
 if(!gameStarted||shotCooldown>0)return;
 shotCooldown=.28;
 const direction=new THREE.Vector3();
 camera.getWorldDirection(direction);
 const origin=camera.position.clone();
 const end=origin.clone().add(direction.multiplyScalar(100));
 const lineGeo=new THREE.BufferGeometry().setFromPoints([origin,end]);
 const line=new THREE.Line(lineGeo,new THREE.LineBasicMaterial({color:0x69f7ff}));
 scene.add(line);
 pulses.push({line,time:.09});

 raycaster.setFromCamera(center,camera);
 const targets=[];
 for(const npc of npcs){
  if(npc.userData.ragdoll)continue;
  const p=npc.position.clone().add(new THREE.Vector3(0,1.4,0));
  const to=p.clone().sub(camera.position);
  const distance=to.length();
  const angle=direction.clone().angleTo(to.normalize());
  if(distance<65&&angle<.12)targets.push({npc,distance});
 }
 targets.sort((a,b)=>a.distance-b.distance);
 if(targets.length){
  ragdoll(targets[0].npc,direction);
  showMessage("NPC 触发物理倒地效果");
 }
}

// 分段布娃娃模拟
const ragdolls=[];
function ragdoll(npc,direction){
 if(npc.userData.ragdoll)return;
 npc.userData.ragdoll=true;
 npc.visible=false;
 const parts=[];
 const p=npc.position;
 const pieces=[
  {name:"body",size:[.85,1.25,.5],pos:[0,1.55,0],color:npc.userData.baseColor},
  {name:"head",size:[.55,.55,.55],pos:[0,2.55,0],color:0xe5bd9c},
  {name:"armL",size:[.28,.95,.3],pos:[-.7,1.7,0],color:npc.userData.baseColor},
  {name:"armR",size:[.28,.95,.3],pos:[.7,1.7,0],color:npc.userData.baseColor},
  {name:"legL",size:[.34,.9,.38],pos:[-.27,.55,0],color:0x202b38},
  {name:"legR",size:[.34,.9,.38],pos:[.27,.55,0],color:0x202b38}
 ];
 for(let i=0;i<pieces.length;i++){
  const item=pieces[i];
  const mesh=new THREE.Mesh(new THREE.BoxGeometry(...item.size),mat(item.color));
  mesh.position.set(p.x+item.pos[0],item.pos[1],p.z+item.pos[2]);
  mesh.rotation.set(Math.random(),Math.random(),Math.random());
  scene.add(mesh);
  const impulse=direction.clone().multiplyScalar(2.5+Math.random()*2);
  impulse.y+=2+Math.random()*2;
  impulse.x+=(Math.random()-.5)*3;
  impulse.z+=(Math.random()-.5)*3;
  parts.push({mesh,velocity:impulse,spin:new THREE.Vector3(
   (Math.random()-.5)*8,(Math.random()-.5)*8,(Math.random()-.5)*8
  )});
 }
 ragdolls.push({npc,parts,time:0});
}

// 摄像机
function updateCamera(){
 const target=inCar?currentCar.position:player.position;
 const height=inCar?2.8:2.5;
 const distance=aiming?4.2:7.5;
 const side=aiming?1.05:0;
 const offset=new THREE.Vector3(
  Math.sin(yaw)*distance+Math.cos(yaw)*side,
  height+pitch*3,
  Math.cos(yaw)*distance-Math.sin(yaw)*side
 );
 camera.position.copy(target).add(offset);
 camera.lookAt(target.x,target.y+height*.65,target.z);
}

// 鼠标控制
renderer.domElement.addEventListener("click",()=>{
 if(gameStarted&&!document.pointerLockElement)renderer.domElement.requestPointerLock();
});
document.addEventListener("mousemove",e=>{
 if(document.pointerLockElement===renderer.domElement){
  yaw-=e.movementX*.0025;
  pitch-=e.movementY*.0018;
  pitch=Math.max(-.35,Math.min(.65,pitch));
 }
});
document.addEventListener("contextmenu",e=>e.preventDefault());
document.addEventListener("mousedown",e=>{
 if(e.button===2){aiming=true;document.getElementById("crosshair").style.fontSize="32px";}
 if(e.button===0&&gameStarted)firePulse();
});
document.addEventListener("mouseup",e=>{
 if(e.button===2){aiming=false;document.getElementById("crosshair").style.fontSize="25px";}
});

document.addEventListener("keydown",e=>{
 keys[e.code]=true;
 if(e.code==="KeyE"&&gameStarted)toggleCar();
 if(e.code==="Space"&&!inCar&&player.position.y<=.02)jumpVelocity=8;
});
document.addEventListener("keyup",e=>keys[e.code]=false);

function toggleCar(){
 if(!inCar){
  let nearest=null,dist=5;
  for(const car of cars){
   const d=car.position.distanceTo(player.position);
   if(d<dist){dist=d;nearest=car;}
  }
  if(nearest){
   currentCar=nearest;inCar=true;player.visible=false;
   showMessage("已进入汽车");
  }else showMessage("靠近汽车后按 E");
 }else{
  player.position.copy(currentCar.position).add(new THREE.Vector3(3,0,0));
  player.visible=true;inCar=false;carSpeed=0;
  showMessage("已离开汽车");
 }
}

let messageTimer=0;
function showMessage(text){
 const el=document.getElementById("message");
 el.textContent=text;el.style.opacity=1;messageTimer=2;
}
function updatePlayer(dt){
 if(inCar){
  const input=(keys.KeyW?1:0)-(keys.KeyS?1:0);
  const turn=(keys.KeyA?1:0)-(keys.KeyD?1:0);
  carSpeed+=(input*18*dt);
  carSpeed*=Math.pow(.96,dt*60);
  carSpeed=Math.max(-12,Math.min(32,carSpeed));
  currentCar.rotation.y+=turn*dt*(1+Math.abs(carSpeed)*.04);
  currentCar.position.x-=Math.sin(currentCar.rotation.y)*carSpeed*dt;
  currentCar.position.z-=Math.cos(currentCar.rotation.y)*carSpeed*dt;
  return;
 }
 let forward=(keys.KeyW?1:0)-(keys.KeyS?1:0);
 let side=(keys.KeyD?1:0)-(keys.KeyA?1:0);
 const speed=keys.ShiftLeft?13:8;
 const dx=(-Math.sin(yaw)*forward+Math.cos(yaw)*side);
 const dz=(-Math.cos(yaw)*forward-Math.sin(yaw)*side);
 const length=Math.hypot(dx,dz)||1;
 player.position.x+=dx/length*speed*dt;
 player.position.z+=dz/length*speed*dt;
 if(forward||side)player.rotation.y=yaw;
 jumpVelocity-=20*dt;
 player.position.y+=jumpVelocity*dt;
 if(player.position.y<0){player.position.y=0;jumpVelocity=0;}
}

// NPC 行走
function updateNPCs(dt){
 for(const npc of npcs){
  if(npc.userData.ragdoll)continue;
  npc.userData.walkTimer-=dt;
  if(npc.userData.walkTimer<=0){
   npc.userData.walkAngle+=(Math.random()-.5)*2.4;
   npc.userData.walkTimer=1.5+Math.random()*3;
  }
  const a=npc.userData.walkAngle;
  npc.position.x+=Math.sin(a)*1.2*dt;
  npc.position.z+=Math.cos(a)*1.2*dt;
  npc.rotation.y=a;
  if(npc.position.length()>190)npc.userData.walkAngle+=Math.PI;
  const parts=npc.userData.parts;
  const swing=Math.sin(performance.now()*.006+npc.id)*.12;
  npc.userData.parts[2].rotation.z=swing;
  npc.userData.parts[3].rotation.z=-swing;
  npc.userData.parts[4].rotation.x=-swing;
  npc.userData.parts[5].rotation.x=swing;
 }
}

// 布娃娃物理
function updateRagdolls(dt){
 for(let i=ragdolls.length-1;i>=0;i--){
  const r=ragdolls[i];r.time+=dt;
  for(const part of r.parts){
   part.velocity.y-=15*dt;
   part.mesh.position.addScaledVector(part.velocity,dt);
   part.mesh.rotation.x+=part.spin.x*dt;
   part.mesh.rotation.y+=part.spin.y*dt;
   part.mesh.rotation.z+=part.spin.z*dt;
   if(part.mesh.position.y<.25){
    part.mesh.position.y=.25;
    part.velocity.y=Math.abs(part.velocity.y)*.18;
    part.velocity.x*=.78;part.velocity.z*=.78;
    part.spin.multiplyScalar(.75);
   }
  }
  if(r.time>3.5){
   for(const p of r.parts)scene.remove(p.mesh);
   r.npc.userData.ragdoll=false;
   r.npc.visible=true;
   r.npc.position.y=0;
   r.npc.userData.walkTimer=1;
   ragdolls.splice(i,1);
  }
 }
}

// 射击光线和粒子消失
function updateEffects(dt){
 for(let i=pulses.length-1;i>=0;i--){
  pulses[i].time-=dt;
  if(pulses[i].time<=0){
   scene.remove(pulses[i].line);
   pulses.splice(i,1);
  }
 }
 shotCooldown=Math.max(0,shotCooldown-dt);
 messageTimer-=dt;
 if(messageTimer<=0)document.getElementById("message").style.opacity=0;
}

// 任务
function updateMission(){
 if(!taskDone&&player.position.distanceTo(marker.position)<5){
  taskDone=true;
  scene.remove(marker);
  document.getElementById("mission").textContent="任务完成！自由探索城市";
  showMessage("任务完成！");
 }
}

// 主循环
function animate(){
 requestAnimationFrame(animate);
 const dt=Math.min(clock.getDelta(),.04);
 if(gameStarted){
  updatePlayer(dt);
  updateNPCs(dt);
  updateRagdolls(dt);
  updateEffects(dt);
  updateMission();
  marker.rotation.y+=dt;
  updateCamera();
  document.getElementById("status").textContent=inCar?"驾驶汽车":aiming?"瞄准视角":"自由探索";
 }
 renderer.render(scene,camera);
}
animate();

window.addEventListener("start-open-world",()=>{
 gameStarted=true;
 showMessage("欢迎来到开放世界！");
});
window.addEventListener("resize",()=>{
 camera.aspect=innerWidth/innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
});

}catch(error){
 errorBox.style.display="block";
 errorBox.textContent="游戏加载失败："+error.message+"。请检查网络连接，确认浏览器允许加载 CDN。";
 console.error(error);
}
</script>
</body>
</html>

