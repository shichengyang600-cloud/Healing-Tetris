<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <!-- 這裡設定網頁標題，這樣分頁標題就不會顯示 -2 -->
  <title>療癒俄羅斯方塊</title>
  <link rel="preconnect" href="[https://fonts.googleapis.com](https://fonts.googleapis.com)">
  <link rel="preconnect" href="[https://fonts.gstatic.com](https://fonts.gstatic.com)" crossorigin>
  <link href="[https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@600;700&family=Zen+Maru+Gothic:wght@500;700&display=swap](https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@600;700&family=Zen+Maru+Gothic:wght@500;700&display=swap)" rel="stylesheet">
  <style>
    :root {
      --bg-gradient: linear-gradient(135deg, #f4f8fb 0%, #e8f0f6 100%);
      --text-main: #2c3e50;
      --text-muted: #7f8c8d;
      --card-bg: rgba(255, 255, 255, 0.75);
      --card-border: rgba(255, 255, 255, 0.9);
      --shadow-soft: 0 12px 32px rgba(118, 137, 161, 0.12);
      --accent-deep: #5c7c99;
      --accent-soft: #d9e6f2;
      --btn-active: #eef4f9;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Zen Maru Gothic', 'Plus Jakarta Sans', sans-serif;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
    }

    body {
      background: var(--bg-gradient);
      color: var(--text-main);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      min-height: 100dvh;
      overflow-x: hidden;
      touch-action: manipulation;
    }

    .app-container {
      width: 100%;
      max-width: 820px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 14px;
    }

    header {
      text-align: center;
    }

    header h1 {
      font-size: 1.5rem;
      letter-spacing: 2px;
      color: #273849;
    }

    header p {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-top: 4px;
    }

    .game-board-card {
      background: var(--card-bg);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid var(--card-border);
      box-shadow: var(--shadow-soft);
      border-radius: 24px;
      padding: 18px;
      display: flex;
      gap: 20px;
      align-items: center;
      justify-content: center;
      width: 100%;
      max-width: 580px;
    }

    .canvas-wrapper {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    #tetris {
      background: #fdfefe;
      border: 3px solid #ffffff;
      border-radius: 18px;
      box-shadow: inset 0 2px 10px rgba(0,0,0,0.02), 0 8px 20px rgba(118, 137, 161, 0.12);
      display: block;
      max-width: 100%;
      height: auto;
    }

    .side-info {
      display: flex;
      flex-direction: column;
      gap: 12px;
      width: 140px;
    }

    .info-box {
      background: rgba(255, 255, 255, 0.65);
      border: 1px solid rgba(255, 255, 255, 0.85);
      border-radius: 16px;
      padding: 12px;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.015);
    }

    .info-label {
      font-size: 0.75rem;
      font-weight: 700;
      color: var(--text-muted);
      letter-spacing: 1px;
    }

    .info-value {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 1.6rem;
      font-weight: 700;
      color: var(--accent-deep);
      margin-top: 2px;
    }

    #next {
      display: block;
      margin: 4px auto 0;
      border-radius: 10px;
    }

    .aux-controls {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .aux-btn {
      background: #ffffff;
      border: 1px solid rgba(215, 225, 235, 0.8);
      color: var(--text-main);
      border-radius: 12px;
      padding: 8px 10px;
      font-size: 0.82rem;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
      transition: all 0.15s ease;
      box-shadow: 0 2px 4px rgba(0,0,0,0.02);
    }

    .aux-btn:active {
      transform: scale(0.96);
      background: var(--btn-active);
    }

    .aux-btn.active {
      background: var(--accent-deep);
      color: #fff;
    }

    .mobile-controls {
      display: grid;
      grid-template-columns: repeat(3, 1fr) 1.2fr;
      gap: 8px;
      width: 100%;
      max-width: 440px;
      padding: 4px;
    }

    .d-pad {
      grid-column: span 3;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
    }

    .act-pad {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .touch-btn {
      background: #ffffff;
      border: 1px solid rgba(220, 230, 240, 0.9);
      border-radius: 16px;
      height: 52px;
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--accent-deep);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(118, 137, 161, 0.08);
      touch-action: manipulation;
    }

    .touch-btn:active {
      background: var(--accent-soft);
      transform: scale(0.94);
    }

    .touch-btn.primary {
      background: #88a4bc;
      color: #ffffff;
      border-color: #88a4bc;
    }

    .touch-btn.primary:active {
      background: var(--accent-deep);
    }

    .key-hints-desktop {
      font-size: 0.8rem;
      color: var(--text-muted);
      text-align: center;
    }

    @media (max-width: 480px) {
      .game-board-card {
        padding: 12px;
        gap: 12px;
        border-radius: 20px;
      }

      #tetris {
        width: 180px;
        height: 300px;
      }

      .side-info {
        width: 100px;
        gap: 8px;
      }

      .info-value {
        font-size: 1.3rem;
      }

      .key-hints-desktop {
        display: none;
      }
    }
  </style>
</head>
<body>
  <div class="app-container">
    <header>
      <h1>🌱 療癒俄羅斯方塊</h1>
      <p>深呼吸，安放每一份平靜</p>
    </header>

    <div class="game-board-card">
      <div class="canvas-wrapper">
        <canvas id="tetris" width="240" height="400"></canvas>
      </div>

      <div class="side-info">
        <div class="info-box">
          <div class="info-label">分數</div>
          <div class="info-value" id="score">0</div>
        </div>
        <div class="info-box">
          <div class="info-label">下一塊</div>
          <canvas id="next" width="80" height="80"></canvas>
        </div>
        <div class="aux-controls">
          <button class="aux-btn" id="undo-btn">↩ 倒退</button>
          <button class="aux-btn" id="float-btn">☁️ 懸浮</button>
        </div>
      </div>
    </div>

    <div class="mobile-controls">
      <div class="d-pad">
        <button class="touch-btn" id="btn-left">←</button>
        <button class="touch-btn" id="btn-down">↓</button>
        <button class="touch-btn" id="btn-right">→</button>
      </div>
      <div class="act-pad">
        <button class="touch-btn primary" id="btn-rotate">↻</button>
      </div>
    </div>

    <div class="key-hints-desktop">
      鍵盤操作：← → 移動 ｜ ↑ 旋轉 ｜ ↓ 加速 ｜ 空白鍵 瞬降
    </div>
  </div>

  <script>
    // 請將你原本 <script> 標籤內的 JavaScript 遊戲程式碼貼在這裡
  </script>
</body>
</html>
