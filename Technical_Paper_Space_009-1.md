# Space Cyber Defense SCD-009-1

## Resisting State-Sponsored Threats — Lessons From KA-SAT and Salt Typhoon for Space and Ground Networks

### Summary Digest
Two recent campaigns show how state-sponsored actors operate against communications infrastructure: the 2022 KA-SAT attack destroyed tens of thousands of satellite modems, leading Viasat to ship almost 30,000 replacement routers, while Salt Typhoon quietly breached at least eight U.S. telecommunications carriers and providers in dozens of countries for espionage.

This paper applies CISSP Domains 4 and 7 to these lessons, contrasting disruptive and espionage campaigns, identifying the controls that would have reduced their impact, and explaining why experienced people must lead the long work of detecting and removing state actors.

---
### 1. Two Faces of State-Sponsored Attack
Disruption and Espionage:

* **Disruption Aims for Immediate Impact**: The KA-SAT attack used destructive malware to disable modems at the start of a military operation, causing indiscriminate outages for public authorities, businesses, and users in Ukraine and several EU countries.
* **Espionage Aims for Long Access**: Salt Typhoon focused on staying hidden inside telecommunications networks, and U.S. officials said in December 2024 that none of the affected firms had yet fully removed the attackers.
* **Both Target the Management Layer**: Disruption and espionage both succeed by reaching systems that control many devices, such as network management servers and core routers, rather than attacking individual users.

### 2. Controls That Reduce State-Actor Impact
Practical Defenses Drawn From Real Incidents:

* **Protect Remote Access and Management**: Viasat traced the KA-SAT intrusion to a misconfigured VPN, so remote access to management networks requires phishing-resistant multifactor authentication, strict configuration review, and continuous monitoring.
* **Patch Known Vulnerabilities Quickly**: Allied agencies reported that Salt Typhoon exploited known vulnerabilities in Cisco, Ivanti, and Palo Alto Networks products, so disciplined patching and replacement of unsupported devices remove many entry points.
* **Limit the Blast Radius of Updates**: Systems that can push firmware or configuration to thousands of terminals are segmented and require staged rollouts with approval, so a compromised management server cannot disable a whole network at once.

### 3. Detection and Eviction With AI and People
Finding Quiet Intruders and Removing Them:

* **AI Helps Find Long-Hidden Activity**: Models that compare current behavior of routers and servers with historical baselines can reveal subtle signs of persistent access that manual review would miss.
* **Adversaries Study Defensive Tools**: State actors may learn what detection systems look for and adapt, and they may try to manipulate training data or logs, consistent with NIST AI 100-2e2025, so detection combines AI with threat hunting by experienced analysts.
* **Proposed Eviction Rule**: AI may flag suspected persistent access and isolate individual devices, but declaring a state-actor intrusion, rebuilding core infrastructure, or notifying government agencies is decided by qualified incident leaders after review of the evidence.

### 4. Experience as the Decisive Advantage
People Who Can Outlast a Patient Adversary:

* **Eviction Is a Marathon**: Removing a well-resourced actor can take months of careful work across many systems, requiring trained responders who can rotate and sustain effort.
* **Cutting Experienced Staff Creates Openings**: Organizations that reduce security teams in favor of automation lose the institutional knowledge needed to recognize unusual activity in their own networks.
* **CISSP Builds Investigation Skills**: CISSP Domain 7 covers investigations, evidence handling, and incident management, and Domain 4 covers securing network infrastructure, preparing professionals for state-level incidents.

### 5. Conclusion
KA-SAT and Salt Typhoon show that state actors can either destroy at scale or hide for years, and both succeed by reaching management systems through weak remote access and unpatched devices.

Strong authentication for management access, fast patching, limits on mass updates, AI-assisted detection combined with human threat hunting, and experienced people who lead eviction turn these lessons into stronger defenses for space and ground networks.

---
# 宇宙サイバー防衛 SCD-009-1

## 国家が支援する脅威に立ち向かう — 宇宙と地上のネットワークのための、KA-SATとSalt Typhoonからの教訓

### サマリー・ダイジェスト
最近の2つの攻撃活動は、国家が支援する攻撃者が通信インフラに対してどう動くかを示しています。2022年のKA-SATへの攻撃は何万台もの衛星モデムを壊し、Viasatは交換用のルーターを約3万台送ることになりました。一方Salt Typhoonは、諜報のために、少なくとも8つの米国の通信事業者と、数十か国の事業者にひそかに侵入しました。

