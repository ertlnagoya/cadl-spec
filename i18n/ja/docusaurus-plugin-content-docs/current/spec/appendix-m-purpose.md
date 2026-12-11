---
sidebar_position: 20.7
title: "付録M. 法益と根拠"
description: "法益と根拠の拡張（purpose 0.1）を規定する。モデルが根拠とする典拠（条文の版ごとに 1 つの典拠とし，効力の期間を持つ），規範が守る法益とそれを測るベンチマークとしての指標，契約と規範ごとの奉仕する法益と根拠の条項，静的な規則，2 つのバージョンの比較，典拠の改正の影響，IR への追加を定める。"
---

# 付録M. 法益と根拠（purpose 0.1）

[付録F](./appendix-f-norms.md)の規範は，主体がしなければならないこと，してよいこと，してはならないことを定め，[付録K](./appendix-k-amendment.md)と[付録L](./appendix-l-decisions.md)はモデルがどう改正され，誰が判断したかを定める。一方，モデルは，規範が**なぜ**置かれているか（どの価値を守り，それがどの程度守られているか）も，規範が**何に**基づくか（どの文書のどの版のどの条項か）も書けない。この付録はその両方を加える。この付録は，[[IPA・KILAP, 2026]](./appendix-b-references.md)が示す Software-Defined Society のためのリーガルエンジニアリング（LE4SDS）の循環「目的（法益）→ ベンチマーク → 実装 → 証拠 → 評価 → 更新」のうち，CADL のモデルで書けなかった最初の 2 段に対応する。

## M.1 動機と範囲

この拡張は次の 2 つを加える。

1. **法益。** モデルは規範が守る価値（緊急対応の現場の安全，実時間で人に連絡できること，許可の当局による監督など）を宣言し，それを測る指標（[付録A，A.3](./appendix-a-syntax.md)）をベンチマークとして挙げる。契約と規範は，どの法益に奉仕するかを書く。これにより，処理系は，どの法益にも奉仕しない規範，何も測らない法益，どの規範にも守られない法益を見つけられる。
2. **根拠。** モデルは規範が基づく典拠（法律，規則，認定事実，指針，標準，許可の条件，社内規程）を効力の期間とともに宣言し，契約，規範，法益，指標，改正できるパラメータは基づく条項を挙げる。これにより，処理系は，バージョンの施行日に効力のない条項を挙げる規範を見つけ，条項の改正が影響しうるものを列挙できる。

キーは注釈であり，付録Fの判定，[付録E](./appendix-e-sos-dsl.md)の状態機械，生成されるモニタを変えない。この拡張は，何を守るべきかも，条項の読み方が正しいかも判定しない。それらは作成者と，付録Lに記録される人の判断に委ねる。

## M.2 概念

| 用語 | 意味 |
|---|---|
| 典拠（source） | 規則の根拠となる文書の 1 つの版。改正で本文ないしは効力の期間が変わった条項は，新しい典拠として宣言する（例えば，ある法律が加えた §38751 と，後の法律が再制定した §38751） |
| 根拠（basis） | 典拠，その条項（`provision:`），その役割（`role:`）の組 |
| 法益（interest） | 規範が守る価値。`kind: legal` は法が守る利益，`kind: stakeholder` は当事者の利益（例えば事業者の運用の目標）を表す |
| ベンチマーク（benchmark） | 法益がどの程度守られているかを測る指標 |
| 奉仕（serves） | 契約ないしは規範が，ある法益を守るために置かれていること |

根拠の役割は次のとおりとする。

| `role:` | 意味 |
|---|---|
| `direct` | 条項がその規範を定める（既定） |
| `delegated` | 委任を受けて作られた典拠を通じて定める |
| `interpretation` | 作成者の解釈ないしは仮の値。例えば，条文が「直ちに」としか書かない期限に数値を置いた場合 |
| `finding` | 認定事実ないしは目的の規定。法益の根拠にはなるが，それだけでは誰にも義務を課さない |

## M.3 構文（A.2，A.3，A.4，F.3，K.3 への追加）

