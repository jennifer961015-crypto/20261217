---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://jennifer961015-crypto.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://jennifer961015-crypto.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/jennifer961015-crypto/20261217
📝 **HackMD 筆記**：https://hackmd.io/@1234abc/SJZEMMZZml
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:44:09

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D夢幻色彩繽紛小鎮網頁：主角可以走進各種電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，另外開闢書店，進入之後可以有簡單的英文單字和對應的中文可以做連連看，
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、多棟顏色不同的房子（方塊加四角錐屋頂）、多棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴粉紅色帽子；帶著一 隻貓，遊戲在 game/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】滑鼠按到哪，主角方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**book/index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>書店 — 英文單字連連看</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      background: linear-gradient(135deg, #2b5876, #4e4376);
      color: #ffffff;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    h1 {
      font-size: 28px;
      margin-bottom: 8px;
      color: #ffd166;
    }
    p.desc {
      margin-bottom: 24px;
      opacity: 0.92;
      text-align: center;
    }
    .board {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px 40px;
      width: 100%;
      max-width: 520px;
    }
    .col {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }
    .card {
      padding: 16px;
      border-radius: 14px;
      background: rgba(255, 255, 255, 0.14);
      border: 2px solid rgba(255, 255, 255, 0.35);
      text-align: center;
      font-size: 20px;
      font-weight: bold;
      cursor: pointer;
      transition: transform 0.15s, background 0.2s, border-color 0.2s;
    }
    .card:hover { transform: scale(1.03); }
    .card.selected {
      background: #ffd166;
      color: #1f1b2e;
      border-color: #ffffff;
    }
    .card.matched {
      background: #52b788;
      color: #ffffff;
      border-color: #b7e4c7;
      pointer-events: none;
      opacity: 0.88;
    }
    .card.wrong {
      background: #e63946;
      border-color: #ffb3ba;
    }
    #status {
      margin-top: 24px;
      font-size: 20px;
      font-weight: bold;
      color: #ffd166;
    }
  </style>
</head>
<body>
  <h1>書店英文單字連連看</h1>
  <p class="desc">先點左邊的英文單字，再點右邊對應的中文意思！</p>

  <div class="board">
    <div class="col" id="en-col"></div>
    <div class="col" id="zh-col"></div>
  </div>

  <div id="status">進度：0 / 3</div>

  <script>
    // 英文單字與中文配對題庫
    const wordPairs = [
      { id: 1, en: "Apple", zh: "蘋果" },
      { id: 2, en: "Book", zh: "書本" },
      { id: 3, en: "Cat", zh: "貓咪" },
    ];

    const enCol = document.getElementById("en-col");
    const zhCol = document.getElementById("zh-col");
    const statusEl = document.getElementById("status");

    let selectedCard = null;
    let matchedCount = 0;

    function shuffleList(items) {
      return [...items].sort(() => Math.random() - 0.5);
    }

    // 渲染左側英文卡片
    shuffleList(wordPairs).forEach((pair) => {
      const card = document.createElement("div");
      card.className = "card";
      card.textContent = pair.en;
      card.dataset.id = pair.id;
      card.addEventListener("click", () => {
        if (card.classList.contains("matched")) return;
        document.querySelectorAll("#en-col .card").forEach((el) => el.classList.remove("selected"));
        card.classList.add("selected");
        selectedCard = card;
      });
      enCol.appendChild(card);
    });

    // 渲染右側中文卡片
    shuffleList(wordPairs).forEach((pair) => {
      const card = document.createElement("div");
      card.className = "card";
      card.textContent = pair.zh;
      card.dataset.id = pair.id;
      card.addEventListener("click", () => {
        if (!selectedCard || card.classList.contains("matched")) return;

        if (selectedCard.dataset.id === card.dataset.id) {
          selectedCard.classList.remove("selected");
          selectedCard.classList.add("matched");
          card.classList.add("matched");
          selectedCard = null;
          matchedCount += 1;
          statusEl.textContent = `進度：${matchedCount} / ${wordPairs.length}`;

          if (matchedCount === wordPairs.length) {
            statusEl.textContent = "全部配對完成！準備回到小鎮...";
            setTimeout(() => {
              window.parent.postMessage(
                { type: "game-cleared", score: matchedCount, total: wordPairs.length },
                "*"
              );
            }, 900);
          }
        } else {
          card.classList.add("wrong");
          setTimeout(() => card.classList.remove("wrong"), 400);
        }
      });
      zhCol.appendChild(card);
    });
  </script>
