# Space Cyber Defense SCD-004-3

## Identifying the Malicious Node — Trust Scoring, Corroboration, and Fair Review Before a Satellite Is Treated as Compromised

### Summary Digest
In a constellation where satellites relay data and warnings for each other, a single compromised node can spread false information, drop traffic, or impersonate a neighbor, so the fleet needs a way to recognize a misbehaving member without accusing healthy satellites on weak evidence.

This paper applies CISSP Domains 5 and 7 to the identification of malicious nodes, using trust scores built from multiple independent observations, AI that helps weigh evidence, and human review before any satellite is formally declared compromised and removed from the network.

---
### 1. How a Compromised Node Can Harm the Fleet
Insider Threats Inside the Constellation:

* **Spreading False Warnings**: A compromised satellite can report attacks that are not happening, pushing neighbors into unnecessary defensive modes and wasting operator attention.
* **Quietly Dropping or Altering Traffic**: A node that forwards data for others can delete or change messages, especially in mesh networks where many paths pass through it.
* **Impersonation and Collusion**: An attacker may use stolen keys to pose as a trusted satellite, and several compromised nodes can vouch for each other to appear legitimate.

### 2. Building Trust From Independent Evidence
Scores, Signals, and Corroboration:

* **Trust Is Earned From Behavior**: Each satellite's trust score reflects whether its reports match independent measurements, whether the traffic it forwards arrives intact, and whether its own telemetry looks normal.
* **Use Evidence the Suspect Cannot Control**: Ground-based tracking, ranging measurements, and transmitter fingerprints provide checks that a compromised satellite cannot easily forge, as discussed in SCD-002-2.
* **Require Agreement From Several Sources**: A node's trust falls significantly only when several independent observers agree on the problem, which reduces the chance that a few colluding nodes can frame a healthy neighbor.

### 3. AI Weighs Evidence, People Decide
Fairness, Reversibility, and Accountability:

* **AI Can Combine Many Weak Signals**: Models can merge small inconsistencies across many observations into a clear picture, highlighting a node whose behavior has slowly diverged from its peers.
* **Scoring Systems Can Be Gamed**: Attackers who understand the trust model may behave perfectly while being watched and misbehave only at certain times, or may try to poison the data the model learns from, risks described in NIST AI 100-2e2025.
* **Proposed Compromise Declaration Rule**: Automated trust scores may limit what a low-trust node is allowed to relay, but formally declaring a satellite compromised, revoking its keys, or removing it from the network requires a qualified analyst to review the evidence and record the decision.

### 4. Investigators Who Protect the Innocent
Careful Analysis and Professional Ethics:

* **False Accusations Have Costs**: Wrongly isolating a healthy satellite interrupts service for customers and wastes resources, so investigators who weigh evidence carefully are as important as tools that detect quickly.
* **Investigation Skills Must Be Developed Widely**: Analysts from many backgrounds can learn to evaluate trust evidence, and training them builds a fair, capable workforce rather than depending on automated verdicts or a few experts.
* **CISSP Supports Sound Identity Decisions**: CISSP Domain 5 covers identity and access management, including how trust is granted and revoked, and Domain 7 covers investigations, giving teams a disciplined approach to these decisions.

### 5. Conclusion
A compromised satellite inside the fleet can do great harm, but treating every anomaly as an attack can harm innocent satellites and the people who depend on them.

Trust scores built from independent evidence, AI that weighs many signals, and qualified people who make the final call allow the swarm to remove the real intruder while protecting its healthy members.

---
# 宇宙サイバー防衛 SCD-004-3

## 悪意のあるノードを見分ける — 信頼スコア、裏づけ、および衛星を侵害されたと扱う前の公正な確認

### サマリー・ダイジェスト
衛星同士がデータや警告を中継し合う衛星群では、侵害された1基が偽の情報を広め、通信を捨て、隣の衛星になりすますことがあります。そのため衛星群には、弱い証拠で健全な衛星を疑うことなく、問題のある仲間を見分ける方法が必要です。

