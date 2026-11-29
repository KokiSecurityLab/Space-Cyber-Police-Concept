# Koki's Technical Paper — Space Cyber Defense Series SCD-003-2

## The Bridge to the Physical World — Securing Rendezvous, Proximity Operations, and Robotic Servicing Missions

### Summary Digest
Robotic spacecraft now work within meters of other objects: Astroscale's ADRAS-J approached a derelict H-IIA upper stage to about 15 meters in November 2024, the closest approach to space debris by a commercial company, and its onboard collision avoidance system triggered an autonomous abort when it detected an unexpected attitude anomaly.

This paper applies CISSP Domains 3 and 7 to rendezvous and proximity operations, explaining why navigation data, approach commands, and fault-protection logic must be protected from manipulation, and why final approach and capture decisions should rest with qualified people supported by onboard safety systems.

---
### 1. Why Proximity Operations Are High-Stakes
Close Distances, Fast Consequences:

* **Small Errors Become Collisions**: At distances of tens of meters, a small error in relative position or velocity can lead to contact within seconds, and a collision can create debris that threatens other satellites.
* **Servicing Is Becoming Routine**: Northrop Grumman's MEV-1 docked with Intelsat 901 in February 2020, and debris inspection and removal missions are following, so more spacecraft will depend on precise and trustworthy proximity operations.
* **Navigation Data Is a Target**: Relative navigation relies on cameras, lidar, and shared orbital data, and an attacker who spoofs these inputs or alters approach commands could steer a servicer into its target.

### 2. Building Safety Into the Approach
Independent Checks, Abort Logic, and Protected Commands:

* **Independent Fault Protection**: Collision avoidance and abort logic run separately from the main guidance software, so they can stop an approach even if the primary system has been misled or compromised.
* **Cross-Check Every Sensor**: Camera, lidar, and ranging measurements are compared with each other and with orbital predictions, and disagreement beyond set limits halts the approach rather than letting one sensor decide.
* **Authenticated and Bounded Commands**: Approach commands are cryptographically authenticated and limited to preapproved corridors and speeds, so even a valid-looking command cannot move the servicer outside the safe envelope.

### 3. Autonomy for Safety, People for Commitment
How AI and Operators Share the Approach:

* **Autonomy Is Essential at Close Range**: Communication delays make it impossible for ground operators to react to every movement, so onboard AI handles fine guidance and, as ADRAS-J showed, can abort automatically when something looks wrong.
* **The Abort Must Always Win**: Any AI or command that tries to override a safety abort is treated as a serious anomaly, because a system designed to avoid collisions must not be disabled by the software it protects against.
* **Proposed Commitment Rule**: Autonomous systems may abort at any time on their own, but moving from inspection to final approach, and from final approach to capture, requires approval from a qualified operator after reviewing sensor agreement and the target's behavior.

### 4. The Teams Behind Every Approach
Shared Expertise and Professional Responsibility:

* **Proximity Operations Need Many Disciplines**: Guidance engineers, flight dynamics analysts, robotics specialists, and security professionals must work together, and each brings knowledge that no single AI system holds.
* **Experience Is Built Through Practice**: Rehearsals, simulations, and careful step-by-step missions develop operators who can judge when to proceed and when to wait, and these skills grow only when organizations invest in people.
* **CISSP Brings Risk Discipline to Missions**: CISSP Domain 1 teaches risk management and Domain 7 teaches operational controls, helping teams document why each step is safe and who is accountable for it.

### 5. Conclusion
Rendezvous and servicing missions turn cyber risks into collision risks, so navigation data, approach commands, and abort logic must be protected and independently checked.

Onboard autonomy that can always abort, combined with qualified people who decide when to commit to an approach, makes the bridge between digital commands and physical contact safe for everyone sharing the orbit.

---
# テクニカルペーパー 宇宙サイバー防衛シリーズ SCD-003-2

## 物理世界への架け橋 — ランデブー、近傍運用、およびロボットによる保守ミッションの保護

