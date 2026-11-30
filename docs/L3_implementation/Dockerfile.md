# Dockerfile

- Python イメージに fpcalc、依存関係とアプリを配置し、Uvicorn で起動する（根拠: Dockerfile:1-9）。
- アプリ本体は Compose のマウントから読み込み、Python の変更を Uvicorn が再読み込みする（根拠: Dockerfile:1-8、compose.yaml:12-16）。

## 変更履歴（git log より自動生成）

- b005433 feat(#14): redesign music tag editing interface
- ebe4570 feat(#4): add metadata lookup and comparison (#5)
- a0ddcbe feat(#2): add read-only music browsing and playback (#3)
