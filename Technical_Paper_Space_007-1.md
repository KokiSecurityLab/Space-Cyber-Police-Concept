# Space Cyber Defense SCD-007-1

## Strategic Resource Management — Asset Inventories and Hardware Bills of Materials for Fleets in Orbit and on the Ground

### Summary Digest
Defenders cannot protect what they cannot find: when a new vulnerability is announced in a chip or radio, an operator must quickly answer which satellites, ground stations, and spares contain it, and CISA's September 2023 Hardware Bill of Materials framework offers a consistent, repeatable way for vendors and purchasers to communicate about hardware components.

This paper applies CISSP Domains 2 and 7 to asset management for space systems, describing how inventories and hardware bills of materials are built and kept current, how AI can help search and reconcile them, and why people must own the accuracy of the records.

---
### 1. The Cost of Not Knowing
Why Inventories Matter in Space:

* **Vulnerability Response Depends on Inventory**: When a flaw is reported in a component, every hour spent searching for affected systems is an hour attackers can use, especially for satellites that cannot be quickly patched.
* **Space Systems Span Many Places**: Assets include spacecraft in orbit, ground stations, mission control software, test units, and spare parts in warehouses, often managed by different teams.
* **Records Drift Over Time**: Repairs, substitutions, and upgrades change what is actually installed, and if records are not updated, the inventory quietly becomes wrong.

### 2. Building Inventories That Stay True
Hardware Bills of Materials and Reconciliation:

* **Standardized Hardware Records**: Following CISA's framework, each product's hardware bill of materials records components and their attributes in a consistent format that suppliers and operators can exchange.
* **Link Hardware, Firmware, and Software**: Each hardware record is connected to the firmware and software it runs, so a vulnerability in any layer can be traced to every affected system.
* **Reconcile Records With Reality**: Telemetry from satellites and scans of ground systems are compared regularly with the inventory, and discrepancies are investigated rather than ignored.

### 3. AI Searches, People Own the Truth
Speed in Lookup, Accountability in Records:

* **AI Speeds Impact Analysis**: When a vulnerability is announced, AI tools can search inventories, match part numbers and versions, and produce a list of affected assets within minutes.
* **Matching Can Go Wrong**: Similar part numbers, missing fields, or manipulated records can lead AI to miss affected systems or raise false alarms, and attackers could deliberately falsify records as described in NIST AI 100-2e2025, so results are reviewed before action.
* **Proposed Inventory Accountability Rule**: AI may propose updates and flag discrepancies, but changes to the authoritative inventory of flight hardware, and decisions that a system is unaffected by a critical vulnerability, require confirmation by a named asset owner.

### 4. Asset Managers as Security Professionals
Respecting Careful, Detailed Work:

* **Inventory Work Is Security Work**: People who maintain accurate records are part of the security team, and their careful work makes rapid response possible when it matters most.
* **Careers Grow From Strong Foundations**: Many security professionals begin in asset management and configuration roles, and organizations that value these roles build a pipeline of capable defenders instead of depending on automation alone.
* **CISSP Domain 2 Defines Asset Security**: CISSP Domain 2 covers asset classification, ownership, and handling, giving inventory work a clear place in security programs.

### 5. Conclusion
In space systems, a complete and current inventory is the starting point for every security decision, because vulnerabilities can only be fixed in systems that can be found.

Standardized hardware bills of materials, records linked across hardware, firmware, and software, regular reconciliation with reality, AI that speeds the search, and named people who own the truth of the inventory make strategic resource management a strength.

---
# 宇宙サイバー防衛 SCD-007-1

## 戦略的な資源管理 — 軌道上と地上の衛星群のための資産台帳とハードウェア部品表

### サマリー・ダイジェスト
見つけられないものは守れません。チップや無線機に新しい脆弱性が発表されたとき、運用者は、どの衛星、地上局、予備品にそれが入っているかをすぐに答えなければなりません。2023年9月のCISAの「ハードウェア部品表」の枠組みは、販売元と購入者がハードウェアの部品について伝え合うための、一貫した繰り返し使える方法を示しています。

