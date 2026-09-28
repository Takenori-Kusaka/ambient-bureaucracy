# エビデンス採取：Calm Technology（カーム・テクノロジー）と通知設計

> 本書「第5章 環境知能（アンビエントAI）」および「第6章 実装ルポ（自動ほうれん草）」の核心を支える、アテンション（注意）制御とインターフェース設計の理論的支柱。

---

### 1. [Mark Weiser & John Seely Brown / Xerox PARC] 21世紀の希少資源はアテンションである

- **クレーム**：第2章 DXの約束と、その帰結（知識労働の負荷とアテンションの枯渇）、第5章 環境知能（動線を変えない実装、アテンションを奪わないシステム）
- **原文引用**：
  > "The scarce resource of the 21st century will not be technology; it will be attention."
  > （21世紀における希少資源は、テクノロジーではなく、人間のアテンション（注意・関心）である。）
  > 
  > "The most profound technologies are those that disappear. They weave themselves into the fabric of everyday life until they are indistinguishable from it."
  > （最も深遠なテクノロジーとは、消え去るものである。それらは、日常生活の織物の中に溶け込み、区別がつかなくなるまで一体化していく。）
- **出典**：
  1. Mark Weiser and John Seely Brown, "Designing Calm Technology", Xerox PARC, 1995. (https://www.calmtech.com/papers/designing-calm-technology.html)
  2. Mark Weiser, "The Computer for the 21st Century", Scientific American, 1991.
- **種別**：一次
- **日付**：1991年 / 1995年
- **反証・留保**：モバイルインターネットとスマートフォンの普及（2010年代以降）により、皮肉にも「アテンション・エコノミー（関心の争奪戦）」が加速し、Weiserが警告した「注意力を暴力的に奪うデザイン」がデファクトスタンダードとなってしまった。本書では、このアテンション奪奪戦に対する「揺り戻し」としての環境知能を位置づける。
- **使いどころ**：第2章で、情報過多（Slack/Teamsの常時ポップアップ）がナレッジワーカーの精神を破滅させた「DXの裏の歴史」として Weiser の予言を引用。第5章で、生成AIを「チャット画面に閉じ込める（高負荷）」のではなく「アンビエント（環境）化」するためのグランドデザインとして提示。

---

### 2. [Amber Case / オライリー] アテンションの最小化と周辺視野（Periphery）の活用

- **クレーム**：第5章 環境知能におけるインターフェースの「手袋の逆説」（動線を変えない実装、アテンションの帯域幅制御）
- **原文引用**：
  > "1. Technology should require the smallest possible amount of attention. (Attention is a finite, precious resource)"
  > （テクノロジーは、必要最小限のアテンションしか要求すべきではない。アテンションは有限で、極めて貴重な資源であるためだ。）
  > 
  > "3. Technology should make use of the periphery. (Information should easily glide between our peripheral awareness and our active focus)"
  > （テクノロジーは、人間の周辺視野（周辺意識）を活用すべきである。情報は、周辺意識と、中心のフォーカスの間を簡単に行き来できなければならない。）
  > 
  > "5. Technology can communicate, but doesn't need to speak."
  > （テクノロジーは意思疎通できるが、必ずしも言葉を話す（テキストを読ませる・音声を聞かせる）必要はない。）
- **出典**：Amber Case, "Calm Technology: Principles and Patterns for Non-Intrusive Design", O'Reilly Media, 2015. (https://www.oreilly.com/library/view/calm-technology/9781491925874/)
- **種別**：一次（公式論考・書籍）
- **日付**：2015年
- **反証・留保**：周辺視野や非言語的シグナル（音・触覚・ライト）は、学習（習熟）コストを多少伴う。何をどの帯域（周辺か、中心フォーカスか）に割り振るかの「アテンション・マッピング」が不適切だと、ユーザーはシグナルの意味を理解できず、単なる不穏なノイズとなる。
- **使いどころ**：第5章「手袋の逆説」。現場にAIシステムを導入する際、ダッシュボードを増やして常時監視させる（高帯域アテンション）のを「新官僚主義」と切り捨て、スマートウォッチの軽い振動や、控えめなステータスライト、あるいは非同期でのバックグラウンド吸い上げといった「カーム・インターフェース」へ置換する根拠とする。

---

### 3. [Amber Case / Calm Design Patterns] 通知設計の3層構造（Ambient, Tones, Shouts）

- **クレーム**：第6章 実装ルポ（上司バックログ自動ほうれん草）、およびホームアシスタントやエージェントのアナウンス規律
- **原文引用**：
  > "A calm notification is one that sits in the periphery of a user's attention. If a notification is too loud or demands too much bandwidth, it creates alarm fatigue."
  > （カームな（穏やかな）通知とは、ユーザーのアテンションの周辺に佇むものである。通知がうるさすぎたり、過剰な帯域幅（読み書きの認知負荷）を要求したりすると、アラーム疲労（警告慣れ・疲弊）を引き起こす。）
- **出典**：Amber Case, "Calm Technology Patterns", calmtech.com. (https://www.calmtech.com/patterns/)
- **種別**：一次
- **日付**：2015年〜現在
- **反証・留保**：なし（例外処理としての「Status Shouts（緊急警告）」のみ、意図的なアテンション簒奪を許容する）。
- **使いどころ**：
  通知・報告を認知負荷に応じて以下の3層に階層化する設計指針。
  1. **Ambient Awareness（環境認識）**：
     - *定義*：視界や環境の端に常時存在し、能動的に見に行けば（Opt-in）状態がわかるが、作業を中断させない。
     - *実装*：Home Assistantでの進捗ライト（ソフトな色変化）、Zenn本執筆の自動ビルド状態の静かなステータス表示。
  2. **Status Tones（非言語ステータス音/短い案内）**：
     - *定義*：言語処理を必要としない短いシグナル音（チャイムなど）や、定型化された簡潔なTTS（音声合成）。
     - *実装*：21:00の1on1開始アナウンス（「21時です。デイリー1on1を始めましょう」という短時間の音声トリガー）。
  3. **Status Shouts（緊急割り込み・叫び）**：
     - *定義*：人命、重大なバグ、システム破綻など、瞬時にメインフォーカスを奪うべき「真の緊急事態」のみ。
     - *実装*：火災アラーム、意識喪失に繋がるレベルの重大な体調異常警告。
  
  これに基づき、第6章の「自動ほうれん草（上司への報告自動化）」を設計する。上司に毎日Slackで「長文の報告（高負荷）」を送りつけるのではなく、上司の周辺視野（バックログやダッシュボードの静かな更新）に情報を配置し、上司が「見たい時に見れる（Ambient Awareness）」仕組みにすることで、業務動線と認知負荷を最小化する。
