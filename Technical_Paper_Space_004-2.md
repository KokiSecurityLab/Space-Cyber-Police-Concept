# Space Cyber Defense SCD-004-2

## The Satellite as a White Blood Cell — Lightweight Onboard Intrusion Detection and Lessons From an Authorized Satellite Hacking Exercise

### Summary Digest
In April 2023, cybersecurity researchers from Thales, working in an exercise supervised by ESA, gained control of the application environment of ESA's OPS-SAT experimental satellite, replaced an image from its camera, and changed its pointing, after which ESA recovered the satellite and reverted its software to a safe state.

This paper applies CISSP Domains 3 and 7 to onboard intrusion detection, the satellite-level equivalent of a white blood cell, describing what a small detector on a spacecraft can watch, how it should respond within safe limits, and why its alerts must reach people who can confirm and direct recovery.

---
### 1. What the OPS-SAT Exercise Teaches
Realistic Attacks on Real Spacecraft:

* **Application Environments Are an Entry Point**: OPS-SAT allows outside teams to run software on board, and the exercise showed that weaknesses in such environments can lead to control of camera data and attitude, risks that grow as more satellites host third-party applications and AI workloads.
* **Attackers Try to Hide**: The research team concealed its activities to avoid detection, a reminder that onboard monitoring must look for subtle signs rather than obvious alarms.
* **Recovery Depends on Preparation**: ESA could restore a safe software state because it retained control and had a tested recovery path, which shows that detection is valuable only when it connects to a reliable recovery process.

### 2. What a Satellite Can Watch for Itself
Lightweight Detection Within Tight Limits:

* **Process and Privilege Behavior**: The onboard detector watches for applications requesting privileges they should not have, unexpected processes starting, and attempts to reach the attitude or camera subsystems from the payload environment.
* **Command and Data Integrity**: It checks whether commands arrive in expected sequences and whether outgoing data, such as images, is altered after capture by comparing signed checksums created at the sensor.
* **Resource-Aware Design**: Spacecraft processors and power are limited, so detectors use compact models and simple rules, and research on detecting anomalous events from OPS-SAT telemetry with deep learning explores how such models can run on board.

### 3. Responding Safely and Reporting Clearly
Reversible Actions and Human Confirmation:

* **Contain Before Harm Spreads**: When the detector sees a clear violation, it can stop the offending application, block its access to critical subsystems, and preserve logs, actions that can be reversed after review.
* **The Detector Must Resist Tampering**: An intruder may try to disable or blind the detector, so it runs in an isolated, higher-privilege area and reports its own health, and its models are protected from the poisoning and evasion attacks described in NIST AI 100-2e2025.
* **Proposed Onboard Response Rule**: The onboard detector may suspend an application and protect critical subsystems automatically, but restoring the application, wiping it, or reverting the spacecraft's software requires approval from a qualified operator after reviewing the preserved evidence.

### 4. People Who Think Like Attackers and Defenders
Ethical Testing and Workforce Growth:

* **Offensive Expertise Improves Design**: ESA noted that the exercise showed the value of having cybersecurity experts with an offensive mindset involved in developing satellite systems, a role that requires skilled people, not only tools.
* **Ethical Testing Creates Career Paths**: Authorized exercises on real spacecraft give researchers and students practical experience, helping build a broad community of defenders instead of a closed circle of specialists.
* **CISSP Brings Structure to Testing**: CISSP Domain 6, which covers security assessment and testing, helps organizations plan authorized exercises safely and turn findings into improved designs.

### 5. Conclusion
An authorized hack of a real satellite showed that onboard application environments can be exploited and that attackers will try to stay hidden, which makes lightweight onboard detection an essential first line of defense.

Detectors that watch privileges, commands, and data integrity, act within reversible limits, resist tampering, and report clearly to qualified people allow each satellite to serve as a white blood cell for the whole fleet.

---
# 宇宙サイバー防衛 SCD-004-2

## 白血球としての衛星 — 搭載機の軽量な侵入検知と、認可された衛星ハッキング演習からの教訓

### サマリー・ダイジェスト
2023年4月、Thales社のサイバーセキュリティ研究者は、ESAの監督のもとで行われた演習で、ESAの実験衛星OPS-SATのアプリケーション環境を掌握し、カメラの画像を差し替え、衛星の向きを変えました。その後ESAは衛星を取り戻し、ソフトウェアを安全な状態に戻しました。

