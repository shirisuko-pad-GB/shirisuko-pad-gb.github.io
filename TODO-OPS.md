# 運用TODO (完了したら該当行を消す / 全部済んだらこのファイルごと削除)

## 🔁 第47回 (2026-12) への切替 — **2026-12-04 に手元の準備は済み・DB はレイド後に 1 本の SQL で** (本家の第47回: ハード日 2026-12-05・シーズン id 42)

- 済 (push 済み): `node scripts/build-characters.mjs ../しりすこPAD` (205 → 210 体・画像 201) → `node scripts/new-season.mjs` (raid.json / base.json = 2026-12・SLv 600 換算 B・union null / boss-catalog / presets / roster / seed.local.sql) → run-tests 72
- ボス: B1 シニスター (電撃PT) / B2 ヘビーメタル (水冷PT) / B3 マザーホエール (鉄甲PT) / B4 リビルドスプーキー (風圧PT) / B5 モダニア (灼熱PT)
- 属性表に 4 体を足した (本家の登録元 = game8 のページで確認・バーストも本家と一致): 紅蓮：神殺 = 灼熱 / キリ：ブラインドルドルフ = 風圧 / ブレッディ：サンタシュトーレン = 風圧 / スカイ = 鉄甲
- **ふるりの作業 (レイド後・12/5 の夜か 12/6 の朝)**: `gb-switch-2026-12.sql` (ふるりに渡したファイル = delete measurements → seed → score_bounds 1.0〜80.0 → open → 確認) を SQL Editor で丸ごと実行。
  手元に無ければ: `delete from public.measurements;` → `supabase/seed.local.sql` の中身 → `insert into public.score_bounds (season, min_score, max_score) values ('2026-12', 1.0, 80.0) on conflict do nothing;` → README (f) の update。
  ★ base.json はもう 2026-12 なので、open までの間 みんなのデータの 2026-11 は「中央値比」だけ (ふるり値 = ユニオン基準は 2026-11 の base に紐づくため出ない)
- 12/06: ふるりが切替 SQL を実行 → open (active_season 2026-12)。本家の月次JSON `data/2026-12.json` (22 人・66 凸) から `union-base.mjs --apply` → ふるり値の基準を入れた:
  電撃 22.31B (10 人) / 水冷 19.12B (9 人) / 鉄甲 16.64B (13 人) / 風圧 19.83B (11 人) / 灼熱 25.41B (10 人) — SLv 600 換算・締め凸を除く各メンバーのベスト凸の中央値
- 顔アイコン (12/04): ふるりの BlaBlaLINK 一覧 (ブックマークレット) の立ち絵から 7 体を作成 (`/usr/bin/python3 scripts/import-blabla-portraits.py list.json --apply` → build-characters)。
  新キャラ 4 体 + サクラ：ブルーム・イン・サマー / マキマ / パワー。**画像なしはシフティーとシュエンの 2 体だけ** (一覧に立ち絵が無い)。★ python3 は `/usr/bin/python3` (Pillow が入っているのはこれだけ)
- 残り (急がない): 英語名の無いキャラ 11 体 (`data/name-en.json`)・presets の集計で characters.json に無いアイコン ID 参照 106 件 (本家 DB の登録漏れの可能性・前からある)

## ⏸ 第46回 (2026-11) を閉じた — **2026-11-08 between** (display_season=2026-11・送信停止を REST で確認 = submit が「submissions are closed」)

- 締めの数字 (閉じる SQL の最後の select): 利用者 1,072 人・平均 SLv 740・提出 4,840 件。
  有効 (締め凸・範囲外を除く・get_total_distribution) 1,054 人・3凸そろった 595 人。5 属性とも解禁済み (n 350〜776)
- 結果発表カード 4 枚は 2026-11-08 に作成済み (`data/recap/2026-11/`・平均 SLv 入り・stats.json は commit 済み。PNG は gitignore)
- 凍結エクスポート `data/export/2026-11.json` 作成済み (between 後に取得 = 最終値・2026-11-08)。水冷 (編成つき 502 人) は n>=5 の編成が
  25 件で旧上限 20 を超えていたため、`supabase/15_comp_insights_cap.sql` (上限 50・11/08 本番適用済み) を入れてから取得。
  本家の `data/gb-export/` へ 2026-10 と 2026-11 をコピーするのは本家側の作業 (GB からは書かない)
