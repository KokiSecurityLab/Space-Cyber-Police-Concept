# Space Cyber Defense SCD-005-1

## The Silent Bullet of Debris — Fragmentation Events, Uncertain Causes, and Investigating Breakups With Cyber Evidence in Mind

### Summary Digest
Debris often appears without warning: in October 2024, the Intelsat 33e satellite broke up in geostationary orbit, the U.S. Space Force initially tracked about 20 pieces, and a commercial tracking company later reported more than 500, while in 2024 a Russian satellite and a Chinese rocket stage also fragmented in low Earth orbit.

This paper applies CISSP Domains 1 and 7 to fragmentation events, explaining why every breakup should be investigated with the possibility of cyber causes in mind, how operators can protect nearby satellites while the cause is unknown, and why conclusions about cause must be reached by qualified investigators rather than assumed.

---
### 1. The Growing Problem of Breakups
Debris From Accidents, Failures, and Weapons:

* **Breakups Happen in Every Orbit**: In 2024, the RESURS-P1 satellite fractured in low Earth orbit creating more than 100 trackable pieces, a Long March 6A upper stage fragmented creating at least 283, and Intelsat 33e broke up in geostationary orbit, where debris can remain indefinitely.
* **Small Pieces Are Still Dangerous**: Many fragments are too small to track from Earth yet fast enough to damage or destroy a satellite, so each breakup raises the background risk for years.
* **Causes Are Often Unclear at First**: Reports of the Intelsat 33e breakup noted a sudden power loss, but the cause was not immediately confirmed, which is typical of fragmentation events.

### 2. Considering Cyber Causes Without Jumping to Conclusions
Evidence-Based Investigation:

* **Most Breakups Are Not Attacks**: Battery failures, leftover propellant, and structural problems cause many fragmentations, so investigators should not assume hostile action.
* **But Cyber Causes Must Be Ruled Out**: Commands that overcharge batteries, disable heaters, or fire thrusters at the wrong time could, in principle, lead to a breakup, so command logs and telemetry from the final hours are preserved and reviewed.
* **Unauthorized Access Risk During Recovery**: Security researchers have noted that incidents like the Intelsat 33e breakup require secure systems to prevent unauthorized access while satellites are repositioned or services are rerouted, a moment when normal procedures are disrupted.

### 3. Protecting Neighbors and Reaching Sound Conclusions
Automation for Tracking, People for Judgment:

* **AI Helps Track and Predict New Debris**: Models can match new fragments to their source, estimate their orbits, and update collision warnings for nearby satellites much faster than manual analysis.
* **Predictions Can Be Wrong or Manipulated**: Early debris data is sparse and uncertain, and AI models working with limited or falsified inputs can produce confident but incorrect predictions, so their outputs are marked with uncertainty and checked against new observations.
* **Proposed Attribution Rule**: Automated systems may raise warnings and suggest protective maneuvers for nearby satellites, but publicly stating the cause of a breakup, or attributing it to an attack, requires review and sign-off by qualified investigators who have examined the preserved evidence.

### 4. Investigators and Trackers as Public Guardians
Shared Data, Shared Skills, and Honest Reporting:

* **Many Organizations Contribute to the Picture**: Government trackers and commercial companies each reported different counts for Intelsat 33e as observations improved, showing why multiple independent, skilled teams are valuable.
* **Investigation Skills Protect Trust**: Careful investigators who neither hide cyber evidence nor exaggerate it help operators, insurers, and the public understand what really happened.
* **CISSP Supports Evidence Handling**: CISSP Domain 7 covers investigations and evidence preservation, helping teams handle breakup data in a way that supports reliable conclusions.

### 5. Conclusion
Fragmentation events add silent bullets to every orbit, and their causes are often uncertain at first, so cyber causes should be considered and ruled in or out with evidence rather than assumed.

Preserved command and telemetry records, AI that tracks new debris with honest uncertainty, and qualified investigators who reach and communicate conclusions carefully help the space community respond to breakups with both speed and truth.

---
# 宇宙サイバー防衛 SCD-005-1

## 宇宙ごみという音のない弾丸 — 分解事故、はっきりしない原因、およびサイバーの証拠も念頭に置いた分解の調査

