# Koki's Technical Paper — Space Cyber Defense Series SCD-003-3

## Guarding Against Command Injection — Validating Command Content, Sanitizing Inputs, and Learning From On-Orbit Hacking Exercises

### Summary Digest
Satellite software can be attacked like any other computer: in August 2023, the Hack-A-Sat 4 competition at DEF CON 31 became the first capture-the-flag contest held on an operational satellite, as five teams worked through challenges against Moonlighter, a CubeSat built by The Aerospace Corporation and Space Systems Command as an on-orbit cybersecurity testbed.

This paper applies CISSP Domains 4 and 8 to command injection, in which a malicious instruction is hidden inside data or a command that appears valid, and it proposes layered validation of command content, safe parsing on board, and human review of unusual command sequences.

---
### 1. How Bad Commands Hide in Good Traffic
The Anatomy of Command Injection:

* **Authentication Is Not Enough**: Encryption and authentication prove who sent a command, but a stolen key, a compromised ground system, or an insider can still send a correctly signed command that does harm.
* **Data Can Carry Instructions**: Uploaded files, scripts, configuration tables, and even AI prompts can contain hidden instructions that the spacecraft executes when it processes them.
* **Parsers Are Common Weak Points**: Flight software that reads command parameters without strict checks can be pushed into memory errors or unintended behavior, the same class of flaw that affects ground software.

### 2. Validating Content, Not Only Identity
Layered Checks Before Execution:

* **Allow Lists and Strict Formats**: Each command type has a defined format and permitted value range, and anything outside those limits is rejected rather than interpreted.
* **Context-Aware Validation**: A command is checked against the current mission phase, orbit, and spacecraft state, so a valid instruction sent at an unsafe moment, such as a thruster firing during a sensitive maneuver, is held for review.
* **Sanitize Uploaded Files and Scripts**: Files are scanned and verified against signed manifests before loading, and scripts run in restricted environments that cannot reach critical subsystems directly.

### 3. AI Assistance and Human Review
Using AI Without Creating New Injection Paths:

* **AI Flags Unusual Command Sequences**: Models trained on normal operations can highlight sequences that are rare, out of order, or inconsistent with the mission plan, helping operators catch subtle misuse.
* **AI Assistants Can Be Injected Too**: If operators use AI tools to draft command plans, a malicious document or message could plant instructions in the AI's output, a prompt injection risk recognized in NIST AI 100-2e2025, so AI-drafted commands are treated as drafts, never as approved actions.
* **Proposed Command Review Rule**: Routine commands that pass all checks may proceed automatically, but any command flagged as unusual, any new script, and any AI-drafted command plan require review and approval by a qualified operator before uplink.

### 4. Training Defenders Through Practice
Exercises, Open Learning, and Professional Growth:

* **Exercises Build Real Skills**: Competitions such as Hack-A-Sat let security researchers practice attacking and defending real space systems, producing knowledge that improves flight software for everyone.
* **Opportunity for Many, Not a Few**: Open challenges, training satellites, and shared lessons allow students and professionals from many backgrounds to enter space security, widening the workforce instead of relying on a small elite.
* **CISSP Domain 8 Guides Secure Software**: CISSP Domain 8 covers secure development and input validation, giving flight software teams a structured approach to preventing injection flaws before launch.

### 5. Conclusion
Command injection succeeds when systems check who sent a command but not what it contains, and space systems must validate the content, context, and format of every instruction.

Strict validation on board, careful use of AI assistants, human review of unusual commands, and broad training through realistic exercises keep the shadow commands out of orbit.

---
# テクニカルペーパー 宇宙サイバー防衛シリーズ SCD-003-3

## コマンド・インジェクションへの防御 — 指令の内容の検証、入力の無害化、および軌道上ハッキング演習からの学び

### サマリー・ダイジェスト
衛星のソフトウェアも、ほかのコンピューターと同じように攻撃され得ます。2023年8月、DEF CON 31のHack-A-Sat 4は、運用中の衛星を使った初めてのCTF（旗取り型のハッキング競技）となりました。5つのチームが、The Aerospace CorporationとSpace Systems Commandが軌道上のサイバーセキュリティ試験機として作ったCubeSat「Moonlighter」に対する課題に取り組みました。

