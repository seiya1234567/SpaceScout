```mermaid
erDiagram
    users ||--o{ property_statuses : checks
    properties ||--o{ property_statuses : has

    users {
        int id PK                "ユーザーID"
        string email             "メールアドレス"
        string password_hash     "パスワードハッシュ"
        date created_at          "作成日時"
        date updated_at          "更新日時"
    }

    properties {
        int id PK                "物件ID"
        string name              "物件名"
        string address           "住所"
        string nearest_station   "最寄駅"
        int walking_minutes      "徒歩分数"
        string structure         "建物構造"
        float area               "専有面積（㎡）"
        int rent                 "賃料（円）"
        int management_fee       "管理費"
        int deposit              "敷金"
        int gratuity_fee         "礼金"
        boolean is_fixed_term    "定期借家フラグ"
        string listing_url       "掲載URL"
        string source_site       "取得元サイト"
        date published_at        "情報公開日"
        date updated_up          "情報更新日"
    }

    property_statuses {
        int id PK                "ステータスID"
        int property_id FK       "物件ID"
        int user_id FK           "ユーザーID"
        string status            "確認ステータス"
        datetime checked_at      "確認日時"
        boolean has_inquired     "問い合わせ済み"
        string skip_reason       "スキップ理由"
    }
```