```ebnf
(* sos_body（A.2）への追加 *)
                [ "sources:"   , { "-" , source_def } ] ,
                [ "interests:" , { "-" , interest_def } ]

source_def    = "id:"    , identifier ,
                "title:" , text ,
                "kind:"  , source_kind ,
                [ "jurisdiction:" , text ] ,
                [ "uri:"          , text ] ,         (* URI 参照。ELI，各国の法令 ID など *)
                [ "in_force:"     , in_force_def ] ,
                [ "delegated_by:" , identifier ] ;   (* 委任した典拠 *)
source_kind   = "statute" | "regulation" | "finding" | "guideline"
              | "standard" | "permit" | "case" | "internal" ;
in_force_def  = [ "from:" , date ] , [ "until:" , date ] ;   (* until は含まない *)

interest_def  = "id:"   , identifier ,
                "text:" , text ,
                [ "kind:"       , ( "legal" | "stakeholder" ) ] ,   (* 既定は legal *)
                [ "holder:"     , ( "public" | actor_ref ) ] ,
                [ "basis:"      , basis_list ] ,
                [ "benchmarks:" , { "-" , identifier } ] ,           (* 指標の id *)
                [ "unmeasured:" , text ] ;                           (* 測らない理由 *)

basis_list    = { "-" , basis_entry } ;
basis_entry   = "source:" , identifier ,
                [ "provision:" , text ] ,
                [ "role:"      , ( "direct" | "delegated" | "interpretation" | "finding" ) ] ,
                [ "note:"      , text ] ;

(* contract_def（A.4）と規範（F.3）への追加 *)
                [ "serves:" , { "-" , identifier } ] ,   (* 法益の id *)
                [ "basis:"  , basis_list ]

(* metric_def（A.3）と改正できるパラメータ（K.3）への追加 *)
                [ "basis:"  , basis_list ]
```

`date` は ISO 8601 の暦日 `YYYY-MM-DD` とする。`sources:` と `interests:` の id は 1 つの名前空間を共有する。値が null のキーはないものとして扱う。

## M.4 意味

**規範の法益と根拠。** 規範 n が奉仕する法益 serves(n) と根拠 basis(n) は次のように決める。

1. n が `serves:` を持てばそれ，持たなければ n を含む契約の `serves:`，それもなければ空とする。`basis:` も同じとする。規範の値は契約の値を置き換え，和を取らない。契約の値は，より細かい条項を挙げない規範の既定として使う。
2. 権限（`kind: power`）p が `effects.activate` で n を有効にするとき，p の法益を serves(n) に加え，これ以上増えなくなるまで繰り返す。これにより，訴えの権限が有効にする罰金の支払いの義務は，書かなくても訴えの権限の法益に奉仕する。根拠は受け継がない（権限と義務は異なる条項に基づきうるため）。

**典拠の効力。** 典拠が日 d に効力を持つのは，`in_force.from` がないか d より後でなく，かつ `in_force.until` がないか d より後であるときとする。`in_force:` のない典拠は常に効力を持つ。

**バージョンの基準日。** `amendment.effective.at`（[付録K，K.4](./appendix-k-amendment.md)）を宣言するバージョンでは，その日（日付の部分）を M-10 で根拠を照合する基準日とする。`effective.period` だけのバージョンは照合しない。

**当事者の利益。** `kind: stakeholder` の法益は法が守る価値ではない。ベンチマークを持てるが，M-7，M-8，M-13 の対象にしない。法益と並べて宣言することで，改正できるパラメータ（例えば事業者が決める `rule` の層のパラメータ）がどのベンチマークに効くかを 1 つの表で示せる。

## M.5 静的意味 {/* #m5-static-semantics */}

この拡張を実装する処理系は，`purpose: 0.1` を宣言するファイルに，既存の検査に加えて次の規則を適用しなければならない（MUST）。M-1 から M-4 は誤りであり，この付録のキーにだけ関わる。M-6 から M-13 は警告であり，M-1 から M-4 の誤りがないファイルにだけ適用する。

