[English](README.md) | [日本語](README.ja.md)

# html-to-svg

**HTMLで作ったプレビュー画像を、GitHub の README にきれいに表示できる SVG に変換します。**

たとえばこういう「タイポグラフィのバナー画像」を、PNG ではなく SVG として
書き出せます。

![brand-hero example](examples/brand-hero.svg)

これは Claude Code 用のスキルです。Claude Code に「SVG化して」と頼むと、
HTML を読んで自動的に SVG を作ってくれるようになります。

## こんな人向けです

- **Claude Design で作ったブランド素材を SVG にしたい人**
  Anthropic の [Claude Design](https://claude.ai) で生成したヒーロー画像・
  ロゴ・OG 画像などを HTML としてエクスポートしたあと、それを GitHub の
  README に貼れる SVG に変換したいときに使えます。
- **無料の HTML→SVG 変換ツールで失敗した人**
  ネットで見つかる無料 web ツールは、独自フォントを使うと文字が崩れたり、
  Variable Font(可変フォント)の太さが反映されなかったり、改行位置が
  ブラウザと合わなかったりします。このスキルはフォントを「図形」として
  完全に埋め込むので、どんなフォントでも崩れません。
- **GitHub プロジェクトの README を整えたい個人開発者**
  PNG だとぼやける、サイズが重い、色を変えにくい、という悩みを SVG で解決。
- **デザイナーから受け取った HTML プレビューを実装に組み込むエンジニア**
  ブラウザで見たまんまの SVG が手に入るので、貼るだけで完成します。

---

## なにが嬉しいの?

GitHub の README にバナー画像を貼るとき、ふつうは PNG を使います。
でも PNG にはこんな弱点があります。

- **画面サイズによってはぼやける**(Retina ディスプレイでも鮮明にしようとするとファイルが重くなる)
- **色を一箇所だけ変えたいときも作り直し**になる
- **テキストの編集ができない**(画像に焼き込まれているので)

SVG なら、

- **どんな解像度でも鮮明**(ベクター形式)
- **ファイルサイズが小さい**(同じ内容なら PNG の半分以下)
- **テキストやデザインをコードで管理できる**

ただ、HTML から SVG に変換するのは意外と難しくて、ふつうのツールだと

- フォントの太さ(ボールドなど)が再現されない
- ブラウザで見た時と改行位置がズレる
- GitHub の SVG 表示で文字が消える

…といった問題があります。このスキルはその全部を解決します。

---

## なにができるの?

| できること | 説明 |
|----------|------|
| HTML → SVG 変換 | プレビュー HTML を見て、SVG を作ります |
| フォントを画像化 | 文字をすべて図形(パス)として埋め込むので、どの環境でもズレません |
| 太さの再現 | "Variable Font"(可変フォント)の太さ・サイズ最適化を正しく適用します |
| 改行位置の一致 | ブラウザで見た時と完全に同じ位置で改行されます |
| 検証つき | 作った SVG を一度 PNG に変換して、元の見た目と並べて目視確認します |

---

## 例:こんな感じで動きます

### 元の HTML(brand-hero.html)

ブラウザで見るとこんな感じのデザインがあるとします。

```html
<div class="hero">
  <div class="eyebrow">winsmux · v0.24.5 · apache 2.0</div>
  <h1 class="title">Governance for<br>AI agents <span class="em">on Windows.</span></h1>
  <p class="sub">Permissions, approval workflows, and audit logging...</p>
  <div class="meta">
    <span><strong>Read Guard</strong></span>
    ...
  </div>
</div>
```

### Claude Code に頼む

> "preview/brand-hero.html を SVG にして"

### 出てくる SVG

`examples/brand-hero.svg` のように、ブラウザで見たままの SVG が
できます(上の画像がまさにそれ)。サイズも 139 KB → 56 KB に縮みます。

---

## PNG と SVG を並べて比較

このスキルが作る SVG は、ブラウザのスクリーンショット PNG と見た目は
同じで、ファイルサイズが小さく、どんな解像度でも鮮明です。

| 元の PNG | このスキルの SVG |
|:---:|:---:|
| <img src="examples/brand-hero.png" width="100%" alt="brand-hero PNG"> | <img src="examples/brand-hero.svg" width="100%" alt="brand-hero SVG"> |
| 139 KB · 1280×640 ラスター | **56 KB** · ベクター(任意サイズ) |

両方とも同じ内容ですが、SVG は **60% 軽量** で、Retina ・ 4K ・拡大表示でも
鮮明に表示されます。SVG を右クリック →「画像を新しいタブで開く」→ 400% に
ズームして確認してみてください。

---

## 使い方

### 1. このスキルをインストール

このリポジトリの `SKILL.md` と `references/` を、自分のマシンの
以下の場所にコピーしてください。

```
~/.claude/skills/html-to-svg/
├── SKILL.md
└── references/
    ├── fontkit-vf.md
    └── template-script.md
```

(Windows の場合は `C:\Users\<あなたの名前>\.claude\skills\html-to-svg\`)

### 2. Claude Code に頼む

```
"preview/brand-hero.html を GitHub README で使える SVG にして"
```

または

```
"このバナー HTML を SVG化して"
```

Claude Code がスキルを呼び出して、自動で

1. HTML と CSS を読む
2. 必要なツール(fontkit / Playwright)をインストール
3. SVG を生成する
4. PNG に変換して、元の画像と並べて見比べる
5. 問題なければ assets/ フォルダに配置する

…まで実行します。

### 3. できた SVG を README で使う

```markdown
![hero](assets/brand-hero.svg)
```

これだけ。GitHub でも GitLab でも、ちゃんと表示されます。

---

## 動作環境

- Windows / macOS / Linux(どれでも動きます)
- Node.js(npm が入っていれば OK)
- Claude Code

スキル実行時に必要な npm パッケージ(`fontkit`, `svgo`, `playwright`)は
スキル自身が自動でインストールします。

---

## 仕組み(技術詳細を知りたい人向け)

裏側では `fontkit` というライブラリを使ってフォントを処理しています。
広く使われている `opentype.js` ではなく `fontkit` を選んだ理由は、
Variable Font の太さ(ウェイト)の指定が正しく反映されるからです。

詳しくは [`references/fontkit-vf.md`](references/fontkit-vf.md) と
[`references/template-script.md`](references/template-script.md) に
書いてあります。

---

## ライセンス

[MIT License](LICENSE) — 商用利用も改変も自由です。

---

## 作者

Sora ([@sora_biz](https://x.com/sora_biz))
