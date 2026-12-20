---
title: "FastAPIで小さなAPIを11本作って分かった共通骨格 ― コピペで使えるテンプレートと本番化チェックリスト付き"
emoji: "🧩"
type: "tech"
topics: ["fastapi", "python", "claude", "api"]
published: true
---

FastAPIで小さなAPIを11本作りました。画像圧縮、PDF編集、音声文字起こし、Claude APIを使った敬語変換やOCRなどです。11本のアプリコード（`app/*.py`）は物理行数で合計1,714行、空行を除くと1,319行。1本あたりは空行抜きで83〜217行で、ほぼ同じ骨格のコピーに設定と機能モジュールを差し替えて増やしてきました。

この記事では、11本から抜き出した**共通骨格の最小テンプレート**（1ファイル・コピペ可）と、既存コードの弱点をローカルで実際に再現した結果3つ、公開前に潰すための**本番化チェックリスト**を先に公開します。Claude APIの原価計算の式と、実測トークン数を記録するための実装方針も末尾にまとめました。明日自分のAPIを作るときにそのまま使えることが目標です。

## すぐ使える最小テンプレート（1ファイル）

まず成果物です。以下の `main.py` を保存し、依存を入れて起動すれば、`/health`・`X-API-Key`認証・月間上限・レート制限・CORS許可リスト・統一JSONエラーが揃ったAPIが動きます。

```bash
pip install fastapi==0.168.3 uvicorn==0.58.0 slowapi==0.1.10
```

```powershell
# APIキーは16文字以上のランダム値。ソースには書かない
$env:API_KEYS = "<16文字以上のランダム値>"
python -m uvicorn main:app --reload
```

```bash
curl http://127.0.0.1:8000/health
# {"status":"healthy"}

curl -X POST http://127.0.0.1:8000/v1/process \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <APIキー>" \
  -d '{"text":"hello","mode":"upper"}'
# {"result":"HELLO","tokens_used":0}
```

`main.py` の全文です（2026-12-19時点の Python 3.12.9 / FastAPI 0.168.3 / slowapi 0.1.10 でテスト済み）。

