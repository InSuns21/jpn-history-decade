# 1944年9月16日〜30日：戦争方針を支える資源と対ソ外交

**Status:** done（実装・査読・公開確認済み）  
**着手:** 2026-12-20（JST）  
**前工程:** [1944年9月1日〜15日の完了PLAN](../plan_done/SEPTEMBER_1944_CABINET_LEGISLATURE_IMPLEMENTATION_PLAN.md)

## 中心問い

戦争を継続するという中央の方針を支えるため、政府・軍の調整機関は物資・輸送と対外関係をどのように扱ったか。国内で定めた方針、資源の実際の供給、相手国の行動を区別する。

| ID | 暫定境界 | 状態変化・中心問い |
| --- | --- | --- |
| JH200 | 9月16日〜30日 | 9月19日付の物的国力運営に関する決定と、28日の対ソ方針を、継戦を支える国内外の異なる条件として読む。 |

JH197で扱った継戦方針と、JH199で扱った省と議会との人的な接点を混同しない。二つの文書は相互の原因・結果とせず、決定・起案・履行を区別する。10月の資源配分と外交の変化を、当時確認できたことの延長で扱う。

## 史料の入口

- [JACAR C12120226000 重要国策決定綴 第六輯](https://www.jacar.archives.go.jp/das/meta-en/C12120226000)：9月19日付の物的国力運営の決定第四号。綴りの目次と個別文書の標題・日付を照合する。
- [JACAR C12120227900 対ソ施策に関する件（案）](https://www.jacar.archives.go.jp/das/meta-en/C12120227900)：9月28日付の案。案そのものから交渉結果や承認を推測しない。[JACAR 公文書に見る戦時と戦後 年表](https://www.jacar.go.jp/exhibition/glossary/tochikiko-henten/table/history.html) の決定記載と区別して参照する。

## 実装・完了条件

JH199の追跡査読、一次資料の文書日付・性格の照合、概念を理解するうえで必要な図版の採否と記録、独立12項目査読、PC・スマホの実表示、exact CI、通常マージ、Pages実公開の確認後、別PRで完了記録を移す。

## 完了記録（2026-12-20 JST）

- JH200 [#533](https://github.com/InSuns21/jpn-history-decade/pull/533) 通常マージ。exact `605e77bf` CI 50565444175・Quality 50565444182、main `8acd9502` CI 50565617303・Pages 50565617283成功。
- JH199とJH200の本文・frontmatterを追跡査読し、`npm run audit:previous -- --next JH200` と `--previous JH200` 合格。独立査読12軸各4。決定第四号の個別史料番号・条約原資料を補い、対ソ施策案、会議の決定、実際の対外交渉を区別した。
- `npm run check`、Chromium 360/1280px、[実公開](https://insuns21.github.io/jpn-history-decade/#/period/1944-09-16) の本文・出典・前稿導線を確認。新図版・地図なし、連続不採用の再検討を記録。
