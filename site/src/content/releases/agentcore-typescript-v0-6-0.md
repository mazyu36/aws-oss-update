---
title: "AgentCore TypeScript SDK v0.6.0 リリース解説"
version: "v0.6.0"
repository: "agentcore-typescript"
repositoryDisplayName: "AgentCore TypeScript SDK"
releaseType: "stable"
date: 2026-12-01
summary: "AgentCore Runtime 上で、実行ロールのクレデンシャルにワークロードアイデンティティを付与して配布する仕組みが追加されました。AWS SDK のデフォルトプロバイダチェーンとサブプロセスの双方で、セッションに結び付いた「デコレート済みクレデンシャル」を自動的に利用できるようになります。あわせて、`warmupHook` の別ポート listener がコンテナから到達できなかった問題も修正されています。"
releaseUrl: "https://github.com/aws/bedrock-agentcore-sdk-typescript/releases/tag/v0.6.0"
---

## 概要

このリリースの目玉は、AgentCore Runtime で受け取ったエージェント宛リクエストに含まれる暗号化されたワークロードアイデンティティコンテキストを、`GetIAMWorkloadIdentityCredentials` オペレーションを通じて「ワークロードアイデンティティで装飾された実行ロールクレデンシャル」に交換し、AWS SDK クライアント / サブプロセスの双方に配布する機構の追加です。開発者は特別なコードを書かずに、エージェントが扱う各セッションごとのアイデンティティを持ったクレデンシャルで AWS API を呼び出せるようになります。あわせて、v0.5.0 で追加された `warmupHook` の別ポート listener がコンテナ環境から到達できなかった問題も修正されています。

