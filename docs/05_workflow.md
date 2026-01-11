# ワークフロー図

## 1. 全体フロー（ビジネスモデル全体像）

```mermaid
flowchart TB
    subgraph Input["インプット（週1回）"]
        A[日常の違和感・気づき]
        B[感情・思考のメモ]
    end

    subgraph Generation["AI生成フェーズ"]
        C[テーマ候補30個生成]
        D[本文1,200字生成]
        E[付加要素生成]
        F[SNS投稿20本生成]
    end

    subgraph Human["人間編集フェーズ"]
        G[テーマ選択]
        H[体温追加・編集]
    end

    subgraph Output["アウトプット"]
        I[週1マガジン配信]
        J[SNS発信]
    end

    subgraph Revenue["収益化"]
        K[月額購読]
        L[まとめPDF販売]
        M[テーマ別バンドル]
        N[教材販売]
    end

    A --> C
    B --> C
    C --> G
    G --> D
    D --> E
    E --> H
    H --> I
    H --> F
    F --> J
    I --> K
    I -->|5-10本蓄積| L
    L --> M
    M --> N

    style Input fill:#e1f5fe
    style Generation fill:#fff3e0
    style Human fill:#e8f5e9
    style Output fill:#fce4ec
    style Revenue fill:#f3e5f5
```

---

## 2. 週次コンテンツ制作フロー

```mermaid
flowchart LR
    subgraph Monday["月曜日 (20分)"]
        A1[ジャンル選択] --> A2[テーマ30個生成]
        A2 --> A3[テーマ1つ選択]
        A3 --> A4[本文生成]
    end

    subgraph Tuesday["火曜日 (20分)"]
        B1[AI出力確認] --> B2[自分の体験追加]
        B2 --> B3[文体調整]
        B3 --> B4[付加要素追加]
    end

    subgraph Wednesday["水曜日 (15分)"]
        C1[最終チェック] --> C2[プラットフォーム投稿]
        C2 --> C3[SNS投稿生成]
        C3 --> C4[投稿スケジュール設定]
    end

    subgraph ThursdayToSunday["木〜日 (5分/日)"]
        D1[SNS投稿実行]
        D2[エンゲージメント確認]
        D3[コメント対応]
    end

    Monday --> Tuesday --> Wednesday --> ThursdayToSunday
```

---

## 3. コンテンツ生成詳細フロー

```mermaid
flowchart TD
    Start([開始]) --> P1

    subgraph Phase1["Phase 1: テーマ決定"]
        P1[プロンプト実行:<br/>テーマ30個生成]
        P1 --> P2{共感できる<br/>テーマあり?}
        P2 -->|No| P1a[条件を変えて再生成]
        P1a --> P1
        P2 -->|Yes| P3[テーマ選択]
    end

    subgraph Phase2["Phase 2: 本文生成"]
        P3 --> P4[プロンプト実行:<br/>本文1,200字生成]
        P4 --> P5{品質OK?}
        P5 -->|No| P5a[フィードバックして再生成]
        P5a --> P4
        P5 -->|Yes| P6[本文確定]
    end

    subgraph Phase3["Phase 3: 付加要素"]
        P6 --> P7[1行まとめ生成]
        P7 --> P8[振り返り質問生成]
        P8 --> P9[次の行動生成]
    end

    subgraph Phase4["Phase 4: 人間編集"]
        P9 --> P10[自分の言葉・体験追加]
        P10 --> P11[トーン・文体調整]
        P11 --> P12[誤字脱字チェック]
    end

    P12 --> End([完成])
```

---

## 4. SNSマーケティングフロー

