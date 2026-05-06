# Template scripts

`generate-svg.js`, `rasterize.js`, `minify.js` の完全実装。対象 HTML の構造に
合わせてパラメータを書き換える。

## generate-svg.js

```javascript
const fs = require('fs');
const path = require('path');
const fontkit = require('fontkit');

// ====== 設定値(対象 HTML に合わせて書き換える)======
const W = 1280;
const H = 640;
const PADDING = 80;

const FONT_INTER_PATH = 'C:\\path\\to\\fonts\\InterVariable.ttf';
const FONT_MONO_PATH  = 'C:\\path\\to\\fonts\\JetBrainsMono-Variable.ttf';

const COLOR = {
  bg: '#0B0D10',
  dot: '#13161B',
  textPrimary: '#E8E8EC',
  textSecondary: '#9BA1AB',
  textMuted: '#5C6370',
  accent: '#5EEAD4',
};

const EYEBROW = 'winsmux · v0.24.5 · apache 2.0';
const TITLE_LINE_1 = 'Governance for';
const TITLE_LINE_2_NORMAL = 'AI agents ';
const TITLE_LINE_2_ACCENT = 'on Windows.';
const SUB = 'Permissions, approval workflows, and audit logging. Windows-native — no WSL2, no chatbot wrapper, no telemetry.';
const META_ITEMS = ['Read Guard', 'L0 / L1 / L2 approvals', 'DPAPI vault', 'Audit trail'];

const TYPE = {
  eyebrow: { size: 13, weight: 400, family: 'mono', letterSpacing: 0.16,  transform: 'uppercase' },
  title:   { size: 88, weight: 600, family: 'sans', letterSpacing: -0.035, lineHeight: 1.0 },
  sub:     { size: 22, weight: 400, family: 'sans', letterSpacing: 0,      lineHeight: 1.5 },
  meta:    { size: 13, weight: 500, family: 'sans', letterSpacing: 0 },
};

// ====== fontkit 初期化 ======
const fontInter = fontkit.openSync(FONT_INTER_PATH);
const fontMono  = fontkit.openSync(FONT_MONO_PATH);

function getFontVariation(family, weight, fontSize = null) {
  const base = family === 'mono' ? fontMono : fontInter;
  if (family === 'sans' && fontSize) {
    // Inter has opsz axis (14-32); reproduce browser's auto optical sizing.
    const opsz = Math.max(14, Math.min(32, fontSize));
    return base.getVariation({ wght: weight, opsz });
  }
  return base.getVariation({ wght: weight });
}

// fontkit y is up (font coords); SVG y is down → flip.
function commandsToD(commands, glyphX, glyphY, scale) {
  let d = '';
  for (const cmd of commands) {
    const a = cmd.args;
    const cn = cmd.command;
    if (cn === 'moveTo')                d += `M${(glyphX + a[0]*scale).toFixed(2)} ${(glyphY - a[1]*scale).toFixed(2)} `;
    else if (cn === 'lineTo')           d += `L${(glyphX + a[0]*scale).toFixed(2)} ${(glyphY - a[1]*scale).toFixed(2)} `;
    else if (cn === 'quadraticCurveTo') d += `Q${(glyphX + a[0]*scale).toFixed(2)} ${(glyphY - a[1]*scale).toFixed(2)} ${(glyphX + a[2]*scale).toFixed(2)} ${(glyphY - a[3]*scale).toFixed(2)} `;
    else if (cn === 'bezierCurveTo')    d += `C${(glyphX + a[0]*scale).toFixed(2)} ${(glyphY - a[1]*scale).toFixed(2)} ${(glyphX + a[2]*scale).toFixed(2)} ${(glyphY - a[3]*scale).toFixed(2)} ${(glyphX + a[4]*scale).toFixed(2)} ${(glyphY - a[5]*scale).toFixed(2)} `;
    else if (cn === 'closePath')        d += 'Z ';
  }
  return d;
}

function textToPath(text, x, y, fontSize, family, letterSpacingEm = 0, weight = 400, transform = null) {
  const font = getFontVariation(family, weight, fontSize);
  let displayText = text;
  if (transform === 'uppercase') displayText = text.toUpperCase();

  const run = font.layout(displayText);
  const scale = fontSize / font.unitsPerEm;
  const letterSpacingPx = letterSpacingEm * fontSize;

  let penX = x;
  let combinedPath = '';
  for (let i = 0; i < run.glyphs.length; i++) {
    const glyph = run.glyphs[i];
    const pos = run.positions[i];
    const glyphX = penX + (pos.xOffset || 0) * scale;
    const glyphY = y + (pos.yOffset || 0) * scale;
    combinedPath += commandsToD(glyph.path.commands, glyphX, glyphY, scale);
    penX += pos.xAdvance * scale + letterSpacingPx;
  }
  return { d: combinedPath.trim(), endX: penX };
}

function measureText(text, fontSize, family, letterSpacingEm = 0, weight = 400) {
  const font = getFontVariation(family, weight, fontSize);
  const run = font.layout(text);
  const scale = fontSize / font.unitsPerEm;
  const letterSpacingPx = letterSpacingEm * fontSize;
  let width = 0;
  for (const pos of run.positions) {
    width += pos.xAdvance * scale + letterSpacingPx;
  }
  return width - letterSpacingPx;
}

function wrapText(text, maxWidth, fontSize, family, weight) {
  const words = text.split(' ');
  const lines = [];
  let currentLine = '';
  for (const word of words) {
    const testLine = currentLine ? currentLine + ' ' + word : word;
    if (measureText(testLine, fontSize, family, 0, weight) > maxWidth) {
      if (currentLine) lines.push(currentLine);
      currentLine = word;
    } else {
      currentLine = testLine;
    }
  }
  if (currentLine) lines.push(currentLine);
  return lines;
}

// ====== レイアウト計算 ======
// Inter / JetBrains Mono の baseline 起点比(経験値、CSS の font-size top → baseline)
const BASELINE_OFFSET_RATIO = 0.78;

const titleLineHeight = TYPE.title.size * TYPE.title.lineHeight;
const subLines = wrapText(SUB, 700, TYPE.sub.size, 'sans', TYPE.sub.weight);
const subLineHeight = TYPE.sub.size * TYPE.sub.lineHeight;
const subTotalHeight = subLines.length * subLineHeight;

const MARGIN_EYEBROW_BOTTOM = 28;
const MARGIN_SUB_TOP = 36;
const MARGIN_META_TOP = 56;

const contentHeight =
  TYPE.eyebrow.size + MARGIN_EYEBROW_BOTTOM +
  titleLineHeight * 2 + MARGIN_SUB_TOP +
  subTotalHeight + MARGIN_META_TOP +
  TYPE.meta.size;

const contentStartY = (H - contentHeight) / 2;
const eyebrowTop = contentStartY;
const titleTop = eyebrowTop + TYPE.eyebrow.size + MARGIN_EYEBROW_BOTTOM;
const subTop = titleTop + titleLineHeight * 2 + MARGIN_SUB_TOP;
const metaTop = subTop + subTotalHeight + MARGIN_META_TOP;

const innerX = PADDING;
const ELINE_WIDTH = 32;
const ELINE_GAP = 12;

// ====== SVG 構築 ======
const parts = [];
parts.push(`<?xml version="1.0" encoding="UTF-8"?>`);
parts.push(`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ${W} ${H}" width="${W}" height="${H}" role="img" aria-label="brand hero">`);
parts.push(`<defs>`);
parts.push(`<pattern id="dotPattern" x="0" y="0" width="40" height="40" patternUnits="userSpaceOnUse"><circle cx="20" cy="20" r="1" fill="${COLOR.dot}"/></pattern>`);
parts.push(`<radialGradient id="vignette" cx="50%" cy="50%" r="60%"><stop offset="55%" stop-color="rgb(0,0,0)" stop-opacity="0"/><stop offset="100%" stop-color="rgb(0,0,0)" stop-opacity="0.4"/></radialGradient>`);
parts.push(`</defs>`);
parts.push(`<rect width="${W}" height="${H}" fill="${COLOR.bg}"/>`);
parts.push(`<rect width="${W}" height="${H}" fill="url(#dotPattern)"/>`);
parts.push(`<rect width="${W}" height="${H}" fill="url(#vignette)"/>`);

