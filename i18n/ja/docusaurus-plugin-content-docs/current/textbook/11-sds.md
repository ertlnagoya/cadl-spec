---
sidebar_position: 11
sidebar_label: "第 11 章 — 目的と法的根拠"
title: "第 11 章 — 目的と法的根拠：ソフトウェアで定義される社会のための CADL"
---

# 第 11 章 — 目的と法的根拠：ソフトウェアで定義される社会のための CADL

第 4〜9 章では、配送システムの規則を書き、シミュレーションをその規則で確かめました。しかし、それぞれの規則が**なぜ**あるのか、**どの法律や社内規程**に基づくのかは書いていません。サービスの規則がソフトウェアに実装され、その元になる法や標準がサービスの運用中に変わるときは、この 2 つの問いにモデルそのものから答えられる必要があります。本章では、仕様書の目的拡張（[付録 M](../spec/appendix-m-purpose.md)）がこれらをどう記録するかを、自動運転車と緊急対応者を題材にした同梱の例で示し、そのあと自分の配送モデルに注釈を付けてもらいます。手順は約 15 分です。演習は、授業の任意の第 6 回に当たります（[付録 C](appendix-c-teaching.md)）。

## 11.1 何を学ぶか

**手順で学ぶこと：**

- ソフトウェアで定義される社会（SDS）とは何か、ソフトウェアに実装した規則を目的と典拠にたどれる必要があるのはなぜか。
- 目的拡張の 4 つのキー：`sources:`、`interests:`、`serves:`、`basis:`。
- `cadl purpose-report`、`cadl purpose-impact`、`cadl amend-diff` の付録 M の指摘の読み方。

**演習で学ぶこと：**

- 拡張の警告を 1 か所の編集で 1 つずつ出し、それを説明する。
- 法の改正が影響しうるものを挙げ、モデルの 2 つの版の間の変更を分類する。
- 自分の配送モデルに目的と根拠を付ける。

## 11.2 背景

### ソフトウェアで定義される社会と、そこでの規則

IPA と KILAP による AI 時代のルール（法・標準）とソフトウェアエンジニアリングに関する共同調査研究報告書 [10] は、社会制度や公共サービスなどのルールがソフトウェアによって実装・運用されることを前提に、制度の改正、運用の変更、社会環境の変化に継続的に適応する社会を、**ソフトウェアで定義される社会（SDS、Software-Defined Society）** と呼んでいます。配送の割り当てや、緊急現場から自動運転車を退避させる指示といったサービスはその一部で、サービスが行うことは継続的に更新されるソフトウェアが決めます。サービスが従う規則も変わりますが、その速さはずっと遅く、報告書によれば、ソフトウェアの機能改善が週単位ないしは日単位で行われるのに対し、法律の制定や改正には通常年単位の検討が必要です。報告書は、この速さの違いを扱う方法論として **LE4SDS**（Legal Engineering for Software-Defined Society）を提案し、次の循環を置いています。報告書は、この循環を DevOps と同型だと述べています。

```mermaid
flowchart LR
  P["目的<br/>（保護法益）"] --> B["ベンチマーク"]
  B --> I["実装"]
  I --> E["証拠"]
  E --> V["評価"]
  V --> U["更新"]
  U --> P
```

本章に関係するのは、報告書の次の 2 つの考え方です。

- **保護法益から設計する。** 規則は何かを守るためにあります。緊急現場の安全、人間にリアルタイムで連絡がつくこと、などです。報告書は、法益とそれを測るベンチマークを先に置き、技術的な手段をその後に置きます。法益が書かれていない規則は評価できず、何も守っていない規則は見過ごされます。
- **規則と典拠を結ぶトレーサビリティ。** 報告書は、法律に適用できるソフトウェアエンジニアリングの技術の一つにトレーサビリティ設計を挙げ、付録B では、条文どうしの参照関係をたどって一つの条文の変更が及ぶ先を示すことと、過去の時点の条文を復元できるように版を管理することを挙げています。CADL はこれを規則の側から扱います。ソフトウェアに実装した規則がすべて、根拠とする条項とその版を指していれば、法が変わったときに、変わった条項に基づく規則を見つけられます。条項をどう読んだかを規則とともに残すこと（後の「目的拡張の 4 つのキー」の `role: interpretation`）は、報告書にはなく、CADL の側で加えたものです。

