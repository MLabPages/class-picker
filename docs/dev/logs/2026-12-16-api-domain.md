# クラス抽選APIの独自ドメイン

既存の本番 Worker class-picker-api に class-picker-api.mlabcraft.com を追加し、画面の API_BASE を変更。workers_dev は有効のまま、旧URLへのリダイレクトや抽選リクエストの再送は行わない。画面・QRのURL、許可元、Firebaseの設定とデータは変更していない。

新旧両方で公開元から /api/draw への OPTIONS が 204、許可元と POST の応答を確認。実授業への書き込みは行わず、テスト用の授業で参加コード、QR表示、抽選、管理画面を確認。自動テスト26件成功、2件スキップ。Workerのドライランも成功。