```python
"""1ファイル版 小さな FastAPI API テンプレート（記事用の最小版）。

環境変数:
  API_KEYS      必須。カンマ区切りのAPIキー（各16文字以上）
  CORS_ORIGINS  任意。カンマ区切りの許可オリジン。"*" は不可
  MONTHLY_LIMIT 任意。1キーあたりの月間上限（既定 100）
起動: uvicorn main:app
"""

from __future__ import annotations

import logging
import os
import secrets
from typing import Literal

from fastapi import Depends, FastAPI, HTTPException, Request, Security
from fastapi.exceptions import RequestValidationError
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
from fastapi.security import APIKeyHeader
from pydantic import BaseModel, Field
from slowapi import Limiter
from slowapi.errors import RateLimitExceeded
from slowapi.util import get_remote_address
from starlette.exceptions import HTTPException as StarletteHTTPException

logger = logging.getLogger("app")
limiter = Limiter(key_func=get_remote_address)
app = FastAPI(title="Minimal API")
app.state.limiter = limiter

# --- 設定（APIキーは必須・ソースに既定値を書かない） -------------------------
API_KEYS = tuple(k.strip() for k in os.environ.get("API_KEYS", "").split(",") if k.strip())
if not API_KEYS or any(len(k) < 16 for k in API_KEYS):
    raise RuntimeError("API_KEYS must contain comma-separated keys of 16+ characters")

CORS_ORIGINS = [
    o.strip().rstrip("/") for o in os.environ.get("CORS_ORIGINS", "").split(",") if o.strip()
]
if "*" in CORS_ORIGINS:
    raise RuntimeError("CORS_ORIGINS must not contain '*'")
if CORS_ORIGINS:
    app.add_middleware(
        CORSMiddleware,
        allow_origins=CORS_ORIGINS,
        allow_credentials=False,
        allow_methods=["GET", "POST"],
        allow_headers=["Content-Type", "X-API-Key"],
    )

MONTHLY_LIMIT = int(os.environ.get("MONTHLY_LIMIT", "100"))
_used: dict[str, int] = {key: 0 for key in API_KEYS}  # メモリ管理。本番は Redis / DB へ
_api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)


def error_body(code: str, message: str) -> dict[str, dict[str, str]]:
    return {"error": {"code": code, "message": message}}


# --- 認証（X-API-Key + 月間上限） --------------------------------------------
async def verify_api_key(x_api_key: str | None = Security(_api_key_header)) -> str:
    if not x_api_key:
        raise HTTPException(
            401, detail=error_body("missing_api_key", "X-API-Key header is required")
        )
    matched: str | None = None
    for candidate in API_KEYS:
        if secrets.compare_digest(x_api_key, candidate):
            matched = candidate
    if matched is None:
        raise HTTPException(401, detail=error_body("invalid_api_key", "Invalid API key"))
    if _used[matched] >= MONTHLY_LIMIT:
        raise HTTPException(
            429, detail=error_body("monthly_limit_exceeded", "Monthly request limit exceeded")
        )
    _used[matched] += 1
    return matched


# --- 例外ハンドラ（どのエラーも統一JSONにする） ------------------------------
@app.exception_handler(RateLimitExceeded)
async def rate_limit_handler(request: Request, exc: RateLimitExceeded) -> JSONResponse:
    return JSONResponse(
        status_code=429,
        content=error_body("rate_limit_exceeded", "Rate limit exceeded. Please retry later."),
    )


@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError) -> JSONResponse:
    details = [
        {"location": list(e.get("loc", [])), "message": e.get("msg", "invalid value")}
        for e in exc.errors()
    ]
    return JSONResponse(
        status_code=422,
        content={
            "error": {"code": "validation_error", "message": "Invalid request", "details": details}
        },
    )


@app.exception_handler(StarletteHTTPException)
async def http_exception_handler(
    request: Request, exc: StarletteHTTPException
) -> JSONResponse:
    if isinstance(exc.detail, dict) and "error" in exc.detail:
        content = exc.detail
    elif exc.status_code == 404:
        content = error_body("not_found", "Resource not found")
    else:
        content = error_body("http_error", str(exc.detail))
    return JSONResponse(status_code=exc.status_code, content=content, headers=exc.headers)


@app.exception_handler(Exception)
async def unhandled_exception_handler(request: Request, exc: Exception) -> JSONResponse:
    # 内部エラーの詳細はログにだけ出し、レスポンスには含めない
    logger.exception("Unhandled error on %s %s", request.method, request.url.path)
    return JSONResponse(
        status_code=500, content=error_body("internal_error", "Internal server error")
    )


# --- モデルとエンドポイント（ここを自分の機能に差し替える） ------------------
class ProcessRequest(BaseModel):
    text: str = Field(min_length=1, max_length=5000)
    mode: Literal["upper", "lower"] = "upper"


class ProcessResponse(BaseModel):
    result: str
    tokens_used: int = 0


@app.get("/")
async def root() -> dict[str, str]:
    return {"name": app.title, "status": "ok"}


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "healthy"}


@app.post("/v1/process", response_model=ProcessResponse)
@limiter.limit("30/minute")
async def process(
    request: Request,
    payload: ProcessRequest,
    _: str = Depends(verify_api_key),
) -> ProcessResponse:
    result = payload.text.upper() if payload.mode == "upper" else payload.text.lower()
    return ProcessResponse(result=result, tokens_used=0)
```

`/v1/process` は動作確認用のダミーです。`ProcessRequest`・`ProcessResponse`・`process()` を自分の機能に差し替えてください。

### このコードで最初から潰している穴

- APIキーは環境変数 `API_KEYS` が必須。未設定や16文字未満なら起動時に `RuntimeError` で止まり、既定キーで動き続けません。
- `X-API-Key` が未指定なら 401 `missing_api_key`、不一致なら 401 `invalid_api_key`。比較には `secrets.compare_digest` を使っています。
- APIキーごとの月間上限を超えたら 429 `monthly_limit_exceeded`（※メモリ管理。後述の穴2を参照）。
- slowapi のレート制限超過も 429 `rate_limit_exceeded` の統一JSON。
- CORSは `CORS_ORIGINS` に列挙したオリジンだけ。`*` を設定すると起動時に拒否します。
- 入力エラーは 422 `validation_error`、未知のパスは 404 `not_found`、想定外の例外は 500 `internal_error`。500の詳細はログにだけ出し、レスポンスには含めません。
- `/health` は認証なしで 200 を返します。

テストは8件で確認しました（認証、正常系、422、月間上限、CORS、404）。`test_main.py` の抜粋です。

```python
import os
os.environ["API_KEYS"] = "test-key-0123456789abcdef"
os.environ["MONTHLY_LIMIT"] = "3"
from fastapi.testclient import TestClient
from main import app

def test_auth_and_process():
    with TestClient(app) as client:
        assert client.get("/health").status_code == 200
        assert client.post("/v1/process", json={"text": "hello"}).status_code == 401
        res = client.post(
            "/v1/process",
            json={"text": "hello"},
            headers={"X-API-Key": "test-key-0123456789abcdef"},
        )
        assert res.json() == {"result": "HELLO", "tokens_used": 0}
```

