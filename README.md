# colab-agy-kit

Colab 内蔵の Antigravity CLI (`agy`) に毎回読ませるための、個人用ルールとスキルの置き場。
Colab ランタイムは使い捨てなので、このリポジトリが正本。ノートブック側にだけ書いて終わらせない。

## Colab での使い方

1. ノートブックを開き、ランタイムを接続する
2. ターミナルでこのリポジトリを取得する

```bash
git clone https://github.com/abaddon021/colab-agy-kit.git /content/colab-agy-kit
cp -r /content/colab-agy-kit/skills/* ~/.agents/skills/ 2>/dev/null || true
```

3. ターミナル（またはコマンドパレット）から `agy` を起動し、最初に伝える

```
AGENTS.md（/content/colab-agy-kit/AGENTS.md）のルールに従って。
対象ノートはこのランタイムで開いている NAI移行テスト（Colab）。
```

## 中身

- `AGENTS.md` — Colab 作業の常時ルール（保存先、モデル、CU 節約、秘密情報の扱い）
- `skills/colab-sdxl/SKILL.md` — SDXL 生成ノートの実行・エラー復旧手順
- `skills/colab-lora-train/SKILL.md` — LoRA 学習ノートの実行・監視手順

秘密情報の値はここに書かない。Colab シークレット名だけを参照する。
