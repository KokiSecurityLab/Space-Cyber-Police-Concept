# Space Cyber Defense SCD-005-5

## Protecting the Road to the Stars — Secure End-of-Life Disposal, Zero Debris Commitments, and Preventing Abandoned Satellites From Being Hijacked

### Summary Digest
The rules for leaving orbit are getting stricter: in September 2022 the U.S. Federal Communications Commission adopted a rule requiring satellites ending their missions in low Earth orbit to deorbit as soon as practicable and no later than five years after mission completion, and by November 2025 ESA's Zero Debris Charter had more than 200 signatories across 33 countries.

This paper applies CISSP Domains 1 and 7 to the end of a satellite's life, arguing that safe disposal is also a security task, because a satellite that is abandoned with working radios and valid keys can be hijacked, and because the decision to retire and dispose of a spacecraft should follow a controlled process led by accountable people.

---
### 1. Why End of Life Matters for Security
From Retired Satellite to Security Risk:

* **Old Satellites Can Still Respond to Commands**: A spacecraft that stops providing service may still have working receivers, so if its command authentication is weak or its keys are exposed, an attacker could take control.
* **Hijacked Old Satellites Are Dangerous**: An attacker controlling a retired satellite could maneuver it into other spacecraft or use its transmitter to interfere with others, creating risk long after the mission ends.
* **Leftover Energy Causes Breakups**: Batteries and propellant left in a retired satellite can lead to explosions, so passivation, the removal of stored energy, is both a safety and a security measure.

### 2. A Secure Disposal Process
Steps From Retirement to Reentry:

* **Plan Disposal From the Start**: Disposal plans, fuel reserves for deorbiting, and procedures for disabling the spacecraft are designed before launch, consistent with the FCC's five-year rule and Zero Debris goals.
* **Retire Keys and Disable Commands Safely**: When a satellite is retired, its cryptographic keys are revoked and destroyed, consistent with the sanitization principles of NIST SP 800-88 Revision 2, and receivers are disabled once disposal maneuvers are complete.
* **Passivate and Confirm**: Batteries are discharged, propellant is vented or used, and independent tracking confirms that the satellite is on its disposal path, with records kept for regulators and partners.

### 3. Automation and Human Responsibility in Disposal
Who Decides When a Satellite Leaves Service:

* **AI Can Plan Efficient Disposal**: Automated tools can calculate deorbit maneuvers that minimize risk to other satellites and to people on the ground, and schedule passivation steps across large fleets.
* **Disposal Systems Must Not Be Abused**: An attacker who manipulates disposal planning could trigger a premature deorbit of a healthy satellite, and AI planning models could be misled as NIST AI 100-2e2025 warns, so disposal commands receive the same protection as other critical commands.
* **Proposed Retirement Rule**: Automated systems may propose retirement and disposal plans, but final retirement, key destruction, and the start of a deorbit sequence require approval by a qualified mission authority and a second reviewer, with records shared as required by regulators.

### 4. Stewards of the Road to the Stars
Long-Term Responsibility and Shared Commitments:

* **Sustainability Needs Dedicated People**: Planning and executing safe disposal over years requires engineers, mission managers, and security professionals who take long-term responsibility, not only automated systems.
* **Commitments Spread Responsibility Widely**: The Zero Debris Charter's broad participation across governments, companies, and organizations shows that keeping orbits usable is a shared task for many, not a few.
* **CISSP Covers the Full Lifecycle**: CISSP Domain 1 covers governance and Domain 7 covers operations through retirement, helping teams treat disposal as a security process with clear accountability.

### 5. Conclusion
A satellite's last actions matter as much as its first, because abandoned spacecraft with working radios, valid keys, or stored energy can become hijacking targets or debris sources.

Disposal planned from the start, keys retired securely, stored energy removed, AI that plans within protected limits, and accountable people who approve each retirement keep the road to the stars open for those who follow.

---
# 宇宙サイバー防衛 SCD-005-5

## 星への道を守る — 安全な運用終了と廃棄、ゼロデブリへの約束、および放置された衛星の乗っ取りの防止

### サマリー・ダイジェスト
軌道を離れるときのルールは厳しくなっています。2022年9月、米国の連邦通信委員会（FCC）は、低軌道でミッションを終える衛星に対し、できるだけ早く、遅くともミッション終了から5年以内に軌道を離れることを求める規則を採択しました。また2025年11月までに、ESAの「ゼロデブリ憲章」には33か国の200を超える署名者が加わりました。

