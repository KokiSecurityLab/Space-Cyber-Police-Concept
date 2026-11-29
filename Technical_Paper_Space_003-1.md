# Koki's Technical Paper — Space Cyber Defense Series SCD-003-1

## Energy as the Breath of Life — Securing Satellite Power Subsystems, Battery Management, and Energy-Aware AI Workloads

### Summary Digest
A satellite lives on the energy it collects: Google's Project Suncatcher proposes solar-powered satellites carrying TPUs in a dawn-dusk sun-synchronous orbit to harvest near-constant sunlight, and every planned orbital AI cluster will depend on solar arrays, batteries, and power controllers that are also software-controlled.

This paper applies CISSP Domains 3 and 7 to the power subsystem, showing how manipulated power commands or AI workloads can drain or damage a spacecraft, and it proposes protected power limits, monitored energy budgets, and human approval for any action that could leave a satellite without power.

---
### 1. Power as an Attack Surface
How Energy Systems Can Be Turned Against the Mission:

* **Software Steers the Energy Flow**: Array pointing, battery charging, and load switching are controlled by flight software, so a command that points the arrays away from the Sun or disables charging can starve a satellite of power within a few orbits.
* **Batteries Can Be Physically Harmed**: Repeated deep discharge or overcharging shortens battery life or causes failure, which means an attacker does not need to destroy hardware directly but only needs to push the battery outside its safe operating range.
* **AI Workloads Add a New Energy Demand**: Orbital AI processors draw large and variable power, so a hijacked or runaway workload can consume the energy reserved for communication, heating, and attitude control.

### 2. Protecting the Energy Budget
Hardware Limits, Separate Control, and Monitoring:

* **Protection Circuits Outside Software Control**: Battery protection and minimum-charge thresholds are enforced in independent hardware, so no command can discharge the battery below the level needed to recover the spacecraft.
* **Priority Loads Are Always Reserved**: Command reception, thermal control, and attitude control have a guaranteed share of power, and payload or AI workloads are shed automatically before these essential loads are affected.
* **Energy Telemetry Watched for Anomalies**: Battery state of charge, array current, and load profiles are compared with expected values for each orbit, and an unexplained drop is treated as a possible attack as well as a possible fault.

### 3. AI Optimization With Human Limits
Efficient Energy Use Without Unsafe Autonomy:

* **AI Schedules Power Efficiently**: AI can plan when to run heavy workloads, charge batteries, and point arrays to maximize the useful work done per orbit, especially when hundreds of satellites share one plan.
* **Models Must Not Be Tricked Into Unsafe Plans**: Inputs such as predicted sunlight or temperature could be manipulated to push an AI scheduler toward unsafe settings, so its outputs are checked against fixed safety rules before execution, consistent with the evasion risks described in NIST AI 100-2e2025.
* **Proposed Power Safety Rule**: AI may adjust loads within preapproved limits, but disabling battery charging, overriding protection thresholds, or turning off a power bus requires approval from a qualified operator, with the reason recorded.

### 4. People Who Understand Power and Security
Engineers, Operators, and Shared Knowledge:

* **Power Engineers Are Security Partners**: Engineers who design batteries and power controllers know which commands can cause damage, and their knowledge must be part of threat modeling, not an afterthought.
* **Training Builds Many Capable Operators**: Teaching operators to recognize energy-based attacks spreads this knowledge across shifts and teams, avoiding dependence on a few specialists or on automated tools alone.
* **CISSP Links Safety and Security**: CISSP Domain 3 covers secure engineering and Domain 7 covers operations, giving power engineers and security teams a common framework for protecting energy systems.

### 5. Conclusion
Energy is the first dependency of every spacecraft, and power subsystems controlled by software can be manipulated to starve or damage a satellite without touching its data.

Protected hardware limits, reserved energy for essential functions, AI scheduling checked against safety rules, and human approval for risky power actions keep the breath of life flowing to orbital systems.

---
# テクニカルペーパー 宇宙サイバー防衛シリーズ SCD-003-1

## 命の呼吸としてのエネルギー — 衛星の電力サブシステム、バッテリー管理、およびエネルギーを考慮したAI処理の保護

### サマリー・ダイジェスト
衛星は集めたエネルギーで生きています。GoogleのProject Suncatcherは、TPUを積んだ太陽電池駆動の衛星を、ほぼ常に日光を受けられる「明け方・夕方の太陽同期軌道」で運用することを提案しています。計画中のどの軌道上のAIクラスタも、ソフトウェアで制御される太陽電池パネル、バッテリー、電力制御装置に頼ることになります。

