# AntiVirus_Burp

Simple antivirus & safe downloader in Python.
파이썬 간이 백신 + 안전 다운로더.

- YARA 룰, PE 분석, 파일명·이중 확장자 휴리스틱
- 서명·화이트리스트 기반 오탐 감소, 위험 파일 격리
- 다운로드 전 URL 검사, 다운로드 후 자동 스캔
- 검사 기록 SQLite 저장

## Run

```bash
pip install yara-python pefile python-magic psutil requests rarfile py7zr
python crack.py              # 테스트용 더미 파일 생성 (악성 코드 아님)
python CloudAntivirusAI.py
```
