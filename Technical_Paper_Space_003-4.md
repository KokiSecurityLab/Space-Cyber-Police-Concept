# Koki's Technical Paper — Space Cyber Defense Series SCD-003-4

## Monitoring the Robotic Pulse — Behavioral Monitoring of Actuators, Physical Plausibility Checks, and Human Judgment on Machine Motion

### Summary Digest
A robot can follow every rule and still be misused, because a perfectly authenticated command can make an arm move too fast, a thruster fire too long, or a reaction wheel spin toward its limit, and in space there is often no technician nearby to stop it.

This paper applies CISSP Domain 7 to the monitoring of actuators such as robotic arms, thrusters, and reaction wheels, using physical measurements as evidence of intent, AI to learn normal motion, and qualified people to decide whether unusual motion is a fault, an attack, or a legitimate new task.

---
### 1. The Paradox of the Perfect Command
Why Valid Commands Can Still Cause Harm:

* **Correct Format, Harmful Effect**: A command can pass every authentication and format check yet still be dangerous if its timing, duration, or combination with other commands produces unsafe motion.
* **Physical Effects Reveal Intent**: Motor current, joint torque, wheel speed, and thruster temperature show what the machine is actually doing, which may differ from what the command log claims.
* **Slow Sabotage Is Hard to See**: An attacker may cause small, repeated stresses that wear out bearings or waste propellant over weeks, damage that no single command would reveal.

### 2. Reading the Machine's Behavior
Baselines, Plausibility, and Wear Tracking:

* **Learn Normal Motion Profiles**: Each actuator has typical patterns of speed, force, and duration for routine tasks, and these profiles form the baseline against which new motion is compared.
* **Check Physical Plausibility**: If telemetry shows motion that does not match the commanded task, such as an arm moving when no arm command was sent, the mismatch is treated as a high-priority alert.
* **Track Cumulative Wear**: Monitoring total thruster firing time, wheel speed cycles, and arm load hours reveals slow sabotage and helps operators plan maintenance before failure.

### 3. AI Watches, People Interpret
Detection Support and Accountable Response:

* **AI Learns Subtle Patterns**: Models can spot gradual drifts in torque or vibration that a person scanning dashboards would miss, especially across many robots and satellites.
* **Monitoring Models Can Be Fooled**: If attackers learn what the model considers normal, they can design harmful motion that looks ordinary, so models are combined with fixed physical limits that no learning can loosen, following the evasion risks in NIST AI 100-2e2025.
* **Proposed Motion Review Rule**: AI may pause an actuator that exceeds a hard limit, but deciding to resume, to disable an actuator, or to classify an event as an attack requires a qualified operator who reviews the telemetry and the command history.

### 4. People Who Understand Machines
Robotics Expertise and Shared Vigilance:

* **Machine Knowledge Is Human Knowledge**: Engineers who know how a joint should sound in its vibration data or how a thruster heats during a burn provide context that AI models cannot learn from data alone.
* **Spread the Skill Across Teams**: Training operators, maintenance planners, and security analysts to read actuator telemetry together builds a broad base of capable defenders rather than a single expert or an unattended algorithm.
* **CISSP Supports Monitoring Programs**: CISSP Domain 7 covers logging, monitoring, and investigation, helping teams design monitoring that treats physical telemetry as security evidence.

### 5. Conclusion
In robotic systems, authentication proves who sent a command, but only behavior shows what the machine is really doing, so actuator telemetry must be monitored as carefully as network traffic.

AI that learns normal motion, fixed physical limits that cannot be learned away, and qualified people who interpret unusual behavior together keep the robotic pulse steady and safe.

---
# テクニカルペーパー 宇宙サイバー防衛シリーズ SCD-003-4

## ロボットの鼓動を監視する — アクチュエーターの挙動監視、物理的なもっともらしさの確認、および機械の動きに対する人の判断

### サマリー・ダイジェスト
ロボットは、すべての規則に従っていても悪用され得ます。完全に認証された指令でも、アームを速く動かしすぎたり、推進器を長く噴射しすぎたり、リアクションホイールを限界近くまで回したりできるからです。そして宇宙では、それを止める技術者がそばにいないことがほとんどです。

