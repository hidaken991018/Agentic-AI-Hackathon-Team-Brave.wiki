# Life Compass - DB設計 意思決定ログ

## 概要

本ドキュメントは Cloud SQL テーブル設計における意思決定を記録する。

---

## 重要な意思決定

### アーキテクチャに関わる意思決定

| # | 意思決定 | 選択肢 | 決定 | 理由 |
|---|----------|--------|------|------|
| A1 | Firebase Auth と Cloud SQL の役割分担 | (a) Firebase Auth のみ (b) Cloud SQL 併用 | **(b)** | FK結合・SQL検索・トランザクション保証。Firebase Auth は認証に専念 |
| A2 | Firestore との連携方法 | (a) firestore_path カラムで管理 (b) Cloud SQL の id を直接使用 | **(b)** | シンプル、一元管理。パスはアプリ側で `{users.id}` + `{life_compass_meta.id}` から生成 |
| A3 | 学習データの管理場所 | (a) Cloud SQL (b) Firestore | **(b)** | 集計サマリーも Firestore から算出|

---

### データモデルに関わる意思決定

| # | 意思決定 | 選択肢 | 決定 | 理由 |
|---|----------|--------|------|------|
| D1 | 退会処理 | (a) 論理削除 (b) 物理削除 | **(b)** | MVPではシンプルさ優先。監査が必要になれば別途ログテーブル追加 |
| D2 | version_id / firestore_path カラム | (a) 採用 (b) 不採用 | **(b)** | Cloud SQL の id で Firestore パスを生成可能。重複管理を排除 |
| D3 | learning_records テーブル | (a) 採用 (b) 不採用 | **(b)** | 集計データは Firestore から算出可能。Cloud SQL に持つ意味がない |

---

## サービス仕様に関わる意思決定

| # | 仕様項目 | 決定内容 | 影響範囲 |
|---|----------|----------|----------|
| S1 | Life Compass のタイトル | AIが提案 → ユーザーが編集可能 | UI/UX、AI プロンプト設計 |
| S2 | Life Compass の履歴管理 | 複数バージョン保持可能（users : life_compass_meta = 1:N） | ストレージコスト、UI設計 |
| S3 | 退会時のデータ削除 | Cloud SQL は CASCADE で即時削除、Firestore は Cloud Functions で非同期削除 | 退会フロー実装、Cloud Functions 開発 |
| S4 | 学習データの集計 | Firestore の quiz_history / learning_cycles から都度算出 | フロントエンド・バックエンドの実装 |
| S5 | ユーザー特性の矛盾検出 | 保持しない。Life Compass コメントで都度対応 | AI プロンプト設計 |
| S6 | シナリオ分岐 | 標準のみ（1パターン） | ライフプラン計算ロジック、UI設計 |
| S7 | チェックリスト完了フラグ | なし（MVP スコープ外） | UI設計 |
| S8 | メール配信管理 | 専用コレクション不要。Cloud Scheduler + Cloud Functions で制御 | インフラ設計、Cloud Functions 開発 |
| S9 | メール配信リトライ | 最大3回、Cloud Run内で即時リトライ | Cloud Run開発 |
| S10 | 数値単位 | すべて円 | フロントエンド表示、計算ロジック |

---

## 将来拡張メモ

| 項目 | 現状 | 将来対応 |
|------|------|----------|
| シミュレーションシナリオ（楽観/悲観） | 標準のみ | life_compass に scenario_type 追加、複数パターン対応 |
| チェックリスト完了機能 | 未対応 | life_compass.checklist に is_completed 追加 |

---

---

## Firestore 意思決定

### コレクション採用/不採用

| コレクション | 決定 | 理由 |
|--------------|------|------|
| user_profiles | ✅ 採用 | ユーザー特性（価値観等）を保持、次回ヒアリング時に再利用 |
| hearing_json | ✅ 採用 | ライフプラン表計算の材料 |
| life_compass | ✅ 採用 | コンテンツ本体（数値+AI生成コメント） |
| email_delivery | ❌ 不採用 | learning_cycles + quiz_history で代替可能 |
| quiz_master | ✅ 採用 | クイズマスタデータ |
| learning_status 関連 | ✅ 採用 | 学習状況管理 |

### user_profiles に関する意思決定

| # | 意思決定 | 選択肢 | 決定 | 理由 |
|---|----------|--------|------|------|
| F1 | プロファイル項目 | 様々な軸 | risk_tolerance / planning_orientation / priorities（仮置き） | PdM確認後に確定 |
| F2 | level 段階 | 3段階 / 5段階 | 3段階 | シンプルさ優先 |
| F3 | detected_conflicts | (a) 採用 (b) 不採用 | **(b)** | 実装コスト高、矛盾は Life Compass コメントで都度対応 |
| F4 | 更新方式 | (a) 上書き (b) 履歴保持 | **(a)** | 履歴不要 |

