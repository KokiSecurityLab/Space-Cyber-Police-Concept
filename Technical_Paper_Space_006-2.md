# Space Cyber Defense SCD-006-2

## The UPS as a Shield — Power Resilience for Orbital Compute, Brownout Attacks, and Protecting Processors From Electrical Manipulation

### Summary Digest
On Earth, data centers use uninterruptible power supplies to ride through outages; in orbit, batteries play that role through every passage into Earth's shadow, and for compute-heavy satellites such as Google's Suncatcher prototype, whose solar panels are rated at about one kilowatt, power management is inseparable from computing.

This paper applies CISSP Domains 3 and 7 to power resilience for orbital compute, examining how power disruptions and deliberate electrical manipulation can corrupt or disable processors, and how independent power protection, workload scheduling, and human control over power policy keep the computing payload safe.

---
### 1. Power Problems as Compute Problems
How Electrical Conditions Affect Processing:

* **Brownouts Corrupt Work in Progress**: If voltage drops below safe levels during heavy computation, processors can produce wrong results or crash, corrupting AI training runs and stored data.
* **Electrical Glitches Can Bypass Security**: Research on Earth has shown that carefully timed voltage glitches can make processors skip instructions, including security checks, so power control is part of the attack surface.
* **Energy Budgets Change With Every Orbit**: Satellites pass through sunlight and shadow, and a schedule that ignores this rhythm can drain batteries during heavy workloads at the wrong time.

### 2. Building a Power Shield for Compute
Isolation, Buffering, and Monitoring:

* **Independent Power Regulation for Processors**: Compute boards receive power through dedicated regulators that maintain clean, stable voltage and shut down safely if conditions leave the safe range.
* **Battery Reserves for Graceful Shutdown**: A protected reserve of energy ensures that compute workloads can always checkpoint their state and stop safely before power is lost.
* **Monitor Power for Signs of Tampering**: Sudden voltage fluctuations, unexplained current spikes, or regulator changes that do not match commands are logged and investigated as possible attacks.

### 3. Scheduling With AI, Governing With People
Efficient Workloads Without Unsafe Power Policies:

* **AI Can Match Work to Energy**: Scheduling models can run heavy AI workloads in sunlight, pause them before eclipse, and spread work across satellites to keep batteries healthy.
* **Schedulers Can Be Manipulated**: False predictions of sunlight or battery health could lead a scheduler to overload the power system, the evasion risks described in NIST AI 100-2e2025, so schedules are checked against hard power limits before execution.
* **Proposed Power Policy Rule**: AI may schedule workloads within approved power limits, but raising those limits, disabling brownout protection, or changing regulator settings requires approval by a qualified power engineer and a security reviewer.

### 4. Power Engineers as Part of the Security Team
Shared Responsibility and Career Growth:

* **Power Knowledge Prevents Hidden Attacks**: Engineers who understand regulators and batteries can recognize when an electrical event is suspicious, knowledge that security analysts alone may not have.
* **Joint Teams Grow Better Defenders**: Bringing power engineers and security professionals together in reviews and exercises builds broader skills and creates career paths for both, rather than leaving power security to automated tools.
* **CISSP Links Engineering and Operations**: CISSP Domain 3 covers secure engineering of hardware and Domain 7 covers monitoring and incident response, supporting a unified approach to power security.

### 5. Conclusion
For orbital compute, power is not only a utility but a security boundary, because brownouts and electrical manipulation can corrupt results and bypass protections.

Independent regulation, protected reserves, power monitoring, AI scheduling within hard limits, and qualified people who govern power policy turn the satellite's energy system into a shield for its computing core.

---
# 宇宙サイバー防衛 SCD-006-2

## 盾としての無停電電源 — 軌道上の計算の電力の回復力、電圧低下攻撃、およびプロセッサーを電気的な操作から守る

### サマリー・ダイジェスト
地上のデータセンターは、停電を乗り切るために無停電電源装置（UPS）を使います。軌道上では、地球の影に入るたびにバッテリーがその役目を果たします。太陽電池パネルが約1キロワットのGoogleのSuncatcher試作機のように計算の多い衛星では、電力の管理と計算は切り離せません。