## 11本のAPIは同じ骨格でできている

実際に作った11本は次のとおりです。行数は `app/*.py` の空行を除く行数です。

| API | 内容 | 主な依存・処理 | 行数 |
|---|---|---|---:|
| Keigo API | 敬語変換・校正・トーン変換・要約・メール生成 | FastAPI + Claude API | 217 |
| PDF Summarizer API | PDFアップロード→要約 | Claude API + PyPDF2 | 122 |
| OCR API | 画像から文字起こし | Claude Vision + Pillow | 140 |
| Whisper API | 音声の文字起こし | faster-whisper + ffmpeg | 111 |
| TTS API | テキスト読み上げ（MP3） | gTTS | 83 |
| BG Remover API | 画像の背景除去（透過PNG） | rembg + Pillow | 92 |
| Image Compressor API | 画像圧縮（JPEG/PNG/WebP） | Pillow | 104 |
| Image Resizer API | 画像リサイズ | Pillow | 91 |
| PDF Editor API | PDFの結合・分割・回転 | PyMuPDF | 155 |
| PDF to Image API | PDFの指定ページを画像化 | PyMuPDF + Pillow | 101 |
| QR Code Generator API | テキストからQRコードPNG | qrcode + Pillow | 103 |

11本を集計すると、`app/*.py` は70ファイル・物理1,714行（空行除く1,319行）、`requirements.txt` の非空行は合計95行、ビジネスエンドポイントは合計17本でした。全APIが `app/{main,config,auth,models}.py` ＋ 機能モジュール、`requirements.txt`、`Dockerfile` という同じ構成です（`/`・`/health` を含むルート総数は49）。

- 11本とも `X-API-Key` 認証、slowapi のIP単位レート制限、`/health`、Docker の `uvicorn ... --workers 1` を持っています。
- スタックは FastAPI 0.115.0 / Uvicorn 0.32.0 / Pydantic 2.9.2 / Anthropic SDK 0.39.0 などを2024年秋頃に固定したままです（2026-12-18時点の最新版は FastAPI 0.168.3、Anthropic SDK 2.22.0 など。最新版での既存コード動作は未検証）。
- フォルダの最終更新日時は 2026-09-18〜2026-10-17 の範囲でした。これはフォルダの更新日時であり、作成日や開発期間・作業時間ではありません。

同じ型にしておくと、1本目を作ったあとは設定と機能モジュールの差し替えで増やせます。ただし、11本作って見えたのは「共通化で速くなる」ことより「共通の穴も11本にコピーされる」ことでした。

## 実際にやらかした穴3つ（ローカル再現つき）

ここからは、既存11本のコードに残っている弱点を、同じパターンの最小アプリでローカル再現した結果です。有料APIは呼ばず、Claude呼び出しは `time.sleep(0.5)` のモックに置き換えました。環境は Python 3.12.9 / FastAPI 0.168.3 です。

### 穴1: 不正なページ指定が 500 `Internal Server Error` になる

`pdf-editor-api` の `_parse_pages` は `"1,3,5"` や `"1-3"` を `int()` で数値に変換しますが、例外処理がありません。同じロジックを素朴な `async def split(pages: str = Form(...))` に載せて実行しました。

```text
POST /v1/split pages='1-3' -> 200 application/json {"pages":[0,1,2]}
POST /v1/split pages='abc' -> 500 text/plain Internal Server Error
```

`pages='abc'` では `int("abc")` の `ValueError` が未処理のまま500になり、本文もJSONではなく `text/plain` の `Internal Server Error` です。クライアントの入力ミスがサーバー障害扱いになるので、利用側のエラー処理も監視も壊れます。

修正は、機能モジュール側で例外を捕まえて 400 の統一JSONに変換します。最小テンプレートの `HTTPException` ハンドラは `detail` に `{"error": ...}` が入っているとそのままJSONにするので、次の形で揃います。

```python
try:
    page_nums = parse_pages(pages)
except ValueError as exc:
    raise HTTPException(
        status_code=400,
        detail=error_body("invalid_page_spec", "pages must look like '1,3,5' or '1-3'"),
    ) from exc
```

```text
[修正後] pages='abc' -> 400 application/json {"error":{"code":"invalid_page_spec","message":"pages must look like '1,3,5' or '1-3'"}}
```

