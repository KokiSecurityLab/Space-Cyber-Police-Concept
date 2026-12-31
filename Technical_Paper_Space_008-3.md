# Space Cyber Defense SCD-008-3

## Transparency via Open Standards — Interoperable Protocols, Public Security Specifications, and Avoiding Lock-In

### Summary Digest
Open standards let different builders' systems work together: the U.S. Space Development Agency requires optical inter-satellite links on its satellites to meet a standardized protocol so that platforms from different vendors can pass data to each other, and international CCSDS standards define space data link security used across many missions.

This paper applies CISSP Domains 3 and 4 to open standards in space, explaining how public, interoperable specifications strengthen security through scrutiny and choice, where openness has limits, and why decisions about adopting or deviating from standards should be made by qualified people.

---
### 1. Why Openness Strengthens Security
Scrutiny, Choice, and Shared Improvement:

* **Public Specifications Attract Review**: When security protocols are published, researchers and engineers worldwide can examine them, finding weaknesses that a closed design might hide until attackers exploit them.
* **Interoperability Prevents Lock-In**: Standard interfaces allow operators to buy terminals, ground stations, and software from different suppliers, reducing dependence on any single vendor.
* **Common Standards Simplify Defense**: When many systems use the same protocols, improvements and patches benefit everyone, and defenders can share detection rules and lessons.

### 2. Applying Open Standards Wisely
Using Standards Without Creating New Risks:

* **Adopt Proven Security Standards**: CCSDS Space Data Link Security and NIST's post-quantum cryptography standards provide openly reviewed foundations, rather than unreviewed proprietary methods.
* **Publish Interfaces, Protect Keys**: Openness applies to how protocols work, not to secret keys or sensitive configuration, so security depends on protected keys rather than hidden designs.
* **Test Interoperability for Security**: When systems from different vendors connect, joint testing checks that authentication, encryption, and error handling work correctly across the boundary, not just that data flows.

### 3. AI, Standards Compliance, and Human Decisions
Automation in Conformance, People in Exceptions:

* **AI Can Check Conformance at Scale**: Tools can analyze configurations and traffic to confirm that systems follow the required standards and flag deviations.
* **Automated Checks Can Miss Context**: A deviation may be a legitimate engineering choice or a hidden weakness, and conformance tools can be misled by manipulated inputs as NIST AI 100-2e2025 describes, so flagged deviations are reviewed by experts.
* **Proposed Standards Deviation Rule**: AI may verify conformance and report deviations, but approving a deviation from a security standard, adopting a proprietary alternative, or delaying a standards-based upgrade requires documented approval by qualified security architects.

### 4. Standards Bodies as Shared Human Achievements
Open Participation and Global Expertise:

* **Standards Are Written by People**: Engineers and security experts from agencies, companies, and universities write and review standards, and broad participation makes them stronger and fairer.
* **Open Standards Open Careers**: Professionals who learn public standards can work across many organizations, creating a mobile and capable workforce rather than one tied to a single company's proprietary systems.
* **CISSP Supports Standards-Based Design**: CISSP Domain 3 covers secure architecture and Domain 4 covers network and communication security, helping professionals apply standards correctly.

### 5. Conclusion
Open standards make space systems more secure and more competitive by exposing designs to review, enabling interoperability, and preventing lock-in to a single provider.

Proven public standards, protected keys, security-focused interoperability testing, AI that checks conformance, and qualified people who decide on any deviation make transparency a source of strength for the whole space community.

---
# 宇宙サイバー防衛 SCD-008-3

## 公開の標準による透明性 — 相互運用できるプロトコル、公開されたセキュリティの仕様、および囲い込みの回避

### サマリー・ダイジェスト
公開の標準は、別々の製造者のシステムを一緒に働けるようにします。米国宇宙開発庁（SDA）は、自らの衛星の光の衛星間リンクに標準化されたプロトコルを満たすことを求め、別々の販売元の衛星がデータを渡し合えるようにしています。また国際的なCCSDSの標準は、多くのミッションで使われる宇宙のデータリンクのセキュリティを定めています。