本論文はCISSPのドメイン5と7を悪意のあるノードの特定に適用します。複数の独立した観測から作る信頼スコア、証拠の重みづけを助けるAI、そして衛星を正式に侵害されたと宣言してネットワークから外す前の人による確認を組み合わせます。

---
### 1. 侵害されたノードが衛星群を傷つける仕組み
衛星群の中の内部の脅威:

* **偽の警告を広める**: 侵害された衛星は、起きていない攻撃を報告し、近くの衛星を不要な防御モードに追い込み、運用者の注意を無駄にさせます。
* **通信をひそかに捨てたり変えたりする**: ほかの衛星のためにデータを中継するノードは、メッセージを消したり書き換えたりできます。多くの経路がそこを通るメッシュ網では、とくに影響が大きくなります。
* **なりすましと共謀**: 攻撃者は盗んだ鍵で信頼された衛星になりすますことがあり、侵害された複数のノードが互いを保証し合って、正当に見せかけることもあります。

### 2. 独立した証拠から信頼を築く
スコア、信号、および裏づけ:

* **信頼はふるまいによって得られる**: 各衛星の信頼スコアは、その報告が独立した測定と合っているか、中継した通信が無傷で届いているか、自分のテレメトリが正常に見えるかを反映します。
* **疑われている衛星が操作できない証拠を使う**: 地上からの追跡、測距の測定値、SCD-002-2で扱った送信機の指紋は、侵害された衛星が簡単には偽造できない確認の手段になります。
* **複数の情報源の一致を求める**: ノードの信頼を大きく下げるのは、複数の独立した観測者が問題について一致したときだけにします。そうすれば、共謀した少数のノードが健全な隣人に罪を着せる可能性が小さくなります。

### 3. AIが証拠を重みづけし、人が決める
公正さ、元に戻せること、および説明責任:

* **AIは多くの弱い信号を組み合わせられる**: モデルは、多くの観測にまたがる小さな食い違いをまとめて、ふるまいが少しずつ仲間からずれていったノードをはっきり示せます。
* **スコアの仕組みはごまかされ得る**: 信頼のモデルを理解した攻撃者は、見られている間は完璧にふるまい、特定のときだけ悪事をはたらくかもしれません。また、モデルが学ぶデータを汚染しようとするかもしれません。これはNIST AI 100-2e2025が示すリスクです。
* **侵害の宣言の規則（提案）**: 自動の信頼スコアによって、信頼の低いノードが中継できるものを制限してかまいません。しかし、衛星を正式に侵害されたと宣言すること、その鍵を失効させること、ネットワークから外すことには、有資格の分析担当者が証拠を確認し、判断を記録することを必須とします。

### 4. 罪のない衛星を守る調査担当者
注意深い分析と職業倫理:

* **誤った告発には代償がある**: 健全な衛星を誤って隔離すると、利用者へのサービスが途切れ、資源が無駄になります。そのため、証拠を注意深く重みづけする調査担当者は、素早く検知するツールと同じくらい大切です。
* **調査の技能を広く育てる**: さまざまな経歴を持つ分析担当者が、信頼の証拠を評価する方法を学べます。その人たちを育てることで、自動の判定や少数の専門家に頼るのではなく、公正で有能な人材の層ができます。
* **CISSPが健全なIDの判断を支える**: CISSPのドメイン5は、信頼をどう与え、どう取り消すかを含むIDとアクセスの管理を扱い、ドメイン7は調査を扱います。それにより、チームはこうした判断に規律をもって取り組めます。

### 5. 結論
衛星群の中の侵害された衛星は大きな害をもたらし得ます。しかし、あらゆる異常を攻撃として扱えば、罪のない衛星とそれに頼る人々を傷つけてしまいます。

独立した証拠から作る信頼スコア、多くの信号を重みづけするAI、そして最終的な判断を下す有資格の人がそろうことで、群れは健全な仲間を守りながら、本当の侵入者を取り除けます。
