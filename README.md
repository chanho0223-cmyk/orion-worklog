# 오리온글로벌 업무일지 (웹앱)

오리온글로벌 업무일지를 휴대폰 홈 화면에 빨간 OR 로고로 설치해 쓰기 위한 웹 배포본입니다.

- 주소: **https://chanho0223-cmyk.github.io/orion-worklog/**
- `index.html` — 업무일지 + 입금내역 앱 (데이터는 브라우저 localStorage에 저장)
- `manifest.webmanifest`, `icon-*.png` — 홈 화면 추가용 이름·빨간 OR 로고 아이콘
- `sw.js` — 오프라인 캐시

## 휴대폰에 설치

- **삼성 인터넷**: 주소를 연 뒤 메뉴(≡) → `페이지 추가` → `홈 화면`
- **크롬**: 주소를 연 뒤 우측 상단 ⋮ → `홈 화면에 추가` (또는 `앱 설치`)

## 배포 구조 (수정할 때 꼭 확인)

GitHub Pages 소스 브랜치는 **`gh-pages`** 입니다(빈 저장소에 `gh-pages` 브랜치를 푸시해 자동 활성화됨).
`main` 은 같은 내용의 사본입니다. 앱을 고칠 때는 두 브랜치에 모두 올립니다.

```sh
git add -A && git commit -m "업데이트"
git push origin main
git push origin main:gh-pages      # 이 푸시 후 1분 안에 사이트에 반영됨
```

## 데이터

업무 데이터는 이 주소의 브라우저 저장소에 남습니다. 업무는 `orion_worklog_v1`, 입금내역은 `orion_payments_v1` 에 따로 저장되고, 설정의 `JSON 백업` 은 둘을 함께 담습니다(구버전 백업도 그대로 복원됩니다). 기존에 내려받은 HTML 파일로 쓰던 데이터는
따로 저장되므로, 앱의 `JSON 백업` → 새 주소에서 `백업 불러오기`로 옮깁니다.