本論文はCISSPのドメイン4と8をコマンド・インジェクションに適用します。これは、正当に見えるデータや指令の中に悪意のある命令を隠す攻撃です。そのうえで、指令の内容の多層的な検証、搭載機での安全な解析、普段と違う指令の並びへの人による確認を提案します。

---
### 1. 悪い指令が正しい通信に紛れ込む仕組み
コマンド・インジェクションの構造:

* **認証だけでは足りない**: 暗号化と認証は誰が指令を送ったかを証明しますが、盗まれた鍵、乗っ取られた地上システム、内部の人間は、正しく署名された有害な指令を送ることができます。
* **データが命令を運ぶことがある**: アップロードされるファイル、スクリプト、設定表、さらにはAIへの指示文にも、宇宙機が処理するときに実行してしまう命令が隠されていることがあります。
* **解析処理はよくある弱点**: 指令のパラメーターを厳密に確認せずに読み込む飛行ソフトウェアは、メモリーの誤りや意図しない動作に追い込まれることがあります。これは地上のソフトウェアと同じ種類の欠陥です。

### 2. 本人性だけでなく内容を検証する
実行前の多層的な確認:

* **許可リストと厳密な形式**: 指令の種類ごとに決まった形式と許される値の範囲を定め、その範囲外のものは解釈せずに拒否します。
* **状況に応じた検証**: 指令を、現在のミッションの段階、軌道、宇宙機の状態と照らし合わせます。慎重な軌道制御の最中の推進器の噴射のように、有効な命令でも危険なタイミングで送られたものは、確認のために保留します。
* **アップロードされるファイルとスクリプトを無害化する**: ファイルは読み込む前に検査し、署名付きの一覧と照合します。スクリプトは、重要なサブシステムに直接触れられない制限された環境で動かします。

### 3. AIの支援と人による確認
新しい注入経路を作らずにAIを使う:

* **AIが普段と違う指令の並びを知らせる**: 通常の運用で学習したモデルは、まれな並び、順序の乱れ、ミッション計画と合わない並びを示し、運用者が巧妙な悪用に気づく手助けをします。
* **AIアシスタントも注入の対象になる**: 運用者がAIツールで指令計画の下書きを作る場合、悪意のある文書やメッセージがAIの出力に命令を紛れ込ませる恐れがあります。これはNIST AI 100-2e2025が認めるプロンプトインジェクションの危険です。そのため、AIが下書きした指令は、承認済みの行動ではなく、あくまで下書きとして扱います。
* **指令の確認の規則（提案）**: すべての確認を通った日常的な指令は自動で進めてかまいません。しかし、普段と違うと示された指令、新しいスクリプト、AIが下書きした指令計画は、送信の前に有資格の運用者の確認と承認を必須とします。

### 4. 実践を通じて防御者を育てる
演習、開かれた学び、および職業上の成長:

* **演習が本物の技能を育てる**: Hack-A-Satのような競技では、セキュリティ研究者が本物の宇宙システムを攻撃し、守る練習ができます。そこで得られた知識は、すべての人のための飛行ソフトウェアの改善につながります。
* **少数ではなく多くの人に機会を**: 公開された課題、訓練用の衛星、共有される教訓によって、さまざまな経歴を持つ学生や専門家が宇宙セキュリティの分野に入れます。少数の精鋭に頼るのではなく、人材の層を広げるのです。
* **CISSPのドメイン8が安全なソフトウェアを導く**: CISSPのドメイン8は、安全な開発と入力の検証を扱います。飛行ソフトウェアのチームは、打ち上げ前に注入の欠陥を防ぐための体系的な方法を得られます。

### 5. 結論
コマンド・インジェクションは、システムが指令を誰が送ったかだけを確かめ、何が書かれているかを確かめないときに成功します。宇宙システムは、あらゆる命令の内容、状況、形式を検証しなければなりません。

搭載機での厳密な検証、AIアシスタントの慎重な利用、普段と違う指令への人による確認、そして現実的な演習を通じた幅広い訓練が、影の命令を軌道から締め出します。
