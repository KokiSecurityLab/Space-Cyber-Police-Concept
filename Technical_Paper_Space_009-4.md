# Space Cyber Defense SCD-009-4

## Preventing Kinetic Hijacking — Protecting Propulsion Authority and Watching for Hostile Proximity Operations

### Summary Digest
A satellite that can maneuver can also be turned into a hazard, and state-operated spacecraft already demonstrate close-approach capabilities: since its 2014 launch, Russia's Luch (Olymp-K) satellite has visited satellites at at least 27 different longitudes in geostationary orbit, with Intelsat and Eutelsat satellites among its most frequent targets.

This paper applies CISSP Domains 3 and 7 to kinetic hijacking, the use of a compromised or hostile spacecraft's propulsion to threaten other satellites, describing how propulsion authority is protected, how hostile approaches are detected, and why every maneuver toward another object must be approved by accountable people.

---
### 1. How Propulsion Becomes a Weapon
From Navigation Tool to Threat:

* **Hijacked Satellites Can Ram or Crowd Others**: An attacker who gains control of a satellite's thrusters could steer it toward another spacecraft or into a crowded orbit, creating collision risk without any missile.
* **Inspector Satellites Blur Intentions**: Spacecraft designed to approach and observe others can also be used to interfere, eavesdrop, or damage, and their intentions are often unclear to the operators being approached.
* **Proximity Has Security Consequences**: Analysts have noted that rendezvous and proximity capabilities could, in principle, allow satellites to approach others to damage, hack, or destroy them.

### 2. Protecting Propulsion Authority
Defenses on Board and on the Ground:

* **Highest Protection for Thruster Commands**: Propulsion commands require authenticated, encrypted links, multi-party approval as described in SCD-009-3, and validation against approved maneuver plans.
* **Onboard Limits on Dangerous Maneuvers**: Flight software enforces limits on the direction and size of burns near other objects, refusing commands that would bring the satellite within unsafe distances unless a specially authorized procedure is followed.
* **Monitor Propellant and Orbit for Unauthorized Use**: Unexpected changes in propellant levels or orbit trigger immediate investigation, because they may indicate unauthorized burns.

### 3. Detecting Hostile Approaches With AI and People
Awareness, Caution, and Restraint:

* **AI Watches the Neighborhood**: Space situational awareness tools use AI to detect satellites changing course toward valuable assets and to predict close approaches days in advance.
* **Detection Can Be Deceived**: Adversaries may maneuver in ways designed to look routine or exploit gaps in tracking, and AI models can be misled by manipulated data as NIST AI 100-2e2025 describes, so analysts confirm suspicious approaches with independent observations.
* **Proposed Proximity Response Rule**: AI may alert operators and recommend protective maneuvers away from an approaching object, but any maneuver toward another object, any public statement about hostile intent, and any coordination with military authorities requires approval by accountable leaders.

### 4. People Who Keep Orbits Safe From Weaponization
Flight Dynamics, Intelligence, and Responsibility:

* **Interpreting Intent Requires Expertise**: Telling a hostile approach from a routine inspection or relocation requires experienced analysts who understand orbital mechanics, operator behavior, and geopolitics.
* **Shared Awareness Protects Everyone**: Commercial tracking companies, government agencies, and operators who share observations help smaller operators that cannot track threats themselves.
* **CISSP Supports Physical and Operational Security**: CISSP Domain 3 covers protection of critical system functions and Domain 7 covers monitoring and incident response, preparing professionals to protect propulsion and respond to threats.

### 5. Conclusion
The ability to maneuver is essential for every satellite, but in the hands of an attacker or a hostile operator it can threaten other spacecraft and the orbit itself.

Strongly protected propulsion commands, onboard limits on dangerous maneuvers, monitoring for unauthorized burns, AI-assisted awareness of nearby objects, and accountable people who approve every maneuver toward another object keep propulsion a tool for safety rather than a weapon.

---
# 宇宙サイバー防衛 SCD-009-4

## 物理的な乗っ取りを防ぐ — 推進の権限を守り、敵対的な接近の運用を見張る

### サマリー・ダイジェスト
動くことのできる衛星は、危険物にもなり得ます。そして国家が運用する宇宙機は、すでに接近の能力を示しています。2014年の打ち上げ以来、ロシアの衛星「Luch（Olymp-K）」は、静止軌道で少なくとも27の異なる経度にある衛星を訪れており、IntelsatとEutelsatの衛星がとくに頻繁な訪問先になっています。

