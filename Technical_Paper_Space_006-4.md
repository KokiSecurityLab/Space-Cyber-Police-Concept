# Space Cyber Defense SCD-006-4

## Graceful Degradation — Keeping Essential Services Running When Parts of an Orbital Data Center Fail or Are Compromised

### Summary Digest
A satellite that marked a year in orbit while still operating an NVIDIA H100 GPU, as Starcloud-1 did in 2026, shows that orbital computers can keep working, but every orbital data center will eventually lose processors, memory, power capacity, or links to failure or attack, and the question is how it behaves when that happens.

This paper applies CISSP Domains 1 and 7 to graceful degradation, the design approach that keeps the most important services running at reduced capacity instead of failing completely, and it explains how priorities are set in advance by people, how automation sheds load safely, and why restoring full service is a human decision.

---
### 1. Failure Is Certain, Collapse Is Not
Why Degradation Must Be Planned:

* **Components Will Be Lost**: Radiation, wear, and attacks will eventually disable parts of any orbital compute system, and no technician can replace them.
* **All-or-Nothing Designs Fail Badly**: A system that stops entirely when one part fails leaves customers without service and makes the platform an easy denial-of-service target.
* **Attackers Exploit Poor Degradation**: If losing one node forces the system into an insecure fallback, such as disabling encryption to save power, attackers can cause failures deliberately to weaken defenses.

### 2. Designing for Reduced but Safe Operation
Priorities, Isolation, and Secure Fallbacks:

* **Tiered Service Priorities**: Workloads are classified in advance, for example, safety and command functions first, critical customer services second, and research or batch jobs last, so the system knows what to keep when capacity shrinks.
* **Isolate Failed or Suspect Nodes**: When a processor or board behaves abnormally, it is removed from service and its workloads move to healthy nodes, preventing a single fault or compromise from spreading.
* **Never Degrade Security First**: Encryption, authentication, and logging are protected as essential services, so the system sheds performance and convenience before it sheds security.

### 3. Automated Load Shedding, Human Restoration
Who Decides What Stays Running:

* **Automation Responds in Seconds**: When capacity drops, automated controllers shed lower-priority workloads and reroute tasks according to the preset tiers, faster than any operator could.
* **Priority Logic Can Be Abused**: An attacker who manipulates load measurements or the AI that predicts capacity could trick the system into dropping important services, risks described in NIST AI 100-2e2025, so shedding decisions are checked against independent measurements.
* **Proposed Degradation Rule**: Automated systems may shed load according to preapproved priority tiers, but changing those tiers, returning an isolated node to service, or restoring full operation after an incident requires approval by a qualified operations lead.

### 4. Operators Who Plan for Hard Times
Planning, Practice, and Shared Responsibility:

* **Priorities Reflect Human Values**: Deciding which services matter most during a crisis involves customers, safety, and ethics, choices that belong to accountable people rather than algorithms.
* **Exercises Build Confidence**: Teams that regularly practice degraded operations learn where plans fail and grow skills across many staff, rather than relying on a few experts when real failures happen.
* **CISSP Connects Degradation to Business Continuity**: CISSP Domain 1 covers business continuity planning and Domain 7 covers recovery operations, giving teams a framework for designing and testing graceful degradation.

### 5. Conclusion
Every orbital data center will lose parts of itself over time, so the design must ensure that it bends without breaking and never gives up security to save capacity.

Preset service priorities, isolation of failed nodes, protected security functions, automated load shedding checked against independent data, and qualified people who decide when to restore full service let orbital compute degrade gracefully and recover with confidence.

---
# 宇宙サイバー防衛 SCD-006-4

## しなやかな縮退 — 軌道上のデータセンターの一部が壊れたり侵害されたりしても、欠かせないサービスを動かし続ける

### サマリー・ダイジェスト
Starcloud-1は2026年、NVIDIAのH100 GPUを動かしたまま軌道上で1年を迎えました。軌道上のコンピューターが動き続けられることを示しています。しかし、どの軌道上のデータセンターも、いずれは故障や攻撃によって、プロセッサー、メモリー、電力の容量、通信回線を失います。問題は、そのときにどうふるまうかです。

