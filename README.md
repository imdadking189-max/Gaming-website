<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<title>Mini GTA 3D</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#111;color:white;font-family:Arial}
canvas{display:block}
#hud{
position:fixed;top:10px;left:10px;
background:#101827dd;padding:12px;
border-radius:12px;line-height:1.6;
pointer-events:none
}
#stars{color:gold;font-size:22px}
#mission{color:yellow}
#controls{
position:fixed;bottom:12px;left:0;right:0;
display:flex;justify-content:space-between;
align-items:end;padding:10px
}
.pad{
display:grid;
grid-template-columns:repeat(3,48px);
gap:5px
}
button{
border:1px solid #ffffff55;
background:#203854dd;color:white;
border-radius:12px;font-size:20px;
min-height:48px;cursor:pointer;
touch-action:none
}
.actions{display:flex;flex-direction:column;gap:6px}
#enter{background:green}
#day{background:purple}
#intro{
position:fixed;inset:0;display:grid;
place-items:center;background:#101827ee;
text-align:center
}
#panel{
background:#20314c;padding:25px;
border-radius:20px;width:90%;max-width:380px
}
h1{color:gold}
#play{background:green;padding:12px 35px}
#message{
position:fixed;top:30%;width:100%;
text-align:center;color:gold;
font-size:24px;pointer-events:none
}
</style>
</head>
<body>

<div id="hud">
<b>MINI GTA 3D</b><br>
Level: <span id="level">1</span><br>
Money: $<span id="money">0</span><br>
<div id="stars">☆☆☆☆☆</div>
Mode: <span id="mode">Walking</span><br>
<span id="mission">Reach yellow marker</span>
</div>

<div id="message"></div>

<div id="controls">
<div class="pad">
<span></span>
<button data-key="w">▲</button>
<span></span>
<button data-key="a">◀️</button>
<button data-key="s">▼</button>
<button data-key="d">▶️</button>
</div>
<div class="actions">
<button id="enter">🚗 Car</button>
<button id="run">⚡ Run</button>
<button id="day">🌙 Night</button>
</div>
</div>

<div id="intro">
<div id="panel">
<h1>🏙️ MINI GTA 3D</h1>
<p>Open world city game</p>
<p>Explore, drive cars and complete missions.</p>
<button id="play">▶️ Play Game</button>
</div>
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.160.1/build/three.min.js"></script>

<script>
const scene=new THREE.Scene();
scene.background=new THREE.Color(0x99d5ff);
scene.fog=new THREE.FogExp2(0x99d5ff,.009);

const camera=new THREE.PerspectiveCamera(
65,innerWidth/innerHeight,.1,500);

const renderer=new THREE.WebGLRenderer({
antialias:true
});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));
document.body.appendChild(renderer.domElement);

const light=new THREE.HemisphereLight(
0xffffff,0x667755,2);
scene.add(light);

const sun=new THREE.DirectionalLight(0xffffff,2);
sun.position.set(40,80,30);
scene.add(sun);

const materials={};

function box(parent,c,x,y,z,w,h,d){
if(!materials[c]){
materials[c]=new THREE.MeshStandardMaterial({
color:c
});
}
const m=new THREE.Mesh(
new THREE.BoxGeometry(w,h,d),
materials[c]
);
m.position.set(x,y,z);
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
box(scene,0xffffff,p,.06,j,.15,.02,2);
box(scene,0xffffff,j,.07,p,2,.02,.15);
}
}

let seed=45;
function rand(){
seed=(seed*16807)%2147483647;
return(seed-1)/2147483646;
}

const colors=[
0xbca589,0x9aafc5,0xd1bbaa,
0x8795aa,0xc8a4a0
];

for(let i=-2;i<2;i++){
for(let j=-2;j<2;j++){
let x=i*40+20,z=j*40+20;

box(scene,0xaaaaaa,x,.08,z,29,.15,29);

for(let a of [-1,1]){
for(let b of [-1,1]){
let bx=x+a*7,bz=z+b*7;
let h=8+Math.floor(rand()*6)*2;
let c=colors[Math.floor(rand()*5)];

box(scene,c,bx,h/2,bz,10,h,10);
obstacles.push({x:bx,z:bz,w:10,d:10});

box(scene,0x555555,bx,h,bz,10.5,.4,10.5);

for(let y=2;y<h-1;y+=3){
for(let k=-3;k<=3;k+=3){
box(scene,0x48768e,bx+k,y,bz+5.03,1.5,1.4,.08);
box(scene,0x48768e,bx+5.03,y,bz+k,.08,1.4,1.5);
box(scene,0x48768e,bx+k,y,bz-5.03,1.5,1.4,.08);
box(scene,0x48768e,bx-5.03,y,bz+k,.08,1.4,1.5);
}
}
}
}
}
}