### CADL は循環のどこを受け持つか

CADL は、循環の右半分の大部分をすでに受け持っています。目的拡張は、循環の始まりと、典拠へ戻るつながりを加えます。

| 循環の段階 | CADL が提供するもの | 場所 |
| --- | --- | --- |
| 目的 | `interests:` と `serves:` | 付録 M（本章） |
| ベンチマーク | 法益の `benchmarks:` が指す `metrics:` | 付録 A の A.3、付録 M |
| 実装 | 契約、付録 F の規範、第 5 章のライフサイクルとモニター、生成コード | 第 4〜8 章、付録 F |
| 証拠 | ランタイムのトレース、`cadl norms-eval`、判断の記録 | 第 7 章、付録 F と付録 L |
| 評価 | `cadl purpose-report`、トレースで測ったメトリクス | 本章、第 9 章 |
| 更新 | 版と `cadl amend-diff`、典拠の変更に対する `cadl purpose-impact` | 付録 K、本章 |

### 1 ページでわかる付録 F の規範

本章の例は、規則を第 5 章のライフサイクルではなく、規範拡張（[付録 F](../spec/appendix-f-norms.md)）の**規範**（norm）として書いています。規範は契約の `norms:` の下に置き、種類、負う者、内容を持ちます。

```yaml
norms:
  - id: answer_call
    kind: obligation                 # obligation | permission | prohibition | power
    bearer: REMOTE_OPERATOR          # 誰がしなければならないか
    counterparty: RESPONDER          # 誰に対して
    trigger: "RESPONDER -> REMOTE_OPERATOR : emergency_call"   # いつ始まるか
    content: "REMOTE_OPERATOR -> RESPONDER : call_answered"    # 何が起きなければならないか
    deadline: 30s
    on_violation: { severity: Critical }
```

**権能**（`kind: power`）は、効力のある規範を変える力です。`effects: { activate: [...] }` は、権能を行使したときに生じる義務を挙げます。例では、緊急対応者がジオフェンスを発する（`issue_geofence`）と、メーカーは自社の車両にその区域から出るよう伝える義務（`relay_directive`）を負います。目的拡張は規範に注釈を付けるので、`norms: 0.1` を必要とします。

### 目的拡張の 4 つのキー

```yaml
extensions:
  - norms: 0.1
  - purpose: 0.1

sources:                             # 規範が基づく文書
  - id: veh38751_ab1777
    title: "Vehicle Code §38751 (AB 1777, Stats. 2024, ch. 682, SEC. 2)"
    kind: statute                    # statute | regulation | finding | guideline
                                     # | standard | permit | case | internal
    in_force: { from: "2026-07-01", until: "2028-07-01" }   # until の日は含まない

interests:                           # 規範が守る価値
  - id: scene_access
    text: "Emergency scenes ... are not obstructed by driverless AVs"
    holder: public                   # public か、アクター
    benchmarks: [m_long_obstructions]   # それを測るメトリクス

contracts:
  - id: EMERGENCY_GEOFENCE
    serves: [scene_access]           # 守る法益
    basis:                           # 基づく条項
      - { source: veh38751_ab1777, provision: "(d)" }
```

これらは次の規則と合わせて読みます（付録 M の M.2 と M.4）。

