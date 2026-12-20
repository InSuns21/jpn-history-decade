# 1944年12月：東南海地震と戦時下の災害情報

**Status:** done（実装・査読・公開確認済み）  
**着手:** 2026-12-20（JST）  
**前工程:** [1944年11月の完了PLAN](../plan_done/NOVEMBER_1944_FUEL_IMPLEMENTATION_PLAN.md)

## 中心問い

戦時下の東南海地震で被害はどのように把握され、地元の報道や行政記録にどこまで残ったか。災害そのもの、当時の知らせ方、後年の調査による復元を区別する。

| ID | 暫定境界 | 状態変化・中心問い |
| --- | --- | --- |
| JH203 | 12月1日〜31日 | 12月7日の東南海地震により工場・学校・沿岸の生活にも被害が生じた。地域の報道と全国への情報伝達を区別し、完全な無報道とはしない。 |

1月の三河地震は後続として区別する。戦時下での情報の扱いを中心にし、記事範囲を年末までとする。

## 史料の入口

- [中央防災会議専門調査会報告書「1944 東南海地震・1945 三河地震」](https://www.bousai.go.jp/kyoiku/kyokun/kyoukunnokeishou/rep/1944_tounankai_jishin/index.html)：被害の地域・記録を確認し、両地震の情報を混同しない。
- [同報告書 第6章「戦時下での地震」](https://www.bousai.go.jp/kyoiku/kyokun/kyoukunnokeishou/rep/1944_tounankai_jishin/pdf/10_chap6.pdf)：報道された内容・地元紙の扱いと制度上の規制を区別する。

## 実装・完了条件

前稿の追跡査読、資料の地域と時点、図版採否と記録、独立12軸、PC・スマホ実表示、exact CI、通常マージ、実公開を確認。地図を加えるなら既存の人による確認を経る。最後に別PRで計画を移す。

## 完了記録（2026-12-20 JST）

- JH203 [#542](https://github.com/InSuns21/jpn-history-decade/pull/542)、exact `f837edd0` CI 50587401290・Quality 50587401272。通常マージ `b8b350e5` CI 50587535530・Pages 50587535529成功。
- 前稿JH202とJH203を再読し `audit:previous` 通過。独立査読12項目各4、比較対象を全国紙二紙と中部日本新聞に限定。地震・報道・後年の復元を区別。
- `npm run check`、Chromium 360/1280、[公開](https://insuns21.github.io/jpn-history-decade/#/period/1944-12-01) の修正箇所と前稿導線を確認。図版・地図なし、連続図版不採用の再検討を記録。
