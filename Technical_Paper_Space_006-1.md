# Space Cyber Defense SCD-006-1

## Hardening the Central Brain — Telling Radiation Upsets From Attacks and Building Fault-Tolerant Orbital Processors

### Summary Digest
Space radiation is a constant source of errors for orbital computers: high-energy particles can flip bits in memory and corrupt AI training, and when Google tested its Trillium TPUs under a proton beam, it reported no hard failures from total ionizing dose up to 15 krad(Si) while noting that in-orbit data was still needed.

This paper applies CISSP Domain 3 to fault-tolerant orbital processors, explaining how radiation effects can mask or mimic cyberattacks, how hardware and software techniques contain errors, and why the classification of unusual errors as natural or hostile should rest with qualified engineers.

---
### 1. When Nature and Attackers Look Alike
Why Radiation Complicates Security:

* **Random Bit Flips Are Normal in Orbit**: Single-event upsets change stored values without warning, so occasional corrupted data or unexpected resets are expected in space.
* **Attackers Can Hide Behind Noise**: An intruder who alters memory, models, or configuration might hope operators will blame radiation, delaying investigation.
* **Faults Can Also Be Induced Deliberately**: Fault-injection attacks on Earth use voltage glitches or electromagnetic pulses to make processors skip security checks, and orbital systems must assume similar techniques could be attempted through power or command manipulation.

### 2. Containing Errors by Design
Detection, Correction, and Redundancy:

* **Error-Correcting Memory and Scrubbing**: Error-correcting codes fix single-bit errors and detect larger ones, while periodic memory scrubbing finds and repairs errors before they accumulate.
* **Redundant Computation for Critical Results**: Important calculations, such as control decisions or security checks, are run on more than one processor or more than once, and results that disagree are discarded and logged.
* **Integrity Checks on Models and Code**: AI model weights and software images carry cryptographic hashes that are checked periodically, so a change that radiation cannot explain, such as a precisely altered set of values, stands out as possible tampering.

### 3. Classifying Errors With Human Judgment
AI Analysis and Accountable Conclusions:

* **AI Can Separate Patterns From Noise**: Models that learn the normal rate and pattern of radiation upsets, which rise during solar storms and over regions such as the South Atlantic Anomaly, can flag errors that do not fit natural behavior.
* **Error Classifiers Can Be Fooled**: An attacker who understands the classifier could shape tampering to look like random upsets, so classifiers are combined with integrity checks that radiation cannot satisfy, following the evasion risks described in NIST AI 100-2e2025.
* **Proposed Error Classification Rule**: Automated systems may correct and log errors and restore corrupted data from trusted copies, but concluding that an error pattern is an attack, or dismissing a suspicious pattern as radiation, requires review by a qualified engineer who examines the evidence.

### 4. Engineers Who Understand Both Physics and Security
Rare Skills Worth Developing:

* **Radiation Effects Expertise Is Specialized**: Engineers who understand how particles affect electronics are essential for designing and interpreting orbital compute, and their knowledge complements security analysis.
* **Cross-Training Builds Resilient Teams**: Teaching security analysts about radiation effects and radiation engineers about attacks builds a broad pool of people who can recognize when something is wrong, rather than relying on a few experts.
* **CISSP Supports Secure Hardware Design**: CISSP Domain 3 covers secure design principles, including fault tolerance and integrity mechanisms, providing a shared basis for hardware and security teams.

### 5. Conclusion
In orbit, radiation constantly creates errors that can hide or imitate attacks, so orbital processors must correct natural faults while exposing deliberate tampering.

Error-correcting memory, redundant computation, cryptographic integrity checks, AI that learns natural error patterns, and qualified engineers who make the final classification give the central brain of an orbital data center the armor it needs.

---
# 宇宙サイバー防衛 SCD-006-1

## 中央の頭脳を強くする — 放射線による誤動作と攻撃を見分け、故障に強い軌道上のプロセッサーを作る

### サマリー・ダイジェスト
宇宙の放射線は、軌道上のコンピューターにとって、絶え間ない誤りの原因です。高エネルギーの粒子はメモリーのビットを反転させ、AIの学習を壊すことがあります。GoogleがTrillium TPUに陽子線を当てて試験したとき、15 krad(Si)までの総電離線量で致命的な故障はなかったと報告しましたが、軌道上でのデータはまだ必要だとしています。

