---
title: "FastAPI × Claude API で作る日本語ビジネス文書API"
emoji: "📝"
type: "tech"
topics: ["fastapi", "python", "claude", "api"]
published: true
---

# はじめに

日本語のビジネス文書を書くとき、敬語の変換や校正に時間を取られることはありませんか？

本記事では、**Claude API** を使って「敬語変換・校正・トーン変換・要約・メール生成」ができるAPIを **FastAPI** で実装し、**RapidAPI** で販売するまでの手順を解説します。

# 完成したAPI

**Keigo API** として公開しました。

- 敬語変換（「了解」→「かしこまりました」）
- ビジネス文書校正
- トーン変換（カジュアル⇄フォーマル）
- 要約
- メール生成

# 技術スタック

| 用途 | 技術 |
|---|---|
| 言語 | Python 3.12 |
| フレームワーク | FastAPI |
| AI | Claude API (Anthropic) |
| デプロイ | Render |
| 販売 | RapidAPI |

# ディレクトリ構成

keigo-api/
├── app/
│ ├── main.py
│ ├── config.py
│ ├── models.py
│ ├── claude_client.py
│ ├── auth.py
│ ├── keigo.py
│ ├── proofread.py
│ ├── tone.py
│ ├── summarize.py
│ └── email.py
├── requirements.txt
├── Dockerfile
└── .env

text

# 実装

## Claude APIクライアント

```python
from anthropic import Anthropic
from app.config import settings

client = Anthropic(api_key=settings.anthropic_api_key)

def ask_claude(system: str, user: str) -> tuple[str, int]:
    msg = client.messages.create(
        model=settings.claude_model,
        max_tokens=settings.max_tokens,
        system=system,
        messages=[{"role": "user", "content": user}],
    )
    text = "".join(block.text for block in msg.content if block.type == "text")
    tokens = msg.usage.input_tokens + msg.usage.output_tokens
    return text.strip(), tokens
敬語変換エンドポイント
python
from fastapi import Depends, FastAPI
from app.auth import verify_api_key
from app.models import KeigoRequest, ApiResponse
from app.keigo import convert_keigo

app = FastAPI()

@app.post("/v1/keigo", response_model=ApiResponse)
def keigo(req: KeigoRequest, _: str = Depends(verify_api_key)):
    result, tokens = convert_keigo(req.text, req.target)
    return ApiResponse(result=result, tokens_used=tokens)
APIキー認証
python
from fastapi import Header, HTTPException
from app.config import settings

VALID_KEYS = {
    settings.admin_api_key: {"plan": "admin", "limit": 10**9, "used": 0},
}

async def verify_api_key(x_api_key: str = Header(..., alias="X-API-Key")) -> str:
    if x_api_key not in VALID_KEYS:
        raise HTTPException(status_code=401, detail="Invalid API key")
    info = VALID_KEYS[x_api_key]
    if info["used"] >= info["limit"]:
        raise HTTPException(status_code=429, detail="Monthly limit exceeded")
    info["used"] += 1
    return x_api_key
レート制限
python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/v1/keigo")
@limiter.limit("60/minute")
def keigo(request: Request, req: KeigoRequest):
    ...
デプロイ
Render
GitHubにpush

Renderで Web Service 作成

Dockerfileを自動検出

環境変数を設定

デプロイ

Dockerfile
dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
RapidAPI出品
RapidAPIに登録

OpenAPI仕様をインポート

エンドポイント登録

料金プラン設定

料金プラン
プラン	月額	リクエスト数
Basic	$0	100
Pro	$9.99	10,000
Ultra	$29.99	50,000
Mega	$99.99	300,000
まとめ
FastAPIとClaude APIを使えば、個人でも短期間でAPIを公開・販売できます。

FastAPIで高速なAPI実装

Claude APIで高品質な日本語処理

Renderで簡単デプロイ

RapidAPIで収益化

ぜひ、小さなAPIから始めてみてください。

リンク
Keigo API on RapidAPI

note記事
