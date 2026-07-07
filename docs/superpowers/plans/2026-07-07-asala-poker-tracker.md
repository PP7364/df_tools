# 阿萨拉扑克牌收集追踪器 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个纯前端单HTML文件的扑克牌收集进度追踪工具，支持55个收集项的点击切换、本地存储、双端响应式、暗色主题+Unicode牌面渲染。

**Architecture:** 单HTML文件内联CSS+JS。数据存localStorage，渲染层根据状态生成DOM，交互层绑定点击事件。无构建步骤、无依赖。

**Tech Stack:** 原生HTML5 + CSS3（Grid/Flexbox/媒体查询）+ JavaScript（ES6+）+ localStorage + Unicode扑克牌字符（U+1F0A0系列）

**Spec:** `docs/superpowers/specs/2026-07-07-asala-poker-tracker-design.md`

---

## 文件结构

| 文件 | 职责 |
|------|------|
| `index.html` | 单文件应用，内联全部CSS+JS，双击即可运行 |

整个项目只有一个文件。文件内部逻辑分区：
- `<style>` 块：暗色主题、卡牌样式、响应式布局、阿萨拉风装饰边框
- `<body>` 结构：标题栏 → 统计条 → 四花色矩阵 → 稀有牌专区 → 底部提示 → 确认弹窗
- `<script>` 块：数据层（localStorage）、卡牌定义、渲染层、交互层、初始化

---

## Task 1: 创建HTML骨架与暗色主题基础样式

**Files:**
- Create: `index.html`

- [ ] **Step 1: 创建HTML文件骨架**

创建 `index.html`，包含基本结构、meta viewport、暗色主题基础样式。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>阿萨拉扑克牌收集追踪器</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
      background: #0f0f1a;
      color: #ecf0f1;
      min-height: 100vh;
      padding: 16px;
    }
    .container { max-width: 1200px; margin: 0 auto; }
  </style>
</head>
<body>
  <div class="container" id="app"></div>
  <script>
    // 后续任务填充
  </script>
</body>
</html>
```

- [ ] **Step 2: 在浏览器中打开验证**

双击 `index.html` 在浏览器打开，应看到深色背景的空白页面，无报错。

- [ ] **Step 3: 初始化git仓库并提交**

```bash
cd f:\TraeWorkSpace\Selfidea
git init
git add index.html
git commit -m "init: 项目骨架与暗色主题基础"
```

---

## Task 2: 定义卡牌数据模型与常量

**Files:**
- Modify: `index.html` （`<script>` 块内）

- [ ] **Step 1: 添加卡牌定义常量**

在 `<script>` 标签内添加卡牌数据定义。包含52张普通牌+大小王+牌盒，共55项。使用Unicode扑克牌字符映射。

```javascript
// 品质配色常量
const TIER_COLORS = {
  green:  { bg: 'linear-gradient(135deg,#27ae60,#2ecc71)', border: '#27ae60', glow: 'rgba(46,204,113,0.4)' },
  blue:   { bg: 'linear-gradient(135deg,#2980b9,#3498db)', border: '#2980b9', glow: 'rgba(52,152,219,0.4)' },
  purple: { bg: 'linear-gradient(135deg,#8e44ad,#9b59b6)', border: '#8e44ad', glow: 'rgba(155,89,182,0.5)' },
  gold:   { bg: 'linear-gradient(135deg,#f1c40f,#f39c12)', border: '#f1c40f', glow: 'rgba(243,156,18,0.5)' },
  red:    { bg: 'linear-gradient(135deg,#c0392b,#e74c3c)', border: '#c0392b', glow: 'rgba(231,76,60,0.5)' }
};

// Unicode扑克牌字符映射
// 黑桃: U+1F0A0~AE, 红桃: U+1F0B0~BE, 梅花: U+1F0D0~DE, 方块: U+1F0C0~CE
// 注意: Unicode扑克牌中跳过Knight(骑士牌C), 所以A后是J
function unicodeCard(suit, rank) {
  const base = { spade: 0x1F0A0, heart: 0x1F0B0, club: 0x1F0D0, diamond: 0x1F0C0 };
  const rankOffset = { 'A': 0, '2': 1, '3': 2, '4': 3, '5': 4, '6': 5, '7': 6, '8': 7, '9': 8, '10': 9, 'J': 10, 'Q': 12, 'K': 13 };
  return String.fromCodePoint(base[suit] + rankOffset[rank]);
}

