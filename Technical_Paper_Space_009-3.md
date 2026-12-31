# Space Cyber Defense SCD-009-3

## Multi-Party Consensus Protocols — Two-Person Integrity and Threshold Cryptography for the Most Critical Space Commands

### Summary Digest
Some commands are too dangerous to trust to a single key or a single person, and threshold cryptography offers a way to split that trust: NIST's First Call for Multi-Party Threshold Schemes, published as an initial public draft in January 2023, describes how a secret key can be shared across multiple parties so that no single party can use it alone.

This paper applies CISSP Domains 3 and 5 to multi-party approval of critical space commands, combining long-standing two-person integrity practices with modern threshold cryptography, and explains why the people who hold these shares must be trained, independent, and accountable.

---
### 1. Why Single Keys and Single People Are Risky
The Problem of Concentrated Authority:

* **Stolen Keys Give Full Power**: If one private key can authorize propulsion, key changes, or software uploads, anyone who steals that key, through intrusion or insider access, can take control.
* **Insiders Can Be Coerced or Deceived**: A single authorized person can be pressured, bribed, or tricked by social engineering, including deepfake messages that appear to come from managers.
* **State Actors Target Key Holders**: Well-resourced adversaries invest heavily in reaching the people and systems that hold the most powerful credentials, as campaigns against telecommunications networks have shown.

### 2. Sharing Trust Across Parties
Two-Person Integrity and Threshold Schemes:

* **Two-Person Integrity for Critical Actions**: Commands such as firing thrusters near other objects, changing cryptographic keys, or loading new flight software require independent approval by at least two qualified people.
* **Threshold Cryptography Enforces It Technically**: In a threshold scheme, the signing key is split into shares held on separate devices, and a minimum number of holders, such as two of three, must cooperate to produce a valid signature, so no single stolen share is enough.
* **Independent Holders, Independent Locations**: Shares are held by people in different teams and, where appropriate, different sites, so that compromising one location or one team cannot authorize a critical command.

### 3. AI Assistance Without Weakening Consensus
Supporting Approvers Without Replacing Them:

* **AI Prepares, Humans Approve**: AI can assemble the context approvers need, such as orbit data, risk analysis, and command history, so that each approver can make an informed decision quickly.
* **AI Must Not Become a Hidden Single Approver**: If all approvers rely on the same AI summary, a manipulated or poisoned summary could mislead them all at once, a risk consistent with NIST AI 100-2e2025, so approvers review primary data and independent checks.
* **Proposed Consensus Rule**: No AI agent may hold a key share for critical commands, and each human approver must independently confirm the command against source data before contributing their share.

### 4. Key Holders as Trusted Professionals
Responsibility, Training, and Fair Recognition:

* **Holding a Share Is a Serious Responsibility**: Key holders must understand the commands they approve, recognize manipulation attempts, and refuse when something is wrong, which requires training and support.
* **Distributing Authority Distributes Opportunity**: Multi-party schemes require more trained, trusted professionals, creating roles across organizations rather than concentrating power in a few individuals.
* **CISSP Supports Cryptography and Identity**: CISSP Domain 3 covers cryptographic key management and Domain 5 covers identity and access management, giving professionals the foundation to design and operate multi-party controls.

### 5. Conclusion
The most dangerous space commands should never depend on a single key or a single person, because both can be stolen, coerced, or deceived by determined adversaries.

Two-person integrity, threshold cryptography with independently held shares, AI that informs but never holds authority, and trained, accountable key holders make critical commands resistant to capture by any single attacker.

---
# 宇宙サイバー防衛 SCD-009-3

## 複数の当事者による合意の手順 — 最も重要な宇宙の指令のための二人確認としきい値暗号

### サマリー・ダイジェスト
1つの鍵や1人の人に任せるには危険すぎる指令があります。しきい値暗号は、その信頼を分ける方法を示します。2023年1月に初期公開草案として公表されたNISTの「複数当事者のしきい値方式の第1回募集」は、秘密の鍵を複数の当事者に分けて持たせ、どの当事者も単独では使えないようにする方法を説明しています。

