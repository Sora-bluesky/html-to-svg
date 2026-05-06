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

## インストール

このスキルは [Claude Code 公式のスキル規約](https://code.claude.com/docs/en/skills)に
従っています。スコープ(どこで使えるようにしたいか)に合わせて、
インストール先を選んでください。

| 場所 | パス | 利用範囲 |
|------|------|---------|
| **個人用** *(おすすめ)* | `~/.claude/skills/html-to-svg/` | あなたの全プロジェクト |
| **プロジェクト用** | `<repo>/.claude/skills/html-to-svg/` | そのリポジトリのみ |
| **プラグイン同梱** | `<plugin>/skills/html-to-svg/` | プラグイン有効時 |

ディレクトリ構造は公式スキル仕様と同じです:

```
html-to-svg/
├── SKILL.md                   # 必須 — Claude が読むスキル本体
├── references/                # 任意 — 必要時のみロードされる詳細
│   ├── fontkit-vf.md
│   └── template-script.md
└── examples/                  # 任意 — 人間用、Claude には読まれない
    ├── brand-hero.png
    └── brand-hero.svg
```

Claude が必要とするのは `SKILL.md` と `references/` だけ。`examples/` は
リポジトリを見る人のための見本です。

### かんたんインストール(個人用)

シェルに合わせてどちらかを実行してください。

**Windows(PowerShell)**
```powershell
git clone https://github.com/Sora-bluesky/html-to-svg "$HOME\.claude\skills\html-to-svg"
```

**macOS / Linux(bash / zsh)**
```bash
git clone https://github.com/Sora-bluesky/html-to-svg ~/.claude/skills/html-to-svg
```

これだけです。Claude Code は `~/.claude/skills/` を監視していて、新しい
スキルを **再起動なしで自動認識**します(ただし `~/.claude/skills/`
ディレクトリ自体を初めて作った場合のみ Claude Code の再起動が必要)。

### ロードされたか確認

Claude Code セッション内で:

```
スキル一覧を見せて
```

`html-to-svg` が表示されればOK。`/html-` と入力すると候補にも出ます。

### あとから更新

```bash
cd ~/.claude/skills/html-to-svg && git pull
```

## 使い方

3 通りの呼び出し方があります。やりやすい方法でどうぞ。

### 方法1 — やりたいことを書くだけ

Claude Code がスキルの説明文を読んで自動で判断します。次のどれでも OK:

- "preview/brand-hero.html を GitHub で使える SVG にして"
- "このバナー HTML を SVG化して"
- "GitHub で崩れない SVG に変換して"
- "Claude Design からエクスポートしたアセットを SVG にして"

### 方法2 — スラッシュコマンドで直接呼ぶ

Claude Code で `/` を入力して `html-to-svg` を選ぶか、こう打ちます:

```
/html-to-svg preview/brand-hero.html
```

スラッシュコマンドは表現に左右されず確実に呼び出せます。

### 方法3 — ファイルパスを参照して頼む

```
@preview/brand-hero.html これを SVG にして
```

### 呼び出した後にやってくれること

どの方法でも、Claude Code は以下のパイプラインを最後まで実行します:

1. HTML と CSS を読む
2. フォントファイルを調べて Variable Font の軸を検出
3. 一時ワークスペースに `fontkit` / `playwright` / `svgo` をインストール(初回のみ)
4. すべての文字をパス化した SVG を生成
5. SVG を PNG に戻して、元の画像と並べて見せてくれる
6. SVGO で minify(だいたい半分くらいになる)
7. 検証 OK なら `assets/` フォルダに配置

### できた SVG を README で使う

```markdown
![hero](assets/brand-hero.svg)
```

GitHub でも GitLab でも、`<img src="*.svg">` が動く環境ならどこでも表示
されます。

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