### 穴2: メモリ内カウンタは再起動で戻り、2プロセスで上限が2倍になる

既存11本は利用回数 `used` をプロセス内メモリに持っています。月間上限2のつもりで辞書カウンタを使った場合を再現しました。

```text
worker1 に3回リクエスト: [200, 200, 429]
再起動後（同じキー）に1回: status=200 {"used": 1}
2プロセス相当（各上限2）で合計4回が200で通過（上限2のはずが2倍）
```

1プロセス内では上限が効いていますが、再起動すると回数が0に戻ります。`--workers 2` や複数インスタンスでは、各プロセスが別々に上限まで受け付けるので、実質的な上限は「設定値 × プロセス数」です。Claude APIのように使うほど原価が増えるAPIでは、無料枠や上限の意味が崩れます。

対策は、カウンタをプロセス外に置くことです。Redisの `INCR` ＋ 月次TTL、またはDBの原子的カウンタに置き換えます。この記事の最小テンプレートも同じくメモリ管理なので、公開して複数ワーカーにする前に置き換えてください（単一ワーカーで動かす間の暫定実装です）。

### 穴3: `async def` の中の同期呼び出しがイベントループを止める

`pdf-summarizer-api` は `async def summarize_pdf` から同期の `summarizer.py`（`client.messages.create`）を呼んでいます。同じ構造を、0.5秒かかる同期呼び出しのモックで再現し、同時に `/health` を投げて応答時間を測りました。

| 実装 | `/health` が返るまで | 全体 |
|---|---:|---:|
| `async def` 内で同期呼び出し | 0.506秒 | 0.506秒 |
| `asyncio.to_thread` で逃がす | 0.008秒 | 0.508秒 |

同期呼び出し中はイベントループが塞がるため、同じワーカーに来たヘルスチェックや他のリクエストが待たされます。修正は、同期クライアントのままなら `await asyncio.to_thread(...)` で逃がすか、エンドポイントを `def` にしてスレッドプールで実行する、あるいは `AsyncAnthropic` を使う、のいずれかです。あわせてタイムアウトと限定的なリトライも入れます。上の秒数はこのPCでの1回の計測値で、環境により変動します。

### ほかにも棚卸しで見つかったもの

CORSの全開放（`allow_origins=["*"]`）、テストがほぼ空、開発用の既定キーがソースに直書きされていた箇所、Whisper APIの一時ファイル未削除、PDF画像化のDPI上限なし、RapidAPIの料金プラン名とコード内プラン名の不一致（Keigo API）なども見つかりました。個別の対策は次のチェックリストにまとめます。

## Claude APIの原価: 式と上限の考え方

正直に書くと、**実測のトークン数と実原価は未計測**です。有料APIを呼ぶ検証はしていないため、実際の `usage` の値をここに載せることはできません。代わりに、既存コードに入っている上限値と2026-12-18時点の公式価格を使って、外れにくい考え方を示します。

原価は次の式で計算します。

```text
1リクエストの原価 =
  入力トークン数 × 入力単価 + 出力トークン数 × 出力単価
```

Claude APIの価格（USD / 100万トークン、2026-12-18時点のAnthropic公式ページで確認）は、Haiku 5.5（`claude-haiku-5-5`）が入力 $0.10 / 出力 $0.50（10万トークン以下のプロンプト。超えると $0.50 / $2.50）、Haiku 4.5（`claude-haiku-4-5`）が入力 $1 / 出力 $5 です。既存3本は `claude-haiku-4-5` を固定していましたが、公式は現行の Haiku 5.5 への移行を案内しています（`claude-haiku-4-5` 自体は2026-12-18時点で有効・Legacy扱い）。トークナイザが異なり同じ文でもトークン数が変わるため、単価だけでなく実測トークン数での比較が必要です。

実装で効くのは、出力トークンが `max_tokens` で頭打ちになることです。既存コードの値（Keigo APIは1024、PDF Summarizer APIとOCR APIは2048）で、出力費の上限を計算すると次のようになります。

| 設定 | Haiku 4.5（出力$5/MTok） | Haiku 5.5（出力$0.50/MTok） |
|---|---:|---:|
| `max_tokens=1024` | 最大 $0.00512（約0.77円） | 最大 $0.000512（約0.077円） |
| `max_tokens=2048` | 最大 $0.01024（約1.54円） | 最大 $0.001024（約0.154円） |

（1ドル=150円と仮定した概算。実際の請求額ではなく、出力費だけの上限。入力費は含みません。）