- 編成つき提出率 (13 の末尾のクエリ): 手入力 2,465 件中 1,046 = **42%** / スクショ読み取り 2,028 件中 1,442 = **71%** / 全体 **55%**
  (第44回 53% → 第45回 37% → 回復)。スクショ読み取りの経路なら 7 割が編成つきなので、「強かった編成」カード (③④) は**続ける**
- 次: 本家に第47回のボスが登録されたら README のランブック (a)〜 で切替 (export は 15 適用後に先に済ませておく)

## 🌏 海外の利用者をどう見るか — **2026-11-08 に調べた。記録は足さない (ふるりの判断)**

- **国・言語は記録していない**: measurements に言語・国の列は無い (時刻・属性・SLv・ダメージ・編成・端末 ID・提出経路だけ)。
  画面の言語 (日本語 / English) は localStorage `spg_lang` に覚えるだけで送っていない。解析タグも無し。GitHub のトラフィック API はリポジトリの閲覧しか数えない (Pages の閲覧は 0 と出る)
- **直接の指標 = Supabase の API ログ** (Dashboard → Logs → **Logs Explorer**・BigQuery 方言・保持はプランで 1 日 / 7 日。シーズン全体は残らない):
  ```sql
  select h.cf_ipcountry as country, count(*) as submits
  from edge_logs
    cross join unnest(metadata) as m
    cross join unnest(m.request) as r
    cross join unnest(r.headers) as h
  where r.path like '%/rpc/submit_measurements%' and r.method = 'POST'
  group by country order by submits desc
  ```
  (数えるのは人でなく通信の件数。閲覧も見るなら path を `%/rest/v1/rpc/%` に。cf_ipcountry が無いと言われたら `cross join unnest(r.cf) as cf` + `cf.country`)
- **間接の指標 = 日本時間の提出時刻** (SQL Editor): `extract(hour from created_at at time zone 'Asia/Tokyo')` で時刻別に数える / 端末ごとに「JST 3〜8 時にしか提出していない」を数える。
  日本の夜ふかしと区別はつかない。measurements は切替 (a) で消えるので見るなら切替の前
- 取れるようにするなら: 提出に画面の言語 (ja / en) を 1 列足す (SQL 1 本 + js/backend.js の送信 1 行・匿名のまま)。国まで欲しければ端末のタイムゾーンだが位置に近い情報なので公開サイトとして集めるかは要判断。
  **第47回では足さない** (2026-11-08 ふるり「現状はここまで把握できれば OK・変更不要」)

## 🔁 第46回 (2026-11) から ふるり値の基準を「ユニオンの中央値」に — **2026-11-01 公開 (open 07:08)・基準も反映**

- ふるり値の 1.00 を「基準者ふるり 1 人の値」→「推しりをすこれ部のメンバーの中央値 (同じボス・SLv 補正)」に変更。
  名前はふるり値のまま (11/1 の朝に半日だけ「しりすこ値」「すこれ値」の名前で出していた — 運営判断で元の名前に戻した)
- 解禁しきい値を 属性 50→20 / 同一編成 15→10 / 3凸総合 50→20 に下げた (`supabase/14_lower_thresholds.sql`・本番適用済み = need 20 を確認)
- サーバーの score は「SLv 600 換算のダメージ (B)」(base.json `unit: slv-b`)。画面は中央値比 % が主役、ふるり値はサブ
- ユニオン基準: 本家の月次JSON `data/2026-11.json` (21人・63凸・締め凸10) から作成 (`node scripts/union-base.mjs --apply`)。
  鉄甲 24.60B (10人) / 電撃 17.61B (6人) / 灼熱 23.06B (14人) / 風圧 20.28B (12人) / 水冷 20.19B (11人) — SLv 600 換算。
  平均との差は 2〜5% (中央値を採用)