本論文はCISSPのドメイン1と7を「しなやかな縮退」に適用します。これは、完全に止まる代わりに、能力を落としながらも最も大切なサービスを動かし続ける設計の考え方です。優先順位を前もって人がどう決めるか、自動化がどう安全に負荷を減らすかを説明し、完全なサービスに戻すことが人の判断である理由を示します。

---
### 1. 故障は確実、崩壊はそうではない
縮退を計画しなければならない理由:

* **部品は必ず失われる**: 放射線、摩耗、攻撃によって、どの軌道上の計算システムもいずれ一部が動かなくなり、技術者がそれを交換することはできません。
* **全部か無かの設計はひどい壊れ方をする**: 1つの部品が壊れると全体が止まるシステムは、利用者をサービスのない状態に置き、基盤をサービス妨害の格好の標的にします。
* **攻撃者は下手な縮退を突く**: 1つのノードを失うことで、電力を節約するために暗号化を止めるといった安全でない代替動作に追い込まれるなら、攻撃者はわざと故障を起こして防御を弱められます。

### 2. 能力は落ちても安全な運用のための設計
優先順位、隔離、および安全な代替動作:

* **段階的なサービスの優先順位**: 処理を前もって分類します。たとえば、安全と指令の機能を最優先、重要な利用者向けのサービスを次、研究やまとめて行う処理を最後とします。そうすれば、能力が減ったときに何を残すべきかをシステムが知っています。
* **壊れた、または疑わしいノードを隔離する**: プロセッサーや基板が異常にふるまったら、それをサービスから外し、その処理を健全なノードへ移します。1つの故障や侵害が広がるのを防ぐためです。
* **セキュリティを最初に削らない**: 暗号化、認証、記録は欠かせないサービスとして守ります。システムは、セキュリティを削る前に、性能と便利さを削ります。

### 3. 自動の負荷の切り離しと、人による復旧
何を動かし続けるかを誰が決めるか:

* **自動化は数秒で対応する**: 能力が落ちたとき、自動の制御装置は、事前に決めた段階に従って優先度の低い処理を切り離し、仕事の経路を変えます。どんな運用者よりも速く対応できます。
* **優先順位の仕組みは悪用され得る**: 負荷の測定値や、能力を予測するAIを操る攻撃者は、システムをだまして重要なサービスを捨てさせるかもしれません。これはNIST AI 100-2e2025が示すリスクです。そのため、切り離しの判断は独立した測定と照らし合わせます。
* **縮退の規則（提案）**: 自動のシステムは、事前に承認された優先順位の段階に従って負荷を切り離してかまいません。しかし、その段階を変えること、隔離したノードをサービスに戻すこと、インシデントの後に完全な運用へ戻すことには、有資格の運用責任者の承認を必須とします。

### 4. 苦しいときに備える運用者
計画、練習、および共有される責任:

* **優先順位は人の価値観を映す**: 危機の中でどのサービスが最も大切かを決めることには、利用者、安全、倫理が関わります。これは、アルゴリズムではなく、説明責任を負う人が行う選択です。
* **演習が自信を育てる**: 縮退した運用を定期的に練習するチームは、計画のどこがうまくいかないかを学び、本当の故障が起きたときに少数の専門家に頼るのではなく、多くの人員の技能を育てます。
* **CISSPが縮退を事業継続につなげる**: CISSPのドメイン1は事業継続の計画を、ドメイン7は復旧の運用を扱い、しなやかな縮退を設計し試験するための枠組みをチームに与えます。

### 5. 結論
どの軌道上のデータセンターも、時とともに自らの一部を失います。そのため設計は、折れずにしなることと、能力を守るためにセキュリティを手放さないことを保証しなければなりません。

前もって決めたサービスの優先順位、壊れたノードの隔離、守られたセキュリティの機能、独立したデータと照らし合わせる自動の負荷の切り離し、そして完全なサービスに戻す時期を決める有資格の人々が、軌道上の計算をしなやかに縮退させ、自信をもって回復させます。