本論文はCISSPのドメイン3と7を、衛星にとっての白血球にあたる搭載機の侵入検知に適用します。宇宙機に載せた小さな検知器が何を見張れるか、安全な範囲でどう対応すべきか、そしてその警報が、確認して復旧を指示できる人に届かなければならない理由を説明します。

---
### 1. OPS-SATの演習が教えること
本物の宇宙機への現実的な攻撃:

* **アプリケーション環境は入り口になる**: OPS-SATは外部のチームが搭載機でソフトウェアを動かせる衛星です。演習は、そうした環境の弱点が、カメラのデータや姿勢の掌握につながり得ることを示しました。第三者のアプリケーションやAIの処理を載せる衛星が増えるほど、このリスクは大きくなります。
* **攻撃者は隠れようとする**: 研究チームは、検知されないよう活動を隠しました。搭載機の監視は、目立つ警報ではなく、小さな兆しを探さなければならないことを思い出させます。
* **復旧は備えにかかっている**: ESAが安全なソフトウェアの状態に戻せたのは、制御を保ち、試された復旧の手順を持っていたからです。検知が価値を持つのは、確かな復旧の仕組みにつながっているときだけです。

### 2. 衛星が自分で見張れること
厳しい制約の中での軽量な検知:

* **処理と権限のふるまい**: 搭載機の検知器は、アプリケーションが本来持つべきでない権限を求めること、予期しない処理が始まること、ペイロードの環境から姿勢やカメラのサブシステムに触れようとすることを見張ります。
* **指令とデータの完全性**: 指令が想定どおりの順番で届いているか、画像などの送り出すデータが撮影後に書き換えられていないかを、センサーで作られた署名付きのチェックサムと比べて確かめます。
* **資源を考えた設計**: 宇宙機のプロセッサーと電力は限られているため、検知器は小さなモデルと単純な規則を使います。OPS-SATのテレメトリから深層学習で異常な出来事を見つける研究は、そうしたモデルを搭載機で動かす方法を探っています。

### 3. 安全に対応し、はっきり報告する
元に戻せる措置と人による確認:

* **被害が広がる前に封じ込める**: 検知器は明らかな違反を見つけたら、問題のあるアプリケーションを止め、重要なサブシステムへのアクセスを遮断し、ログを保全できます。いずれも、確認の後に元に戻せる措置です。
* **検知器は改ざんに耐えなければならない**: 侵入者は検知器を止めたり、目隠ししたりしようとします。そのため検知器は、隔離された高い権限の領域で動き、自分の状態も報告します。そのモデルは、NIST AI 100-2e2025が示す汚染や回避の攻撃から守ります。
* **搭載機の対応の規則（提案）**: 搭載機の検知器は、アプリケーションを一時停止し、重要なサブシステムを自動で守ってかまいません。しかし、アプリケーションの再開や消去、宇宙機のソフトウェアを元に戻すことには、保全された証拠を確認した有資格の運用者の承認を必須とします。

### 4. 攻撃者と防御者の両方の視点で考える人々
倫理的な試験と人材の成長:

* **攻撃の専門知識が設計をよくする**: ESAは、この演習が、攻撃者の視点を持つサイバーセキュリティの専門家を衛星システムの開発に関わらせることの価値を示したと述べています。これは、ツールだけでなく、熟練した人を必要とする役割です。
* **倫理的な試験がキャリアの道を開く**: 本物の宇宙機での認可された演習は、研究者や学生に実践的な経験を与えます。それにより、閉ざされた専門家の輪ではなく、防御者の幅広いコミュニティが育ちます。
* **CISSPが試験に構造を与える**: セキュリティの評価と試験を扱うCISSPのドメイン6は、組織が認可された演習を安全に計画し、その発見をよりよい設計に生かす助けになります。

### 5. 結論
本物の衛星への認可されたハッキングは、搭載機のアプリケーション環境が悪用され得ること、そして攻撃者は隠れようとすることを示しました。だからこそ、搭載機の軽量な検知は、欠かせない最前線の防御になります。

権限、指令、データの完全性を見張り、元に戻せる範囲で動き、改ざんに耐え、有資格の人にはっきりと報告する検知器があれば、1基1基の衛星が、衛星群全体の白血球として働けます。