本論文はCISSPのドメイン3と4を宇宙の公開の標準に適用します。公開され、相互運用できる仕様が、多くの目による確認と選択の自由によってセキュリティをどう強めるか、公開に限界があるのはどこかを説明し、標準を採用する、あるいは標準から外れるという判断は有資格の人が行うべき理由を示します。

---
### 1. 公開がセキュリティを強める理由
確認、選択、および共有の改善:

* **公開された仕様は確認を集める**: セキュリティのプロトコルが公表されれば、世界中の研究者と技術者がそれを調べ、閉じた設計なら攻撃者に突かれるまで隠れていたかもしれない弱点を見つけられます。
* **相互運用性が囲い込みを防ぐ**: 標準の接続方式があれば、運用者は端末、地上局、ソフトウェアを別々の供給元から買え、1つの販売元への依存が減ります。
* **共通の標準が防御を簡単にする**: 多くのシステムが同じプロトコルを使えば、改善やパッチは皆の役に立ち、防御側は検知の規則や教訓を共有できます。

### 2. 公開の標準を賢く使う
新しいリスクを生まずに標準を使う:

* **実績のあるセキュリティの標準を採用する**: CCSDSのSpace Data Link SecurityやNISTの耐量子暗号の標準は、確認されていない独自の方法ではなく、公開の場で確認された土台を与えます。
* **接続方式は公開し、鍵は守る**: 公開するのはプロトコルがどう動くかであって、秘密の鍵や機密性の高い設定ではありません。セキュリティは、隠された設計ではなく、守られた鍵にかかっています。
* **相互運用をセキュリティの観点で試す**: 別々の販売元のシステムをつなぐとき、データが流れるかどうかだけでなく、認証、暗号化、エラー処理が境界をまたいで正しく働くかを、合同で試験します。

### 3. AI、標準への準拠、そして人の判断
準拠の確認には自動化を、例外には人を:

* **AIは大規模に準拠を確かめられる**: ツールは、設定と通信を分析して、システムが求められる標準に従っていることを確かめ、外れている点を示せます。
* **自動の確認は文脈を見落とすことがある**: 標準から外れていることは、正当な設計上の選択であることも、隠れた弱点であることもあります。また準拠の確認ツールは、NIST AI 100-2e2025が示すように操作された入力で誤らされ得ます。そのため、示された逸脱は専門家が確認します。
* **標準からの逸脱の規則（提案）**: AIは準拠を確かめ、逸脱を報告してかまいません。しかし、セキュリティの標準からの逸脱の承認、独自の代わりの方法の採用、標準に基づく更新の先送りには、有資格のセキュリティアーキテクトの文書による承認を必須とします。

### 4. 人が共に成し遂げたものとしての標準化団体
開かれた参加と世界の専門性:

* **標準は人が書く**: 機関、企業、大学の技術者とセキュリティの専門家が標準を書き、確認しています。幅広い参加が、標準をより強く、より公正なものにします。
* **公開の標準がキャリアを開く**: 公開の標準を学んだ専門家は多くの組織で働けます。それにより、1つの企業の独自のシステムに縛られるのではなく、動きやすく有能な人材の層が生まれます。
* **CISSPが標準に基づく設計を支える**: CISSPのドメイン3は安全なアーキテクチャを、ドメイン4はネットワークと通信のセキュリティを扱い、専門家が標準を正しく使う助けになります。

### 5. 結論
公開の標準は、設計を確認の目にさらし、相互運用を可能にし、単一の事業者への囲い込みを防ぐことで、宇宙システムをより安全に、より競争力のあるものにします。

実績のある公開の標準、守られた鍵、セキュリティに焦点を当てた相互運用の試験、準拠を確かめるAI、そしてあらゆる逸脱を決める有資格の人々が、透明性を宇宙のコミュニティ全体の力の源にします。