本論文はCISSPのドメイン3と7を「物理的な乗っ取り」、つまり侵害された、あるいは敵対的な宇宙機の推進を使ってほかの衛星を脅かすことに適用します。推進の権限をどう守るか、敵対的な接近をどう見つけるかを説明し、ほかの物体に向かうあらゆる軌道変更は、説明責任を負う人が承認しなければならない理由を示します。

---
### 1. 推進が武器に変わる仕組み
航行の道具から脅威へ:

* **乗っ取られた衛星はほかの衛星に体当たりしたり、詰め寄ったりできる**: 衛星の推進器の制御を奪った攻撃者は、それをほかの宇宙機に向けたり、混雑した軌道へ入れたりして、ミサイルなしで衝突のリスクを生み出せます。
* **点検用の衛星は意図をあいまいにする**: ほかの衛星に近づいて観察するために作られた宇宙機は、妨害、傍受、損傷にも使え得ます。近づかれる側の運用者には、その意図がはっきりしないことがよくあります。
* **接近はセキュリティ上の結果を伴う**: 分析者は、ランデブーと近傍運用の能力が、理屈の上では、衛星がほかの衛星に近づいて、損傷させたり、ハッキングしたり、破壊したりすることを可能にし得ると指摘しています。

### 2. 推進の権限を守る
搭載機と地上での防御:

* **推進器の指令には最高の保護を**: 推進の指令には、認証され暗号化された回線、SCD-009-3で述べた複数の当事者による承認、承認済みの軌道変更計画との照合を必須とします。
* **危険な軌道変更への搭載機での制限**: 飛行ソフトウェアは、ほかの物体の近くでの噴射の方向と大きさに制限をかけ、特別に許可された手順に従わないかぎり、衛星を安全でない距離まで近づける指令を拒否します。
* **推進剤と軌道を無許可の使用の観点で監視する**: 推進剤の量や軌道の予期しない変化は、無許可の噴射を示している可能性があるため、すぐに調べるきっかけとします。

### 3. AIと人による敵対的な接近の検知
状況の把握、慎重さ、および自制:

* **AIが近所を見張る**: 宇宙状況把握のツールは、AIを使って、価値のある資産に向かって進路を変える衛星を見つけ、接近を何日も前に予測します。
* **検知はあざむかれ得る**: 攻撃者は、いつもどおりに見えるよう軌道を変えたり、追跡の隙を突いたりするかもしれません。またAIのモデルは、NIST AI 100-2e2025が示すように操作されたデータで誤らされ得ます。そのため、分析担当者は疑わしい接近を独立した観測で確かめます。
* **接近への対応の規則（提案）**: AIは運用者に警告し、近づいてくる物体から離れる防御のための軌道変更を推奨してかまいません。しかし、ほかの物体へ向かうあらゆる軌道変更、敵対的な意図についての公の発言、軍の当局との連携には、説明責任を負う責任者の承認を必須とします。

### 4. 軌道を武器化から守る人々
軌道力学、情報分析、および責任:

* **意図を読み解くには専門性が要る**: 敵対的な接近を、いつもの点検や移動と見分けるには、軌道力学、運用者のふるまい、地政学を理解する経験豊富な分析担当者が必要です。
* **共有された状況把握が皆を守る**: 民間の追跡会社、政府機関、運用者が観測を共有すれば、自ら脅威を追えない小さな運用者の助けになります。
* **CISSPが物理と運用のセキュリティを支える**: CISSPのドメイン3は重要なシステムの機能の保護を、ドメイン7は監視とインシデント対応を扱い、専門家が推進を守り、脅威に対応する備えを助けます。

### 5. 結論
軌道を変える能力はあらゆる衛星に欠かせませんが、攻撃者や敵対的な運用者の手に渡れば、ほかの宇宙機と軌道そのものを脅かし得ます。

強く守られた推進の指令、危険な軌道変更への搭載機での制限、無許可の噴射の監視、AIに支えられた近くの物体の把握、そしてほかの物体へ向かうあらゆる軌道変更を承認する説明責任のある人々が、推進を武器ではなく安全のための道具に保ちます。