```mermaid
flowchart TD
    Article[記事公開完了] --> Gen

    subgraph Gen["SNS投稿生成"]
        G1[共感型 7本]
        G2[引っかかり型 7本]
        G3[保存推奨型 6本]
    end

    Gen --> Schedule

    subgraph Schedule["スケジューリング"]
        S1[投稿順序決定]
        S2[時間帯設定]
        S3[予約投稿設定]
    end

    Schedule --> Execute

    subgraph Execute["実行・分析"]
        E1[投稿実行]
        E2[反応確認]
        E3{エンゲージメント<br/>良好?}
        E3 -->|Yes| E4[類似投稿を増やす]
        E3 -->|No| E5[投稿タイプ変更]
    end

    Execute --> Convert

    subgraph Convert["コンバージョン"]
        C1[固定ポストで誘導]
        C2[プロフィールリンク]
        C3[マガジン登録]
    end
```

---

## 5. 商品化・収益化フロー

```mermaid
flowchart TD
    subgraph Accumulate["コンテンツ蓄積"]
        A1[週1記事配信] --> A2{5-10本<br/>蓄積?}
        A2 -->|No| A1
        A2 -->|Yes| A3[商品化検討]
    end

    subgraph Productize["商品化"]
        A3 --> P1[テーマ別分類]
        P1 --> P2[まとめPDF作成]
        P2 --> P3[販売ページ生成]
        P3 --> P4[価格設定]
    end

    subgraph Sell["販売"]
        P4 --> S1[プラットフォーム登録]
        S1 --> S2[告知・プロモーション]
        S2 --> S3[販売開始]
    end

    subgraph Expand["拡大"]
        S3 --> E1{売上<br/>良好?}
        E1 -->|Yes| E2[類似商品追加]
        E1 -->|No| E3[価格・訴求調整]
        E2 --> E4[バンドル商品化]
        E4 --> E5[教材化]
    end

    Accumulate --> Productize --> Sell --> Expand
```

---

## 6. 読者ジャーニーマップ

```mermaid
flowchart LR
    subgraph Awareness["認知"]
        AW1[SNS投稿を見る]
        AW2[共感・保存]
    end

    subgraph Interest["興味"]
        IN1[プロフィール確認]
        IN2[過去投稿を見る]
        IN3[無料記事を読む]
    end

    subgraph Decision["検討"]
        DE1[マガジン概要確認]
        DE2[価格確認]
        DE3[他の読者の声確認]
    end

    subgraph Action["購読"]
        AC1[月額マガジン登録]
        AC2[初回記事受信]
    end

    subgraph Loyalty["継続"]
        LO1[毎週記事を読む]
        LO2[心の整理を実感]
        LO3[SNSでシェア]
        LO4[PDF商品購入]
    end

    Awareness --> Interest --> Decision --> Action --> Loyalty
    LO3 -.-> AW1
```

---

## 7. 収益構造図

```mermaid
flowchart TB
    subgraph Monthly["月次収益"]
        M1[月額マガジン<br/>500-1,000円 × 購読者数]
    end

    subgraph OneTime["単発収益"]
        O1[まとめPDF<br/>1,000-3,000円]
        O2[テーマ別バンドル<br/>2,000-5,000円]
        O3[教材販売<br/>5,000-10,000円]
    end

    subgraph Growth["成長モデル"]
        G1[記事蓄積] --> G2[商品点数増加]
        G2 --> G3[収益源の多様化]
        G3 --> G4[自動的な収益成長]
    end

    Monthly --> Total[月間総収益]
    OneTime --> Total

    style Monthly fill:#c8e6c9
    style OneTime fill:#bbdefb
    style Growth fill:#fff9c4
```

---

## 8. 作業チェックリスト

### 週次チェックリスト

```
□ テーマ選定完了
□ 本文生成・編集完了
□ 付加要素追加完了
□ 記事公開完了
□ SNS投稿スケジュール設定完了
□ 前週の反応確認完了
```

### 月次チェックリスト

```
□ 月間記事数: 4本以上
□ 購読者数確認
□ 解約率確認
□ SNSフォロワー推移確認
□ 商品化検討（5本以上蓄積時）
□ 翌月テーマ計画
```

### 商品化チェックリスト

```
□ 対象記事選定（5-10本）
□ テーマの一貫性確認
□ PDF構成決定
□ 販売ページ作成
□ 価格設定
□ プラットフォーム登録
□ 告知準備
```
