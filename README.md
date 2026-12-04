# 📐 STG青写真メーカー (STG Blueprint Maker) v1.2

指一本のお絵描き（落書き）から、Gemini / Claude 用のプロンプト＆設計データ（**STG青写真**）を錬成するブラウザツールです。

出力された呪文（または `stg_blueprint.json`）を AI に渡すだけで、描いたイラストが1px黒フチ・16色パレットのドット絵に清書され、その場で遊べる**1ステージ完結型・3分間の縦スクロールシューティングゲーム**が完成します。

[▶ 今すぐ作ってみる](https://siro-pj-tech.github.io/stg_blueprint_maker/index.html)

## ✨ 主な特徴

* **スマホ縦持ち・指一本ペイントUI**
  * **🚀 自機 / 👾 ザコ敵 / 💀 ボス / 💎 アイテム** の4パーツを描画可能（正体メモ入力対応）。
  * **左右対称ミラー描画（ON/OFF）**・太さ3段階・消しゴム・1手戻る（Undo）を搭載。
  * 描くのが面倒なパーツは **「🎲 AIにお任せ」** にチェックを入れるだけで、他のパーツの画風に合わせて AI が自動デザインします。

* **破綻しない「3分間・固定バランス設計」**
  * **タッチ／ドラッグ中**：指に追従移動＋オートショット連射。
  * **ダブルタップ**：自機周囲に電磁バリアを展開（一定時間無敵・クールタイム制）。
  * **パワーアップ3段階進化（計3回出現）**：
    1. 上方向 3WAY（三方向ショット）
    2. 上方向 3WAY ＋ 下方向 1WAY（背面迎撃ショット）
    3. 上方向 パルスレーザー砲（縦64px × 横4px の高威力単発ビームを一定間隔でオート発射）
  * **敵＆ボス設計**：手描きベースのザコ敵＋AI自動生成のザコ敵3種（計4種）と、無敵時間・コア開閉サイクル（ガード／弱点露出）を備えたステージボスが登場。

* **秘密のクリアメッセージ機能**
  * ボス撃破後のリザルト画面に表示するメッセージを自由に設定可能。`stg_blueprint.json` を友達に送って遊ばせ、最後にメッセージを見せるといった使い方もできます。

* **BGM標準内蔵（Colony Escort: 16-Bit Hybrid）**
  * GitHub Pages 上の暗号化BGMデータ（`bgm.dat`）を自動取得・復号してループ再生する仕様を標準搭載（効果音は Web Audio API で自動生成）。

## 🚀 使い方

1. ブラウザで `https://siro-pj-tech.github.io/stg_blueprint_maker/index.html`を開きます。
2. 4つのスロット（自機・ザコ敵・ボス・アイテム）に指やマウスで絵を描きます（一部または全部を「AIにお任せ」にしてもOK）。
3. 正体メモに描いた絵を文字で伝える方法です。AIにお任せでも正体メモにイメージを書いておくと、AIがよしなに解釈してパーツを清書してくれます。
4. 必要に応じて「クリアメッセージ」や「ステージ背景メモ」を入力します。
5. **「📋 AI用『STG青写真呪文』をコピー」** を押すか、**「💾 STG青写真ファイル（stg_blueprint.json）を保存」** を押します。
6. **Gemini** や **Claude** のチャット欄にコピーした呪文を貼り付けて送信（または `stg_blueprint.json` を添付して「実行して」と送信）すると、プレビュー画面上で即座にゲームが起動します！
7. このツールは青写真（設計図）です。このままAIに追加したい機能や修正を伝えて、どんどん改良することができます。貴方の理想のシューティング・ゲームを作ってください。

---

##　サンプルゲーム（このジェネレーターで作りました。制作はAIが行うので、同じプロンプトでも毎回ちょっとずつ違った動きやUIになります）

[CYBER UFO VS BAT LOAD（Gemini Neon）](https://siro-pj-tech.github.io/stg_blueprint_maker/sample(1).html)

[EIGHT CROWNS（Gemini Hydrogen）](https://siro-pj-tech.github.io/stg_blueprint_maker/sample(2).html)

[SEA BATTLE STG（Claude Sonnet5.5）](https://siro-pj-tech.github.io/stg_blueprint_maker/sample(3).html)

※Claudeは画像生成できないので、プロンプトを作ってもらってNanobanana2.1で制作したものを使用しています。

---

## 📁 リポジトリ構成

```
stg_blueprint_maker/
├── index.html                 # STG青写真メーカー本体（単一HTML）
├── sample(1).html             # CYBER UFO VS BAT LOAD（サンプルゲーム1）
├── sample(2).html             # EIGHT CROWNS（サンプルゲーム2）
├── sample(3).html             # SEA BATTLE STG（サンプルゲーム3）
├── bgm.dat                    # デフォルトBGM「Colony Escort: 16-Bit Hybrid」（XOR暗号化済）
└── README.md                  # 本ドキュメント
```

## 📜 ライセンス

MIT License

## 更新履歴

2026.12　V1.2リリース。GitHub公開。
