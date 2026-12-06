# Space Cyber Defense SCD-004-4

## The Quarantine Protocol — Isolating Compromised Satellites While Preserving Evidence, Service, and the Path Back to Health

### Summary Digest
When a satellite is confirmed or strongly suspected to be compromised, the fleet must stop the problem from spreading without destroying the evidence needed to understand it or abandoning the customers who depend on that satellite, much as a hospital isolates a patient while still caring for them.

This paper applies CISSP Domains 3 and 7 to quarantine in a constellation, describing graded levels of isolation, how traffic is rerouted around a quarantined node, how evidence is preserved, and why release from quarantine is a decision for qualified people.

---
### 1. Why Isolation Must Be Careful
Stopping Spread Without Causing New Harm:

* **Compromise Can Spread Through Trust**: A satellite that shares keys, software updates, or routing information with its neighbors can pass an infection along, so isolation must cut these paths quickly.
* **Too Much Isolation Becomes Self-Inflicted Denial of Service**: Cutting off a satellite entirely may leave a region without coverage or strand data in transit, so the isolation level should match the level of risk.
* **Evidence Disappears If Systems Are Wiped Too Soon**: Immediately resetting a compromised satellite may remove the logs and memory traces that reveal how the attack happened and whether other satellites are affected.

### 2. Graded Levels of Quarantine
Proportionate Isolation and Rerouting:

* **Level 1, Restricted Trust**: The satellite continues serving users, but its warnings and routing updates are no longer trusted by neighbors, and its keys for sensitive functions are suspended.
* **Level 2, Traffic Bypass**: Neighboring satellites and ground stations route customer traffic around the node, which still receives commands from the ground on a protected channel for investigation.
* **Level 3, Full Isolation**: The satellite is limited to a minimal safe mode with command reception only from authenticated ground stations, preserving power and memory for forensic analysis before recovery.

### 3. Automation, Evidence, and Human Release
Who Decides Entry, Holding, and Exit:

* **Automatic Entry to Lower Levels**: Fleet systems may move a node to Level 1 automatically when strong indicators appear, a reversible step that limits harm while evidence is gathered.
* **Preserve Before Restoring**: Before any reset or software reversion, logs, memory snapshots, and configuration are copied to a secure location, as ESA restored OPS-SAT to a safe software state only after its controlled exercise had been observed and recorded.
* **Proposed Quarantine Rule**: Moving a satellite to Level 2 or 3, wiping its software, and releasing it back into full service each require approval from a qualified incident lead, and release requires evidence that the cause has been removed and that the satellite's keys have been replaced.

### 4. Incident Teams as the Fleet's Caregivers
Responsibility, Skill, and Continuity:

* **Quarantine Decisions Require Judgment**: Balancing customer impact, evidence preservation, and the risk of spread is a judgment that depends on experience with the mission and its users, not only on automated scores.
* **Many Trained Responders Keep Service Running**: Incidents can last days, so organizations need enough trained responders to rotate shifts, a reason to invest in teams rather than reduce them in favor of automation.
* **CISSP Guides Containment and Recovery**: CISSP Domain 7 covers incident response, including containment, evidence handling, and recovery, giving responders a shared structure for quarantine decisions.

### 5. Conclusion
Quarantine protects the fleet only when it is proportionate, preserves evidence, and keeps service flowing around the affected satellite whenever possible.

Graded isolation levels, automatic first steps that can be reversed, evidence preservation before recovery, and human approval for release allow the swarm to contain an intruder and bring the satellite safely back to health.

---
# 宇宙サイバー防衛 SCD-004-4

## 隔離の手順 — 証拠、サービス、そして回復への道を保ちながら侵害された衛星を隔離する

### サマリー・ダイジェスト
衛星が侵害されたと確認されたり、強く疑われたりしたとき、衛星群は問題が広がるのを止めなければなりません。同時に、何が起きたかを理解するのに必要な証拠を壊したり、その衛星に頼る利用者を見捨てたりしてはなりません。病院が患者を隔離しながらも、その患者の治療を続けるのと同じです。

