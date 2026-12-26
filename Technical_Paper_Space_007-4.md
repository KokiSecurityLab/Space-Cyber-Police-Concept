# Space Cyber Defense SCD-007-4

## Precision Decommissioning — Retiring Ground Equipment, Test Hardware, and Data Securely Across the Space Lifecycle

### Summary Digest
Space programs retire far more than satellites: ground station servers, mission control workstations, engineering test units, and storage media all reach the end of their use, and NIST SP 800-88 Revision 2, published in September 2025, shifts the focus of media sanitization from individual techniques to organization-wide sanitization programs.

This paper applies CISSP Domains 2 and 7 to decommissioning on the ground side of space systems, complementing SCD-005-5's focus on disposal in orbit, and explains how hardware and data are retired without leaking keys, designs, or mission data, and why each retirement is approved by accountable people.

---
### 1. What Leaves Service on the Ground
Hidden Risks in Retired Equipment:

* **Ground Systems Hold the Keys to Orbit**: Retired command servers and hardware security modules may contain cryptographic keys or credentials that still work with satellites in orbit.
* **Test Units Mirror Flight Hardware**: Engineering models and flat-sat test beds often run the same firmware and configuration as flight systems, making them valuable to anyone studying how to attack the real spacecraft.
* **Data Outlives Hardware**: Telemetry archives, design files, and AI training data may sit on drives that are resold, recycled, or moved to new environments if sanitization is not controlled.

### 2. A Sanitization Program, Not a One-Time Wipe
Applying NIST SP 800-88 Revision 2:

* **Program-Level Governance**: Revision 2 emphasizes establishing an organization-wide sanitization program, so retirement follows consistent policies rather than individual habits.
* **Choose the Right Method**: The guideline describes clear, purge, and destroy methods, and highly sensitive equipment leaving the organization, such as devices that held mission keys, warrants purge or destruction.
* **Cryptographic Erase and Virtual Media**: Encrypted storage can be sanitized by destroying its keys, and virtual and cloud storage used by mission software must be included in the program, not forgotten.

### 3. Automation for Tracking, People for Approval
Ensuring Nothing Slips Through:

* **Automation Tracks Every Asset**: Workflow tools link each retiring device to its inventory record, required sanitization method, and certificate of completion, so no asset leaves without a record.
* **AI Classification Can Be Wrong**: If AI tools classify which devices hold sensitive data, a misclassification or manipulated record could send a key-bearing device to recycling, a risk consistent with NIST AI 100-2e2025, so sensitive classifications are confirmed by people.
* **Proposed Decommissioning Rule**: Automated systems may schedule and track sanitization, but releasing any device that held mission keys, flight software, or controlled data outside the organization requires signed approval by the asset owner and a security officer, with verification records kept.

### 4. The People Who Close the Loop
Careful Endings Protect the Mission:

* **Decommissioning Requires Diligence**: Technicians and asset managers who carefully verify sanitization prevent leaks that could undermine years of protection, and their work deserves recognition.
* **Clear Procedures Empower Many Staff**: Well-documented procedures allow trained staff across teams and locations to retire equipment safely, rather than relying on a few experts.
* **CISSP Covers Asset Retention and Disposal**: CISSP Domain 2 covers data retention and secure disposal, and Domain 7 covers operational procedures, providing a framework for decommissioning programs.

### 5. Conclusion
The end of an asset's life on the ground can expose keys, designs, and data that protect satellites still in orbit, so retirement must be as carefully controlled as deployment.

A governed sanitization program, methods matched to sensitivity, tracking that leaves no gaps, human confirmation of sensitive classifications, and signed approvals for release ensure that precision decommissioning closes each lifecycle safely.

---
# 宇宙サイバー防衛 SCD-007-4

## 精密な退役 — 宇宙のライフサイクル全体で、地上の機器、試験用のハードウェア、データを安全に引退させる

### サマリー・ダイジェスト
宇宙のプログラムが引退させるのは衛星だけではありません。地上局のサーバー、管制のワークステーション、技術試験用の機体、記録媒体も、いずれ使い終わります。2025年9月に公表されたNIST SP 800-88 第2版は、媒体のデータ消去の重点を、個々の手法から、組織全体のデータ消去の仕組みへと移しました。

