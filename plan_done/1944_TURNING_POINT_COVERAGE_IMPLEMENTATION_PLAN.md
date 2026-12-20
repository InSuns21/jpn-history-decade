# 1944年の主要転換点：掲載範囲の追補

**Status:** completed（2026-12-21 JST、1944年の指定範囲を対象にした欠落点検・追補完了）
**着手:** 2026-12-20（JST）  
**確認基準:** main `907a7839`

## 対象と役割

1944年の既刊年代を、中国大陸・太平洋・東南アジア／フィリピン・日本にまたがる主要な状態変化と照合する。軍事だけでなく、外交・統治・輸送・住民生活の変化を取り上げる。本文に入りきらない論点は横断記事とし、年代ページの期間は重ねない。既刊の本文深度改稿と競合するファイルは、担当の作業を待つか同じ差分に統合し、二重編集しない。

| 確認単位 | 初回判定と本文根拠 | 掲載先・残作業 |
| --- | --- | --- |
| 中国大陸：大陸打通作戦（現地・日本双方の文脈） | 説明済み：[横断記事本文](../content/themes/ichigo-chinese-institutions-1944.md#declared-aims)。 | [公開ページ](https://insuns21.github.io/jpn-history-decade/#/theme/ichigo-chinese-institutions-1944)。日本側の目的・記録の限界、国民政府の交渉と生産調整、湖南の移転と教育の継続を区別。JH188・200・201・202と相互接続。 |
| 太平洋：マリアナ沖海戦とサイパンのその後 | 説明済み：[JH193のマリアナ沖海戦節](../content/periods/1944-06-15.md#sea-support)。[JH194](../content/periods/1944-06-21.md)に島内統治・住民支援、[JH195](../content/periods/1944-07-10.md)に内閣交代。 | [公開ページ](https://insuns21.github.io/jpn-history-decade/#/period/1944-06-15)。海戦の敗北と島内統治の推移を区別し、島外支援への影響を明記。レイテ横断記事へ接続。 |
| フィリピン：レイテ沖海戦と統治の移行 | 説明済み：[横断記事本文](../content/themes/leyte-commonwealth-1944.md#restoring-government)。 | [公開ページ](https://insuns21.github.io/jpn-history-decade/#/theme/leyte-commonwealth-1944)。海軍の後退、コモンウェルス政府の復帰、民事裁判の継続を区別。JH175・193・201と関連付け済み。 |
| 日本：資源配分と住民生活 | 説明あり：[JH201](../content/periods/1944-10-01.md#fuel-transport)の輸送、[JH203](../content/periods/1944-12-01.md#national-and-local-press)の情報。 | 既刊の説明を複製しない。海上交通との接続に必要な根拠を点検。 |

初回判定を全範囲の網羅と見なさない。残る主要転換点の有無を点検し、採否と掲載先をこの表に追記する。記事名・用語の存在だけで説明済みとせず、本文の節まで確認する。

## 史料の入口

- 中国：[日中歴史共同研究・日本側](https://www.mofa.go.jp/mofaj/files/100512962.pdf#page=293)、[中国側](https://www.mofa.go.jp/mofaj/files/100512968.pdf#page=220)、[湖南省档案局の教育機関記録案内](https://sdaj.hunan.gov.cn/sdaj/ggfw/kfda/qzjsn/201512/t20151228_2792188.html)、[米外交記録](https://history.state.gov/historicaldocuments/frus1944v06/d101)。一地域の記録を全国の実態へ拡張しない。
- 太平洋：[防衛研究所「サイパン島の陥落」](https://www.nids.mod.go.jp/publication/showa100/showa9/)とJH193〜195の既存史料。
- フィリピン：[防衛研究所「レイテ沖海戦」](https://www.nids.mod.go.jp/publication/showa100/showa11/)、[フィリピン国家歴史委員会による行政拠点の登録](https://philhistoricsites.nhcp.gov.ph/registry_database/capitol-building-of-the-philippines-1944-1945/)、[米側の復帰方針](https://history.state.gov/historicaldocuments/frus1944v05/d1236)。方針、行政拠点の設置、各地の統治の変化を区別する。

## 完了条件

- [x] 三件の本文と年代からの導線を公開し、点検で確認した他の主要転換点の掲載先または追補計画を記録。
- [x] 戦闘の細部ではなく、史料が支える歴史的な帰結を説明。主体・時間幅・意図と実績を区別し、独立査読と隣接記事の確認を実施。
- [x] 図版採否と権利確認、PC・スマホ実表示、対象コミットのCI、通常マージ、実公開を確認して別PRで計画を完了に移す。

## 実装記録

- 2026-12-20 JST：レイテの横断記事 [#560](https://github.com/InSuns21/jpn-history-decade/pull/560) を通常マージ。本文SHA 38414a07、独立査読、npm、Chromium 360/1280、3件の相互リンク、PR CI 50631300563 / Quality 50631300565 成功。後続main 8fe71eeeのCI 50631606194 / Pages 50631606309 と実公開を確認。写真は史料としてのみ参照し画像自体は使わず、地図も不採用。この時点では中国大陸の横断記事とマリアナの本文増補が残っていた。

- 2026-12-20 JST：大陸打通作戦 [#565](https://github.com/InSuns21/jpn-history-decade/pull/565) を通常マージ（main a229cac5、本文7271cc35）。独立査読、npm、Chromium 360/1280、4年代との相互リンク、CI 50632350932 / Quality 50632350931。main CI 50632480077 / Pages 50632480054 と実画面の戦時生産・学校・用語リンクを確認。歴史映像・図版・地図は転載・追加せず。
- 2026-12-20 JST：JH193のマリアナ沖海戦増補 [#568](https://github.com/InSuns21/jpn-history-decade/pull/568) を既刊改稿と共に通常マージ（main d23cab89）。Pages 50632480054 に含まれる公開本文の見出し、島内統治と生活の説明、レイテの導線を実画面で確認。指摘のあった三件は公開済み。

## 指定した追補の点検結果

- インパール・コヒマ：春の [JH185](../content/periods/1944-03-08.md#imphal-airlift-march1944) と [JH187](../content/periods/1944-04-04.md#kohima-road-battle-april21-1944) および関係する構造史・横断記事を照合。日本側の断念と撤退、英印側が次の戦局へ進む条件、住民の避難と帰還を一緒に追える説明はなく、[横断記事](../content/themes/imphal-kohima-aftermath-1944.md)を追加。春の経過は再掲しない。
- マリアナのサイパン以外：グアム・テニアンおよび近い表記を年代・横断・構造史本文から照合。サイパンの支庁管轄や1941年の占領と関係する記述はあったが、両島の1944年の住民移動と統治を比べる説明はなく、[横断記事](../content/themes/guam-tinian-civilian-1944.md)を追加。
- 2026-12-21 JST：グアム・テニアン [#575](https://github.com/InSuns21/jpn-history-decade/pull/575) を7bbeca9eに通常マージ。最終head c4164470、独立査読、npm・追跡査読、実Chromium 360/1280、3年代との往復リンク、CI 50655907718 / Quality 50655907751 成功。
- 2026-12-21 JST：インパール・コヒマ [#576](https://github.com/InSuns21/jpn-history-decade/pull/576) を4818a777に通常マージ。最終head d9f2e9bf、独立査読、npm・追跡査読、実Chromium 360/1280、3年代との往復リンク、CI 50655935785 / Quality 50655935800 成功。
- 両記事の図版・地図は不採用。写真は資料館へのリンクのみ。本文と関連年への導線、用語リンクをmain 4818a777のCI 50656135610 / Pages 50656135600の後に実画面で確認。公開： [グアム・テニアン](https://insuns21.github.io/jpn-history-decade/#/theme/guam-tinian-civilian-1944)・[インパール・コヒマ](https://insuns21.github.io/jpn-history-decade/#/theme/imphal-kohima-aftermath-1944)。

## 国内の点検結果

- 学童集団疎開：自由学園の個別事例を扱う [JH198](../content/periods/1944-08-20.md#school-to-workplace)、食費や手当を議論した [JH199](../content/periods/1944-09-01.md#two-positions)、被災後の報道を扱う [JH203](../content/periods/1944-12-01.md#national-and-local-press) は維持。閣議決定から家庭・学校・受入自治体の役割までを説明する独立本文がなかったため、[学童集団疎開と子どもの生活](../content/themes/school-evacuation-1944.md#daily-care-and-costs) を追加した。東京都文書は簿冊年度と個別起案年を区別した。
- 建物と行政文書の疎開：年代・横断・構造史の本文を照合し、住まい・土地の変化と、都庁の記録・担当業務の継続を同時期のものとして区別できる [横断記事](../content/themes/tokyo-urban-records-1944.md#municipal-records) を追加した。内務省・東京都・建物所有者と居住者、執務文書と歴史資料の保存にあたった部局を区別した。
- 2026-12-21 JST：学童疎開 [#581](https://github.com/InSuns21/jpn-history-decade/pull/581) を885edb5dに通常マージ。最終head 9de377bf・本文8d2854ea、独立査読、npm、Chromium 360/1280、4年代との往復リンク、CI 50681949077 / Quality 50681949062 成功。main CI 50682178571 / Pages 50682178564後、契約費・名古屋の教員記録・用語と関連年への導線を公開ページで確認。[公開ページ](https://insuns21.github.io/jpn-history-decade/#/theme/school-evacuation-1944)
- 2026-12-21 JST：建物・文書疎開 [#582](https://github.com/InSuns21/jpn-history-decade/pull/582) をda956e1fに通常マージ。最終head 847bfdfe・本文4c43304f、独立査読、npm、Chromium 360/1280、3年代との往復リンク、CI 50682474267 / Quality 50682474282 成功。main CI 50682634611 / Pages 50682634609後、交通疎開空地、資料請求番号、関連年への導線を公開ページで確認。[公開ページ](https://insuns21.github.io/jpn-history-decade/#/theme/tokyo-urban-records-1944)
- 両ページで図版・地図は不採用。写真や映像は資料として所在を案内し、画像そのものは転載・掲載していない。

## 完了確認の範囲

利用者から指摘された三件、そこから特定した二地域の不足、国内の二件の全7件について、本文の該当節と年代からの導線を確認した。内閣交代・行政機構の再編は [JH195](../content/periods/1944-07-10.md#cabinet-formation)・[JH196](../content/periods/1944-07-23.md)、勤労動員はJH198、外交・資源の配分は [JH200](../content/periods/1944-09-16.md#neutrality-and-relations) と [JH201](../content/periods/1944-10-01.md#fuel-transport) に説明があるため、横断記事では再掲しない。当時の戦域・行政・住民生活の全事項について網羅を主張するものではない。
