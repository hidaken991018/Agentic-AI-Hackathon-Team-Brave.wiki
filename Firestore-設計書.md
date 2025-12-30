# Life Compass - Firestore 設計書

## 概要

本ドキュメントは Life Compass アプリケーションの Firestore コレクション設計を定義する。

---

## コレクション一覧

| コレクション | パス | 用途 |
|--------------|------|------|
| user_profiles | `user_profiles/{userId}` | ユーザー特性（価値観・リスク許容度等） |
| hearing_json | `hearing_json/{userId}/versions/{versionId}` | ヒアリングJSON |
| life_compass | `life_compass/{userId}/versions/{versionId}` | Life Compass コンテンツ |
| learning_status | `learning_status/{userId}` | 学習状況管理（ルートドキュメント） |
| knowledge_areas | `learning_status/{userId}/knowledge_areas/{areaId}` | 知識領域別習熟度 |
| learning_cycles | `learning_status/{userId}/learning_cycles/{cycleId}` | 学習サイクル |
| quiz_history | `learning_status/{userId}/learning_cycles/{cycleId}/quiz_history/{date}` | 日別クイズ履歴 |
| quiz_master | `quiz_master/{quizId}` | クイズマスタ |

---

## コレクション構造図

```mermaid
flowchart TB
    subgraph Firestore
        UP["user_profiles/{userId}"]
        HJ["hearing_json/{userId}/versions/{versionId}"]
        LC["life_compass/{userId}/versions/{versionId}"]
        
        subgraph LearningStatus["learning_status/{userId}"]
            LS["(root document)"]
            KA["knowledge_areas/{areaId}"]
            LCY["learning_cycles/{cycleId}"]
            QH["quiz_history/{date}"]
        end
        
        QM["quiz_master/{quizId}"]
    end
    
    subgraph CloudSQL["Cloud SQL (参照元)"]
        users["users.id"]
        lcm["life_compass_meta.id"]
    end
    
    users -->|userId| UP
    users -->|userId| HJ
    users -->|userId| LC
    users -->|userId| LS
    lcm -->|versionId| HJ
    lcm -->|versionId| LC
    
    LS --> KA
    LS --> LCY
    LCY --> QH
    QH -.->|参照| QM
    KA -.->|area_id| QM
```

---

## コレクション詳細

### 1. user_profiles

ユーザーの変動しにくい価値観・考え方を保持。ヒアリング時に AI が解釈・抽出し、次回ヒアリング時に再利用する。

**パス:** `user_profiles/{userId}`

```typescript
interface UserProfile {
  user_id: string;
  
  // リスク許容度（投資・キャリア等の意思決定傾向）
  risk_tolerance: {
    level: "conservative" | "moderate" | "aggressive";
    description: string;  // AIによる解釈コメント
  };
  
  // 計画志向（長期計画 vs 柔軟対応）
  planning_orientation: {
    level: "structured" | "balanced" | "flexible";
    description: string;
  };
  
  // 優先軸（何を重視するか）
  priorities: {
    items: string[];  // 例: ["家族との時間", "キャリア成長", "経済的安定"]
    description: string;
  };
  
  source_life_compass_id: string;  // 最後に更新した Life Compass
  created_at: Timestamp;
  updated_at: Timestamp;
}
```

**備考:** プロファイル項目（risk_tolerance / planning_orientation / priorities）は仮置き。PdM確認後に確定。

---

### 2. hearing_json

ヒアリングで収集した定量データ・目標・タイムライン等を保持。Backend のライフプラン表計算ロジックの材料となる。

**パス:** `hearing_json/{userId}/versions/{versionId}`

```typescript
interface HearingJson {
  hearing_id: string;  // = life_compass_meta.id
  user_id: string;
  
  // 基本情報
  basic_info: {
    birth_date: string;  // YYYY-MM-DD
    gender?: "male" | "female" | "other";
    occupation?: string;
    industry?: string;
  };
  
  // 家族構成
  family: {
    marital_status: "single" | "married" | "divorced" | "widowed";
    spouse?: {
      birth_date?: string;
      occupation?: string;
      annual_income?: number;  // 円
    };
    children: {
      birth_date: string;
      education_plan?: "public" | "private" | "undecided";
    }[];
  };
  
  // 収入
  income: {
    annual_salary: number;  // 円
    bonus?: number;
    other_income?: number;
    expected_retirement_age?: number;
  };
  
  // 支出
  expenses: {
    monthly_living: number;  // 円
    monthly_rent?: number;
    monthly_loan?: number;
    other_monthly?: number;
  };
  
  // 資産
  assets: {
    savings: number;  // 円
    investments?: number;
    real_estate?: number;
    other_assets?: number;
  };
  
  // 負債
  liabilities: {
    mortgage?: number;  // 円
    car_loan?: number;
    other_loans?: number;
  };
  
  // 目標・ライフイベント
  goals: {
    category: string;
    target_year?: number;
    target_amount?: number;  // 円
    priority: "high" | "medium" | "low";
    description?: string;
  }[];
  
  // 自由記述から抽出した情報
  free_text_insights?: {
    summary: string;
    extracted_entities: string[];
  };
  
  created_at: Timestamp;
  updated_at: Timestamp;
}
```

**備考:** スキーマ詳細度は仮置き。数値単位はすべて円。

---

### 3. life_compass

Life Compass のコンテンツ本体。Backend が計算したライフプラン表（数値）に、AI が生成したライフイベント・コメント・チェックリストを付加したもの。