- **M-0。** `purpose: 0.1` を宣言せずに `sources:`，`interests:`，ないしは契約，規範，指標，パラメータの `serves:` か `basis:` を使うファイルには，使ったキーを並べた警告を 1 つ出し，キーを解釈しない。
- **M-1。** `purpose: 0.1` を宣言するファイルは `norms: 0.1` も宣言しなければならない（MUST）。宣言しないとき，処理系は誤りを報告し，この拡張のキーを解釈しない。
- **M-2。** `sources:` と `interests:` の各要素は識別子の `id:` を持ち，id は両方を通じて重複しない。
- **M-3。** 典拠は `title:` と M.3 の `kind:` を持ち，M.3 にないキーを持たない。`in_force:` の日付は暦日とし，`from` は `until` より前とする。`delegated_by:` は宣言された典拠を指す。
- **M-4。** `serves:` の各要素は宣言された法益を指す。`basis:` の各要素は宣言された典拠を指す `source:` と M.2 の `role:` を持ち，ほかのキーを持たない。法益は `text:` と M.3 の `kind:` を持ち，`benchmarks:` は宣言された指標を指し，`holder:` は `public` ないしは宣言された主体とする。
- **M-6（目的が不明の規範）。** 法益（M.4）が空の規範。
- **M-7（評価できない法益）。** `benchmarks:` も `unmeasured:` も持たない `legal` の法益。定量化できないといった理由で測らない法益は，`unmeasured:` に理由を書けば報告されない。
- **M-8（守られない法益）。** どの規範の法益にも現れない `legal` の法益。
- **M-9（根拠が不明の規範）。** `sources:` を宣言するファイルで，根拠（M.4）が空の規範。`sources:` のないファイルには報告しない。典拠を挙げずにモデルを書くことを妨げないためである。
- **M-10（効力のない根拠）。** バージョンの基準日（M.4）に効力のない典拠を根拠に挙げる規範，法益，指標，パラメータを，典拠の効力の期間とともに報告する。
- **M-11（認定事実だけの根拠）。** すべての根拠が役割 `finding` を持つか，種類 `finding` の典拠を指す規範。
- **M-12（測れないベンチマーク）。** ベンチマークに挙げられ，`formula:` ないしは `target:` を持たない指標。
- **M-13（測れない安全のパラメータ）。** 付録Kの `safety: true` のパラメータで，`at:` が指す規範のどれもが，ベンチマークを持つ `legal` の法益に奉仕しないもの。このパラメータの変更が保護を悪くしないことを，測定で示せないためである。`at:` が規範を指さないパラメータ（例えば `environment.`）は報告しない。

## M.6 報告

`cadl purpose-report FILE [--format text|json]` は，誤りのないファイルについて次を報告する。

1. 規範の数，法益を持つ規範の数（そのうち契約ないしは権限から受け継いだ数），根拠を持つ規範の数
2. 法益ごとの種類，保有者，ベンチマーク（ないしは `unmeasured:` の理由），奉仕する規範
3. 典拠ごとに，それに基づく規範

## M.7 2 つのバージョンの比較 {/* #m7-comparing-two-versions */}