// 生成55张卡牌定义
function buildCardDefinitions() {
  const cards = [];
  const suits = [
    { id: 'spade',   name: '黑桃', symbol: '♠', color: '#ecf0f1' },
    { id: 'heart',   name: '红桃', symbol: '♥', color: '#e74c3c' },
    { id: 'club',    name: '梅花', symbol: '♣', color: '#ecf0f1' },
    { id: 'diamond', name: '方块', symbol: '♦', color: '#f39c12' }
  ];
  const ranks = [
    { id: '2', tier: 'green' }, { id: '3', tier: 'green' }, { id: '4', tier: 'green' },
    { id: '5', tier: 'green' }, { id: '6', tier: 'green' }, { id: '7', tier: 'green' },
    { id: '8', tier: 'green' }, { id: '9', tier: 'green' }, { id: '10', tier: 'green' },
    { id: 'J', tier: 'blue' }, { id: 'Q', tier: 'blue' }, { id: 'K', tier: 'blue' },
    { id: 'A', tier: 'purple' }
  ];
  suits.forEach(suit => {
    ranks.forEach(rank => {
      cards.push({
        id: `${suit.id}-${rank.id}`,
        suit: suit.id,
        suitName: suit.name,
        suitSymbol: suit.symbol,
        suitColor: suit.color,
        rank: rank.id,
        tier: rank.tier,
        unicode: unicodeCard(suit.id, rank.id),
        owned: false
      });
    });
  });
  // 大王（红色品质）
  cards.push({ id: 'joker-big', suit: 'joker', suitName: '王', suitSymbol: '♚', suitColor: '#e74c3c', rank: 'big', rankName: '大王', tier: 'red', unicode: String.fromCodePoint(0x1F0BF), owned: false });
  // 小王（金色品质）
  cards.push({ id: 'joker-small', suit: 'joker', suitName: '王', suitSymbol: '♛', suitColor: '#f39c12', rank: 'small', rankName: '小王', tier: 'gold', unicode: String.fromCodePoint(0x1F0DF), owned: false });
  // 牌盒（红色品质，无Unicode，用图标）
  cards.push({ id: 'box', suit: 'special', suitName: '稀有', suitSymbol: '🎴', suitColor: '#e74c3c', rank: 'box', rankName: '牌盒', tier: 'red', unicode: null, owned: false });
  return cards;
}

const CARDS = buildCardDefinitions();
const STORAGE_KEY = 'asala-poker-state';
```

- [ ] **Step 2: 在浏览器控制台验证**

打开 `index.html`，按F12控制台输入：
```javascript
console.log(CARDS.length);        // 应输出 55
console.log(CARDS[0]);             // 应是黑桃A
console.log(CARDS[52].rankName);   // 应是 "大王"
console.log(CARDS[54].rankName);   // 应是 "牌盒"
```

- [ ] **Step 3: 提交**

```bash
git add index.html
git commit -m "feat: 卡牌数据模型与Unicode字符映射"
```

---

## Task 3: 实现localStorage数据层

**Files:**
- Modify: `index.html` （`<script>` 块内，Task 2代码之后）

- [ ] **Step 1: 添加数据存取函数**

在Task 2的常量定义之后添加：

```javascript
// 数据层：localStorage读写
function loadState() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) {
      const ownedMap = JSON.parse(saved);
      CARDS.forEach(card => {
        if (ownedMap.hasOwnProperty(card.id)) {
          card.owned = ownedMap[card.id];
        }
      });
    }
  } catch (e) {
    console.error('加载状态失败:', e);
  }
}

function saveState() {
  try {
    const ownedMap = {};
    CARDS.forEach(card => { ownedMap[card.id] = card.owned; });
    localStorage.setItem(STORAGE_KEY, JSON.stringify(ownedMap));
  } catch (e) {
    console.error('保存状态失败:', e);
  }
}

function resetState() {
  CARDS.forEach(card => { card.owned = false; });
  saveState();
}

