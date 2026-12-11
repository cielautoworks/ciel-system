# ciel-system 共通仕様書（アプリ間の「契約」部分のみ）

最終更新: 2026-12-07

## この文書の位置づけ

car-app・ciel-systemハブ(`cielsystem_index.html`)・ads.html・ju-history.html・pricing.html・pricetag.htmlは、互いのコード(JS/HTML)を一切import・参照しない、完全に独立した静的HTMLファイルである。つながっているのは以下の2点だけ:

1. 共通のFirebase Realtime Database(`ciel-autoworks`)を読み書きしていること
2. 一部のツール間で、URL遷移＋クエリパラメータによる画面連携があること

**この文書に書かれている内容(1〜4章)を変更する場合は、関係する全アプリに影響するため、単独アプリのセッション/リポジトリだけで進めず、必要性を確認してから行うこと。** これ以外の部分(見た目・そのアプリ内だけで完結する機能)は、各アプリ専用のセッション/リポジトリで自由に進めてよい。

**各アプリ専用のセッション(別チャット・別リポジトリ・別worktreeなど)で作業を始める前に、必ずこの文書を先に読むこと。**

## 1. Firebase（共通データベース）

- プロジェクト: `ciel-autoworks`
- Realtime Database (asia-southeast1)
- 設定値(全アプリ共通。クライアント側に埋め込まれる公開情報であり、各ファイルに既に記載済み):

```js
const firebaseConfig = {
  apiKey: "AIzaSyAFJKdWkTa9WvX9W3ZA95P0BoDDugQUkuM",
  authDomain: "ciel-autoworks.firebaseapp.com",
  databaseURL: "https://ciel-autoworks-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "ciel-autoworks",
  storageBucket: "ciel-autoworks.firebasestorage.app",
  messagingSenderId: "266528519369",
  appId: "1:266528519369:web:d32686387aa9b0362cc918"
};
```

- Firebase Storageは2026年2月よりSparkプランで使用不可のため、画像もRealtime Database内にBase64で保存する方式に統一されている(ads.htmlのAA出品票画像を参照)。新しいツールで画像を保存する場合もこの方式を踏襲すること。

## 2. ルートノード対応表

2026-10-16に各担当セッションがコードを調査し、実際の読み書きに合わせて更新した。「その他の書き込み(実態)」列は本来の担当外からの書き込みで、整理するかどうかは未決定(下の「既知の課題」参照)。

