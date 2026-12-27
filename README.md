<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<title>Mini GTA 3D City</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#111;color:white;font-family:Arial}
canvas{display:block}
#hud,#mapbox{position:fixed;background:#17243be8;border-radius:12px;padding:10px}
#hud{top:8px;left:8px;font-size:14px;line-height:1.5}
#mapbox{top:8px;right:8px;text-align:center}
#mini{width:115px;height:115px}
#stars{color:gold;font-size:22px}
button{border:0;border-radius:10px;background:#245580;color:white;padding:12px;font-size:15px;touch-action:none;cursor:pointer}
#controls{position:fixed;bottom:10px;left:10px;right:10px;display:flex;justify-content:space-between;align-items:end}
.pad{display:grid;grid-template-columns:repeat(3,44px);gap:5px}
.actions{display:flex;flex-direction:column;gap:5px}
#intro,#shop{position:fixed;inset:0;background:#101827ed;display:grid;place-items:center;text-align:center;z-index:10}
#panel{background:#20314c;padding:24px;border-radius:20px}
h1{color:gold}
#play{background:green}
#msg{position:fixed;top:35%;width:100%;text-align:center;color:gold;font-size:20px;pointer-events:none}
</style>
</head>
<body>
<div id="hud">
<b>MINI GTA 3D</b><br>
Level: <span id="level">1</span><br>
Money: $<span id="money">0</span><br>
<span id="stars">☆☆☆☆☆</span><br>
Mode: <span id="mode">Walking</span><br>
<button id="alert">Police Alert</button>
</div>
<div id="mapbox">
<b>MINI MAP</b>
<canvas id="mini" width="240" height="240"></canvas>
</div>
<div id="msg"></div>
<div id="controls">
<div class="pad">
<span></span><button data-key="w">▲</button><span></span>
<button data-key="a">◀</button>
<button data-key="s">▼</button>
<button data-key="d">▶</button>
</div>
<div class="actions">
<button id="enter">Car / Bike</button>
<button id="run">Run</button>
<button id="day">Night</button>
<button id="store">Shop</button>
</div>
</div>
<div id="intro">
<div id="panel">
<h1>MINI GTA 3D CITY</h1>
<p>Police Station • Open World</p>
<p>Police Chase • Mini Map</p>
<p>W A S D = Move</p>
<p>E = Enter / Exit vehicle</p>
<p>Shift = Run | N = Night</p>
<button id="play">Play Game</button>
</div>
</div>
<div id="shop" style="display:none">
<div id="panel">
<h1>Equipment Shop</h1>
<p>Buy a safety shield: $100</p>
<button id="buy">Buy Shield</button>
<p id="owned"></p>
<button id="close">Close</button>
</div>
</div>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.1/build/three.min.js"></script>
<script>
const $=id=>document.getElementById(id);
const scene=new THREE.Scene();
scene.background=new THREE.Color(0x99d5ff);
scene.fog=new THREE.FogExp2(0x99d5ff,.009);
const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,500);
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));
document.body.appendChild(renderer.domElement);
const light=new THREE.HemisphereLight(0xffffff,0x667755,2);
scene.add(light);
const sun=new THREE.DirectionalLight(0xffffff,2);
sun.position.set(40,80,30);
scene.add(sun);
const mats={};
const cube=new THREE.BoxGeometry(1,1,1);
function box(parent,c,x,y,z,w,h,d){
if(!mats[c])mats[c]=new THREE.MeshStandardMaterial({color:c});
const m=new THREE.Mesh(cube,mats[c]);
m.position.set(x,y,z);
m.scale.set(w,h,d);
parent.add(m);
return m;
}
const obstacles=[];
box(scene,0x668855,0,-.3,0,220,.5,220);
for(let i=-2;i<=2;i++){
let p=i*40;
box(scene,0x333840,p,0,0,10,.08,210);
box(scene,0x333840,0,.01,p,210,.08,10);
for(let j=-100;j<=100;j+=6){
box(scene,0xffdd88,p,.07,j,.15,.02,2);
box(scene,0xffdd88,j,.08,p,2,.02,.15);
}
}
let seed=45;
function rand(){
seed=seed*16807%2147483647;
return(seed-1)/2147483646;
}
const colors=[0xbca589,0x9aafc5,0xd1bbaa,0x8795aa,0xc8a4a0];
for(let i=-2;i<2;i++){
for(let j=-2;j<2;j++){
let x=i*40+20,z=j*40+20;
box(scene,0xaaaaaa,x,.08,z,29,.15,29);
for(let a of [-1,1]){
for(let b of [-1,1]){
let bx=x+a*7,bz=z+b*7;
if(i===0&&j===-1&&a===1&&b===1)continue;
let h=8+Math.floor(rand()*6)*2;
box(scene,colors[Math.floor(rand()*5)],bx,h/2,bz,10,h,10);
obstacles.push({x:bx,z:bz,w:10,d:10});
box(scene,0x555555,bx,h,bz,10.5,.4,10.5);
for(let y=2;y<h-1;y+=3){
for(let k=-3;k<=3;k+=3){
box(scene,0x48768e,bx+k,y,bz+5.03,1.5,1.4,.08);
box(scene,0x48768e,bx+k,y,bz-5.03,1.5,1.4,.08);
box(scene,0x48768e,bx+5.03,y,bz+k,.08,1.4,1.5);
box(scene,0x48768e,bx-5.03,y,bz+k,.08,1.4,1.5);
}
}
}
}
}
}
// Police station
const station={x:27,z:-13};
box(scene,0x405f8a,27,3,-13,10,6,10);
box(scene,0x20354e,27,6.2,-13,11,.5,11);
box(scene,0xeeeeee,27,4.8,-7.9,9,1.2,.2);
box(scene,0x223344,27,1.5,-7.9,2.5,3,.2);
for(let x of [23.5,30.5]){
box(scene,0x88ccff,x,2.8,-7.8,1.5,1.8,.2);
}
box(scene,0x0033ff,26.4,6.6,-13,.8,.4,.7);
box(scene,0xff2222,27.6,6.6,-13,.8,.4,.7);
obstacles.push({x:27,z:-13,w:10,d:10});
function sign(label,x,y,z){
let c=document.createElement("canvas");
c.width=512;c.height=128;
let s=c.getContext("2d");
s.fillStyle="#ffffff";s.fillRect(0,0,512,128);
s.fillStyle="#153c76";s.font="bold 56px Arial";
s.textAlign="center";s.fillText(label,256,84);
let m=new THREE.Mesh(new THREE.PlaneGeometry(7,1.5),
new THREE.MeshBasicMaterial({map:new THREE.CanvasTexture(c)}));
m.position.set(x,y,z);scene.add(m);
}
sign("POLICE",27,5,-7.7);
// Equipment shop
box(scene,0x448866,-13,2.5,27,10,5,10);
box(scene,0x335544,-13,5.2,27,11,.4,11);
sign("SHOP",-13,4,32.1);
obstacles.push({x:-13,z:27,w:10,d:10});
function person(c,x,z){
let g=new THREE.Group();
box(g,c,0,1.15,0,.65,.8,.4);
box(g,0xe4b48e,0,1.8,0,.45,.45,.45);
box(g,0x26364c,-.18,.45,0,.25,.8,.3);
box(g,0x26364c,.18,.45,0,.25,.8,.3);
box(g,c,-.45,1.1,0,.2,.7,.3);
box(g,c,.45,1.1,0,.2,.7,.3);
g.position.set(x,0,z);
scene.add(g);return g;
}
const player=person(0x2277ff,0,5);
const people=[];
for(let i=0;i<12;i++){
let x=(Math.floor(rand()*5)-2)*40+4;
let z=-90+rand()*180;
people.push({g:person(colors[i%5],x,z),z,phase:rand()*6});
}
const officers=[];
for(let i=0;i<3;i++){
let p=person(0x153b85,20+i*2,-5);
box(p,0x10284f,0,2.08,0,.55,.18,.5);
box(p,0xffcc33,.16,1.4,-.23,.13,.16,.06);
officers.push(p);
}
function vehicle(c,x,z,bike=false,police=false){
let g=new THREE.Group();
if(bike){
box(g,c,0,.7,0,.5,.45,1.7);
box(g,0x111111,0,.3,-.75,.25,.55,.55);
box(g,0x111111,0,.3,.75,.25,.55,.55);
box(g,0x222222,0,1,0,.45,.2,.8);
box(g,0xaaaaaa,0,1.2,-.6,.8,.1,.1);
}else{
box(g,c,0,.65,0,1.8,.7,3.5);
box(g,c,0,1.2,.15,1.5,.55,1.65);
box(g,0x34576d,0,1.25,-.7,1.35,.4,.08);
box(g,0x34576d,0,1.25,1,1.35,.4,.08);
for(let a of [-1,1]){
for(let b of [-1,1]){
box(g,0x111111,a*.91,.38,b*1.05,.22,.55,.65);
}
}
box(g,0xffeeaa,-.55,.7,-1.78,.45,.22,.08);
box(g,0xffeeaa,.55,.7,-1.78,.45,.22,.08);
}
if(police){
box(g,0x163e80,-.92,.75,0,.08,.35,2.6);
box(g,0x163e80,.92,.75,0,.08,.35,2.6);
box(g,0xff0000,-.25,1.6,0,.45,.2,.35);
box(g,0x0066ff,.25,1.6,0,.45,.2,.35);
}
g.position.set(x,0,z);
scene.add(g);return g;
}
const cars=[
vehicle(0xe73333,0,10),
vehicle(0x2277ff,40,18),
vehicle(0xffbb22,-40,-15),
vehicle(0x22cc88,0,-20,true),
vehicle(0xdd55aa,40,-20,true)
];
const police=[vehicle(0xffffff,20,-3,false,true),
vehicle(0xffffff,-40,40,false,true)];
let car=null,playing=false,night=false,running=false,shopping=false;
let level=1,money=0,wanted=0,angle=0,elapsed=0;
let target=0,msgTime=0,quiet=0,shield=false;
const keys={};
const targets=[[0,-35],[40,-40],[-40,40],[0,75],[75,0]];
const marker=new THREE.Group();
const ring=new THREE.Mesh(new THREE.TorusGeometry(1.5,.18,10,32),
new THREE.MeshStandardMaterial({color:0xffdd00,emissive:0x886600}));
ring.rotation.x=Math.PI/2;ring.position.y=.2;marker.add(ring);
const beam=new THREE.Mesh(new THREE.CylinderGeometry(.3,.8,3,16),
new THREE.MeshBasicMaterial({color:0xffdd00,transparent:true,opacity:.4}));
beam.position.y=1.5;marker.add(beam);scene.add(marker);
function placeMarker(){
marker.position.set(targets[target][0],0,targets[target][1]);
}
placeMarker();
function hud(){
$("level").textContent=level;
$("money").textContent=money;
$("mode").textContent=car?"Driving":"Walking";
$("stars").textContent="★".repeat(wanted)+"☆".repeat(5-wanted);
}
function message(t){$("msg").textContent=t;msgTime=2;}
function blocked(x,z,r){
if(Math.abs(x)>100||Math.abs(z)>100)return true;
return obstacles.some(o=>Math.abs(x-o.x)<o.w/2+r&&Math.abs(z-o.z)<o.d/2+r);
}
function enter(){
if(!playing||shopping)return;
if(car){
let x=car.position.x+2.5,z=car.position.z;
if(blocked(x,z,.4))return;
player.position.set(x,0,z);player.visible=true;car=null;
}else{
let near=cars.find(c=>c.position.distanceTo(player.position)<4);
if(!near){message("Move closer to a car or bike");return;}
car=near;player.visible=false;angle=car.rotation.y;
}
hud();
}
$("enter").onclick=enter;
$("run").onclick=()=>{
running=!running;$("run").textContent=running?"Walk":"Run";
};
function dayNight(){
night=!night;
scene.background.setHex(night?0x10152e:0x99d5ff);
scene.fog.color.copy(scene.background);
sun.intensity=night?.35:2;
light.intensity=night?.7:2;
$("day").textContent=night?"Day":"Night";
}
$("day").onclick=dayNight;
$("play").onclick=()=>{
playing=true;$("intro").style.display="none";
message("Mission started!");
};
function alertPolice(){
if(!playing||shopping)return;
wanted=Math.min(5,wanted+1);quiet=0;
message("Police alert!");hud();
}
$("alert").onclick=alertPolice;
$("store").onclick=()=>{
if(!playing)return;
let o=car||player;
if(o.position.distanceTo(new THREE.Vector3(-13,0,34))>8){
message("Visit the green shop first");return;
}
shopping=true;$("shop").style.display="grid";
Object.keys(keys).forEach(k=>keys[k]=false);
};
$("buy").onclick=()=>{
if(shield){$("owned").textContent="Already owned";return;}
if(money<100){$("owned").textContent="Complete a mission to earn money";return;}
money-=100;shield=true;
$("owned").textContent="Shield purchased!";hud();
};
$("close").onclick=()=>{shopping=false;$("shop").style.display="none";};
const map={ArrowUp:"w",ArrowDown:"s",ArrowLeft:"a",ArrowRight:"d"};
addEventListener("keydown",e=>{
let k=map[e.key]||e.key.toLowerCase();
if(map[e.key])e.preventDefault();
keys[k]=true;
if(k==="e"&&!e.repeat)enter();
if(k==="n"&&!e.repeat&&playing)dayNight();
});
addEventListener("keyup",e=>{keys[map[e.key]||e.key.toLowerCase()]=false;});
document.querySelectorAll("[data-key]").forEach(b=>{
b.onpointerdown=e=>{
e.preventDefault();b.setPointerCapture(e.pointerId);
keys[b.dataset.key]=true;
};
b.onpointerup=b.onpointercancel=()=>{keys[b.dataset.key]=false;};
});
addEventListener("blur",()=>Object.keys(keys).forEach(k=>keys[k]=false));
// Mini map
const ctx=$("mini").getContext("2d");
const scale=240/220;
const mx=x=>(x+110)*scale;
const mz=z=>(z+110)*scale;
function dot(x,z,c,r){
ctx.beginPath();ctx.arc(mx(x),mz(z),r,0,Math.PI*2);
ctx.fillStyle=c;ctx.fill();
}
function drawMap(){
ctx.fillStyle="#668855";ctx.fillRect(0,0,240,240);
ctx.fillStyle="#424850";
for(let i=-2;i<=2;i++){
ctx.fillRect(mx(i*40-5),0,10*scale,240);
ctx.fillRect(0,mz(i*40-5),240,10*scale);
}
ctx.fillStyle="#999999";
for(let o of obstacles){
ctx.fillRect(mx(o.x-o.w/2),mz(o.z-o.d/2),o.w*scale,o.d*scale);
}
dot(27,-13,"#2277ff",7);
ctx.fillStyle="white";ctx.font="bold 10px Arial";
ctx.fillText("P",mx(27)-3,mz(-13)+3);
dot(-13,27,"#00ff88",6);
dot(targets[target][0],targets[target][1],"yellow",5);
police.forEach(p=>dot(p.position.x,p.position.z,"#3388ff",4));
let o=car||player;
ctx.save();ctx.translate(mx(o.position.x),mz(o.position.z));
ctx.rotate(-angle);
ctx.beginPath();ctx.moveTo(0,-7);ctx.lineTo(-5,5);ctx.lineTo(5,5);
ctx.closePath();ctx.fillStyle="white";ctx.fill();ctx.restore();
}
const clock=new THREE.Clock();
const follow=new THREE.Vector3();
function tick(){
requestAnimationFrame(tick);
let dt=Math.min(clock.getDelta(),.05);
if(playing&&!shopping){
elapsed+=dt;
let obj=car||player;
let forward=(keys.w?1:0)-(keys.s?1:0);
let turn=(keys.a?1:0)-(keys.d?1:0);
if(car){if(forward)angle+=turn*dt*1.8*forward;}
else angle+=turn*dt*2.7;
let speed=car?13:((running||keys.shift)?7:4);
let x=obj.position.x-Math.sin(angle)*forward*speed*dt;
let z=obj.position.z-Math.cos(angle)*forward*speed*dt;
if(!blocked(x,z,car?1.4:.45)){
obj.position.x=x;obj.position.z=z;
}
obj.rotation.y=angle;
if(obj.position.distanceTo(marker.position)<2.5){
money+=100;level++;target=(target+1)%targets.length;
placeMarker();message("Mission complete! +$100");hud();
}
for(let p of people){
p.g.position.z=p.z+Math.sin(elapsed*.4+p.phase)*3;
p.g.rotation.y=Math.cos(elapsed*.4+p.phase)>0?0:Math.PI;
}
officers.forEach((p,i)=>{p.rotation.y=Math.sin(elapsed*.5+i)*.5;});
if(wanted>0){
quiet+=dt;
for(let p of police){
let dx=obj.position.x-p.position.x;
let dz=obj.position.z-p.position.z;
let dist=Math.hypot(dx,dz);
if(dist>2.8){
let nx=p.position.x+dx/dist*5*dt;
let nz=p.position.z+dz/dist*5*dt;
if(!blocked(nx,nz,1.3)){
p.position.x=nx;p.position.z=nz;
p.rotation.y=Math.atan2(-dx,-dz);
}
}else if(quiet>2){
wanted=0;quiet=0;
message("Police alert cleared");hud();
}
}
if(quiet>30){wanted--;quiet=0;hud();}
}
if(msgTime>0){
msgTime-=dt;if(msgTime<=0)$("msg").textContent="";
}
drawMap();
}
let obj=car||player;
let a=obj.rotation.y;
follow.set(obj.position.x+Math.sin(a)*8,5.5,
obj.position.z+Math.cos(a)*8);
camera.position.lerp(follow,.12);
camera.lookAt(obj.position.x-Math.sin(a)*3,1.2,
obj.position.z-Math.cos(a)*3);
marker.rotation.y+=dt;
renderer.render(scene,camera);
}
camera.position.set(0,6,14);
hud();drawMap();tick();
addEventListener("resize",()=>{
camera.aspect=innerWidth/innerHeight;
camera.updateProjectionMatrix();
renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