function exportState() {
  const ownedMap = {};
  CARDS.forEach(card => { ownedMap[card.id] = card.owned; });
  return btoa(unescape(encodeURIComponent(JSON.stringify(ownedMap))));
}
```

- [ ] **Step 2: 控制台验证数据层**

```javascript
loadState();
CARDS[0].owned = true;
saveState();
// 刷新页面后
loadState();
console.log(CARDS[0].owned);  // 应为 true
resetState();
console.log(CARDS[0].owned);  // 应为 false
```

- [ ] **Step 3: 提交**

```bash
git add index.html
git commit -m "feat: localStorage数据层（加载/保存/重置/导出）"
```

---

## Task 4: 构建标题栏与统计条

**Files:**
- Modify: `index.html` （`<style>` 和 `<script>` 块）

- [ ] **Step 1: 添加标题栏与统计条CSS**

在 `<style>` 内 `body` 样式后添加：

```css
/* 标题栏 */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  background: linear-gradient(135deg, #1a1a2e, #16213e);
  padding: 16px 20px;
  border-radius: 8px;
  border: 1px solid #2a2a4a;
  margin-bottom: 12px;
}
.header-title { font-size: 20px; font-weight: 600; }
.header-subtitle { font-size: 12px; color: #7f8c8d; margin-top: 2px; }
.header-actions { display: flex; gap: 8px; }
.btn {
  background: #2a2a4a;
  color: #ecf0f1;
  border: 1px solid #3a3a5a;
  padding: 6px 14px;
  border-radius: 6px;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s;
}
.btn:hover { background: #3a3a5a; border-color: #4a4a6a; }

/* 统计条 */
.stats {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  background: #1a1a2e;
  padding: 12px 20px;
  border-radius: 8px;
  border: 1px solid #2a2a4a;
  margin-bottom: 12px;
}
.stats-total { text-align: center; }
.stats-total-num { font-size: 24px; font-weight: bold; color: #2ecc71; }
.stats-total-num small { color: #95a5a6; font-size: 14px; }
.stats-total-label { font-size: 10px; color: #7f8c8d; margin-top: 2px; }
.stats-divider { width: 1px; height: 32px; background: #2a2a4a; }
.stats-item { text-align: center; }
.stats-item-num { font-size: 14px; font-weight: 600; }
.stats-item-label { font-size: 10px; color: #7f8c8d; margin-top: 2px; }
.stats-progress { width: 100%; height: 4px; background: #2a2a4a; border-radius: 2px; overflow: hidden; margin-top: 8px; }
.stats-progress-bar { height: 100%; background: linear-gradient(90deg, #2ecc71, #27ae60); border-radius: 2px; transition: width 0.3s; }
```

- [ ] **Step 2: 添加渲染标题栏与统计条的JS**

在Task 3的数据层函数之后添加：

```javascript
// 渲染层：标题栏
function renderHeader() {
  return `
    <div class="header">
      <div>
        <div class="header-title">阿萨拉扑克牌</div>
        <div class="header-subtitle">S10 赛季收藏品</div>
      </div>
      <div class="header-actions">
        <button class="btn" id="btn-export">导出</button>
        <button class="btn" id="btn-reset">重置</button>
      </div>
    </div>
  `;
}

// 计算统计信息
function calcStats() {
  const total = CARDS.length;
  const owned = CARDS.filter(c => c.owned).length;
  const normalOwned = CARDS.filter(c => c.suit !== 'joker' && c.suit !== 'special' && c.owned).length;
  const purpleOwned = CARDS.filter(c => c.tier === 'purple' && c.owned).length;
  const blueOwned = CARDS.filter(c => c.tier === 'blue' && c.owned).length;
  const redGoldOwned = CARDS.filter(c => (c.tier === 'red' || c.tier === 'gold') && c.owned).length;
  return {
    total, owned,
    percent: Math.round(owned / total * 100),
    normal: { owned: normalOwned, total: 52 },
    purple: { owned: purpleOwned, total: 4 },
    blue: { owned: blueOwned, total: 12 },
    redGold: { owned: redGoldOwned, total: 3 }
  };
}

// 渲染统计条
function renderStats() {
  const s = calcStats();
  return `
    <div class="stats">
      <div class="stats-total">
        <div class="stats-total-num">${s.owned}<small>/${s.total}</small></div>
        <div class="stats-total-label">总进度 ${s.percent}%</div>
      </div>
      <div class="stats-divider"></div>
      <div class="stats-item">
        <div class="stats-item-num" style="color:#2ecc71">${s.normal.owned}/${s.normal.total}</div>
        <div class="stats-total-label">普通牌</div>
      </div>
      <div class="stats-item">
        <div class="stats-item-num" style="color:#9b59b6">${s.purple.owned}/${s.purple.total}</div>
        <div class="stats-total-label">紫色 A</div>
      </div>
      <div class="stats-item">
        <div class="stats-item-num" style="color:#3498db">${s.blue.owned}/${s.blue.total}</div>
        <div class="stats-total-label">蓝色 JQK</div>
      </div>
      <div class="stats-item">
        <div class="stats-item-num" style="color:#e74c3c">${s.redGold.owned}/${s.redGold.total}</div>
        <div class="stats-total-label">红色稀有</div>
      </div>
      <div class="stats-progress">
        <div class="stats-progress-bar" style="width:${s.percent}%"></div>
      </div>
    </div>
  `;
}
```

- [ ] **Step 3: 临时验证渲染**

临时修改 `<script>` 末尾调用渲染（后续会替换为完整render）：

```javascript
loadState();
document.getElementById('app').innerHTML = renderHeader() + renderStats();
```

刷新浏览器，应看到标题栏（带导出/重置按钮）和统计条（全0进度）。点击按钮暂无反应是正常的。

- [ ] **Step 4: 提交**

```bash
git add index.html
git commit -m "feat: 标题栏与统计条渲染"
```

---

## Task 5: 构建四花色卡牌矩阵

**Files:**
- Modify: `index.html` （`<style>` 和 `<script>` 块）

- [ ] **Step 1: 添加卡牌矩阵CSS**

在统计条CSS后添加：

```css
/* 花色行 */
.suit-row { margin-bottom: 20px; }
.suit-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}
.suit-name { font-size: 14px; font-weight: 600; }
.suit-count { font-size: 11px; color: #7f8c8d; }
.suit-count.complete { color: #2ecc71; }
.suit-line { flex: 1; height: 2px; background: #2a2a4a; margin-left: 8px; }

/* 卡牌网格 */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(13, 1fr);
  gap: 4px;
}

/* 单张卡牌 */
.card {
  aspect-ratio: 2 / 3;
  border-radius: 6px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s;
  position: relative;
  font-size: 18px;
  user-select: none;
}
.card.owned {
  border: 1px solid;
}
.card:not(.owned) {
  background: #1a1a2e;
  border: 1px dashed #2a2a4a;
  opacity: 0.6;
  transform: scale(0.98);
}
.card:hover { transform: translateY(-2px); box-shadow: 0 4px 8px rgba(0,0,0,0.3); }
.card:not(.owned):hover { transform: scale(0.98) translateY(-2px); }
.card:active { transform: scale(0.95); }

/* 阿萨拉风装饰边框（伪元素） */
.card.owned::before {
  content: '';
  position: absolute;
  inset: 3px;
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 4px;
  pointer-events: none;
}

.card-unicode { font-size: 24px; line-height: 1; }
.card:not(.owned) .card-unicode { color: #4a4a5a; }
```

- [ ] **Step 2: 添加渲染卡牌矩阵的JS**

在统计条渲染函数后添加：

```javascript
// 渲染单张卡牌
function renderCard(card) {
  const colors = TIER_COLORS[card.tier];
  const ownedClass = card.owned ? 'owned' : '';
  const ownedStyle = card.owned ? `background:${colors.bg};border-color:${colors.border};box-shadow:0 0 8px ${colors.glow};color:#fff;` : '';
  const unicode = card.unicode ? `<span class="card-unicode">${card.unicode}</span>` : `<span class="card-unicode">${card.suitSymbol}</span>`;
  return `<div class="card ${ownedClass}" data-id="${card.id}" style="${ownedStyle}">${unicode}</div>`;
}

// 渲染一个花色行
function renderSuitRow(suitId) {
  const suitCards = CARDS.filter(c => c.suit === suitId);
  const suitInfo = suitCards[0];
  const owned = suitCards.filter(c => c.owned).length;
  const total = suitCards.length;
  const completeClass = owned === total ? 'complete' : '';
  const checkmark = owned === total ? ' ✓' : '';
  const cardsHtml = suitCards.map(renderCard).join('');
  return `
    <div class="suit-row">
      <div class="suit-header">
        <span class="suit-name" style="color:${suitInfo.suitColor}">${suitInfo.suitSymbol} ${suitInfo.suitName}</span>
        <span class="suit-count ${completeClass}">${owned}/${total}${checkmark}</span>
        <div class="suit-line"></div>
      </div>
      <div class="cards-grid">${cardsHtml}</div>
    </div>
  `;
}

// 渲染全部四花色矩阵
function renderSuitsMatrix() {
  return ['spade', 'heart', 'club', 'diamond'].map(renderSuitRow).join('');
}
```

- [ ] **Step 3: 临时验证渲染**

修改 `<script>` 末尾：

```javascript
loadState();
document.getElementById('app').innerHTML = renderHeader() + renderStats() + renderSuitsMatrix();
```

刷新浏览器，应看到四行花色卡牌矩阵，每行13张。卡牌显示Unicode扑克牌字符，未拥有为虚线暗格。

- [ ] **Step 4: 提交**

```bash
git add index.html
git commit -m "feat: 四花色卡牌矩阵渲染"
```

---

## Task 6: 构建稀有牌专区

**Files:**
- Modify: `index.html` （`<style>` 和 `<script>` 块）

- [ ] **Step 1: 添加稀有牌专区CSS**

在卡牌CSS后添加：

```css
/* 稀有牌专区 */
.rare-section {
  margin-top: 24px;
  padding-top: 16px;
  border-top: 1px solid #2a2a4a;
}
.rare-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
}
.rare-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  max-width: 360px;
}
.rare-card {
  aspect-ratio: 2 / 3;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 6px;
  cursor: pointer;
  transition: all 0.2s;
  position: relative;
  font-size: 12px;
}
.rare-card.owned {
  border: 2px solid;
}
.rare-card:not(.owned) {
  background: #1a1a2e;
  border: 2px dashed #2a2a4a;
  opacity: 0.5;
}
.rare-card:hover { transform: translateY(-2px); }
.rare-card:active { transform: scale(0.95); }
.rare-card.owned::before {
  content: '';
  position: absolute;
  inset: 4px;
  border: 1px solid rgba(255,255,255,0.25);
  border-radius: 6px;
  pointer-events: none;
}
.rare-symbol { font-size: 32px; }
.rare-name { font-weight: 600; }
.rare-tier { font-size: 9px; opacity: 0.8; }
```

- [ ] **Step 2: 添加渲染稀有牌专区的JS**

在卡牌矩阵渲染函数后添加：

```javascript
// 渲染单张稀有牌
function renderRareCard(card) {
  const colors = TIER_COLORS[card.tier];
  const ownedClass = card.owned ? 'owned' : '';
  const ownedStyle = card.owned ? `background:${colors.bg};border-color:${colors.border};box-shadow:0 0 16px ${colors.glow};color:#fff;` : '';
  const symbol = card.unicode ? card.unicode : card.suitSymbol;
  return `
    <div class="rare-card ${ownedClass}" data-id="${card.id}" style="${ownedStyle}">
      <span class="rare-symbol">${symbol}</span>
      <span class="rare-name">${card.rankName}</span>
      <span class="rare-tier">${card.tier === 'red' ? '红色' : '金色'}</span>
    </div>
  `;
}

// 渲染稀有牌专区
function renderRareSection() {
  const rareCards = CARDS.filter(c => c.suit === 'joker' || c.suit === 'special');
  const owned = rareCards.filter(c => c.owned).length;
  const total = rareCards.length;
  const cardsHtml = rareCards.map(renderRareCard).join('');
  return `
    <div class="rare-section">
      <div class="rare-header">
        <span class="suit-name" style="color:#e74c3c">★ 稀有牌</span>
        <span class="suit-count">${owned}/${total}</span>
        <div class="suit-line"></div>
      </div>
      <div class="rare-grid">${cardsHtml}</div>
    </div>
  `;
}
```

- [ ] **Step 3: 临时验证渲染**

修改 `<script>` 末尾：

```javascript
loadState();
document.getElementById('app').innerHTML = renderHeader() + renderStats() + renderSuitsMatrix() + renderRareSection();
```

刷新浏览器，应看到稀有牌专区（小王、大王、牌盒三张大卡片）。

- [ ] **Step 4: 提交**

```bash
git add index.html
git commit -m "feat: 稀有牌专区渲染"
```

---

## Task 7: 添加底部提示与确认弹窗

**Files:**
- Modify: `index.html` （`<style>` 和 `<script>` 块）

- [ ] **Step 1: 添加底部提示与弹窗CSS**

在稀有牌CSS后添加：

```css
/* 底部提示 */
.footer-tip {
  text-align: center;
  color: #7f8c8d;
  font-size: 11px;
  padding: 16px;
  margin-top: 12px;
  border-top: 1px solid #2a2a4a;
}

/* 确认弹窗 */
.modal-overlay {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.7);
  z-index: 1000;
  align-items: center;
  justify-content: center;
}
.modal-overlay.active { display: flex; }
.modal {
  background: #1a1a2e;
  border: 1px solid #2a2a4a;
  border-radius: 8px;
  padding: 24px;
  max-width: 320px;
  width: 90%;
}
.modal-title { font-size: 16px; font-weight: 600; margin-bottom: 12px; }
.modal-body { font-size: 13px; color: #bdc3c7; margin-bottom: 20px; line-height: 1.6; }
.modal-actions { display: flex; gap: 8px; justify-content: flex-end; }
.modal-actions .btn { padding: 8px 16px; }
.btn-danger { background: #c0392b; border-color: #e74c3c; }
.btn-danger:hover { background: #e74c3c; }

/* 导出弹窗 */
.export-code {
  background: #0f0f1a;
  border: 1px solid #2a2a4a;
  border-radius: 4px;
  padding: 8px;
  font-family: monospace;
  font-size: 11px;
  color: #2ecc71;
  word-break: break-all;
  margin: 12px 0;
  max-height: 100px;
  overflow-y: auto;
}
```

- [ ] **Step 2: 添加渲染底部提示与弹窗的JS**

在稀有牌渲染函数后添加：

```javascript
// 渲染底部提示
function renderFooter() {
  return `<div class="footer-tip">点击卡牌切换拥有状态 · 数据自动保存到本地浏览器 · 清除浏览器缓存将丢失</div>`;
}

// 渲染确认弹窗
function renderModal() {
  return `
    <div class="modal-overlay" id="modal-overlay">
      <div class="modal" id="modal-content"></div>
    </div>
  `;
}

// 显示重置确认弹窗
function showResetConfirm() {
  const overlay = document.getElementById('modal-overlay');
  document.getElementById('modal-content').innerHTML = `
    <div class="modal-title">确认重置</div>
    <div class="modal-body">这将清空所有卡牌的拥有状态，此操作不可撤销。确定要重置吗？</div>
    <div class="modal-actions">
      <button class="btn" onclick="closeModal()">取消</button>
      <button class="btn btn-danger" onclick="confirmReset()">确认重置</button>
    </div>
  `;
  overlay.classList.add('active');
}

// 显示导出弹窗
function showExportModal() {
  const code = exportState();
  const overlay = document.getElementById('modal-overlay');
  document.getElementById('modal-content').innerHTML = `
    <div class="modal-title">导出备份码</div>
    <div class="modal-body">复制下方备份码保存。未来可在控制台用此码恢复数据。</div>
    <div class="export-code" id="export-code">${code}</div>
    <div class="modal-actions">
      <button class="btn" onclick="copyExportCode()">复制</button>
      <button class="btn" onclick="closeModal()">关闭</button>
    </div>
  `;
  overlay.classList.add('active');
}

function closeModal() {
  document.getElementById('modal-overlay').classList.remove('active');
}

function copyExportCode() {
  const code = document.getElementById('export-code').innerText;
  navigator.clipboard.writeText(code).then(() => {
    alert('备份码已复制到剪贴板');
  }).catch(() => {
    prompt('请手动复制备份码:', code);
  });
}

function confirmReset() {
  resetState();
  closeModal();
  render();
}
```

- [ ] **Step 3: 临时验证**

修改 `<script>` 末尾：

```javascript
loadState();
document.getElementById('app').innerHTML = renderHeader() + renderStats() + renderSuitsMatrix() + renderRareSection() + renderFooter() + renderModal();
```

刷新浏览器，应看到底部提示文字。暂不测试按钮（下一任务绑定）。

- [ ] **Step 4: 提交**

```bash
git add index.html
git commit -m "feat: 底部提示与确认弹窗"
```

---

## Task 8: 实现完整渲染与交互绑定

**Files:**
- Modify: `index.html` （`<script>` 块）

- [ ] **Step 1: 添加主渲染函数与事件绑定**

在Task 7的函数后添加：

```javascript
// 主渲染函数
function render() {
  document.getElementById('app').innerHTML =
    renderHeader() + renderStats() + renderSuitsMatrix() + renderRareSection() + renderFooter() + renderModal();
  bindEvents();
}

// 绑定事件
function bindEvents() {
  // 卡牌点击
  document.querySelectorAll('.card, .rare-card').forEach(el => {
    el.addEventListener('click', () => {
      const id = el.dataset.id;
      const card = CARDS.find(c => c.id === id);
      if (card) {
        card.owned = !card.owned;
        saveState();
        render();
      }
    });
  });

  // 重置按钮
  document.getElementById('btn-reset').addEventListener('click', showResetConfirm);

  // 导出按钮
  document.getElementById('btn-export').addEventListener('click', showExportModal);

  // 点击弹窗遮罩关闭
  document.getElementById('modal-overlay').addEventListener('click', (e) => {
    if (e.target.id === 'modal-overlay') closeModal();
  });
}

// 初始化
loadState();
render();
```

- [ ] **Step 2: 浏览器完整测试**

刷新 `index.html`，执行以下测试：
1. 点击任意卡牌 → 状态切换（暗格变彩色），统计条数字+1，进度条增长
2. 再次点击 → 切换回未拥有
3. 点击"重置" → 弹出确认弹窗
4. 点击"取消" → 弹窗关闭，数据不变
5. 再次点击"重置" → 弹窗 → 点击"确认重置" → 所有卡牌变暗，统计归零
6. 点击"导出" → 弹窗显示备份码
7. 点击"复制" → 剪贴板备份码
8. 刷新页面 → 之前的状态保留

- [ ] **Step 3: 提交**

```bash
git add index.html
git commit -m "feat: 完整渲染与交互绑定（点击切换/重置/导出）"
```

---

## Task 9: 响应式适配

**Files:**
- Modify: `index.html` （`<style>` 块）

- [ ] **Step 1: 添加响应式媒体查询**

在 `<style>` 末尾（`</style>` 前）添加：

```css
/* 响应式适配 */
@media (max-width: 768px) {
  body { padding: 8px; }
  .header { padding: 12px; }
  .header-title { font-size: 16px; }
  .header-subtitle { font-size: 10px; }
  .stats {
    padding: 10px 12px;
    gap: 8px;
  }
  .stats-total-num { font-size: 20px; }
  .stats-item-num { font-size: 12px; }
  .stats-item-label, .stats-total-label { font-size: 9px; }
  .cards-grid { gap: 3px; }
  .card { font-size: 14px; }
  .card-unicode { font-size: 18px; }
  .rare-grid { max-width: 100%; gap: 8px; }
  .rare-symbol { font-size: 26px; }
  .rare-name { font-size: 11px; }
  .rare-tier { font-size: 8px; }
}

@media (max-width: 480px) {
  .header {
    flex-direction: column;
    align-items: stretch;
  }
  .header-actions { justify-content: flex-end; }
  .stats {
    flex-direction: column;
    align-items: stretch;
  }
  .stats > .stats-divider { display: none; }
  .stats-total { margin-bottom: 8px; }
  .cards-grid {
    grid-template-columns: repeat(7, 1fr);
    gap: 2px;
  }
  .card { font-size: 10px; border-radius: 4px; }
  .card-unicode { font-size: 14px; }
  .rare-grid { grid-template-columns: repeat(3, 1fr); }
  .suit-name { font-size: 12px; }
  .suit-count { font-size: 10px; }
}
```

**说明**：
- 768px以下：缩小字体和间距
- 480px以下：标题栏和统计条纵向堆叠，卡牌网格改为7列×2行（避免13列过窄）

- [ ] **Step 2: 浏览器响应式测试**

1. 桌面端：宽度≥768px，13列完整展示
2. 拖窄浏览器到平板宽度（约600px）：卡牌缩小但仍是13列
3. 拖窄到手机宽度（约400px）：统计条纵向堆叠，卡牌变7列×2行
4. 打开浏览器开发者工具 → 切换设备模拟 → 选择iPhone等手机设备 → 验证显示正常

- [ ] **Step 3: 提交**

```bash
git add index.html
git commit -m "feat: 响应式适配（平板/手机断点）"
```

---

## Task 10: 最终验收与打磨

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 完整功能验收清单**

在浏览器打开 `index.html`，逐项核对：

- [ ] 55个收集项全部显示（52普通牌+大小王+牌盒）
- [ ] 四花色矩阵每行13张（♠♥♣♦）
- [ ] 稀有牌专区3张（小王/大王/牌盒）
- [ ] 点击卡牌切换拥有状态
- [ ] 已拥有卡牌显示品质色渐变+发光
- [ ] 未拥有卡牌显示虚线暗格
- [ ] 统计条数字实时更新
- [ ] 进度条实时更新
- [ ] 花色行集齐时显示绿色✓
- [ ] 重置按钮带二次确认弹窗
- [ ] 导出按钮生成备份码并可复制
- [ ] 刷新页面状态保留
- [ ] 暗色主题显示正常
- [ ] 桌面端13列布局
- [ ] 手机端7列布局

- [ ] **Step 2: Unicode字符降级检查**

检查Unicode扑克牌字符在当前浏览器的渲染情况。如果显示为方框或乱码，在 `renderCard` 函数中添加降级逻辑：

```javascript
// 如果Unicode渲染异常，降级为符号+文字
function renderCard(card) {
  const colors = TIER_COLORS[card.tier];
  const ownedClass = card.owned ? 'owned' : '';
  const ownedStyle = card.owned ? `background:${colors.bg};border-color:${colors.border};box-shadow:0 0 8px ${colors.glow};color:#fff;` : '';
  // 降级显示：花色符号+牌面数字
  const display = card.suit === 'joker' || card.suit === 'special'
    ? `<span class="card-unicode">${card.suitSymbol}</span><span style="font-size:9px;margin-top:2px">${card.rankName || ''}</span>`
    : `<span class="card-unicode">${card.suitSymbol}</span><span style="font-size:10px;font-weight:bold;margin-top:2px">${card.rank}</span>`;
  return `<div class="card ${ownedClass}" data-id="${card.id}" style="${ownedStyle}">${display}</div>`;
}
```

如需降级，用上面代码替换Task 5中的 `renderCard` 函数。

- [ ] **Step 3: 最终提交**

```bash
git add index.html
git commit -m "polish: 最终验收打磨"
```

- [ ] **Step 4: 创建简单说明文件**

在项目根目录创建 `README.md`：

```markdown
# 阿萨拉扑克牌收集追踪器

《三角洲行动》S10赛季阿萨拉扑克牌收藏品的收集进度追踪工具。

## 使用方法

直接双击 `index.html` 在浏览器打开即可使用。

## 功能

- 55个收集项（52普通牌+大小王+牌盒）点击切换拥有状态
- 实时统计总进度与各品质分项
- 数据自动保存到浏览器本地
- 支持导出备份码
- 响应式适配电脑和手机浏览器
```

```bash
git add README.md
git commit -m "docs: 添加说明文件"
```

---

## Self-Review 自检结果

**1. Spec覆盖**：
- ✅ 收集进度追踪（Task 2,5,6,8）
- ✅ 点击切换状态（Task 8）
- ✅ localStorage存储（Task 3）
- ✅ 双端响应式（Task 9）
- ✅ 暗色主题（Task 1,4）
- ✅ Unicode扑克牌字符（Task 2）
- ✅ 品质色渐变（Task 2,5）
- ✅ 统计条（Task 4）
- ✅ 四花色矩阵（Task 5）
- ✅ 稀有牌专区（Task 6）
- ✅ 重置+二次确认（Task 7,8）
- ✅ 导出备份码（Task 7,8）
- ✅ 单HTML文件（Task 1起）

**2. 占位符扫描**：无TBD/TODO，所有步骤含完整代码 ✓

**3. 类型一致性**：
- `CARDS` 数组、`TIER_COLORS` 常量、`STORAGE_KEY` 全程一致 ✓
- `renderCard`、`renderRareCard`、`renderSuitRow`、`renderSuitsMatrix`、`renderRareSection`、`renderHeader`、`renderStats`、`renderFooter`、`renderModal`、`render` 函数名一致 ✓
- `loadState`、`saveState`、`resetState`、`exportState` 数据层函数名一致 ✓
- `showResetConfirm`、`showExportModal`、`closeModal`、`copyExportCode`、`confirmReset`、`bindEvents` 交互函数名一致 ✓

自检通过，计划完整。
