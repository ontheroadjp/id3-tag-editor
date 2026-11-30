# Dockerfile

- Python イメージに fpcalc、依存関係とアプリを配置し、Uvicorn で起動する（根拠: Dockerfile:1-9）。
- アプリ本体は Compose のマウントから読み込み、Python の変更を Uvicorn が再読み込みする（根拠: Dockerfile:1-8、compose.yaml:12-16）。
