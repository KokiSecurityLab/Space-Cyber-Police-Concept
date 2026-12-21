# Space Cyber Defense SCD-006-3

## Autonomous Self-Maintenance — Firmware Resiliency in Orbit Through Protection, Detection, and Trusted Recovery

### Summary Digest
Firmware is the foundation every orbital computer stands on, and NIST SP 800-193, published in May 2018, warns that a successful attack on platform firmware could render a system inoperable, perhaps permanently, which in orbit means a satellite that can never be repaired by hand.

This paper applies CISSP Domains 3 and 8 to firmware resiliency for orbital compute, following the NIST principles of protecting firmware from unauthorized changes, detecting changes that occur, and recovering to a trusted state automatically, while keeping firmware updates and recovery decisions under the control of qualified people.

---
### 1. Why Firmware Is the Deepest Target
The Layer Below the Operating System:

* **Firmware Controls Everything Above It**: Boot code, hardware controllers, and accelerator firmware decide how the system starts and runs, so compromise at this level can hide from every tool that runs later.
* **Firmware Is Rarely Updated**: NIST notes that firmware is often permanently installed and seldom changed during a device's lifetime, which gives attackers long windows to exploit any weakness.
* **In Orbit, Bricking Is Permanent**: A device whose firmware is destroyed on Earth can be reprogrammed by the manufacturer, but an orbital computer with corrupted firmware and no recovery path is lost.

### 2. Protect, Detect, Recover
Applying NIST SP 800-193 in Space:

* **Protect Against Unauthorized Changes**: Firmware updates must be signed by an authorized key, and write access to firmware storage is locked by hardware so that compromised software cannot overwrite it.
* **Detect Corruption Early**: A hardware root of trust measures firmware at every boot and periodically during operation, comparing it with known-good values and reporting any difference.
* **Recover Automatically to a Trusted Image**: Protected backup copies of firmware, stored where neither radiation nor attackers can easily alter them, allow the platform to restore itself without human hands, a capability essential when no technician can reach the hardware.

### 3. Automated Recovery, Human-Approved Change
Balancing Self-Repair and Oversight:

* **Self-Repair Must Be Fast**: When the root of trust detects corrupted firmware, the platform restores the trusted image automatically, because waiting for ground contact could leave the satellite unusable for hours.
* **Update Pipelines Are Attack Paths**: A compromised build system or stolen signing key could deliver malicious firmware that passes every check, and AI tools used to generate or review firmware code could be misled as NIST AI 100-2e2025 describes, so signing keys are protected and updates are reviewed by people.
* **Proposed Firmware Change Rule**: Automatic recovery to an already-approved trusted image is permitted at any time, but uploading new firmware, changing the trusted image, or rotating firmware signing keys requires approval by two qualified reviewers, including a security specialist.

### 4. Firmware Engineers as Guardians of the Foundation
Specialized Skills for a Critical Layer:

* **Firmware Security Is a Specialized Craft**: Engineers who understand boot processes, hardware roots of trust, and low-level code are scarce, and orbital computing will need many more of them.
* **Training Opens the Field to More People**: Courses, open-source tools, and mentoring can bring engineers from many backgrounds into firmware security, building a larger workforce rather than depending on a few specialists.
* **CISSP Covers Secure Development and Architecture**: CISSP Domain 3 covers roots of trust and secure architecture and Domain 8 covers secure software development, guiding teams that build and maintain firmware.

### 5. Conclusion
Firmware is the deepest layer of an orbital computer, and its loss can end a mission permanently, so it must be protected, monitored, and recoverable without human hands.

Hardware-locked storage, roots of trust that measure every boot, automatic recovery to trusted images, protected signing keys, and qualified people who approve every firmware change give orbital compute the ability to maintain itself safely.

---
# 宇宙サイバー防衛 SCD-006-3

## 自律的な自己保守 — 保護・検知・信頼できる復旧による軌道上のファームウェアの回復力

### サマリー・ダイジェスト
ファームウェアは、あらゆる軌道上のコンピューターが立つ土台です。2018年5月に公表されたNIST SP 800-193は、基盤のファームウェアへの攻撃が成功すると、システムが動かなくなり、場合によっては永久に使えなくなると警告しています。軌道上では、それは手で直すことのできない衛星を意味します。

