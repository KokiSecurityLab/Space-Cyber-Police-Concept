# Space Cyber Defense SCD-005-3

## Trajectory Prediction Integrity — Protecting Conjunction Data, Shared Tracking Services, and the Decisions Built on Them

### Summary Digest
Collision avoidance is only as good as the data behind it: the U.S. Office of Space Commerce's Traffic Coordination System for Space began accepting satellite operator registrations directly in 2026 and started onboarding international government users in June 2026, making shared tracking data a backbone of global space safety.

This paper applies CISSP Domains 4 and 7 to the integrity of trajectory predictions, describing how conjunction data can be corrupted, spoofed, or misinterpreted, how operators can verify it, and why people must review high-risk predictions before they lead to costly or dangerous maneuvers.

---
### 1. Why Prediction Data Is a Target
From Shared Data to Shared Risk:

* **Many Operators Depend on the Same Sources**: When thousands of satellites rely on shared tracking and conjunction services, an error or manipulation in that data can affect many operators at once.
* **Predictions Drive Physical Actions**: A false warning can trigger an unnecessary maneuver that wastes propellant, while a suppressed warning can leave a satellite in the path of debris.
* **Ephemeris Data Can Be Falsified**: Operators share their planned trajectories so others can screen against them, and a falsified or outdated plan could mislead every operator who trusts it.

### 2. Verifying the Data Before Acting
Authentication, Cross-Checks, and Plausibility:

* **Authenticated Sources Only**: Conjunction messages and ephemerides are accepted only from authenticated sources over protected channels, and each is checked for tampering before use.
* **Compare Independent Predictions**: Operators compare warnings from government services, commercial tracking providers, and their own measurements, and treat large disagreements as a signal to investigate rather than to act immediately.
* **Physical Plausibility Checks**: A reported orbit that would require impossible changes in velocity, or that conflicts with recent observations, is flagged as suspect, an approach discussed further in SCD-010-5.

### 3. AI-Assisted Screening With Human Review
Speed for Routine Cases, Judgment for Risky Ones:

* **AI Handles the Volume**: Automated screening can process enormous numbers of object pairs and rank conjunctions by risk, allowing analysts to focus on the small number that matter most.
* **Risk Models Can Be Misled**: If attackers inject false observations or poison historical data, models may underestimate real risks or raise floods of false alarms, the poisoning and evasion risks described in NIST AI 100-2e2025, so models are validated against trusted reference cases.
* **Proposed Conjunction Review Rule**: Low-risk conjunctions may be handled automatically within preapproved limits, but high-probability conjunctions, disagreements between data sources, and any conjunction involving crewed spacecraft require review by a qualified flight dynamics analyst before action.

### 4. The Analysts Who Keep Predictions Honest
Expertise, Coordination, and Open Data:

* **Interpreting Uncertainty Requires Skill**: Conjunction probabilities depend on uncertain measurements, and experienced analysts know when a number is reliable and when it should be questioned.
* **International Coordination Needs People**: Shared tracking systems succeed only when analysts in many countries communicate, resolve disagreements, and build trust, work that cannot be automated away.
* **CISSP Supports Data Integrity**: CISSP Domain 4 covers secure communication of data and Domain 7 covers monitoring and response, giving teams a structured approach to protecting and using prediction data.

### 5. Conclusion
Shared tracking and conjunction data are becoming global infrastructure, and their integrity determines whether thousands of satellites move safely or into danger.

Authenticated sources, independent cross-checks, physical plausibility tests, AI that screens at scale, and qualified analysts who review high-risk predictions keep trajectory data trustworthy for every operator who depends on it.

---
# 宇宙サイバー防衛 SCD-005-3

## 軌道予測の完全性 — 接近のデータ、共有の追跡サービス、およびその上に築かれる判断を守る

### サマリー・ダイジェスト
衝突回避の質は、その裏にあるデータの質で決まります。米国の宇宙商務局の宇宙交通調整システム（TraCSS）は、2026年に衛星事業者の直接登録の受け付けを始め、2026年6月には各国政府の利用者の受け入れを始めました。共有の追跡データは、世界の宇宙の安全を支える土台になりつつあります。

