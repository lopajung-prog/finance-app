# 📱 개인 재정 관리 PWA

안드로이드 홈 화면에 설치하는 개인 재정 관리 앱입니다.

---

## 🚀 배포 방법 (GitHub Pages — 무료, 5분)

### 1단계: GitHub 계정 만들기
https://github.com 에서 무료 계정 생성

### 2단계: 새 저장소(Repository) 만들기
1. GitHub 로그인 후 우측 상단 `+` → `New repository`
2. Repository name: `finance-app` (영어로)
3. **Public** 선택
4. `Create repository` 클릭

### 3단계: 파일 업로드
1. `Add file` → `Upload files` 클릭
2. 이 폴더의 모든 파일을 드래그 앤 드롭:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` 폴더 전체
3. `Commit changes` 클릭

### 4단계: GitHub Pages 활성화
1. 저장소 상단 `Settings` 탭 클릭
2. 왼쪽 메뉴 `Pages` 클릭
3. Source: `Deploy from a branch`
4. Branch: `main` → `/ (root)` → `Save`

### 5단계: 앱 URL 확인
약 1~2분 후 상단에 URL이 표시됩니다:
```
https://[내 GitHub 아이디].github.io/finance-app/
```

---

## 📲 안드로이드에 앱으로 설치하기

1. 안드로이드 폰에서 **크롬(Chrome)** 으로 위 URL 접속
2. 주소창 오른쪽 `⋮` 메뉴 → **"홈 화면에 추가"**
3. 또는 앱에서 자동으로 뜨는 **"설치"** 배너 클릭
4. 설치 완료! 앱 아이콘이 홈 화면에 생성됩니다 🎉

---

## ✨ 기능

- **홈 대시보드**: 이번 달 수입/지출/순수입 요약, 예산 현황, 최근 거래
- **가계부**: 거래 추가/삭제, 카테고리·유형별 필터
- **예산 관리**: 카테고리별 예산 소진율, 도넛 차트
- **분석**: 월별 추이 그래프, 카테고리 비중 차트, TOP 지출 순위
- **오프라인 지원**: 인터넷 없어도 작동
- **데이터 저장**: 거래 내역이 폰에 영구 저장 (앱 껐다 켜도 유지)
- **다크모드**: 시스템 설정 자동 연동

---

## 🔧 대안 배포 방법

### Netlify (드래그 앤 드롭)
1. https://netlify.com 에서 무료 계정 생성
2. `Sites` → `Add new site` → `Deploy manually`
3. 이 폴더 전체를 드래그 앤 드롭
4. 즉시 URL 발급!

### 카카오 i 클라우드 / 네이버 클라우드
유료지만 국내 서비스라 속도가 빠릅니다.
