# Space Cyber Defense SCD-008-4

## Accessibility vs. Fortification — Balancing Open Space Data With Security Through Tiered Access and Human Judgment

### Summary Digest
Open access to space data can create enormous public value: after the U.S. Geological Survey made Landsat imagery free and open in 2008, downloads soared, and the agency reported that Landsat images provide domestic and international users an estimated 3.45 billion dollars in economic benefit each year.

This paper applies CISSP Domains 1 and 2 to the tension between openness and protection, explaining how space operators can keep data and services widely accessible while protecting the systems and information that must not be exposed, and why the lines between open and restricted must be drawn by accountable people.

---
### 1. The Value and the Risk of Openness
Why Both Sides Matter:

* **Open Data Expands Who Benefits**: Free access allowed scientists, farmers, governments, and students to use data they could not previously afford, and similar policies spread to programs such as Europe's Copernicus.
* **Some Information Enables Attacks**: Detailed ground station locations, command formats, software versions, or real-time positions of sensitive assets can help attackers plan intrusions or physical harm.
* **Over-Protection Has Costs Too**: Locking down data unnecessarily slows science, weakens disaster response, and concentrates benefits among those who can pay or who already have access.

### 2. Designing Tiered Access
Open by Default, Protected by Design:

* **Classify Data by Harm, Not by Habit**: Each dataset is assessed for the realistic harm its release could cause, and only data with significant risk is restricted, consistent with CISSP Domain 2 asset classification.
* **Separate the Data From the Controls**: Public data services are isolated from command and control systems, so that opening access to information never opens a path into operations.
* **Protect the Integrity of Open Data**: Even freely available data must be authentic, so open datasets are signed and their provenance is recorded, preventing manipulated versions from spreading.

### 3. AI-Assisted Classification, Human Boundaries
Automation Helps, People Decide:

* **AI Can Screen Large Releases**: Before data is published, AI tools can scan for sensitive details, such as precise facility coordinates or embedded credentials, that should not be released.
* **Screening Can Fail in Both Directions**: Models may miss sensitive content or block valuable data unnecessarily, and they can be manipulated as NIST AI 100-2e2025 describes, so their recommendations are reviewed.
* **Proposed Access Boundary Rule**: AI may recommend classification and flag sensitive content, but restricting previously open data, opening previously restricted data, or changing access tiers for whole categories requires approval by a data owner and a security officer, with public reasons stated where possible.

### 4. People Who Balance Openness and Protection
Judgment, Ethics, and Shared Benefit:

* **Balancing Requires Experience**: Data stewards, security professionals, and scientists together understand both the value of openness and the risks of exposure, a balance that cannot be reduced to an automated rule.
* **Openness Spreads Opportunity**: Freely available data supports students, researchers, and businesses worldwide, widening who can build careers in space-related fields.
* **CISSP Supports Responsible Data Governance**: CISSP Domain 1 covers governance and ethics and Domain 2 covers data classification and handling, helping professionals set fair and secure access policies.

### 5. Conclusion
Openness and protection are both essential in space, because open data creates broad public benefit while some information must be shielded from those who would misuse it.

Classification based on real harm, separation of data from controls, protected integrity for open datasets, AI-assisted screening, and accountable people who draw the boundaries keep space data both accessible and secure.

---
# 宇宙サイバー防衛 SCD-008-4

## 開かれた利用と守りの強化 — 段階的なアクセスと人の判断によって、宇宙のデータの公開とセキュリティを両立させる

### サマリー・ダイジェスト
宇宙のデータを開かれたものにすると、大きな公共の価値が生まれます。米国地質調査所（USGS）が2008年にランドサットの画像を無料で公開すると、ダウンロードは急増しました。同所は、ランドサットの画像が国内外の利用者に年間推定34億5,000万ドルの経済的な恩恵をもたらしていると報告しています。

本論文はCISSPのドメイン1と2を、公開と保護の間の緊張に適用します。宇宙の事業者が、さらしてはならないシステムと情報を守りながら、データとサービスをどう広く使えるようにしておけるかを説明し、公開と制限の境界線は説明責任を負う人が引かなければならない理由を示します。

---
### 1. 公開の価値とリスク
両方が大切な理由:

* **公開のデータが恩恵を受ける人を広げる**: 無料で使えるようになったことで、科学者、農家、政府、学生が、以前は手が届かなかったデータを使えるようになりました。同じような方針は、欧州のコペルニクス計画などにも広がりました。
* **攻撃を可能にする情報もある**: 地上局の詳しい場所、指令の形式、ソフトウェアの版、機密性の高い資産のリアルタイムの位置は、攻撃者が侵入や物理的な害を計画する手助けになり得ます。
* **守りすぎにも代償がある**: 必要もないのにデータを閉じると、科学が遅れ、災害への対応が弱まり、恩恵が、お金を払える人やすでにアクセスを持つ人に集中します。

### 2. 段階的なアクセスの設計
基本は公開、設計で保護:

* **慣習ではなく害でデータを分類する**: それぞれのデータについて、公開した場合に現実に起こり得る害を評価し、大きなリスクのあるデータだけを制限します。これはCISSPのドメイン2の資産の分類の考え方に沿うものです。
* **データと制御を分ける**: 公開のデータのサービスは指令と制御のシステムから切り離し、情報へのアクセスを開くことが、運用への道を開くことにならないようにします。
* **公開データの完全性を守る**: 自由に使えるデータでも本物でなければならないため、公開のデータには署名をつけ、その来歴を記録し、操作された版が広がるのを防ぎます。

### 3. AIに支えられた分類と、人が決める境界
自動化が助け、人が決める:

* **AIは大量の公開前の点検ができる**: データを公開する前に、AIツールは、施設の正確な座標や埋め込まれた資格情報など、公開すべきでない機密性の高い細部を探せます。
* **点検はどちらの方向にも失敗し得る**: モデルは機密性の高い内容を見逃したり、価値のあるデータを不必要に止めたりすることがあり、NIST AI 100-2e2025が示すように操作されることもあります。そのため、その推奨は確認します。
* **アクセスの境界の規則（提案）**: AIは分類を推奨し、機密性の高い内容を示してかまいません。しかし、これまで公開していたデータを制限すること、これまで制限していたデータを公開すること、分類全体のアクセスの段階を変えることには、データの責任者とセキュリティ担当者の承認を必須とし、できるかぎり公に理由を示します。

### 4. 公開と保護の釣り合いをとる人々
判断、倫理、および共有される恩恵:

* **釣り合いをとるには経験が要る**: データの管理者、セキュリティの専門家、科学者は一緒になって、公開の価値とさらすことのリスクの両方を理解します。この釣り合いは、自動の規則に置き換えられるものではありません。
* **公開が機会を広げる**: 自由に使えるデータは、世界中の学生、研究者、企業を支え、宇宙に関わる分野でキャリアを築ける人の幅を広げます。
* **CISSPが責任あるデータの統治を支える**: CISSPのドメイン1はガバナンスと倫理を、ドメイン2はデータの分類と取り扱いを扱い、専門家が公正で安全なアクセスの方針を定める助けになります。

### 5. 結論
宇宙では公開と保護の両方が欠かせません。開かれたデータは幅広い公共の恩恵を生む一方で、一部の情報は悪用しようとする者から守らなければならないからです。

現実の害に基づく分類、データと制御の分離、公開データの守られた完全性、AIに支えられた点検、そして境界を引く説明責任のある人々が、宇宙のデータを使いやすく、しかも安全なものに保ちます。
