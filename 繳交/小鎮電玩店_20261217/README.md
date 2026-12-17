---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://sakura950421.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://sakura950421.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/sakura950421/20261217
📝 **HackMD 筆記**：https://hackmd.io/community/@sakura950421?utm_source=overview&utm_medium=team-switcher
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 15:03:31

:::success
```tex!
場地擴大4倍，然後npc會在路上到處亂走，靠近npc按q可以觸發對話，他會隨機教一個數學小知識。或是說一個其他npc的小秘密，然後可以進去npc的家，裡面就是簡單客廳這樣，沒啥功能哈哈。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/17 15:23:10

:::success
```tex!
場地擴大4倍，然後npc會在路上到處亂走，靠近npc按q可以觸發對話，他會隨機教一個數學小知識。或是說一個其他npc的小秘密，然後可以進去npc的家，裡面就是簡單客廳這樣，沒啥功能哈哈。啊我想到了，去它們房間可以玩小遊戲，像是俄羅斯方塊，或是3*3拼圖，或是......貪食蛇，還有翻翻樂，配對，散佈在不同房間，然後觸發條件都是房間桌上的遊戲機，然後點按遊戲機，被吸進遊戲裡\，讓人加入互動這樣

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>森之小鎮｜森林電玩店</title>
<!-- 使用老師提供的本機 three.js，不連接 CDN -->
<script type="importmap">{"imports":{"three":"./lib/three.module.js"}}</script>
<style>
  /* 全螢幕場景與基本介面 */
  * { box-sizing: border-box; }
  body { margin:0; overflow:hidden; background:#b7d6ba; font-family:system-ui,sans-serif; touch-action:none; }
  #world { position:fixed; inset:0; width:100%; height:100%; display:block; }
  #title, #hint, #banner { position:fixed; z-index:2; color:#fff9e8; background:#294739e8; border:1px solid #e5d5a78c; box-shadow:0 4px 16px #182a2830; border-radius:16px; pointer-events:none; }
  #title { top:14px; left:14px; padding:10px 16px; font-weight:bold; letter-spacing:2px; }
  #title small { display:block; font-size:11px; font-weight:normal; letter-spacing:1px; color:#e9d9ac; }
  #hint { bottom:24px; left:50%; transform:translateX(-50%); text-align:center; padding:12px 20px; width:max-content; max-width:90vw; font-size:15px; }
  #banner { top:18px; left:50%; transform:translateX(-50%); padding:13px 24px; background:#795329f5; color:#fff4ce; font-weight:bold; text-align:center; }
  /* 黑幕與遊戲 iframe：進出店時交替顯示 */
  #fade { position:fixed; inset:0; z-index:5; background:#111b16; opacity:0; pointer-events:none; }
  #gameFrame { position:fixed; inset:0; z-index:4; width:100%; height:100%; border:0; background:#111; }
  [hidden] { display:none !important; }
  /* 手機方向鍵與開門按鈕 */
  #controls { display:none; position:fixed; inset:0; z-index:3; pointer-events:none; }
  #pad { position:absolute; left:16px; bottom:max(18px, env(safe-area-inset-bottom)); display:grid; grid-template-columns:repeat(3,54px); grid-template-rows:repeat(2,54px); gap:5px; }
  button { pointer-events:auto; touch-action:none; user-select:none; -webkit-user-select:none; color:#fff9e8; background:#344e40db; border:2px solid #f0e4b9; border-radius:16px; font-size:23px; font-weight:bold; }
  button:active { background:#a17d45; }
  #up { grid-column:2; } #left { grid-column:1; grid-row:2; } #down { grid-column:2; grid-row:2; } #right { grid-column:3; grid-row:2; }
  #open { position:absolute; right:20px; bottom:max(24px, env(safe-area-inset-bottom)); border-radius:50%; width:76px; height:76px; line-height:1; }
  #open small, #talk small { display:block; font-size:11px; margin-top:4px; }
  #talk { position:absolute; right:106px; bottom:max(24px, env(safe-area-inset-bottom)); border-radius:50%; width:70px; height:70px; line-height:1; }
  /* NPC 對話視窗：按 Q 或點擊按鈕即可關閉 */
  #dialogue { position:fixed; z-index:4; left:50%; bottom:85px; transform:translateX(-50%); width:min(540px,92vw); padding:18px 22px; background:#fff5dc; border:3px solid #8a6745; border-radius:20px; color:#493c2e; box-shadow:0 8px 28px #283b3760; }
  #speaker { font-weight:bold; color:#446747; font-size:19px; }
  #dialogueText { line-height:1.75; margin:10px 0 15px; }
  #closeTalk { font-size:14px; padding:8px 16px; display:block; margin-left:auto; }
  @media (pointer:coarse), (max-width:800px) { #dialogue { bottom:155px; } #talk { width:60px;height:60px;right:100px; } }
  @media (max-width:370px) { #talk { right:26px;bottom:105px; } }
  @media (pointer:coarse), (max-width:800px) {
    #controls { display:block; }
    #title { top:8px; left:8px; padding:6px 10px; font-size:13px; }
    #hint { top:72px; bottom:auto; font-size:13px; padding:8px 12px; }
    #banner { top:115px; max-width:90vw; width:max-content; font-size:14px; }
  }
  /* 桌上遊戲：全螢幕遊戲畫面與吸入轉場 */
  #miniPortal { position:fixed; inset:0; z-index:6; pointer-events:none; opacity:0; background:radial-gradient(circle at var(--px,50%) var(--py,50%), #fff9cd 0%, #b9e7cd 18%, #42665e 55%, #172d27 100%); }
  #miniPortal.swallow { animation:swallow .68s ease-in both; }
  @keyframes swallow { 0%{opacity:0;clip-path:circle(0% at var(--px,50%) var(--py,50%))} 65%{opacity:1} 100%{opacity:1;clip-path:circle(150% at var(--px,50%) var(--py,50%))} }
  #miniPortal.release {animation:release .38s ease-out both;}
  @keyframes release {from{opacity:1}to{opacity:0}}
  #miniGame {position:fixed;inset:0;z-index:5;overflow:auto;touch-action:pan-y;background:#e5ebd6;color:#344739;padding:12px;display:flex;justify-content:center;align-items:safe center;}
  #miniPanel {width:min(600px,100%);background:#fff8e7;border:2px solid #ad996e;border-radius:22px;padding:clamp(12px,3vw,24px);box-shadow:0 12px 36px #30493830;text-align:center;margin:auto;}
  #miniHeader {display:flex;justify-content:space-between;align-items:center;gap:8px;text-align:left;}
  #miniTitle {font-size:clamp(19px,4vw,26px);margin:0;} #miniOwner{font-size:12px;color:#6b795d;}
  #miniGame button {font-size:15px;padding:8px 12px;min-height:40px;cursor:pointer;}
  #miniGame button:disabled {opacity:.65;cursor:default;} #miniGame button:focus-visible {outline:3px solid #c18b38;outline-offset:2px;}
  #miniHelp {font-size:14px;line-height:1.5;margin:10px 0;} #miniStatus {font-weight:bold;min-height:24px;margin:8px 0;}
  #miniCanvas {display:block;margin:auto;width:auto;max-width:100%;height:auto;max-height:min(47vh,420px);background:#243e37;border:5px solid #a08b63;border-radius:12px;object-fit:contain;}
  #miniBoard {margin:8px auto;display:grid;gap:7px;width:min(100%,310px);}
  #miniBoard button {aspect-ratio:1;min-width:0;font-size:clamp(20px,5vw,34px);padding:0;background:#6b8a6c;border:2px solid #c0d2a3;}
  #miniBoard button.empty {background:#e5ddc4;border:2px dashed #b4a786;}
  #miniBoard button.revealed {background:#f4db9c;color:#443d29;opacity:1;}
  #miniBoard button.matched {background:#c4ddb0;color:#344739;opacity:1;}
  #miniBoard.pairs {width:min(100%,440px);grid-template-columns:1fr 1fr;}
  #miniBoard.pairs button {aspect-ratio:auto;min-height:52px;font-size:17px;padding:4px;}
  #miniBoard button.selected {outline:3px solid #e19a3e;outline-offset:1px;background:#f6dca0;color:#443d29;}
  #miniPad {display:flex;justify-content:center;gap:6px;flex-wrap:wrap;margin-top:10px;} #miniPad button{min-width:48px;}
  #miniRestart {margin-top:10px;background:#8b6946;}
  #world.machine-hover {cursor:pointer;}
  @media (max-height:480px) {#miniCanvas{max-height:42vh;} #miniPanel{padding:8px;} #miniBoard{width:min(100%,220px);} }
</style>
</head>
<body>
<!-- 小鎮的畫布由 three.js 建立；其餘是遊戲提示與操作介面 -->
<div id="title">森之小鎮<small>WOODLAND ARCADE</small></div>
<div id="hint">↑↓ 前進／後退　←→ 轉向　E 開門　Q 聊天</div>
<div id="banner" role="status" hidden></div>
<div id="dialogue" role="dialog" aria-label="居民對話" hidden>
  <div id="speaker"></div><div id="dialogueText"></div><button id="closeTalk">結束對話（Q）</button>
</div>
<div id="controls">
  <div id="pad"><button id="up" aria-label="前進">↑</button><button id="left" aria-label="左轉">←</button><button id="down" aria-label="後退">↓</button><button id="right" aria-label="右轉">→</button></div>
  <button id="talk" aria-label="聊天">Q<small>聊天</small></button>
  <button id="open" aria-label="開門">E<small>開門</small></button>
</div>
<iframe id="gameFrame" title="角色闖關測驗" hidden></iframe>
<div id="fade"></div>
<!-- 居民桌上遊戲，獨立於老師原本的 p5.js iframe -->
<div id="miniGame" role="dialog" aria-modal="true" aria-labelledby="miniTitle" hidden>
  <div id="miniPanel" tabindex="-1">
    <div id="miniHeader"><div><div id="miniOwner"></div><h2 id="miniTitle"></h2></div><button id="miniBack">回到客廳 ✕</button></div>
    <p id="miniHelp"></p><div id="miniStatus" role="status" aria-live="polite"></div>
    <canvas id="miniCanvas" width="300" height="300" aria-label="小遊戲畫布" hidden></canvas>
    <div id="miniBoard" hidden></div><div id="miniPad" hidden></div>
    <button id="miniRestart">重新開始</button>
  </div>
</div>
<div id="miniPortal" hidden></div>

<script type="module">
import * as THREE from 'three';

// ===== 1. 建立場景、相機、光線與繪圖器 =====
const scene = new THREE.Scene();
scene.background = new THREE.Color(0xc0dfcd);
scene.fog = new THREE.Fog(0xc0dfcd, 37, 105);
const camera = new THREE.PerspectiveCamera(65, innerWidth / innerHeight, 0.1, 160);
const renderer = new THREE.WebGLRenderer({ antialias:true });
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio, 1.75));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.domElement.id = 'world';
document.body.prepend(renderer.domElement);
scene.add(new THREE.HemisphereLight(0xfff3d2, 0x607b52, 2.0));
const sun = new THREE.DirectionalLight(0xffe4b6, 2.3);
sun.position.set(-12, 23, 15);
sun.castShadow = true;
sun.shadow.mapSize.set(2048, 2048);
Object.assign(sun.shadow.camera, { left:-24, right:24, top:24, bottom:-24, near:0.5, far:70 });
sun.shadow.bias = -0.0005;
scene.add(sun, sun.target);

// ===== 2. 幾何物件工具：所有物件都使用內建幾何 =====
const materials = new Map();
function mat(color) {
  if (!materials.has(color)) materials.set(color, new THREE.MeshStandardMaterial({color, roughness:0.88}));
  return materials.get(color);
}
function mesh(parent, geometry, color, x, y, z) {
  const m = new THREE.Mesh(geometry, mat(color));
  m.position.set(x,y,z); m.castShadow = true; m.receiveShadow = true;
  parent.add(m); return m;
}
// 相同尺寸的幾何共用資料，減少手機記憶體用量
const geometries=new Map();
function geo(key,make){if(!geometries.has(key))geometries.set(key,make());return geometries.get(key);}
function box(p,w,h,d,c,x,y,z) { return mesh(p,geo(`box:${w}:${h}:${d}`,()=>new THREE.BoxGeometry(w,h,d)),c,x,y,z); }
function ball(p,r,c,x,y,z,sx=1,sy=1,sz=1) {
  const m=mesh(p,geo(`ball:${r}`,()=>new THREE.SphereGeometry(r,12,9)),c,x,y,z); m.scale.set(sx,sy,sz); return m;
}
function cylinder(p,rt,rb,h,c,x,y,z,n=12) { return mesh(p,geo(`cyl:${rt}:${rb}:${h}:${n}`,()=>new THREE.CylinderGeometry(rt,rb,h,n)),c,x,y,z); }
function group(p,x=0,y=0,z=0) { const g=new THREE.Group(); g.position.set(x,y,z); p.add(g); return g; }
// 把樹枝或樹根做成連接兩個座標的圓柱體
function branch(p,a,b,r,c) {
  const A=new THREE.Vector3(...a), B=new THREE.Vector3(...b), d=B.clone().sub(A);
  const m=cylinder(p,r*0.68,r,d.length(),c,0,0,0);
  m.position.copy(A.clone().add(B).multiplyScalar(0.5));
  m.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0),d.normalize()); return m;
}
// 障礙物用矩形或圓形記錄，移動時檢查主角是否撞到它們
const obstacles=[];
function rectHit(x,z,w,d) { obstacles.push({x,z,w,d}); }
function roundHit(x,z,r) { obstacles.push({x,z,r}); }
let seed=248;
function rand() { seed=(seed*1664525+1013904223)>>>0; return seed/4294967296; }

// ===== 3. 80×80 草地（面積為原本四倍）、道路與自然裝飾 =====
const TOWN_SIZE=80, TOWN_HALF=TOWN_SIZE/2;
box(scene,TOWN_SIZE,0.5,TOWN_SIZE,0x89ad65,0,-0.28,0);
box(scene,4.2,0.035,79.7,0xcdb68a,0,0.005,0);
box(scene,79.7,0.035,4.2,0xcdb68a,0,0.008,0);
// 新增環狀小路，讓居民能繞著森林散步，庭院也能連接道路
for(const z of [-10,23]) box(scene,58,0.035,3.0,0xcdb68a,0,.012,z);
for(const x of [-28,28]) box(scene,3.0,.035,33,0xcdb68a,x,.012,6.5);
for(const x of [-18,18]) {
  box(scene,1.65,.035,4,0xcdb68a,x,.015,-11.8);
  box(scene,1.65,.035,5,0xcdb68a,x,.015,21);
}
// 森林外圍使用較深色草地，讓小鎮看起來被森林包圍
box(scene,160,0.25,160,0x769b63,0,-0.67,0);
const greens=[0x6d9659,0x82aa64,0x507e4e,0xa0b96b];
function tree(x,z,s=1,solid=true) {
  const g=group(scene,x,0,z); g.scale.setScalar(s);
  cylinder(g,0.23,0.46,3.6,0x765039,0,1.8,0,9);
  for(let i=0;i<4;i++) {
    const a=i*Math.PI/2+0.4;
    branch(g,[0,0.36,0],[Math.cos(a)*0.85,0.08,Math.sin(a)*0.85],0.20,0x765039);
  }
  ball(g,1.38,greens[0],0,3.8,0,1,1.2,1);
  ball(g,1.12,greens[1],0.8,3.45,0.25);
  ball(g,1.0,greens[2],-0.7,3.35,-0.4);
  ball(g,0.92,greens[3],-0.3,4.55,0.2);
  if(solid) roundHit(x,z,0.46*s);
  else g.traverse(o=>{if(o.isMesh)o.castShadow=false;});
}
// 小鎮四周排列樹木，保留中央道路與房子入口
for(let i=-37;i<=37;i+=4.1) {
  if(Math.abs(i)>3) { tree(i,-38,0.8+rand()*0.6); tree(i,38,0.8+rand()*0.5); tree(-38,i,0.85+rand()*0.6); tree(38,i,0.85+rand()*0.6); }
}
for(let i=0;i<40;i++) { const a=i*Math.PI*2/40; tree(Math.cos(a)*57,Math.sin(a)*57,1.1+rand()*0.9,false); }
// 內部疏林避開道路、四戶住宅及電玩店的範圍
for(let i=0;i<65;i++) {
  const x=rand()*70-35,z=rand()*70-35;
  if(Math.abs(x)<6 || Math.abs(z)<4 || Math.abs(z+10)<3 || Math.abs(z-23)<3 || Math.abs(Math.abs(x)-28)<3) continue;
  if(Math.abs(Math.abs(x)-18)<7 && (Math.abs(z+16)<9 || Math.abs(z-16)<9)) continue;
  if(obstacles.some(o=>Math.hypot(x-o.x,z-o.z)<3.5))continue;
  tree(x,z,.8+rand()*.75);
}
// 草叢與小花只放在路旁，不妨礙玩家行走
for(let i=0;i<220;i++) {
  const x=rand()*74-37,z=rand()*74-37;
  if(Math.abs(x)<5 || Math.abs(z)<2.7 || Math.abs(z+10)<2.2 || Math.abs(z-23)<2.2 || Math.abs(Math.abs(x)-28)<2.2) continue;
  if(Math.abs(Math.abs(x)-18)<5 && (Math.abs(z+16)<7 || Math.abs(z-16)<7))continue;
  const g=group(scene,x,0,z);
  for(let j=0;j<3;j++) { const m=ball(g,0.16,greens[j],(j-1)*0.13,0.14,0,0.55,1.7,0.55); m.rotation.z=(j-1)*0.3; }
  if(i%3===0) { cylinder(g,.025,.025,.28,0x638b4b,0,.14,.13,6); ball(g,.11,i%2?0xffe2a1:0xf2b9bd,0,.32,.13,1,.65,1); }
  g.traverse(o=>{if(o.isMesh)o.castShadow=false;}); // 小草不投影，降低手機負擔
}

// ===== 4. 用 CanvasTexture 製作木製招牌，不載入圖片或字型 =====
function sign(p,text,w,h,x,y,z) {
  const canvas=document.createElement('canvas'); canvas.width=768; canvas.height=256;
  const ctx=canvas.getContext('2d');
  ctx.fillStyle='#67432b'; ctx.fillRect(0,0,768,256);
  ctx.strokeStyle='#e2c48e'; ctx.lineWidth=12; ctx.strokeRect(12,12,744,232);
  ctx.fillStyle='#fff1c4'; ctx.font='bold 76px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
  ctx.fillText(text,384,128,710);
  const texture=new THREE.CanvasTexture(canvas); texture.colorSpace=THREE.SRGBColorSpace;
  box(p,w+0.12,h+0.12,0.12,0x62452d,x,y,z-0.07);
  const m=new THREE.Mesh(new THREE.PlaneGeometry(w,h),new THREE.MeshBasicMaterial({map:texture}));
  m.position.set(x,y,z); p.add(m);
}
// 樹根桌椅：樹樁作座位，分岔樹根作桌腳
function rootFurniture(p,x,z) {
  const g=group(p,x,0,z);
  cylinder(g,.22,.36,.65,0x765039,0,.32,0);
  for(let i=0;i<4;i++) { const a=i*Math.PI/2; branch(g,[0,.4,0],[Math.cos(a)*.48,.08,Math.sin(a)*.48],.12,0x765039); }
  cylinder(g,.66,.72,.16,0xc69b62,0,.72,0);
  cylinder(g,.54,.54,.012,0xe0bc81,0,.808,0);
  for(const s of [-1,1]) { cylinder(g,.28,.38,.38,0x855d3b,s*1.04,.19,0); cylinder(g,.35,.35,.08,0xd6ad74,s*1.04,.42,0); }
}
// 庭院由矮木樁、石子步道和樹根家具組成，中央保持開放
function yard(p) {
  box(p,7.5,.025,3.0,0x9cbd76,0,.026,4.15);
  for(let i=0;i<6;i++) { const z=2.6+i*.55; ball(p,.31,0xd4c9a6,0,.065,z,.95,.18,.72); }
  for(const side of [-1,1]) for(let i=0;i<5;i++) {
    cylinder(p,.09,.13,.42,0xa77a49,side*3.65,.21,2.7+i*.65,7);
  }
  rootFurniture(p,2.1,4.25);
}
// 木屋使用不同屋頂顏色、木條牆、窗戶與屋簷
function cottage(x,z,color,name) {
  const g=group(scene,x,0,z);
  box(g,5.2,.24,4.4,0x9c784f,0,.12,0);
  // 四面牆分開製作，正面中間留出真正的門洞
  box(g,4.8,2.65,.18,0xc79c67,0,1.55,-1.91);
  for(const side of [-1,1]) {
    box(g,.18,2.65,4,0xc79c67,side*2.31,1.55,0);
    box(g,1.8,2.65,.18,0xc79c67,side*1.5,1.55,1.91);
    for(let i=0;i<7;i++)box(g,1.8,.065,.06,0xa97b4e,side*1.5,.45+i*.35,2.02);
  }
  box(g,1.2,.7,.18,0xc79c67,0,2.51,1.91);
  for(const s of [-1,1]) {
    box(g,.18,2.7,.22,0x765039,s*2.3,1.55,2.05);
    const roof=box(g,3.05,.23,4.8,color,s*1.28,3.32,0); roof.rotation.z=-s*.43;
    box(g,1.02,1.02,.13,0x815a38,s*1.53,1.73,2.06);
    box(g,.78,.78,.15,0xf4d68d,s*1.53,1.73,2.13);
    box(g,.065,.78,.17,0x815a38,s*1.53,1.73,2.14);
    box(g,.78,.065,.17,0x815a38,s*1.53,1.73,2.14);
  }
  // 三角形山牆填補屋頂下面的空隙
  const shape=new THREE.Shape(); shape.moveTo(-2.4,2.86); shape.lineTo(0,3.96); shape.lineTo(2.4,2.86); shape.closePath();
  mesh(g,new THREE.ExtrudeGeometry(shape,{depth:4,bevelEnabled:false}),0xc79c67,0,0,-2);
  const pivot=group(g,-.55,.24,2.1);
  box(pivot,1.1,1.9,.15,0x765039,.55,.95,0);
  ball(pivot,.065,0xe9ca85,.89,.95,.12);
  sign(g,name,2.45,.67,0,2.7,2.2);
  yard(g); rectHit(x,z,5.2,4.4);
  return {g,pivot,name,color,x,z,doorZ:z+2.1};
}
const rabbitHome=cottage(-18,-16,0x9c6552,'兔兔之家');
const foxHome=cottage(18,-16,0x648b85,'狐狸之家');
const bearHome=cottage(-18,16,0xc29a57,'小熊之家');
// 貓頭鷹家改成落地樹屋，方便主角從庭院直接走進客廳
const owlHome=cottage(18,16,0x77965c,'貓頭鷹樹屋');
const owlTree=group(owlHome.g,-2.1,0,-1.3);
cylinder(owlTree,.42,.65,4.5,0x79543a,0,2.25,0);
ball(owlTree,1.6,0x77965c,0,4.65,0,1.3,.9,1.1);
ball(owlTree,1.25,0x96b66b,-.7,5.3,.3);
const homes=[rabbitHome,foxHome,bearHome,owlHome];

// ===== 5. 最大棵巨樹：電玩店、實際門洞和門的轉軸 =====
const shop=group(scene,0,0,-18);
const bark=0x795038, R=3.3, gap=.29;
// 圓柱側面留一個缺口，門打開後可以看見真正的入口
mesh(shop,new THREE.CylinderGeometry(R,R,5.5,36,1,true,gap,Math.PI*2-2*gap),bark,0,2.75,0);
cylinder(shop,R,R,.15,0xb99462,0,.075,0,36);
cylinder(shop,R,R,.18,0x80573c,0,5.4,0,36);
// 門口前方的牆、門框與上方招牌
const doorZ=R*Math.cos(gap), half=R*Math.sin(gap);
box(shop,2*half,2.95,.18,bark,0,4.02,doorZ);
for(const s of [-1,1]) box(shop,.18,2.65,.25,0xb48a56,s*half,1.325,doorZ+.03);
box(shop,2*half+.22,.19,.25,0xb48a56,0,2.6,doorZ+.03);
// pivot 放在門的左邊，所以轉動的是門邊，而不是門中心
const doorPivot=group(shop,-half+.08,.10,doorZ+.07);
const doorWidth=2*half-.16;
box(doorPivot,doorWidth,2.42,.12,0xa36c3e,doorWidth/2,1.21,0);
for(let i=1;i<=4;i++) box(doorPivot,.035,2.38,.025,0x775032,doorWidth*i/5,1.21,.07);
box(doorPivot,doorWidth,.12,.08,0xc59a5f,doorWidth/2,1.84,.085);
ball(doorPivot,.09,0xf2d18c,doorWidth-.23,1.12,.14);
sign(shop,'GAME 電玩店',3.7,1.13,0,3.43,doorZ+.24);
// 門旁的兩扇發光窗戶與巨樹的根、枝幹
for(const s of [-1,1]) {
  const w=group(shop,s*1.98,2.0,2.63); w.rotation.y=s*.65;
  box(w,1.08,1.18,.15,0x573d29,0,0,0);
  box(w,.84,.94,.17,0xf6dc96,0,0,.08);
  box(w,.075,.94,.2,0x795038,0,0,.1); box(w,.84,.075,.2,0x795038,0,0,.1);
}
for(let i=0;i<9;i++) {
  const a=i*Math.PI*2/9+.35;
  if(Math.cos(a)>.78) continue;
  branch(shop,[Math.sin(a)*2.4,.78,Math.cos(a)*2.4],[Math.sin(a)*4.35,.08,Math.cos(a)*4.35],.48,bark);
}
for(const s of [-1,1]) branch(shop,[s*1.9,4.4,0],[s*4.2,6.65,-.1],.61,bark);
cylinder(shop,1.15,2.0,3.3,bark,0,6.6,0);
ball(shop,3.6,0x638e50,0,8.05,0,1.27,.86,1.1);
ball(shop,2.5,0x89aa60,-3.05,7.15,.15,1.1,.9,1);
ball(shop,2.7,0x779e58,3.05,7.35,-.35,1.1,.9,1);
ball(shop,2.8,0xa1b96b,0,9.4,-.35,1,.85,1);
rootFurniture(shop,4.8,3.8);
roundHit(0,-18,R);
const doorWorldZ=shop.position.z+doorZ;
const entrance=new THREE.Vector3(0,0,doorWorldZ+.72);

// ===== 6. 小動物 NPC：兔子、狐狸、小熊、貓頭鷹 =====
function animal(x,z,kind,color) {
  const g=group(scene,x,0,z); g.rotation.y=-.25;
  const body=group(g); ball(body,.43,color,0,.51,0,.9,1.08,.8);
  ball(body,.39,color,0,1.08,.035,1,1,.9);
  ball(body,.24,0xf3e0c3,0,.47,.31,.85,1,.38);
  for(const s of [-1,1]) {
    ball(body,.15,color,s*.34,.53,.02,.75,1.35,.85);
    ball(body,.16,color,s*.17,.12,.12,1,.62,1.2);
    ball(body,.045,0x382f29,s*.14,1.12,.36);
    if(kind==='rabbit') { ball(body,.15,color,s*.19,1.56,0,.78,2.25,.65); ball(body,.09,0xe8b2b2,s*.19,1.56,.09,.78,2.3,.45); }
    else if(kind==='fox' || kind==='owl') { const e=mesh(body,new THREE.ConeGeometry(.18,.42,4),color,s*.23,1.48,0); e.rotation.y=Math.PI/4; }
    else ball(body,.16,color,s*.27,1.4,0);
  }
  ball(body,.065,0x704e3a,0,1.0,.39,1,.65,.7);
  if(kind==='fox') { ball(body,.24,0xf4e0c5,0,.95,.27,1,.58,.65); ball(body,.05,0x49382f,0,1,.44); const tail=ball(body,.25,color,.38,.43,-.32,.75,.8,1.85); tail.rotation.y=-.8; }
  if(kind==='rabbit') ball(body,.17,0xfff1dd,0,.35,-.38);
  if(kind==='owl') { for(const s of [-1,1]) { ball(body,.17,0xf3dbab,s*.15,1.12,.31,1,1,.4); ball(body,.065,0x302b25,s*.15,1.12,.39); } ball(body,.07,0xd59b49,0,1.0,.43); }
  return {g,body,phase:rand()*6.28};
}
const animals=[animal(0,0,'rabbit',0xece0ca),animal(18,-10,'fox',0xd89150),animal(-18,23,'bear',0xa47952),animal(18,23,'owl',0x9b8060)];
const animalNames=['兔兔','狐狸','小熊','貓頭鷹'];
// 每位居民都有自己的祕密；數學知識則從共同題庫隨機選擇
const secrets=[
  ['狐狸每天偷偷數自己的尾巴有幾根毛，數到一半就睡著了。','小熊把最喜歡的蜂蜜藏在沙發底下，假裝自己沒有零食。'],
  ['兔兔練習乘法時會拿胡蘿蔔當教具，結果答案還沒算完就吃光了。','貓頭鷹明明是夜行動物，卻常常在午餐時間打瞌睡。'],
  ['狐狸說自己很聰明，其實有時候會把左右方向弄反。','兔兔收藏了好多漂亮的小石頭，每顆都有自己的名字。'],
  ['小熊每次打掃客廳，都會先在沙發上休息半小時。','狐狸正在偷偷練習做餅乾，想送給大家當禮物。']
];
const mathFacts=[
  '偶數是能被 2 整除的整數，例如 0、2、4、6。',
  '質數是大於 1，且正因數只有 1 和自己的整數，例如 2、3、5、7。',
  '長方形的面積等於長乘以寬；如果長 6、寬 4，面積就是 24。',
  '平面上，三角形的三個內角加起來是 180 度。',
  '分數 1/2 和 2/4 的大小一樣，因為分子分母同時乘以 2，分數的值不變。',
  '圓周率約等於 3.14159，是圓周長除以直徑的比值。',
  '平均數是把所有數字加起來，再除以數字的個數。',
  '乘法有交換律，例如 3×5 和 5×3 都等於 15。',
  '機率為 0 代表不可能，為 1 代表必然；公平硬幣正面朝上的機率是 1/2。',
  '正方形的周長是邊長乘以 4，面積是邊長乘以自己。',
  '直角三角形的兩股平方和等於斜邊的平方，例如 3²+4²=5²。',
  '負數乘以負數會得到正數，例如 (-3)×(-2)=6。'
];
// 道路節點：居民每到一個路口，就隨機選擇相鄰的下一個路口
const roadNodes=[];
for(const z of [-10,0,23])for(const x of [-28,-18,0,18,28])roadNodes.push({x,z,links:[]});
for(const a of roadNodes)for(const b of roadNodes){
  if(a===b)continue;
  const horizontal=a.z===b.z&& !roadNodes.some(n=>n.z===a.z&&n.x>Math.min(a.x,b.x)&&n.x<Math.max(a.x,b.x));
  const vertical=a.x===b.x&&[-28,0,28].includes(a.x)&&!roadNodes.some(n=>n.x===a.x&&n.z>Math.min(a.z,b.z)&&n.z<Math.max(a.z,b.z));
  if(horizontal||vertical)a.links.push(b);
}
animals.forEach((a,i)=>{
  a.name=animalNames[i];a.home=homes[i];a.secrets=secrets[i];a.node=roadNodes.find(n=>n.x===a.g.position.x&&n.z===a.g.position.z);
  a.next=null;a.previous=null;a.pause=i*.7;a.speed=1.45+i*.12;a.lastText='';
});
let talkingAnimal=null;
function updateAnimals(dt){
  for(const a of animals){
    if(a===talkingAnimal){a.body.position.y=0;continue;}
    if(a.pause>0){a.pause-=dt;a.body.position.y=Math.sin(a.phase+=dt*2)*.025;continue;}
    if(!a.next){const choices=a.node.links.filter(n=>n!==a.previous);const options=choices.length?choices:a.node.links;a.next=options[Math.floor(Math.random()*options.length)];}
    const dx=a.next.x-a.g.position.x,dz=a.next.z-a.g.position.z,dist=Math.hypot(dx,dz),step=a.speed*dt;
    if(dist<=step){a.g.position.set(a.next.x,0,a.next.z);a.previous=a.node;a.node=a.next;a.next=null;a.pause=Math.random()*2+.2;}
    else {a.g.position.x+=dx/dist*step;a.g.position.z+=dz/dist*step;a.g.rotation.y=lerpYaw(a.g.rotation.y,Math.atan2(dx,dz),Math.min(1,dt*8));}
    // 用小幅度跳步和左右擺動表現動物走路
    a.phase+=dt*9;a.body.position.y=Math.abs(Math.sin(a.phase))*.10;a.body.rotation.z=Math.sin(a.phase)*.065;
  }
}
function nearestAnimal(){
  if(state!=='town')return null;
  return animals.map(a=>({a,d:Math.hypot(a.g.position.x-hero.position.x,a.g.position.z-hero.position.z)})).filter(o=>o.d<=2.5).sort((a,b)=>a.d-b.d)[0]?.a||null;
}
function toggleTalk(){
  if(talkingAnimal){closeTalk();return;}
  const a=nearestAnimal();if(!a)return;
  clearInput();talkingAnimal=a;a.g.rotation.y=Math.atan2(hero.position.x-a.g.position.x,hero.position.z-a.g.position.z);
  a.body.rotation.z=0;
  const pool=Math.random()<.65?mathFacts:a.secrets;
  const choices=pool.filter(t=>t!==a.lastText);const text=choices[Math.floor(Math.random()*choices.length)];a.lastText=text;
  document.getElementById('speaker').textContent=a.name+(pool===mathFacts?'｜數學小知識':'｜森林小秘密');
  document.getElementById('dialogueText').textContent=text;
  document.getElementById('dialogue').hidden=false;
}
function closeTalk(){talkingAnimal=null;document.getElementById('dialogue').hidden=true;clearInput();}
document.getElementById('closeTalk').addEventListener('click',closeTalk);

// ===== 7. 方塊主角：紅帽、球形頭、可轉動的圓柱手腳 =====
const hero=group(scene,0,0,6); hero.rotation.y=Math.PI;
const body=group(hero);
box(body,.66,.72,.43,0x7b9b9d,0,1.08,0);
box(body,.48,.45,.18,0xc6ae75,0,1.1,-.28); // 小背包
ball(body,.36,0xffdfbd,0,1.75,0);
ball(body,.39,0xb8493b,0,1.94,-.025,1,.55,1);
ball(body,.31,0xb8493b,0,1.89,.24,1,.13,1.08);
for(const s of [-1,1]) ball(body,.047,0x372e2b,s*.13,1.76,.32);
const arms=[], legs=[];
for(const s of [-1,1]) {
  const a=group(body,s*.46,1.38,0); cylinder(a,.095,.11,.51,0x759293,0,-.25,0); ball(a,.115,0xffdfbd,0,-.52,0); arms.push(a);
  const l=group(body,s*.17,.72,0); cylinder(l,.13,.12,.58,0x655b4d,0,-.29,0); box(l,.29,.18,.39,0x594432,0,-.62,.055); legs.push(l);
}
// 走路時左右手腳以相反方向來回擺動
let walkTime=0;
function pose(dt,moving,celebrate=false) {
  if(moving) walkTime+=dt*11;
  const swing=moving?Math.sin(walkTime)*.63:0;
  for(let i=0;i<2;i++) { const s=i===0?1:-1; arms[i].rotation.x=-s*swing; arms[i].rotation.z=celebrate?s*-2.65:0; legs[i].rotation.x=s*swing; }
  body.position.y=moving?Math.abs(Math.sin(walkTime))*.055:0;
}

// ===== 8. 鍵盤、手機按鈕與碰撞判斷 =====
const keys=new Set(), touches=new Set();
const aliases={ArrowUp:'up',KeyW:'up',ArrowDown:'down',KeyS:'down',ArrowLeft:'left',KeyA:'left',ArrowRight:'right',KeyD:'right'};
const held=d=>touches.has(d)||[...keys].some(k=>aliases[k]===d);
function clearInput(){keys.clear();touches.clear();}
window.addEventListener('keydown',e=>{
  if(miniKey(e))return; // 小遊戲開啟時，鍵盤只操作小遊戲
  if(e.code==='KeyQ'&&!e.repeat){e.preventDefault();toggleTalk();return;}
  if(!canMove()||talkingAnimal) return;
  if(aliases[e.code]) { e.preventDefault(); keys.add(e.code); }
  if(e.code==='KeyE'&&!e.repeat) { e.preventDefault(); interactDoor(); }
});
window.addEventListener('keyup',e=>keys.delete(e.code));
window.addEventListener('blur',clearInput);
document.addEventListener('visibilitychange',()=>{if(document.hidden) clearInput();});
for(const d of ['up','down','left','right']) {
  const b=document.getElementById(d);
  b.addEventListener('pointerdown',e=>{e.preventDefault();if(!canMove()||talkingAnimal)return; b.setPointerCapture(e.pointerId);touches.add(d);});
  for(const event of ['pointerup','pointercancel','lostpointercapture']) b.addEventListener(event,()=>touches.delete(d));
}
document.getElementById('open').addEventListener('click',interactDoor);
document.getElementById('talk').addEventListener('click',toggleTalk);
// 主角半徑 0.38，超出草地或撞到房屋時拒絕該次移動
function blocked(x,z) {
  const r=.38;
  if(activeRoom){
    if(Math.abs(x)>4.65-r||Math.abs(z)>5.65-r)return true;
    return activeRoom.obstacles.some(o=>Math.hypot(Math.max(Math.abs(x-o.x)-o.w/2,0),Math.max(Math.abs(z-o.z)-o.d/2,0))<r);
  }
  if(Math.abs(x)>TOWN_HALF-r||Math.abs(z)>TOWN_HALF-r) return true;
  return obstacles.some(o=>o.r!==undefined ? Math.hypot(x-o.x,z-o.z)<o.r+r : Math.hypot(Math.max(Math.abs(x-o.x)-o.w/2,0),Math.max(Math.abs(z-o.z)-o.d/2,0))<r);
}
function move(dt) {
  hero.rotation.y+=((held('left')?1:0)-(held('right')?1:0))*2.5*dt;
  const direction=(held('up')?1:0)-(held('down')?1:0);
  const dx=Math.sin(hero.rotation.y)*direction*4.0*dt, dz=Math.cos(hero.rotation.y)*direction*4.0*dt;
  const oldX=hero.position.x,oldZ=hero.position.z;
  // 分別檢查 X 與 Z 軸，撞到牆時仍可沿牆滑動
  if(!blocked(oldX+dx,oldZ)) hero.position.x+=dx;
  if(!blocked(hero.position.x,oldZ+dz)) hero.position.z+=dz;
  return Math.hypot(hero.position.x-oldX,hero.position.z-oldZ)>.0001;
}
function nearDoor(){ return hero.position.z>=doorWorldZ-.05 && Math.hypot(hero.position.x,hero.position.z-doorWorldZ)<=2; }

// ===== 9. 居民客廳：獨立的 three.js 場景，不使用外部模型 =====
// 遊戲機使用幾何積木組成，螢幕與名稱以 CanvasTexture 繪製
const roomGameIds=[['tetris'],['puzzle'],['snake'],['memory','matching']];
const machineNames={tetris:'俄羅斯方塊',puzzle:'3×3 拼圖',snake:'貪食蛇',memory:'翻翻樂',matching:'動物配對'};
const machineColors={tetris:0x8caaca,puzzle:0xd5aa70,snake:0x81ad72,memory:0xbba0c9,matching:0xe1a18a};
function makeMachine(parent,id,x,y,z){
  const g=group(parent,x,y,z),color=machineColors[id];
  const device={id,g,position:new THREE.Vector3(x,y+.38,z)};g.userData.machine=device;
  box(g,.78,.16,.59,color,0,.08,0);
  box(g,.72,.57,.16,color,0,.39,-.19);
  box(g,.62,.43,.045,0x28433c,0,.41,-.09);
  const c=document.createElement('canvas');c.width=384;c.height=256;const ctx=c.getContext('2d');
  ctx.fillStyle='#253f37';ctx.fillRect(0,0,384,256);ctx.fillStyle='#e8e6b5';ctx.textAlign='center';ctx.font='bold 44px sans-serif';ctx.fillText(machineNames[id],192,90,350);ctx.font='bold 31px sans-serif';ctx.fillText('▶ PLAY',192,160);ctx.font='22px sans-serif';ctx.fillText('點擊遊玩',192,211);
  const tex=new THREE.CanvasTexture(c);tex.colorSpace=THREE.SRGBColorSpace;
  const screen=new THREE.Mesh(new THREE.PlaneGeometry(.58,.39),new THREE.MeshBasicMaterial({map:tex}));screen.position.set(0,.41,-.062);g.add(screen);
  for(const dx of [-.24,.24])cylinder(g,.075,.075,.04,0xf4e3a3,dx,.18,.14,12);
  box(g,.16,.04,.06,0x43564a,-.08,.18,.14);box(g,.06,.04,.16,0x43564a,-.08,.18,.14);
  // 高一點的標示牌讓玩家從入口也能看出遊戲機的用途
  sign(g,machineNames[id],1.05,.32,0,.83,-.13);
  return device;
}
function createRoom(home,index){
  const roomScene=new THREE.Scene();roomScene.background=new THREE.Color(0xc4d9bc);
  roomScene.add(new THREE.HemisphereLight(0xffedcb,0x9a826c,2.4));
  const light=new THREE.DirectionalLight(0xffe0ac,2.2);light.position.set(-4,8,5);roomScene.add(light);
  const p=group(roomScene),walls=[],obstacles=[];
  const wood=0xc49c6d,trim=0x886342;
  box(p,10,.22,12,wood,0,-.11,0);
  for(let z=-5.75;z<6;z+=.5)box(p,9.95,.008,.022,0xa88055,0,.005,z);
  // 牆面依相機所在方向隱藏，避免遮住主角；碰撞仍然有效
  walls.push({g:group(p),axis:'z',side:-1});box(walls[0].g,10,2.9,.22,0xe5d1a9,0,1.45,-5.9);
  walls.push({g:group(p),axis:'x',side:-1});box(walls[1].g,.22,2.9,12,0xe5d1a9,-4.9,1.45,0);
  walls.push({g:group(p),axis:'x',side:1});box(walls[2].g,.22,2.9,12,0xe5d1a9,4.9,1.45,0);
  walls.push({g:group(p),axis:'z',side:1});
  for(const side of [-1,1])box(walls[3].g,4.2,2.9,.22,0xe5d1a9,side*2.9,1.45,5.9);
  box(walls[3].g,1.6,.65,.22,trim,0,2.58,5.9);
  // 窗戶、窗框和木質牆面裝飾
  box(walls[0].g,2.9,1.45,.1,trim,0,1.85,-5.76);box(walls[0].g,2.65,1.23,.12,0xb6d9d0,0,1.85,-5.68);
  box(walls[0].g,.09,1.23,.16,trim,0,1.85,-5.59);box(walls[0].g,2.65,.09,.16,trim,0,1.85,-5.59);
  // 地毯、沙發、茶几、書櫃、盆栽與暖色立燈
  box(p,5.8,.025,4.8,home.color,0,.035,-.9);box(p,5.3,.026,4.3,0xf0dfb8,0,.052,-.9);
  box(p,3.3,.48,1.18,home.color,0,.3,-3.7);box(p,3.3,.75,.27,home.color,0,.87,-4.16);
  for(const x of [-1.53,1.53])box(p,.26,.52,1.16,home.color,x,.72,-3.7);
  for(const x of [-.85,.85])box(p,.63,.22,.54,0xf3e1b8,x,.7,-3.8);
  obstacles.push({x:0,z:-3.7,w:3.4,d:1.35});
  rootFurniture(p,0,-.9);obstacles.push({x:0,z:-.9,w:2.8,d:1.4});
  const shelf=group(p,-3.8,0,-4.5);box(shelf,1.35,2.15,.55,trim,0,1.07,0);
  for(let j=0;j<3;j++){box(shelf,1.2,.10,.58,wood,0,.25+j*.68,.07);for(let k=0;k<4;k++)box(shelf,.19,.36+(k%2)*.12,.32,[0x8d9e77,0xb46f57,0xc6a36a,0x769c9a][k],-.43+k*.27,.5+j*.68,.19);}
  obstacles.push({x:-3.8,z:-4.5,w:1.35,d:.65});
  cylinder(p,.24,.32,.42,0xba8057,3.7,.21,-4.4);ball(p,.48,0x79a05d,3.7,.78,-4.4,1,1.35,1);
  cylinder(p,.055,.055,1.45,trim,3.8,.73,-2);cylinder(p,.32,.52,.44,0xf0d49a,3.8,1.48,-2);cylinder(p,.27,.27,.08,trim,3.8,.04,-2);
  obstacles.push({x:3.7,z:-4.4,w:.8,d:.8},{x:3.8,z:-2,w:.55,d:.55});
  // 出口位置與地墊；按 E 就能回到原本的庭院
  box(p,1.65,.035,.92,0x9f8052,0,.03,5.0);
  const exitSign=group(p,0,2.55,5.66);exitSign.rotation.y=Math.PI;sign(exitSign,'E 出口',1.5,.5,0,0,0);
  // 不同居民的客廳以原屋頂配色和少量擺飾區分
  const decor=[0xe3aa76,0xa7b69a,0xc89a53,0xb4a0c9][index];
  box(p,1.0,.65,.70,trim,3.8,.325,2.7);obstacles.push({x:3.8,z:2.7,w:1,d:.70});
  const machines=[makeMachine(p,roomGameIds[index][0],0,.82,-.9)];
  if(roomGameIds[index].length>1)machines.push(makeMachine(p,roomGameIds[index][1],3.8,.65,2.7));else ball(p,.22,decor,3.8,.88,2.7);
  return {scene:roomScene,walls,obstacles,home,machines};
}
const rooms=homes.map(createRoom);let activeRoom=null,visitHome=null;
const homeApproach=new THREE.Vector3(),homeInside=new THREE.Vector3(),homeOutside=new THREE.Vector3();
function canMove(){return state==='town'||state==='room';}
function nearbyHome(){
  if(state!=='town')return null;
  return homes.find(h=>hero.position.z>=h.doorZ-.05&&Math.abs(hero.position.x-h.x)<1.55&&Math.hypot(hero.position.x-h.x,hero.position.z-h.doorZ)<=2)||null;
}
function nearRoomExit(){return activeRoom&&Math.hypot(hero.position.x,hero.position.z-5.65)<2;}
function interactDoor(){
  if(talkingAnimal)return;
  if(state==='room'){if(nearRoomExit())leaveHome();return;}
  if(state!=='town')return;
  if(nearDoor())enterShop();else {const h=nearbyHome();if(h)enterHome(h);}
}
function enterHome(h){
  clearInput();visitHome=h;banner.hidden=true;hint.hidden=true;controls.hidden=true;
  homeApproach.set(h.x,0,h.doorZ+.65);homeInside.set(h.x,0,h.doorZ-.75);homeOutside.set(h.x,0,h.doorZ+1.65);
  startPos.copy(hero.position);startYaw=hero.rotation.y;setState('homeOpening');
}
function switchToRoom(){
  activeRoom=rooms.find(r=>r.home===visitHome);activeRoom.scene.add(hero);
  hero.position.set(0,0,4.65);hero.rotation.y=Math.PI;title.firstChild.nodeValue=visitHome.name;
  setState('homeReveal');followCamera(0,true);
}
function leaveHome(){
  clearInput();hint.hidden=true;controls.hidden=true;startPos.copy(hero.position);startYaw=hero.rotation.y;setState('homeLeaving');
}
function switchToTown(){
  scene.add(hero);activeRoom=null;hero.position.copy(homeInside);hero.rotation.y=0;visitHome.pivot.rotation.y=1.55;
  title.firstChild.nodeValue='森之小鎮';setState('homeReturn');followCamera(0,true);
}
function updateHome(dt){
  if(state==='homeOpening'){
    const t=clamp(elapsed/.65);visitHome.pivot.rotation.y=1.55*t;
    hero.position.lerpVectors(startPos,homeApproach,t);hero.rotation.y=lerpYaw(startYaw,Math.PI,t);pose(dt,true);
    if(t===1)setState('homeEntering');
  }else if(state==='homeEntering'){
    const t=clamp(elapsed/.65);hero.position.lerpVectors(homeApproach,homeInside,t);pose(dt,true);fade.style.opacity=clamp((t-.35)/.65);
    if(t===1)switchToRoom();
  }else if(state==='homeReveal'){
    fade.style.opacity=1-clamp(elapsed/.45);pose(dt,false);
    if(elapsed>=.45){hint.hidden=false;controls.hidden=false;setState('room');}
  }else if(state==='room'){
    pose(dt,move(dt));hint.hidden=false;hint.textContent=(nearRoomExit()?'按 E 離開客廳｜':'')+'點按桌上遊戲機：'+activeRoom.machines.map(m=>machineNames[m.id]).join('、');
  }else if(state==='homeLeaving'){
    const t=clamp(elapsed/.55);hero.position.lerpVectors(startPos,new THREE.Vector3(0,0,5.65),t);hero.rotation.y=lerpYaw(startYaw,0,t);pose(dt,true);fade.style.opacity=t;
    if(t===1)switchToTown();
  }else if(state==='homeReturn'){
    const t=clamp(elapsed/.85);hero.position.lerpVectors(homeInside,homeOutside,t);pose(dt,true);fade.style.opacity=1-clamp(t*2);
    if(t===1)setState('homeClosing');
  }else if(state==='homeClosing'){
    const t=clamp(elapsed/.5);visitHome.pivot.rotation.y=1.55*(1-t);pose(dt,false);
    if(t===1){visitHome=null;hint.hidden=false;controls.hidden=false;setState('town');}
  }
}

// ===== 10. 進出電玩店的狀態、黑幕與遊戲通訊 =====
const hint=document.getElementById('hint'), banner=document.getElementById('banner');
const frame=document.getElementById('gameFrame'), fade=document.getElementById('fade'), controls=document.getElementById('controls');
const title=document.getElementById('title');
let state='town', elapsed=0, startPos=new THREE.Vector3(), startYaw=0, score=0, bannerTime=0;
const inside=new THREE.Vector3(0,0,doorWorldZ-1.05);
const outside=new THREE.Vector3(0,0,doorWorldZ+3.0);
const clamp=t=>Math.max(0,Math.min(1,t));
function setState(s){state=s;elapsed=0;}
function enterShop(){
  if(state!=='town'||!nearDoor())return;
  clearInput(); banner.hidden=true; hint.hidden=true; controls.hidden=true;
  startPos.copy(hero.position);startYaw=hero.rotation.y;setState('opening');
}
function showGame(){
  setState('game'); title.hidden=true;
  // 每次進店重新載入原本的遊戲，並在載入完成後移交鍵盤焦點
  frame.hidden=false;
  frame.onload=()=>{if(state==='game'){fade.style.opacity=0;frame.focus();frame.contentWindow.focus();}};
  frame.src='game/index.html';
}
window.addEventListener('message',e=>{
  // 只接受目前遊戲 iframe、同網域、格式正確的過關訊息
  if(state!=='game'||e.source!==frame.contentWindow||e.origin!==location.origin)return;
  if(e.data?.type!=='game-cleared'||!Number.isInteger(e.data.score)||e.data.score<0||e.data.score>3)return;
  score=e.data.score; clearInput();
  fade.style.opacity=1;frame.hidden=true;frame.onload=null;frame.removeAttribute('src');
  title.hidden=false;hero.position.copy(inside);hero.rotation.y=0;doorPivot.rotation.y=1.55;
  setState('returning');followCamera(0,true);window.focus();
});
function lerpYaw(a,b,t){return a+Math.atan2(Math.sin(b-a),Math.cos(b-a))*t;}
function updateTown(dt){
  elapsed+=dt;
  if(state.startsWith('mini')){if(state!=='mini')updateMiniPortal(dt);return;}
  if(state==='room'||state.startsWith('home')){updateHome(dt);return;}
  if(state==='town') {
    pose(dt,talkingAnimal?false:move(dt)); hint.hidden=false;
    const npc=nearestAnimal(),home=nearbyHome(),prompts=[];
    if(nearDoor())prompts.push('按 E 開門｜進入森林電玩店');else if(home)prompts.push('按 E 拜訪｜'+home.name);
    if(npc)prompts.push('按 Q 和'+npc.name+'聊天');
    hint.textContent=talkingAnimal?'按 Q 結束對話':prompts.length?prompts.join('　／　'):'↑↓ / W S 前進後退　←→ / A D 轉向　Q 聊天';
    if(bannerTime>0){bannerTime-=dt;if(bannerTime<=0)banner.hidden=true;}
  } else if(state==='opening') {
    // 先把門轉開，同時主角走到門前正中央
    const t=clamp(elapsed/.75); doorPivot.rotation.y=1.55*t;
    hero.position.lerpVectors(startPos,entrance,t);hero.rotation.y=lerpYaw(startYaw,Math.PI,t);
    pose(dt,startPos.distanceTo(entrance)>.12);
    if(t===1)setState('entering');
  } else if(state==='entering') {
    // 開門後才允許主角走過店的碰撞區，走進真正的門洞
    const t=clamp(elapsed/1.05); hero.position.lerpVectors(entrance,inside,t);pose(dt,true);
    fade.style.opacity=clamp((t-.52)/.48);
    if(t===1)showGame();
  } else if(state==='returning') {
    // 先消除黑幕，再讓主角從店內向外跑
    fade.style.opacity=1-clamp(elapsed/.4);
    pose(dt,false);
    if(elapsed>=.4)setState('runningOut');
  } else if(state==='runningOut') {
    const t=clamp(elapsed/.85);hero.position.lerpVectors(inside,outside,t);pose(dt*1.5,true);
    if(t===1){setState('celebrating');banner.textContent=`闖關完成！得分 ${score} / 3`;banner.hidden=false;bannerTime=5;}
  } else if(state==='celebrating') {
    // 跳一下、雙手舉高，同時關門，完成後交還玩家控制權
    const t=clamp(elapsed/.8); hero.position.y=Math.sin(t*Math.PI)*.72;pose(dt,false,true);
    doorPivot.rotation.y=1.55*(1-t);
    if(t===1){hero.position.y=0;pose(dt,false);controls.hidden=false;hint.hidden=false;setState('town');followCamera(0,true);}
  }
}

// ===== 11. 第三人稱跟隨相機與每一幀的更新 =====
const clock=new THREE.Clock();
const target=new THREE.Vector3(), desired=new THREE.Vector3();
function followCamera(dt,instant=false){
  // 出店動畫暫時從電玩店正面取景，讓玩家看得到門和跑出的主角
  if(['returning','runningOut','celebrating'].includes(state)){
    desired.set(3.8,3.8,doorWorldZ+7.6);
    target.set(0,1.65,doorWorldZ+.65);
    camera.position.lerp(desired,instant?1:1-Math.exp(-dt*9));camera.lookAt(target);return;
  }
  // 吸入遊戲機時，鏡頭靠近螢幕；主角位置不變，返回時仍在原處
  if(state==='miniEntering'&&portalMachine){
    const p=portalMachine.position;desired.set(p.x,p.y+.35,p.z+1.12);target.copy(p);
    camera.position.lerp(desired,1-Math.exp(-dt*7));camera.lookAt(target);
    for(const w of activeRoom.walls)w.g.visible=(camera.position[w.axis]-hero.position[w.axis])*w.side<1.1;
    return;
  }
  // 客廳相機仍跟隨主角，並隱藏相機前方的牆面
  if(activeRoom){
    const yaw=hero.rotation.y;
    desired.set(hero.position.x-Math.sin(yaw)*5.3,5.5,hero.position.z-Math.cos(yaw)*5.3);
    target.set(hero.position.x,1.1,hero.position.z);
    camera.position.lerp(desired,instant?1:1-Math.exp(-dt*9));camera.lookAt(target);
    for(const w of activeRoom.walls)w.g.visible=(camera.position[w.axis]-hero.position[w.axis])*w.side<1.1;
    return;
  }
  const yaw=hero.rotation.y;
  const distance=innerWidth<innerHeight?7.4:6.8;
  // 相機位於主角後上方，平滑跟上角色的位置與轉向
  desired.set(hero.position.x-Math.sin(yaw)*distance,hero.position.y+4.25,hero.position.z-Math.cos(yaw)*distance);
  // 靠近房子時把相機拉近，避免鏡頭落在房屋裡
  for(let f=.14;f<=1.001;f+=.10){
    const x=THREE.MathUtils.lerp(hero.position.x,desired.x,f),z=THREE.MathUtils.lerp(hero.position.z,desired.z,f);
    if(f>.24&&blocked(x,z)){desired.x=THREE.MathUtils.lerp(hero.position.x,desired.x,f-.10);desired.z=THREE.MathUtils.lerp(hero.position.z,desired.z,f-.10);break;}
  }
  target.set(hero.position.x+Math.sin(yaw)*1.45,hero.position.y+1.3,hero.position.z+Math.cos(yaw)*1.45);
  camera.position.lerp(desired,instant?1:1-Math.exp(-dt*9));camera.lookAt(target);
}
// ===== 12. 居民桌上遊戲：各遊戲獨立，完全不修改 game 資料夾 =====
const miniInfo={
  tetris:{name:'俄羅斯方塊',help:'← → 移動、↑ 旋轉、↓ 加速、空白鍵直落；也可以按下方按鈕。填滿一整排就消除。'},
  puzzle:{name:'3×3 滑動拼圖',help:'點擊空格旁的數字，將 1～8 依序排好，最後一格留空。'},
  snake:{name:'貪食蛇',help:'使用方向鍵或下方按鈕轉彎，吃到水果得分，不要撞牆或撞到自己。'},
  memory:{name:'翻翻樂',help:'每次翻開兩張卡片，找出所有相同的圖案。'},
  matching:{name:'動物食物配對',help:'先點選左邊的動物，再點右邊適合牠的食物，完成五組配對。'}
};
const miniOverlay=document.getElementById('miniGame'),miniPortal=document.getElementById('miniPortal');
const miniCanvas=document.getElementById('miniCanvas'), miniCtx=miniCanvas.getContext('2d'),miniBoard=document.getElementById('miniBoard'),miniPad=document.getElementById('miniPad');
const miniStatus=document.getElementById('miniStatus'),miniPanel=document.getElementById('miniPanel');
let currentMini=null,miniHandler=null,miniTick=null,miniDelay=null,miniEnded=false,portalMachine=null;
let miniClock=0; // 動畫計時器由 three.js 的每幀時間控制
// 桌上遊戲機可直接點擊：射線從滑鼠或手指位置投向 3D 場景
const machineRay=new THREE.Raycaster(),machinePointer=new THREE.Vector2();
function hitMachine(e){
  if(state!=='room'||!activeRoom)return null;
  const r=renderer.domElement.getBoundingClientRect();
  machinePointer.set((e.clientX-r.left)/r.width*2-1,-(e.clientY-r.top)/r.height*2+1);
  machineRay.setFromCamera(machinePointer,camera);
  // 先找最前方可見物件，避免隔著牆或家具點到遊戲機
  const hits=machineRay.intersectObjects(activeRoom.scene.children,true);
  for(const hit of hits){
    let obj=hit.object,visible=true,device=null;
    while(obj){if(!obj.visible)visible=false;if(obj.userData.machine)device=obj.userData.machine;obj=obj.parent;}
    if(!visible)continue;
    return device;
  }
  return null;
}
renderer.domElement.addEventListener('pointermove',e=>renderer.domElement.classList.toggle('machine-hover',!!hitMachine(e)));
renderer.domElement.addEventListener('click',e=>{const device=hitMachine(e);if(device)startPortal(device,e);});
// 點擊後相機靠近遊戲機，光圈擴張，玩家進入全螢幕遊戲
function startPortal(device,e){
  if(state!=='room')return;
  clearInput();portalMachine=device;miniClock=0;pose(0,false);
  hint.hidden=true;controls.hidden=true;renderer.domElement.classList.remove('machine-hover');
  miniPortal.style.setProperty('--px',`${e.clientX/innerWidth*100}%`);miniPortal.style.setProperty('--py',`${e.clientY/innerHeight*100}%`);
  miniPortal.hidden=false;miniPortal.className='swallow';setState('miniEntering');
}
function updateMiniPortal(dt){
  miniClock+=dt;
  if(state==='miniEntering'&&miniClock>=.68){
    currentMini=portalMachine.id;title.hidden=true;document.body.style.touchAction='pan-y';miniOverlay.hidden=false;setState('mini');setupMini();miniPanel.focus();
    miniPortal.hidden=true;miniPortal.className='';
  }else if(state==='miniReturning'&&miniClock>=.38){
    miniPortal.hidden=true;miniPortal.className='';portalMachine=null;setState('room');hint.hidden=false;controls.hidden=false;
  }
}
function stopMiniTimers(){clearInterval(miniTick);clearTimeout(miniDelay);miniTick=null;miniDelay=null;miniHandler=null;}
function closeMini(){
  if(state!=='mini')return;
  stopMiniTimers();miniOverlay.hidden=true;document.body.style.touchAction='none';currentMini=null;clearInput();title.hidden=false;
  miniClock=0;miniPortal.hidden=false;miniPortal.className='release';setState('miniReturning');followCamera(0,true);window.focus();
}
// 所有小遊戲共用重新開始、返回、狀態文字及觸控操作按鈕
function setupMini(){
  stopMiniTimers();miniEnded=false;miniCanvas.hidden=true;miniBoard.hidden=true;miniPad.hidden=true;miniBoard.replaceChildren();miniPad.replaceChildren();miniBoard.className='';miniBoard.style.gridTemplateColumns='';
  document.getElementById('miniTitle').textContent=miniInfo[currentMini].name;
  document.getElementById('miniOwner').textContent=activeRoom.home.name+'｜桌上遊戲機';
  document.getElementById('miniHelp').textContent=miniInfo[currentMini].help;miniStatus.textContent='';
  ({tetris:playTetris,puzzle:playPuzzle,snake:playSnake,memory:playMemory,matching:playMatching})[currentMini]();
}
function finishMini(text){miniEnded=true;stopMiniTimers();miniStatus.textContent=text+'｜可重新開始或回客廳';}
function miniButtons(items,handler){
  miniHandler=handler;miniPad.hidden=false;
  for(const [text,code] of items){const b=document.createElement('button');b.textContent=text;b.addEventListener('click',()=>{if(!miniEnded)handler(code);});miniPad.append(b);}
}
function miniKey(e){
  if(state!=='mini')return false;
  if(e.code==='Escape'){e.preventDefault();closeMini();return true;}
  if(miniHandler&&['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space','KeyW','KeyA','KeyS','KeyD'].includes(e.code)){
    e.preventDefault();miniHandler(({KeyW:'ArrowUp',KeyA:'ArrowLeft',KeyS:'ArrowDown',KeyD:'ArrowRight'})[e.code]||e.code);
  }
  return true;
}
document.getElementById('miniBack').addEventListener('click',closeMini);
document.getElementById('miniRestart').addEventListener('click',()=>{if(state==='mini')setupMini();});
function shuffled(values){const a=[...values];for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}return a;}
function boardButton(text,fn){const b=document.createElement('button');b.textContent=text;b.addEventListener('click',fn);return b;}
function canvasSize(w,h){miniCanvas.width=w;miniCanvas.height=h;miniCanvas.hidden=false;}
function paintCell(x,y,s,c){miniCtx.fillStyle=c;miniCtx.fillRect(x*s+1,y*s+1,s-2,s-2);}
// 12-1. 俄羅斯方塊：七種方塊、旋轉碰撞、消行與結束判斷
function playTetris(){
  const W=10,H=20,S=20;canvasSize(W*S,H*S);
  const colors=['','#79cbd4','#e4c66c','#b99bdc','#93c57d','#dc8787','#83a5db','#e4aa73'];
  const shapes=[[[1,1,1,1]],[[2,2],[2,2]],[[0,3,0],[3,3,3]],[[0,4,4],[4,4,0]],[[5,5,0],[0,5,5]],[[6,0,0],[6,6,6]],[[0,0,7],[7,7,7]]];
  const field=Array.from({length:H},()=>Array(W).fill(0));let piece,lines=0,bag=[];
  function fits(m,x,y){return m.every((r,j)=>r.every((v,i)=>!v||(x+i>=0&&x+i<W&&y+j>=0&&y+j<H&&!field[y+j][x+i])));}
  function draw(){miniCtx.fillStyle='#263b35';miniCtx.fillRect(0,0,W*S,H*S);field.forEach((r,y)=>r.forEach((v,x)=>{if(v)paintCell(x,y,S,colors[v]);else paintCell(x,y,S,'#304740');}));if(piece)piece.m.forEach((r,y)=>r.forEach((v,x)=>{if(v)paintCell(piece.x+x,piece.y+y,S,colors[v]);}));}
  function spawn(){if(!bag.length)bag=shuffled(shapes);const m=bag.pop().map(r=>[...r]);piece={m,x:Math.floor((W-m[0].length)/2),y:0};if(!fits(m,piece.x,0)){piece=null;draw();finishMini(`遊戲結束！消除 ${lines} 排`);}}
  function drop(){if(miniEnded)return;if(fits(piece.m,piece.x,piece.y+1))piece.y++;else{
    piece.m.forEach((r,y)=>r.forEach((v,x)=>{if(v)field[piece.y+y][piece.x+x]=v;}));
    for(let y=H-1;y>=0;y--){if(field[y].every(Boolean)){field.splice(y,1);field.unshift(Array(W).fill(0));lines++;y++;}}
    miniStatus.textContent=`已消除 ${lines} 排`;spawn();
  }draw();}
  function input(code){if(miniEnded)return;const p=piece;
    if(code==='ArrowLeft'||code==='ArrowRight'){const dx=code==='ArrowLeft'?-1:1;if(fits(p.m,p.x+dx,p.y))p.x+=dx;}
    else if(code==='ArrowUp'){const m=p.m[0].map((_,i)=>p.m.map(r=>r[i]).reverse());for(const dx of [0,-1,1,-2,2]){if(fits(m,p.x+dx,p.y)){p.m=m;p.x+=dx;break;}}}
    else if(code==='ArrowDown'){drop();return;}else if(code==='Space'){while(fits(p.m,p.x,p.y+1))p.y++;drop();return;}draw();
  }
  spawn();draw();miniStatus.textContent='已消除 0 排';miniButtons([['←','ArrowLeft'],['旋轉 ↑','ArrowUp'],['→','ArrowRight'],['↓','ArrowDown'],['直落','Space']],input);miniTick=setInterval(drop,550);
}
// 12-2. 滑動拼圖：從完成狀態合法打亂，保證每一局都有解
function playPuzzle(){
  miniBoard.hidden=false;miniBoard.style.gridTemplateColumns='repeat(3,1fr)';const a=[1,2,3,4,5,6,7,8,0];let moves=0,previous=-1;
  const neighbors=i=>[i%3>0?i-1:-1,i%3<2?i+1:-1,i>=3?i-3:-1,i<6?i+3:-1].filter(j=>j>=0);
  for(let k=0;k<61;k++){const i=a.indexOf(0),choices=neighbors(i).filter(j=>j!==previous),j=choices[Math.floor(Math.random()*choices.length)];[a[i],a[j]]=[a[j],a[i]];previous=i;}
  function draw(){miniBoard.replaceChildren();a.forEach((v,i)=>{const b=boardButton(v||'',()=>{if(miniEnded)return;const blank=a.indexOf(0);if(v&&neighbors(blank).includes(i)){[a[i],a[blank]]=[a[blank],a[i]];moves++;draw();if(a.every((n,j)=>n===(j+1)%9))finishMini(`拼圖完成！共 ${moves} 步`);}});b.disabled=!v||miniEnded;if(!v)b.className='empty';b.setAttribute('aria-label',v?`數字 ${v}`:'空格');miniBoard.append(b);});miniStatus.textContent=`移動 ${moves} 步`;}
  draw();
}
// 12-3. 貪食蛇：固定時間移動、吃水果增長，避免快速反向穿過自己
function playSnake(){
  const N=15,S=20;canvasSize(N*S,N*S);let snake=[{x:7,y:7},{x:6,y:7},{x:5,y:7}],dir={x:1,y:0},next=dir,turned=false,food=null,points=0,started=false;
  function newFood(){const free=[];for(let y=0;y<N;y++)for(let x=0;x<N;x++)if(!snake.some(p=>p.x===x&&p.y===y))free.push({x,y});food=free.length?free[Math.floor(Math.random()*free.length)]:null;}
  function draw(){miniCtx.fillStyle='#d5e5b8';miniCtx.fillRect(0,0,N*S,N*S);for(let y=0;y<N;y++)for(let x=0;x<N;x++)if((x+y)%2===0)paintCell(x,y,S,'#c7dba7');snake.forEach((p,i)=>paintCell(p.x,p.y,S,i?'#71995c':'#3d764b'));if(food){miniCtx.fillStyle='#ca6650';miniCtx.beginPath();miniCtx.arc(food.x*S+S/2,food.y*S+S/2,S*.39,0,Math.PI*2);miniCtx.fill();}}
  function tick(){if(!started||miniEnded)return;dir=next;turned=false;const h={x:snake[0].x+dir.x,y:snake[0].y+dir.y};const eat=food&&h.x===food.x&&h.y===food.y;const body= eat?snake:snake.slice(0,-1);
    if(h.x<0||h.y<0||h.x>=N||h.y>=N||body.some(p=>p.x===h.x&&p.y===h.y)){finishMini(`遊戲結束！吃到 ${points} 顆水果`);return;}
    snake.unshift(h);if(eat){points++;newFood();}else snake.pop();draw();miniStatus.textContent=`水果 ${points} 顆`;if(!food)finishMini('恭喜！填滿整個棋盤');
  }
  function input(code){const d=({ArrowUp:{x:0,y:-1},ArrowDown:{x:0,y:1},ArrowLeft:{x:-1,y:0},ArrowRight:{x:1,y:0}})[code];if(!d||turned||d.x===-dir.x&&d.y===-dir.y)return;next=d;turned=true;started=true;miniStatus.textContent=`水果 ${points} 顆`;}
  newFood();draw();miniStatus.textContent='按方向鍵開始';miniButtons([['↑','ArrowUp'],['←','ArrowLeft'],['↓','ArrowDown'],['→','ArrowRight']],input);miniTick=setInterval(tick,150);
}
// 12-4. 翻翻樂：隨機八組圖案，翻錯的卡片延遲蓋回
function playMemory(){
  const icons=['🍎','🍄','🌰','🐰','🦊','🐻','🦉','🌼'];const cards=shuffled([...icons,...icons]);let first=-1,second=-1,pairs=0,tries=0,locked=false;const matched=new Set(),buttons=[];
  miniBoard.hidden=false;miniBoard.style.gridTemplateColumns='repeat(4,1fr)';
  function show(i){buttons[i].textContent=cards[i];buttons[i].className='revealed';buttons[i].setAttribute('aria-label',cards[i]);}
  function hide(i){buttons[i].textContent='？';buttons[i].className='';buttons[i].setAttribute('aria-label',`第 ${i+1} 張卡片`);}
  cards.forEach((_,i)=>{const b=boardButton('？',()=>{if(locked||matched.has(i)||i===first||miniEnded)return;show(i);if(first<0){first=i;return;}second=i;tries++;if(cards[first]===cards[second]){for(const j of [first,second]){matched.add(j);buttons[j].className='matched';buttons[j].disabled=true;}pairs++;first=second=-1;miniStatus.textContent=`找到 ${pairs}/8 組｜翻牌 ${tries} 次`;if(pairs===8)finishMini(`全部找到！共 ${tries} 次`);}else{locked=true;miniStatus.textContent=`找到 ${pairs}/8 組｜翻牌 ${tries} 次`;miniDelay=setTimeout(()=>{hide(first);hide(second);first=second=-1;locked=false;miniDelay=null;},750);}});b.setAttribute('aria-label',`第 ${i+1} 張卡片`);buttons.push(b);miniBoard.append(b);});miniStatus.textContent='找到 0/8 組';
}
// 12-5. 配對：左右各一欄，配對正確才會鎖定，答錯可以重選
function playMatching(){
  const pairs=[['🐼 熊貓','🎋 竹子'],['🐨 無尾熊','🌿 尤加利葉'],['🐸 青蛙','🪰 蒼蠅'],['🐝 蜜蜂','🌼 花蜜'],['🐿️ 松鼠','🌰 橡實']];const order=shuffled([0,1,2,3,4]),leftOrder=shuffled([0,1,2,3,4]);let selected=-1,done=0;const matched=new Set(),left=[],right=[];
  miniBoard.hidden=false;miniBoard.className='pairs';
  function select(i){if(matched.has(i)||miniEnded)return;selected=i;left.forEach((b,j)=>{if(b&&!matched.has(j))b.className=j===i?'selected':'';});miniStatus.textContent=`已選 ${pairs[i][0]}，請選食物`;}
  function answer(i){if(selected<0||matched.has(i)||miniEnded){if(selected<0&&!miniEnded)miniStatus.textContent='請先選左邊的動物';return;}if(i===selected){matched.add(i);left[i].className=right[i].className='matched';left[i].disabled=right[i].disabled=true;selected=-1;done++;miniStatus.textContent=`答對了！${done}/5 組`;if(done===5)finishMini('五組全部配對成功！');}else{miniStatus.textContent='這組不相符，再試一次！';}}
  for(let row=0;row<5;row++){const l=leftOrder[row],r=order[row];left[l]=boardButton(pairs[l][0],()=>select(l));right[r]=boardButton(pairs[r][1],()=>answer(r));miniBoard.append(left[l],right[r]);}miniStatus.textContent='已完成 0/5 組';
}

followCamera(0,true);
function animate(){
  requestAnimationFrame(animate);
  const dt=Math.min(clock.getDelta(),.05);
  if(state!=='game'&&state!=='mini'){
    updateTown(dt);
    // 即使玩家在客廳，室外居民仍按原本的路線繼續散步
    updateAnimals(dt);
    followCamera(dt);
    if(!activeRoom){sun.target.position.set(hero.position.x,0,hero.position.z);sun.position.set(hero.position.x-12,23,hero.position.z+15);}
    renderer.render(activeRoom?activeRoom.scene:scene,camera);
  }
}
animate();
// 視窗與手機旋轉時，更新畫布尺寸及相機比例
window.addEventListener('resize',()=>{
  camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
```
:::
::::

![貼圖_2]()

---


## 作業檢核清單

> 完成 3 / 8 項（打包時間：2026/12/17 15:53:05）

- [x] 有詢問 AI 的筆記紀錄（2 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
