
<hr>



<h3>確定スキーマ</h3>

```mermaid
erDiagram
    users ||--o{ life_compass_meta : "1:N"
    
    life_compass_meta {
        uuid id PK "gen_random_uuid() - Firestore versionId としても使用"
        uuid user_id FK "NOT NULL - users.id ON DELETE CASCADE"
        varchar(100) title "NOT NULL - AIが提案、ユーザー編集可能"
        timestamptz created_at "NOT NULL DEFAULT NOW()"
        timestamptz updated_at "NOT NULL DEFAULT NOW()"
    }
    
    users {
        uuid id PK
        varchar(128) firebase_uid UK
        varchar(255) email UK
        varchar(100) display_name
        timestamptz created_at
        timestamptz updated_at
    }
```
<h3>退会処理フロー</h3>
<ol>
<li>Cloud SQL 削除（CASCADE で関連テーブルも削除）</li>
<li>Cloud Functions で Firestore 側を非同期削除</li>
</ol>
<h3>将来拡張</h3>
<ul>
<li>監査・分析が必要になった場合 → 退会時に <code>withdrawn_users_log</code> へ記録</li>
</ul>
<hr>
<h2>users テーブル 意思決定サマリー</h2>

項目 | 決定内容 | 理由
-- | -- | --
Cloud SQL に users を持つ | Yes | FK結合・SQL検索・トランザクション保証。Firebase Auth は認証に専念
削除方式 | 物理削除 | MVPではシンプルさ優先。Cloud SQL: ON DELETE CASCADE、
updated_at更新 |PostgreSQL トリガー| 実装漏れがなく確実

<h2>life_compass_meta テーブル 意思決定サマリー</h2>

項目 | 決定内容 | 理由
-- | -- | --
Firestore連携方法 | Cloud SQL の id を直接使用 | シンプル、一元管理。パスは user_id + id から生成可能
version_id | 不採用 | id で代替
firestore_path / hearing_json_path | 不採用 | アプリ側で生成可能
title | 採用（NOT NULL） | AIが提案、ユーザーが編集可能
simulation_year | 不採用 | MVP スコープ外


<hr>