const lineCenterY = eyebrowTop + TYPE.eyebrow.size / 2;
parts.push(`<line x1="${innerX}" y1="${lineCenterY}" x2="${innerX + ELINE_WIDTH}" y2="${lineCenterY}" stroke="${COLOR.accent}" stroke-width="1"/>`);

const eyebrowTextX = innerX + ELINE_WIDTH + ELINE_GAP;
const eyebrowBaselineY = eyebrowTop + TYPE.eyebrow.size * BASELINE_OFFSET_RATIO;
const eyebrowPath = textToPath(EYEBROW, eyebrowTextX, eyebrowBaselineY, TYPE.eyebrow.size, 'mono', TYPE.eyebrow.letterSpacing, TYPE.eyebrow.weight, TYPE.eyebrow.transform);
parts.push(`<path d="${eyebrowPath.d}" fill="${COLOR.textMuted}"/>`);

const title1BaselineY = titleTop + TYPE.title.size * BASELINE_OFFSET_RATIO;
const title1Path = textToPath(TITLE_LINE_1, innerX, title1BaselineY, TYPE.title.size, 'sans', TYPE.title.letterSpacing, TYPE.title.weight);
parts.push(`<path d="${title1Path.d}" fill="${COLOR.textPrimary}"/>`);

const title2BaselineY = titleTop + titleLineHeight + TYPE.title.size * BASELINE_OFFSET_RATIO;
const title2NormalPath = textToPath(TITLE_LINE_2_NORMAL, innerX, title2BaselineY, TYPE.title.size, 'sans', TYPE.title.letterSpacing, TYPE.title.weight);
parts.push(`<path d="${title2NormalPath.d}" fill="${COLOR.textPrimary}"/>`);
const title2AccentPath = textToPath(TITLE_LINE_2_ACCENT, title2NormalPath.endX, title2BaselineY, TYPE.title.size, 'sans', TYPE.title.letterSpacing, TYPE.title.weight);
parts.push(`<path d="${title2AccentPath.d}" fill="${COLOR.accent}"/>`);

