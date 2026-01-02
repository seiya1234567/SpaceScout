gantt
    title SpaceScout 開発スケジュール（完成版）
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%d

    section 企画・設計
    企画整理・要件定義        :a1, 2026-01-01, 5d
    機能一覧・非機能要件定義  :a2, after a1, 4d
    DB設計（ER図）           :a3, after a2, 3d
    画面設計（ワイヤー）     :a4, after a2, 3d

    section 基盤構築
    技術選定・構成決定       :b1, after a4, 2d
    Flask初期構築（Factory）:b2, after b1, 3d
    Docker / 環境構築        :b3, after b1, 3d
    認証・ユーザー管理基盤   :b4, after b2, 3d

    section データ取得・整形
    クローリング設計         :c1, after b3, 2d
    物件クローラー実装       :c2, after c1, 5d
    データ正規化処理         :c3, after c2, 3d
    重複物件排除ロジック     :c4, after c3, 3d

    section 検索・分析機能
    検索条件設計             :d1, after c4, 2d
    検索API実装              :d2, after d1, 4d
    条件フィルタ機能         :d3, after d2, 3d
    スコアリング・並び替え   :d4, after d3, 3d

    section UI / UX
    一覧画面実装             :e1, after d2, 4d
    詳細画面実装             :e2, after e1, 3d
    検索UI改善               :e3, after e2, 3d

    section 品質・運用
    ログ設計・実装           :f1, after e3, 2d
    テスト（単体・結合）     :f2, after f1, 4d
    リファクタリング         :f3, after f2, 3d

    section 公開・仕上げ
    README / ドキュメント    :g1, after f3, 2d
    デプロイ                 :g2, after g1, 1d
    ポートフォリオ整理       :g3, after g2, 2d
