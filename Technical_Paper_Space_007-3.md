# Space Cyber Defense SCD-007-3

## Physical Integrity Protection — Tamper Evidence, Trusted Manufacturing, and Verifying Hardware Before It Leaves the Ground

### Summary Digest
Once a satellite is launched, no one can open it to check whether a chip was replaced or a board was altered, so physical integrity must be proven before launch, and the EU Cyber Resilience Act now requires manufacturers of products with digital elements to carry out due diligence on third-party components integrated into their products.

This paper applies CISSP Domains 3 and 6 to physical integrity protection for space hardware, covering tamper-evident handling, trusted manufacturing, and pre-launch verification, and explains why the final acceptance of flight hardware must be a human decision based on recorded evidence.

---
### 1. Where Physical Tampering Can Happen
The Journey From Factory to Launch Pad:

* **Manufacturing and Assembly**: Components can be substituted, altered, or implanted with hidden functions at fabrication, packaging, or board assembly, often far from the final integrator.
* **Storage and Transport**: Parts and assemblies pass through warehouses, shipping, and test facilities, and each handoff is an opportunity for undetected access.
* **Integration and Test**: Laboratory equipment, test software, and debug interfaces used during integration can be used to change firmware or configuration if they are not controlled.

### 2. Proving Integrity Before Launch
Evidence at Every Step:

* **Tamper-Evident Handling**: Sealed packaging, tamper-evident labels, and logged custody records show whether a part or assembly was opened or altered between steps.
* **Trusted Sources and Authentication**: Critical components come from qualified suppliers and, where possible, carry cryptographic identities that can be verified, while other parts receive inspection and testing to confirm authenticity.
* **Verification Against a Golden Reference**: Before launch, firmware images, configuration, and key hardware measurements are compared with approved references, and debug interfaces are disabled or locked.

### 3. AI-Assisted Inspection With Human Acceptance
Better Detection, Accountable Approval:

* **AI Helps Inspect at Scale**: Image analysis of circuit boards, X-ray scans of components, and comparison of electrical signatures can reveal differences that are hard for people to spot across thousands of parts.
* **Inspection Models Can Be Misled**: Counterfeiters may adapt to automated inspection, and models trained on limited examples may miss new techniques, as the evasion risks in NIST AI 100-2e2025 warn, so AI findings are confirmed by human inspectors and independent tests.
* **Proposed Flight Acceptance Rule**: AI may flag anomalies and recommend acceptance or rejection, but the final acceptance of flight hardware, and any waiver of an integrity check, requires signature by a qualified quality engineer and a security reviewer, with the evidence archived.

### 4. Inspectors and Integrators as Guardians
Skilled Work Worth Protecting:

* **Hands-On Expertise Is Essential**: Inspectors, technicians, and integrators who know what authentic hardware looks like are the last line of defense before launch, and their skills take years to develop.
* **Broad Training Strengthens the Whole Industry**: Teaching integrity practices to technicians at small suppliers as well as large companies spreads protection across the supply chain and creates opportunities beyond a narrow group of specialists.
* **CISSP Covers Physical Security and Testing**: CISSP Domain 3 covers physical and hardware security and Domain 6 covers security assessment and testing, giving teams a framework for proving integrity.

### 5. Conclusion
Space hardware cannot be inspected again after launch, so its physical integrity must be protected and proven at every step from manufacturing to the launch pad.

Tamper-evident handling, trusted sources, verification against approved references, AI-assisted inspection, and qualified people who sign for flight acceptance give operators confidence that what flies is exactly what was intended.

---
# 宇宙サイバー防衛 SCD-007-3

## 物理的な完全性の保護 — 改ざんの証拠、信頼できる製造、および地上を離れる前のハードウェアの検証

### サマリー・ダイジェスト
衛星を打ち上げてしまうと、チップが取り替えられていないか、基板が書き換えられていないかを、開けて確かめることは誰にもできません。そのため、物理的な完全性は打ち上げの前に証明しなければなりません。EUのサイバーレジリエンス法も今では、デジタルの要素を持つ製品の製造者に、自社製品に組み込む第三者の部品について、注意義務を果たすことを求めています。