本論文はCISSPのドメイン1と7を衛星の寿命の終わりに適用します。安全な廃棄はセキュリティの仕事でもあると論じます。動く無線機と有効な鍵を持ったまま放置された衛星は乗っ取られ得るためです。そして、宇宙機を引退させて廃棄する判断は、説明責任を負う人が率いる、管理された手順に従うべきだと示します。

---
### 1. 寿命の終わりがセキュリティにとって大切な理由
引退した衛星からセキュリティのリスクへ:

* **古い衛星も指令に応えることがある**: サービスをやめた宇宙機にも、まだ動く受信機があることがあります。指令の認証が弱かったり、鍵が漏れていたりすれば、攻撃者が制御を奪えるかもしれません。
* **乗っ取られた古い衛星は危険**: 引退した衛星を操る攻撃者は、それをほかの宇宙機にぶつけたり、送信機を使ってほかの衛星の通信を妨害したりでき、ミッションが終わったずっと後までリスクを生みます。
* **残ったエネルギーが分解を招く**: 引退した衛星に残ったバッテリーや推進剤は爆発につながることがあります。そのため、蓄えられたエネルギーを取り除く「不活性化」は、安全の措置であると同時にセキュリティの措置でもあります。

### 2. 安全な廃棄の手順
引退から大気圏への再突入まで:

* **最初から廃棄を計画する**: 廃棄の計画、軌道離脱のための燃料の残し方、宇宙機を無効にする手順は、FCCの5年ルールやゼロデブリの目標に沿って、打ち上げの前に設計します。
* **鍵を引退させ、指令を安全に止める**: 衛星を引退させるときは、NIST SP 800-88 第2版のデータ消去の原則に沿って暗号の鍵を失効させて破棄し、廃棄のための軌道変更が終わったら受信機を無効にします。
* **不活性化して確かめる**: バッテリーを放電し、推進剤を放出するか使い切り、独立した追跡によって衛星が廃棄の経路にあることを確かめ、規制当局と協力先のために記録を残します。

### 3. 廃棄における自動化と人の責任
衛星がいつ役目を終えるかを誰が決めるか:

* **AIは効率的な廃棄を計画できる**: 自動のツールは、ほかの衛星や地上の人々へのリスクを最小にする軌道離脱の計画を計算し、大きな衛星群にわたって不活性化の手順を割り振れます。
* **廃棄の仕組みを悪用させてはならない**: 廃棄の計画を操る攻撃者は、健全な衛星を早すぎる時期に軌道から外させるかもしれません。またNIST AI 100-2e2025が警告するように、AIの計画モデルは誤らされ得ます。そのため、廃棄の指令には、ほかの重要な指令と同じ保護を与えます。
* **引退の規則（提案）**: 自動のシステムは、引退と廃棄の計画を提案してかまいません。しかし、最終的な引退、鍵の破棄、軌道離脱の手順の開始には、有資格のミッション責任者と2人目の確認者の承認を必須とし、記録は規制当局の求めに応じて共有します。

### 4. 星への道の管理者
長期的な責任と共有される約束:

* **持続可能性には専任の人が必要**: 何年にもわたって安全な廃棄を計画し実行するには、自動のシステムだけでなく、長期的な責任を担う技術者、ミッションの管理者、セキュリティの専門家が必要です。
* **約束が責任を広く分かち合う**: ゼロデブリ憲章に政府、企業、さまざまな組織が幅広く参加していることは、軌道を使える状態に保つことが、少数ではなく多くの人に共有される仕事であることを示しています。
* **CISSPはライフサイクル全体を扱う**: CISSPのドメイン1はガバナンスを、ドメイン7は引退までの運用を扱い、廃棄を明確な説明責任を伴うセキュリティの手順として扱う助けになります。

### 5. 結論
衛星の最後の行動は、最初の行動と同じくらい大切です。動く無線機、有効な鍵、蓄えられたエネルギーを持ったまま放置された宇宙機は、乗っ取りの標的にも、宇宙ごみの源にもなり得るからです。

最初から計画された廃棄、安全に引退させた鍵、取り除かれた蓄えのエネルギー、守られた範囲の中で計画するAI、そして一つ一つの引退を承認する説明責任のある人々が、後に続く人々のために星への道を開いたままにします。