1. **版ごとに 1 つの典拠。** 改正で条項が変わったときは、新しい条文を、それ自身の `in_force:` を持つ新しい典拠として宣言します。例では、AB 1777 が加えた §38751 と、第 2 版で SB 1246 が定め直した §38751 を別の典拠にしています。
2. **規範は契約から引き継ぐ。** `serves:` や `basis:` を持たない規範は、契約の値を使います。規範が自分の値を持つときは、それが契約の値に置き換わります。両者を合わせることはしません。
3. **権能は法益を引き渡す。** 権能が有効にする規範は、権能が奉仕する法益にも奉仕します。根拠は引き渡しません。権能と義務は別の条項に基づくことがあるからです。
4. **根拠の役割。** `role: direct`（既定）は、その条項が規範を定めていることを表します。`delegated` は委任を受けて作られた規則を通じて定めていること、`interpretation` はその値が著者の読み方であること（たとえば「直ちに」としか書かれていない条文に秒数を与えた場合）、`finding` はその条項が目的を述べるだけで誰にも義務を課さないことを表します。
5. **法的な法益と当事者の利益。** `kind: legal`（既定）は法が守る法益です。`kind: stakeholder` はメーカーのサービス水準のような当事者の利益で、守られていない法益や測られていない法益についての検査は適用されません。

### 拡張が決めないこと

これらのキーは注釈です。規範の判定も、状態機械も変えません。生成されるモニターは、規範の判定の記録にこれらを書き添えるだけです（[付録 M の M.9](../spec/appendix-m-purpose.md)）。`cadl` は、書いた内容が整合しているか（どの規範も何かの法益に奉仕しているか、どの法的な法益も測られているか、引用した典拠がその版の効力発生日に効力を持つか）を検査します。法の読み方が正しいか、その法益が適切かは検査しません。その判断は著者に残り、モデルは上の役割と[付録 L](../spec/appendix-l-decisions.md) の判断の記録によってそれを記録します。

## 11.3 手順（約 15 分）

### ステップ 1 — `cadl` を更新する

目的拡張は `cadl_repo` の `master` ブランチに入っています。2.4 節で編集可能モードでインストールしたので、pull するだけで使えます。

```bash
cd ~/program/cadl_repo
git pull
cadl purpose-report --help
```

最後のコマンドが `invalid choice: 'purpose-report'` と表示したときは、2.4 節の仮想環境で `pip install -e .` をもう一度実行します。

### ステップ 2 — 例を検査する

例には 2 つの版があります。`examples/purpose_av_responder_v1.cadl`（AB 1777 が加えた §38751。2026-07-01 から効力）と、`examples/purpose_av_responder_v2.cadl`（SB 1246 が定め直したもの。2028-07-01 から効力。ジオフェンスの受領確認を加える）です。第 1 版を開き、11.2 節の 4 つのキーを探してください。そのあと検査します。

```bash
cadl check examples/purpose_av_responder_v1.cadl
```

```text
Type check passed: examples/purpose_av_responder_v1.cadl
```

警告はありません。どの規範も法益に奉仕し、どの法的な法益もベンチマークを持つか持たない理由を述べており、引用したどの典拠も 2026-07-01 に効力を持ちます。

### ステップ 3 — レポートを読む

```bash
cadl purpose-report examples/purpose_av_responder_v1.cadl
```

```text
examples/purpose_av_responder_v1.cadl (takes effect 2026-07-01)
norms: 5; serving an interest: 5 (inherited: 5); with a basis: 5
  scene_access [legal, public]: 2 norm(s); m_long_obstructions
      issue_geofence
      relay_directive
  realtime_contact [legal, public]: 1 norm(s); m_hotline_late
      answer_call
  oversight [legal, public]: 2 norm(s); unmeasured: no public record counts the suspensions
      suspend
      cease_operation
  service_level [stakeholder, MANUFACTURER]: 0 norm(s); m_assist_wait
norms by source:
  veh38751_ab1777: answer_call, issue_geofence, relay_directive
  ccr13_av_2026: suspend, cease_operation
```

5 つの規範はすべて、法益を契約から引き継いでいます（`inherited: 5`）。第 1 版には、自分で `serves:` を書いた規範はありません。`oversight` はベンチマークを持たず、その理由を述べています。`service_level` に奉仕する規範はありませんが、当事者の利益なので報告されません。

### ステップ 4 — 法の改正が何に影響しうるかを調べる

§38751 のジオフェンスに関する (d) 項が改正されたとします。

