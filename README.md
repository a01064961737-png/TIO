# 티오(TIO) × 정우진 커리어 PRO v12 (12탭 올인원 PWA)

## GitHub + Vercel 30초 배포 방법
1. GitHub에서 새 저장소(예: `tio-career-pro`)를 만듭니다.
2. 이 ZIP 안의 모든 파일(`index.html`, `manifest.json`, `sw.js`, `vercel.json`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `icon.svg`)을 저장소 최상위(루트)에 업로드합니다.
3. [Vercel](https://vercel.com) 로그인 → **Add New Project** → 방금 만든 GitHub 저장소 Import → **Deploy** 클릭! (별도 빌드 설정 불필요)

## 아이폰 / PC 단독 앱(PWA) 설치 방법
- **아이폰 Safari**: 배포된 Vercel 주소 접속 → 하단 공유 버튼(□↑) → **[홈 화면에 추가]** → 전용 `TIO CAREER PRO` 아이콘으로 실행
- **PC (Edge / Chrome)**: 주소창 오른쪽 **[앱 설치]** 클릭 → 바탕화면 단독 앱으로 실행

## 데이터 자동 저장 & PC ↔ 아이폰 3초 동기화
- 작성한 자소서, 자격번호, 학점, 인적성 점수, 오답노트는 기기 `localStorage`에 즉시 자동 저장됩니다.
- PC ↔ 아이폰 이동 시 **Tab 10 → [🔄 3초 동기화 코드 복사]** 후 카톡 '나에게 보내기'로 옮겨 붙여넣으면 100% 그대로 동기화됩니다.