function person(color){
let g=new THREE.Group();
box(g,color,0,1.15,0,.65,.8,.4);
box(g,0xe4b48e,0,1.8,0,.45,.45,.45);
box(g,0x26364c,-.18,.45,0,.25,.8,.3);
box(g,0x26364c,.18,.45,0,.25,.8,.3);
box(g,color,-.45,1.1,0,.2,.7,.3);
box(g,color,.45,1.1,0,.2,.7,.3);
scene.add(g);
return g;
}

const player=person(0x2277ff);
player.position.set(0,0,5);

const people=[];

for(let i=0;i<15;i++){
let g=person(colors[i%5]);
let x=(Math.floor(rand()*5)-2)*40+4;
let z=-90+rand()*180;
g.position.set(x,0,z);
people.push({g,z,phase:rand()*6});
}

function makeCar(color,x,z,police=false){
let g=new THREE.Group();

box(g,color,0,.65,0,1.8,.7,3.5);
box(g,color,0,1.2,.15,1.5,.55,1.65);

box(g,0x34576d,0,1.25,-.7,1.35,.4,.08);
box(g,0x34576d,0,1.25,1,1.35,.4,.08);

for(let a of [-1,1]){
for(let b of [-1,1]){
box(g,0x111111,a*.91,.38,b*1.05,.22,.55,.65);
}
}

box(g,0xffeeaa,-.55,.7,-1.78,.45,.22,.08);
box(g,0xffeeaa,.55,.7,-1.78,.45,.22,.08);

if(police){
box(g,0xff0000,-.25,1.6,0,.45,.2,.35);
box(g,0x0066ff,.25,1.6,0,.45,.2,.35);
}

g.position.set(x,0,z);
scene.add(g);
return g;
}

const cars=[
makeCar(0xe73333,0,10),
makeCar(0x2277ff,40,18),
makeCar(0xffbb22,-40,-15)
];

const police=makeCar(0xeeeeee,-40,40,true);

let car=null;
let playing=false;
let level=1,money=0,wanted=0;
let angle=0,elapsed=0;
let running=false,night=false;
let target=0;

const keys={};

const targets=[
[0,-35],
[40,-40],
[-40,40],
[0,75],
[75,0]
];

const marker=new THREE.Group();

const ring=new THREE.Mesh(
new THREE.TorusGeometry(1.5,.18,10,32),
new THREE.MeshStandardMaterial({
color:0xffdd00,
emissive:0x886600
})
);

ring.rotation.x=Math.PI/2;
ring.position.y=.2;
marker.add(ring);

const beam=new THREE.Mesh(
new THREE.CylinderGeometry(.3,.8,3,16),
new THREE.MeshBasicMaterial({
color:0xffdd00,
transparent:true,
opacity:.4
})
);

beam.position.y=1.5;
marker.add(beam);
scene.add(marker);

function placeMarker(){
marker.position.set(
targets[target][0],0,targets[target][1]
);
}

placeMarker();

function hud(){
document.getElementById("level").textContent=level;
document.getElementById("money").textContent=money;
document.getElementById("mode").textContent=
car?"Driving":"Walking";

document.getElementById("stars").textContent=
"★".repeat(wanted)+"☆".repeat(5-wanted);
}

let messageTime=0;

function message(t){
document.getElementById("message").textContent=t;
messageTime=2;
}

function blocked(x,z,r){
if(Math.abs(x)>100||Math.abs(z)>100)return true;

return obstacles.some(o=>
Math.abs(x-o.x)<o.w/2+r&&
Math.abs(z-o.z)<o.d/2+r
);
}

