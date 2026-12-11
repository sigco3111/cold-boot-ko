# COLD BOOT — 비공식 한국어판

*Doom 3*에서 영감을 받은 짧은 브라우저 FPS 호러 게임입니다. 원작은 Fable 5.2 + Opus 5.5가 자율적으로 만든 실험작입니다.

이 저장소는 원작 [rossinek/cold-boot](https://github.com/rossinek/cold-boot)의 **비공식 한국어 번역 포크**입니다. 스토리 텍스트, 자막, UI, 게임 내 표기를 한국어로 옮겼고, 음성은 원작의 영어 음성을 그대로 사용하며 한국어 자막이 함께 표시됩니다.

**플레이 (한국어판):** https://sigco3111.github.io/cold-boot-ko/

**원작 플레이:** https://rossinek.github.io/cold-boot/

## 목차

- [스크린샷](#스크린샷)
- [로컬에서 실행](#로컬에서-실행)
- [주요 특징](#주요-특징-한국어판)
- [기술 노트](#기술-노트)
- [자막과 모니터 텍스트](#자막과-모니터-텍스트)
- [원작 및 크레딧](#원작-및-크레딧)

## 스크린샷

![타이틀 화면](docs/1-screenshot-title-ko.png)

![인트로 한국어 자막](docs/2-screenshot-subtitle-intro-ko.png)

![일시 정지 · 설정 · 조작](docs/3-screenshot-pause-settings-ko.png)

## 로컬에서 실행

```sh
npm install
npm run dev
```

## 주요 특징 (한국어판)

- 스토리 텍스트, 대화 자막, UI/메뉴/HUD 전체 한국어화
- 게임 내 월드 표기 한국어화: 층별 표지판, 방 이름(HUD 위치 표시), 문 라벨과 상태 문구,
  작업 일지·달력·게시판·낙서·명판, 화면(콘솔/모니터) 텍스트, 상호작용 프롬프트와 토스트
- 음성은 원작 영어 음성 그대로, 한국어 자막 동시 표시
- 상태 표시 색상 등 화면 텍스트를 다시 읽는 게임 로직도 한국어 문구에 맞게 동기화

## 기술 노트

- 원본 TypeScript/Three.js 코드베이스를 포크해 문자열을 번역하고 Vite로 빌드합니다.
- 배포는 GitHub Pages(정적 산출물)로만 이루어지며, 별도 서버가 없습니다.
- 검증: 타입 검사(`tsc --noEmit`)와 프로덕션 빌드 통과, 배포 번들의 번역 문자열 존재 확인,
  게임과 동일한 canvas/폰트 경로의 한글 출력 확인(타이틀 등 DOM 경로는 실제 배포 화면 캡처).
- 알려진 한계: WebGL 실제 게임 합성 화면 전수 확인과 장시간 플레이·엔딩 도달 검증은
  수행하지 못했습니다. 표시 텍스처의 실제 게임 내 표시는 환경에 따라 달라질 수 있습니다.

### 자막과 모니터 텍스트

[`src/ui/subtitles.ts`](src/ui/subtitles.ts)의 자막은 `story:subtitle` 이벤트의 화자·본문·시간을 받아 DOM에 그립니다. 글자를 하나씩 표시하는 속도는 `글자열 길이 / max(0.6, 대사 초 × 0.55)`를 초당 28~70자로 제한한 값입니다. 예를 들어 길이 60, 대사 3초라면 초당 약 36.4자이고, 자막 유지 타이머는 `max(1.5, 3) + 0.6 = 3.6초`입니다. 같은 화자가 이어 말할 때는 기존 줄을 바꾸며, 지원하는 화면에서는 새 화자의 자막 아래로 넘어가기 전에 이전 줄을 잠시 남깁니다.

반면 시설 모니터는 [`src/materials/screens.ts`](src/materials/screens.ts)에서 별도 캔버스에 문구를 그리고 `CanvasTexture`를 발광 텍스처로 사용합니다. 일부 화면은 `measureText`로 번역문 폭을 확인하며 들어갈 때까지 글꼴을 줄입니다. DOM 자막이 잘 보여도 모든 모니터의 글자가 잘 보인다는 뜻은 아닙니다.

이번 README 보강에서는 `npm run typecheck`를 재실행해 통과했습니다. 위 빌드·배포 화면 증거는 기존 검증이며 이번에는 전체 게임 플레이를 재검증하지 않았습니다.

## 원작 및 크레딧

- 원작: [rossinek/cold-boot](https://github.com/rossinek/cold-boot) (rossinek)
- 이 번역은 원작자와 무관한 비공식 팬 번역입니다.
- 토마스의 머리는 Lee Perry-Smith의 "Infinite, 3D Head Scan" (www.ir-ltd.net)을 바탕으로 하며,
  [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) 라이선스, 수정됨. 상세: `docs/ASSETS.md`
- 할보센의 머리는 MakeHuman 팀의 MakeHuman 에셋(기본 메시, 모프 타깃, 스킨, 눈썹)으로 만들어졌으며,
  www.makehumancommunity.org, CC0 1.0, 수정됨.