| ノード | 主な書き込み元 | その他の書き込み(実態) | 読取専用で参照するツール | 内容 |
|---|---|---|---|---|
| `stock/{id}` | car-app | ハブ(棚卸CSVで未登録車を新規登録。登録済みの車は、`price, total` をCSVの値で自動上書きし、`color, name, year, shaken, sup, date` は確認画面で承認した項目に限り項目単位で更新。空欄・0円では上書きしない。`vin` とcar-app専用項目は書かない) | ads.html(在庫一覧。v1.33〜。店頭未着(`undelivered`)・納車待ち(`sold`)の車は在庫一覧に出さない。広告サイトのデータに載っている車はstatus1に関係なく表示)、ju-history.html、pricetag.html、flyer.html(掲載車両の選択)、analysis.html(在庫の集計。在庫タブを開いた時に get で読む) | 在庫車両。フィールド例: `id, vin, name, color, year, shaken, sup, date, price, total, regNo, status1, status2, memo`。car-appはこのほか `cleaned, photographed, maintained, needsParts, isLoaner, addedAt, displayNote, deliveryClean, deliveryMaint, docDone` も持つ |
| `stockArchive/{id}` | car-app | ハブ(売約確認で「納車完了」を選んだ車をアーカイブ。下の「売約確認」参照) | ハブ、ju-history.html、pricing.html | 納車済みアーカイブ(stockと同形式＋`archivedAt`) |
| `cars/{id}` | car-app | ハブ(アーカイブした車を `stockId` に持つ代車・レンタカー登録を削除) | - | 代車・レンタカー。`stockId`経由でstockを都度参照(vin・colorは持たない) |
| `juHistory/{normVin}/{source_kai_shuppinNo}` | ju-history.html | pricing.html(精算書CSV取込) | ハブ、pricing.html | オークション出品・落札履歴。フィールド例: `source, kai, date, shuppinNo, carName, grade, nendo, category('shuppin'|'rakusatsu'), status, pref, sharyDai, recycle, shuppinRyo, seiyakuRyo, rakusatsuRyo, jizei, maxBid` |
| `adsData/{carsensor,goonet,quicknetwork,autoserver,jutentori}` | ads.html | - | pricetag.html(carsensor, goonet)、flyer.html(carsensor, goonet) | 各広告サイトの掲載データ(ads.html v1.39〜、carsensor の各行に修復歴照合用の年式(西暦)と色も保存) |
| `adsData/tanaoroshi/{normVin}` | ハブ(棚卸CSV取込。未登録分を追加し、登録済みの車は確認画面で承認した項目に限り項目単位で更新) | - | ads.html、ju-history.html、pricing.html | 棚卸CSV由来データ(`car_name, color, shaken, shiire_date`) |
| `adsData/lastUpdated, noGyohanVins, manualShufuku, excludedVins` | ads.html | - | pricetag.html(manualShufuku)、flyer.html(manualShufuku) | 更新日時・業販除外フラグ・修復歴手動設定・掲載対象外の車両(`excludedVins/{正式VIN}=true`。ads.html v1.34〜。キーはcanonicalVinMapの正式VIN。他ツールは現時点で未使用) |
| `adsData/aaPhotoCounts` | ads.html | car-app・ハブ・pricing.html・pricetag.html(ads.html v1.40・pricing.html v1.22 は車両1件分だけ更新。ads.htmlの「AA枚数の再集計」と、ハブ・car-app・pricetag.htmlは全体を上書き) | ju-history.html | AA画像枚数 |
| `aaPhotos/{VIN}` | ads.html | car-app・ハブ・pricing.html・pricetag.html | ju-history.html | AA出品票画像(`img1, img2`)。通信量対策で一覧データとは別パスに保存し、モーダルを開いた時だけ取得する |
| `pricingData/{normVin}` | pricing.html(v1.22〜、編集した項目だけを項目単位で更新) | ハブ(`manualCost`。棚卸CSVの税抜仕入金額を確認なしで自動上書き。空欄・0円・落札記録ありの車は書かない) | ads.html(`retailTarget`、`body`、`as`。総額・業販価格を価格ずれの基準に使用)、pricetag.html(`body`)、flyer.html(`body`。支払総額=body+10万円)、ハブ | 車体価格(`body`)・`extraCost, as, marginTotal, marginWholesale, retailTarget, manualCost, manualRecycle, updatedAt` |
| `priceTagTemplates/{templateId}` | pricetag.html | - | - | 価格表テンプレート設定 |
| `priceTagData/{vin}/manual/{field}`, `printTarget`, `templateId`, `lastPrintedAt`, `lastPrintedPrice` | pricetag.html | - | - | 一覧の個別編集値・印刷対象・使用テンプレート・最終印刷日時と価格 |
| `flyerLayouts/{layoutId}` | flyer.html | - | - | チラシのレイアウト(配置・サイズ・番号・コマデザイン等の小さなJSON。画像なし)。キーは各レイアウトのID(英数字)で、数は可変。削除したレイアウトは `{deleted:true, ua}` の目印を残す(他のパソコンへ削除を伝えるため)。各レイアウトJSONに、選択した車台番号(normVin)の配列 `cars`(掲載順)を含む。変更の0.5秒後に自動保存 |
| `flyerCells/{A\|B\|C\|D}` | flyer.html | - | - | コマテンプレ(コマデザインA〜D)。`{json:文字列, ua:更新時刻}`。jsonに縦横比・項目配置・外枠設定・飾り画像のIDを含む(画像本体は `flyerImages`)。変更の1.5秒後に自動保存 |
| `flyerImages/{imgId}` | flyer.html | - | - | チラシのレイアウトに置く画像(WebP/Base64、長辺縮小済み)。「保存」ボタンを押した時だけ書き込む |
| `flyerCarPhotos/{normVin}` | flyer.html | - | - | チラシ用の背景透過車両画像(1台1枚)。`{name, data:Base64(WebP/PNG・縮小済み), ua}`。AA画像(`aaPhotos`)とは別物 |
| `flyerCarPhotoIndex/{normVin}` | flyer.html | - | - | `flyerCarPhotos` に画像があるかの目印 `{ua}`(一覧表示用に軽く読むため) |
| `carsensorRestoration` | カーセンサーのスクレイピング(python フォルダの carsensor 系スクリプト。carsensor_daily.bat から毎朝実行。このリポジトリの外) | - | ads.html | カーセンサー掲載中の自社車両の修復歴。`{updatedAt, items:{<URLの物件ID>:{total(支払総額・円), year, mileage(km), color, restoration('あり'\|'なし'), url, fetchedAt}}}`。毎朝、自社分だけでノード全体を置き換える(書き込み元はスクレイピングのみ)。値の形式: updatedAt・fetchedAt はミリ秒の数値。total は円の整数(84.8万円→848000、四捨五入で誤差を避ける)。mileage は km の整数(13.9万km→139000)で、取れない場合は 0 にせず null か省略。year は西暦4桁の文字列。color はページ表記のまま(全角可)、空欄なら空文字。ads.html は総額・走行距離を1,000単位に丸めて照合する。車台番号を持たないため、ads.html は 支払総額・年式・走行距離・色 の4項目でカーセンサーの行と突き合わせ、修復歴の「候補」として表示する(優先順位: 手動設定 > グーネット > このノード。manualShufuku へ自動で書き込まない) |
| `analysisData/meta`, `analysisData/body` | ハブ(売上CSVの取込。ハブv1.16〜) | - | analysis.html(v1.05〜読み取りのみ) | 分析用データ(2026-12-08追加)。他の端末で同じ分析を見るために保存する。`meta={updatedAt, salesCount}`(stockDate は v1.04 で廃止)。`body` = 売上の最小限の項目(日付・区分・車名・年式・支払総額・走行距離)を gzip+base64 にした文字列(在庫は2026-12-10から `stock` を直接読むため、body から外す)。顧客の個人情報・車台番号は含まない。購入者に「千々石」を含む0円の売上(倉庫用の車を在庫から外すための処理)は、取込時に除外して保存しない(2026-12-11)。開いた時は meta だけを get で読み、updatedAt が変わった時だけ body を読む(常時購読しない)。meta と body は1回の update で同時に書く |
| `tasks/{id}` | car-app | - | - | car-app専用のタスクカード(v2.02〜)。`{id, title, priority(high/mid/low), assignees{O,T,I,S}, steps{key:{label,done}}(工程ボタン。v2.03〜), stockId, vehicleName(車両の紐づけ。v2.04〜), due, order, done, doneAt, createdAt}`。完了分も削除せず残す(過去の作業)。car-appはここだけ常時購読する |
| `newsLog` | car-app | ハブ(棚卸CSVでの新規登録・売約確認の通知) | - | 変更履歴(car-appが3ヶ月より古いものを自動削除) |
| `inspections`, `inspectionPhotos`, `loanHistories` | car-app | - | - | car-app専用(点検シート・貸出履歴) |
| `listings`, `listingPhotos` | (廃止) | - | car-app(読取・削除のみ) | v1.90で廃止した旧方式の残り |

