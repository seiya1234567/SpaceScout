```mermaid
gantt
    title SpaceScout 開発スケジュール（ポートフォリオ想定）
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%d

    section 設計
    要件整理・設計確定          :active,    des1, 2026-01-02, 7d
    データモデル設計            :active,    des2, 2026-01-02, 7d

    section 基盤構築
    開発環境構築（Flask/Docker） :        base1, 2026-01-09, 7d
    認証・ユーザー管理           :        base2, 2026-01-12, 5d
    ログ基盤                     :        base3, 2026-01-14, 5d

    section コア機能
    物件取得（1サイト）          :        core1, 2026-01-16, 7d
    自動フィルタ実装             :        core2, 2026-01-20, 5d
    ステータス管理               :        core3, 2026-01-23, 5d

    section 自動化・通知
    差分検知                     :        auto1, 2026-01-27, 5d
    メール通知                   :        auto2, 2026-01-29, 5d
    履歴管理画面                 :        auto3, 2026-01-31, 5d

    section 仕上げ
    UI調整                       :        fin1, 2026-02-05, 5d
    エラーハンドリング           :        fin2, 2026-02-07, 5d
    README・設計書作成           :        fin3, 2026-02-10, 5d
```
