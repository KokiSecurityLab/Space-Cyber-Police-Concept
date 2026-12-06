# Space Cyber Defense SCD-004-1

## Strength in Decentralization — Dividing Detection Between Satellites, Regional Hubs, and a Central Operations Center

### Summary Digest
No single place can see everything in a large constellation, yet fully independent satellites cannot see the bigger picture, so the most resilient defense divides work between onboard detection, regional analysis, and a central security operations center that coordinates with industry partners such as Space ISAC.

This paper applies CISSP Domains 1 and 7 to that division of labor, explaining which decisions belong at each level, how information should flow between them, and why human analysts remain essential at the levels where judgment and accountability are required.

---
### 1. The Problem With Extremes
Why Neither Full Centralization Nor Full Independence Works:

* **Full Centralization Is Slow and Fragile**: Sending every raw measurement to one center consumes scarce bandwidth, delays detection during contact gaps, and makes the center an obvious target.
* **Full Independence Misses Coordinated Attacks**: A satellite that only watches itself cannot notice that dozens of its neighbors are receiving the same unusual commands, a pattern that reveals a campaign rather than a fault.
* **Responsibility Can Become Unclear**: When detection is spread across many systems, it must still be clear who decides, who acts, and who is accountable, or alerts will fall between the cracks.

### 2. A Three-Level Defense Design
Onboard, Regional, and Central Roles:

* **Onboard: Fast, Local, and Reversible**: Each satellite checks its own commands, power, and behavior and can take small, reversible protective actions immediately, sending compact summaries rather than raw data.
* **Regional: Correlation Across Neighbors**: Ground stations or relay nodes serving a region compare summaries from many satellites, spotting shared anomalies such as identical spoofed signals across a group of spacecraft.
* **Central: Context, Coordination, and Sharing**: The central security operations center combines regional findings with threat intelligence, coordinates major responses, and shares warnings with industry partners; Space ISAC's Operational Watch Center, opened in March 2023, works with partnerships across more than 30 government agencies.

### 3. Human Judgment Where It Matters Most
Automation at the Edge, Accountability at the Center:

* **Automation Belongs at the Edge**: Decisions that must happen in seconds and can be reversed, such as rejecting an unusual command, are well suited to onboard automation.
* **Distributed AI Creates New Attack Paths**: If an attacker compromises a regional node, it could feed false summaries upward, so each level validates the reports it receives and AI models at every level are protected against poisoning and evasion as described in NIST AI 100-2e2025.
* **Proposed Escalation Rule**: Onboard and regional systems may act automatically within reversible limits, but declaring a fleet-wide incident, isolating multiple satellites, or notifying external partners is decided by a qualified incident lead at the central level.

### 4. Distributed Teams With Shared Standards
People at Every Level of the Defense:

* **Each Level Needs Skilled People**: Regional analysts who understand local ground infrastructure and central analysts who see the whole fleet both add value, and removing either layer in favor of automation weakens the defense.
* **Wider Participation Builds Resilience**: Training analysts in many regions and organizations creates a workforce that can keep watch around the clock and around the world, rather than relying on a small elite group.
* **CISSP Supports Clear Roles**: CISSP Domain 1 covers governance and roles and Domain 7 covers incident management, helping organizations define who does what at each level of a distributed defense.

### 5. Conclusion
Decentralization strengthens space defense when detection is divided thoughtfully, with fast reversible actions on board, correlation at regional hubs, and coordination and accountability at the center.

Clear escalation rules, validated information flows, and skilled people at every level turn a scattered fleet into a coordinated defense that no single failure can blind.

---
# 宇宙サイバー防衛 SCD-004-1

## 分散が生む強さ — 衛星、地域の拠点、中央の運用センターの間での検知の分担

### サマリー・ダイジェスト
大きな衛星群のすべてを1か所から見渡すことはできません。一方で、完全に独立した衛星には全体像が見えません。そのため、最も回復力の高い防御は、搭載機での検知、地域での分析、そしてSpace ISACなどの業界の協力先と連携する中央のセキュリティ運用センターの間で仕事を分担します。

