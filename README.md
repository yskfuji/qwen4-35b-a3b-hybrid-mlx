# Qwen4-35B-A3B Hybrid MLX

**Language:** English | Japanese

Unofficial mixed-precision MLX checkpoint of [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B). This repository holds the note and the links. The weights are on Hugging Face.

このリポジトリは yskfuji による非公式の記録です。Qwen 公式でも Splash 公式でもありません。文書とリンクだけを置いています。重みは Hugging Face にあります。

## 重み

[yskfuji/Qwen4-35B-A3B-Hybrid-MLX](https://huggingface.co/yskfuji/Qwen4-35B-A3B-Hybrid-MLX)

チェックポイントは 11 シャード、3,260 テンソル、36,688,269,946 バイト（約 34.2 GiB）です。`model.safetensors.index.json` の `total_size` と一致します。

## 構成

言語モデルのテンソルは [unsloth/Qwen4-35B-A3B-MLX-4bit](https://huggingface.co/unsloth/Qwen4-35B-A3B-MLX-4bit/tree/5bd475d476564d08547250ef48373f5faf387e62) の `5bd475d476564d08547250ef48373f5faf387e62` から、PLE / Engram、視覚エンコーダ、MTP は [mlx-community/Qwen4-35B-A3B-oQ4e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp/tree/1818a053e7a73515b84be7661dd628c4db7e375f) の `1818a053e7a73515b84be7661dd628c4db7e375f` から取っています。基底モデルは [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) です。

`config.json` の `quantization` は次のとおりです。

| 対象 | ビット | グループ |
| --- | ---: | ---: |
| ルーティング専門家 `switch_mlp` の gate / up | 4 | 64 |
| ルーティング専門家 `switch_mlp` の down | 5 | 64 |
| 共有専門家、注意、埋め込み、`lm_head` | 8 | 64 |
| n-gram / Engram 表 | 4 | 32 |

MTP の共有専門家のうち 3 テンソルだけグループサイズ 128 の 8-bit です。モードはすべて affine です。

## 読み込み

トークナイザ設定の `auto_map` は、同梱の `tokenization_qwen4.py` を指しています。Transformers で読むと、この Python の実行確認（trust remote code）が出ます。有効にする前に、Hugging Face 上の `tokenization_qwen4.py`、`processing_qwen4.py`、`encoding_qwen4.py`、`qwen4_detector.py` を確認してください。

## 計測

16 コア GPU、48 GiB の M5 Pro で、この Hybrid 重みをローカルの Splash から 1 回ずつ測った値です。decode は回答全体、prefill は 8 回の合計トークンを合計時間で割っています。プレフィックスキャッシュのヒットはゼロです。生の CSV はこのリポジトリに含めていません。

| タスク | 速度 | 範囲 |
| --- | ---: | --- |
| 数学の質問 · decode | 116.3 tok/s | 入力 7,787、生成 1,013 |
| Python · decode | 99.2 tok/s | 期限つき LRU、生成 4,021 |
| 4 種の再生 · prefill | 2,287 tok/s | 入力およそ 7.8K–16.5K |

草稿が次層ミキサの入力を読む挙動（`next_layer_mix`）は、現行 Splash の仕様です。実装は [incoai/splash#951](https://github.com/incoai/splash/pull/951)（作者 jianc99）に入っています。このリポジトリはその変更の作者ではありません。

このチェックポイント自体は NVFP4 の KV キャッシュではありません。Splash 本流の `--kv-format` は `int8` と `bf16` です。

## ライセンス

重みもこの文書も Apache-2.0 です。重みの著作権表示は Copyright 2026 Alibaba Cloud のままです。詳細は [NOTICE](NOTICE) と [LICENSE](LICENSE) を見てください。

## リンク

- 重み: [yskfuji/Qwen4-35B-A3B-Hybrid-MLX](https://huggingface.co/yskfuji/Qwen4-35B-A3B-Hybrid-MLX)
- 基底: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- 言語モデルの量子化元: [unsloth/Qwen4-35B-A3B-MLX-4bit@5bd475d](https://huggingface.co/unsloth/Qwen4-35B-A3B-MLX-4bit/tree/5bd475d476564d08547250ef48373f5faf387e62)
- 補助重み: [mlx-community/Qwen4-35B-A3B-oQ4e-mtp@1818a053](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp/tree/1818a053e7a73515b84be7661dd628c4db7e375f)
- 計測に使った草稿: [RadixArk/Qwen4-35B-A3B-Dflash2@cb9d9b21](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2/tree/cb9d9b21871526620506c9a6fb4d3f5ffff1bdc7)（Hub のライセンス表示は Apache-2.0。このリポジトリは草稿を再配布しません）
- エンジン: [incoai/splash](https://github.com/incoai/splash)