本論文はCISSPのドメイン3と6を宇宙のハードウェアの物理的な完全性の保護に適用します。改ざんがわかる取り扱い、信頼できる製造、打ち上げ前の検証を扱い、飛行用ハードウェアの最終的な受け入れが、記録された証拠に基づく人の判断でなければならない理由を説明します。

---
### 1. 物理的な改ざんが起こり得る場所
工場から発射台までの道のり:

* **製造と組み立て**: 部品は、製造、パッケージング、基板の組み立ての段階で、すり替えられたり、書き換えられたり、隠れた機能を埋め込まれたりすることがあります。多くの場合、最終的な組み立て業者から遠く離れた場所でのことです。
* **保管と輸送**: 部品と組立品は、倉庫、輸送、試験施設を通ります。そのたびの受け渡しが、気づかれずに触れられる機会になります。
* **組み立てと試験**: 組み立ての間に使う実験装置、試験用のソフトウェア、デバッグ用の接続口は、管理されていなければ、ファームウェアや設定を変えるのに使われ得ます。

### 2. 打ち上げの前に完全性を証明する
あらゆる段階での証拠:

* **改ざんがわかる取り扱い**: 封をした梱包、改ざんがわかるラベル、記録された受け渡しの記録によって、段階の間に部品や組立品が開けられたり変えられたりしていないかがわかります。
* **信頼できる供給元と認証**: 重要な部品は認定された供給元から調達し、できるかぎり検証できる暗号のIDを持たせます。ほかの部品は、検査と試験によって本物であることを確かめます。
* **基準と照らし合わせた検証**: 打ち上げの前に、ファームウェアのイメージ、設定、主要なハードウェアの測定値を承認済みの基準と比べ、デバッグ用の接続口は無効にするか鍵をかけます。

### 3. AIに支えられた検査と人による受け入れ
よりよい検知と、説明責任のある承認:

* **AIは大規模な検査を助ける**: 回路基板の画像解析、部品のX線検査、電気的な特徴の比較によって、何千もの部品の中で人が見つけにくい違いを明らかにできます。
* **検査のモデルは誤らされ得る**: 偽造する者は自動の検査に合わせて手口を変えるかもしれず、限られた例で学んだモデルは新しい手口を見逃すかもしれません。NIST AI 100-2e2025の回避のリスクが警告するとおりです。そのため、AIの発見は、人の検査員と独立した試験で確かめます。
* **飛行用の受け入れの規則（提案）**: AIは異常を示し、受け入れか拒否かを推奨してかまいません。しかし、飛行用ハードウェアの最終的な受け入れと、完全性の確認の免除には、有資格の品質技術者とセキュリティの確認者の署名を必須とし、証拠を保管します。

### 4. 守り手としての検査員と組み立て担当者
守る価値のある熟練の仕事:

* **手を使う専門性が欠かせない**: 本物のハードウェアがどう見えるかを知る検査員、技術者、組み立て担当者は、打ち上げ前の最後の防御線です。その技能は何年もかけて育ちます。
* **幅広い訓練が産業全体を強くする**: 大企業だけでなく小さな供給元の技術者にも完全性の実践を教えることで、サプライチェーン全体に守りが広がり、限られた専門家の枠を越えた機会が生まれます。
* **CISSPは物理的なセキュリティと試験を扱う**: CISSPのドメイン3は物理とハードウェアのセキュリティを、ドメイン6はセキュリティの評価と試験を扱い、完全性を証明するための枠組みをチームに与えます。

### 5. 結論
宇宙のハードウェアは打ち上げ後に再び検査することができないため、その物理的な完全性は、製造から発射台までのあらゆる段階で守られ、証明されなければなりません。

改ざんがわかる取り扱い、信頼できる供給元、承認済みの基準との照合、AIに支えられた検査、そして飛行用の受け入れに署名する有資格の人々が、飛ぶものがまさに意図したものであるという確信を運用者に与えます。
