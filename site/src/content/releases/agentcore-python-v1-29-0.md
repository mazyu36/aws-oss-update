---
title: "AgentCore Python SDK v1.29.0 リリース解説"
version: "v1.29.0"
repository: "agentcore-python"
repositoryDisplayName: "AgentCore Python SDK"
releaseType: "stable"
date: 2026-11-30
summary: "AgentCore Payments にマーチャントチェックアウト用の SDK サポートが追加されました。Stripe / PayPal / Amazon Pay のクレデンシャルプロバイダ、create / get / initiate / authorize / capture / cancel を含む Payment Intent ライフサイクル、ランタイム呼び出しに紐付く Intent ツール、そしてクレデンシャル不要の AWS Billing コネクタが新たに提供されます。"
releaseUrl: "https://github.com/aws/bedrock-agentcore-sdk-python/releases/tag/v1.29.0"
---

## 概要

このリリースでは、AgentCore Payments にマーチャントチェックアウト (購入者が merchant から商品やサービスを購入するフロー) 向けの SDK サポートが追加されました。`PaymentClient` から Stripe / PayPal / Amazon Pay のクレデンシャルプロバイダを型付きの入力で作成できるようになり、`PaymentManager` には create / get / initiate / authorize / capture / cancel といった Payment Intent ライフサイクル用のメソッドが揃いました。さらに、ランタイム呼び出し単位で認証済み購入者にツールをバインドするための `PaymentInvocationContext` / `PaymentIntentTools` / `PaymentIntentTokens` と Strands アダプタ、そしてクレデンシャル不要の `AWS_BILLING` コネクタも提供されます。