本論文はCISSPのドメイン7を、ロボットアーム、推進器、リアクションホイールといったアクチュエーターの監視に適用します。物理的な測定値を意図の証拠として使い、AIで通常の動きを学び、普段と違う動きが故障か、攻撃か、正当な新しい作業かを有資格の人が判断します。

---
### 1. 完璧な指令のパラドックス
有効な指令でも害を生む理由:

* **形式は正しく、結果は有害**: 指令がすべての認証と形式の確認を通っても、そのタイミング、長さ、ほかの指令との組み合わせが危険な動きを生むことがあります。
* **物理的な結果が意図を示す**: モーターの電流、関節のトルク、ホイールの回転数、推進器の温度は、機械が実際に何をしているかを示します。それは指令の記録が示す内容と違うことがあります。
* **ゆっくりした妨害は見えにくい**: 攻撃者は、小さな負荷を繰り返し与えて、何週間もかけて軸受を摩耗させたり推進剤を浪費させたりすることがあります。1つ1つの指令からは見えない損傷です。

### 2. 機械のふるまいを読む
ベースライン、もっともらしさ、および摩耗の追跡:

* **通常の動きの特徴を学ぶ**: アクチュエーターごとに、日常の作業での速さ、力、時間の典型的なパターンがあります。これがベースラインとなり、新しい動きと比べる基準になります。
* **物理的なもっともらしさを確かめる**: アームの指令が送られていないのにアームが動いているなど、テレメトリが示す動きが指令された作業と合わないときは、優先度の高い警報として扱います。
* **累積の摩耗を追う**: 推進器の総噴射時間、ホイールの回転の繰り返し、アームにかかった負荷の時間を監視すると、ゆっくりした妨害が明らかになり、故障の前に保守を計画できます。

### 3. AIが見張り、人が解釈する
検知の支援と説明責任のある対応:

* **AIは小さなパターンを学ぶ**: モデルは、画面を見て回る人が見落とすトルクや振動の少しずつのずれに、とくに多くのロボットや衛星にわたって気づくことができます。
* **監視モデルはだまされ得る**: 攻撃者がモデルの「普通」を知れば、普通に見える有害な動きを設計できます。そのため、NIST AI 100-2e2025が示す回避攻撃の危険を踏まえ、モデルを、学習によってゆるめることのできない固定の物理的限界と組み合わせます。
* **動作確認の規則（提案）**: AIは固い限界を超えたアクチュエーターを一時停止してかまいません。しかし、再開するか、アクチュエーターを無効にするか、出来事を攻撃と判断するかは、テレメトリと指令の履歴を確認した有資格の運用者が決めます。

### 4. 機械を理解する人々
ロボットの専門性と共有される警戒:

* **機械の知識は人の知識**: 関節が振動データの中でどう「鳴る」べきか、推進器が噴射中にどう熱くなるかを知っている技術者は、AIのモデルがデータだけからは学べない文脈を与えます。
* **技能をチーム全体に広げる**: 運用者、保守の計画担当、セキュリティの分析担当がともにアクチュエーターのテレメトリを読めるよう訓練すれば、一人の専門家や見張りのいないアルゴリズムではなく、有能な防御者の広い層が育ちます。
* **CISSPが監視の仕組みを支える**: CISSPのドメイン7はログ、監視、調査を扱い、物理的なテレメトリをセキュリティの証拠として扱う監視の設計を助けます。

### 5. 結論
ロボットのシステムでは、認証は誰が指令を送ったかを証明しますが、機械が本当に何をしているかを示すのはふるまいだけです。そのため、アクチュエーターのテレメトリは、ネットワークの通信と同じくらい注意深く監視しなければなりません。

通常の動きを学ぶAI、学習によって消せない固定の物理的限界、そして普段と違うふるまいを解釈する有資格の人がそろって、ロボットの鼓動を安定した安全なものに保ちます。