**既知の課題(2026-10-16調査。対応方針は未決定)**
- `adsData/aaPhotoCounts` を複数ツールが全体上書きしており、同時に使うと他ツールの更新分が消えるおそれがある。ads.htmlの「データ更新」は `adsData` 全体を丸ごと上書きする。
- `aaPhotos` のキーがツールによって違う(car-app: 生のVIN、ads.html: canonicalVinMapの正式番号、その他: normVin)。
- ハブは、棚卸CSVから `stock` に新規登録する時にVINを正規化して保存している(3章の「生の表記のまま」と異なる)。

**棚卸CSVの取込はハブに一本化する(2026-12-07決定。2026-12-08 ハブv1.10・pricing.html v1.22・ads.html v1.40・car-app v1.99 で移行済み)**

取込場所によって価格が入らない・車名の表記が違うなど結果がばらついていたため、棚卸CSV(車両棚卸一覧)の取込はハブ(index.html)だけで行う。
- **ハブ**: 1回の取込で次をまとめて行う。文字コードは自動判定(BOM付きUTF-8・BOMなしUTF-8・Shift-JIS)。見出し行は「車台番号」と「車名」を含む行で探す。
  - 未登録車の新規登録: `stock`(`price`=仕入金額列、`total`=合計列もそのまま入れる)、`adsData/tanaoroshi`、`newsLog`。
  - 登録済みの車の更新: 金額(`stock` の `price, total`)はCSVの値で自動上書きする(2026-12-09 ユーザー決定: 金額はCSVを正とする)。`color, name, year, shaken, sup, date` と tanaoroshi の4項目は、差分の確認画面で承認した項目だけ項目単位で更新する。**CSVの値が空欄・0円の項目では既存値を上書きしない。**
  - 原価: `pricingData/{normVin}/manualCost` = 税抜仕入金額(円の整数に四捨五入)。確認なしで自動上書きする(既存値と違う場合も)。空欄・0円は書かない。取込後に更新した台数を表示する。juHistoryに落札(rakusatsu)記録がある車は従来どおり書かない。
  - 車名の表記: `stock.name` はcar-appと同じ方式(英数字を全角)で保存する。`tanaoroshi.car_name` はCSVのまま。差分判定は NFKC で正規化して比べ、表記だけの違いでは「変更あり」にしない。
  - stockArchive にある車台番号(再仕入の可能性): 確認画面に別枠で出し、初期状態はチェックなし(承認した時だけ新規登録)。
  - リサイクル列は現時点では取り込まない(取り込む場合はユーザーに確認してから)。
  - 書き込みはすべて `update()` の項目単位。ノードやレコードを丸ごと `set()` しない。
