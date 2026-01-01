# 🎮 게임 허브 사용 가이드

## 📋 목차
1. [파일 설명](#파일-설명)
2. [GitHub에 업로드하는 방법](#github에-업로드하는-방법)
3. [웹에서 게임 실행하기](#웹에서-게임-실행하기)
4. [게임 추가하는 방법](#게임-추가하는-방법)
5. [테마 수정하기](#테마-수정하기)
6. [코드 수정하기](#코드-수정하기)

---

## 📁 파일 설명

### 1. `index.html` - 메인 게임 허브
- 게임들을 선택할 수 있는 메인 화면입니다
- 테마 변경 기능이 있습니다 (기본, 다크, 귀여운, 사이버펑크)
- 게임 카드를 클릭하면 해당 게임으로 이동합니다

### 2. `rock-paper-scissors.html` - 가위바위보 게임
- 컴퓨터와 대결하는 가위바위보 게임입니다
- 점수가 자동으로 기록됩니다
- 키보드 단축키도 사용 가능합니다 (1=바위, 2=보, 3=가위)

### 3. `maze-game.html` - 미로찾기 게임
- 화살표 키로 미로를 탈출하는 게임입니다
- 별 3개를 모두 모으면 출구가 열립니다
- 레벨이 올라갈수록 더 어려워집니다

---

## 🔼 GitHub에 업로드하는 방법

### 방법 1: 웹 브라우저에서 업로드 (쉬움!)

1. **GitHub 리포지토리 접속**
   - https://github.com/jaemin164/game-hub 로 이동

2. **파일 업로드**
   - "Add file" 버튼 클릭
   - "Upload files" 선택
   - 3개의 HTML 파일을 드래그하거나 "choose your files" 클릭해서 선택
   - index.html
   - rock-paper-scissors.html
   - maze-game.html

3. **커밋 메시지 작성**
   - 예: "게임 파일 추가" 또는 "Add game files"
   - "Commit changes" 버튼 클릭

4. **완료!**
   - 파일이 업로드되었습니다

### 방법 2: Git 명령어 사용 (조금 어려움)

만약 컴퓨터에 Git이 설치되어 있다면:

```bash
# 1. 리포지토리 클론
git clone https://github.com/jaemin164/game-hub.git
cd game-hub

# 2. 파일 추가
# (3개의 HTML 파일을 이 폴더에 복사)

# 3. Git에 추가
git add index.html rock-paper-scissors.html maze-game.html

# 4. 커밋
git commit -m "게임 파일 추가"

# 5. GitHub에 업로드
git push origin main
```

---

## 🌐 웹에서 게임 실행하기

### GitHub Pages 활성화 방법

1. **리포지토리 설정**
   - GitHub 리포지토리에서 "Settings" 탭 클릭

2. **Pages 설정**
   - 왼쪽 메뉴에서 "Pages" 클릭
   - Source를 "main" 브랜치로 선택
   - "Save" 클릭

3. **웹사이트 주소 확인**
   - 몇 분 후 페이지를 새로고침하면
   - https://jaemin164.github.io/game-hub/ 주소가 생성됩니다
   - 이 주소로 접속하면 게임을 플레이할 수 있습니다!

---

## ➕ 게임 추가하는 방법

### 새 게임 추가 3단계

#### 1단계: 새 게임 HTML 파일 만들기

`new-game.html` 같은 이름으로 새 파일을 만듭니다.
기존 게임 파일을 복사해서 수정하면 쉽습니다!

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>새 게임</title>
    <!-- 여기에 스타일과 게임 코드 작성 -->
</head>
<body>
    <button onclick="location.href='index.html'">← 돌아가기</button>
    <!-- 여기에 게임 내용 작성 -->
</body>
</html>
```

#### 2단계: index.html에 게임 카드 추가

`index.html` 파일을 열어서 `<div class="games-grid">` 안에 새 카드를 추가합니다:

```html
<div class="game-card" onclick="location.href='new-game.html'">
    <div class="game-icon">🎯</div>
    <h2 class="game-title">새 게임 이름</h2>
    <p class="game-description">게임 설명을 여기에 작성하세요!</p>
    <button class="play-btn">게임 시작 🎯</button>
</div>
```

#### 3단계: GitHub에 업로드

새로 만든 `new-game.html`과 수정한 `index.html`을 GitHub에 업로드합니다.

---

## 🎨 테마 수정하기

### 새로운 테마 추가 방법

`index.html`의 `<style>` 섹션에 새 테마를 추가할 수 있습니다:

```css
/* 예: 바다 테마 */
body.ocean-theme {
    background: linear-gradient(135deg, #00d2ff 0%, #3a7bd5 100%);
}

body.ocean-theme .game-card {
    background: rgba(255, 255, 255, 0.9);
    border: 3px solid #00d2ff;
}

body.ocean-theme .game-title {
    color: #3a7bd5;
}
```

그리고 JavaScript 부분의 `themes` 배열에 추가:

```javascript
const themes = ['default', 'dark-theme', 'cute-theme', 'cyber-theme', 'ocean-theme'];
const themeNames = ['기본', '다크', '귀여운', '사이버펑크', '바다'];
```

---

## ✏️ 코드 수정하기

### VSCode로 수정하는 방법

1. **VSCode 설치**
   - https://code.visualstudio.com/ 에서 다운로드

2. **폴더 열기**
   - VSCode에서 "파일" → "폴더 열기"
   - 게임 파일들이 있는 폴더 선택

3. **파일 수정**
   - 왼쪽에서 수정할 파일 클릭
   - 코드 수정
   - Ctrl+S (또는 Cmd+S)로 저장

4. **미리보기**
   - HTML 파일을 더블클릭하면 브라우저에서 열립니다
   - 또는 VSCode의 "Live Server" 확장 프로그램 설치해서 사용

---

## 🛠️ 주요 수정 포인트

### 게임 아이콘 변경
```html
<div class="game-icon">🎮</div>  <!-- 원하는 이모지로 변경 -->
```

### 색상 변경
CSS에서 색상 코드를 찾아 변경:
- `#667eea` → 다른 색상 코드
- 색상 코드는 https://colorpicker.me/ 에서 찾을 수 있습니다

### 게임 난이도 조정
각 게임 HTML 파일의 JavaScript 부분에서 숫자를 조정:
- 미로 크기: `const COLS = 15;` (숫자를 크게 하면 어려워짐)
- 별 개수: `let totalStars = 3;` (숫자를 늘리면 어려워짐)

---

## 📱 모바일에서도 작동하나요?

네! 모든 게임은 모바일에서도 작동합니다:
- **가위바위보**: 터치로 선택
- **미로찾기**: 화면 스와이프나 가상 버튼 추가 필요 (고급 기능)

---

## 🆘 문제 해결

### Q: 게임이 작동하지 않아요
A: 
- F12를 눌러 콘솔 확인 (빨간 에러 메시지 찾기)
- 파일 이름이 정확한지 확인
- HTML, CSS, JavaScript 문법 오류 확인

### Q: GitHub Pages에서 게임이 안 보여요
A:
- 파일이 제대로 업로드되었는지 확인
- index.html이 최상위 폴더에 있는지 확인
- 몇 분 기다린 후 다시 시도

### Q: 코드를 수정했는데 변화가 없어요
A:
- 브라우저 새로고침 (Ctrl+F5 또는 Cmd+Shift+R)
- GitHub에 변경사항을 업로드했는지 확인

---

## 🎓 더 배우고 싶다면

### HTML/CSS/JavaScript 학습 자료
- **무료 한국어 강의**: 
  - 생활코딩 (https://opentutorials.org/)
  - 코딩애플 유튜브
  
- **영어 자료**:
  - freeCodeCamp (https://www.freecodecamp.org/)
  - W3Schools (https://www.w3schools.com/)

### Git/GitHub 학습
- GitHub 공식 가이드 (한국어): https://docs.github.com/ko
- Git 입문 가이드: https://backlog.com/git-tutorial/kr/

---

## 💡 게임 아이디어

앞으로 추가할 수 있는 게임들:
- 🎯 숫자 맞추기 게임
- 🃏 카드 매칭 게임  
- 🐍 스네이크 게임
- 💣 지뢰찾기
- 🧩 퍼즐 게임
- 🏓 퐁(Pong) 게임
- 🎰 슬롯머신
- 🎲 주사위 게임

---

## 📞 도움이 필요하면

- GitHub Issues에 질문 남기기
- 코드를 수정하다 막히면 ChatGPT나 Claude에게 질문하기
- 온라인 코딩 커뮤니티 활용하기

---

**즐거운 게임 개발 되세요! 🎮✨**

마지막 수정: 2025년 1월 1일
