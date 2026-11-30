# tests/test_app.py

- ファイル閲覧、プリセット、タグの保存・復元などの API を一時的な音楽ライブラリで検証する（根拠: tests/test_app.py:23-95）。
- ネットワーク経由の Host と同一 Origin を許可し、異なる Origin や Origin のない更新要求を拒否することを検証する（根拠: tests/test_app.py:92-100）。

## 変更履歴（git log より自動生成）

- 519ca43 feat(#16): allow access from trusted networks
- 9676ffc feat(#14): redesign music tag editing interface (#15)
- 2da58fe feat(#12): integrate artwork into tag comparison (#13)
- a0685a0 feat(#10): save and apply named tag presets (#11)
- fffe586 feat(#8): support safe tag editing and history restoration (#9)
- a0ddcbe feat(#2): add read-only music browsing and playback (#3)
