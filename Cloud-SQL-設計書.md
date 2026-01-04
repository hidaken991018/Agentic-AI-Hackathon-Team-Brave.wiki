# Life Compass - Cloud SQL テーブル設計書

## 概要

本ドキュメントは Life Compass アプリケーションの Cloud SQL (PostgreSQL) テーブル設計を定義する。

### データベース構成

| 層 | サービス | 役割 |
|----|----------|------|
| リレーショナルDB | Cloud SQL (PostgreSQL) | ユーザー管理、Life Compass メタデータ |
| ドキュメントDB | Firestore | コンテンツ、学習データ、配信管理 |
| セッション管理 | Vertex AI Agent Engine | 会話管理（TTL: 10日間） |

---

## テーブル一覧

| テーブル名 | 説明 | レコード粒度 |
|------------|------|--------------|
| users | ユーザー管理 | 1ユーザー = 1レコード |
| life_compass_meta | Life Compass メタデータ | 1 Life Compass = 1レコード |

---

## ER図

```mermaid
erDiagram
    users ||--o{ life_compass_meta : "1:N"
    
    users {
        uuid id PK "gen_random_uuid()"
        varchar(128) firebase_uid UK "NOT NULL"
        varchar(255) email UK "NOT NULL"
        varchar(100) display_name "NULL"
        timestamptz registered_at "NULL"
        timestamptz created_at "NOT NULL DEFAULT NOW()"
        timestamptz updated_at "NOT NULL DEFAULT NOW()"
    }
    
    life_compass_meta {
        uuid id PK "gen_random_uuid()"
        uuid user_id FK "NOT NULL ON DELETE CASCADE"
        varchar(100) title "NOT NULL"
        timestamptz created_at "NOT NULL DEFAULT NOW()"
        timestamptz updated_at "NOT NULL DEFAULT NOW()"
    }
```

---

## テーブル詳細

### users

ユーザー管理テーブル。Firebase Auth と連携し、業務データとしてのユーザー情報を管理する。

| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | UUID | PK, DEFAULT gen_random_uuid() | 内部識別子 |
| firebase_uid | VARCHAR(128) | UNIQUE, NOT NULL | Firebase Auth の UID |
| email | VARCHAR(255) | UNIQUE, NOT NULL | メールアドレス（ログイン・メール配信用） |
| display_name | VARCHAR(100) | NULL | 表示名（任意） |
| registered_at| TIMESTAMPTZ | NULL | ユーザ正規登録日時 |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | 登録日時 |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | 更新日時（トリガーで自動更新） |

**インデックス:**
- PRIMARY KEY (id)
- UNIQUE (firebase_uid)
- UNIQUE (email)

---

### life_compass_meta

Life Compass のメタデータ管理テーブル。コンテンツ本体は Firestore に保存し、このテーブルは一覧・検索用のメタ情報を保持する。

| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | UUID | PK, DEFAULT gen_random_uuid() | 内部識別子（Firestore の versionId としても使用） |
| user_id | UUID | FK, NOT NULL, ON DELETE CASCADE | users.id への外部キー |
| title | VARCHAR(100) | NOT NULL | タイトル（AIが提案、ユーザー編集可能） |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | 作成日時 |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | 更新日時（トリガーで自動更新） |

**インデックス:**
- PRIMARY KEY (id)
- INDEX (user_id)

---

## 共通仕様

### updated_at 自動更新トリガー

```sql
-- 汎用的な updated_at 更新関数
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- users テーブルに適用
CREATE TRIGGER trigger_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();

-- life_compass_meta テーブルに適用
CREATE TRIGGER trigger_life_compass_meta_updated_at
    BEFORE UPDATE ON life_compass_meta
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

### 削除方式

- **方式:** 物理削除
- **CASCADE:** users 削除時に life_compass_meta も自動削除
- **Firestore:** Cloud Functions で非同期削除

---

## Firestore パス生成ルール

Cloud SQL の id を使用して Firestore ドキュメントパスを生成する。

| コレクション | パス | キー元 |
|--------------|------|--------|
| user_profiles | `user_profiles/{users.id}` | users.id |
| hearing_json | `hearing_json/{users.id}/versions/{life_compass_meta.id}` | users.id + life_compass_meta.id |
| life_compass | `life_compass/{users.id}/versions/{life_compass_meta.id}` | users.id + life_compass_meta.id |
| email_delivery | `email_delivery/{users.id}/schedules/{scheduleId}` | users.id + 自動生成ID |
| quiz_master | `quiz_master/{quizId}` | 自動生成ID |
| learning_status | `learning_status/{users.id}` | users.id |

---

## DDL

```sql
-- Extension for UUID
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- updated_at 自動更新関数
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- users テーブル
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firebase_uid VARCHAR(128) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    display_name VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TRIGGER trigger_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();

-- life_compass_meta テーブル
CREATE TABLE life_compass_meta (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_life_compass_meta_user_id ON life_compass_meta(user_id);

CREATE TRIGGER trigger_life_compass_meta_updated_at
    BEFORE UPDATE ON life_compass_meta
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

---

## 退会処理フロー

```mermaid
sequenceDiagram
    participant User
    participant Backend
    participant CloudSQL
    participant CloudFunctions
    participant Firestore
    participant FirebaseAuth
    
    User->>Backend: 退会リクエスト
    Backend->>CloudSQL: DELETE FROM users WHERE id = ?
    Note over CloudSQL: CASCADE で life_compass_meta も削除
    CloudSQL-->>Backend: 削除完了
    Backend->>CloudFunctions: 非同期削除トリガー(user_id)
    CloudFunctions->>Firestore: user_profiles/{userId} 削除
    CloudFunctions->>Firestore: hearing_json/{userId}/* 削除
    CloudFunctions->>Firestore: life_compass/{userId}/* 削除
    CloudFunctions->>Firestore: email_delivery/{userId}/* 削除
    CloudFunctions->>Firestore: learning_status/{userId}/* 削除
    CloudFunctions->>FirebaseAuth: ユーザー削除
    Backend-->>User: 退会完了
```