- **pricing.html・ads.html**: 棚卸CSVの取込ボタンをやめ、ハブへのリンクに置き換える(pricing.html の精算書CSV取込は対象外で、そのまま残す)。
- **car-app**: 新規登録用のCSV取込をやめ、ハブへのリンクに置き換える(v1.99)。「棚卸更新」も、下の売約確認をハブへ移した時点で削除する。
- **売約確認(CSVに無い在庫車の処理。2026-12-09決定でcar-appの「棚卸更新」からハブへ移す)**: ハブの取込の確認画面に、`stock` にあってCSVに無い車(`normVin` で照合)を並べ、車ごとに次の3択を選ぶ。初期値は「そのまま」。
  - **そのまま**: 何も書かない。
  - **納車待ち**(販売後に納車整備をして後日納車する車): `stock/{id}` に `status1:'sold', deliveryClean:true, deliveryMaint:true, deliveryMaintItems:null, docDone:true, cleaned:false, photographed:false, maintained:false` を項目単位で書く(car-appの棚卸更新と同じ)。アーカイブはしない。後日car-appで「納車完了」にした時に、car-appがアーカイブする(従来どおり)。
  - **納車完了**(販売済みで直接アーカイブする車): car-appの手動アーカイブと同じ内容を、1回の `update()` でまとめて書く。`stockArchive/{id}` = `stock/{id}` の全項目そのまま(vinは生の表記のまま) + `archivedAt`(ミリ秒)、`stock/{id}` = null、その車を `stockId` に持つ `cars/{carId}` = null、`newsLog` に「{車名}{色}が納車完了しました」(代車登録を解除した時は「(代車・レンタカー登録も解除しました)」を付ける)。`inspections`・`inspectionPhotos`・`loanHistories`・`aaPhotos`・`adsData/aaPhotoCounts` は触らない。
  - 貸出中の代車・レンタカーとして使っている車は「納車完了」を選べないようにする。
  - 書く直前に `stock/{id}` がまだあるかを確かめ、無ければ書かない。