本論文はCISSPのドメイン1と7をこの分担に適用し、どの判断をどの段階で行うべきか、情報を段階の間でどう流すべきかを説明します。そして、判断と説明責任が求められる段階で、人の分析担当者が欠かせない理由を示します。

---
### 1. 極端なやり方の問題
完全な中央集権も、完全な独立もうまくいかない理由:

* **完全な中央集権は遅く、もろい**: すべての生の測定値を1つのセンターに送ると、限られた通信容量を使い果たし、通信が途切れる間は検知が遅れ、センターが目立つ標的になります。
* **完全な独立は組織的な攻撃を見逃す**: 自分だけを見張る衛星は、近くの何十もの衛星が同じ普段と違う指令を受け取っていることに気づけません。そのパターンこそ、故障ではなく攻撃活動であることを示すものです。
* **責任があいまいになり得る**: 検知が多くのシステムに分散していても、誰が決め、誰が動き、誰が責任を負うかははっきりさせておかなければなりません。そうでないと、警報が隙間からこぼれ落ちます。

### 2. 3段階の防御の設計
搭載機、地域、中央の役割:

* **搭載機：速く、その場で、元に戻せる**: 各衛星は自分の指令、電力、ふるまいを確かめ、小さな元に戻せる保護措置をすぐにとれます。そして、生のデータではなく、短い要約を送ります。
* **地域：近くの衛星同士の照合**: ある地域を受け持つ地上局や中継ノードは、多くの衛星からの要約を比べ、衛星の一団に同じ偽の信号が届いているといった、共通の異常を見つけます。
* **中央：文脈、調整、および共有**: 中央のセキュリティ運用センターは、地域からの発見を脅威インテリジェンスと組み合わせ、大きな対応を調整し、業界の協力先と警告を共有します。2023年3月に開かれたSpace ISACの運用監視センターは、30を超える政府機関と連携しています。

### 3. 最も大切な場面での人の判断
現場の自動化と、中央での説明責任:

* **自動化は現場に置く**: 数秒で行う必要があり、元に戻せる判断、たとえば普段と違う指令を拒否することは、搭載機での自動化に向いています。
* **分散したAIは新しい攻撃経路を生む**: 攻撃者が地域のノードを乗っ取ると、偽の要約を上へ送り込めるかもしれません。そのため、各段階は受け取った報告を検証し、どの段階のAIモデルも、NIST AI 100-2e2025が示す汚染や回避から守ります。
* **段階を上げる規則（提案）**: 搭載機と地域のシステムは、元に戻せる範囲で自動的に動いてかまいません。しかし、衛星群全体のインシデントの宣言、複数の衛星の隔離、外部の協力先への通知は、中央の有資格のインシデント責任者が決めます。

### 4. 共通の基準を持つ分散したチーム
防御のあらゆる段階にいる人々:

* **どの段階にも熟練した人が必要**: その地域の地上設備を理解する地域の分析担当者も、衛星群全体を見る中央の分析担当者も、それぞれに価値があります。自動化を理由にどちらかの層をなくすと、防御は弱まります。
* **広い参加が回復力を築く**: 多くの地域や組織で分析担当者を育てれば、少数の精鋭に頼るのではなく、昼も夜も、世界中で見張りを続けられる人材の層ができます。
* **CISSPが明確な役割を支える**: CISSPのドメイン1はガバナンスと役割を、ドメイン7はインシデント管理を扱います。それにより、組織は分散型の防御の各段階で誰が何をするかを定められます。

### 5. 結論
分散は、搭載機での素早い元に戻せる措置、地域の拠点での照合、中央での調整と説明責任というように、検知を考え抜いて分担するときに宇宙の防御を強くします。

明確な段階の上げ方、検証された情報の流れ、そしてあらゆる段階にいる熟練した人々が、ばらばらの衛星群を、1つの障害では目をふさがれない、連携した防御に変えます。