### サマリー・ダイジェスト
ロボット宇宙機は、今やほかの物体から数メートルの距離で作業しています。アストロスケールのADRAS-Jは2024年11月、使用済みのH-IIAロケットの上段に約15メートルまで接近しました。これは民間企業による宇宙ごみへの最接近です。このとき搭載の衝突回避システムは、予期しない姿勢の異常を検知して、自律的に接近を中止しました。

本論文はCISSPのドメイン3と7をランデブー・近傍運用に適用し、航法データ、接近の指令、故障保護の仕組みを操作から守らなければならない理由を説明します。そして、最終接近と捕獲の判断は、搭載の安全システムに支えられた有資格の人が担うべき理由を示します。

---
### 1. 近傍運用が重大である理由
近い距離、速い結果:

* **小さな誤りが衝突になる**: 数十メートルの距離では、相対位置や速度のわずかな誤りが数秒で接触につながります。衝突すれば、ほかの衛星を脅かす宇宙ごみが生まれます。
* **保守が日常になりつつある**: Northrop GrummanのMEV-1は2020年2月にIntelsat 901とドッキングし、宇宙ごみの点検や除去のミッションも続いています。正確で信頼できる近傍運用に頼る宇宙機は、今後さらに増えます。
* **航法データは標的になる**: 相対航法は、カメラ、ライダー、共有される軌道データに頼っています。これらの入力を偽ったり接近の指令を書き換えたりする攻撃者は、保守機を相手に衝突させることができてしまいます。

### 2. 接近の中に安全を組み込む
独立した確認、中止の仕組み、および守られた指令:

* **独立した故障保護**: 衝突回避と中止の仕組みは、主な誘導ソフトウェアとは別に動かします。主システムがだまされたり乗っ取られたりしても、接近を止められるようにするためです。
* **すべてのセンサーを照合する**: カメラ、ライダー、測距の値を互いに、また軌道の予測と比べます。差が決められた範囲を超えたら、1つのセンサーに判断を任せず、接近を止めます。
* **認証され、範囲を限られた指令**: 接近の指令は暗号で認証し、事前に承認された通路と速度の範囲に限ります。本物らしく見える指令であっても、保守機を安全な範囲の外へ動かすことはできません。

### 3. 安全のための自律、決断のための人
AIと運用者が接近をどう分担するか:

* **近距離では自律が欠かせない**: 通信の遅れがあるため、地上の運用者がすべての動きに反応することはできません。そのため細かな誘導は搭載のAIが担い、ADRAS-Jが示したように、何かがおかしいときには自動で中止できます。
* **中止は常に優先されなければならない**: 安全のための中止を上書きしようとするAIや指令は、重大な異常として扱います。衝突を避けるための仕組みが、それが防ぐはずのソフトウェアによって無効にされてはならないからです。
* **決断の規則（提案）**: 自律システムはいつでも自ら中止してかまいません。しかし、点検から最終接近へ、最終接近から捕獲へと進むときは、センサーの一致と相手の物体のふるまいを確認したうえで、有資格の運用者の承認を必須とします。

### 4. すべての接近を支えるチーム
共有される専門性と職業上の責任:

* **近傍運用には多くの分野が必要**: 誘導の技術者、軌道力学の分析担当者、ロボットの専門家、セキュリティの専門家が協力しなければなりません。それぞれが、どのAIシステムも持っていない知識をもたらします。
* **経験は実践によって築かれる**: リハーサル、シミュレーション、一歩ずつ慎重に進めるミッションを通じて、いつ進み、いつ待つべきかを判断できる運用者が育ちます。この技能は、組織が人に投資するときにだけ伸びます。
* **CISSPがミッションにリスクの規律をもたらす**: CISSPのドメイン1はリスク管理を、ドメイン7は運用上の統制を教えます。それにより、チームは各段階がなぜ安全なのか、誰がその責任を負うのかを記録できます。

### 5. 結論
ランデブーや保守のミッションは、サイバーのリスクを衝突のリスクに変えます。そのため、航法データ、接近の指令、中止の仕組みを守り、独立して確かめなければなりません。

いつでも中止できる搭載の自律と、接近に踏み出すときを決める有資格の人を組み合わせることで、デジタルの指令と物理的な接触を結ぶ架け橋は、軌道を共有するすべての人にとって安全なものになります。