入力トークン数は送信する文の長さに依存するので、実測が必要です。既存コード（Anthropic SDK 0.39.0）はレスポンスの `tokens_used` として `usage.input_tokens` と `usage.output_tokens` の合計を返しているので、同じ値をリクエストごとにログへ残せば、あとから「実測トークン数 × 公式単価」で計算できます。SDK 2.x での差分は未検証です。送信前の目安として文字数を数えるなら、次のようなコマンドでプロンプトの文字数を確認できますが、文字数とトークン数は一致しないので、あくまで入力上限のチェック用と割り切ってください。

```bash
python -c "import pathlib; print(len(pathlib.Path('prompt.txt').read_text(encoding='utf-8')), '文字')"
```

## 公開前にやる本番化チェックリスト

最後に、11本の棚卸しと今回の再現から作ったチェックリストです。14項目あります。「この記事のコード」欄は最小テンプレートの対応状況です。

| # | チェック項目 | なぜ必要か | この記事のコードでの対応 |
|---:|---|---|---|
| 1 | APIキーをソースに書かず、環境変数で必須にする | 漏洩・既定キーでの無料利用を防ぐ | 対応済み（`API_KEYS` 必須、16文字未満は起動拒否） |
| 2 | APIキーは十分な長さのランダム値にする | 推測・使い回しを防ぐ | 対応済み（長さ検査。発行・失効管理は未対応） |
| 3 | `X-API-Key` の未指定・不一致を 401 のJSONで返す | 不正利用と挙動の曖昧さを防ぐ | 対応済み（`missing_api_key` / `invalid_api_key`） |
| 4 | 月間上限をキーごとに持ち、超過は 429 のJSONで返す | 原価の暴走を防ぐ | 一部対応（メモリ管理。本番はRedis/DBへ置換） |
| 5 | IP単位のレート制限を入れ、超過時も統一JSON | 連打・DoSの緩和 | 対応済み（slowapi、`rate_limit_exceeded`） |
| 6 | CORSは許可オリジンのみ（`*` 禁止） | 他サイト経由のブラウザ悪用を防ぐ | 対応済み（`CORS_ORIGINS` 許可リスト、`*` は起動拒否） |
| 7 | 入力の型・長さ・選択肢をPydanticで制限する | 異常入力・巨大入力の負荷を防ぐ | 対応済み（`Field`・`Literal`） |
| 8 | 機能内の例外を 4xx の統一JSONに変換する | 入力ミスが500になるのを防ぐ | 土台あり（`HTTPException(detail=error_body(...))` を機能側で使う） |
| 9 | 想定外例外は 500 の統一JSONにし、詳細を返さない | 内部情報の漏洩を防ぐ | 対応済み（詳細はログのみ） |
| 10 | `/health` を認証なしで用意する | デプロイ・監視の確認用 | 対応済み |
| 11 | 外部API呼び出しで非同期を止めず、タイムアウトとリトライを入れる | 遅延の波及と無限待ちを防ぐ | 方針のみ（穴3の修正を機能実装時に追加） |
| 12 | ファイル・PDF・画像のサイズ・形式・ページ・DPIを検証する | メモリ消費とクラッシュを防ぐ | 未対応（バイナリAPIを作るときに追加） |
| 13 | 一時ファイルは `try/finally` で確実に削除する | ディスク圧迫を防ぐ | 未対応（必要時） |
| 14 | 外部APIをモックしたpytestを用意し、CIで回す | 壊れた状態で公開しない | 一部対応（8テストで確認。DockerビルドとCI実行は未検証） |

## 最後に

11本作って分かったのは、APIは同じ骨格を使えば速く作れる一方で、**公開して売る・運用する段階では共通の穴もまとめて増える**ということでした。だからこそ、骨格とチェックリストを先に固めてから機能を足すのが効くと感じています。この記事のコードとチェックリストを、明日の自分のAPIづくりに使ってもらえれば嬉しいです。

この続き（Claude APIを安全に組み込むキット、RapidAPIでの出品、料金プラン設計、原価管理、集客・販売の現実など）は、Zennの有料本と特典テンプレートとして整理する予定です。

## 参考

- Anthropic「Pricing」（確認日 2026-12-18）: https://platform.claude.com/docs/en/about-claude/pricing
- Anthropic「Models overview」（確認日 2026-12-18）: https://platform.claude.com/docs/en/models/overview
- Anthropic「Claude Haiku 4.5」（確認日 2026-12-18）: https://platform.claude.com/docs/en/models/haiku-4-5/overview
- PyPI（主要パッケージの版確認、確認日 2026-12-18）: https://pypi.org/
