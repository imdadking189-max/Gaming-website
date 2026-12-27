<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Mini GTA 3D</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#111;color:white;font-family:Arial}
canvas{display:block}
#hud{position:fixed;top:10px;left:10px;background:#18263bdd;padding:15px;border-radius:12px;line-height:1.6}
#stars{color:gold}
#intro{position:fixed;inset:0;display:grid;place-items:center;background:#101827ee;text-align:center}
#panel{background:#20314c;padding:25px;border-radius:20px}
h1{color:gold}
button{background:#245580;color:white;border:0;border-radius:10px;padding:12px;cursor:pointer;font-size:16px;touch-action:none}
#play{background:green}
#msg{position:fixed;top:25%;width:100%;text-align:center;color:gold;font-size:24px;pointer-events:none}
#controls{position:fixed;bottom:10px;left:10px;right:10px;display:flex;justify-content:space-between;align-items:end}
.pad{display:grid;grid-template-columns:repeat(3,45px);gap:5px}
.actions{display:flex;flex-direction:column;gap:5px}
</style>
</head>
<body>

<div id="hud">
<b>MINI GTA 3D</b><br>
Level: <span id="level">1</span><br>
Money: $<span id="money">0</span><br>
<span id="stars">☆☆☆☆☆</span><br>
Mode: <span id="mode">Walking</span><br>
Mission: Reach yellow marker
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
</div>
</div>

<div id="intro">
<div id="panel">
<h1>MINI GTA 3D</h1>
<p>Open World City</p>
<p>W A S D = Move</p>
<p>E = Enter / Exit vehicle</p>
<p>Shift = Run</p>
<p>N = Day / Night</p>
<button id="play">Play Game</button>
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
}

function person(c,x,z){
let g=new THREE.Group();
box(g,c,0,1.15,0,.65,.8,.4);
box(g,0xe4b48e,0,1.8,0,.45,.45,.45);
box(g,0x26364c,-.18,.45,0,.25,.8,.3);
box(g,0x26364c,.18,.45,0,.25,.8,.3);
box(g,c,-.45,1.1,0,.2,.7,.3);
box(g,c,.45,1.1,0,.2,.7,.3);
g.position.set(x,0,z);
scene.add(g);
return g;
}

const player=person(0x2277ff,0,5);
const people=[];

for(let i=0;i<15;i++){
let x=(Math.floor(rand()*5)-2)*40+4;
let z=-90+rand()*180;
people.push({g:person(colors[i%5],x,z),z,phase:rand()*6});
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
box(g,0xff0000,-.25,1.6,0,.45,.2,.35);
box(g,0x0066ff,.25,1.6,0,.45,.2,.35);
}
g.position.set(x,0,z);
scene.add(g);
return g;
}

const cars=[
vehicle(0xe73333,0,10),
vehicle(0x2277ff,40,18),
vehicle(0xffbb22,-40,-15),
vehicle(0x22cc88,0,-20,true),
vehicle(0xdd55aa,40,-20,true)
];

const police=vehicle(0xffffff,-40,40,false,true);

let car=null,playing=false,night=false,running=false;
let level=1,money=0,wanted=0,angle=0,elapsed=0;
let target=0,msgTime=0,policeTimer=0;
const keys={};
const targets=[[0,-35],[40,-40],[-40,40],[0,75],[75,0]];

const marker=new THREE.Group();
const ring=new THREE.Mesh(
new THREE.TorusGeometry(1.5,.18,10,32),
new THREE.MeshStandardMaterial({color:0xffdd00,emissive:0x886600})
);
ring.rotation.x=Math.PI/2;
ring.position.y=.2;
marker.add(ring);

const beam=new THREE.Mesh(
new THREE.CylinderGeometry(.3,.8,3,16),
new THREE.MeshBasicMaterial({color:0xffdd00,transparent:true,opacity:.4})
);
beam.position.y=1.5;
marker.add(beam);
scene.add(marker);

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

function message(t){
$("msg").textContent=t;
msgTime=2;
}

function blocked(x,z,r){
if(Math.abs(x)>100||Math.abs(z)>100)return true;
return obstacles.some(o=>
Math.abs(x-o.x)<o.w/2+r&&Math.abs(z-o.z)<o.d/2+r);
}

function enter(){
if(!playing)return;
if(car){
let x=car.position.x+2.5,z=car.position.z;
if(blocked(x,z,.4))return;
player.position.set(x,0,z);
player.visible=true;
car=null;
}else{
let near=cars.find(c=>c.position.distanceTo(player.position)<4);
if(!near){message("Move closer to a car or bike");return;}
car=near;
player.visible=false;
angle=car.rotation.y;
}
hud();
}

$("enter").onclick=enter;
$("run").onclick=()=>{
running=!running;
$("run").textContent=running?"Walk":"Run";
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
playing=true;
$("intro").style.display="none";
message("Mission started!");
};

const map={ArrowUp:"w",ArrowDown:"s",ArrowLeft:"a",ArrowRight:"d"};

addEventListener("keydown",e=>{
let k=map[e.key]||e.key.toLowerCase();
if(map[e.key])e.preventDefault();
keys[k]=true;
if(k==="e"&&!e.repeat)enter();
if(k==="n"&&!e.repeat)dayNight();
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

let speed=car?13:((running||keys.shift)?7:4);
let x=obj.position.x-Math.sin(angle)*forward*speed*dt;
let z=obj.position.z-Math.cos(angle)*forward*speed*dt;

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
p.g.position.z=p.z+Math.sin(elapsed*.4+p.phase)*3;
p.g.rotation.y=Math.cos(elapsed*.4+p.phase)>0?0:Math.PI;
}

police.position.set(40,0,80-(elapsed*3)%160);
policeTimer+=dt;
if(policeTimer>20){
policeTimer=0;
if(wanted>0)wanted--;
hud();
}

if(msgTime>0){
msgTime-=dt;
if(msgTime<=0)$("msg").textContent="";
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