- 次シーズンから: 開いた時点ではふるり値は出ない (中央値比 % だけ)。ユニオンの集計後に union-base.mjs → push で出る
- 99_check_applied の 14・15 の行は 11/08 に確認 (ふるりが SQL Editor で実行)。stats.html の 5 属性も 11/08 に確認済み (全部解禁)
- サイトの「掲載ユニオン」欄 (data/site.json の partners) の めいでん さん紹介文の「ふるり値の算出方法を…」は名前を戻したのでそのままで OK

## 🖼️ 第46回の準備: 新キャラと顔アイコン — **2026-11-01 (自宅 Mac)**

- 本家DB から キャラ表を作り直し (204 → 205: **マリアン：クイーン** B3)。属性の表に マリアン：クイーン / ラプンツェル：サンクチュアリ (どちらも**灼熱**・GameWith で確認) を追記
- ふるりの BlaBlaLINK キャラ一覧 (ブックマークレットの list.json・202 件) の立ち絵から、画像が無かった 16 体の顔アイコンを作成
  (`scripts/import-blabla-portraits.py`)。**画像あり 185 → 200**。残る画像なし 5 体 (サクラ：ブルーム・イン・サマー / シフティー / シュエン / パワー / マキマ) は一覧に立ち絵が無い
- ⚠ **ラプンツェル：サンクチュアリ (B2・灼熱・10/29 実装) は本家DB に未登録** → 本家の設定タブ → キャラ管理で登録してもらう (GB は本家に書かない)。
  登録されたら `node scripts/build-characters.mjs ../しりすこPAD` → commit & push で画像と属性が付く (顔アイコンと属性は先に入れてある)
- 4 周年の残り 1 体 **紅蓮：神殺** は一覧にも本家DB にも無い (実装されて本家に登録されたら、一覧を取り直して同じ手順)
- 英語名が無い 6 体 (ギルティ：マイティバニー / シフティー / シュエン / シン：スウィフトバニー / プリム / マリアン：クイーン) は英語表示で日本語名のまま (推測で埋めない)
- 本家DB の「ノンテラ:クリムゾンナイト」(未確認・観測 2 回・情報なし) は OCR ゴースト扱いでスキップされている

## 📋 募集の目安表 — **2026-10-22 作成済み** (本家の新メンバー募集用)

- 第45回の measurements から「SLv 100 刻み × 属性 (+ 3凸合計) の 上位25% / 中央値 / 上位75%」の表と、
  SLv 50 刻みの分位グラフを作成。出力は Mac の `~/Desktop/しりすこPAD_GB_募集基準_第45回/`。
  作り方は `tools/recruit/README.md` (SQL Editor → Download CSV → node → ヘッドレス Chrome)。
  次のシーズンで作り直すときは SQL の `'2026-10'` を替えるだけ

## ⏸ 第45回 (2026-10) を閉じた — **2026-10-18 between** (display_season=2026-10・送信停止を REST で確認・みんなのデータ 5属性 表示OK)

- 結果発表カード 4枚は 2026-10-18 に作成済み (`data/recap/2026-10/`・stats.json は commit 済み)
- 凍結エクスポート `data/export/2026-10.json` 作成済み (between 後に取得 = 最終値)。第46回序盤の「前回の人気編成」の元データ
- 第46回の切替: 済 (上の「ふるり値の基準を ユニオンの中央値に」)
- ⚠ 第45回の **編成つき提出率が 53%→37% に急落**。13_input_source.sql (2026-10-18 適用済み) で提出経路を記録中。
  → 2026-11-08 に確認した (上の「第46回を閉じた」の節: 手入力 42% / スクショ 71% / 全体 55%)。③④ は続ける


## ✅ 第45回 (2026-10) への切替 — **2026-10-12 公開済み** (site_state open / active_season 2026-10・measurements 0 件・公開サイトで ドリアン 表示を確認)

