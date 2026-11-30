# compose.yaml

- アプリをホストのネットワークに公開し、音楽ディレクトリを既定で読み取り専用にする。書き込みの有効化は環境変数で制御する（根拠: compose.yaml:1-17）。
- アプリデータは名前付きボリュームに保持する（根拠: compose.yaml:19-23）。
- アプリのソースを読み取り専用でマウントする。音楽ディレクトリの書き込みは別の設定で制御する（根拠: compose.yaml:6-23）。

## 変更履歴（git log より自動生成）

- 519ca43 feat(#16): allow access from trusted networks
- 9676ffc feat(#14): redesign music tag editing interface (#15)
- fffe586 feat(#8): support safe tag editing and history restoration (#9)
- ebe4570 feat(#4): add metadata lookup and comparison (#5)
- a0ddcbe feat(#2): add read-only music browsing and playback (#3)