```bash
cadl purpose-impact examples/purpose_av_responder_v1.cadl --source veh38751_ab1777 --provision "(d)"
```

```text
a change of veh38751_ab1777 (d) may affect:
  delegated_sources: -
  norms: issue_geofence, relay_directive
  contracts: EMERGENCY_GEOFENCE
  interests: scene_access
  benchmarks: m_long_obstructions
  metrics: -
  parameters: geofence_deadline
```

`--provision "(d)"` は `(d)`、`(d)(1)`、`(d)(2)` に一致します。改正できるパラメータ `geofence_deadline` が挙がるのは、その `at:` が `relay_directive` の期限を指しているからです。

### ステップ 5 — 2 つの版を比べる

```bash
cadl amend-diff examples/purpose_av_responder_v1.cadl examples/purpose_av_responder_v2.cadl
```

出力の終わりに指摘が並びます。`Appendix M` と付いた行が目的拡張の指摘です。

```text
Findings
  warning  contracts.EMERGENCY_GEOFENCE.norms.issue_geofence.effects.activate is changed and no declared parameter explains it; a structural change decided by LEGISLATURE (amendment.structure)
  warning  contracts.EMERGENCY_GEOFENCE.norms.acknowledge_geofence is added and no declared parameter explains it; a structural change decided by LEGISLATURE (amendment.structure)
  info     interests.scene_access: norms that now serve it: acknowledge_geofence (Appendix M, M-14)
  info     interests.realtime_contact: norms that now serve it: acknowledge_geofence (Appendix M, M-14)
  info     contracts.RESPONDER_HOTLINE.norms.answer_call: the content is unchanged and the basis is replaced: veh38751_ab1777 (b)(1)(B) -> veh38751_sb1246 (b)(1)(B) (Appendix M, M-15)
  info     contracts.EMERGENCY_GEOFENCE.norms.relay_directive: the content is unchanged and the basis is replaced: veh38751_ab1777 (d)(2) -> veh38751_sb1246 (d)(2) (Appendix M, M-15)
  info     sources.veh38751_sb1246: a source is added (Appendix M, M.7)

Result: the changes respect the declared amendability
```

2 つの警告は改正拡張（付録 K）のものです。規範を加えるのは構造の変更で、それを決めるのは議会です。付録 M の指摘は、その変更が目的にとって何を意味するかを述べています。新しい規範が 2 つの法益に奉仕するようになり（M-14）、2 つの規範は内容を変えずに根拠だけが法の新しい版に移りました（M-15）。

## 11.4 演習

演習は `~/program/cadl_repo` で、例のコピーに対して行います。

```bash
cp examples/purpose_av_responder_v1.cadl av_v1.cadl
cp examples/purpose_av_responder_v2.cadl av_v2.cadl
```

### 演習 11.1（★）— レポートを読む

**目標**：ステップ 3 のレポートを、ファイルの内容から説明する。

**問い**：

1. `relay_directive` は自分の `serves:` を持ちません。11.2 節のどの規則によって `scene_access` に奉仕しているのでしょうか。契約に `serves:` がなかったとしても、`scene_access` に奉仕するでしょうか。
2. `suspend` は自分の `basis:` を持たないのに、レポートでは `ccr13_av_2026` の下に挙がっています。なぜでしょうか。
3. `ccr13_av_2026` には `delegated_by: veh38750` があります。`cadl purpose-impact av_v1.cadl --source veh38750` を実行し、`suspend` と `cease_operation` がどちらも `veh38750` を引用していないのに挙がる理由を説明してください。
4. `service_level` に奉仕する規範がないことを、レポートが警告しないのはなぜでしょうか。

**提出物**：4 つの答えを書いた `session6_report.md`。

### 演習 11.2（★）— 警告を 1 つずつ出す

**目標**：`av_v1.cadl` を 1 か所編集するごとに、拡張の検査を 1 つずつ働かせ、それを説明する。

**手順**：編集を 1 つ行うたびに `cadl check av_v1.cadl` を実行して警告を書き留め、次の編集の前に元に戻します。

