# Security

脆弱性や秘密情報の混入は、GitHub のプライベートな報告から送ってください。

https://github.com/yskfuji/qwen4-35b-a3b-hybrid-mlx/security/advisories/new

このリポジトリは文書とリンクです。重みは次の Hugging Face リポジトリにあります。

https://huggingface.co/yskfuji/Qwen4-35B-A3B-Hybrid-MLX

新しい安全フィルタや、推論サーバの境界は足していません。モデルの挙動は基底の Qwen4-35B-A3B と、元にした量子化チェックポイントに従います。

Transformers でトークナイザを読むと、重みリポジトリに同梱された Python の実行確認が出ます。有効にする前に `tokenization_qwen4.py`、`processing_qwen4.py`、`encoding_qwen4.py`、`qwen4_detector.py` を確認してください。自分のマシンでサーバを立てるときは、待受を `127.0.0.1` にしてください。