本論文はCISSPのドメイン3と8を軌道上の計算のファームウェアの回復力に適用します。NISTの原則である、ファームウェアを無許可の変更から守ること、起きた変更を検知すること、信頼できる状態へ自動で復旧することに従います。そのうえで、ファームウェアの更新と復旧の判断は、有資格の人の管理のもとに置き続けます。

---
### 1. ファームウェアが最も深い標的である理由
オペレーティングシステムの下の層:

* **ファームウェアはその上のすべてを支配する**: 起動のコード、ハードウェアの制御装置、AIアクセラレーターのファームウェアは、システムがどう起動し、どう動くかを決めます。この層が侵害されると、後から動くあらゆるツールから隠れることができます。
* **ファームウェアはめったに更新されない**: NISTは、ファームウェアは多くの場合固定されて組み込まれ、機器の一生のうちにほとんど変更されないと指摘しています。そのため、攻撃者は弱点を長い間突くことができます。
* **軌道上では壊れたら終わり**: 地上でファームウェアが壊れた機器は製造元が書き直せますが、ファームウェアが壊れ、復旧の手段がない軌道上のコンピューターは失われます。

### 2. 保護、検知、復旧
NIST SP 800-193を宇宙で生かす:

* **無許可の変更から守る**: ファームウェアの更新には許可された鍵による署名を必須とし、ファームウェアの保存領域への書き込みはハードウェアで鍵をかけます。乗っ取られたソフトウェアが上書きできないようにするためです。
* **破損を早く見つける**: ハードウェアの信頼の基点が、起動のたびに、また動作中にも定期的にファームウェアを測定し、正しいとわかっている値と比べて違いがあれば報告します。
* **信頼できるイメージへ自動で戻す**: 放射線も攻撃者も簡単には書き換えられない場所に守られた予備のファームウェアを置き、人の手を使わずに基盤が自ら復旧できるようにします。技術者が機器に手を伸ばせない場所では欠かせない能力です。

### 3. 自動の復旧と、人が承認する変更
自己修復と監督の釣り合い:

* **自己修復は速くなければならない**: 信頼の基点がファームウェアの破損を見つけたら、基盤は信頼できるイメージを自動で戻します。地上との通信を待っていると、衛星が何時間も使えなくなりかねないからです。
* **更新の流れは攻撃の経路になる**: 乗っ取られたビルドの仕組みや盗まれた署名の鍵は、すべての確認を通る悪意のあるファームウェアを届けかねません。またファームウェアのコードを生成したり確認したりするAIツールは、NIST AI 100-2e2025が示すように誤らされ得ます。そのため、署名の鍵を守り、更新は人が確認します。
* **ファームウェア変更の規則（提案）**: すでに承認された信頼できるイメージへの自動の復旧は、いつでも許されます。しかし、新しいファームウェアの送信、信頼できるイメージの変更、ファームウェアの署名の鍵の交換には、セキュリティの専門家を含む2人の有資格の確認者の承認を必須とします。

### 4. 土台の守り手としてのファームウェア技術者
重要な層のための特別な技能:

* **ファームウェアのセキュリティは専門の技**: 起動の仕組み、ハードウェアの信頼の基点、低い層のコードを理解する技術者は少なく、軌道上の計算はさらに多くのそうした人を必要とします。
* **訓練がより多くの人に道を開く**: 講座、オープンソースのツール、指導を通じて、さまざまな経歴の技術者をファームウェアのセキュリティに迎え入れ、少数の専門家に頼るのではなく、より大きな人材の層を築けます。
* **CISSPは安全な開発とアーキテクチャを扱う**: CISSPのドメイン3は信頼の基点と安全なアーキテクチャを、ドメイン8は安全なソフトウェア開発を扱い、ファームウェアを作り、保守するチームを導きます。

### 5. 結論
ファームウェアは軌道上のコンピューターの最も深い層であり、それを失うとミッションが永久に終わることがあります。そのため、人の手を使わずに守られ、見張られ、復旧できなければなりません。

ハードウェアで鍵をかけた保存領域、起動のたびに測る信頼の基点、信頼できるイメージへの自動の復旧、守られた署名の鍵、そしてあらゆるファームウェアの変更を承認する有資格の人々が、軌道上の計算に、安全に自らを保守する力を与えます。