本論文はCISSPのドメイン2と7を宇宙システムの資産管理に適用します。台帳とハードウェア部品表をどう作り、最新に保つか、AIがその検索と照合をどう助けるかを説明し、記録の正確さには人が責任を持たなければならない理由を示します。

---
### 1. 知らないことの代償
宇宙で台帳が大切な理由:

* **脆弱性への対応は台帳にかかっている**: 部品に欠陥が報告されたとき、影響を受けるシステムを探すのに使う1時間1時間が、攻撃者に使われる時間になります。すぐにパッチを当てられない衛星ではなおさらです。
* **宇宙システムは多くの場所にまたがる**: 資産には、軌道上の宇宙機、地上局、管制のソフトウェア、試験機、倉庫の予備部品があり、多くの場合、別々のチームが管理しています。
* **記録は時とともにずれていく**: 修理、代替品の使用、改良によって、実際に取り付けられているものは変わります。記録を更新しなければ、台帳は気づかないうちに間違ったものになります。

### 2. 正しさを保つ台帳を作る
ハードウェア部品表と照合:

* **標準化されたハードウェアの記録**: CISAの枠組みに沿って、製品ごとのハードウェア部品表に、部品とその属性を、供給元と運用者が交換できる一貫した形式で記録します。
* **ハードウェア、ファームウェア、ソフトウェアを結ぶ**: ハードウェアの記録を、それが動かすファームウェアとソフトウェアと結びつけます。どの層の脆弱性でも、影響を受けるすべてのシステムまでたどれるようにするためです。
* **記録と実際を照らし合わせる**: 衛星からのテレメトリと地上システムの調査結果を定期的に台帳と比べ、食い違いは見過ごさずに調べます。

### 3. AIが探し、人が真実に責任を持つ
検索には速さを、記録には説明責任を:

* **AIが影響の分析を速める**: 脆弱性が発表されると、AIツールは台帳を探し、部品番号と版を照合して、影響を受ける資産の一覧を数分で作れます。
* **照合は誤ることがある**: 似た部品番号、抜けた項目、操作された記録によって、AIは影響を受けるシステムを見逃したり、誤った警報を出したりします。また攻撃者は、NIST AI 100-2e2025が示すように、意図的に記録を偽るかもしれません。そのため、結果は行動の前に確認します。
* **台帳の説明責任の規則（提案）**: AIは更新を提案し、食い違いを示してかまいません。しかし、飛行用ハードウェアの正式な台帳の変更や、あるシステムが重大な脆弱性の影響を受けないという判断には、名前を特定された資産の責任者の確認を必須とします。

### 4. セキュリティの専門家としての資産管理担当者
注意深く細かな仕事を大切にする:

* **台帳の仕事はセキュリティの仕事**: 正確な記録を保つ人はセキュリティチームの一員であり、その注意深い仕事が、最も大切なときに素早い対応を可能にします。
* **キャリアは強い土台から育つ**: 多くのセキュリティの専門家は、資産管理や構成管理の役割から歩み始めます。これらの役割を大切にする組織は、自動化だけに頼るのではなく、有能な防御者を育てる流れを築けます。
* **CISSPのドメイン2が資産のセキュリティを定める**: CISSPのドメイン2は、資産の分類、責任者、取り扱いを扱い、台帳の仕事にセキュリティの仕組みの中での明確な位置を与えます。

### 5. 結論
宇宙システムでは、完全で最新の台帳があらゆるセキュリティの判断の出発点です。脆弱性を直せるのは、見つけられるシステムだけだからです。

標準化されたハードウェア部品表、ハードウェア・ファームウェア・ソフトウェアにまたがって結ばれた記録、実際との定期的な照合、検索を速めるAI、そして台帳の真実に責任を持つ名前のある人々が、戦略的な資源管理を強みに変えます。