両方のバージョンがこの拡張を（`norms: 0.1` とともに）宣言し，その誤りを持たないとき，`cadl amend-diff` は [K.7](./appendix-k-amendment.md#k7-comparing-two-versions) の指摘に次を加える。M-14 は，法益が除かれたとき，ベンチマークが落ちたとき，どの規範も奉仕しなくなったときに警告とし，ほかは M-16 を除いて情報とする。

- **M-14（法益の被覆）。** 加えられた `legal` の法益と除かれた法益，両方にある法益ごとに奉仕するようになった規範と奉仕しなくなった規範，落ちたベンチマーク（`interest_added`，`interest_removed`，`interest_coverage`，`benchmark_dropped`）。
- **M-15（根拠の付け替え）。** 両方にある規範で，`serves:` と `basis:` を除いた内容が同じで，根拠が異なるもの（`basis_replaced`）。同じ内容で再制定された条項がこれに当たる。
- **M-16（同じ根拠のもとでの内容の変化）。** 根拠が同じで内容が異なる規範を，変わったキーとともに警告する（`content_changed_same_basis`）。条項が変わっていないので，解釈ないしはモデルの変更であり，その理由は付録Lの判断の記録に残すべきものである。
- 典拠の追加と削除は情報（`source_added`，`source_removed`），典拠の宣言の変更は警告（`source_changed`）とする。文書の新しい版は新しい典拠として宣言するためである。

## M.8 典拠の改正の影響

`cadl purpose-impact FILE --source ID [--provision TEXT] [--format text|json]` は，誤りのないファイルについて，典拠 ID の，TEXT で始まる条項ないしは TEXT がそれで始まる条項の改正が影響しうるものを列挙する。

1. ID の委任を受けて作られた典拠（`delegated_by:` を推移的にたどる）。委任した条項の改正はそれらのすべてに及びうるためである
2. 一致する条項で ID を挙げるか，1 の典拠を挙げる根拠を持つ規範（`provision:` のない根拠は典拠の全体を挙げるものとし，どの条項にも一致する）と，その契約
3. それらの規範の法益とそのベンチマーク
4. 根拠が一致する指標
5. `at:` がそれらの規範を指すか，根拠が一致する付録Kのパラメータ

## M.9 中間表現（IR）への追加

`cadl sim-ir` は，この拡張を `norms: 0.1` とともに宣言し，その誤りを持たないファイルについて，最上位のキー `purpose` を加える。それ以外のファイルにはこのキーはない。

```json
{
  "purpose": {
    "version": "0.1",
    "sources":   [ { "id": "veh38751_sb1246", "title": "…", "kind": "statute",
                     "in_force": { "from": "2028-07-01" } } ],
    "interests": [ { "id": "realtime_contact", "text": "…", "kind": "legal",
                     "holder": "public", "benchmarks": ["m_hotline_late"],
                     "unmeasured": null, "basis": [ … ] } ],
    "norms": {
      "answer_call": {
        "contract": "RESPONDER_HOTLINE",
        "serves": ["realtime_contact"], "serves_from": "contract",
        "basis": [ { "source": "veh38751_sb1246", "provision": "(b)(1)(B)",
                     "role": "direct" } ],
        "basis_from": "norm"
      }
    }
  }
}
```

`norms` の値は M.4 で決めたもの（`serves_from` は `norm`，`contract`，`power:<id>`，`none` のいずれか）であり，生成器や表示の道具は原文を読み直さずに使える。規範の判定を記録に書く実行系は，規範の法益と根拠もともに書くべきである（SHOULD）。これにより，1 件の違反の記録から，それが基づく条項の版までたどれる。判断の記録（[付録L](./appendix-l-decisions.md)）の項目のキー `basis` は記録の項目の id を並べるものであり，この付録の `basis:` とは別のものである。

## M.10 例

参照実装の `examples/purpose_av_responder_v1.cadl` と `_v2.cadl` は，カリフォルニア州の無人の自動運転車と緊急対応の職員のモデルを縮めたものである。バージョン 1 は AB 1777 が加えた車両法 §38751（2026-07-01 から 2028-07-01 まで効力を持つ）に基づき，バージョン 2 は 2028-07-01 に施行され，SB 1246 が再制定した §38751 に基づく。SB 1246 はジオフェンスの通知の受領を 2 分以内に確認する義務を加えた。

```yaml
  contracts:
    - id: RESPONDER_HOTLINE
      parties: [RESPONDER, MANUFACTURER, REMOTE_OPERATOR]
      serves: [realtime_contact]
      basis:
        - { source: veh38751_sb1246, provision: "(b)(1)" }
      norms:
        - id: answer_call
          kind: obligation
          basis:
            - { source: veh38751_sb1246, provision: "(b)(1)(B)" }
          bearer: REMOTE_OPERATOR
          counterparty: RESPONDER
          trigger: "RESPONDER -> REMOTE_OPERATOR : emergency_call"
          content: "REMOTE_OPERATOR -> RESPONDER : call_answered"
          deadline: 30s

  sources:
    - id: veh38751_ab1777
      title: "Vehicle Code §38751 (AB 1777, Stats. 2024, ch. 682, SEC. 2)"
      kind: statute
      in_force: { from: "2026-07-01", until: "2028-07-01" }
    - id: veh38751_sb1246
      title: "Vehicle Code §38751 (SB 1246, Stats. 2026, ch. 1021, SEC. 5)"
      kind: statute
      in_force: { from: "2028-07-01" }

  interests:
    - id: realtime_contact
      text: "An emergency response official reaches a qualified human in real time"
      holder: public
      basis:
        - { source: sb1246_findings, provision: "SEC. 1(h)" }
      benchmarks: [m_hotline_late]
```

どちらのバージョンもすべての規則を満たす。バージョン 1 から 2 への `cadl amend-diff` は，加えられた規範 `acknowledge_geofence` と `issue_geofence` の効果の変更を K.7 の構造の変更として報告するほか，`acknowledge_geofence` が `scene_access` と `realtime_contact` に奉仕するようになったこと（M-14），`answer_call` と `relay_directive` は内容が同じで根拠が AB 1777 の §38751 から SB 1246 の §38751 に替わったこと（M-15）を報告する。バージョン 2 が AB 1777 の版を挙げたままであれば，M-10 が報告する。バージョン 2 の基準日は，その版が効力を失う日だからである。コメント `# §38751(b)(1)(B)` として書くと，2 つの根拠は区別できない。

`cadl purpose-impact purpose_av_responder_v2.cadl --source veh38751_sb1246 --provision "(d)(2)"` は，規範 `relay_directive`，法益 `scene_access` とそのベンチマーク，パラメータ `geofence_deadline` を列挙する。`--source veh38750` では，規則 `ccr13_av_2026` への委任をたどり，それに基づく許可の規範を列挙する。

13 の契約に 32 の規範を持つ元のモデルにも，2026年と 2028年のバージョンに同じように注釈を付けた。すべての規範が法益と根拠を持ち，そのうち 25 は契約ないしは権限から受け継ぐ。2 つのバージョンの比較は，内容が同じまま根拠が再制定された条項に替わった規範を 10 件見つける。

## M.11 付録Kとの関係と後方互換

どちらかのバージョンがこの拡張を宣言するとき，この付録のキーは [K.7](./appendix-k-amendment.md#k7-comparing-two-versions) で比較しない。規則への注釈であって規則ではなく，M.7 で比較するためである。宣言がなければ，ほかのキーと同じく従来どおり比較する。この付録のキーを使わないファイルは従来どおりに読まれ，その IR は変わらない。

`norms: 0.1` を宣言するファイルに拡張の宣言を加えても，ファイルが不正になることはない。誤りの規則のうち M-1 はそのようなファイルでは起きず，M-2 から M-4 はこの付録のキーにだけ関わる。

## M.12 参照実装の状況 {/* #m12-reference-implementation-status */}

`cadl` 0.3.52 から，参照実装は規則 M-0 から M-13（`cadl check`），M.6 の報告（`cadl purpose-report`），M.7 の指摘と M.11 の除外（`cadl amend-diff`），M.8 の影響（`cadl purpose-impact`），M.9 の IR への追加（`cadl sim-ir`）を実装する。キーは付録Jと同じく規範の AST の外に置く。`cadl` 0.3.56 から，`cadl norms-eval` と生成される Python と Rego のモニタは，違反の記録に規範の法益と根拠（M.9）を書く。Solidity のモニタの違反のイベントは，規範の id だけを示す。CADL Explorer は，バージョン 1.14.0 から報告，影響，指摘を表示する。提供しないもの：条項の文字列の前方一致ではなく構造による照合。

## M.13 未解決の点

1. **条項の挙げ方。** `provision:` は文字列であり，前方一致で照合する。`(b)(1)` と `(b)(1)(B)` は正しく照合できるが，同じ文書について `38805` と `38805(d)` のように書くモデルでは，結果が作成者の書き方に左右される。ELI（European Legislation Identifier），Akoma Ntoso の `eId`，日本の e-Gov 法令 API の条・項・号のような構造を持つ識別子を使えば，構造で照合できる。
2. **奉仕の程度。** `serves:` は奉仕するかしないかの 2 値である。主たる目的と副次的な目的，ないしはシミュレーションで規範を除いて測る法益への寄与は表せない。
3. **相反する法益。** プライバシーと公共の安全のように相反する法益の衡量は扱わない。2 つの法益が相反することをどう宣言するかは決めていない。
4. **典拠からの効力の期間。** `in_force:` は作成者が書く。効力の期間を機械で読める形で公開する典拠については，`uri:` から取得して照合する道具が考えられる。
5. **経過措置。** `transitional:`（K.4）で古いバージョンを続ける契約のインスタンスは，そのバージョンの典拠に基づく。M-10 はバージョンの基準日だけを照合する。
