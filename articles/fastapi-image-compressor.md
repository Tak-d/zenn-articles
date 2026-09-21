---
title: "FastAPI + Pillow で画像圧縮APIを作る"
emoji: "🖼️"
type: "tech"
topics: ["fastapi", "python", "api", "image"]
published: true
---

# はじめに

画像を圧縮するAPIをFastAPIで作り、RapidAPIで公開しました。

# 技術スタック

- FastAPI
- Pillow
- Render
- RapidAPI

# 実装

## 画像圧縮ロジック

```python
from PIL import Image
import io

def compress_image(image_bytes, quality=80, output_format="jpeg"):
    input_image = Image.open(io.BytesIO(image_bytes))
    if output_format.lower() in ("jpeg", "jpg"):
        if input_image.mode in ("RGBA", "P"):
            input_image = input_image.convert("RGB")
        fmt = "JPEG"
    else:
        fmt = output_format.upper()
    buf = io.BytesIO()
    input_image.save(buf, format=fmt, quality=quality, optimize=True)
    return buf.getvalue()

    @app.post("/v1/compress")
async def compress(
    file: UploadFile = File(...),
    quality: int = Form(80),
    format: str = Form("jpeg"),
):
    image_bytes = await file.read()
    result = compress_image(image_bytes, quality, format)
    return Response(content=result, media_type=f"image/{format}")

    デプロイ
RenderにDockerでデプロイ。

公開
RapidAPIで公開。

リンク
https://rapidapi.com/matsutake4949/api/image-compressor6

まとめ
FastAPI + Pillowで簡単に画像圧縮APIが作れます。