本論文はCISSPのドメイン3を、故障に強い軌道上のプロセッサーに適用します。放射線の影響がサイバー攻撃を隠したり、まねたりする仕組み、ハードウェアとソフトウェアの技術で誤りを封じ込める方法を説明します。そして、普段と違う誤りが自然のものか敵対的なものかの分類は、有資格の技術者が行うべき理由を示します。

---
### 1. 自然と攻撃者が似て見えるとき
放射線がセキュリティを難しくする理由:

* **軌道上ではビットの反転は普通のこと**: 粒子による一時的な誤動作（シングルイベントアップセット）は、前ぶれなく記憶された値を変えます。そのため、宇宙では、ときおりのデータの破損や予期しない再起動は想定の範囲内です。
* **攻撃者は雑音の陰に隠れ得る**: メモリー、モデル、設定を書き換えた侵入者は、運用者が放射線のせいにして調査が遅れることを期待するかもしれません。
* **故障は意図的に起こされることもある**: 地上での故障注入攻撃は、電圧の瞬間的な乱れや電磁パルスを使って、プロセッサーにセキュリティの確認を飛ばさせます。軌道上のシステムも、電力や指令の操作を通じて同じような手法が試みられ得ると想定しなければなりません。

### 2. 設計によって誤りを封じ込める
検出、訂正、および冗長化:

* **誤り訂正メモリーと定期的な点検**: 誤り訂正の符号は1ビットの誤りを直し、より大きな誤りを検出します。また定期的なメモリーの点検（スクラビング）は、誤りがたまる前に見つけて直します。
* **重要な結果の冗長な計算**: 制御の判断やセキュリティの確認などの重要な計算は、複数のプロセッサーで、あるいは複数回行い、一致しない結果は捨てて記録します。
* **モデルとコードの完全性の確認**: AIモデルの重みとソフトウェアのイメージには暗号のハッシュ値を付けて定期的に確かめます。値の一組が正確に書き換えられているなど、放射線では説明できない変化は、改ざんの可能性として目立ちます。

### 3. 人の判断による誤りの分類
AIの分析と説明責任のある結論:

* **AIはパターンと雑音を分けられる**: 放射線による誤動作のふつうの頻度とパターンを学んだモデルは、太陽嵐のときや南大西洋異常帯などの上空で誤りが増えることを踏まえて、自然のふるまいに合わない誤りを示せます。
* **誤りの分類器はだまされ得る**: 分類器を理解した攻撃者は、改ざんを偶然の誤動作に見せかけるかもしれません。そのため、NIST AI 100-2e2025が示す回避の危険を踏まえ、分類器を、放射線では満たせない完全性の確認と組み合わせます。
* **誤りの分類の規則（提案）**: 自動のシステムは、誤りを訂正して記録し、壊れたデータを信頼できる写しから戻してかまいません。しかし、ある誤りのパターンを攻撃と結論づけることや、疑わしいパターンを放射線のせいとして片づけることには、証拠を調べた有資格の技術者の確認を必須とします。

### 4. 物理とセキュリティの両方を理解する技術者
育てる価値のある希少な技能:

* **放射線の影響の専門知識は特別なもの**: 粒子が電子機器にどう影響するかを理解する技術者は、軌道上の計算を設計し、読み解くのに欠かせず、その知識はセキュリティの分析を補います。
* **分野をまたいだ訓練が強いチームを作る**: セキュリティの分析担当者に放射線の影響を、放射線の技術者に攻撃を教えることで、少数の専門家に頼るのではなく、何かがおかしいときに気づける人の広い層が育ちます。
* **CISSPが安全なハードウェア設計を支える**: CISSPのドメイン3は、耐故障性や完全性の仕組みを含む安全な設計の原則を扱い、ハードウェアとセキュリティのチームに共通の土台を与えます。

### 5. 結論
軌道上では、放射線が絶えず誤りを生み、それが攻撃を隠したり、まねたりします。そのため軌道上のプロセッサーは、自然の故障を直しながら、意図的な改ざんをあぶり出さなければなりません。

誤り訂正メモリー、冗長な計算、暗号による完全性の確認、自然の誤りのパターンを学ぶAI、そして最終的な分類を行う有資格の技術者が、軌道上のデータセンターの中央の頭脳に、必要な鎧を与えます。