### hearing_json に関する意思決定

| # | 意思決定 | 選択肢 | 決定 | 理由 |
|---|----------|--------|------|------|
| F5 | スキーマ詳細度 | 詳細 / 簡易 | 仮置き | PdM確認後に確定 |
| F6 | 数値の単位 | 円 / 万円 | 円 | 統一 |

### life_compass に関する意思決定

| # | 意思決定 | 選択肢 | 決定 | 理由 |
|---|----------|--------|------|------|
| F7 | yearly_cashflow 期間 | 固定 / 可変 | 仮置き | 後続で決定 |
| F8 | checklist.is_completed | (a) 採用 (b) 不採用 | **(b)** | MVP スコープ外 |
| F9 | シナリオ分岐 | 楽観/標準/悲観 / 標準のみ | 標準のみ | MVP スコープ、将来拡張で対応 |

### email_delivery に関する意思決定

| # | 意思決定 | 選択肢 | 決定 | 理由 |
|---|----------|--------|------|------|
| F10 | email_delivery コレクション | (a) 採用 (b) 不採用 | **(b)** | 既存データで代替可能 |
| F11 | 配信時刻 | DB保持 / 固定 | 固定 | DBでは持たない |
| F12 | リトライ回数 | 1〜5回 | 3回 | Cloud Functions 内で即時リトライ |
| F13 | 配信履歴 | DB / ログ | Cloud Logging | 別途DBに持つ必要なし |

---

## 議論の経緯

### 論理削除 vs 物理削除

**検討した観点:**

| 観点 | 論理削除 | 物理削除 |
|------|----------|----------|
| 実装 | `status = 'withdrawn'` に更新 | DELETE文で行削除 |
| 関連データ処理 | 非同期で順次削除可能 | ON DELETE CASCADE で自動削除 |
| 復旧可能性 | ○ 容易 | × 不可 |
| ストレージ | データが残り続ける | 解放される |
| クエリ性能 | WHERE句に条件追加が必要 | 不要 |

**結論:** 現在の構成では Cloud SQL 内は CASCADE で完結し、Firestore はどちらの方式でも非同期削除が必要。MVPではシンプルな物理削除を採用。

---

### Cloud SQL に users を持つ意義

Firebase Auth だけでも認証とメールアドレス管理は可能だが、Cloud SQL 併用のメリット：

| 観点 | Firebase Auth のみ | Cloud SQL 併用 |
|------|-------------------|----------------|
| リレーション | × JOIN 不可 | ○ 外部キーで結合可能 |
| トランザクション | × 整合性保証が困難 | ○ PostgreSQL で保証 |
| 検索・集計 | × 手動確認のみ | ○ SQL で柔軟に対応 |
| 拡張性 | × Custom Claims 制限 | ○ カラム追加で対応 |

**結論:** Firebase Auth は「認証」に専念、Cloud SQL は「業務データとしてのユーザー管理」を担う分離設計を採用。

---

### learning_records テーブルの廃止

**当初の設計:**
```sql
CREATE TABLE learning_records (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id),
  total_quizzes_answered INT DEFAULT 0,
  total_correct INT DEFAULT 0,
  cycles_completed INT DEFAULT 0,
  ...
);
```

**廃止理由:**

| カラム | 必要性 | 代替手段 |
|--------|--------|----------|
| total_quizzes_answered | ❌ | Firestore quiz_history から算出 |
| total_correct | ❌ | Firestore quiz_history から算出 |
| cycles_completed | ❌ | Firestore learning_cycles の status: completed をカウント |

Cloud SQL に集計サマリーを持つ意味がなく、Firestore で完結できるため廃止。

---

### email_delivery コレクションの廃止

**当初の設計:**
```typescript
interface EmailSchedule {
  schedule_id: string;
  user_id: string;
  learning_cycle_id: string;
  scheduled_date: string;
  day_number: number;
  quiz_ids: string[];
  status: "pending" | "sent" | "failed";
  sent_at?: Timestamp;
  error_message?: string;
  created_at: Timestamp;
  updated_at: Timestamp;
}
```

**廃止理由:**

| 項目 | email_delivery | 既存データで代替 |
|------|----------------|------------------|
| scheduled_date | ○ | ○ learning_cycle.start_date + day_number で算出 |
| day_number | ○ | ○ quiz_history.day_number |
| quiz_ids | ○ | ○ quiz_history.quizzes[].quiz_id |
| status | ○ | × だが Cloud Logging で代替可能 |

配信ステータスの永続化が不要であれば、既存の learning_cycles + quiz_history で配信対象を特定できる。リトライは Cloud Functions 内で即時実行し、配信履歴は Cloud Logging で確認可能。
