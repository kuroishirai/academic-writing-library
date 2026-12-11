# Findings（資料から集めた知見の候補）

作成：2026-12-10。対象：`Papers/` の PDF 10 本と `Sites.md` の URL 8 件。優先順位は **4位（参考程度）**。
状態は各行の末尾。**「採用済み」だけが Skill に反映済み**（AI-research-kit `docs/references/writing-library-findings.md` と `empirical-se-checklist.md`）。 採用するものの ID を選んでもらい、その ID だけを要約と出典つきで Skill に追記する。
詳細な読解メモ（作業用、git 外）：`/work/tatsuya-shi/00_Research/Others/findings_work/{A_papers,B_cover_slides,C_usenix_intro}.md`

## 1. 採用候補（新規で、実証 SE に当てはまりそうなもの）

| ID | 知見（要約） | 出典 | 一致度 | 反映先の候補 | 既存規則との関係 | 状態 |
|---|---|---|---|---|---|---|
| F-01 | 先行研究を引くとき、対象・設定・規模の条件を一言添えて評価する（「X社の2リポジトリで調べた Smith は〜」）。条件なしの要約は記述止まり | Akintobi & Ridwan, Literature Review の例 | 1資料 | `sdlab-paper-style` の Related Work、`paper-self-review` | 新規（細部）。SDLab は著者名を主語に数値を添える型で、近い。矛盾なし | **採用済み（2026-12-11 反映）** |
| F-02 | RQ を primary / secondary に分け、各目的の動詞は1つにし、問いが記述的（量を測る）か分析的（仮説を検定する）かを明示する | Ghosh & Gogoi, Introduction | 1資料（動詞1つは既存） | `paper-60qa`（RQ の項）、`empirical-se-checklist` | 新規（細部）。例文は臨床なので SE に読み替える | 見送り（2026-12-11 ユーザー判断） |
| F-03 | Discussion では先行研究を、支持・反論の根拠だけでなく、新しい考えを持ち込むためにも使う | Nor, Discussion | 1資料 | `paper-self-review`（Implications） | 新規（細部）。文献を増やすと長文化しやすい。1段落1主張を守る | **採用済み（2026-12-11 反映）** |
| F-04 | カバーレターは、誌の読者層の広さに合わせて語る（総合誌は複数分野への影響、専門誌は焦点）。誌ごとに書き直す | ThinkSCIENCE §4、Wordvice | 2/2（取得できた2件） | `cover-letter` | 新規（Skill は Aims & Scope への対応のみ）。商用ブログ。一般論として採用 | 見送り（2026-12-11 ユーザー判断） |
| F-05 | カバーレターに、当該誌との過去のやり取り（編集者への事前相談、学会での発表・議論）の有無を書く | ThinkSCIENCE §5、Wordvice | 2/2 | `cover-letter` | 新規。TSE/TOSEM が要求する根拠は未確認。誌の規定を優先し、任意項目として | 見送り（2026-12-11 ユーザー判断） |
| F-06 | 研究背景に引く文献は、直近 5〜10 年を中心にして、最新の状況を知っていることを示す | Paperpal Step 1 | 1資料 | `paper-self-review`、`sdlab-paper-style`（Related Work） | 新規。数値（5〜10 年）は根拠が弱い。古典や理論は例外。「最新の状況を示す」という方向だけ採用 | 不要（AI が読み込む文献は最近のものが多いため。2026-12-11） |
| F-07 | 選んだ手法・設計について、後から振り返って「うまくいったが、理由は想定と違った」ことも開示する | USENIX（Choices） | 1資料（選択理由と代替案は既存） | `paper-self-review`（Discussion / Threats） | 一部新規。「試行錯誤の時系列を書かない」（結果節の規則）とは別層。Discussion で使う | 見送り（2026-12-11 ユーザー判断） |
| F-08 | 実装、データが実在することと、その規模を最初に明示する。ツール論文は使った結果と具体的な観察で示す | USENIX（Reality） | 1資料 | `empirical-se-checklist` | 新規。実証研究では「データが実在し、規模が分かる」に読み替え。価値は小さい | **採用済み（2026-12-11 反映）** |
| F-09 | 投稿規定の必須声明が欠けると、研究の質と無関係に desk reject になりうる。編集者は指示への従順さも見る | Wordvice | 1資料 | `cover-letter`（「最優先は投稿規定」の理由づけ） | 新規（理由づけのみ）。「自動的に reject」は根拠なしの断定なので除く。商用ブログ | 見送り（2026-12-11 ユーザー判断） |

