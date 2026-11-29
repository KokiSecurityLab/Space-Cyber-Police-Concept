# Koki's Technical Paper — Space Cyber Defense Series SCD-003-5

## The Pride of Availability — Redundancy, Safe Modes, and Careful Change Management for Services That People Depend On

### Summary Digest
When space systems fail, the effects reach the ground: after the February 2022 cyberattack on Viasat's KA-SAT network, Enercon lost remote monitoring and control of 5,800 wind turbines in central Europe, and in July 2024 a faulty CrowdStrike update, live for little more than an hour, affected about 8.5 million Windows devices worldwide.

This paper applies CISSP Domains 1 and 7 to availability, the security goal that keeps communication, navigation, and orbital computing running, and it argues that redundancy, safe modes, and human-controlled change management matter as much as preventing attacks.

---
### 1. Availability Is a Security Goal
Why Outages Are Security Failures:

* **Dependence Reaches Far Beyond Space**: Energy grids, farms, ships, aircraft, and emergency services rely on satellite links, so an outage in orbit can halt work on the ground in many countries at once.
* **Collateral Damage Is Common**: The KA-SAT attack aimed at one network, yet wind turbine operators across Europe lost remote access for weeks, showing how widely a single failure can spread.
* **Mistakes Can Be as Damaging as Attacks**: The CrowdStrike incident showed that a defensive tool's own update can cause a global outage, so availability must be protected from both adversaries and well-intended errors.

### 2. Designing for Continuous Service
Redundancy, Diversity, and Safe Modes:

* **Redundancy Without Common Weaknesses**: Backup systems use different software versions, vendors, or communication paths where possible, so one flaw or one attack cannot disable both the primary and the backup.
* **Safe Modes That Keep the Core Alive**: When something goes wrong, a spacecraft enters a simple, well-tested mode that preserves power, attitude, and command reception, giving people time to diagnose the problem.
* **Backup Paths for Customers**: Services that depend on satellites, such as remote monitoring of energy equipment, keep alternate links such as terrestrial networks so that one satellite outage does not leave them blind.

### 3. Change Management Under Human Control
Staged Updates, AI Assistance, and Accountable Release:

* **Updates Are the Most Common Self-Inflicted Risk**: Software and configuration updates to spacecraft and ground systems are released in stages, first to test systems and a small number of units, with automatic rollback if problems appear.
* **AI Can Predict Impact, Not Approve It**: AI can analyze which systems an update will touch and estimate risk, but its assessment can be wrong or manipulated, as NIST AI 100-2e2025 warns, so it informs the decision rather than making it.
* **Proposed Release Rule**: Any update that reaches many satellites or customers at once requires staged deployment and approval by a qualified change authority, and emergency updates that skip stages require a second reviewer and a recorded justification.

### 4. The People Who Keep Services Running
Operators, Planners, and a Culture of Care:

* **Availability Depends on Prepared People**: Operators who have practiced safe-mode recovery and rollback restore service faster than any untested automated plan, and their experience is a core part of resilience.
* **Cutting Operations Staff Raises Outage Risk**: Reducing teams in favor of automation removes the people who notice small warning signs and coordinate recovery, so organizations should invest in operations as a skilled profession.
* **CISSP Frames Availability as Business Risk**: CISSP Domain 1 connects availability to business impact and Domain 7 covers recovery and change management, helping leaders justify investment in redundancy and trained staff.

### 5. Conclusion
Availability is the security goal people notice most, because when it fails, power grids, communications, and daily life are affected far beyond the satellites themselves.

Redundancy without shared weaknesses, safe modes that protect the core, staged updates approved by accountable people, and skilled operators who are valued rather than replaced give space services the reliability that society depends on.

---
# テクニカルペーパー 宇宙サイバー防衛シリーズ SCD-003-5

## 可用性の誇り — 人々が頼るサービスのための冗長化、セーフモード、および慎重な変更管理

### サマリー・ダイジェスト
宇宙システムが止まると、その影響は地上に及びます。2022年2月のViasatのKA-SAT網へのサイバー攻撃の後、Enercon社は中欧にある5,800基の風力発電機の遠隔監視と制御を失いました。また2024年7月には、わずか1時間余り配信されたCrowdStrikeの欠陥のある更新が、世界で約850万台のWindows機器に影響しました。