function enter(){
if(!playing)return;

if(car){
let x=car.position.x+2.5;
let z=car.position.z;

if(blocked(x,z,.4))return;

player.position.set(x,0,z);
player.visible=true;
car=null;
}else{
let near=cars.find(c=>
c.position.distanceTo(player.position)<4
);

if(near){
car=near;
player.visible=false;
angle=car.rotation.y;
}else{
message("Move closer to a car");
return;
}
}

hud();
}

document.getElementById("enter").onclick=enter;

document.getElementById("run").onclick=()=>{
running=!running;
document.getElementById("run").textContent=
running?"🚶 Walk":"⚡ Run";
};

document.getElementById("day").onclick=()=>{
night=!night;

scene.background.setHex(
night?0x10152e:0x99d5ff
);

scene.fog.color.copy(scene.background);
sun.intensity=night?.35:2;
light.intensity=night?.7:2;

document.getElementById("day").textContent=
night?"☀️ Day":"🌙 Night";
};

document.getElementById("play").onclick=()=>{
playing=true;
document.getElementById("intro").style.display="none";
message("Mission started!");
};

const map={
ArrowUp:"w",
ArrowDown:"s",
ArrowLeft:"a",
ArrowRight:"d"
};

addEventListener("keydown",e=>{
let k=map[e.key]||e.key.toLowerCase();
if(map[e.key])e.preventDefault();
keys[k]=true;
if(k==="e"&&!e.repeat)enter();
});

addEventListener("keyup",e=>{
keys[map[e.key]||e.key.toLowerCase()]=false;
});

document.querySelectorAll("[data-key]").forEach(b=>{
b.onpointerdown=e=>{
e.preventDefault();
b.setPointerCapture(e.pointerId);
keys[b.dataset.key]=true;
};

b.onpointerup=b.onpointercancel=()=>{
keys[b.dataset.key]=false;
};
});

addEventListener("blur",()=>{
Object.keys(keys).forEach(k=>keys[k]=false);
});

const clock=new THREE.Clock();
const follow=new THREE.Vector3();

let policeTimer=0;

function tick(){
requestAnimationFrame(tick);

let dt=Math.min(clock.getDelta(),.05);

if(playing){
elapsed+=dt;

const obj=car||player;

let forward=(keys.w?1:0)-(keys.s?1:0);
let turn=(keys.a?1:0)-(keys.d?1:0);

if(car){
if(forward)angle+=turn*dt*1.8*forward;
}else{
angle+=turn*dt*2.7;
}

let speed=car?13:(running?7:4);

let x=obj.position.x-
Math.sin(angle)*forward*speed*dt;

let z=obj.position.z-
Math.cos(angle)*forward*speed*dt;

if(!blocked(x,z,car?1.4:.45)){
obj.position.x=x;
obj.position.z=z;
}

obj.rotation.y=angle;

if(obj.position.distanceTo(marker.position)<2.5){
money+=100;
level++;
target=(target+1)%targets.length;
placeMarker();
message("Mission complete! +$100");
hud();
}

for(let p of people){
p.g.position.z=p.z+
Math.sin(elapsed*.4+p.phase)*3;

p.g.rotation.y=
Math.cos(elapsed*.4+p.phase)>0?0:Math.PI;
}

let pz=80-((elapsed*3)%160);
police.position.set(40,0,pz);
police.rotation.y=0;

if(car&&forward&&speed>0){
if(police.position.distanceTo(car.position)<3){
wanted=Math.min(5,wanted+1);
hud();
}
}

policeTimer+=dt;
if(policeTimer>20){
policeTimer=0;
if(wanted>0)wanted--;
hud();
}

if(messageTime>0){
messageTime-=dt;
if(messageTime<=0){
document.getElementById("message").textContent="";
}
}
}

const obj=car||player;
let a=obj.rotation.y;

follow.set(
obj.position.x+Math.sin(a)*8,
5.5,
obj.position.z+Math.cos(a)*8
);

camera.position.lerp(follow,.12);

camera.lookAt(
obj.position.x-Math.sin(a)*3,
1.2,
obj.position.z-Math.cos(a)*3
);

marker.rotation.y+=dt;
renderer.render(scene,camera);
}

camera.position.set(0,6,14);
hud();
tick();

addEventListener("resize",()=>{
camera.aspect=innerWidth/innerHeight;
camera.updateProjectionMatrix();
renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
