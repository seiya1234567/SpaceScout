```mermaid
erDiagram
    users ||--o{ property_decision_logs : decides
    properties ||--o{ property_decision_logs : has

    users ||--o{ property_user_current_status : owns
    properties ||--o{ property_user_current_status : has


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
        date updated_at          "情報更新日"
    }

    property_decision_logs {
        int id PK               "ログID"
        int property_id FK      "物件ID"
        int user_id FK          "ユーザーID"
        string status           "確認ステータス"
        datetime decided_at     "判断日時"
        text memo               "判断理由"
        %%UNIQUE user_id, property_id
    }

    property_user_current_status {
        int id PK              ""
        int property_id FK     "物件ID"
        int user_id FK         "ユーザーID"
        string current_status  "確認ステータス"
        datetime updated_at    "更新日時"
    }

```