### サマリー・ダイジェスト
宇宙ごみは前ぶれなく現れることがよくあります。2024年10月、衛星Intelsat 33eが静止軌道で分解し、米宇宙軍は当初約20個の破片を追跡しましたが、民間の追跡会社はのちに500個を超える破片を報告しました。2024年には、ロシアの衛星と中国のロケットの上段も低軌道で分解しています。

本論文はCISSPのドメイン1と7を分解事故に適用し、あらゆる分解をサイバーの原因の可能性も念頭に置いて調べるべき理由、原因がわからない間に近くの衛星をどう守るか、そして原因についての結論を思い込みではなく有資格の調査担当者が出すべき理由を説明します。

---
### 1. 増え続ける分解の問題
事故、故障、兵器から生まれる宇宙ごみ:

* **分解はどの軌道でも起きる**: 2024年には、衛星RESURS-P1が低軌道で割れて100個を超える追跡可能な破片を生み、長征6Aロケットの上段が分解して少なくとも283個の破片を生み、Intelsat 33eが静止軌道で分解しました。静止軌道の破片は、いつまでも残ることがあります。
* **小さな破片も危険**: 多くの破片は小さすぎて地上から追跡できませんが、衛星を壊したり破壊したりするほど速く動いています。そのため、分解のたびに、その後何年にもわたって危険の水準が上がります。
* **原因は最初ははっきりしないことが多い**: Intelsat 33eの分解については突然の電力喪失が報じられましたが、原因はすぐには確認されませんでした。これは分解事故によくあることです。

### 2. 結論を急がずにサイバーの原因を考える
証拠に基づく調査:

* **ほとんどの分解は攻撃ではない**: バッテリーの故障、残った推進剤、構造の問題が多くの分解を起こします。そのため調査担当者は、敵対的な行為を前提にするべきではありません。
* **それでもサイバーの原因は除外しなければならない**: バッテリーを過充電させる指令、ヒーターを止める指令、推進器を誤ったときに噴射させる指令は、理屈の上では分解につながり得ます。そのため、最後の数時間の指令の記録とテレメトリを保全し、確認します。
* **復旧の間の不正アクセスのリスク**: セキュリティの研究者は、Intelsat 33eの分解のような出来事では、衛星を移動させたりサービスを迂回させたりしている間の不正アクセスを防ぐ、安全なシステムが必要だと指摘しています。通常の手順が乱れる瞬間だからです。

### 3. 近くの衛星を守り、確かな結論に達する
追跡のための自動化、判断のための人:

* **AIが新しいごみの追跡と予測を助ける**: モデルは、新しい破片をその発生源と結びつけ、軌道を推定し、近くの衛星への衝突の警告を、手作業の分析よりはるかに速く更新できます。
* **予測は誤ったり、操作されたりし得る**: 初期のごみのデータは少なく不確かで、限られた入力や偽の入力で動くAIモデルは、自信ありげでも誤った予測を出すことがあります。そのため、出力には不確かさを示し、新しい観測と照らし合わせます。
* **原因判断の規則（提案）**: 自動のシステムは、警告を出し、近くの衛星の保護のための軌道変更を提案してかまいません。しかし、分解の原因を公に述べることや、それを攻撃によるものとすることには、保全された証拠を調べた有資格の調査担当者の確認と承認を必須とします。

### 4. 公共の守り手としての調査担当者と追跡担当者
共有されるデータ、共有される技能、および誠実な報告:

* **多くの組織が全体像に貢献する**: Intelsat 33eについては、観測が進むにつれて、政府の追跡機関と民間の会社がそれぞれ違う破片の数を報告しました。独立した複数の熟練チームに価値がある理由を示しています。
* **調査の技能が信頼を守る**: サイバーの証拠を隠すことも誇張することもしない注意深い調査担当者は、事業者、保険会社、そして一般の人々が、本当に何が起きたかを理解する助けになります。
* **CISSPが証拠の取り扱いを支える**: CISSPのドメイン7は調査と証拠の保全を扱い、確かな結論につながる方法で分解のデータを扱う助けになります。

### 5. 結論
分解事故は、あらゆる軌道に音のない弾丸を加え、その原因は最初ははっきりしないことがよくあります。そのため、サイバーの原因は思い込みではなく、証拠によって考慮し、あるかないかを確かめるべきです。

保全された指令とテレメトリの記録、正直な不確かさとともに新しいごみを追跡するAI、そして結論を慎重に出して伝える有資格の調査担当者が、宇宙のコミュニティが分解に速さと真実の両方をもって対応する助けになります。