| 編集 | 出るはずの警告 |
| --- | --- |
| 契約 `PERMIT` の `serves: [oversight]` を消す | `suspend` と `cease_operation` に M-6、`oversight` に M-8 |
| `oversight` の `unmeasured:` の行を消す | `oversight` に M-7 |
| `effective: { at: "2026-07-01" }` を `"2028-07-01"` に変える | `veh38751_ab1777` に基づく 3 つの規範に M-10 |
| `realtime_contact` の `benchmarks: [m_hotline_late]` を `unmeasured: "not yet counted"` に置き換える | パラメータ `hotline_answer` に M-13 |

たとえば 3 番目の編集では、次の警告が出ます。

```text
  [WARNING]: contracts.RESPONDER_HOTLINE.norms.answer_call: source 'veh38751_ab1777' is not in force on 2028-07-01, when this version takes effect (amendment.effective.at); it is in force from 2026-07-01 until 2028-07-01 (Appendix M, M-10)
```

**問い**：

1. 1 番目の編集は 1 行を消すだけなのに、2 種類の警告が出ます。それぞれ何を述べていますか。
2. 4 番目の編集では、`realtime_contact` そのものについての警告は出ません。代わりにパラメータ `hotline_answer` についての警告が出るのはなぜでしょうか（パラメータの `safety: true` と `at:`、付録 M の M.5 の M-13 を見てください）。

**提出物**：表に実際に出た警告を書き加えたものと問いの答えを、`session6_report.md` に追記する。

### 演習 11.3（★★）— 法の改正の影響

**目標**：条項の改正が影響しうるものを挙げ、何を確かめ直す必要があるかを述べる。

**手順**：

1. `cadl purpose-impact av_v1.cadl --source veh38751_ab1777 --provision "(b)"` と、同じく `"(d)(2)"` を実行する。
2. それぞれについて、挙がった規範、法益、ベンチマーク、パラメータを書く。
3. `"(d)(2)"` では、同じ契約にある `issue_geofence` が挙がりません。その理由を、各規範の `basis:` から説明する。

**問い**：影響の一覧は、影響を受け*うる*ものを述べるだけです。新しい版のモデルが古い版と比べて `scene_access` を悪く守ってはいないと言えるまでに、手作業で、あるいは本書の他のコマンドで、何をする必要があるでしょうか。

**提出物**：2 つの一覧と答えを `session6_report.md` に追記する。

### 演習 11.4（★★）— 版を比べる

**目標**：版の間の変更を分類し、`cadl amend-diff` で付録 M の 2 つの警告を出す。

**手順**：

1. `cadl amend-diff av_v1.cadl av_v2.cadl` を実行し、指摘を 4 つの組に分ける。内容は同じで法だけが変わったもの（M-15）、法益を守るものが変わったもの（M-14）、新しい典拠、構造の変更（付録 K）。
2. 第 3 版を作る。`av_v2.cadl` を `av_v3.cadl` にコピーし、`version: "3"`、`previous: "2"`、`effective: { at: "2029-01-01" }` とし、`answer_call` の `severity` を `Critical` から `Major` に変える。`cadl amend-diff av_v2.cadl av_v3.cadl` を実行すると、付録 K の警告（severity の変更は構造の変更）のほかに、次の警告が出るはずです。

   ```text
     warning  contracts.RESPONDER_HOTLINE.norms.answer_call: on_violation changed under the same basis veh38751_sb1246 (b)(1)(B): a change of interpretation or of the model; record why (Appendix L) (Appendix M, M-16)
   ```

3. `av_v3.cadl` を `av_v3b.cadl` にコピーし、severity を `Critical` に戻したうえで、代わりに `scene_access` の `benchmarks: [m_long_obstructions]` を `unmeasured: "no longer counted"` に置き換える。`cadl amend-diff av_v2.cadl av_v3b.cadl` を実行し、M-14 の警告を書き留める。

**問い**：

1. 手順 2 では、法は変わっていないのにモデルが変わりました。この変更を決められたのは誰で、その判断の記録には何を書くべきでしょうか（付録 M の M.7 の M-16 を参照）。
2. ベンチマークをやめることは警告になるのに、法益に奉仕する規範を加えることは情報にとどまるのはなぜでしょうか。