本論文はCISSPのドメイン4と7をこれらの教訓に適用し、破壊を目的とする攻撃と諜報を目的とする攻撃を比べ、その影響を小さくできたはずの統制を明らかにします。そして、国家を背景とする攻撃者を見つけ出し、追い出すという長い仕事は、経験のある人が率いなければならない理由を説明します。

---
### 1. 国家が支援する攻撃の2つの顔
破壊と諜報:

* **破壊はすぐに影響を出すことを狙う**: KA-SATへの攻撃は、軍事作戦の始まりに合わせて破壊的なマルウェアでモデムを使えなくし、ウクライナとEUのいくつかの国の公的機関、企業、利用者に無差別な通信の停止を引き起こしました。
* **諜報は長く居座ることを狙う**: Salt Typhoonは通信ネットワークの中に隠れ続けることに力を注ぎ、米国の当局者は2024年12月、被害を受けたどの企業もまだ攻撃者を完全には追い出せていないと述べました。
* **どちらも管理の層を狙う**: 破壊も諜報も、個々の利用者を攻撃するのではなく、ネットワーク管理のサーバーや中核のルーターなど、多くの機器を制御するシステムに届くことで成功します。

### 2. 国家を背景とする攻撃者の影響を小さくする統制
実際の事案から引き出した実践的な防御:

* **遠隔アクセスと管理を守る**: Viasatは、KA-SATへの侵入の原因を設定ミスのあるVPNにまでたどりました。そのため、管理のネットワークへの遠隔アクセスには、フィッシングに強い多要素認証、厳密な設定の見直し、継続的な監視を必須とします。
* **既知の脆弱性に素早くパッチを当てる**: 同盟国の機関は、Salt TyphoonがCisco、Ivanti、Palo Alto Networksの製品の既知の脆弱性を突いていたと報告しました。規律あるパッチの適用と、サポートの切れた機器の交換によって、多くの入り口をふさげます。
* **更新の被害の範囲を限る**: 何千もの端末にファームウェアや設定を送り込めるシステムは分離し、承認を伴う段階的な配布を必須とします。そうすれば、乗っ取られた管理のサーバーがネットワーク全体を一度に使えなくすることはできません。

### 3. AIと人による検知と追い出し
静かな侵入者を見つけ、取り除く:

* **AIは長く隠れていた活動を見つける助けになる**: ルーターやサーバーの今のふるまいを過去のベースラインと比べるモデルは、手作業の確認では見逃す、居座りの小さな兆しを明らかにできます。
* **攻撃者は防御のツールを研究する**: 国家を背景とする攻撃者は、検知の仕組みが何を探しているかを学んで手口を変え、学習データやログを操作しようとするかもしれません。これはNIST AI 100-2e2025と同じ趣旨です。そのため、検知ではAIと、経験のある分析担当者による脅威ハンティングを組み合わせます。
* **追い出しの規則（提案）**: AIは居座りの疑いを示し、個々の機器を隔離してかまいません。しかし、国家を背景とする侵入の宣言、中核のインフラの再構築、政府機関への通知は、証拠を確認した有資格のインシデント責任者が決めます。

### 4. 決め手となる経験
忍耐強い攻撃者よりも長く粘れる人々:

* **追い出しはマラソン**: 資源の豊富な攻撃者を取り除くには、多くのシステムにわたって何か月も注意深い作業が要ることがあり、交代しながら努力を続けられる訓練された対応者が必要です。
* **経験のある人員を減らすと隙が生まれる**: 自動化を理由にセキュリティのチームを縮小する組織は、自らのネットワークの中の普段と違う活動に気づくために必要な、組織の知識を失います。
* **CISSPが調査の技能を育てる**: CISSPのドメイン7は調査、証拠の取り扱い、インシデント管理を、ドメイン4はネットワークのインフラの保護を扱い、国家規模のインシデントに専門家が備える助けになります。

### 5. 結論
KA-SATとSalt Typhoonは、国家を背景とする攻撃者が、大規模に破壊することも、何年も隠れ続けることもできること、そしてどちらも、弱い遠隔アクセスとパッチの当たっていない機器を通じて管理のシステムに届くことで成功することを示しています。

管理のアクセスへの強い認証、素早いパッチの適用、一斉更新の制限、人による脅威ハンティングと組み合わせたAIの検知、そして追い出しを率いる経験のある人々が、これらの教訓を、宇宙と地上のネットワークのためのより強い防御に変えます。
