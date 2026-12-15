# 男女均等モードのリセット後に同意・性別選択を再表示

男女均等モードで選択した性別が `localStorage`（`group_picker_gender_v1_<参加コード>`）に残ったままになり、この端末をリセット・全員分をリセット・日付変更時の自動リセット・設定変更リセットの後でも、同意と性別選択がスキップされて前回の性別のまま抽選される不具合を修正した。

- `chooseGenderAndDraw()` から `draw(chosenGender)` へ性別を直接渡し、`localStorage` へ性別を保存しないようにした。
- `clearLocalDrawState()` と `saveLocalResult()` で旧バージョンの保存キー `group_picker_gender_v1_<参加コード>` を削除し、リセット時に確認パネルも閉じるようにした。

`index.html` の JavaScript 構文確認と、Node 上の DOM モックによる自動検証（旧キー残留時の同意表示、同意→性別選択→抽選、この端末リセット、全員分リセット、日付変更自動リセット、参加コード切替・QR 表示・配置図表示）の成功を確認。本番環境での実機操作確認は未実施。
