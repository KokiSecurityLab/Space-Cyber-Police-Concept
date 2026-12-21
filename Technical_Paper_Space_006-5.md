# Space Cyber Defense SCD-006-5

## Symbiosis of Mind and Shell — Coordinating Thermal, Power, and Compute Management Without Opening Side Channels

### Summary Digest
Orbital processors must constantly balance computation against power and heat, and research on Earth has shown that the same balancing can leak secrets: the Hertzbleed attack, published in 2022, demonstrated that dynamic voltage and frequency scaling on modern processors can turn power side-channel attacks into timing attacks that a remote attacker can observe.

This paper applies CISSP Domains 3 and 4 to the coordination of thermal, power, and compute management in orbital data centers, explaining how this "symbiosis of mind and shell" improves efficiency, how it can create side channels between workloads, and why its policies must be set and reviewed by qualified people.

---
### 1. Why Mind and Shell Must Work Together
Compute, Power, and Heat as One System:

* **Heat Has Nowhere to Go but Out**: In the vacuum of space, heat can leave only through radiators, so processors must slow down when they run hot and speed up when there is margin.
* **Power Shapes Performance**: The amount of energy available in each orbit limits how much computing can be done, so management systems continuously adjust processor speed, voltage, and workload placement.
* **Coordination Raises Efficiency**: When thermal, power, and compute controllers share information, an orbital data center can do more useful work per orbit without damaging hardware.

### 2. When Management Becomes a Leak
Side Channels in Shared Orbital Compute:

* **Frequency Changes Can Reveal Data**: Hertzbleed showed that frequency adjustments can depend on the data being processed, allowing an attacker to infer secrets from timing differences without any power measurement interface.
* **Shared Platforms Increase Exposure**: As orbital data centers serve multiple customers, one tenant's workload might observe changes in temperature, frequency, or timing caused by another tenant's computations.
* **Management Interfaces Are Powerful Targets**: Whoever can change thermal or power policies can slow, overheat, or starve workloads, so these interfaces require the same protection as security controls.

### 3. Protecting the Symbiosis
Isolation, Noise, and Human-Set Policies:

* **Separate Sensitive Workloads**: Cryptographic operations and high-value AI models run on dedicated processors or isolated time slots, reducing what other tenants can observe.
* **Limit Observable Signals**: Fine-grained temperature, power, and frequency readings are restricted to the platform operator, and timing of shared services can be made more uniform to reduce leakage.
* **Proposed Management Policy Rule**: AI-driven controllers may adjust frequency, voltage, and placement within approved policies, but those policies, including which tenants may share hardware and which telemetry they can see, are set and reviewed by qualified security and platform engineers, since AI optimizers can be manipulated in the ways described in NIST AI 100-2e2025.

### 4. Specialists in a New Kind of Infrastructure
Hardware Security, Operations, and Shared Learning:

* **Side-Channel Expertise Is Rare and Valuable**: Understanding how physical behavior leaks information requires knowledge of hardware, cryptography, and operations, and orbital compute will need many more people with these skills.
* **Research Benefits From Open Collaboration**: Discoveries such as Hertzbleed came from academic researchers sharing findings with industry, showing that broad, open participation strengthens security more than reliance on a few closed teams.
* **CISSP Brings These Concerns Together**: CISSP Domain 3 covers side channels and secure architecture, and Domain 4 covers isolation in shared environments, helping teams design management systems that are efficient and safe.

### 5. Conclusion
Coordinating heat, power, and computation is essential for orbital data centers, but the same coordination can leak information between workloads or become a powerful point of control for attackers.

Isolation of sensitive workloads, restricted management telemetry, protected management interfaces, AI controllers that operate within human-set policies, and specialists who understand side channels keep the symbiosis of mind and shell both efficient and secure.

---
# 宇宙サイバー防衛 SCD-006-5

## 頭脳と殻の共生 — サイドチャネルを開かずに熱、電力、計算の管理を協調させる

### サマリー・ダイジェスト
軌道上のプロセッサーは、計算と電力、熱の釣り合いを絶えずとらなければなりません。そして地上の研究は、この同じ釣り合いが秘密を漏らし得ることを示しています。2022年に発表された「Hertzbleed」攻撃は、現代のプロセッサーの電圧と周波数の動的な調整によって、電力のサイドチャネル攻撃が、遠隔の攻撃者にも観測できるタイミングの攻撃に変わり得ることを示しました。

