---
license: apache-2.0
license_link: https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/LICENSE
base_model:
- Qwen/Qwen4-35B-A3B
- unsloth/Qwen4-35B-A3B-MLX-4bit
- mlx-community/Qwen4-35B-A3B-oQ4e-mtp
base_model_relation: quantized
library_name: mlx
pipeline_tag: image-text-to-text
tags:
- qwen4
- mlx
- quantized
- moe
---

# Qwen4-35B-A3B Hybrid MLX

Unofficial mixed-precision MLX merge of Qwen4-35B-A3B. Not an official Qwen or Splash release. Notes and links: [yskfuji/qwen4-35b-a3b-hybrid-mlx](https://github.com/yskfuji/qwen4-35b-a3b-hybrid-mlx).

yskfuji による非公式の混合精度 MLX チェックポイントです。Qwen 公式でも Splash 公式でもありません。説明とリンクは [GitHub](https://github.com/yskfuji/qwen4-35b-a3b-hybrid-mlx) にあります。このリポジトリが重みです。

## 中身

11 シャード、3,260 テンソル、36,688,269,946 バイト（約 34.2 GiB）。

| 部分 | 出典 | リビジョン |
| --- | --- | --- |
| 言語モデル | [unsloth/Qwen4-35B-A3B-MLX-4bit](https://huggingface.co/unsloth/Qwen4-35B-A3B-MLX-4bit/tree/5bd475d476564d08547250ef48373f5faf387e62) | `5bd475d476564d08547250ef48373f5faf387e62` |
| PLE / Engram、視覚、MTP | [mlx-community/Qwen4-35B-A3B-oQ4e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp/tree/1818a053e7a73515b84be7661dd628c4db7e375f) | `1818a053e7a73515b84be7661dd628c4db7e375f` |
| 基底 | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Apache-2.0、Copyright 2026 Alibaba Cloud |

`config.json` の量子化は affine です。ルーティング専門家の gate / up は 4-bit（グループ 64）、down は 5-bit（グループ 64）。共有専門家、注意、埋め込み、`lm_head` は 8-bit（グループ 64。MTP の共有専門家 3 テンソルだけグループ 128）。n-gram / Engram 表は 4-bit（グループ 32）。

## 読み込み

`tokenizer_config.json` の `auto_map` は同梱の `tokenization_qwen4.py` を指します。Transformers は trust remote code の確認を出します。有効にする前に、同梱の `tokenization_qwen4.py`、`processing_qwen4.py`、`encoding_qwen4.py`、`qwen4_detector.py` を読んでください。

## ライセンス

Apache-2.0。重みの著作権表示は Copyright 2026 Alibaba Cloud です。変更点は、上の二つの量子化チェックポイントを一つの MLX チェックポイントにまとめたことです。Unsloth と mlx-community の告知も残しています。