**パス:** `life_compass/{userId}/versions/{versionId}`

```typescript
interface LifeCompass {
  life_compass_id: string;  // = life_compass_meta.id
  user_id: string;
  hearing_json_id: string;
  
  // Backend計算結果: 年別キャッシュフロー
  yearly_cashflow: {
    year: number;
    age: number;
    income: number;        // 円
    expense: number;       // 円
    balance: number;       // 円（収支）
    total_assets: number;  // 円（累計資産）
  }[];
  
  // AI生成: ライフイベント
  life_events: {
    year: number;
    age: number;
    events: {
      category: string;
      title: string;
      financial_impact?: number;  // 円
      description?: string;
    }[];
  }[];
  
  // AI生成: コメント
  comments: {
    overall_summary: string;
    risk_points: {
      year?: number;
      title: string;
      description: string;
      severity: "high" | "medium" | "low";
    }[];
    positive_points: {
      title: string;
      description: string;
    }[];
    age_group_comments: {
      age_range: string;  // 例: "30-40"
      comment: string;
    }[];
  };
  
  // AI生成: チェックリスト
  checklist: {
    priority: "high" | "medium" | "low";
    action: string;
    expected_effect: string;
    recommended_timing?: string;
  }[];
  
  created_at: Timestamp;
  updated_at: Timestamp;
}
```

**備考:** yearly_cashflow の期間は仮置き。シナリオは標準のみ（1パターン）。

---

### 4. learning_status

学習状況管理のルートドキュメント。現在アクティブな学習サイクルを保持。

**パス:** `learning_status/{userId}`

```typescript
interface LearningStatus {
  active_cycle_id: string | null;
  updated_at: Timestamp;
}
```

---

### 5. knowledge_areas

知識領域別の習熟度を管理。

**パス:** `learning_status/{userId}/knowledge_areas/{areaId}`

```typescript
interface KnowledgeArea {
  area_id: string;
  name: string;
  description: string;
  
  proficiency: {
    correct_count: number;
    total_count: number;
    last_attempted_at: Timestamp | null;
  };
  
  created_at: Timestamp;
  updated_at: Timestamp;
}
```

---

### 6. learning_cycles

学習サイクル（7日間）の管理。

**パス:** `learning_status/{userId}/learning_cycles/{cycleId}`

```typescript
interface LearningCycle {
  cycle_id: string;
  life_compass_id: string;
  target_area_ids: string[];
  start_date: Timestamp;
  status: "active" | "completed";
  
  next_quiz_strategy: {
    focus_area_ids: string[];
    generated_at: Timestamp;
  };
  
  created_at: Timestamp;
  updated_at: Timestamp;
}
```

---

### 7. quiz_history

日別のクイズ回答履歴。

**パス:** `learning_status/{userId}/learning_cycles/{cycleId}/quiz_history/{date}`

```typescript
interface DailyQuizHistory {
  date: string;  // YYYY-MM-DD
  day_number: number;  // 1〜7
  
  quizzes: {
    quiz_id: string;
    is_correct: boolean | null;
    answered_at: Timestamp | null;
  }[];
}
```

---

### 8. quiz_master

クイズのマスタデータ。

**パス:** `quiz_master/{quizId}`

```typescript
interface QuizMaster {
  quiz_id: string;
  area_id: string;
  question: string;
  question_type: "choice" | "free_text";
  choices?: string[];
  correct_answer_index?: number;
  expected_answer?: string;
  explanation: string;
  created_at: Timestamp;
}
```

**自由記述クイズの採点フロー:**

```
ユーザー回答 → AI が expected_answer を参考に採点 → is_correct を更新
```

---

## CRUD マトリクス

| コレクション | アクター | Create | Read | Update | Delete |
|--------------|----------|--------|------|--------|--------|
| user_profiles | ユーザー | - | ○ 確認 | - | ○ 退会時 |
|  | AI | ○ 初回解釈 | ○ 参照 | ○ 解釈更新 | - |
| hearing_json | ユーザー | - | ○ 確認 | - | ○ 退会時 |
|  | AI | ○ 生成 | ○ 参照 | - | - |
| life_compass | ユーザー | - | ○ 閲覧 | - | ○ 退会時 |
|  | AI | ○ 生成 | ○ 参照 | - | - |
| learning_status | ユーザー | - | ○ 進捗確認 | - | ○ 退会時 |
|  | AI | ○ 初期化 | ○ 参照 | ○ 更新 | - |
| knowledge_areas | ユーザー | - | ○ 確認 | - | ○ 退会時 |
|  | AI | ○ 初期化 | ○ 弱点分析 | ○ 理解度更新 | - |
| learning_cycles | ユーザー | - | ○ 確認 | - | ○ 退会時 |
|  | AI | ○ 生成 | ○ 参照 | ○ ステータス更新 | - |
| quiz_history | ユーザー | - | ○ 履歴確認 | ○ 回答送信 | ○ 退会時 |
|  | AI | ○ 初期化 | ○ 参照 | ○ 採点結果更新 | - |
| quiz_master | ユーザー | - | ○ 出題時 | - | - |
|  | AI | ○ 問題生成 | ○ 出題選定 | - | - |

---

## 不採用としたコレクション

| コレクション | 不採用理由 |
|--------------|------------|
| email_delivery | learning_cycles + quiz_history で代替可能。配信ステータスは Cloud Logging で対応 |

---

