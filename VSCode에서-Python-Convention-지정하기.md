# VSCode에서 Python Convention 지정하기

1. vscode에 [python extention](https://marketplace.visualstudio.com/items?itemName=ms-python.python) 설치하기

2. 가상환경에 `autopep8` 패키지 설치

   - `conda install autopep8` (anaconda)

   - `pip install autopep8` (pip)

3. 가상환경에 `pylint` 패키지 설치

   - `conda install pylint` (anaconda)

   - `pip install pylint` (pip)

4. vscode에서 `cmd ,` (mac) `ctrl ,` (window) 를 누르고 Settings 탭에 진입.

5. Settings 검색창에 `FormatOnSave` 검색 후 체크박스에 체크.

---

위의 방법으로 되지 않는다면, vscode의 `settings.json` 파일 확인 후 아래 인자들이 작성되어있는지 확인, 되어있지 않다면 복붙하고 저장

- `python.formatting.autopep8Path` 는 직접 확인하여 작성해야함.
  - Mac(m1)의 경우 Conda 설치시 `/opt/homebrew/Caskroom/miniforge/base/bin/autopep8` 경로에 있음.

```
"editor.formatOnSave": true,
"python.formatting.provider": "autopep8",
"python.formatting.autopep8Path": "Autopep8 실행파일 위치",
```

