語順スロット英作文 v14

v14では、文法項目の固定順ではなく、英文に出てくる順番そのままに slot1, slot2, slot3... を表示します。

CSV形式:
id,category,jp,en,slot1,slot1_label,slot2,slot2_label,...

例:
slot1 = In 1991
slot1_label = 文頭時間句
slot2 = Coleman and colleagues
slot2_label = 主語

機能:
・タップで答え表示
・左右フリックで前後移動
・語順スロットCSV読み込み
・自由入力からAIで語順スロット問題作成
・一覧、検索、カテゴリ、苦手優先、除外、音声

GitHub Pages:
ZIPを展開し、全ファイルをリポジトリ直下にアップロードしてください。
Settings → Pages → Deploy from a branch → main / root → Save で公開できます。


v15変更点:
・練習画面に問題選択用スライダーを追加しました。
・前へ、次へ、フリック、スライダー移動、検索・カテゴリ変更のたびに練習画面の先頭へ戻り、日本語文が見えるようにしました。


v15.1変更点:
・v15安定版をベースに、一覧画面だけを分類別表示へ改良しました。
・主語、述語、手段などの分類ごとに語句を見られます。
・CSVテンプレート、CSV読み込み、AI生成などの既存機能には大きく手を入れていません。


v15.2変更点:
・テンプレートCSVをslot1〜slot30まで含む形式に変更しました。
・アプリ内のテンプレートCSVボタンからslot30版をダウンロードできます。
・ZIP内にもword_order_slot_template_slot30.csvを同梱しました。