本論文はCISSPのドメイン1と7を可用性に適用します。可用性とは、通信、測位、軌道上の計算を動かし続けるためのセキュリティの目標です。冗長化、セーフモード、人が管理する変更管理は、攻撃を防ぐことと同じくらい重要だと論じます。

---
### 1. 可用性はセキュリティの目標
停止がセキュリティの失敗である理由:

* **依存は宇宙をはるかに越えて広がる**: 電力網、農業、船舶、航空機、緊急サービスは衛星の通信に頼っています。軌道上での停止は、多くの国で同時に地上の仕事を止めることがあります。
* **巻き添えの被害はよくある**: KA-SATへの攻撃は1つのネットワークを狙ったものでしたが、ヨーロッパ各地の風力発電の事業者が何週間も遠隔操作を失いました。1つの障害がどれほど広く波及するかを示しています。
* **ミスも攻撃と同じくらい被害を生む**: CrowdStrikeの事例は、防御のためのツール自身の更新が世界的な停止を起こし得ることを示しました。可用性は、攻撃者からも、善意の誤りからも守らなければなりません。

### 2. 途切れないサービスのための設計
冗長化、多様性、およびセーフモード:

* **共通の弱点を持たない冗長化**: 予備のシステムには、できるかぎり別のソフトウェアの版、別のベンダー、別の通信経路を使います。1つの欠陥や1つの攻撃で、本系と予備の両方が止まらないようにするためです。
* **核心を生かし続けるセーフモード**: 何かがおかしくなったとき、宇宙機は単純で十分に試験されたモードに入り、電力、姿勢、指令の受信を守ります。それにより、人が問題を調べる時間が生まれます。
* **利用者のための予備の経路**: エネルギー設備の遠隔監視など、衛星に頼るサービスは、地上のネットワークのような別の回線を持っておきます。1つの衛星の停止で何も見えなくなることがないようにするためです。

### 3. 人が管理する変更管理
段階的な更新、AIの支援、および説明責任のある公開:

* **更新は最も多い「自分で招くリスク」**: 宇宙機や地上システムへのソフトウェアと設定の更新は、まず試験用のシステムと少数の機器へと段階的に配布し、問題が出たら自動で元に戻せるようにします。
* **AIは影響を予測できるが、承認はできない**: AIは、更新がどのシステムに触れるかを分析し、リスクを見積もることができます。しかし、NIST AI 100-2e2025が警告するように、その評価は誤っていたり操作されていたりする可能性があるため、判断そのものではなく、判断の材料として使います。
* **公開の規則（提案）**: 多くの衛星や利用者に一度に届く更新は、段階的な配布と、有資格の変更承認者による承認を必須とします。段階を飛ばす緊急の更新には、2人目の確認者と、理由の記録を必須とします。

### 4. サービスを動かし続ける人々
運用者、計画担当、および大切にする文化:

* **可用性は備えのある人に支えられる**: セーフモードからの復旧やロールバックを練習した運用者は、試されていない自動化の計画よりも速くサービスを取り戻します。その経験は回復力の中心です。
* **運用の人員を減らすと停止のリスクが高まる**: 自動化を理由にチームを縮小すると、小さな警告の兆しに気づき、復旧をまとめる人がいなくなります。組織は、運用を熟練した専門職として投資すべきです。
* **CISSPが可用性を事業のリスクとして捉える**: CISSPのドメイン1は可用性を事業への影響と結びつけ、ドメイン7は復旧と変更管理を扱います。それにより、経営者は冗長化と訓練された人員への投資の理由を説明できます。

### 5. 結論
可用性は、人々が最も気づきやすいセキュリティの目標です。それが失われると、衛星そのものをはるかに越えて、電力網、通信、日々の暮らしに影響が及ぶからです。

共通の弱点を持たない冗長化、核心を守るセーフモード、説明責任を負う人が承認する段階的な更新、そして置き換えられるのではなく大切にされる熟練の運用者が、社会が頼る信頼性を宇宙のサービスに与えます。
