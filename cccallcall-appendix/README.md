# 시시콜콜 AICC 부록 사이트 (Vercel 배포용)

HTML·이미지·PDF만 있는 정적 사이트입니다. 빌드 과정과 환경 변수(Environment Variables)가 필요 없습니다.

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 분야별 통합 부록 6개 카드, 주제별로 재구성한 본문 팝업 |
| `img/` | 기존 발표 자료 보관 및 최종 모델 시험 원표 (appendix-04.jpg) |
| `docs/` | 원문 보고서 PDF, CSV, RAG 작업 로그 HTML |
| `assets/` | 로고(kita.png, cccallcall.png), 폰트, 파비콘, 분야별 SVG 썸네일(thumbnails/) |
| `vercel.json` | CSV 한글 인코딩, 캐시 설정 |

## 배포 방법 A: GitHub 저장소로 배포 (권장)

1. GitHub에 새 저장소를 만듭니다. 이름은 **`cccallcall-appendix`** 로 만듭니다.
2. 이 폴더 안의 파일을 그대로 올립니다. 폴더 자체가 아니라 `index.html`이 저장소 맨 위에 오도록 합니다.
3. Vercel에서 **Add New… → Project → Import** 로 그 저장소를 고릅니다.
4. 설정 화면에서
   - **Project Name**: `cccallcall-appendix` (QR 코드가 이 이름의 주소를 가리킵니다)
   - **Framework Preset**: `Other`
   - **Build Command**: 비워 둠 (Override 끔)
   - **Output Directory**: 비워 둠
   - **Install Command**: 비워 둠
   - **Environment Variables**: 넣을 것 없음
5. **Deploy** 를 누릅니다.

## 배포 방법 B: 명령어 (Vercel CLI)

```
npm i -g vercel
cd cccallcall-appendix
vercel --prod
```

처음 실행하면 질문이 나옵니다. 프로젝트 이름에 `cccallcall-appendix`, 디렉터리는 `./`, 설정 변경은 `N`으로 답합니다.

## 꼭 확인할 것

1. **주소 확인**: 배포 뒤 Project → Settings → Domains 에서 `cccallcall-appendix.vercel.app` 이 붙었는지 확인합니다. 이름이 이미 쓰이고 있으면 다른 주소가 붙고, 그러면 요약 보고서의 QR을 다시 만들어야 합니다.
2. **공개 설정**: Project → Settings → Deployment Protection 에서 **Vercel Authentication** 이 켜져 있으면 심사위원이 로그인 화면을 보게 됩니다. Production 배포는 보통 공개지만, 꺼져 있는지 한 번 확인합니다.
3. **휴대폰 확인**: QR을 휴대폰으로 찍어 사이트가 열리는지, 카드를 눌렀을 때 팝업과 PDF가 열리는지 확인합니다.
4. **파일 이름**: 파일 이름을 바꾸면 `index.html`의 링크도 같이 바꿔야 합니다.
5. **데이터 공개 범위**: `docs/`의 STT 비교 채점 자료에는 협회 상담 녹음을 받아쓴 문장이 들어 있습니다. 공개 주소이므로 QR이 없는 사람도 주소를 알면 볼 수 있습니다.