## 2. 見送り候補（衝突、または価値が低い）

| ID | 知見 | 見送りの理由 |
|---|---|---|
| X-01 | 結果を Introduction で明かさず、問いだけ立てる（Paperpal） | **衝突**。SDLab と `empirical-se-checklist` は結果の予告が標準。採用しない |
| X-02 | Introduction は全体の約 10%（150〜300 語、1〜2 段落）（Paperpal、MDPI） | **衝突**。SDLab の長編は RQ 列挙、貢献、構成を含み超える。数値の根拠が弱い |
| X-03 | 引用は 1〜3 件が目安（Paperpal） | **衝突**。SDLab は著者名を主語にして個別に引く。数値は不採用 |
| X-04 | 1 文は 15〜20 語を基準（MDPI） | 共著者規則（約 30 語まで）が優先。SDLab コーパス 41 本の平均は 23 語で、基準が合わない |
| X-05 | Wordvice が "establish"、"corroborate" などの強い結論動詞を推奨 | **衝突**。誇張を避ける規則と不整合。同ページ自身の禁止事項とも矛盾 |
| X-06 | あいさつ文をコロンにする、学位や "Ms." の付け方（ThinkSCIENCE、Wordvice） | 誌の流儀を優先。コンマで問題なし。SE では価値が低い |
| X-07 | 書き出しで問い・統計・逸話のフックを使う（Akintobi） | SDLab は重要性から入る。以前の方針どおり不採用 |
| X-08 | 技術報告や私信を引用しない（USENIX） | SE は arXiv、grey literature、GitHub issue を日常的に引く。そのままは使えない |
| X-09 | Introduction を最後に見直す（Paperpal）／Abstract は先に書く（USENIX） | 既存と両立または意見が割れる。骨子を先に書き、最後に整合させる運用で足りる |
| X-10 | 文書の内訳の 1 文、代替連絡先、必要な専門分野、論文の発端の記述（カバーレター系） | 価値が低い、または投稿システムの項目と重複。任意 |

## 3. 既存と重複していた内容
- **Papers の 10 本はいずれも、以前の Zotero ノート（二次資料）に取り込み済み**で、実質的な新規は F-01〜F-03 の細部だけだった（Gopen & Swan、Whitesides、Mensh & Kording、Bajwa、Skelton、Anderson、Prasantham も代表的な助言を照合し、漏れなし。全文の通読と全数照合はしていない）。
- USENIX の記事は Levin & Redell 系で、`paper-self-review` に取り込み済み。MDPI、Paperpal の大半も既存と重複。
- 医学固有の助言（倫理、Vancouver 形式、PRISMA、臨床の例文）は SE に当てはまらず除外。

## 4. 取得できなかった資料
- Taylor & Francis（カバーレター）：Cloudflare の 403 で取得不可
- SlideShare 2 件（研究提案書の書き方、論文の7つの提案）：JavaScript の確認のみで本文が空
- 内容は推測していない。必要なら、ブラウザで開いて本文を貼ってもらうか、PDF を `Papers/` に置いてもらう
- USENIX、MDPI、Paperpal は要約経由の取得で、語句の逐語確認はしていない

## 5. 使い方
採用する ID を伝えてもらう（例：「F-01、F-04、F-07 を採用」）。該当の Skill に、要約と出典つきで追記し、AI-research-kit の版を上げる。