本論文はCISSPのドメイン3と4を、軌道上のデータセンターの熱、電力、計算の管理の協調に適用します。この「頭脳と殻の共生」が効率をどう高めるか、それが処理の間にどのようにサイドチャネル（本来の経路以外の情報の漏れ道）を生み得るかを説明し、その方針を有資格の人が定め、見直さなければならない理由を示します。

---
### 1. 頭脳と殻が協力しなければならない理由
1つのシステムとしての計算、電力、熱:

* **熱は外へ出す以外に行き場がない**: 宇宙の真空の中では、熱はラジエーターを通してしか逃げられません。そのため、プロセッサーは熱くなれば速度を落とし、余裕があれば速度を上げる必要があります。
* **電力が性能を形づくる**: 周回ごとに使えるエネルギーの量が計算の量を制限するため、管理システムはプロセッサーの速度、電圧、処理の配置を絶えず調整します。
* **協調が効率を高める**: 熱、電力、計算の制御装置が情報を共有すれば、軌道上のデータセンターは機器を傷めることなく、周回ごとにより多くの有益な仕事ができます。

### 2. 管理が漏れ口になるとき
共有される軌道上の計算のサイドチャネル:

* **周波数の変化がデータを明かし得る**: Hertzbleedは、周波数の調整が処理中のデータに左右され得ることを示し、攻撃者が電力を測る手段なしに、タイミングの違いから秘密を推し量れることを明らかにしました。
* **共有の基盤は危険を高める**: 軌道上のデータセンターが複数の利用者に使われるようになると、ある利用者の処理が、別の利用者の計算によって生じた温度、周波数、タイミングの変化を観測できるかもしれません。
* **管理の窓口は強力な標的**: 熱や電力の方針を変えられる者は、処理を遅くしたり、過熱させたり、電力不足にしたりできます。そのため、これらの窓口はセキュリティの統制と同じ保護を必要とします。

### 3. 共生を守る
分離、雑音、および人が定める方針:

* **機密性の高い処理を分ける**: 暗号の処理や価値の高いAIモデルは、専用のプロセッサーや隔離された時間枠で動かし、ほかの利用者が観測できるものを減らします。
* **観測できる信号を限る**: 細かな温度、電力、周波数の値は基盤の運用者だけが見られるようにし、共有のサービスの応答時間はより均一にして、漏れを減らすことができます。
* **管理方針の規則（提案）**: AIによる制御装置は、承認された方針の範囲内で周波数、電圧、配置を調整してかまいません。しかし、どの利用者がハードウェアを共有してよいか、どのテレメトリを見てよいかを含むその方針は、有資格のセキュリティと基盤の技術者が定め、見直します。NIST AI 100-2e2025が示すように、AIの最適化は操作され得るからです。

### 4. 新しい種類のインフラの専門家
ハードウェアのセキュリティ、運用、および共有される学び:

* **サイドチャネルの専門性は希少で価値が高い**: 物理的なふるまいがどう情報を漏らすかを理解するには、ハードウェア、暗号、運用の知識が必要であり、軌道上の計算はそうした技能を持つ人をさらに多く必要とします。
* **研究は開かれた協力から恩恵を受ける**: Hertzbleedのような発見は、大学の研究者が産業界と成果を共有したことから生まれました。少数の閉じたチームに頼るよりも、幅広い開かれた参加がセキュリティを強くすることを示しています。
* **CISSPがこれらの関心をまとめる**: CISSPのドメイン3はサイドチャネルと安全なアーキテクチャを、ドメイン4は共有環境での分離を扱い、効率的で安全な管理システムを設計する助けになります。

### 5. 結論
熱、電力、計算の協調は軌道上のデータセンターに欠かせませんが、同じ協調が処理の間で情報を漏らしたり、攻撃者にとっての強力な制御の拠点になったりすることがあります。

機密性の高い処理の分離、限られた管理のテレメトリ、守られた管理の窓口、人が定めた方針の中で動くAIの制御装置、そしてサイドチャネルを理解する専門家が、頭脳と殻の共生を、効率的で安全なものに保ちます。
