# NPCの会話を自然にするための調べもの（v149.40）

## 参考にしたもの
- **Valve「AI-driven Dynamic Dialog through Fuzzy Pattern Matching」（GDC 2012、Elan Ruskin）**／Source SDK 2013 の `AI_ResponseSystem.cpp`（GitHub: ValveSoftware/source-sdk-2013）
  - 台詞ごとに「条件（誰が・何の話題で・どんな状況で）」を付け、**一番多く条件に合う台詞**を選ぶ（点数＝合った条件の重みの合計、必須の条件が外れたら除外、同点はランダム）。
  - 返事の組には `norepeat`（全部言い終わるまで同じ台詞を言わない）、`speakonce`（一度きり）、`odds`（確率）、`respeakdelay`（言い直すまでの時間）、重み。
  - 言ったことを事実として書き戻し（`applycontext`）、次の選び方に使う。
- **Generative Agents（Park ほか、2023）**／GitHub: joonspk-research/generative_agents の `retrieve.py`
  - 出来事を「記憶の流れ」に貯め、**新しさ（指数で減る）・大事さ・今の話との関係**の点数で思い出す。
  - 会話の前に「相手との関係」をまとめ、それを踏まえて話す。
- **Façade（Mateas & Stern）**
  - 自由入力を、**約30の発話の種類**（同意・反対・ほめる・けなす・謝る・冗談など）に振り分け、種類と今の場面で反応を決める。
  - 分からないときは、無理に答えず、自然にかわす。

（Valve のスライドと Façade の論文は、この環境の通信の決まりで開けなかったため、検索結果の要約と GitHub のコードから読み取った。）

## このゲームで作ったこと
| 仕組み | 元にした考え | 場所 |
|---|---|---|
| 話題の台詞（約300）を話し方8種×男女で言い分ける | Valve の台詞データ化（書き手が足せる） | `tools/talk_topics_*.tsv`、`scripts/neighbor_talk.gd` |
| 話の続き（「へえ」「なんで？」「私も」） | 会話の流れを覚える（applycontext） | `tools/talk_more.tsv`、`Survivors.converse` |
| 同じ質問の2回目・3回目で言い方を変える | norepeat / speakonce | `Survivors.say_topic` |
| 相手が話したことを覚えて、1時間以上たってから触れる | 記憶の流れ（新しさ） | `NeighborTalk.remember_fact` / `initiative` |
| 話すことが尽きたら、自分から話題を振る | ビート（場面）を進める | `NeighborTalk.initiative`、`tools/talk_ask.tsv` |
| けなす・反対・笑うに反応（けなされたら信頼が下がる） | 発話の種類 | `NeighborTalk.act_reply` |
| 時間帯・打ち解け具合・世の中の状態・近くの感染者で変わる | 状況を条件にする | `time_greeting`、`liven`、`main.gd` |
| AIは話題を2段階で選ぶだけ（分類→話題） | 4Bは選ぶのが得意、書くのは苦手 | `category_instructions` / `topic_instructions` |

## 済んだこと（v149.40 の続き）
1. ✅ **台詞に条件を付ける（Valve 方式）**：`tools/talk_cond.tsv`。条件は weather（天気）・time（朝／昼／夕方／夜）・season（季節）・society（平常／騒ぎの始まり）・trust>=N（打ち解け具合）・band（若い／大人／年配）・family（家族の形）・kids（小さい子／十代）。全部の条件が合う台詞のうち、条件が一番多いものを選び、同点は順番に。`weather!=rain` のような「〜ではない」は絞り込みだけで、細かさには数えない。
2. ✅ **続きの台詞を2段に**：`tools/talk_more2.tsv`（40話題）。「へえ」「なんで？」で一段目、もう一度でさらに深い話、その次は「なんとなく」や話題を変える。
3. ✅ **人ごとの事実と台詞を結ぶ**：住民名簿（`data/residents.json`、1500人）から、家族の形・同居している人の年齢・仕事・休みの日の過ごし方・性格・年齢を読み、家族・仕事・趣味・性格・年齢の質問はその人の本当の情報で答える（子どもの人数と下の子の年齢、十代の子なら「手はかからなくなった」など）。

## 次に伸ばすなら
4. **関係の積み重ね**：何度も話した相手には、前の会話の話題を自分から出す（Generative Agents の「関係のまとめ」）。
5. **分からないときのかわし方を増やす**（Façade）：今は「うーん、どうでしょうね」。話題を変える・聞き返すなど、何通りか。