**提出物**：`av_v3.cadl`（手順 2 の変更を含むもの）と答え。

### 演習 11.5（★★★）— 配送モデルの目的と根拠

**目標**：第 4〜9 章の配送モデルに、典拠、法益、メトリクスと、2 つの規範の目的と根拠を付ける。`my_delivery_sds.cadl` として保存する。

**手順**：

1. `my_delivery_v2.cadl`（または `examples/sos_dsl_robot_delivery.cadl`）を `my_delivery_sds.cadl` にコピーし、`extensions:` に `norms: 0.1` と `purpose: 0.1` を加える。
2. `kind: internal` の典拠を 2 つ宣言する。車両群の運用規程と、顧客向けの利用規約である。運用規程には `in_force:` を付ける。
3. 法益を 2 つ宣言する。注文を約束の時刻までに受け取るという顧客の利益（当事者の利益）と、ロボットが歩道で立ち往生したり衝突したりしないという公衆の法益（法的な法益）である。それぞれにベンチマークを付け、そのメトリクスを `metrics:` に加える（1 つのファイルに `metrics:` は 1 つだけ）。
4. `DELIVERY_SLA` に `serves:` と `basis:` を加え、その `norms:` に 2 つの規範を書く。割り当てを 5 秒以内に受領確認する `ROBOT[i]` の義務と、バッテリ残量の少ないロボットを割り当てたままにすることを `DISPATCHER` に禁じる禁止である。規範を負う者は 1 つのアクターでなければならない（`ROBOT[*]` ではなく `ROBOT[i]`）。
5. 運用規程には「5 秒以内」ではなく「速やかに」と書かれているとする。`role: interpretation` と `note:` を付けて引用する。
6. `cadl check my_delivery_sds.cadl` が警告なしで通るまで直し、そのあと `cadl purpose-report my_delivery_sds.cadl` を実行する。

通ったモデルのレポートは、次のような形になります。

```text
my_delivery_sds.cadl (takes effect -)
norms: 2; serving an interest: 2 (inherited: 1); with a basis: 2
  on_time [stakeholder, CUSTOMER[1..M]]: 1 norm(s); m_late_rate
      acknowledge
  pedestrian_safety [legal, public]: 1 norm(s); m_collisions
      no_low_battery_task
norms by source:
  fleet_rules: acknowledge, no_low_battery_task
```

**問い**：

1. `takes effect -`：このモデルには `amendment:` ブロックがありません。そのため、11.2 節のどの検査が適用できないでしょうか。
2. 公衆の法益が、会社の社内規程だけに基づいています。それで十分でしょうか。どのような典拠を探しますか。見つかったら、モデルの何が変わりますか。

**提出物**：`my_delivery_sds.cadl` と答え。

### 演習 11.6（★★★）— 自分のモデルの循環

**目標**：演習 11.5 のモデルが LE4SDS の循環をどう回るかを、1 ページにまとめる。

| 段階 | 書くこと |
| --- | --- |
| 目的とベンチマーク | 宣言した法益とメトリクス、測れなかった法益 1 つ |
| 実装 | どの規範、ライフサイクルの遷移、モニターが各法益を守るか |
| 証拠 | 第 7 章のどのトレースが各ベンチマークの値を示すか、そこに何が欠けているか |
| 評価と更新 | 各規範を変えてよいのは誰か、利用規約が変わったら `cadl purpose-impact` は何を挙げるか |

**提出物**：`session6_cycle.md`（1 ページ）。

### この章を授業で使う

**授業の前に。**

- 第 5 章の `my_delivery_v2.cadl`。
- 11.2 節を読み、[付録 M](../spec/appendix-m-purpose.md) の M.1〜M.5 に目を通しておく。

**まとめと宿題。**

- `session6_report.md`（演習 11.1〜11.4）と `av_v3.cadl`。
- （任意）`my_delivery_sds.cadl` と `session6_cycle.md`。
