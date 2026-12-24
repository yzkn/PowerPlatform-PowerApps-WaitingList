# Muko-machi

行列に並ぶユーザーに対して呼出番号票（QR コード）を発券し、受付状況を管理する Power Apps アプリケーションです。

ソリューション名は `WaitingListSolution` です。発券、呼び出し、待ち状況の表示を、3 つのキャンバスアプリで分担します。

---

## ユーザー操作画面

<img style="height: 300px;" src="image/screenshot/CustomerTerminal01.png" alt="人数と席を選択して発券する画面"> <img style="height: 300px;" src="image/screenshot/CustomerTerminal02.png" alt="呼出番号票">

## 店舗操作画面

<img style="height: 300px;" src="image/screenshot/StoreTerminal01.png" alt="受付の一覧"> <img style="height: 300px;" src="image/screenshot/StoreTerminal02.png" alt="QR コードを読み取って状態を更新する画面">

## 表示用画面

<img style="height: 300px;" src="image/screenshot/DisplayTerminal01.png" alt="呼び出し中の番号と、もうすぐ呼び出す番号の表示">

スクリーンショットは、バージョン 1.0.0.0 のものです。1.1.0.0 では、一部の文言と、呼出番号票の QR コードの内容が異なります。

---

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/WaitingListSolution_1_1_0_0.zip](Solutions/WaitingListSolution_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [WaitingListSolution_1_0_0_0.zip](WaitingListSolution_1_0_0_0.zip) | 以前のバージョン |

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| アプリ | `CustomerTerminal` | 発券する端末。人数、席の種類、喫煙の種類を選択して、呼出番号票を印刷する |
| アプリ | `StoreTerminal` | 店舗のスタッフが使用する端末。QR コードまたは番号で受付を探し、状態を更新する |
| アプリ | `DisplayTerminal` | 店頭に表示する画面。呼び出し中の番号と、もうすぐ呼び出す番号を 10 秒ごとに更新する |
| テーブル | `Customer` | 受付。呼出番号、人数、席の種類、喫煙の種類、状態、画像 |
| テーブル | `Status`、`SeatType`、`SmokeType` | 状態、席の種類、喫煙の種類の選択肢 |

## 導入

1. [Solutions/WaitingListSolution_1_1_0_0.zip](Solutions/WaitingListSolution_1_1_0_0.zip) をインポートし、すべてのカスタマイズを公開します。接続の設定と、ほかの部品のインポートは必要ありません。
2. 次の表を参考に、`Status`、`SeatType`、`SmokeType` の行を登録します。
3. アプリの利用者に、アプリを共有し、4 つのテーブルを使用できるセキュリティロールを割り当てます。

### Status

アプリは、名前ではなく `order` の値で状態を判断します。名前は自由に変更できます。

| Name の例 | order | アプリでの扱い |
| --- | --- | --- |
| 新規作成 | 1 | 発券した直後の状態。`order` が 3 未満の行のうち、最も小さいもの |
| 発券済 | 2 | 印刷が終わった状態。`order` が 3 未満の行のうち、最も大きいもの |
| 準備中 | 3 | `DisplayTerminal` の「もうすぐお呼びします」に表示する |
| 呼出中 | 4 | `DisplayTerminal` の「現在お呼び出し中です」に表示する |
| 受付済 | 10 | `order` が 10 以上の受付は、`CustomerTerminal` の一覧に表示しない |
| キャンセル済 | 11 | 同上 |
| 不在 | 12 | 同上 |

### SmokeType

| Name の例 | order | アプリでの扱い |
| --- | --- | --- |
| 禁煙 | 1 | `DisplayTerminal` の上の段に表示する |
| 喫煙 | 2 | `DisplayTerminal` の下の段に表示する |

`DisplayTerminal` に表示するのは、`order` が小さい順に 2 種類までです。`image` には、[image/icon/smoke](image/icon/smoke) のアイコンを登録できます。

### SeatType

`Name` に、席の種類 (テーブル席、座敷席など) を登録します。

### 1.0.0.0 から更新する場合

1. 上の手順と同じようにインポートします。登録済みのデータは残ります。
2. `SmokeType` の各行に `order` を入力します。
3. クラウドフロー `Sleep` は使用しなくなりました。環境に残るため、ほかで使用していなければ削除します。
4. QR コードの部品 `PCFQRCode` も使用しなくなりました。ほかのアプリで使用していなければ削除できます。

1.0.0.0 で印刷した呼出番号票の QR コードも、`StoreTerminal` で読み取れます。

## 仕様

- 呼出番号は `2026-12-24-15` の形式です。日付は協定世界時 (UTC) なので、日本時間の 0 時から 9 時までは前日の日付になります。末尾の連番は、日付が変わっても 1 に戻りません。
- 画面には、呼出番号の末尾の連番だけを表示します。QR コードには、呼出番号の全体が入ります。
- `StoreTerminal` では、連番だけを入力しても受付を探せます。
- 発券に失敗した場合は、メッセージを表示し、印刷の画面には移りません。通信のエラーでは、再試行のため、メッセージの表示まで 15 秒ほどかかることがあります。
- 印刷の後で状態を「発券済」に変更できなかった場合は、[もう一度記録する] と [受付の画面に戻る] を表示します。
- `DisplayTerminal` は、データを読み込めない間、最後に読み込んだ番号とメッセージを表示します。
- 状態の番号の境目は、`CustomerTerminal` と `DisplayTerminal` の `App` の `Formulas` にあります。

---

Copyright (c) 2021 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
