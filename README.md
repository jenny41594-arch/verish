# veRish

HTML/CSS/JavaScript로 만든 브랜드 웹사이트입니다. 설치하거나 빌드할 것 없이 바로 실행됩니다.

- 사이트: https://jenny41594-arch.github.io/verish/

## 내 컴퓨터에서 실행하기

### 1. 코드 내려받기

**방법 A. ZIP으로 받기**

1. 이 페이지 위쪽의 초록색 **Code** 버튼 → **Download ZIP**을 누릅니다.
2. 받은 파일의 **압축을 풉니다.** 압축을 풀지 않고 열면 사진이 보이지 않습니다.

**방법 B. git으로 받기** ([Git](https://git-scm.com/) 설치 필요)

```bash
git clone https://github.com/jenny41594-arch/verish.git
```

### 2. VS Code로 폴더 열기

1. [VS Code](https://code.visualstudio.com/)를 실행합니다.
2. **파일 → 폴더 열기**에서 받은 폴더를 선택합니다. (ZIP은 `verish-main`, git은 `verish`)
3. 왼쪽 목록 맨 바깥에 `index.html`이 바로 보여야 합니다. 같은 이름의 폴더가 한 번 더 보이면 그 안쪽 폴더를 다시 열어 주세요.

### 3. Live Server로 실행하기

1. 왼쪽 **확장(Extensions)** 아이콘(`Ctrl+Shift+X`)에서 **Live Server**(제작자 Ritwick Dey)를 찾아 설치합니다.
2. `index.html`을 연 뒤 오른쪽 아래의 **Go Live**를 누릅니다.
3. 브라우저가 자동으로 열립니다: http://127.0.0.1:5500/

5500번을 이미 쓰고 있으면 5501처럼 다른 번호로 열릴 수 있습니다. 끝낼 때는 오른쪽 아래의 **Port: 5500**을 누릅니다.

## 폴더 구조

```
index.html     사이트 전체 (HTML, CSS, JavaScript)
favicon.png    브라우저 탭 아이콘
img/           사이트 사진
models/        모델 사진
```

사진은 모두 상대 경로로 연결되어 있으니 폴더 이름과 위치를 바꾸지 마세요. 글꼴은 인터넷에서 불러오므로 오프라인에서는 글꼴만 다르게 보일 수 있습니다.
