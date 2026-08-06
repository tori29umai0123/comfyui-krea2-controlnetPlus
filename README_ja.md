# ComfyUI Krea2 Control Plus

Language: [English](README.md) | [日本語](README_ja.md)

`comfyui-krea2-controlnet` をベースにしたPlus版です。Krea2 Control LoRA推論用のComfyUIノードに、Control LoRA Loaderの `start_percent` と `end_percent` を追加しています。ComfyUI標準のKrea2推論経路を保ったまま、LoRA checkpointの拡張input projectionをサンプリング中に使用し、VAEでエンコードしたcontrol latentを注入します。

<img width="4259" height="2044" alt="Krea2t_00048_" src="https://github.com/user-attachments/assets/9b7390fb-420c-4b15-8c5b-88a24969280e" />

<img width="4259" height="2044" alt="Krea2t_00026_" src="https://github.com/user-attachments/assets/429b7373-5716-420a-ba3e-aae261a580f6" />

## ノード

- `Krea2 Control Plus LoRA Loader`: `models/loras` からKrea2 Control LoRAを読み込み、対応するblock LoRA weightをKrea2モデルへ適用し、拡張input projectionとサンプリングwrapperを準備します。`start_percent` と `end_percent` で、control latent projectionをサンプリング中のどの範囲で有効にするか指定できます。
- `Krea2 Control Plus Image Encode`: 任意のcontrol `IMAGE` をKrea2/Qwen VAEでエンコードします。Depth Anything、Canny、OpenPose、lineart、normal mapなど、[`comfyui_controlnet_aux`](https://github.com/Fannovel16/comfyui_controlnet_aux) のpreprocessor出力を接続できますが、このノード自体は `comfyui_controlnet_aux` をimportしたり呼び出したりしません。
- `Krea2 Control Plus Apply`: エンコード済みcontrol latentをKrea2用のlatent空間へ変換し、Control LoRAを読み込んだ後のMODELへ接続します。

## Plus機能

![Krea2 Control Plus LoRA Loaderの開始パーセントと終了パーセント設定](sample/plus.png)

`Krea2 Control Plus LoRA Loader` では `start_percent` と `end_percent` を指定できます。これにより、デノイズ処理のどの区間でcontrol latentを効かせるかを調整できます。

- `start_percent=0.0` はサンプリング開始からcontrolを有効にします。
- `end_percent=1.0` はサンプリング終了までcontrolを有効にします。
- 例として `start_percent=0.2`、`end_percent=0.7` にすると、サンプリング全体の20%から70%の区間だけcontrol latent projectionが有効になります。

指定範囲の外では、control tokenを注入せず、元のKrea2 input projectionで処理します。LoRA block weight自体は `ModelPatcher` 経由で読み込まれ、`start_percent` / `end_percent` はcontrol latent projectionの有効区間を制御します。

## サンプル

| 入力画像 | 出力画像 |
| --- | --- |
| ![入力control画像](sample/input.png) | ![Krea2 Control Plus出力画像](sample/output.png) |

## 基本ワークフロー

<img width="2018" height="721" alt="8c831c0055122b8090e69e2dd97cbce5" src="https://github.com/user-attachments/assets/1859f3d0-eb56-4729-abc2-8757af77bc34" />

1. 通常のComfyUIノードでcontrol imageを用意するか、[`comfyui_controlnet_aux`](https://github.com/Fannovel16/comfyui_controlnet_aux) のpreprocessor出力を接続します。
2. `Krea2 Control Plus Image Encode` でcontrol imageをKrea2/Qwen image VAEによりエンコードします。通常は `match_latent_size` のまま、samplerに渡すlatentをこのノードの `latent` 入力へ接続します。
3. `Krea2 Control Plus LoRA Loader` でKrea2 Control LoRAを読み込みます。
4. `Krea2 Control Plus Apply` でエンコード済みcontrol latentをMODELへ接続します。
5. 出力されたMODELをsamplerへ送ります。

サンプルワークフロー: [`example_workflows/Krea2Controlnet.json`](example_workflows/Krea2Controlnet.json)

`Krea2 Control Plus Apply` はloaderの後に必ず必要です。Control LoRAだけを読み込み、control latentが接続されていない場合は、部分的にpatchされたモデルとして黙って動くのではなくエラーになります。

## 画像エンコード設定

`Krea2 Control Plus Image Encode` はdepth、canny、poseなどのpreprocessorを実行しません。画像に対する軽量なtensor処理だけを行います。

- `channel_mode`: RGBのまま使うか、grayscaleに変換してRGBへ戻してからVAEエンコードします。
- `normalize`: `per_image_minmax` は画像ごとにmin/max正規化します。depth系の参照フローに合わせたい場合に有効です。
- `invert`: preprocessorやLoRA学習時の規約に合わせて `[0,1]` のcontrol値を反転します。
- `batch_mode`: `independent_images` は画像batchを独立サンプルとして扱います。`video_frames` はComfyUI標準のvideo風VAE挙動を維持します。

公開されているdepth LoRAをDepth Anything出力で使う場合、最初は `channel_mode=grayscale`、`normalize=per_image_minmax`、`invert=false` が目安です。depth previewで近い物体が暗く、遠い物体が明るい場合だけ `invert` を有効にしてください。

Public depth LoRA weights: [Patil/Krea-2-depth-controlnet](https://huggingface.co/Patil/Krea-2-depth-controlnet)

canny、pose、lineart、normalなど他のLoRAでは、通常 `channel_mode=rgb`、`normalize=none`、`invert=false` から始めます。

control typeはLoRA checkpointで決まります。depth LoRAにはdepth系control image、pose、canny、normal LoRAには対応するpreprocessor画像を入力してください。

## 謝辞

Krea2 control-LoRA推論パイプラインを公開している [Krea-2-controlnet](https://github.com/Tanmaypatil123/Krea-2-controlnet) に感謝します。

公開depth Control LoRA weightを提供している [Patil/Krea-2-depth-controlnet](https://huggingface.co/Patil/Krea-2-depth-controlnet) に感謝します。