</body>
</html>
```
:::
:::info
**game/index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>書店 — 英文單字連連看</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      background: linear-gradient(135deg, #2b5876, #4e4376);
      color: #ffffff;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    h1 {
      font-size: 28px;
      margin-bottom: 8px;
      color: #ffd166;
    }
    p.desc {
      margin-bottom: 24px;
      opacity: 0.92;
      text-align: center;
    }
    .board {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px 40px;
      width: 100%;
      max-width: 520px;
    }
    .col {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }
    .card {
      padding: 16px;
      border-radius: 14px;
      background: rgba(255, 255, 255, 0.14);
      border: 2px solid rgba(255, 255, 255, 0.35);
      text-align: center;
      font-size: 20px;
      font-weight: bold;
      cursor: pointer;
      transition: transform 0.15s, background 0.2s, border-color 0.2s;
    }
    .card:hover { transform: scale(1.03); }
    .card.selected {
      background: #ffd166;
      color: #1f1b2e;
      border-color: #ffffff;
    }
    .card.matched {
      background: #52b788;
      color: #ffffff;
      border-color: #b7e4c7;
      pointer-events: none;
      opacity: 0.88;
    }
    .card.wrong {
      background: #e63946;
      border-color: #ffb3ba;
    }
    #status {
      margin-top: 24px;
      font-size: 20px;
      font-weight: bold;
      color: #ffd166;
    }
  </style>
</head>
<body>
  <h1>書店英文單字連連看</h1>
  <p class="desc">先點左邊的英文單字，再點右邊對應的中文意思！</p>

  <div class="board">
    <div class="col" id="en-col"></div>
    <div class="col" id="zh-col"></div>
  </div>

  <div id="status">進度：0 / 3</div>

  <script>
    // 英文單字與中文配對題庫
    const wordPairs = [
      { id: 1, en: "Apple", zh: "蘋果" },
      { id: 2, en: "Book", zh: "書本" },
      { id: 3, en: "Cat", zh: "貓咪" },
    ];

    const enCol = document.getElementById("en-col");
    const zhCol = document.getElementById("zh-col");
    const statusEl = document.getElementById("status");

    let selectedCard = null;
    let matchedCount = 0;

    function shuffleList(items) {
      return [...items].sort(() => Math.random() - 0.5);
    }

    // 渲染左側英文卡片
    shuffleList(wordPairs).forEach((pair) => {
      const card = document.createElement("div");
      card.className = "card";
      card.textContent = pair.en;
      card.dataset.id = pair.id;
      card.addEventListener("click", () => {
        if (card.classList.contains("matched")) return;
        document.querySelectorAll("#en-col .card").forEach((el) => el.classList.remove("selected"));
        card.classList.add("selected");
        selectedCard = card;
      });
      enCol.appendChild(card);
    });

    // 渲染右側中文卡片
    shuffleList(wordPairs).forEach((pair) => {
      const card = document.createElement("div");
      card.className = "card";
      card.textContent = pair.zh;
      card.dataset.id = pair.id;
      card.addEventListener("click", () => {
        if (!selectedCard || card.classList.contains("matched")) return;

        if (selectedCard.dataset.id === card.dataset.id) {
          selectedCard.classList.remove("selected");
          selectedCard.classList.add("matched");
          card.classList.add("matched");
          selectedCard = null;
          matchedCount += 1;
          statusEl.textContent = `進度：${matchedCount} / ${wordPairs.length}`;

          if (matchedCount === wordPairs.length) {
            statusEl.textContent = "全部配對完成！準備回到小鎮...";
            setTimeout(() => {
              window.parent.postMessage(
                { type: "game-cleared", score: matchedCount, total: wordPairs.length },
                "*"
              );
            }, 900);
          }
        } else {
          card.classList.add("wrong");
          setTimeout(() => card.classList.remove("wrong"), 400);
        }
      });
      zhCol.appendChild(card);
    });
  </script>
</body>
</html>
```
:::
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>3D 夢幻色彩小鎮</title>
  <style>
    /* 全螢幕版面與防止手機誤觸捲動 */
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #1a1026;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      touch-action: none;
      user-select: none;
    }

    /* 3D 畫布容器 */
    #canvas-container {
      width: 100%;
      height: 100%;
    }

    /* 互動提示文字（電腦版在下方中央） */
    #hint {
      position: fixed;
      left: 50%;
      bottom: 24px;
      transform: translateX(-50%);
      background: rgba(24, 14, 42, 0.85);
      color: #ffffff;
      padding: 10px 22px;
      border-radius: 999px;
      font-size: 16px;
      font-weight: bold;
      letter-spacing: 1px;
      border: 2px solid #ff66cc;
      box-shadow: 0 0 16px rgba(255, 102, 204, 0.55);
      display: none;
      z-index: 20;
      white-space: nowrap;
    }

    /* 過關橫幅（畫面上方中央） */
    #banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, #ff5ebc, #8e44ff);
      color: #ffffff;
      padding: 14px 32px;
      border-radius: 999px;
      font-size: 22px;
      font-weight: bold;
      border: 3px solid #ffffff;
      box-shadow: 0 8px 24px rgba(142, 68, 255, 0.55);
      display: none;
      z-index: 30;
      white-space: nowrap;
      animation: bannerPop 0.35s ease;
    }

    @keyframes bannerPop {
      from { transform: translate(-50%, -18px) scale(0.88); opacity: 0; }
      to { transform: translate(-50%, 0) scale(1); opacity: 1; }
    }

    /* 進門黑幕轉場 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.4s ease;
      z-index: 40;
    }

    /* 全螢幕遊戲 iframe 遮罩 */
    #game-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      display: none;
      z-index: 50;
    }
    #game-frame {
      width: 100%;
      height: 100%;
      border: none;
    }

    /* 手機虛擬按鈕區（預設隱藏，觸控或窄螢幕時顯示） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 25;
    }

    /* 左下角方向鍵 */
    #dpad {
      position: fixed;
      left: 20px;
      bottom: 24px;
      width: 150px;
      height: 150px;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
      pointer-events: auto;
    }
    .dpad-btn {
      background: rgba(255, 255, 255, 0.25);
      border: 2px solid rgba(255, 255, 255, 0.8);
      border-radius: 12px;
      color: #ffffff;
      font-size: 20px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(4px);
    }
    .dpad-btn:active {
      background: rgba(255, 102, 204, 0.7);
    }
    .dpad-empty {
      background: transparent;
      border: none;
    }

    /* 右下角圓形 E 按鈕 */
    #btn-e {
      position: fixed;
      right: 28px;
      bottom: 48px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      border: 3px solid #ffffff;
      background: linear-gradient(135deg, #ff5ebc, #8e44ff);
      color: #ffffff;
      font-size: 28px;
      font-weight: bold;
      pointer-events: auto;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.35);
      display: flex;
      align-items: center;
      justify-content: center;
    }
    #btn-e:active {
      transform: scale(0.92);
    }

    /* 手機版面調整：提示改放上方、顯示觸控控制 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls { display: block; }
      #hint {
        bottom: auto;
        top: 18px;
        font-size: 15px;
      }
      #banner {
        top: 64px;
        font-size: 18px;
        padding: 10px 22px;
      }
    }
  </style>
</head>
<body>
  <div id="canvas-container"></div>
  <div id="hint">按 E 開門</div>
  <div id="banner"></div>
  <div id="fade-overlay"></div>

  <!-- 全螢幕遊戲容器 -->
  <div id="game-overlay">
    <iframe id="game-frame" src="" allowfullscreen></iframe>
  </div>

  <!-- 手機觸控控制 -->
  <div id="mobile-controls">
    <div id="dpad">
      <div class="dpad-empty"></div>
      <div class="dpad-btn" data-key="ArrowUp">↑</div>
      <div class="dpad-empty"></div>
      <div class="dpad-btn" data-key="ArrowLeft">←</div>
      <div class="dpad-empty"></div>
      <div class="dpad-btn" data-key="ArrowRight">→</div>
      <div class="dpad-empty"></div>
      <div class="dpad-btn" data-key="ArrowDown">↓</div>
      <div class="dpad-empty"></div>
    </div>
    <button id="btn-e" type="button">E</button>
  </div>

  <script type="module">
    import * as THREE from "./lib/three.module.js";

    // =========================================================
    // 1. 建立 3D 場景、相機與渲染器（夢幻粉彩天空與霧氣）
    // =========================================================
    const container = document.getElementById("canvas-container");
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xe8dbff);
    scene.fog = new THREE.FogExp2(0xe8dbff, 0.018);

    const camera = new THREE.PerspectiveCamera(
      58,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    container.appendChild(renderer.domElement);

    // 夢幻環境光與陽光
    const hemiLight = new THREE.HemisphereLight(0xfff3ff, 0xa1e8b9, 1.05);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xfff2f9, 1.1);
    dirLight.position.set(18, 28, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.set(1024, 1024);
    const shadowBound = 24;
    dirLight.shadow.camera.left = -shadowBound;
    dirLight.shadow.camera.right = shadowBound;
    dirLight.shadow.camera.top = shadowBound;
    dirLight.shadow.camera.bottom = -shadowBound;
    scene.add(dirLight);

    // =========================================================
    // 2. 40×40 夢幻草地、十字道路與小鎮邊界
    // =========================================================
    const TOWN_HALF = 20;

    // 40×40 草地
    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(40, 40),
      new THREE.MeshStandardMaterial({ color: 0xa3ed9e })
    );
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    // 十字道路
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x7c739e });
    const roadX = new THREE.Mesh(new THREE.BoxGeometry(40, 0.05, 6), roadMat);
    roadX.position.y = 0.025;
    roadX.receiveShadow = true;
    scene.add(roadX);

    const roadZ = new THREE.Mesh(new THREE.BoxGeometry(6, 0.05, 40), roadMat);
    roadZ.position.y = 0.025;
    roadZ.receiveShadow = true;
    scene.add(roadZ);

    // 道路邊緣白線
    const lineMat = new THREE.MeshStandardMaterial({ color: 0xfff8f0 });
    for (let pos = -18; pos <= 18; pos += 4) {
      if (Math.abs(pos) < 4.5) continue;
      const lineH = new THREE.Mesh(new THREE.BoxGeometry(2, 0.06, 0.22), lineMat);
      lineH.position.set(pos, 0.03, 0);
      scene.add(lineH);

      const lineV = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.06, 2), lineMat);
      lineV.position.set(0, 0.03, pos);
      scene.add(lineV);
    }

    // 小鎮邊界圍欄
    const fenceMat = new THREE.MeshStandardMaterial({ color: 0xfff0f8 });
    const fences = [
      { x: 0, z: -TOWN_HALF, w: 40, d: 0.4 },
      { x: 0, z: TOWN_HALF, w: 40, d: 0.4 },
      { x: -TOWN_HALF, z: 0, w: 0.4, d: 40 },
      { x: TOWN_HALF, z: 0, w: 0.4, d: 40 },
    ];
    fences.forEach((f) => {
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(f.w, 0.8, f.d), fenceMat);
      mesh.position.set(f.x, 0.4, f.z);
      scene.add(mesh);
    });

    // =========================================================
    // 3. 具象化雙層歐式雕花噴泉（水柱噴射 + 落水動畫 + 碰撞箱）
    // =========================================================
    const colliders = [];
    const fountainGroup = new THREE.Group();
    scene.add(fountainGroup);

    const poolRim = new THREE.Mesh(
      new THREE.CylinderGeometry(2.5, 2.7, 0.72, 24),
      new THREE.MeshStandardMaterial({ color: 0xfdf7ff, roughness: 0.4 })
    );
    poolRim.position.y = 0.36;
    poolRim.castShadow = true;
    poolRim.receiveShadow = true;
    fountainGroup.add(poolRim);

    const waterMesh = new THREE.Mesh(
      new THREE.CylinderGeometry(2.25, 2.25, 0.56, 24),
      new THREE.MeshStandardMaterial({
        color: 0x48cae4,
        emissive: 0x1b6ca8,
        emissiveIntensity: 0.25,
        roughness: 0.15,
      })
    );
    waterMesh.position.y = 0.28;
    fountainGroup.add(waterMesh);

    const lowerPillar = new THREE.Mesh(
      new THREE.CylinderGeometry(0.38, 0.55, 0.85, 16),
      new THREE.MeshStandardMaterial({ color: 0xffe5ec })
    );
    lowerPillar.position.y = 0.72;
    fountainGroup.add(lowerPillar);

    const lowerBowl = new THREE.Mesh(
      new THREE.CylinderGeometry(1.4, 0.65, 0.32, 16),
      new THREE.MeshStandardMaterial({ color: 0xffb5e8 })
    );
    lowerBowl.position.y = 1.15;
    lowerBowl.castShadow = true;
    fountainGroup.add(lowerBowl);

    const upperPillar = new THREE.Mesh(
      new THREE.CylinderGeometry(0.24, 0.32, 0.75, 12),
      new THREE.MeshStandardMaterial({ color: 0xffe5ec })
    );
    upperPillar.position.y = 1.55;
    fountainGroup.add(upperPillar);

    const upperBowl = new THREE.Mesh(
      new THREE.CylinderGeometry(0.85, 0.35, 0.22, 12),
      new THREE.MeshStandardMaterial({ color: 0xffb5e8 })
    );
    upperBowl.position.y = 1.95;
    upperBowl.castShadow = true;
    fountainGroup.add(upperBowl);

    const topSpout = new THREE.Mesh(
      new THREE.SphereGeometry(0.18, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffd166 })
    );
    topSpout.position.y = 2.15;
    fountainGroup.add(topSpout);

    const fountainJets = [];
    const jetGeo = new THREE.SphereGeometry(0.11, 8, 8);
    const jetMat = new THREE.MeshStandardMaterial({
      color: 0xeefbff,
      emissive: 0x90e0ef,
      emissiveIntensity: 0.45,
    });
    for (let i = 0; i < 28; i++) {
      const droplet = new THREE.Mesh(jetGeo, jetMat);
      const ring = i % 2 === 0 ? 1.65 : 0.95;
      const peak = i % 2 === 0 ? 3.15 : 2.55;
      const angle = (i / 28) * Math.PI * 2;
      droplet.userData = {
        angle,
        ring,
        peak,
        offset: i / 28,
      };
      fountainGroup.add(droplet);
      fountainJets.push(droplet);
    }

    colliders.push({
      minX: -2.65,
      maxX: 2.65,
      minZ: -2.65,
      maxZ: 2.65,
    });

    // =========================================================
    // 4. 建立房子、高架招牌（防穿模）、牆面可愛徽章、門與碰撞箱
    // =========================================================
    const doors = [];

    function makeSignTexture(text, bgColor, neonColor) {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 160;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.strokeStyle = neonColor;
      ctx.lineWidth = 10;
      ctx.strokeRect(10, 10, canvas.width - 20, canvas.height - 20);

      ctx.fillStyle = neonColor;
      ctx.font = "bold 62px 'Microsoft JhengHei', sans-serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.shadowColor = neonColor;
      ctx.shadowBlur = 18;
      ctx.fillText(text, canvas.width / 2, canvas.height / 2);

      const tex = new THREE.CanvasTexture(canvas);
      tex.needsUpdate = true;
      return tex;
    }

    function makeCuteBadgeTexture(symbol, bgColor, iconColor) {
      const canvas = document.createElement("canvas");
      canvas.width = 128;
      canvas.height = 128;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = bgColor;
      ctx.beginPath();
      ctx.arc(64, 64, 56, 0, Math.PI * 2);
      ctx.fill();

      ctx.lineWidth = 6;
      ctx.strokeStyle = "#ffffff";
      ctx.stroke();

      ctx.fillStyle = iconColor;
      ctx.font = "bold 66px 'Microsoft JhengHei', sans-serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.fillText(symbol, 64, 68);

      const tex = new THREE.CanvasTexture(canvas);
      tex.needsUpdate = true;
      return tex;
    }

    function createHouse({ x, z, w, h, d, bodyColor, roofColor, faceZ = 1, badge = null, shop = null }) {
      const house = new THREE.Group();
      house.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: bodyColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      house.add(body);

      const roofHeight = h * 0.62;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.78, roofHeight, 4),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = h + roofHeight / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      house.add(roof);

      const winMat = new THREE.MeshStandardMaterial({
        color: 0xfff7b2,
        emissive: 0xffe066,
        emissiveIntensity: 0.25,
      });
      const winLeft = new THREE.Mesh(new THREE.BoxGeometry(0.85, 0.85, 0.12), winMat);
      winLeft.position.set(-w * 0.28, h * 0.62, (d / 2 + 0.04) * faceZ);
      const winRight = new THREE.Mesh(new THREE.BoxGeometry(0.85, 0.85, 0.12), winMat);
      winRight.position.set(w * 0.28, h * 0.62, (d / 2 + 0.04) * faceZ);
      house.add(winLeft, winRight);

      if (badge) {
        const badgeTex = makeCuteBadgeTexture(badge.symbol, badge.bg, badge.color);
        const badgeMesh = new THREE.Mesh(
          new THREE.CircleGeometry(0.55, 24),
          new THREE.MeshBasicMaterial({ map: badgeTex })
        );
        badgeMesh.position.set(0, h * 0.82, (d / 2 + 0.07) * faceZ);
        if (faceZ === -1) badgeMesh.rotation.y = Math.PI;
        house.add(badgeMesh);
      }

      if (shop) {
        const signW = w * 0.94;
        const signH = 1.35;
        const signY = h + 1.25;
        const signZ = (d / 2 + 0.35) * faceZ;

        const bracketMat = new THREE.MeshStandardMaterial({ color: 0x332244, metalness: 0.5 });
        const barL = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, signY - h, 8), bracketMat);
        barL.position.set(-signW * 0.35, h + (signY - h) / 2, signZ);
        const barR = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, signY - h, 8), bracketMat);
        barR.position.set(signW * 0.35, h + (signY - h) / 2, signZ);
        house.add(barL, barR);

        const signTex = makeSignTexture(shop.signText, shop.signBg, shop.signColor);
        const sign = new THREE.Mesh(
          new THREE.BoxGeometry(signW, signH, 0.22),
          new THREE.MeshBasicMaterial({ map: signTex })
        );
        sign.position.set(0, signY, signZ);
        if (faceZ === -1) sign.rotation.y = Math.PI;
        house.add(sign);

        const doorW = 1.6;
        const doorH = 2.4;
        const frame = new THREE.Mesh(
          new THREE.BoxGeometry(doorW + 0.1, doorH + 0.1, 0.12),
          new THREE.MeshStandardMaterial({ color: 0x120a1f })
        );
        frame.position.set(0, doorH / 2, (d / 2 + 0.02) * faceZ);
        house.add(frame);

        const pivot = new THREE.Group();
        pivot.position.set(-doorW / 2, 0, (d / 2 + 0.08) * faceZ);
        if (faceZ === -1) pivot.rotation.y = Math.PI;

        const doorMesh = new THREE.Mesh(
          new THREE.BoxGeometry(doorW, doorH, 0.16),
          new THREE.MeshStandardMaterial({ color: shop.doorColor })
        );
        doorMesh.position.set(doorW / 2, doorH / 2, 0);
        pivot.add(doorMesh);

        const knob = new THREE.Mesh(
          new THREE.SphereGeometry(0.11, 12, 12),
          new THREE.MeshStandardMaterial({ color: 0xffd700 })
        );
        knob.position.set(doorW - 0.25, doorH * 0.48, 0.14);
        pivot.add(knob);

        house.add(pivot);

        const doorWorldPos = new THREE.Vector3(x, 0, z + (d / 2 + 0.4) * faceZ);
        const insidePos = new THREE.Vector3(x, 0, z + (d / 2 - 0.4) * faceZ);
        const outsidePos = new THREE.Vector3(x, 0, z + (d / 2 + 2.2) * faceZ);

        doors.push({
          id: shop.id,
          label: shop.label,
          url: shop.url,
          pivot,
          faceZ,
          angle: 0,
          targetAngle: 0,
          doorWorldPos,
          insidePos,
          outsidePos,
        });
      }

      scene.add(house);

      colliders.push({
        minX: x - w / 2 - 0.45,
        maxX: x + w / 2 + 0.45,
        minZ: z - d / 2 - 0.45,
        maxZ: z + d / 2 + 0.45,
      });
    }

    createHouse({
      x: -10.5,
      z: -10.5,
      w: 7,
      h: 4.4,
      d: 5.8,
      bodyColor: 0x3b185f,
      roofColor: 0xff5ca8,
      faceZ: 1,
      badge: { symbol: "★", bg: "#ff4db8", color: "#fff7b2" },
      shop: {
        id: "arcade",
        label: "電玩店",
        url: "./game/index.html",
        signText: "GAME 電玩店",
        signBg: "#1b072e",
        signColor: "#ff4db8",
        doorColor: 0xff4db8,
      },
    });

    createHouse({
      x: 10.5,
      z: -10.5,
      w: 6.5,
      h: 4.1,
      d: 5.4,
      bodyColor: 0x2d6a4f,
      roofColor: 0xffb703,
      faceZ: 1,
      badge: { symbol: "♪", bg: "#ffd166", color: "#1d3557" },
      shop: {
        id: "bookstore",
        label: "書店",
        url: "./book/index.html",
        signText: "BOOK 書店",
        signBg: "#163020",
        signColor: "#ffd166",
        doorColor: 0xffd166,
      },
    });

    createHouse({
      x: -10.5,
      z: 10.5,
      w: 5,
      h: 3.6,
      d: 5,
      bodyColor: 0xff8fab,
      roofColor: 0x72efdd,
      faceZ: -1,
      badge: { symbol: "♥", bg: "#fff0f6", color: "#ff4d6d" },
    });
    createHouse({
      x: 10.5,
      z: 10.5,
      w: 5.5,
      h: 3.8,
      d: 5,
      bodyColor: 0x72efdd,
      roofColor: 0xff9f1c,
      faceZ: -1,
      badge: { symbol: "✿", bg: "#fff9db", color: "#f77f00" },
    });
    createHouse({
      x: -15.8,
      z: 10.5,
      w: 3.8,
      h: 3.2,
      d: 4,
      bodyColor: 0xffd166,
      roofColor: 0xc77dff,
      faceZ: -1,
      badge: { symbol: "☀", bg: "#ffffff", color: "#ff9f1c" },
    });
    createHouse({
      x: 15.8,
      z: 10.5,
      w: 3.8,
      h: 3.3,
      d: 4,
      bodyColor: 0xc77dff,
      roofColor: 0xff758f,
      faceZ: -1,
      badge: { symbol: "✦", bg: "#f3d9fa", color: "#845ef7" },
    });

    // =========================================================
    // 5. 夢幻遊樂設施區（旋轉木馬、摩天輪、跳跳床、盪鞦韆）
    // =========================================================
    // 5-1. 旋轉木馬（位於左上方空地 (-16.5, -13.5)）
    const carouselGroup = new THREE.Group();
    carouselGroup.position.set(-16.5, 0, -13.5);

    const carouselBase = new THREE.Mesh(
      new THREE.CylinderGeometry(2.3, 2.45, 0.35, 20),
      new THREE.MeshStandardMaterial({ color: 0xff8fab })
    );
    carouselBase.position.y = 0.175;
    carouselBase.castShadow = true;
    carouselBase.receiveShadow = true;
    carouselGroup.add(carouselBase);

    const carouselSpinner = new THREE.Group();
    carouselGroup.add(carouselSpinner);

    const centerPole = new THREE.Mesh(
      new THREE.CylinderGeometry(0.32, 0.38, 3.2, 12),
      new THREE.MeshStandardMaterial({ color: 0xffd166 })
    );
    centerPole.position.y = 1.6;
    carouselSpinner.add(centerPole);

    const carouselRoof = new THREE.Mesh(
      new THREE.ConeGeometry(2.55, 1.35, 16),
      new THREE.MeshStandardMaterial({ color: 0xc77dff })
    );
    carouselRoof.position.y = 3.75;
    carouselRoof.castShadow = true;
    carouselSpinner.add(carouselRoof);

    const carouselHorses = [];
    const horseColors = [0xffffff, 0xffd166, 0x72efdd, 0xff5ca8, 0xffe5ec, 0x90e0ef];
    for (let i = 0; i < 6; i++) {
      const ang = (i / 6) * Math.PI * 2;
      const hx = Math.cos(ang) * 1.55;
      const hz = Math.sin(ang) * 1.55;

      const rod = new THREE.Mesh(
        new THREE.CylinderGeometry(0.04, 0.04, 2.8, 8),
        new THREE.MeshStandardMaterial({ color: 0xfff8f0 })
      );
      rod.position.set(hx, 1.65, hz);
      carouselSpinner.add(rod);

      const horseHolder = new THREE.Group();
      horseHolder.position.set(hx, 1.15, hz);
      horseHolder.rotation.y = -ang + Math.PI / 2;

      const hMat = new THREE.MeshStandardMaterial({ color: horseColors[i] });
      const hBody = new THREE.Mesh(new THREE.BoxGeometry(0.34, 0.28, 0.62), hMat);
      hBody.castShadow = true;
      const hHead = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.34, 0.24), hMat);
      hHead.position.set(0, 0.22, 0.28);
      hHead.rotation.x = 0.35;
      horseHolder.add(hBody, hHead);

      carouselSpinner.add(horseHolder);
      carouselHorses.push({ mesh: horseHolder, phase: i * 1.1 });
    }
    scene.add(carouselGroup);

    colliders.push({
      minX: -18.8,
      maxX: -14.2,
      minZ: -15.8,
      maxZ: -11.2,
    });

    // 5-2. 夢幻摩天輪（位於右上方空地 (16.5, -13.5)）
    const ferrisGroup = new THREE.Group();
    ferrisGroup.position.set(16.5, 0, -13.5);

    const legMatFerris = new THREE.MeshStandardMaterial({ color: 0xff758f });
    const legA = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.18, 4.8, 8), legMatFerris);
    legA.position.set(0, 2.2, 1.25);
    legA.rotation.x = 0.25;
    legA.castShadow = true;

    const legB = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.18, 4.8, 8), legMatFerris);
    legB.position.set(0, 2.2, -1.25);
    legB.rotation.x = -0.25;
    legB.castShadow = true;

    const hubY = 4.1;
    const axle = new THREE.Mesh(
      new THREE.CylinderGeometry(0.22, 0.22, 2.8, 12),
      new THREE.MeshStandardMaterial({ color: 0xffd166 })
    );
    axle.position.y = hubY;
    axle.rotation.x = Math.PI / 2;

    ferrisGroup.add(legA, legB, axle);

    const ferrisWheel = new THREE.Group();
    ferrisWheel.position.y = hubY;
    ferrisGroup.add(ferrisWheel);

    const wheelRadius = 2.6;
    const rimMesh = new THREE.Mesh(
      new THREE.TorusGeometry(wheelRadius, 0.1, 10, 28),
      new THREE.MeshStandardMaterial({ color: 0xc77dff })
    );
    ferrisWheel.add(rimMesh);

    const cabins = [];
    const cabinColors = [0xff5ca8, 0xffd166, 0x4cc9f0, 0x72efdd, 0xff9f1c, 0xff8fab, 0xc77dff, 0x90e0ef];
    for (let i = 0; i < 8; i++) {
      const ang = (i / 8) * Math.PI * 2;
      const sx = Math.cos(ang) * wheelRadius;
      const sy = Math.sin(ang) * wheelRadius;

      const spoke = new THREE.Mesh(
        new THREE.CylinderGeometry(0.04, 0.04, wheelRadius * 2, 6),
        new THREE.MeshStandardMaterial({ color: 0xfff8f0 })
      );
      spoke.rotation.z = ang + Math.PI / 2;
      ferrisWheel.add(spoke);

      const cabin = new THREE.Mesh(
        new THREE.BoxGeometry(0.68, 0.56, 0.72),
        new THREE.MeshStandardMaterial({ color: cabinColors[i] })
      );
      cabin.position.set(sx, sy - 0.35, 0);
      cabin.castShadow = true;
      ferrisWheel.add(cabin);
      cabins.push(cabin);
    }

    scene.add(ferrisGroup);

    colliders.push({
      minX: 14.5,
      maxX: 18.5,
      minZ: -15.5,
      maxZ: -11.5,
    });

    // 5-3. 彩虹跳跳床（位於左下方道路旁空地 (-5.5, 14.5)）
    const trampGroup = new THREE.Group();
    trampGroup.position.set(-5.5, 0, 14.5);

    const trampPad = new THREE.Mesh(
      new THREE.CylinderGeometry(1.75, 1.75, 0.35, 20),
      new THREE.MeshStandardMaterial({ color: 0x4cc9f0 })
    );
    trampPad.position.y = 0.25;
    trampPad.receiveShadow = true;
    trampGroup.add(trampPad);

    const trampRing = new THREE.Mesh(
      new THREE.TorusGeometry(1.8, 0.16, 10, 24),
      new THREE.MeshStandardMaterial({ color: 0xff5ca8 })
    );
    trampRing.position.y = 0.42;
    trampRing.rotation.x = Math.PI / 2;
    trampGroup.add(trampRing);

    scene.add(trampGroup);

    // 5-4. 夢幻盪鞦韆（位於右下方道路旁空地 (5.5, 14.5)）
    const swingGroup = new THREE.Group();
    swingGroup.position.set(5.5, 0, 14.5);

    const frameMatSwing = new THREE.MeshStandardMaterial({ color: 0xff9f1c });
    const post1 = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.11, 2.7, 8), frameMatSwing);
    post1.position.set(-1.35, 1.35, 0);
    post1.castShadow = true;

    const post2 = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.11, 2.7, 8), frameMatSwing);
    post2.position.set(1.35, 1.35, 0);
    post2.castShadow = true;

    const topBar = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.1, 2.9, 8), frameMatSwing);
    topBar.position.set(0, 2.68, 0);
    topBar.rotation.z = Math.PI / 2;
    topBar.castShadow = true;

    swingGroup.add(post1, post2, topBar);

    const swingPivot = new THREE.Group();
    swingPivot.position.set(0, 2.65, 0);

    const ropeMat = new THREE.MeshStandardMaterial({ color: 0xfff8f0 });
    const ropeL = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.025, 1.75, 6), ropeMat);
    ropeL.position.set(-0.45, -0.88, 0);

    const ropeR = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.025, 1.75, 6), ropeMat);
    ropeR.position.set(0.45, -0.88, 0);

    const seat = new THREE.Mesh(
      new THREE.BoxGeometry(1.1, 0.12, 0.45),
      new THREE.MeshStandardMaterial({ color: 0xff5ca8 })
    );
    seat.position.set(0, -1.75, 0);
    seat.castShadow = true;

    swingPivot.add(ropeL, ropeR, seat);
    swingGroup.add(swingPivot);
    scene.add(swingGroup);

    colliders.push({
      minX: 3.9,
      maxX: 7.1,
      minZ: 13.7,
      maxZ: 15.3,
    });

    // =========================================================
    // 6. 夢幻小鎮樹木、具象化繽紛花草叢與飛舞蝴蝶
    // =========================================================
    function createTree(x, z, leafColor1 = 0x52d681, leafColor2 = 0xa8ff78) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.25, 0.32, 1.5, 8),
        new THREE.MeshStandardMaterial({ color: 0x9c6644 })
      );
      trunk.position.y = 0.75;
      trunk.castShadow = true;
      tree.add(trunk);

      const lowerLeaf = new THREE.Mesh(
        new THREE.ConeGeometry(1.3, 2.4, 8),
        new THREE.MeshStandardMaterial({ color: leafColor1 })
      );
      lowerLeaf.position.y = 2.4;
      lowerLeaf.castShadow = true;
      tree.add(lowerLeaf);

      const upperLeaf = new THREE.Mesh(
        new THREE.ConeGeometry(0.95, 1.8, 8),
        new THREE.MeshStandardMaterial({ color: leafColor2 })
      );
      upperLeaf.position.y = 3.6;
      upperLeaf.castShadow = true;
      tree.add(upperLeaf);

      scene.add(tree);
    }

    const treePositions = [
      [-17.5, -5.5, 0x52d681, 0xffb5e8],
      [-4.8, -6.5, 0x52d681, 0xb8f2e6],
      [4.8, -6.5, 0x52d681, 0xfff3b0],
      [17.5, -5.5, 0x52d681, 0xffb5e8],
      [-4.8, 6.5, 0x52d681, 0xd8bbff],
      [4.8, 6.5, 0x52d681, 0xb8f2e6],
      [17.5, 5.5, 0x52d681, 0xfff3b0],
      [-4.8, -15.5, 0x52d681, 0xffb5e8],
      [4.8, -15.5, 0x52d681, 0xfff3b0],
      [17.5, 17, 0x52d681, 0xffb5e8],
      [-17.5, 17, 0x52d681, 0xb8f2e6],
    ];
    treePositions.forEach(([x, z, c1, c2]) => createTree(x, z, c1, c2));

    const flowerColors = [0xff4d6d, 0xffd166, 0x4cc9f0, 0xc77dff, 0xff758f, 0xff9f1c];
    function createFlowerPatch(cx, cz, count = 8) {
      const patchGroup = new THREE.Group();
      patchGroup.position.set(cx, 0, cz);

      for (let i = 0; i < count; i++) {
        const angle = (i / count) * Math.PI * 2 + Math.random() * 0.35;
        const dist = 0.35 + Math.random() * 1.35;
        const fx = Math.cos(angle) * dist;
        const fz = Math.sin(angle) * dist;

        const flower = new THREE.Group();
        flower.position.set(fx, 0, fz);

        const leafGeo = new THREE.BoxGeometry(0.24, 0.05, 0.42);
        const leafMat = new THREE.MeshStandardMaterial({ color: 0x38b000 });
        for (let j = 0; j < 3; j++) {
          const leaf = new THREE.Mesh(leafGeo, leafMat);
          leaf.position.y = 0.08;
          leaf.rotation.y = (j / 3) * Math.PI * 2;
          leaf.rotation.x = 0.15;
          flower.add(leaf);
        }

        const stem = new THREE.Mesh(
          new THREE.CylinderGeometry(0.025, 0.025, 0.45, 6),
          new THREE.MeshStandardMaterial({ color: 0x52b788 })
        );
        stem.position.y = 0.22;
        flower.add(stem);

        const petalMat = new THREE.MeshStandardMaterial({
          color: flowerColors[(i + Math.floor(Math.abs(cx + cz))) % flowerColors.length],
        });
        const petalGeo = new THREE.BoxGeometry(0.12, 0.04, 0.24);
        const petalGroup = new THREE.Group();
        petalGroup.position.y = 0.44;

        for (let p = 0; p < 5; p++) {
          const petal = new THREE.Mesh(petalGeo, petalMat);
          petal.rotation.y = (p / 5) * Math.PI * 2;
          petal.position.set(
            Math.sin((p / 5) * Math.PI * 2) * 0.08,
            0,
            Math.cos((p / 5) * Math.PI * 2) * 0.08
          );
          petalGroup.add(petal);
        }

        const centerCore = new THREE.Mesh(
          new THREE.SphereGeometry(0.065, 8, 8),
          new THREE.MeshStandardMaterial({ color: 0xffd166 })
        );
        centerCore.position.y = 0.03;
        petalGroup.add(centerCore);
        flower.add(petalGroup);

        patchGroup.add(flower);
      }
      scene.add(patchGroup);
    }

    const flowerCenters = [
      [-10.5, -6.5], [-13.5, -10.5], [-7.5, -10.5],
      [10.5, -6.5], [13.5, -10.5], [7.5, -10.5],
      [-10.5, 7.2], [10.5, 7.2], [-15.8, 7.5], [15.8, 7.5],
      [-6.5, -4.5], [6.5, 4.5],
    ];
    flowerCenters.forEach(([x, z]) => createFlowerPatch(x, z, 8));

    const butterflies = [];
    const butterflyPalette = [0xff5ca8, 0xffd166, 0x4cc9f0, 0xc77dff, 0xff9f1c];

    for (let i = 0; i < 15; i++) {
      const bGroup = new THREE.Group();

      const wingMat = new THREE.MeshStandardMaterial({
        color: butterflyPalette[i % butterflyPalette.length],
        side: THREE.DoubleSide,
      });

      const foreWingGeo = new THREE.PlaneGeometry(0.24, 0.16);
      const hindWingGeo = new THREE.PlaneGeometry(0.16, 0.12);

      const leftWingGroup = new THREE.Group();
      const lFore = new THREE.Mesh(foreWingGeo, wingMat);
      lFore.position.set(-0.12, 0, 0.05);
      const lHind = new THREE.Mesh(hindWingGeo, wingMat);
      lHind.position.set(-0.08, 0, -0.07);
      leftWingGroup.add(lFore, lHind);

      const rightWingGroup = new THREE.Group();
      const rFore = new THREE.Mesh(foreWingGeo, wingMat);
      rFore.position.set(0.12, 0, 0.05);
      const rHind = new THREE.Mesh(hindWingGeo, wingMat);
      rHind.position.set(0.08, 0, -0.07);
      rightWingGroup.add(rFore, rHind);

      bGroup.add(leftWingGroup, rightWingGroup);

      const bodyMesh = new THREE.Mesh(
        new THREE.CylinderGeometry(0.02, 0.02, 0.22, 6),
        new THREE.MeshStandardMaterial({ color: 0x332244 })
      );
      bodyMesh.rotation.x = Math.PI / 2;
      bGroup.add(bodyMesh);

      const startX = (Math.random() - 0.5) * 26;
      const startZ = (Math.random() - 0.5) * 26;
      bGroup.position.set(startX, 1.3 + Math.random() * 1.3, startZ);
      scene.add(bGroup);

      butterflies.push({
        group: bGroup,
        leftWing: leftWingGroup,
        rightWing: rightWingGroup,
        centerX: startX,
        centerZ: startZ,
        orbitRadius: 1.4 + Math.random() * 2.2,
        orbitSpeed: 0.55 + Math.random() * 0.55,
        baseY: bGroup.position.y,
        phase: Math.random() * Math.PI * 2,
      });
    }

    // =========================================================
    // 7. 路邊攤販（彩色遮陽傘 + 攤位桌 + 商品 + 碰撞箱）
    // =========================================================
    function createStall(x, z, canopyColor, goodsColor) {
      const stall = new THREE.Group();
      stall.position.set(x, 0, z);

      const counter = new THREE.Mesh(
        new THREE.BoxGeometry(2.2, 0.95, 1.2),
        new THREE.MeshStandardMaterial({ color: 0xc98a5b })
      );
      counter.position.y = 0.475;
      counter.castShadow = true;
      counter.receiveShadow = true;
      stall.add(counter);

      const good1 = new THREE.Mesh(
        new THREE.BoxGeometry(0.45, 0.35, 0.45),
        new THREE.MeshStandardMaterial({ color: goodsColor })
      );
      good1.position.set(-0.5, 1.12, 0.1);
      const good2 = new THREE.Mesh(
        new THREE.SphereGeometry(0.24, 10, 10),
        new THREE.MeshStandardMaterial({ color: 0xffd166 })
      );
      good2.position.set(0.4, 1.15, -0.1);
      stall.add(good1, good2);

      const pole = new THREE.Mesh(
        new THREE.CylinderGeometry(0.06, 0.06, 2.3, 8),
        new THREE.MeshStandardMaterial({ color: 0xeeeeee })
      );
      pole.position.set(0, 1.45, -0.35);
      stall.add(pole);

      const canopy = new THREE.Mesh(
        new THREE.ConeGeometry(1.85, 0.9, 8),
        new THREE.MeshStandardMaterial({ color: canopyColor })
      );
      canopy.position.set(0, 2.55, -0.1);
      canopy.castShadow = true;
      stall.add(canopy);

      scene.add(stall);

      colliders.push({
        minX: x - 1.3,
        maxX: x + 1.3,
        minZ: z - 0.85,
        maxZ: z + 0.85,
      });
    }

    createStall(-6.5, 1.8, 0xff5ca8, 0x72efdd);
    createStall(6.5, -1.8, 0x4cc9f0, 0xff8fab);
    createStall(2.2, 8.5, 0xffb703, 0xc77dff);

    // =========================================================
    // 8. 路上走動的居民與各種小寵物
    // =========================================================
    const walkers = [];

    function createTownsperson(startX, startZ, axis, minCoord, maxCoord, shirtColor, hairColor) {
      const person = new THREE.Group();
      person.position.set(startX, 0, startZ);

      const torso = new THREE.Mesh(
        new THREE.BoxGeometry(0.62, 0.82, 0.4),
        new THREE.MeshStandardMaterial({ color: shirtColor })
      );
      torso.position.y = 1.05;
      torso.castShadow = true;
      person.add(torso);

      const pHead = new THREE.Mesh(
        new THREE.SphereGeometry(0.32, 14, 14),
        new THREE.MeshStandardMaterial({ color: 0xffdfc4 })
      );
      pHead.position.y = 1.78;
      pHead.castShadow = true;
      person.add(pHead);

      const hair = new THREE.Mesh(
        new THREE.SphereGeometry(0.34, 14, 12, 0, Math.PI * 2, 0, Math.PI * 0.55),
        new THREE.MeshStandardMaterial({ color: hairColor })
      );
      hair.position.y = 1.82;
      person.add(hair);

      const limbGeo = new THREE.CylinderGeometry(0.09, 0.09, 0.62, 8);
      const legMat = new THREE.MeshStandardMaterial({ color: 0x3a405a });
      const armMat = new THREE.MeshStandardMaterial({ color: 0xffdfc4 });

      function makePart(x, y, mat) {
        const pivot = new THREE.Group();
        pivot.position.set(x, y, 0);
        const mesh = new THREE.Mesh(limbGeo, mat);
        mesh.position.y = -0.31;
        pivot.add(mesh);
        person.add(pivot);
        return pivot;
      }

      const lArm = makePart(-0.42, 1.38, armMat);
      const rArm = makePart(0.42, 1.38, armMat);
      const lLeg = makePart(-0.17, 0.64, legMat);
      const rLeg = makePart(0.17, 0.64, legMat);

      scene.add(person);

      walkers.push({
        group: person,
        axis,
        minCoord,
        maxCoord,
        dir: 1,
        speed: 1.8 + Math.random() * 0.7,
        phase: Math.random() * Math.PI * 2,
        lArm,
        rArm,
        lLeg,
        rLeg,
        isPet: false,
      });
    }

    function createPet(startX, startZ, axis, minCoord, maxCoord, furColor, earType) {
      const pet = new THREE.Group();
      pet.position.set(startX, 0, startZ);

      const mat = new THREE.MeshStandardMaterial({ color: furColor });
      const pBody = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.3, 0.58), mat);
      pBody.position.y = 0.26;
      pBody.castShadow = true;
      pet.add(pBody);

      const pHead = new THREE.Mesh(new THREE.SphereGeometry(0.2, 12, 12), mat);
      pHead.position.set(0, 0.46, 0.28);
      pHead.castShadow = true;
      pet.add(pHead);

      if (earType === "rabbit") {
        const earGeo = new THREE.BoxGeometry(0.07, 0.26, 0.07);
        const e1 = new THREE.Mesh(earGeo, mat);
        e1.position.set(-0.09, 0.72, 0.26);
        const e2 = new THREE.Mesh(earGeo, mat);
        e2.position.set(0.09, 0.72, 0.26);
        pet.add(e1, e2);
      } else {
        const earGeo = new THREE.ConeGeometry(0.08, 0.15, 4);
        const e1 = new THREE.Mesh(earGeo, mat);
        e1.position.set(-0.11, 0.65, 0.26);
        const e2 = new THREE.Mesh(earGeo, mat);
        e2.position.set(0.11, 0.65, 0.26);
        pet.add(e1, e2);
      }

      const tail = new THREE.Mesh(new THREE.SphereGeometry(0.08, 8, 8), mat);
      tail.position.set(0, 0.36, -0.34);
      pet.add(tail);

      scene.add(pet);

      walkers.push({
        group: pet,
        axis,
        minCoord,
        maxCoord,
        dir: -1,
        speed: 2.2 + Math.random() * 0.8,
        phase: Math.random() * Math.PI * 2,
        isPet: true,
      });
    }

    createTownsperson(-14, 1.4, "x", -16, -4.5, 0xff758f, 0x3d2314);
    createTownsperson(14, -1.4, "x", 4.5, 16, 0x4cc9f0, 0x1d1e2c);
    createTownsperson(-1.4, 14, "z", 4.5, 16, 0xffb703, 0x6f4518);
    createTownsperson(1.4, -14, "z", -16, -4.5, 0xc77dff, 0x2b2d42);

    createPet(-12, 2.2, "x", -15, -5, 0xd4a373, "dog");
    createPet(11, -2.2, "x", 5, 15, 0xffffff, "rabbit");
    createPet(-2.2, 11, "z", 5, 15, 0xb5838d, "bear");
    createPet(2.2, -11, "z", -15, -5, 0xf4a261, "dog");

    // =========================================================
    // 9. 女生主角（兩個辮子、粉紅髮箍、裙裝、圓柱手腳）
    // =========================================================
    const player = new THREE.Group();
    player.position.set(0, 0, 5.5);

    const topBody = new THREE.Mesh(
      new THREE.BoxGeometry(0.68, 0.48, 0.42),
      new THREE.MeshStandardMaterial({ color: 0xff758f })
    );
    topBody.position.y = 1.32;
    topBody.castShadow = true;
    player.add(topBody);

    const skirt = new THREE.Mesh(
      new THREE.ConeGeometry(0.58, 0.56, 16),
      new THREE.MeshStandardMaterial({ color: 0x8e44ff })
    );
    skirt.position.y = 0.86;
    skirt.castShadow = true;
    player.add(skirt);

    const waistRibbon = new THREE.Mesh(
      new THREE.CylinderGeometry(0.36, 0.37, 0.08, 16),
      new THREE.MeshStandardMaterial({ color: 0xffd166 })
    );
    waistRibbon.position.y = 1.12;
    player.add(waistRibbon);

    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.36, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffdfc4 })
    );
    head.position.y = 1.92;
    head.castShadow = true;
    player.add(head);

    const hairCap = new THREE.Mesh(
      new THREE.SphereGeometry(0.38, 16, 14, 0, Math.PI * 2, 0, Math.PI * 0.62),
      new THREE.MeshStandardMaterial({ color: 0x6f4518 })
    );
    hairCap.position.set(0, 1.96, -0.02);
    player.add(hairCap);

    const headband = new THREE.Mesh(
      new THREE.TorusGeometry(0.37, 0.045, 10, 24, Math.PI),
      new THREE.MeshStandardMaterial({ color: 0xff5ca8 })
    );
    headband.position.y = 1.95;
    headband.rotation.z = Math.PI;
    player.add(headband);

    const bowLeft = new THREE.Mesh(
      new THREE.BoxGeometry(0.14, 0.09, 0.06),
      new THREE.MeshStandardMaterial({ color: 0xff85c0 })
    );
    bowLeft.position.set(-0.08, 2.33, 0.05);
    bowLeft.rotation.z = 0.25;

    const bowRight = new THREE.Mesh(
      new THREE.BoxGeometry(0.14, 0.09, 0.06),
      new THREE.MeshStandardMaterial({ color: 0xff85c0 })
    );
    bowRight.position.set(0.08, 2.33, 0.05);
    bowRight.rotation.z = -0.25;

    const bowCenter = new THREE.Mesh(
      new THREE.SphereGeometry(0.05, 8, 8),
      new THREE.MeshStandardMaterial({ color: 0xffd166 })
    );
    bowCenter.position.set(0, 2.33, 0.06);
    player.add(bowLeft, bowRight, bowCenter);

    function createBraid(sideSign) {
      const braidPivot = new THREE.Group();
      braidPivot.position.set(sideSign * 0.38, 1.9, -0.04);

      const tie = new THREE.Mesh(
        new THREE.SphereGeometry(0.075, 8, 8),
        new THREE.MeshStandardMaterial({ color: 0xff5ca8 })
      );
      braidPivot.add(tie);

      const strand1 = new THREE.Mesh(
        new THREE.CylinderGeometry(0.09, 0.075, 0.34, 8),
        new THREE.MeshStandardMaterial({ color: 0x6f4518 })
      );
      strand1.position.set(sideSign * 0.05, -0.18, -0.02);
      strand1.rotation.z = -sideSign * 0.16;
      strand1.castShadow = true;

      const strand2 = new THREE.Mesh(
        new THREE.CylinderGeometry(0.075, 0.055, 0.3, 8),
        new THREE.MeshStandardMaterial({ color: 0x582f0e })
      );
      strand2.position.set(sideSign * 0.09, -0.45, -0.03);
      strand2.rotation.z = -sideSign * 0.12;
      strand2.castShadow = true;

      const tipRibbon = new THREE.Mesh(
        new THREE.SphereGeometry(0.06, 8, 8),
        new THREE.MeshStandardMaterial({ color: 0xffd166 })
      );
      tipRibbon.position.set(sideSign * 0.1, -0.6, -0.03);

      braidPivot.add(strand1, strand2, tipRibbon);
      player.add(braidPivot);
      return braidPivot;
    }

    const leftBraid = createBraid(-1);
    const rightBraid = createBraid(1);

    const eyeMat = new THREE.MeshStandardMaterial({ color: 0x222222 });
    const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
    eyeL.position.set(-0.12, 1.92, 0.33);
    const eyeR = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
    eyeR.position.set(0.12, 1.92, 0.33);
    player.add(eyeL, eyeR);

    const limbGeo = new THREE.CylinderGeometry(0.095, 0.095, 0.65, 10);
    const armMat = new THREE.MeshStandardMaterial({ color: 0xffdfc4 });
    const legMat = new THREE.MeshStandardMaterial({ color: 0x4a3f78 });

    function makeLimb(x, y, mat) {
      const pivot = new THREE.Group();
      pivot.position.set(x, y, 0);
      const mesh = new THREE.Mesh(limbGeo, mat);
      mesh.position.y = -0.32;
      mesh.castShadow = true;
      pivot.add(mesh);
      player.add(pivot);
      return pivot;
    }

    const leftArm = makeLimb(-0.46, 1.48, armMat);
    const rightArm = makeLimb(0.46, 1.48, armMat);
    const leftLeg = makeLimb(-0.18, 0.65, legMat);
    const rightLeg = makeLimb(0.18, 0.65, legMat);

    scene.add(player);

    // =========================================================
    // 10. 隨行小貓（穿可愛小衣服）
    // =========================================================
    const cat = new THREE.Group();
    cat.position.set(1.1, 0, 6.1);

    const catMat = new THREE.MeshStandardMaterial({ color: 0xffb703 });
    const catBody = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.32, 0.65), catMat);
    catBody.position.y = 0.28;
    catBody.castShadow = true;
    cat.add(catBody);

    const catShirt = new THREE.Mesh(
      new THREE.BoxGeometry(0.46, 0.35, 0.44),
      new THREE.MeshStandardMaterial({ color: 0xff5ca8 })
    );
    catShirt.position.set(0, 0.3, 0.04);
    catShirt.castShadow = true;
    cat.add(catShirt);

    const catCollar = new THREE.Mesh(
      new THREE.BoxGeometry(0.48, 0.08, 0.46),
      new THREE.MeshStandardMaterial({ color: 0xffd166 })
    );
    catCollar.position.set(0, 0.46, 0.12);
    cat.add(catCollar);

    const catHead = new THREE.Mesh(new THREE.SphereGeometry(0.22, 12, 12), catMat);
    catHead.position.set(0, 0.54, 0.34);
    catHead.castShadow = true;
    cat.add(catHead);

    const earGeo = new THREE.ConeGeometry(0.08, 0.16, 4);
    const earL = new THREE.Mesh(earGeo, catMat);
    earL.position.set(-0.12, 0.76, 0.32);
    const earR = new THREE.Mesh(earGeo, catMat);
    earR.position.set(0.12, 0.76, 0.32);
    cat.add(earL, earR);

    const catTail = new THREE.Mesh(
      new THREE.CylinderGeometry(0.04, 0.04, 0.45, 8),
      catMat
    );
    catTail.position.set(0, 0.48, -0.38);
    catTail.rotation.x = -0.6;
    cat.add(catTail);

    scene.add(cat);

    // =========================================================
    // 11. 輸入控制：鍵盤、滑鼠視角與點擊移動、手機按鈕
    // =========================================================
    const keys = {};
    let moveTarget = null;

    let camYaw = 0;
    let camPitchOffset = 0;
    let lastPointerX = null;
    let pointerDownX = 0;
    let pointerDownY = 0;

    window.addEventListener("keydown", (e) => {
      keys[e.code] = true;
      keys[e.key] = true;
      if (e.key === "e" || e.key === "E") {
        openNearestDoor();
      }
      if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", "KeyW", "KeyA", "KeyS", "KeyD"].includes(e.code)) {
        moveTarget = null;
      }
    });

    window.addEventListener("keyup", (e) => {
      keys[e.code] = false;
      keys[e.key] = false;
    });

    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();

    renderer.domElement.addEventListener("pointermove", (e) => {
      if (state !== "explore") return;
      if (lastPointerX !== null) {
        const deltaX = e.clientX - lastPointerX;
        camYaw -= deltaX * 0.0055;
      }
      lastPointerX = e.clientX;

      const normY = (e.clientY / window.innerHeight) * 2 - 1;
      camPitchOffset = THREE.MathUtils.clamp(normY * 2.2, -2.0, 2.5);
    });

    renderer.domElement.addEventListener("pointerdown", (e) => {
      if (state !== "explore" || e.target !== renderer.domElement) return;
      lastPointerX = e.clientX;
      pointerDownX = e.clientX;
      pointerDownY = e.clientY;
    });

    renderer.domElement.addEventListener("pointerup", (e) => {
      if (state !== "explore" || e.target !== renderer.domElement) return;
      const movedDist = Math.hypot(e.clientX - pointerDownX, e.clientY - pointerDownY);
      if (movedDist < 8) {
        pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
        pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
        raycaster.setFromCamera(pointer, camera);
        const hits = raycaster.intersectObject(ground);
        if (hits.length > 0) {
          const pt = hits[0].point;
          moveTarget = new THREE.Vector3(
            THREE.MathUtils.clamp(pt.x, -TOWN_HALF + 1, TOWN_HALF - 1),
            0,
            THREE.MathUtils.clamp(pt.z, -TOWN_HALF + 1, TOWN_HALF - 1)
          );
        }
      }
    });

    document.querySelectorAll(".dpad-btn").forEach((btn) => {
      const key = btn.dataset.key;
      const press = (ev) => { ev.preventDefault(); keys[key] = true; moveTarget = null; };
      const release = (ev) => { ev.preventDefault(); keys[key] = false; };
      btn.addEventListener("pointerdown", press);
      btn.addEventListener("pointerup", release);
      btn.addEventListener("pointerleave", release);
      btn.addEventListener("pointercancel", release);
    });

    document.getElementById("btn-e").addEventListener("pointerdown", (ev) => {
      ev.preventDefault();
      openNearestDoor();
    });

    // =========================================================
    // 12. 碰撞檢查、開門進店與過關返回流程
    // =========================================================
    function isBlocked(x, z) {
      if (x < -TOWN_HALF + 0.8 || x > TOWN_HALF - 0.8 || z < -TOWN_HALF + 0.8 || z > TOWN_HALF - 0.8) {
        return true;
      }
      for (const box of colliders) {
        if (x > box.minX && x < box.maxX && z > box.minZ && z < box.maxZ) {
          return true;
        }
      }
      return false;
    }

    const hintEl = document.getElementById("hint");
    const bannerEl = document.getElementById("banner");
    const fadeEl = document.getElementById("fade-overlay");
    const gameOverlay = document.getElementById("game-overlay");
    const gameFrame = document.getElementById("game-frame");

    let state = "explore";
    let currentDoor = null;
    let exitTimer = 0;

    function findNearbyDoor() {
      let nearest = null;
      let minDist = Infinity;
      for (const d of doors) {
        const dist = player.position.distanceTo(d.doorWorldPos);
        if (dist <= 2.0 && dist < minDist) {
          nearest = d;
          minDist = dist;
        }
      }
      return nearest;
    }

    function openNearestDoor() {
      if (state !== "explore") return;
      const door = findNearbyDoor();
      if (!door) return;

      currentDoor = door;
      currentDoor.targetAngle = -Math.PI * 0.55;
      state = "entering";
      moveTarget = null;
      hintEl.style.display = "none";
    }

    function launchIframe(url) {
      fadeEl.style.opacity = "1";
      setTimeout(() => {
        gameOverlay.style.display = "block";
        gameFrame.src = url;
        gameFrame.onload = () => {
          gameFrame.focus();
          if (gameFrame.contentWindow) {
            gameFrame.contentWindow.focus();
          }
        };
        fadeEl.style.opacity = "0";
      }, 400);
    }

    window.addEventListener("message", (event) => {
      const msg = event.data;
      if (!msg || msg.type !== "game-cleared") return;

      gameOverlay.style.display = "none";
      gameFrame.src = "";

      const score = msg.score ?? 0;
      const total = msg.total ?? 3;
      bannerEl.textContent = `闖關完成！得分 ${score} / ${total}`;
      bannerEl.style.display = "block";

      if (currentDoor) {
        player.position.copy(currentDoor.insidePos);
        player.rotation.y = currentDoor.faceZ === 1 ? 0 : Math.PI;
        currentDoor.targetAngle = -Math.PI * 0.55;
      }

      state = "exiting";
      exitTimer = 0;

      setTimeout(() => {
        bannerEl.style.display = "none";
      }, 5000);
    });

    // =========================================================
    // 13. 主動畫迴圈
    // =========================================================
    const clock = new THREE.Clock();
    let walkPhase = 0;
    let totalTime = 0;

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      totalTime += dt;

      // 更新噴泉拋物線噴射水流動畫
      for (const drop of fountainJets) {
        const u = (drop.userData.offset + totalTime * 0.82) % 1;
        const r = 0.25 + u * drop.userData.ring;
        const y = 2.15 + 4 * u * (1 - u) * (drop.userData.peak - 2.15);
        drop.position.set(
          Math.cos(drop.userData.angle) * r,
          y,
          Math.sin(drop.userData.angle) * r
        );
      }

      // 更新旋轉木馬轉動與小馬起伏
      carouselSpinner.rotation.y += dt * 0.9;
      for (const h of carouselHorses) {
        h.mesh.position.y = 1.15 + Math.sin(totalTime * 3.5 + h.phase) * 0.22;
      }

      // 更新摩天輪轉動與座艙保持朝下
      ferrisWheel.rotation.z += dt * 0.35;
      for (const c of cabins) {
        c.rotation.z = -ferrisWheel.rotation.z;
      }

      // 更新盪鞦韆前後擺盪
      swingPivot.rotation.x = Math.sin(totalTime * 2.4) * 0.45;

      // 更新具象化蝴蝶飛舞動畫與翅膀拍動
      for (const b of butterflies) {
        const t = totalTime * b.orbitSpeed + b.phase;
        b.group.position.x = b.centerX + Math.cos(t) * b.orbitRadius;
        b.group.position.z = b.centerZ + Math.sin(t) * b.orbitRadius;
        b.group.position.y = b.baseY + Math.sin(t * 2.5) * 0.4;
        b.group.rotation.y = -t + Math.PI / 2;

        const flap = Math.sin(totalTime * 18 + b.phase) * 0.72;
        b.leftWing.rotation.z = flap;
        b.rightWing.rotation.z = -flap;
      }

      // 更新路上走動的居民與小寵物
      for (const w of walkers) {
        w.phase += dt * 8;
        if (w.axis === "x") {
          w.group.position.x += w.dir * w.speed * dt;
          if (w.group.position.x > w.maxCoord) {
            w.group.position.x = w.maxCoord;
            w.dir = -1;
          } else if (w.group.position.x < w.minCoord) {
            w.group.position.x = w.minCoord;
            w.dir = 1;
          }
          w.group.rotation.y = w.dir === 1 ? Math.PI / 2 : -Math.PI / 2;
        } else {
          w.group.position.z += w.dir * w.speed * dt;
          if (w.group.position.z > w.maxCoord) {
            w.group.position.z = w.maxCoord;
            w.dir = -1;
          } else if (w.group.position.z < w.minCoord) {
            w.group.position.z = w.minCoord;
            w.dir = 1;
          }
          w.group.rotation.y = w.dir === 1 ? 0 : Math.PI;
        }

        if (w.isPet) {
          w.group.position.y = Math.abs(Math.sin(w.phase * 1.4)) * 0.1;
        } else {
          const swing = Math.sin(w.phase) * 0.55;
          w.lArm.rotation.x = swing;
          w.rArm.rotation.x = -swing;
          w.lLeg.rotation.x = -swing;
          w.rLeg.rotation.x = swing;
        }
      }

      // 更新門片旋轉動畫
      for (const d of doors) {
        d.angle += (d.targetAngle - d.angle) * Math.min(dt * 8, 1);
        d.pivot.rotation.y = (d.faceZ === -1 ? Math.PI : 0) + d.angle;
      }

      if (state === "explore") {
        let dx = 0;
        let dz = 0;
        if (keys["ArrowUp"] || keys["KeyW"] || keys["w"] || keys["W"]) dz -= 1;
        if (keys["ArrowDown"] || keys["KeyS"] || keys["s"] || keys["S"]) dz += 1;
        if (keys["ArrowLeft"] || keys["KeyA"] || keys["a"] || keys["A"]) dx -= 1;
        if (keys["ArrowRight"] || keys["KeyD"] || keys["d"] || keys["D"]) dx += 1;

        if (dx === 0 && dz === 0 && moveTarget) {
          const toX = moveTarget.x - player.position.x;
          const toZ = moveTarget.z - player.position.z;
          const dist = Math.hypot(toX, toZ);
          if (dist > 0.2) {
            dx = toX / dist;
            dz = toZ / dist;
          } else {
            moveTarget = null;
          }
        }

        if (dx !== 0 || dz !== 0) {
          const len = Math.hypot(dx, dz);
          dx /= len;
          dz /= len;

          const speed = 6.2;
          const nextX = player.position.x + dx * speed * dt;
          const nextZ = player.position.z + dz * speed * dt;

          if (!isBlocked(nextX, player.position.z)) player.position.x = nextX;
          if (!isBlocked(player.position.x, nextZ)) player.position.z = nextZ;

          player.rotation.y = Math.atan2(dx, dz);

          walkPhase += dt * 10;
          const swing = Math.sin(walkPhase) * 0.65;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
          leftBraid.rotation.x = -swing * 0.45;
          rightBraid.rotation.x = swing * 0.45;
        } else {
          leftArm.rotation.x *= 0.85;
          rightArm.rotation.x *= 0.85;
          leftLeg.rotation.x *= 0.85;
          rightLeg.rotation.x *= 0.85;
          leftBraid.rotation.x *= 0.85;
          rightBraid.rotation.x *= 0.85;
        }

        // 踩在跳跳床上時自動彈跳一下
        const distTramp = Math.hypot(player.position.x - (-5.5), player.position.z - 14.5);
        if (distTramp < 1.85 && player.position.y <= 0.05) {
          player.position.y = 0.85;
        } else if (player.position.y > 0 && state !== "exiting") {
          player.position.y = Math.max(0, player.position.y - dt * 2.8);
        }

        const nearDoor = findNearbyDoor();
        if (nearDoor) {
          hintEl.textContent = "按 E 開門";
          hintEl.style.display = "block";
        } else {
          hintEl.style.display = "none";
        }
      } else if (state === "entering" && currentDoor) {
        const toX = currentDoor.insidePos.x - player.position.x;
        const toZ = currentDoor.insidePos.z - player.position.z;
        const dist = Math.hypot(toX, toZ);

        if (dist > 0.15) {
          player.position.x += (toX / dist) * 3.8 * dt;
          player.position.z += (toZ / dist) * 3.8 * dt;
          player.rotation.y = Math.atan2(toX, toZ);
          walkPhase += dt * 10;
          leftArm.rotation.x = Math.sin(walkPhase) * 0.5;
          rightArm.rotation.x = -Math.sin(walkPhase) * 0.5;
          leftBraid.rotation.x = -Math.sin(walkPhase) * 0.35;
          rightBraid.rotation.x = Math.sin(walkPhase) * 0.35;
        } else {
          state = "playing";
          launchIframe(currentDoor.url);
        }
      } else if (state === "exiting" && currentDoor) {
        exitTimer += dt;
        player.position.lerp(currentDoor.outsidePos, Math.min(dt * 4, 1));
        player.position.y = Math.abs(Math.sin(exitTimer * 7)) * 0.8;
        leftArm.rotation.x = -Math.PI * 0.85;
        rightArm.rotation.x = -Math.PI * 0.85;
        leftBraid.rotation.x = -0.35;
        rightBraid.rotation.x = -0.35;

        if (exitTimer > 1.35) {
          player.position.y = 0;
          leftArm.rotation.x = 0;
          rightArm.rotation.x = 0;
          leftBraid.rotation.x = 0;
          rightBraid.rotation.x = 0;
          currentDoor.targetAngle = 0;
          state = "explore";
        }
      }

      const catOffset = new THREE.Vector3(1.15, 0, -0.9).applyAxisAngle(
        new THREE.Vector3(0, 1, 0),
        player.rotation.y
      );
      const catTarget = player.position.clone().add(catOffset);
      cat.position.x += (catTarget.x - cat.position.x) * Math.min(dt * 4, 1);
      cat.position.z += (catTarget.z - cat.position.z) * Math.min(dt * 4, 1);
      cat.lookAt(player.position.x, 0.25, player.position.z);

      const radius = 10.5;
      const camTarget = new THREE.Vector3(
        player.position.x + Math.sin(camYaw) * radius,
        player.position.y + 6.5 + camPitchOffset,
        player.position.z + Math.cos(camYaw) * radius
      );
      camera.position.lerp(camTarget, Math.min(dt * 6, 1));
      camera.lookAt(player.position.x, player.position.y + 1.2, player.position.z);

      renderer.render(scene, camera);
    }

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 1 / 8 項（打包時間：2026/12/17 15:41:29）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