本論文はCISSPのドメイン3と7を衛星群の隔離に適用し、段階的な隔離の水準、隔離されたノードを避けて通信を迂回させる方法、証拠の保全の方法を説明します。そして、隔離を解く判断は有資格の人が行うべき理由を示します。

---
### 1. 隔離を慎重に行わなければならない理由
新たな害を生まずに広がりを止める:

* **侵害は信頼を通じて広がり得る**: 鍵、ソフトウェアの更新、経路の情報を近くの衛星と共有している衛星は、感染を次へ渡してしまうことがあります。そのため隔離は、これらの経路を素早く断たなければなりません。
* **隔離しすぎると自分で招くサービス停止になる**: 衛星を完全に切り離すと、ある地域が通信の空白になったり、送信中のデータが行き場を失ったりします。隔離の水準はリスクの大きさに合わせるべきです。
* **早く消去しすぎると証拠が消える**: 侵害された衛星をすぐに初期化すると、攻撃がどう起きたのか、ほかの衛星も影響を受けているのかを明らかにするログやメモリーの痕跡が消えてしまうことがあります。

### 2. 隔離の段階
釣り合いのとれた隔離と迂回:

* **段階1、信頼の制限**: 衛星は利用者へのサービスを続けますが、その警告や経路の更新は近くの衛星から信頼されなくなり、重要な機能のための鍵は一時停止されます。
* **段階2、通信の迂回**: 近くの衛星と地上局は、利用者の通信をそのノードを避けて送ります。そのノードは、調査のために、守られた回線で地上からの指令を受け続けます。
* **段階3、完全な隔離**: 衛星は、認証された地上局からの指令だけを受ける最小限のセーフモードに制限され、復旧の前に証拠を分析できるよう電力とメモリーを保ちます。

### 3. 自動化、証拠、そして人による解除
隔離の開始、維持、解除を誰が決めるか:

* **低い段階へは自動で入る**: 強い兆候が現れたとき、衛星群のシステムはノードを自動で段階1に移してかまいません。証拠を集める間の被害を小さくする、元に戻せる措置です。
* **元に戻す前に保全する**: 初期化やソフトウェアを元に戻す前に、ログ、メモリーの写し、設定を安全な場所に複製します。ESAがOPS-SATを安全なソフトウェアの状態に戻したのも、管理された演習が観察され、記録された後のことでした。
* **隔離の規則（提案）**: 衛星を段階2や3に移すこと、そのソフトウェアを消去すること、全面的なサービスに戻すことには、それぞれ有資格のインシデント責任者の承認を必須とします。解除には、原因が取り除かれたことと、衛星の鍵が交換されたことの証拠を必須とします。

### 4. 衛星群の看護役としてのインシデント対応チーム
責任、技能、および継続性:

* **隔離の判断には判断力が要る**: 利用者への影響、証拠の保全、広がるリスクの釣り合いをとることは、自動のスコアだけでなく、ミッションと利用者についての経験に頼る判断です。
* **訓練された多くの対応者がサービスを動かし続ける**: インシデントは何日も続くことがあるため、組織には交代勤務を回せるだけの訓練された対応者が必要です。自動化を理由にチームを減らすのではなく、チームに投資すべき理由です。
* **CISSPが封じ込めと復旧を導く**: CISSPのドメイン7は、封じ込め、証拠の取り扱い、復旧を含むインシデント対応を扱い、対応者に隔離の判断のための共通の枠組みを与えます。

### 5. 結論
隔離が衛星群を守るのは、それが釣り合いがとれていて、証拠を保ち、できるかぎり影響を受けた衛星を避けてサービスを流し続けるときだけです。

段階的な隔離の水準、元に戻せる自動の初動、復旧前の証拠の保全、そして解除への人の承認によって、群れは侵入者を封じ込め、衛星を安全に健やかな状態へ戻すことができます。
