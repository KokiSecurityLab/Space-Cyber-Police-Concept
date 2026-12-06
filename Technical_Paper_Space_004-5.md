# Space Cyber Defense SCD-004-5

## Collective Learning Across the Swarm — Securing Federated Learning in Satellite Constellations Against Poisoned Updates

### Summary Digest
Satellites are beginning to learn together: a November 2025 study presented the first systematic feasibility analysis of adapting off-the-shelf federated learning algorithms to satellite constellations, evaluating 768 constellation configurations, because downlinking all raw data for central training is often impractical.

This paper applies CISSP Domains 3 and 8 to collective learning across a swarm, explaining how federated learning lets satellites improve shared AI models without sending raw data, why a compromised satellite could poison those models, and why people must approve each new global model before it is deployed across the fleet.

---
### 1. Why Satellites Learn Together
Bandwidth, Privacy, and Local Knowledge:

* **Raw Data Is Too Large to Send Home**: Imaging and sensing satellites generate far more data than their downlinks can carry, so training models on board and sharing only model updates saves scarce bandwidth.
* **Local Experience Improves the Whole Fleet**: Each satellite sees different regions and conditions, and combining what each one learns can produce models that detect threats or anomalies better than any single satellite could.
* **Raw Data Can Stay Where It Was Collected**: Because only model updates are shared, sensitive imagery or telemetry can remain on board, which can reduce some privacy and security exposure.

### 2. How Collective Learning Can Be Poisoned
A Single Bad Contributor Can Spread Harm:

* **Poisoned Updates and Hidden Backdoors**: Research on on-orbit AI notes that a compromised satellite may attempt model poisoning or backdoor insertion, sending updates that make the shared model miss certain attacks or behave wrongly under specific conditions.
* **Unusual Data Is Not Always Malicious**: Satellites in different orbits legitimately see very different data, which makes it harder to tell a poisoned update from an honest but unusual one.
* **Links Can Be Attacked Too**: Biased or falsified updates may also be injected through cyberattacks on inter-satellite or satellite-to-ground links, so update integrity depends on secure communication as well as trustworthy nodes.

### 3. Protecting the Shared Model
Robust Aggregation, Validation, and Human Approval:

* **Authenticate and Limit Each Contribution**: Every update is signed by the contributing satellite, and robust aggregation methods limit how much any single update can change the shared model.
* **Validate Before Deployment**: Each new global model is tested against trusted datasets and known attack scenarios on the ground, consistent with the poisoning and backdoor risks described in NIST AI 100-2e2025, and compared with the previous version for unexpected changes.
* **Proposed Model Release Rule**: Satellites may train locally and submit updates automatically, but releasing a new global model to the fleet requires approval by a qualified AI security reviewer, with the ability to roll back to the previous model at any time.

### 4. People Who Keep Shared Intelligence Trustworthy
AI Security Skills and Broad Participation:

* **AI Security Is a Human Profession**: Evaluating whether a model has been poisoned requires people who understand both machine learning and security, a growing field that needs many trained professionals.
* **Opportunity Beyond a Small Elite**: Training engineers, analysts, and researchers from many backgrounds in AI security spreads the ability to audit models, so that trust in shared intelligence does not rest on a few organizations or individuals.
* **CISSP Connects AI to Secure Development**: CISSP Domain 8 covers secure software development, and its principles of change control, testing, and approval apply directly to how AI models are trained and released.

### 5. Conclusion
Federated learning allows a constellation to grow smarter together without sending all of its raw data to the ground, but it also lets a single compromised satellite try to poison the knowledge of the whole fleet.

Signed contributions, robust aggregation, careful validation, and human approval of every model release keep collective learning a source of strength rather than a hidden weakness.

---
# 宇宙サイバー防衛 SCD-004-5

## 群れ全体での共同学習 — 汚染された更新から衛星群の連合学習を守る

### サマリー・ダイジェスト
衛星は一緒に学び始めています。2025年11月のある研究は、市販の連合学習のアルゴリズムを衛星群に適用できるかについて、初めての体系的な実現可能性の分析を示し、768通りの衛星群の構成を評価しました。中央で学習させるためにすべての生データを地上へ送ることが、多くの場合現実的ではないからです。

