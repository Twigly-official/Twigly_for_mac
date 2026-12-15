# Twigly for Mac — 정책 페이지

Mac App Store용 Twigly 앱에서 여는 **이용약관·개인정보처리방침** 정적 페이지입니다.

- 이용약관: `/#terms`
- 개인정보처리방침: `/#privacy`
- 검색엔진 노출 안 함(`<meta name="robots" content="noindex">`)
- 결제·가격·환불 안내와 홈페이지·가격·다운로드 링크는 넣지 않습니다.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 정책 본문(약관 `#terms`, 개인정보처리방침 `#privacy`) |
| `styles.css`, `footer.css` | 스타일 |
| `assets/` | 글꼴(Pretendard)과 로고·아이콘 이미지 |

외부 리소스를 불러오지 않습니다. 모든 파일이 이 저장소 안에 있습니다.

## Vercel 배포

빌드 단계가 없는 정적 사이트입니다.

- Framework Preset: **Other**
- Build Command: 비워 둠(빌드 없음)
- Output Directory: 비워 둠(저장소 루트)
- Install Command: 비워 둠

## 개정 메모

- 내용은 Twigly 정책 페이지(시행일 2026년 12월 21일)에서 결제 관련 조항과 문단만 뺀 것입니다.
- **앱에서 유료 결제(인앱 구매 등)를 시작하면 이 페이지를 개정해야 합니다.** 결제 기록 보존, 불만·분쟁 문의 보관기간, 청약철회·환불, 처리 위탁 등 관련 조항을 반영하세요.