本論文はCISSPのドメイン3と5を、重要な宇宙の指令の複数の当事者による承認に適用します。長く続いてきた二人確認の実践と、現代のしきい値暗号を組み合わせます。そして、その分け持ちを預かる人々が、訓練され、独立し、説明責任を負っていなければならない理由を説明します。

---
### 1. 1つの鍵と1人の人が危うい理由
集中した権限の問題:

* **盗まれた鍵がすべての力を与える**: 1つの秘密鍵で推進、鍵の変更、ソフトウェアの送信を許可できるなら、侵入や内部からのアクセスでその鍵を盗んだ者は誰でも、制御を奪えます。
* **内部の人は強制されたり、だまされたりし得る**: 権限を持つ1人の人は、上司からのものに見えるディープフェイクのメッセージを含むソーシャルエンジニアリングによって、圧力をかけられたり、買収されたり、だまされたりすることがあります。
* **国家を背景とする攻撃者は鍵を持つ人を狙う**: 通信ネットワークへの攻撃活動が示してきたように、資源の豊富な攻撃者は、最も強い資格情報を持つ人とシステムに届くことに大きく投資します。

### 2. 信頼を複数の当事者に分ける
二人確認としきい値方式:

* **重要な行動には二人確認**: ほかの物体の近くでの推進器の噴射、暗号の鍵の変更、新しい飛行ソフトウェアの読み込みといった指令には、少なくとも2人の有資格者による、独立した承認を必須とします。
* **しきい値暗号がそれを技術的に守らせる**: しきい値方式では、署名の鍵を分け持ちに分けて別々の機器に保管し、たとえば3人のうち2人のように、決められた数の保持者が協力しなければ有効な署名を作れません。そのため、盗まれた1つの分け持ちだけでは足りません。
* **独立した保持者、独立した場所**: 分け持ちは、別々のチームの人が、また適切な場合には別々の拠点で保持します。1つの場所や1つのチームを侵害しても、重要な指令を許可できないようにするためです。

### 3. 合意を弱めないAIの支援
承認者を置き換えずに支える:

* **AIが準備し、人が承認する**: AIは、軌道のデータ、リスクの分析、指令の履歴など、承認者が必要とする文脈を集めて、承認者一人ひとりが素早く十分な情報のもとで判断できるようにします。
* **AIを隠れた単独の承認者にしてはならない**: すべての承認者が同じAIの要約に頼ると、操作された、あるいは汚染された要約が全員を一度に誤らせかねません。これはNIST AI 100-2e2025と同じ趣旨のリスクです。そのため、承認者は元のデータと独立した確認を見直します。
* **合意の規則（提案）**: どのAIエージェントも重要な指令の鍵の分け持ちを持ってはならず、人の承認者はそれぞれ、自分の分け持ちを使う前に、元のデータと照らして指令を独立して確かめなければなりません。

### 4. 信頼される専門家としての鍵の保持者
責任、訓練、および公正な評価:

* **分け持ちを預かることは重い責任**: 鍵の保持者は、自分が承認する指令を理解し、操作の試みに気づき、何かがおかしいときには拒まなければなりません。それには訓練と支えが必要です。
* **権限を分けることは機会を分けること**: 複数当事者の方式には、より多くの訓練された信頼できる専門家が必要です。それは、少数の個人に力を集めるのではなく、組織をまたいで役割を生みます。
* **CISSPが暗号とIDを支える**: CISSPのドメイン3は暗号の鍵の管理を、ドメイン5はIDとアクセスの管理を扱い、複数当事者の統制を設計し運用する土台を専門家に与えます。

### 5. 結論
最も危険な宇宙の指令は、決して1つの鍵や1人の人に頼るべきではありません。どちらも、決意の固い攻撃者によって盗まれたり、強制されたり、だまされたりし得るからです。

二人確認、独立して保持される分け持ちを使うしきい値暗号、情報を与えても決して権限を持たないAI、そして訓練され説明責任を負う鍵の保持者が、重要な指令を、どの単独の攻撃者にも奪われないものにします。