subLines.forEach((line, i) => {
  const subBaselineY = subTop + i * subLineHeight + TYPE.sub.size * BASELINE_OFFSET_RATIO;
  const subPath = textToPath(line, innerX, subBaselineY, TYPE.sub.size, 'sans', 0, TYPE.sub.weight);
  parts.push(`<path d="${subPath.d}" fill="${COLOR.textSecondary}"/>`);
});

const META_GAP = 32;
let metaCurrentX = innerX;
const metaBaselineY = metaTop + TYPE.meta.size * BASELINE_OFFSET_RATIO;
META_ITEMS.forEach((item) => {
  const itemPath = textToPath(item, metaCurrentX, metaBaselineY, TYPE.meta.size, 'sans', 0, TYPE.meta.weight);
  parts.push(`<path d="${itemPath.d}" fill="${COLOR.textPrimary}"/>`);
  metaCurrentX = itemPath.endX + META_GAP;
});

parts.push(`</svg>`);

const svgContent = parts.join('\n');
fs.writeFileSync(path.join(__dirname, 'output-raw.svg'), svgContent);
console.log(`Generated: output-raw.svg (${(svgContent.length / 1024).toFixed(2)} KB)`);
console.log(`Sub wraps to ${subLines.length} lines`);
```

## rasterize.js

SVG を 1280×640 PNG にラスタ化して目視 diff の準備をする。

```javascript
const { chromium } = require('playwright');
const fs = require('fs');
const path = require('path');

(async () => {
  const svgFile = process.argv[2] || 'output-raw.svg';
  const outFile = process.argv[3] || 'output-rasterized.png';
  const W = parseInt(process.argv[4] || '1280', 10);
  const H = parseInt(process.argv[5] || '640', 10);

  const svgContent = fs.readFileSync(path.join(__dirname, svgFile), 'utf8');
  const html = `<!doctype html><html><head><style>html,body{margin:0;padding:0;background:#000;}svg{display:block;}</style></head><body>${svgContent}</body></html>`;
  const previewPath = path.join(__dirname, '_preview.html');
  fs.writeFileSync(previewPath, html);

  const browser = await chromium.launch();
  const context = await browser.newContext({ viewport: { width: W, height: H }, deviceScaleFactor: 1 });
  const page = await context.newPage();
  await page.goto('file:///' + previewPath.replace(/\\/g, '/'));
  await page.waitForTimeout(300);
  await page.screenshot({ path: outFile, clip: { x: 0, y: 0, width: W, height: H } });
  await browser.close();
  console.log(`Rasterized: ${outFile} (${W}x${H})`);
})();
```

実行例:
```powershell
node rasterize.js output-raw.svg output-rasterized.png 1280 640
```

その後 Read tool で元 PNG とラスタ化 PNG の両方を読み込んで目視比較する。

## minify.js

SVGO で minify。`removeViewBox: false` と `mergePaths: false` がポイント。

```javascript
const fs = require('fs');
const { optimize } = require('svgo');

const raw = fs.readFileSync('output-raw.svg', 'utf8');
const result = optimize(raw, {
  multipass: true,
  plugins: [
    {
      name: 'preset-default',
      params: {
        overrides: {
          mergePaths: false,                            // 色違い path 混入防止
          cleanupNumericValues: { floatPrecision: 2 },  // 浮動小数点を 2 桁に
        },
      },
    },
    { name: 'removeViewBox', active: false },           // GitHub README で必須
  ],
});

fs.writeFileSync('output.svg', result.data);
console.log(`Original: ${(raw.length / 1024).toFixed(2)} KB`);
console.log(`Minified: ${(result.data.length / 1024).toFixed(2)} KB`);
```

通常 50% 程度削減される。minify 後にもう一度 `rasterize.js output.svg`
を実行して見た目変化なしを確認する。