**リリース:** [v0.6.0](https://github.com/aws/bedrock-agentcore-sdk-typescript/releases/tag/v0.6.0)

## 新機能

### ワークロードアイデンティティで装飾された実行ロールクレデンシャルの提供 ([#338](https://github.com/aws/bedrock-agentcore-sdk-typescript/pull/338))

**この機能でできること:**

- AgentCore Runtime 上では、エージェント宛のリクエストに暗号化されたワークロードアイデンティティコンテキストが載ってきます。本リリースにより、ランタイムアプリ (`BedrockAgentCoreApp` / `serveA2A`) がこのコンテキストを `GetIAMWorkloadIdentityCredentials` に交換し、エージェントのワークロードアイデンティティで装飾された実行ロールクレデンシャルを取得します。
- 取得したクレデンシャルは 2 系統の経路で AWS SDK クライアントに配布されます:
  - **ループバッククレデンシャルエンドポイント**: `AWS_CONTAINER_CREDENTIALS_FULL_URI` とトークンファイルが自動設定され、AWS SDK のデフォルトプロバイダチェーンを使うクライアント、および起動されるサブプロセスは透過的に装飾済みクレデンシャルを受け取ります。
  - **`fromWorkloadIdentity()`**: 起動時に組み立てるクライアントのために `bedrock-agentcore/identity` から公開される AWS SDK 用のクレデンシャルプロバイダ。`memoized` 属性付きのため、AWS SDK クライアントが上乗せでキャッシュせず、新しいセッションが始まった瞬間に装飾済みクレデンシャルに切り替わります。
- クレデンシャルはセッションの最初のリクエストで発行され、期限前に自動でリフレッシュされ、セッションが変わるたびに再発行されます。異なるセッションからの並行リクエストで「別セッションのクレデンシャル」が共有されることはありません。

**使用例 (デフォルトプロバイダチェーン経由):**

```typescript
import { BedrockAgentCoreApp } from 'bedrock-agentcore/runtime'
import { S3Client, ListBucketsCommand } from '@aws-sdk/client-s3'

// AWS_CONTAINER_CREDENTIALS_FULL_URI 経由で装飾済みクレデンシャルが解決される。
// クライアントのコンストラクタに credentials を渡さなければ、
// AWS SDK のデフォルトプロバイダチェーンがループバックエンドポイントを拾う。
const s3 = new S3Client({})

const app = new BedrockAgentCoreApp({
  invocationHandler: {
    process: async () => {
      // このリクエストのワークロードアイデンティティで装飾された
      // クレデンシャルを使って S3 を呼び出す
      const result = await s3.send(new ListBucketsCommand({}))
      return { buckets: result.Buckets?.map((b) => b.Name) ?? [] }
    },
  },
})

app.run()
```

**使用例 (`fromWorkloadIdentity()` を直接使う):**

```typescript
import { BedrockAgentCoreApp } from 'bedrock-agentcore/runtime'
import { S3Client, ListBucketsCommand } from '@aws-sdk/client-s3'
import { fromWorkloadIdentity } from 'bedrock-agentcore/identity'

// 起動時にクライアントを組み立てても、セッション開始直後に
// 装飾済みクレデンシャルへ切り替わる (provider は memoized で、
// 共有インスタンスがセッション単位でキャッシュする)。
const s3 = new S3Client({ credentials: fromWorkloadIdentity() })

const app = new BedrockAgentCoreApp({
  invocationHandler: {
    process: async () => {
      const result = await s3.send(new ListBucketsCommand({}))
      return { buckets: result.Buckets?.map((b) => b.Name) ?? [] }
    },
  },
})

app.run()
```

**ライフサイクルと失敗時の挙動:**

| 状況 | 挙動 |
| --- | --- |
| まだワークロードアイデンティティコンテキストを受け取っていない | AgentCore Runtime 上ではインスタンスメタデータサービスの実行ロールクレデンシャルを短い有効期限で返す。ランタイム外ではデフォルトプロバイダチェーン (`fromNodeProviderChain`) を使用 |
| コンテキストを受け取った後 | 装飾済みクレデンシャルのみを返す。取得できなければ `WorkloadIdentityCredentialsError` を投げて **fall back しない** (fail closed) |
| コンテキスト受領後に `GetIAMWorkloadIdentityCredentials` がサポート外 (`UnknownOperationException`) | 短期の base クレデンシャルを返しつつ、指数バックオフ (初期 30 秒、最大 5 分) で再試行。初回の fallback と復旧時に warning ログ、その間のリトライは debug ログ |
| 同一セッション内の並行リクエスト | クレデンシャル発行は single-flight で直列化。別セッション宛のリフレッシュは別セッションからは利用されない |
| セッションが切り替わった | 新しいセッション ID で再発行。base クレデンシャルもセッションごとに読み直されるため、環境の変化が反映される |
| A2A サーバ (`serveA2A`) | 同じ仕組みが有効。暗号化されたコンテキストヘッダは A2A の call context state からは除外される |

**ポイント:**

- **デフォルト構成ではクライアント側の変更は不要**: `BedrockAgentCoreApp` / `serveA2A` を使っている限り、ランタイム起動時にループバッククレデンシャルエンドポイントと `AWS_CONTAINER_CREDENTIALS_FULL_URI` / トークンファイルが自動的にセットアップされます。既存の AWS SDK コード (および spawn する CLI などのサブプロセス) は、そのまま装飾済みクレデンシャルを受け取ります。
- **`fromWorkloadIdentity()` を使うべきケース**: 独自サーバを立てていてランタイムアプリのエントリポイントを通らない場合、あるいはセッション開始直後 (次の `getCredentials()` 呼び出し) で確実に装飾済みクレデンシャルに切り替えたい場合に有効です。provider 側で呼び出しごとに解決されるため、AWS SDK の内部キャッシュに古い base クレデンシャルが残り続けません。
- **fail closed の意味**: いちどでもワークロードアイデンティティコンテキストを受け取ったプロセスは、装飾済みクレデンシャルを返せない限りエラーを投げます。装飾なしの実行ロールクレデンシャルで AWS API を呼び続ける (エージェントのアイデンティティを持たないまま操作してしまう) ことを防ぐためです。例外は `unsupportedOperation` のみで、この場合に限り base クレデンシャルにフォールバックします。
- **エラー種別は `WorkloadIdentityCredentialsErrorKind` で分岐可能**: `'invalidContext'` / `'accessDenied'` / `'retryable'` / `'unsupportedOperation'` / `'failed'` のいずれかが `kind` にセットされ、HTTP ステータスと service error type も `WorkloadIdentityCredentialsError` の `statusCode` / `errorType` から参照できます。
- **エクスポート**: `bedrock-agentcore/identity` から `fromWorkloadIdentity` / `WorkloadIdentityCredentialsError` / `WorkloadIdentityCredentialsErrorKind` が公開されます。既存の `withAccessToken` / `withApiKey` / `withWAT` / `withWatPropagation` と同居しています。

---

## バグ修正

### `warmupHook` の別ポート listener をサービングホストにバインド ([#335](https://github.com/aws/bedrock-agentcore-sdk-typescript/pull/335))

v0.5.0 ([#332](https://github.com/aws/bedrock-agentcore-sdk-typescript/pull/332)) で追加された build warmup フックは、`HookConfig.port` を指定した際にサービングポートとは別の listener を立てますが、このポートが **常に `127.0.0.1` にバインドされていた** ため、コンテナ内で動作している場合にコンテナの外側インタフェースに公開されたポート越しに `agentcore dev` が到達できず、ローカル warmup 呼び出しが失敗していました。

本修正により、フック用ポートはサービングポートと同じホスト (コンテナ内では `0.0.0.0`、それ以外では `127.0.0.1`) にバインドされるようになり、メインサーバが到達可能な場所であればフックにも到達できるようになります。別ポートで warmup を受けるセットアップを使っている場合、v0.6.0 にアップグレードするだけで `agentcore dev` でのローカル warmup が動くようになります。コード側の変更は不要です。

## まとめ

v0.6.0 では、AgentCore Runtime 上のエージェントが「ワークロードアイデンティティで装飾された実行ロールクレデンシャル」を自動で取得・配布する仕組みが入り、AWS SDK クライアントやサブプロセスから特別な実装なしに、セッション単位で正しいアイデンティティを持った API 呼び出しができるようになりました。あわせて、`warmupHook` の別ポート listener がコンテナ外から到達可能になるよう修正されています。