⚠ 2026-10-12 の切替では **seed (fururi_bases) が抜けたまま open** になり、「みんなのデータ」が `unknown season/attribute: 2026-10 / WATER` で全滅していた
(Claude が渡した SQL ブロックで seed を「ファイルを貼る」というコメントにしていたため)。同日 fururi_bases を投入して解消 (5 属性とも表示 OK)。
**次回の教訓**: SQL は貼ればそのまま全部走る形で渡す。公開後の確認は入力画面だけでなく **stats.html の 5 属性** まで見る。

**切替の SQL (delete → seed → score_bounds → open) は実行済み。もう回さないこと** — 特に `delete from public.measurements;` は今実行すると第45回の提出が消える。

site_state は **between / display_season=2026-09** (2026-10-08 にふるりが閉じた・REST で確認)。手順は README「シーズン切替の運用ランブック」。

- 済 (2026-10-08): 本家に新キャラ 2 体 (ギルティ：マイティバニー / シン：スウィフトバニー・B3・水冷) を要確認で登録 →
  GB `update-roster.mjs ../shirisu-pad` で characters.json / presets.json を更新、`element-map.json` に水冷として追記。
  2026-09 の凍結エクスポートは c7d81b2 (別PC) で vendored 済み (本家 data/gb-export/2026-09.json と同一)
- ~~① 第44回を閉じる (between)~~ → **2026-10-08 済み**:
  `update public.site_state set status='between', active_season=null, display_season='2026-09', message='次シーズン準備中です', updated_at=now();`
  (site_state は anon が select しかできないので、PC からは実行できない)
- 済 (2026-10-12・Mac・Claude): ② 本家 season 36 の `fururi_simulation_scores` に 5 属性を登録 (ふるりが灼熱PTで締め凸したため、第45回は**5 属性とも模擬**が基準。
  灼熱 17.258B はスクショの値)。③ `node scripts/new-season.mjs ../しりすこPAD --season-id 36` → base.json SLv 604 /
  WATER 18.59 / IRON 27.09 / ELECTRIC 22.14 / FIRE 17.26 / WIND 19.02 (すべて模擬)。tests 66 / E2E 8 OK → push 済み。
  基準編成は 4/5 (灼熱PTの模擬は本家の模擬タブに未提出なので編成が無い)
- 済 (2026-10-12・ふるり・SQL Editor):
  1. `delete from public.measurements;` (between のいまのうちに・第44回の提出を消す)
  2. `supabase/seed.local.sql` の中身を実行 (2026-10 の基準投入。ファイルは gitignore なので、このPCで生成したものを使う)
  3. `insert into public.score_bounds (season, min_score, max_score) values ('2026-10', 0.1, 2.5) on conflict do nothing;`
  4. `update public.site_state set status='open', active_season='2026-10', display_season=null, updated_at=now();`
- ⚠ **①〜④ の順を守る。`delete from public.measurements;` は between にしてから**


## ✅ 済: 第44回 (2026-09) への切替 — **公開済み・稼働中** (2026-09-08 確認)

`site_state` = status:open / active_season:2026-09 / display_season:null、提出も蓄積中。
**切替手順 (delete → seed → score_bounds → open) は実行済み。もう回さないこと** —
特に `delete from public.measurements;` は今実行するとシーズンのデータが消える。
次シーズンの手順は README「シーズン切替の運用ランブック」が正。以下は経緯の記録。