本論文はCISSPのドメイン3と8を群れ全体での共同学習に適用します。連合学習によって、衛星が生データを送らずに共有のAIモデルを改善できる仕組み、侵害された衛星がそのモデルを汚染し得る理由、そして新しい全体のモデルを衛星群に配る前に、人が一つ一つ承認しなければならない理由を説明します。

---
### 1. 衛星が一緒に学ぶ理由
通信容量、プライバシー、およびその場の知識:

* **生データは大きすぎて送れない**: 撮影や観測をする衛星は、ダウンリンクで運べるよりはるかに多くのデータを生み出します。搭載機でモデルを学習させ、モデルの更新だけを共有すれば、限られた通信容量を節約できます。
* **その場の経験が衛星群全体をよくする**: 衛星はそれぞれ違う地域と条件を見ています。各衛星が学んだことを組み合わせれば、どの1基よりも上手に脅威や異常を見つけるモデルを作れます。
* **生データは集めた場所にとどめられる**: 共有するのはモデルの更新だけなので、機密性の高い画像やテレメトリを搭載機に残せます。それにより、プライバシーとセキュリティ上の危険の一部を減らせます。

### 2. 共同学習が汚染される仕組み
1つの悪い参加者が害を広げる:

* **汚染された更新と隠れた裏口**: 軌道上のAIについての研究は、侵害された衛星がモデルの汚染や裏口（バックドア）の埋め込みを試みる可能性を指摘しています。共有のモデルが特定の攻撃を見逃したり、特定の条件で誤った動作をしたりするような更新を送るのです。
* **普段と違うデータが常に悪意とは限らない**: 異なる軌道の衛星は、正当にまったく違うデータを見ています。そのため、汚染された更新と、正直だけれど普段と違う更新とを見分けるのは難しくなります。
* **通信経路も攻撃され得る**: 偏った更新や偽の更新は、衛星間や衛星と地上の間の通信へのサイバー攻撃によって注入されることもあります。そのため更新の完全性は、信頼できるノードだけでなく、安全な通信にもかかっています。

### 3. 共有のモデルを守る
頑健な集約、検証、および人の承認:

* **それぞれの寄与を認証し、制限する**: すべての更新は送った衛星が署名し、頑健な集約の方法によって、1つの更新が共有のモデルを変えられる量を制限します。
* **配る前に検証する**: 新しい全体のモデルは、NIST AI 100-2e2025が示す汚染や裏口のリスクを踏まえて、地上で信頼できるデータと既知の攻撃の場面を使って試験し、予期しない変化がないか前の版と比べます。
* **モデル公開の規則（提案）**: 衛星は搭載機で学習し、更新を自動で送ってかまいません。しかし、新しい全体のモデルを衛星群に公開するには、有資格のAIセキュリティの確認者の承認を必須とし、いつでも前のモデルに戻せるようにします。

### 4. 共有の知能を信頼できるものに保つ人々
AIセキュリティの技能と幅広い参加:

* **AIセキュリティは人の職業**: モデルが汚染されていないかを評価するには、機械学習とセキュリティの両方を理解する人が必要です。これは、訓練された多くの専門家を必要とする、成長している分野です。
* **一握りの精鋭を超えた機会**: さまざまな経歴を持つ技術者、分析担当者、研究者をAIセキュリティについて育てれば、モデルを監査する力が広がり、共有の知能への信頼が少数の組織や個人だけに頼らずに済みます。
* **CISSPがAIを安全な開発に結びつける**: CISSPのドメイン8は安全なソフトウェア開発を扱います。その変更管理、試験、承認の原則は、AIモデルをどう学習させ、どう公開するかにそのまま当てはまります。

### 5. 結論
連合学習によって、衛星群はすべての生データを地上に送ることなく、一緒に賢くなれます。しかしそれは同時に、侵害された1基の衛星が、衛星群全体の知識を汚染しようとすることも可能にします。

署名された寄与、頑健な集約、注意深い検証、そしてすべてのモデル公開への人の承認が、共同学習を、隠れた弱点ではなく、力の源であり続けさせます。