- **売上CSV(車両売上一覧)もハブで取り込む(2026-12-10決定)**: ハブの取込口は、棚卸CSVと売上CSVを見出しで見分ける(売上: 売上計上日付・車名・請求先名・販売区分名・支払総額 を含む行)。売上の解析・期間の置き換え(CSVの「売上日付範囲」の期間だけ置き換え、それ以外の期間は残す)・gzip+base64 の保存形式は、analysis.html v1.04 の処理をそのままハブへ移す(`analysisData/meta`・`body` の形式は変えない)。ハブが書いた後、analysis.html は売上CSVの取込をやめ、読み取りだけにする。顧客名・電話・住所・車台番号は保存しない。
- **car-appの上書き防止**: car-appは `stock` を起動時と🔄の時だけ読むため、開いたままだと、ハブでアーカイブした車を古い内容で書き戻すおそれがある。car-appは `stock/{id}` に書く前に、その車がまだ `stock` にあるかを確かめ、無ければ書かずに再読み込みを促す。
- **全員**: 共有ノードを、画面に読み込んだ古い内容で丸ごと書き戻さない(pricing.html の保存、ads.html の「データ更新」が該当。項目単位の `update()` にする)。

**注意**: `stock.price`・`stock.total`は棚卸CSV由来だが用途が未確認。推測で原価・粗利計算等に使わないこと(使う場合は必ずユーザーに確認する)。

## 3. 車台番号(VIN)の正規化・突合ルール

```js
function normVin(v){ return (v||'').replace(/\s+/g,'').toUpperCase(); }
```

- 全ツール共通。車両データを他ツールのデータと突合する時のキーは必ずこの関数を通す。
- `stock/{id}/vin`自体は正規化前の生の表記(ハイフン区切りの型式-シリアル形式が基本)のまま保存される。car-app側の既存動作を変えないため、正規化は参照側(突合する側)で行う。
- **ads.htmlのみ**、型式の表記ゆれ(例: `ZWR80-XXXXXXX`と`ZWR80G-XXXXXXX`)を追加で吸収する`canonicalVinMap`という上位ロジックを持つ(同一製造番号で型式が前方一致する場合は同一車両とみなす)。
- **pricetag.html等、新しいツールはこの「あいまい一致」は踏襲せず、normVinの完全一致のみを使う方針**(2026-10-02決定)。表記ゆれによる取りこぼしは既知の制約として残る。新しいツールを作る際、どちらの方式を踏襲するかは実装前に確認すること。

## 4. 画面間リンク(URL連携)の規約

- 各ツールは別ファイルのまま、ヘッダーのボタンでURL遷移する方式(1ファイルへの統合はしない方針。理由: ID・変数名の重複が多く書き換え範囲が大きいため。2026-09-28決定)。
- 検索ボックスの入力中文字列は、リンクをタップした瞬間にURLの`?q=`パラメータへ反映される。遷移先のページは読み込み時にこのパラメータを見て検索欄に自動入力し、絞り込みも自動実行する。
- 実装済みのリンク: ads.html⇔pricing.html(相互)、ads.html⇔pricetag.html(相互)、pricing.html⇔pricetag.html(相互)。ciel-systemハブ→各ツール(「🏠 一覧へ」で戻るリンクは各ツール側に維持。car-appのみ外部URLで新しいタブを開く)。
- `?q=` の対応状況(2026-10-20更新): ads.html・pricing.html・pricetag.html(v1.28〜)は受け取りと送り出しの両方に対応。flyer.html(v1.35〜)は受け取り(③画面の検索欄に入れて絞り込み)と、ads・pricing・pricetagへの送り出しに対応。ju-history.html・ハブ・car-appは `?q=` を使わない。
- flyer.html のヘッダーに ads.html / pricing.html / pricetag.html へのリンクがある(クリック時に検索欄の文字を `?q=` で渡す)。逆方向(ads・pricing・pricetag → flyer.html)のリンクは未実装(追加する場合は各担当で。flyer側は `?q=` を受け取れる)。
- **新しいツール間リンクを追加する場合、または`?q=`以外の新しいクエリパラメータを導入する場合は、両端のツールに影響するため、どちらか片方のセッションだけで進めず、両方を確認してから実装すること。**

## 5. 新しいツールを作る/既存ノードを参照する時の原則

