# Figma SCSS スターター｜使い方ガイド

Figma のデザインカンプから、コーディングを始める前の「土台（SCSS）」を
Claude Code に自動で作ってもらうためのプロジェクトです。

色・文字サイズ・余白・角丸を1個ずつ手で拾う作業から解放されて、
**いきなりコーディングを始められる状態**を作るのがゴールです。

---

## できること

- Figma のカンプから **色・文字サイズ・余白・角丸** を読み取って変数化
- レスポンシブで使う **mq mixin** を用意
- 「何をどう変数にしたか」のメモを自動で残す

> 完璧なデザイン再現をするものではありません。
> あくまで「コーディングの下ごしらえ」を整えるツールです。

---

## 事前に用意するもの

- Figma デスクトップアプリ（Dev または Full シート）
- Claude Code が使えるパソコン
- コーディングする案件のフォルダ

---

## 使い方（4ステップ）

### STEP 1. Figma 側で MCP サーバーを起動する

1. Figma デスクトップアプリでカンプを開く（最新版にしておく）
2. 画面下のツールバーで Dev Mode に切り替える（ショートカット `Shift + D`）
3. インスペクトパネルの「MCP server」で「Enable desktop MCP server」をクリック
4. 「サーバーが起動しました」の表示が出ればOK

### STEP 2. Claude Code に Figma をつなぐ（初回だけ）

案件フォルダで、ターミナルに次のコマンドを打ちます。

```
claude mcp add --transport sse figma-dev-mode http://127.0.0.1:3845/sse
```

つながったか確認：

```
claude mcp list
```

`figma-dev-mode` が表示されればOKです。
（もし `/sse` でつながらない場合は、`--transport http` と `http://127.0.0.1:3845/mcp` で試してください）

### STEP 3. 土台を作ってもらう

1. Figma で、土台を作りたいフレーム（例：PC版トップページ全体）を選択する
2. 案件フォルダで `claude` を起動する
3. こう頼むだけ：

```
このフォルダの CLAUDE.md に従って、選択中のFigmaフレームから下ごしらえを作って
```

`src/scss/_variables.scss` と `src/scss/_mixin.scss` が作られ、
このREADMEに「何を変数化したか」のメモが追記されます。

### STEP 4. コーディングを始める

作られた変数と mixin を読み込んで、コーディングに入ります。

```scss
@use "variables" as *;
@use "mixin" as *;

.button {
  background: $color-primary;
  border-radius: $radius-sm;
  padding: $space-xs $space-md;

  @include mq(tab) {
    padding: $space-sm $space-lg;
  }
}
```

---

## よく使う書き方

### 色を使う

```scss
color: $color-text;
background: $color-bg;
```

### 余白を使う

```scss
margin-bottom: $space-md;
```

### レスポンシブにする（スマホ→大きい画面の順で書く）

```scss
.title {
  font-size: $fs-h2; // まずスマホ用
  @include mq(pc) {
    font-size: $fs-h1; // PC幅以上で大きく
  }
}
```

---

## 困ったときは

- **数値がうまく取れない** → Figmaでフレームを選択し直して、もう一度頼んでみてください
- **変な変数名になる** → CLAUDE.md の「命名のルール」を調整できます
- **MCPがつながらない** → Figmaデスクトップでサーバーが起動しているか確認してください

---

## 自動メモ欄（Claude Code が追記します）

<!-- ここに「何を変数化したか」「個別対応が必要そうな値」が記録されます -->