- 済 (2026-09-05 自宅PC): ふるりの模擬5属性を本家 `fururi_simulation_scores` (season_id=30) へ同期
  (`本家 scripts/sync-fururi-sim.mjs --apply`。以後は模擬タブの手入力不要・毎シーズンこれを回す) →
  `node scripts/new-season.mjs ../しりすこPAD --slv 585` → raid/base/roster/presets を再生成 → tests → push。
  site_state は **between のまま** (display_season=2026-08 を read-only 表示中)。
  index の基準パネルは「表示中シーズン ≠ base.version」のとき自動で伏せる (app.js) ので、
  push 済みでも第44回の基準・ボスは画面には出ない (data/*.json 自体は公開リポジトリなので秘密ではない)
- 基準の内訳 (2026-09-05 時点): **実凸3属性** 鉄甲22.002B / 水冷18.291B / 電撃24.568B、
  **模擬2属性** 灼熱15.523B / 風圧18.795B。SLv585。
  実凸は本家 attacks (ハード日・締め凸担当ボスは除外) から自動取得し、模擬タブに同額が
  転記されていれば `source: actual` として「実凸」表示になる (new-season.mjs)
- ふるりが模擬を更新したら (灼熱は 9/5 に 13.718→15.523B、風圧は 17.334→18.795B へ変わった): 公開前なら
  本家で `sync-fururi-sim.mjs --apply` → GB で `new-season.mjs ../しりすこPAD --slv 585` を
  再実行して push し直すだけ (2026-09 の提出はまだ無いので基準の差し替えに副作用なし)。
  灼熱・風圧を実凸したら同じ手順で「実凸」表示に切り替わる。**open 後は基準を変えない**
- 新キャラ「ドレイク：グレイトヴィラン」(B3・風圧・2026-09-03実装) は登録済み。
  本家では🔍**要確認のまま** — 設定タブ → キャラ管理で**ふるり以外の運営**が根拠を見て
  「確認済みにする」を押すこと (登録から24時間経てば本人でも可)。要確認でも編成・OCR・GB は動く。
  図鑑アイコンは未入手なので当面は自作タイル表示 (入手したら本家に登録 → `update-roster.mjs`)
- キャラ画像は takedown 方式で掲載中 (README「権利方針」)。撤去要請が来たら README「撤去手順」
- 未着手: 本家の「🔍要確認」キャラ (is_confirmed=false + registered_by) をビルド警告に出す

## 🌐 英語対応で残っている穴 (2026-09-08)

測定画面・シェアカード・みんなのデータは英語化済み (仕組みは README「英語対応」)。
残りは **データ由来が2つ** と、**運用の判断が1つ**。急がないが、英語圏の利用者が増えたら効いてくる。

- **ボス名が日本語のまま** (`data/raid.json`)。英語表示でも「モダニア」等が出る。
  対応するなら raid.json にボス名の英語を持たせ、new-season.mjs でも引き継ぐ設計が要る
- **キャラ3体の英語名が未登録**: シフティー / シュエン / プリム。
  公式表記が分かったら `data/name-en.json` の `names` に足すだけ (`_unknown` にメモ済み)。
  **推測で埋めないこと** — 未登録なら日本語名のまま出るので実害は小さい
- (運用の判断) 英語のシェア文のタグは `#ShirisukoPADGlobal`、日本語は `#しりすこPADグローバル` と
  **分かれている**。拡散を1つのタグに集めたいなら統一する — `js/messages.js` の `ui.tags`

## ✅ 済: Supabase 東京リージョン移行の検討 → **見送り** (2026-08-10 ユーザー判断)

GB は **ap-south-1 (ムンバイ)** のまま継続する。**この件を再提案しないこと。**

判断の経緯:
- 2026-08-04「シーズン外になったら案内して」→ 2026-08-10 のシーズン終了時に案内した
- **無料プランは2プロジェクトまで**で、本家PAD (東京・2026-08 作成済み) と GB で枠が埋まっている。
  GB の移行には既存プロジェクトの一時停止/削除が必要で、移行中は GB が停止する
- 遅延 (+130ms/往復) の実害は小さく、1,433人が問題なく利用できた実績がある。
  **書き込みが多く遅延の影響が大きい本家は既に東京**なので、費用対効果で GB は据え置き
- リージョンは利用者から見えない (ホスト名に地域情報なし)。保存データは端末UUID・ダメージ・
  SLv・キャラ選択のみで氏名/メール/認証情報を持たないため、データ所在地の論点も立たない

再検討するとしたら「Pro プランに上げる」「本家を無料枠から外す」等で枠が空いたとき。
以下は当時作った手順 (必要になったら使う):
1. Supabase で新プロジェクト作成 — リージョン **Tokyo (ap-northeast-1)**
2. SQL Editor で `supabase/01〜09` を番号順に適用 → `99_check_applied.sql` で全行 applied を確認
3. `node scripts/gen-seed.mjs` → `supabase/seed.local.sql` を SQL Editor で実行 (slv_ratio/基準)
4. `score_bounds` の運用値を再設定: `update public.score_bounds set min_score=0.1, max_score=2.5 where season='<現行>';`
5. `js/backend.js` の URL / publishable キーを新プロジェクトに差し替え → テスト/E2E → commit → push
6. 旧プロジェクト (ムンバイ) は数日並走させてから Pause/削除 (巻き戻し保険)
※ 過去シーズンの測定データを持ち越したい場合のみ: 旧 SQL Editor で measurements を
   CSV エクスポート → 新プロジェクトへ import (client_id 等はそのまま入る)

## ✅ 済: 見え方確認用の仮データ (2026-07-30 投入 → 2026-08 のシーズン切替で消滅)

シーズン切替の `delete from public.measurements` で仮データ (client_id が
`dddddddd-dddd-4ddd-8ddd-%`) も一緒に消えた。2026-08-10 時点で 2026-07 の利用者は 0 で確認済み。
再度使うときは `node scripts/seed-demo.mjs --from 0 --to 350` (同範囲の再実行は同じデータ)。
消すときは `delete from public.measurements where client_id::text like 'dddddddd-dddd-4ddd-8ddd-%';`

## 🖼️ キャラ画像を BlablaLINK 図鑑アイコンに刷新 (2026-08-01)

ユーザー収集の図鑑アイコン181枚 (透過128px・resource_id付き) を組み込み。
**画像あり 67→180キャラ** (BlablaLINK 178 + 本家OCRフォールバック 2)。日本語名運用は不変
(ビルド専用の data/blabla-map.json で resource_id→日本語名を対応付け)。
- 画像はあるがマスタに無い: Frima(142) / Brid素体(70) / Soline素体(71) — 本家DBに登録されたら
  blabla-map に追記するだけで画像が付く
- マスタにあるが画像なし (未所持等・自作タイル表示): A2/エミリア/シフティー/シュエン/
  ジル・バレンタイン/パワー/プリム/マキマ/ミカ(+スノーバディ)/ラム/姫野/テラ:クリリ +
  スキン5種 (サクラ:ブルーム/ネオン:ブルーオーシャン/マクスウェル:オーディナリー/
  ラプラス:アルティメット/ルピー:ウィンターショッパー)
- ~~テラ:クリリ~~ → **OCRゴーストと判明** (2026-07-31 23:07 JST に観測1回・未確認・情報ゼロの
  自動登録行)。GB ビルドに除外フィルタを実装済み (未確認+観測≤1+情報ゼロはスキップ)。
  本家DBの行削除は任意 (設定→キャラ管理から。残っていてもGBには入らない)

## 🧪 技術負債メモ (Codexレビュー 2026-08-01)

- (2026-08-04 追記) 匿名 write RPC (submit / own-edits) にレート制限が無い —
  Supabase 側の設定か Edge Function 化で絞れるが、現状は shadow 集計 +
  「correct は既存行のみ」ガードで実害を抑えている。荒らしの実弾が観測されたら着手

- build-characters.mjs の取得ロジック (blabla優先/ゴースト除外/sticky ID/改名警告) に
  回帰テストが無い (現テストは characters.json スナップショット整合のみ)。
  DB fetch をモック注入できる形に切ってからテスト追加するのが筋 — 余裕のある時に

## 🔧 マクスウェルは2キャラ (2026-08-01 訂正)

- **マクスウェル** = 従来キャラ・**B3 鉄甲**アタッカー。本家DBに行が無い (ユニオンで未使用/OCR未検出) ため
  GBマスタにも入らない。図鑑アイコン (rid=102) と旧OCR画像は正しくこちらに紐付け済み —
  本家DBに登録されれば自動で画像が付く
- **マクスウェル：オーディナリーメカニック** = 最新実装の別キャラ・**B2 風圧**。図鑑アイコン未収集のため
  現状は自作タイル表示。BlablaLINK の図鑑から取得できたら assets/blabla-icons/<rid>.webp +
  blabla-map.json に追記で反映される
- 本家OCRの「マクスウェルオーディナリー」(観測9回) は新キャラの読み取り → _name_aliases で正式名に名寄せ

## ✅ SLv1000超対応 → SLv1183 まで拡張済み (2026-08-23)

めいでんさんの実測が SLv1183 まで揃った (既存1〜1000はシートと全件一致を検証)。
① slv-ratio.json 追記 (本家 data/) ② gen-seed 再生成 ③ 12_slv_1183.sql で CHECK 拡張
④ SLV_MAX / input[max] 更新 — の4点すべて実施。
**SQL は 12 → seed.local.sql の順で実行すること** (逆だと 1001+ が CHECK 違反)。
本家PAD側はテーブルの最大キーから上限を導出するよう変更済み (次の拡張はデータ差し替えだけ)。

## ~~⚠️ SLv1000超が測定できない (2026-08-01 判明・要対応)~~ (解消済み・経緯として残す)

SLv補正テーブル (めいでん+ふるりの実測) が **1〜1000 まで**しかなく、
ゲーム内の超上位帯 (SLv1000到達済み) が測定できない。
- 現状の扱い: 上限超は入力時点で丁寧な案内を出して測定させない (誤った数値を出さない)
  — js/app.js の SLV_MAX。サーバー側も 01_schema の CHECK と slv_ratio が 1〜1000
- **次の対応**: めいでんさんに SLv1000超の実測値を依頼 → 揃ったら
  ① slv-ratio.json 追記 → ② gen-seed で seed 再生成 → SQL Editor 実行
  ③ 01_schema の CHECK 上限を拡張 (要マイグレーション) ④ SLV_MAX と input[max] を更新
- 参考 (外挿の手がかり): 末尾は +842/843 でほぼ一定、20レベルごとに段差
  (841/861/…/981)、段差の値は約1.068倍ずつ等比増加。ただし**推定値は入れない方針**

## 📍 引き継ぎメモ (2026-07-31 職場PC作業終了時点)

- **現在地**: main = c94ab12・全コミット監査済み (Codex 併用)・CI green・デプロイ済み。
  Supabase は 01〜08 全適用 + score_bounds [0.1, 2.5]。テスト: unit 41 + E2E 14 全パス。
- **2026-07-31 (職場PC) に入った主な変更**:
  - **総合の統計監査 (Codex)**: 現行の「各凸の中央値比の算術平均」は数学的に正当と結論
    (k係数の約分は厳密・SLv補正は行単位で実施済み・ボス補正は中央値除算に内蔵)。式は変更なし、
    誤読防止の文言のみ厳密化 (「合計ダメージの比ではありません」明記)。
  - **結果画面に tips**「❓ この%はどう計算している?」(折りたたみ) — SLv散布図の
    「真ん中の人の曲線=100%」の言い方で属性%/編成内%/総合を先回り開示。
  - **編成の見える化**: 結果カードとシェアカード v6 (canvas 1200x800) の両方に
    「使った編成 (5人タイル・バースト順表示 = tiles.js sortForDisplay)」+
    「編成内% (同一編成の中央値比・15人未満は解禁案内)」。結果カードの序列は
    シェアカードと同じ「属性%大 → 編成タイル → 編成内% 26px → 分布」(実機FBで昇格)。
    3凸総合は編成補正なしのまま (誰でもどこか1凸で強サポを使えるため — ユーザー判断)。
  - **OGP刷新**: リンクプレビューを「しりすこPAD GB / Developed by 推しりをすこれ部 (ロゴ)」に。
    og:title 変更 + og:image ?v=2 でクローラキャッシュ破り。
    ※ 過去に貼った場所は旧パネルが残ることあり — 新規投稿で確認する。
- **編成内%の実機確認レシピ** (仮データのTOP編成と完全一致で提出すると解禁済み分布が見える):
  灼熱=プリセット#1 (69票) / 水冷=#2 (98票) / 鉄甲=#1 (69票) / 風圧=#3 (66票) /
  電撃=手動 アニス:スター/クラウン/シンデレラ/アニス:スパークリングサマー/メイデン:アイスローズ (80票)。
  職場PCで水冷×同一編成70人=160% の表示は確認済み。
- **2026-07-30 夜 (自宅Mac) に入った主な変更**:
  送信中オーバーレイ (メンバー作 Now Loading GIF・最低1秒・多重送信ガード・背面inert) /
  結果カードの主従をシェアカードと統一 (中央値比%主役・ふるり値サブ・基準値ピル撤去) /
  シェアカードに実ダメージ◯◯B と単発SLv 追加 / シェアカード右上にユニオンロゴ
  (メンバー作バナーから背景透過抽出 — scripts/extract-union-logo.py で再生成可) /
  トップに募集バナー掲載 + 文言正式化 (ユニオン「推しりをすこれ部」・ダイヤ帯目標) /
  stats 編成ランキング大タイル化 / GIF 1.5倍減速。
  アセット出典: 募集バナー原本 = 自宅Mac ~/Desktop/IMG_9745.JPG (リポジトリに同内容の
  assets/recruit-banner.jpg あり)・GIF原本 = ~/Downloads/IMG_0385.GIF。
- **別PCでの最初の一歩**: 両リポジトリを同じ親フォルダに pull → GB の CLAUDE.md →
  `node tests/run-tests.mjs`。Codex フラグは PC ごと: 本家側で `touch .claude/hooks/.codex-on`。
  **作業開始時は必ず git fetch で別PC分を確認**。
- **決定済み (2026-07-30)**: Codex 運用は2レーン化せず**基本併用のまま** (外すときはユーザーが都度指示)。
- **未決の判断事項** (ユーザー判断待ち):
  1. IDEAS-pad-integration.md (本家活用6案) の着手順 — 本家 ROADMAP への転記もまだ
- **実機確認まだ**:
  - 新レイアウトの結果カード (編成内% 26px 昇格 = c94ab12) と シェアカード v6 (編成タイル+編成内%列)
  - iOS 自由枠ピッカーの重なり修正 (c6fe567/ee7b3e0) — まだ重なるならスクショ+iOSバージョンを聞く
  - 07-30 自宅Mac分 (シェアカード右上ロゴ・送信中GIF・募集バナー)
  - 新OGPパネル (Xに新規で貼って確認)
- **✉️ 公式への画像使用許諾 → 2026-08-31 に takedown 方式で掲載を再開 (ユーザー判断)**。
  経緯: 二次返信 (2026-08-10「詳細は二次創作ガイドラインを参照」) で掲載停止 → 権利元窓口
  `business@shiftup.co.kr` へ 2026-08-10 に申請、その後も複数回送ったが**案件として認識されず
  実質回答なし** → 「権利者に言われたら必ず・即日消す」を条件に、今後のシーズンで画像を使う。
  撤去手順は README「権利方針 → 撤去手順」(`USE_CHAR_IMAGES = false` の1行 push で即切替)。
  **催促はしない**。返信が来たら下の分岐で対応:

  照会した内容 (2点):
  1. 本ツールはゲームではなくプレイ記録の補助ツールだが、第3条3項 (ゲームIPを活用した
     ゲームの製作・配布・サービスの禁止) の対象になるか
  2. (1)が問題なければ、編成識別を目的としたキャラクターアイコン画像の表示を許諾いただけるか
     (非営利維持・著作権表示・小サイズ限定・再配布機能なし・要請時は即時停止、を約束)

  **返信が来たときの分岐**:
  - **許諾あり** → 現状維持。条件付き許諾なら条件を README の権利方針に明記してから反映する
  - **不許可 / 削除要請** → README「撤去手順」を即日実行 (`USE_CHAR_IMAGES = false` → push が最優先)
  - **(1)が「対象になる」** → サイトの公開自体を止める判断が必要。ユーザーに即共有すること

  ※ 以下は撤回済みの旧方針の記録:
  - 実装: tiles.js ハイブリッド (USE_CHAR_IMAGES フラグ = 即時撤去レバー)。
    build-characters が本家から画像コピー (67キャラ・使用率TOP20は全属性100%カバー)。
    シェアカードも画像タイル + 最下部に著作権表記
  - 公式から続報が来たら: 許諾条件に合わせて調整 / 不許可なら USE_CHAR_IMAGES=false → push (即日)