- 既存ノード(`stock`, `stockArchive`, `cars`, `juHistory`, `adsData`等)は基本「読み取り専用」として参照し、自分専用の新しいノード(例: `pricingData`, `priceTagData`)にだけ書き込む。
- 新しいツールを作る場合、ads.html・ju-history.htmlと同じ見た目・設計(ダークモード対応、カード/テーブルのCSSパターン、Firebase共有)を踏襲する。
- バージョン表記は修正のたびに+0.01する(新規ツールはv1.00開始)。
- 仕入先名(`stock.sup`)を画面に表示するときは `displaySupplier()` で変換する(表示だけの変換で、保存値は変えない): 「新潟県中古車販売商工組合」を含む→`JU新潟`、「トヨタユーゼック」または「TAA東北」を含む→`TAA東北`、それ以外はそのまま。実装済み: pricing.html・pricetag.html・flyer.html。car-appは未対応(2026-10-20依頼)。ハブ・ads・ju-historyは仕入先名を表示しない。
- 支払総額は `pricingData.body + 100000`(円。各ファイルの定数 `TOTAL_ADD`)で計算する。pricing.html・pricetag.html・flyer.html・ads.html で共通。値を変える場合は4ファイルを同時に直すこと。業販価格は `pricingData.as`(円)をそのまま使う。ads.html は、この総額を カーセンサー・グーネットの支払総額の、業販価格を QuickNetwork・オートサーバー・JUテントリの業販価格の、価格ずれの基準にする。

## 6. アプリ↔GitHubリポジトリ対応表

| ローカルファイル名 | 保存先リポジトリ | リポジトリ内パス |
|---|---|---|
| `carapp_index.html` | `cielautoworks/car-app` | `index.html` |
| `cielsystem_index.html` | `cielautoworks/ciel-system` | `index.html`(ハブページ) |
| `ads.html` | `cielautoworks/ciel-system` | `ads.html` |
| `ju-history.html` | `cielautoworks/ciel-system` | `ju-history.html` |
| `pricing.html` | `cielautoworks/ciel-system` | `pricing.html` |
| `pricetag.html` | `cielautoworks/ciel-system` | `pricetag.html`(2026-10-16にGitHub上の存在を確認済み) |
| `flyer.html` | `cielautoworks/ciel-system` | `flyer.html`(チラシ作成。2026-10-20新規。ハブにリンクあり) |
| `analysis.html` | `cielautoworks/ciel-system` | `analysis.html`(分析。2026-12-08 v1.00。ハブに「分析」リンク。売上台数ダッシュボード。売上は `analysisData`(ハブが車両売上一覧CSVから書く)を、在庫は `stock` を、どちらも読み取り専用で読む。カーセンサー市場のデータ(vehicle_history.csv)だけは analysis.html で読み込み、ブラウザ内だけに保存) |

既知の未対応事項: `ciel-system`リポジトリ内に、正しい`ju-history.html`とは別にハイフンなしの`juhistory.html`という重複ファイルが存在する(過去のリネームミスの残骸)。削除は破壊的操作のため未実施。

## 7. GitHub連携(ローカルgit運用)

- 2026-10-16より、ユーザーのPC上のローカルリポジトリ + Claude Code(デスクトップアプリ)で編集・commit・pushする運用に移行。
  - `C:\cielautoworks\claude\document\app\repos\carapp` → `cielautoworks/car-app`
  - `C:\cielautoworks\claude\document\app\repos\cielsystem` → `cielautoworks/ciel-system`
- 認証はWindows版gitのGit Credential Manager(ブラウザでGitHubにログイン)を使う。トークンをチャットに貼る必要はない。
- 各アプリの修正はアプリごとに別のworktree(別ブランチ)で行い、mainへのマージとpushはユーザーの確認後に行う。
- 参考(旧運用): Claudeのクラウドサンドボックス環境からの直接pushは、セッション単位の「認可済みリポジトリ一覧」により拒否されていた(2026-09-16確認)。そのため「チャットで編集→ダウンロード→手動UP」で運用していた。

## 8. この文書の更新ルール

- 1〜4章(Firebase構造・ノード対応表・normVin規約・URL連携規約)の内容を変更する場合は、関係する全アプリのセッションに影響するため、**変更前に必ずこの文書を更新**し、関連する全アプリ側の実装にも反映されているか確認すること。
- 5〜7章は運用ルール・参考情報であり、随時更新してよい。