本論文はCISSPのドメイン2と7を、宇宙システムの地上側の退役に適用します。軌道上での廃棄を扱ったSCD-005-5を補うものです。鍵、設計、ミッションのデータを漏らさずにハードウェアとデータを引退させる方法を説明し、一つ一つの引退を説明責任を負う人が承認する理由を示します。

---
### 1. 地上で役目を終えるもの
引退した機器に潜むリスク:

* **地上システムは軌道への鍵を持っている**: 引退した指令用のサーバーやハードウェアセキュリティモジュールには、軌道上の衛星にまだ使える暗号の鍵や資格情報が入っていることがあります。
* **試験機は飛行用ハードウェアの写し**: 技術試験用のモデルや地上の試験台は、飛行用のシステムと同じファームウェアと設定で動いていることが多く、本物の宇宙機を攻撃する方法を研究する者にとって価値があります。
* **データはハードウェアより長く生きる**: テレメトリの保管庫、設計ファイル、AIの学習データは、データ消去が管理されていなければ、転売されたり、再生されたり、新しい環境に移されたりするドライブに残ってしまいます。

### 2. 1回きりの消去ではなく、データ消去の仕組み
NIST SP 800-88 第2版を生かす:

* **仕組みとしての統治**: 第2版は、組織全体のデータ消去の仕組みを整えることを重視しています。そうすれば、引退は個人の習慣ではなく、一貫した方針に従って行われます。
* **正しい方法を選ぶ**: この指針は「消去（clear）」「完全消去（purge）」「破壊（destroy）」の方法を示しています。ミッションの鍵を保持していた機器のように、組織の外に出る機密性の高い機器には、完全消去か破壊が必要です。
* **暗号消去と仮想の媒体**: 暗号化された記録装置は、その鍵を破棄することで消去できます。ミッションのソフトウェアが使う仮想やクラウドの記録領域も、忘れずに仕組みに含めなければなりません。

### 3. 追跡は自動化で、承認は人で
何一つすり抜けさせない:

* **自動化があらゆる資産を追跡する**: 業務の流れのツールが、引退する機器の一つ一つを、その台帳の記録、必要なデータ消去の方法、完了の証明書と結びつけます。そうすれば、記録のないまま出ていく資産はなくなります。
* **AIの分類は誤ることがある**: どの機器が機密データを持っているかをAIツールが分類する場合、誤った分類や操作された記録によって、鍵を持つ機器が再生に回されかねません。NIST AI 100-2e2025と同じ趣旨のリスクです。そのため、機密性の分類は人が確かめます。
* **退役の規則（提案）**: 自動のシステムは、データ消去の予定を立て、追跡してかまいません。しかし、ミッションの鍵、飛行用ソフトウェア、管理対象のデータを保持していた機器を組織の外に出すことには、資産の責任者とセキュリティ担当者の署名付きの承認を必須とし、検証の記録を残します。

### 4. 輪を閉じる人々
丁寧な終わり方がミッションを守る:

* **退役には几帳面さが要る**: データ消去を注意深く確かめる技術者と資産管理担当者は、何年もの守りを台なしにしかねない漏えいを防ぎます。その仕事は認められるべきものです。
* **明確な手順が多くの人員に力を与える**: よく文書化された手順があれば、少数の専門家に頼るのではなく、チームや場所をまたいで訓練された人員が安全に機器を引退させられます。
* **CISSPはデータの保持と廃棄を扱う**: CISSPのドメイン2はデータの保持と安全な廃棄を、ドメイン7は運用の手順を扱い、退役の仕組みのための枠組みを与えます。

### 5. 結論
地上での資産の寿命の終わりは、まだ軌道上にある衛星を守っている鍵、設計、データをさらしかねません。そのため、引退は展開と同じくらい注意深く管理しなければなりません。

統治されたデータ消去の仕組み、機密性に合わせた方法、隙間のない追跡、機密性の分類への人の確認、そして外に出すことへの署名付きの承認が、精密な退役によって一つ一つのライフサイクルを安全に閉じることを保証します。