本論文はCISSPのドメイン3と7を電力サブシステムに適用し、操作された電力の指令やAIの処理が宇宙機の電力を奪い、壊し得ることを示します。そして、守られた電力の限界、監視されたエネルギーの予算、そして衛星を電力切れに追い込み得る操作への人の承認を提案します。

---
### 1. 攻撃面としての電力
エネルギーシステムがミッションに牙をむく仕組み:

* **エネルギーの流れを動かすのはソフトウェア**: 太陽電池パネルの向き、バッテリーの充電、負荷の切り替えは飛行ソフトウェアが制御します。パネルを太陽から背けたり、充電を止めたりする指令は、数周回のうちに衛星を電力不足に陥らせます。
* **バッテリーは物理的に傷つけられる**: 深い放電や過充電を繰り返すと、バッテリーの寿命が縮み、故障することがあります。攻撃者は機器を直接壊す必要はなく、バッテリーを安全な範囲の外へ追いやるだけでよいのです。
* **AIの処理が新たな電力需要を生む**: 軌道上のAIプロセッサーは大きく変動する電力を使います。乗っ取られた処理や暴走した処理は、通信、保温、姿勢制御のために確保されたエネルギーまで使い果たしかねません。

### 2. エネルギーの予算を守る
ハードウェアの限界、制御の分離、および監視:

* **ソフトウェアの外にある保護回路**: バッテリーの保護と最低充電量のしきい値は独立したハードウェアで守ります。どんな指令でも、宇宙機を復旧させるのに必要な水準を下回るまでバッテリーを放電させることはできません。
* **優先する負荷は常に確保する**: 指令の受信、温度管理、姿勢制御には電力の取り分を保証し、これらの欠かせない負荷に影響が出る前に、ペイロードやAIの処理を自動的に切り離します。
* **エネルギーのテレメトリで異常を見張る**: バッテリーの充電量、太陽電池の電流、負荷の変化を周回ごとの予測値と比べます。説明のつかない低下は、故障の可能性と同時に、攻撃の可能性としても扱います。

### 3. 人の限界のもとでのAIによる最適化
危険な自律なしに、効率よくエネルギーを使う:

* **AIが電力を効率よく割り振る**: AIは、重い処理をいつ動かし、いつバッテリーを充電し、パネルをどこへ向けるかを計画し、周回ごとの有効な仕事量を最大にできます。何百もの衛星が1つの計画を共有するときにはとくに役立ちます。
* **モデルをだまして危険な計画を立てさせない**: 予測される日照や温度などの入力が操作されると、AIの計画が危険な設定へと誘導される恐れがあります。そのため、NIST AI 100-2e2025が示す回避攻撃の危険を踏まえ、AIの出力は実行する前に固定の安全規則と照らし合わせます。
* **電力の安全規則（提案）**: AIは事前に承認された範囲内で負荷を調整してかまいません。しかし、バッテリーの充電を止めること、保護のしきい値を上書きすること、電力系統を切ることには、有資格の運用者の承認と理由の記録を必須とします。

### 4. 電力とセキュリティを理解する人々
技術者、運用者、および共有される知識:

* **電力の技術者はセキュリティの仲間**: バッテリーや電力制御装置を設計する技術者は、どの指令が損傷を起こし得るかを知っています。その知識は、後回しではなく、脅威モデリングの一部にしなければなりません。
* **訓練が多くの有能な運用者を育てる**: エネルギーを狙う攻撃を見分けられるよう運用者を教育すれば、その知識が交代勤務やチーム全体に広がり、少数の専門家や自動化ツールだけに頼らずに済みます。
* **CISSPが安全とセキュリティを結ぶ**: CISSPのドメイン3は安全な設計を、ドメイン7は運用を扱います。それにより、電力の技術者とセキュリティチームは、エネルギーシステムを守るための共通の枠組みを持てます。

### 5. 結論
エネルギーはあらゆる宇宙機の最初の依存先であり、ソフトウェアで制御される電力サブシステムは、データに触れることなく衛星を電力不足に陥らせたり、傷つけたりするよう操作され得ます。

守られたハードウェアの限界、欠かせない機能のための確保されたエネルギー、安全規則で確かめられるAIの計画、そして危険な電力操作への人の承認が、軌道上のシステムに命の呼吸を送り続けます。