**リリース:** [v1.29.0](https://github.com/aws/bedrock-agentcore-sdk-python/releases/tag/v1.29.0)

## 新機能

### マーチャントクレデンシャルプロバイダ ([#763](https://github.com/aws/bedrock-agentcore-sdk-python/pull/763))

**この機能でできること:**

- `PaymentClient` で Stripe / PayPal / Amazon Pay 用のクレデンシャルプロバイダを、型付き入力 (`StripeCredentials`, `PayPalCredentials`, `AmazonPayCredentials`) から作成できるようになりました。各シークレットはインラインで渡すか、Secrets Manager の `SecretReference` 経由で渡せます。
- セットアップに失敗した場合、ロールバックの対象は SDK が作成したリソースのみに限定されます。顧客が元から所有するシークレットは触られません。
- Amazon Pay は `NA` と `EU` の 2 つの merchant region をサポートし、チェックアウトでは USD と EUR の双方の通貨に対応します。
- 新しい `PaymentConnectorType` として `STRIPE` / `PAYPAL` / `AMAZON_PAY` が追加され、既存の `COINBASE_CDP` / `STRIPE_PRIVY` と並んで利用できます。

**使用例 — Stripe コネクタの作成:**

```python
from bedrock_agentcore.payments import (
    PaymentClient,
    SecretReference,
    StripeCredentials,
)

client = PaymentClient(region_name="us-east-1")

# restricted_key / restricted_key_config / publishable_key のうちいずれかを指定
# restricted_key は検証用のインライン指定
# restricted_key_config は Secrets Manager 上のシークレット参照 (推奨)
stripe_credentials: StripeCredentials = {
    "restricted_key_config": SecretReference(
        secret_id="arn:aws:secretsmanager:us-east-1:123456789012:secret:stripe-key",
        json_key="restrictedKey",
    ),
    "publishable_key": "pk_live_...",
}

connector = client.create_payment_connector(
    payment_manager_arn="arn:aws:bedrock-agentcore:us-east-1:...:payment-manager/pm-123",
    name="my-stripe-connector",
    payment_credential_provider_config={
        "name": "my-stripe-creds",
        "credential_provider_vendor": "Stripe",
        "credentials": stripe_credentials,
    },
)
```

**使用例 — PayPal コネクタ:**

```python
from bedrock_agentcore.payments import PaymentClient, PayPalCredentials

client = PaymentClient(region_name="us-east-1")

# environment は "SANDBOX" / "LIVE"
# client_secret or client_secret_config (Secrets Manager 参照) のいずれかを指定
paypal_credentials: PayPalCredentials = {
    "client_id": "ASX...PP",
    "client_secret": "EL...",
    "environment": "SANDBOX",
}

connector = client.create_payment_connector(
    payment_manager_arn="arn:aws:bedrock-agentcore:us-east-1:...:payment-manager/pm-123",
    name="my-paypal-connector",
    payment_credential_provider_config={
        "name": "my-paypal-creds",
        "credential_provider_vendor": "PayPal",
        "credentials": paypal_credentials,
    },
)
```

**使用例 — Amazon Pay コネクタ:**

```python
from bedrock_agentcore.payments import PaymentClient, AmazonPayCredentials

client = PaymentClient(region_name="us-east-1")

# amazon_pay_region は "NA" (北米) または "EU" (欧州)
# NA は USD、EU は EUR 中心での利用を想定
amazon_pay_credentials: AmazonPayCredentials = {
    "merchant_id": "A1BCDEFGHIJKLM",
    "store_id": "amzn1.application.xxxxxx",
    "authorization_token": "eyJ...",
    "environment": "SANDBOX",
    "amazon_pay_region": "NA",
}

connector = client.create_payment_connector(
    payment_manager_arn="arn:aws:bedrock-agentcore:us-east-1:...:payment-manager/pm-123",
    name="my-amazon-pay-connector",
    payment_credential_provider_config={
        "name": "my-amazon-pay-creds",
        "credential_provider_vendor": "AmazonPay",
        "credentials": amazon_pay_credentials,
    },
)
```

**ポイント:**

- **シークレット参照の推奨:** 本番運用では、`restricted_key` のようにインラインでクレデンシャルを渡すのではなく、`SecretReference(secret_id=..., json_key=...)` を用いて Secrets Manager 上のシークレットを参照する形が推奨されます (顧客所有のシークレットの扱いが分離される)。
- **エラーとログのリダクション:** エラーメッセージとログからは、サービスメッセージとシークレット値がリダクションされます。コールバックやクレデンシャルの値がログに意図せず流れることはありません。
- **Amazon Pay の通貨制約:** Amazon Pay のチェックアウトは USD / EUR をサポートし、NA / EU の merchant region で利用できます。
- **既存のタイプとの互換性:** 既存の `CoinbaseCDP` / `StripePrivy` はそのまま利用でき、新しい `Stripe` / `PayPal` / `AmazonPay` と並列に扱われます。

---

### Payment Intent ライフサイクル ([#763](https://github.com/aws/bedrock-agentcore-sdk-python/pull/763))

**この機能でできること:**

- `PaymentManager` に以下の 7 つの Payment Intent 操作が追加されました。
  - `create_payment_intent` — チェックアウトを作成し、`PaymentIntent` (内側のオブジェクト) を返す。
  - `get_payment_intent` — approval 状態や個別の capture を含む intent を取得。
  - `create_buyer_approval_url` — 購入者の承認用 URL を生成 (UI への配信のみに使用)。
  - `initiate_payment_intent` — 承認済みのチェックアウトを deterministic なバックエンドから開始。
  - `authorize_payment_intent` — authorize を実行。INSTANT capture は intent が `INITIATED` のまま pending のこともある。
  - `capture_payment_intent` — 呼び出し側が保持する idempotency token を再利用して capture する。
  - `cancel_payment_intent` — intent をキャンセルする (サービス側が terminal state の競合を強制)。
- 結果は型付き (`PaymentIntent`, `Capture`, `PaymentIntentStatus`, `CaptureStatus`, `BuyerApprovalUrlResult`, `AuthorizePaymentIntentResult`, `CapturePaymentIntentResult` など) で返されます。金額は常に decimal 文字列で保持され、二進浮動小数点に変換されません。
- `capture_payment_intent` は呼び出し側 (アプリケーション) が保持する idempotency token を再利用し、タイムアウト後やリトライ時も同じ token を使うことで、同一の capture を識別できるようになっています。JWT リフレッシュが起きても token は維持されます。

**使用例 — チェックアウトの作成から承認用 URL の生成まで:**

```python
from bedrock_agentcore.payments import PaymentManager

# IAM 認証を利用する場合は user_id を明示的に渡す
# Bearer / CUSTOM_JWT 認証では JWT の sub クレームから user_id が導出される
manager = PaymentManager(
    payment_manager_arn="arn:aws:bedrock-agentcore:us-east-1:...:payment-manager/pm-123",
    region_name="us-east-1",
)

# capture_strategy は "INSTANT" / "FUTURE" / "SETUP"
# checkout_details の金額はすべて decimal 文字列
intent = manager.create_payment_intent(
    payment_connector_id="connector-456",
    capture_strategy="FUTURE",
    checkout_details={
        "totalAmount": {"value": "10.00", "currency": "USD"},
        "merchant": {"name": "Demo Store", "website": "https://demo.example"},
        "lineItems": [
            {
                "sku": "widget-001",
                "quantity": 2,
                "amount": {"value": "4.00", "currency": "USD"},  # unit price
            }
        ],
        "amountBreakdown": {
            "shipping": {"value": "1.00", "currency": "USD"},
            "tax": {"value": "1.00", "currency": "USD"},
        },
    },
    user_id="buyer-123",
    client_token="create-token-abc",  # アプリ側で永続化、同一 create の再試行で再利用する
)

# 購入者の承認 URL を UI に配信する (ログには出さない)
approval = manager.create_buyer_approval_url(
    payment_intent_id=intent["paymentIntentId"],
    parent_origin="https://application.example",
    user_id="buyer-123",
    client_token="approval-token-abc",
)
# approval["buyerApprovalUrl"] を購入者の UI に表示する
```

**使用例 — initiate → authorize → capture:**

```python
# UI 側で承認が完了した後、deterministic なバックエンドから開始する
intent = manager.get_payment_intent(intent["paymentIntentId"], user_id="buyer-123")
assert intent["buyerApprovalStatus"] == "BUYER_APPROVAL_CONFIRMED"

# プロバイダのチェックアウトセッションを開始する
# partnerIntentData は sensitive な構造データ、UI にだけ渡しログには出さない
initiate = manager.initiate_payment_intent(
    payment_intent_id=intent["paymentIntentId"],
    user_id="buyer-123",
    client_token="initiate-token-abc",
)

# PSP ブラウザ操作後に authorize する
# INSTANT capture のときは AuthorizePaymentIntentResult に capture が含まれる場合もある
authorize_result = manager.authorize_payment_intent(
    payment_intent_id=intent["paymentIntentId"],
    partner_callback_result=None,  # PSP のコールバック結果を渡す場合はここに文字列で
    user_id="buyer-123",
    client_token="authorize-token-abc",
)

# capture_payment_intent の client_token は必須 (呼び出し側が所有する)
# アプリ側で永続化しておき、リトライ時にはまったく同じ token を使い回す
# 違う token を渡すと新しい capture が発行される点に注意
capture_result = manager.capture_payment_intent(
    payment_intent_id=intent["paymentIntentId"],
    client_token="persisted-capture-token-xyz",  # アプリ側でストアから読み直すこと
    user_id="buyer-123",
    # capture_amount を省略すると残額全体を capture 対象とする
)

if (
    capture_result["capture"]["status"] == "CAPTURED"
    and capture_result["paymentIntent"]["status"] == "CAPTURED"
):
    # confirmed full capture のときのみ fulfillment を進める
    ...
```

**ポイント:**

- **capture の client_token は必須かつ再利用する:** `capture_payment_intent` は `client_token` を必須引数にしており、呼び出し側は空でない文字列を永続化してリトライ時に再利用する必要があります。別の token を渡すと新しい capture が要求される挙動です。
- **capture pending は「決済成立」ではない:** `CAPTURE_PENDING` は settlement を意味しません。fulfillment を進める判定には `capture.status == "CAPTURED"` と `paymentIntent.status == "CAPTURED"` の両方の確認が必要です。
- **INSTANT と INITIATED の併存:** `captureStrategy="INSTANT"` の場合、capture が pending のまま intent が `INITIATED` の状態であり得ます。両方の状態を別々に扱う前提で実装すること。
- **承認 URL と partnerIntentData は機密データ:** `create_buyer_approval_url` の結果 (`buyerApprovalUrl`) や `initiate_payment_intent` の `partnerIntentData` は認証済み購入者の UI にのみ配信する想定で、ログやモデルメッセージには出さないよう注意。
- **決済金額は decimal 文字列:** 金額は `{"value": "10.00", "currency": "USD"}` の形式で保持され、SDK 内部で float に変換されません。

---

### 呼び出し単位でバインドされる Intent ツール ([#763](https://github.com/aws/bedrock-agentcore-sdk-python/pull/763))

**この機能でできること:**

- Runtime 呼び出し単位で、認証済み購入者と信頼されたペイロードに Payment Intent のアクションをバインドするためのクラス群が追加されました。
  - `PaymentInvocationContext` — AgentCore CLI が送るペイロードの keys (`user_id` / `payment_intent_id` / `payment_instrument_id` / `payment_session_id`) を受け取り、アプリ側で独立に認証した `authenticated_user_id` と突き合わせます。両者が食い違えば例外を上げます。
  - `PaymentIntentTokens` — アプリが永続化した `create` / `approval` / `cancel` の 3 つの idempotency token を保持する frozen dataclass。
  - `PaymentIntentTools` — 信頼された入力をスナップショット化し、`create` / `create_buyer_approval_url` / `cancel` などのアクションを user_id 固定で実行するヘルパー。`initiate` / `authorize` / `capture` はエージェント側では呼ばせない設計です。
- Strands 用アダプタ (`bedrock_agentcore.payments.integrations.strands.create_payment_intent_tools`) も同時に追加され、`PaymentIntentTools` インスタンスからそのまま Strands ツールを作れます。

**使用例 — Runtime invocation での組み立て:**

```python
from typing import Any, Callable, Dict
from bedrock_agentcore.payments import (
    PaymentIntentTokens,
    PaymentIntentTools,
    PaymentInvocationContext,
    PaymentManager,
)
from bedrock_agentcore.payments.integrations.strands import create_payment_intent_tools


def build_intent_tools(
    payload: Dict[str, Any],
    *,
    authenticated_user_id: str,  # アプリ側の認証層で独立に解決すること
    load_authorized_payment: Callable[[str], Dict[str, Any]],  # 所有権と信頼済み詳細の返却
    manager_factory: Callable[[], PaymentManager],
    deliver_approval: Callable[[Dict[str, Any]], None],  # 同じ購入者の UI へのルーティング
) -> PaymentIntentTools:
    # payload の user_id は authenticated_user_id と一致するかが検証される
    # 他の無関係なフィールドは無視される
    context = PaymentInvocationContext.from_payload(
        payload, authenticated_user_id=authenticated_user_id
    )
    payment = load_authorized_payment(context.user_id)
    return PaymentIntentTools(
        manager_factory(),
        context,
        payment_connector_id=payment["connector_id"],
        capture_strategy=payment["capture_strategy"],
        checkout_details=payment["checkout_details"],
        parent_origin=payment["parent_origin"],
        # create/approval/cancel の 3 トークンを事前に永続化しておく
        tokens=PaymentIntentTokens(**payment["tokens"]),
        deliver_approval=deliver_approval,  # 同期コールバックのみ、async は不可
    )


# Strands エージェントに登録する
intent_tools = build_intent_tools(...)
tools = create_payment_intent_tools(intent_tools)
# agent = Agent(model=..., tools=tools)
```

**ポイント:**

- **認証済み購入者は payload や Runtime ヘッダから取らない:** `authenticated_user_id` はアプリケーション側の認証/認可層で独立に解決した値を渡す必要があります。payload の `user_id` や Runtime の user ヘッダをそのまま使うと、未認証の購入者に成りすまされる可能性があります。SDK は payload と `authenticated_user_id` の一致を検証して不一致なら拒否します。
- **Intent コンテキストは混在不可:** `payment_intent_id` を持つ context は `payment_instrument_id` / `payment_session_id` と併用できません (レガシー 402 用コンテキストと混ざらないように設計されている)。
- **approval レスポンスはモデルに流さない:** 承認 URL (`buyerApprovalUrl` を含む) は `deliver_approval` コールバックにのみ渡されます。ログ、ツール出力、モデルメッセージには載せず、同じ認証済み購入者の UI へルーティングしてください。
- **async コールバックは拒否:** `deliver_approval` は同期関数のみ許容されます。async 関数を渡すと `PaymentIntentTools` の初期化時に `ValueError` になります。
- **エージェントでは呼ばせないアクション:** `initiate` / `authorize` / `capture` はエージェント用のツールには含まれず、UI による承認後にアプリのバックエンドから呼ぶ想定です。

---

### AWS Billing コネクタ ([#763](https://github.com/aws/bedrock-agentcore-sdk-python/pull/763))

**この機能でできること:**

- 新しい `PaymentConnectorType.AWS_BILLING` が追加されました。このタイプはクレデンシャルを一切必要とせず、`aws_billing=True` フラグだけで作成できます。
- AWS Billing コネクタは、AWS アカウントに直接紐付く請求メカニズムを通じて、エージェントによる課金を処理できるようにする仕組みです。

**使用例:**

```python
from bedrock_agentcore.payments import PaymentClient, PaymentConnectorType

client = PaymentClient(region_name="us-east-1")

# aws_billing=True を指定したときは name と description 以外は受け付けない
# クレデンシャル不要、payment_credential_provider_config も不要
connector = client.create_payment_connector(
    payment_manager_arn="arn:aws:bedrock-agentcore:us-east-1:...:payment-manager/pm-123",
    name="my-aws-billing-connector",
    description="Charge to the AWS account",
    aws_billing=True,
)
```

**ポイント:**

- **クレデンシャルは渡さない:** `aws_billing=True` のときは `payment_credential_provider_config` を渡せません。`name` と `description` のみが追加で受け付けられます。
- **既存のクレデンシャルベースコネクタと並列利用可能:** 他の `CoinbaseCDP` / `StripePrivy` / `Stripe` / `PayPal` / `AmazonPay` コネクタと同じ Payment Manager 配下に共存させられます。

## 依存関係のアップデート

このリリースでは、新しい Payment Intent API と merchant credential vendor の値を含んだ botocore モデルに対応するために以下の依存関係が引き上げられました。

- `boto3>=1.44.5` → `boto3>=1.44.15`
- `botocore>=1.44.5` → `botocore>=1.44.15`

botocore 1.44.15 は、`bedrock-agentcore` モデルに 7 つの Payment Intent 操作を、`bedrock-agentcore-control` モデルに `Stripe` / `PayPal` / `AmazonPay` の `PaymentCredentialProviderVendorType` と `AwsBilling` connector type を含めた最初のリリースです。

## まとめ

このリリースは、AgentCore Payments における marchant checkout サポートを一気に広げる大型アップデートです。Stripe / PayPal / Amazon Pay といった major な PSP に対応したクレデンシャルプロバイダ、create から capture までの Payment Intent ライフスライクル、認証済み購入者にツールをバインドするための `PaymentInvocationContext` / `PaymentIntentTools` / Strands アダプタ、そしてクレデンシャル不要の AWS Billing コネクタが揃い、エージェントによる実取引のチェックアウトを、アプリケーション認証と UI 承認を適切に分離した安全な形で実装できるようになりました。 AgentCore を使って agentic commerce を進めるユースケースでは、今回追加された型付きの API を積極的に活用すると良いでしょう。