本論文はCISSPのドメイン4と7を軌道予測の完全性に適用し、接近のデータがどのように壊されたり、偽装されたり、誤って解釈されたりし得るか、事業者がそれをどう確かめられるかを説明します。そして、高リスクの予測が、費用のかかる、あるいは危険な軌道変更につながる前に、人が確認すべき理由を示します。

---
### 1. 予測データが標的になる理由
共有のデータから共有のリスクへ:

* **多くの事業者が同じ情報源に頼っている**: 何千もの衛星が共有の追跡・接近のサービスに頼っていると、そのデータの誤りや操作が、多くの事業者に一度に影響します。
* **予測が物理的な行動を動かす**: 偽の警告は推進剤を無駄にする不要な軌道変更を引き起こし、握りつぶされた警告は衛星をごみの通り道に残してしまいます。
* **軌道情報は偽造され得る**: 事業者は、ほかの事業者が照合できるよう予定の軌道を共有します。偽造された予定や古い予定は、それを信じるすべての事業者を誤らせかねません。

### 2. 行動する前にデータを確かめる
認証、照合、およびもっともらしさ:

* **認証された情報源だけを使う**: 接近の通知と軌道情報は、守られた経路を通じて認証された情報源からだけ受け取り、使う前にそれぞれ改ざんがないか確かめます。
* **独立した予測を比べる**: 事業者は、政府のサービス、民間の追跡会社、自らの測定からの警告を比べ、大きな食い違いはすぐに行動するのではなく、調べるきっかけとして扱います。
* **物理的なもっともらしさの確認**: ありえない速度の変化を必要とする軌道や、最近の観測と矛盾する軌道は、疑わしいものとして示します。この方法はSCD-010-5でさらに扱います。

### 3. 人による確認を伴うAIの選別
日常の事例には速さを、危険な事例には判断を:

* **量はAIが担う**: 自動の選別は、膨大な数の物体の組み合わせを処理し、接近をリスクの順に並べられます。それにより、分析担当者は最も大切な少数に集中できます。
* **リスクのモデルは誤らされ得る**: 攻撃者が偽の観測を入れたり、過去のデータを汚染したりすると、モデルは本当のリスクを小さく見積もったり、誤った警報を大量に出したりします。これはNIST AI 100-2e2025が示す汚染と回避のリスクです。そのためモデルは、信頼できる基準の事例と照らして検証します。
* **接近確認の規則（提案）**: リスクの低い接近は、事前に承認された範囲内で自動で扱ってかまいません。しかし、衝突確率の高い接近、データの情報源の間の食い違い、有人の宇宙機が関わるあらゆる接近は、行動の前に有資格の軌道力学の分析担当者の確認を必須とします。

### 4. 予測を正直に保つ分析担当者
専門性、調整、および開かれたデータ:

* **不確かさを読み解くには技能が要る**: 接近の確率は不確かな測定に頼っており、経験のある分析担当者は、ある数字がいつ信頼でき、いつ疑うべきかを知っています。
* **国際的な調整には人が必要**: 共有の追跡システムがうまくいくのは、多くの国の分析担当者が連絡を取り合い、食い違いを解決し、信頼を築くときだけです。これは自動化によってなくせる仕事ではありません。
* **CISSPがデータの完全性を支える**: CISSPのドメイン4はデータの安全な通信を、ドメイン7は監視と対応を扱い、予測データを守り、使うための体系的な方法をチームに与えます。

### 5. 結論
共有の追跡データと接近のデータは世界のインフラになりつつあり、その完全性が、何千もの衛星が安全に動くか、危険へと動くかを決めます。

認証された情報源、独立した照合、物理的なもっともらしさの試験、大規模に選別するAI、そして高リスクの予測を確認する有資格の分析担当者が、軌道のデータを、それに頼るすべての事業者にとって信頼できるものに保ちます。
