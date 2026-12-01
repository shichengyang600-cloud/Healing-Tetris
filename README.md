- {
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

/* 頂部標題 */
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

/* 遊戲主區塊卡片 */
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

/* 側邊資訊欄 */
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

/* 手機虛擬手把 */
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

/* 手機畫面適配 */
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
