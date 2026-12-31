# Space Cyber Defense SCD-009-2

## Distributed Control Authority — Spreading Command Capability Across Sites and Jurisdictions to Resist Coercion and Capture

### Summary Digest
A satellite fleet controlled from a single site, by a single team, under a single legal jurisdiction, can be disabled by one successful intrusion, one physical attack, or one act of political coercion, and state-sponsored campaigns such as the 2022 KA-SAT attack showed how much damage follows when one management system is compromised.

This paper applies CISSP Domains 1 and 3 to distributed control authority, explaining how command capability can be spread across sites, teams, and jurisdictions so that no single point can be captured or coerced, while keeping clear lines of human responsibility for every command.

---
### 1. The Danger of a Single Point of Control
Why Centralized Command Is Fragile:

* **One Intrusion, Total Control**: If an attacker gains access to the only system able to command a fleet, they gain control over every satellite at once.
* **Physical and Political Pressure**: A single control center can be damaged, cut off, or pressured by a hostile government or criminal group to issue harmful commands.
* **Single Teams Have Single Blind Spots**: When one group of people holds all authority, their assumptions and mistakes are not checked by anyone else.

### 2. Designing Distributed Control
Sites, Roles, and Jurisdictions:

* **Multiple Geographically Separated Control Sites**: Operations can continue from backup sites in different regions, each able to take over if another is lost, with secure synchronization of keys and procedures.
* **Separation of Duties Across Teams**: Routine operations, security monitoring, and critical commands such as propulsion or key changes are assigned to different teams, so that no one group can act alone on the most sensitive functions.
* **Jurisdictional Diversity Where Appropriate**: For international systems, authority for certain commands can be shared among partners in different legal jurisdictions, making coercion by any single government harder, consistent with agreements among participants.

### 3. Coordinating Distributed Authority With AI and People
Keeping Distributed Control Coherent:

* **AI Helps Coordinate Many Sites**: Automated systems can track which site holds authority for which functions, synchronize schedules, and detect conflicting commands from different locations.
* **Coordination Systems Are Prime Targets**: If attackers compromise the coordination layer, they could redirect authority or create confusion, and AI tools in that layer can be manipulated as NIST AI 100-2e2025 warns, so authority transfers require cryptographic proof and human confirmation.
* **Proposed Authority Transfer Rule**: AI may recommend which site should take over during an outage, but transferring command authority between sites or jurisdictions requires confirmation by qualified leaders at both the releasing and receiving sites, recorded in a tamper-evident log.

### 4. Distributed Teams, Shared Trust
People Across Borders and Organizations:

* **Distributed Control Needs Trained People Everywhere**: Each site requires skilled operators and security staff who can act independently in an emergency, which creates opportunities across many regions rather than concentrating expertise in one place.
* **Trust Is Built Through Practice**: Regular exercises in which sites hand over control build the relationships and confidence needed when a real crisis occurs.
* **CISSP Covers Separation of Duties and Resilience**: CISSP Domain 1 addresses governance and business continuity, and Domain 3 addresses secure architecture, including separation of duties and resilient design.

### 5. Conclusion
A fleet that can be controlled from only one place is only as strong as that place, and state-level adversaries look for exactly such single points of control.

Geographically separated control sites, separation of duties, jurisdictional diversity where appropriate, protected coordination systems, and human confirmation of every authority transfer make command capability resistant to both capture and coercion.

---
# 宇宙サイバー防衛 SCD-009-2

## 分散された制御の権限 — 強制と乗っ取りに耐えるため、指令の能力を拠点と法域にまたがって分散させる

### サマリー・ダイジェスト
1つの拠点から、1つのチームが、1つの法域のもとで制御している衛星群は、たった1度の侵入の成功、1度の物理的な攻撃、1度の政治的な強制で、動かなくされることがあります。2022年のKA-SATへの攻撃のような国家が支援する攻撃活動は、1つの管理のシステムが侵害されると、どれほどの被害が続くかを示しました。

本論文はCISSPのドメイン1と3を分散された制御の権限に適用します。指令を出す能力を拠点、チーム、法域にまたがって分散させ、どの1点も乗っ取られたり強制されたりしないようにする方法を説明します。そのうえで、あらゆる指令について、人の責任の筋道をはっきりさせておきます。

---
### 1. 1つの制御点の危険
中央集権の指令がもろい理由:

* **1度の侵入で全面的な制御**: 衛星群に指令を出せる唯一のシステムに攻撃者が入り込めば、すべての衛星の制御を一度に手に入れてしまいます。
* **物理的・政治的な圧力**: 1つの管制センターは、壊されたり、切り離されたり、敵対的な政府や犯罪集団から有害な指令を出すよう圧力をかけられたりすることがあります。
* **1つのチームには1つの死角がある**: 1つの集団がすべての権限を持つと、その前提や誤りを誰も確かめなくなります。

### 2. 分散した制御を設計する
拠点、役割、および法域:

* **地理的に離れた複数の管制拠点**: 異なる地域にある予備の拠点から運用を続けられるようにし、ほかの拠点を失ったときにはそれぞれが引き継げるようにします。鍵と手順は安全に同期させます。
* **チームの間での職務の分離**: 日常の運用、セキュリティの監視、推進や鍵の変更のような重要な指令を別々のチームに割り当て、最も機密性の高い機能について、どの集団も単独では動けないようにします。
* **適切な場合の法域の多様性**: 国際的なシステムでは、特定の指令の権限を異なる法域の協力先の間で分かち合うことができます。参加者の間の合意に沿って行えば、1つの政府による強制が難しくなります。

### 3. AIと人による分散した権限の調整
分散した制御のまとまりを保つ:

* **AIは多くの拠点の調整を助ける**: 自動のシステムは、どの拠点がどの機能の権限を持っているかを追い、予定を同期させ、異なる場所からの食い違う指令を検知できます。
* **調整のシステムは格好の標的**: 攻撃者が調整の層を侵害すると、権限の行き先を変えたり混乱を起こしたりできます。またその層のAIツールは、NIST AI 100-2e2025が警告するように操作され得ます。そのため、権限の移譲には暗号による証明と人の確認を必須とします。
* **権限移譲の規則（提案）**: AIは、障害の間にどの拠点が引き継ぐべきかを推奨してかまいません。しかし、拠点や法域の間で指令の権限を移すことには、渡す側と受け取る側の両方の拠点の有資格の責任者の確認を必須とし、改ざんがわかる記録に残します。

### 4. 分散したチーム、共有される信頼
国境と組織を越えた人々:

* **分散した制御にはあらゆる場所に訓練された人が要る**: どの拠点にも、緊急時に自立して動ける熟練の運用者とセキュリティの人員が必要です。それは、専門性を1か所に集めるのではなく、多くの地域に機会を生みます。
* **信頼は練習によって築かれる**: 拠点の間で制御を引き渡す定期的な演習は、本物の危機が起きたときに必要な関係と自信を築きます。
* **CISSPは職務の分離と回復力を扱う**: CISSPのドメイン1はガバナンスと事業継続を、ドメイン3は職務の分離と回復力のある設計を含む安全なアーキテクチャを扱います。

### 5. 結論
1か所からしか制御できない衛星群は、その1か所の強さまでしか強くなれず、国家規模の攻撃者はまさにそのような1つの制御点を探しています。

地理的に離れた管制拠点、職務の分離、適切な場合の法域の多様性、守られた調整のシステム、そしてあらゆる権限の移譲への人の確認が、指令の能力を、乗っ取りにも強制にも耐えられるものにします。
