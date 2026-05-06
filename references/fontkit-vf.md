# fontkit と Variable Font axis

このスキルが opentype.js ではなく fontkit を使う理由と、API の使い方。

## opentype.js が VF axis を反映しない問題

opentype.js (現行 v1.x) は Variable Font の axis 補間を実装していない。
`getVariation` 相当の API を呼んでも、生成される path は default instance のまま
変わらない。

検証コード:
```javascript
const opentype = require('opentype.js');
const fs = require('fs');
const font = opentype.parse(fs.readFileSync('InterVariable.ttf').buffer);
const glyph = font.charToGlyph('G');

const pathDefault = glyph.getPath(0, 0, 88);
const pathBold = glyph.getPath(0, 0, 88, { variation: { wght: 700 } }, font);
console.log('Same?', JSON.stringify(pathDefault.commands) === JSON.stringify(pathBold.commands));
// → true (期待は false)

if (font.variation && font.variation.set) {
  font.variation.set({ wght: 700 });
  const pathBold2 = glyph.getPath(0, 0, 88);
  console.log('Same?', JSON.stringify(pathDefault.commands) === JSON.stringify(pathBold2.commands));
  // → true (期待は false)
}
```

結果: title が wght 600 指定でも wght 400 で描画され、薄く見える。

## fontkit の VF サポート

fontkit (foliojs/fontkit) は VF axis を完全サポートする。

```javascript
const fontkit = require('fontkit');
const font = fontkit.openSync('InterVariable.ttf');

console.log('VF axes:', Object.keys(font.variationAxes));
// → ['opsz', 'wght']
console.log('Named instances:', Object.keys(font.namedVariations));
// → ['Thin', 'ExtraLight', 'Light', 'Regular', 'Medium', 'SemiBold', 'Bold', 'ExtraBold', 'Black']

const v400 = font.getVariation({ wght: 400 });
const v600 = font.getVariation({ wght: 600 });

const g400 = v400.layout('G').glyphs[0];
const g600 = v600.layout('G').glyphs[0];
console.log(g400.path.commands[0]); // { command: 'moveTo', args: [789, -20] }
console.log(g600.path.commands[0]); // { command: 'moveTo', args: [793, -20] }
console.log('advance w400:', g400.advanceWidth); // 1528
console.log('advance w600:', g600.advanceWidth); // 1534.119
```

`getVariation` は新しい sub-font を返し、`layout()` が proper shaping/kerning を
実施する。各 glyph の `.path.commands` が axis 値に応じて補間される。

## Inter の opsz axis(optical sizing)

Inter Variable には `opsz` axis(14-32)もある。これは「最適な文字サイズ」。
ブラウザは `font-optical-sizing: auto`(CSS デフォルト)で font-size に応じて
opsz を自動設定する。

opsz=14 と opsz=22 では glyph の幅・metrics が微妙に異なるため、fontkit でも
明示する必要がある:

```javascript
function getFontVariation(weight, fontSize) {
  // Inter の opsz は 14-32 でクランプ
  const opsz = Math.max(14, Math.min(32, fontSize));
  return baseFont.getVariation({ wght: weight, opsz });
}
```

これにより、22px の sub text の wrap 位置が browser の `max-width: 700px` 動作と
一致する。22px で opsz を 14(default)のままにすると wrap が早まる。

## fontkit の path 座標系

fontkit の glyph path は **font 規格(Y up)**。SVG は **Y down**。
変換時に y を flip する必要がある:

```javascript
function commandsToD(commands, glyphX, glyphY, scale) {
  let d = '';
  for (const cmd of commands) {
    const a = cmd.args;
    const cn = cmd.command;
    if (cn === 'moveTo')           d += `M${glyphX + a[0]*scale} ${glyphY - a[1]*scale} `;
    else if (cn === 'lineTo')      d += `L${glyphX + a[0]*scale} ${glyphY - a[1]*scale} `;
    else if (cn === 'quadraticCurveTo') d += `Q${glyphX + a[0]*scale} ${glyphY - a[1]*scale} ${glyphX + a[2]*scale} ${glyphY - a[3]*scale} `;
    else if (cn === 'bezierCurveTo')    d += `C${glyphX + a[0]*scale} ${glyphY - a[1]*scale} ${glyphX + a[2]*scale} ${glyphY - a[3]*scale} ${glyphX + a[4]*scale} ${glyphY - a[5]*scale} `;
    else if (cn === 'closePath')   d += 'Z ';
  }
  return d;
}
```

## fontkit の layout() vs charToGlyph()

- `font.layout(text)`: proper shaping(ligature, kerning, OpenType features 適用)。
  GlyphRun を返す。`.glyphs[]` と `.positions[]` で各 glyph の position も取れる。
- `font.charToGlyph(char)`: 単一 glyph を取得(shaping なし)。

**常に `layout()` を使う**。kerning/ligature が無いと幅計算がブラウザと合わない。

## letter-spacing の扱い

CSS `letter-spacing: 0.16em` は font-size 13 の場合 13×0.16 = 2.08px を
**各 glyph の advance に加算**(最後の glyph の後にも加算するが、一般に
末尾の余白は無視)。

```javascript
const letterSpacingPx = letterSpacingEm * fontSize;
penX += pos.xAdvance * scale + letterSpacingPx;
```

`measureText` でも同じく加算するが、最後の余分は引いておく:
```javascript
return width - letterSpacingPx;
```