本論文はCISSPのドメイン3と7を軌道上の計算の電力の回復力に適用し、電力の乱れや意図的な電気的操作がプロセッサーを壊したり止めたりする仕組みを調べます。そして、独立した電力の保護、処理の割り振り、電力の方針への人の管理が、計算のペイロードをどう守るかを示します。

---
### 1. 電力の問題は計算の問題
電気の状態が処理に与える影響:

* **電圧低下は進行中の作業を壊す**: 重い計算の最中に電圧が安全な水準を下回ると、プロセッサーは誤った結果を出したり止まったりし、AIの学習やデータを壊すことがあります。
* **電気の乱れはセキュリティを素通りさせ得る**: 地上での研究は、タイミングを合わせた電圧の乱れがプロセッサーに命令を飛ばさせ、セキュリティの確認まで飛ばさせ得ることを示しています。そのため、電力の制御は攻撃面の一部です。
* **エネルギーの予算は周回ごとに変わる**: 衛星は日なたと影を通り過ぎます。このリズムを無視した計画は、悪いタイミングで重い処理を動かし、バッテリーを使い果たしかねません。

### 2. 計算のための電力の盾を作る
分離、蓄え、および監視:

* **プロセッサーのための独立した電力調整**: 計算基板には専用の電圧調整器を通して電力を送り、きれいで安定した電圧を保ち、状態が安全な範囲を外れたら安全に停止します。
* **安全な停止のためのバッテリーの蓄え**: 守られたエネルギーの蓄えによって、計算の処理は電力を失う前に、いつでも状態を保存して安全に止まれます。
* **改ざんの兆しを電力から見張る**: 急な電圧の揺れ、説明のつかない電流の急増、指令と合わない調整器の変更は記録し、攻撃の可能性として調べます。

### 3. 割り振りはAIで、統治は人で
危険な電力方針なしに効率よく処理する:

* **AIは仕事をエネルギーに合わせられる**: 割り振りのモデルは、重いAIの処理を日なたで動かし、影に入る前に止め、仕事を複数の衛星に分散してバッテリーを健やかに保てます。
* **割り振りは操作され得る**: 日照やバッテリーの状態についての偽の予測は、割り振りに電力系統を過負荷にさせるかもしれません。これはNIST AI 100-2e2025が示す回避のリスクです。そのため、実行する前に計画を固い電力の上限と照らし合わせます。
* **電力方針の規則（提案）**: AIは承認された電力の上限の範囲内で処理を割り振ってかまいません。しかし、その上限を引き上げること、電圧低下の保護を無効にすること、調整器の設定を変えることには、有資格の電力技術者とセキュリティの確認者の承認を必須とします。

### 4. セキュリティチームの一員としての電力技術者
共有される責任とキャリアの成長:

* **電力の知識が隠れた攻撃を防ぐ**: 電圧調整器とバッテリーを理解する技術者は、電気的な出来事が疑わしいときに気づけます。それは、セキュリティの分析担当者だけでは持っていないかもしれない知識です。
* **合同チームがよりよい防御者を育てる**: 電力技術者とセキュリティの専門家を確認作業や演習で一緒にすれば、より幅広い技能が育ち、電力のセキュリティを自動化ツールに任せるのではなく、双方にキャリアの道が開けます。
* **CISSPが設計と運用を結ぶ**: CISSPのドメイン3はハードウェアの安全な設計を、ドメイン7は監視とインシデント対応を扱い、電力のセキュリティへの一体的な取り組みを支えます。

### 5. 結論
軌道上の計算にとって、電力はただの設備ではなく、セキュリティの境界です。電圧低下や電気的な操作は、結果を壊し、保護を素通りさせ得るからです。

独立した電力調整、守られた蓄え、電力の監視、固い上限の中で割り振るAI、そして電力の方針を統治する有資格の人々が、衛星のエネルギーシステムを、計算の中核を守る盾に変えます。
