# lecture-simulator — 시각 자료 스킬 (lecture-sim)

대학 수업용 시각 자료(해부도·장비 단면 같은 실물 그림, 도식, 그래프, 과정 애니메이션, 시뮬레이션 등 그림으로 봐야 아는 것)를 HTML 한 파일로 만드는 스킬. 조작은 선택. 페디(phedy.ai) 반의 시각 자료 활동에 그대로 올린다. lecturemaker(교안 스킬)와 함께 플러그인 `phedy-lecture` 하나로 묶어 배포한다(zip 은 lecturemaker 의 `scripts/build_plugin.sh` 가 만든다).

## 구조

| 경로 | 내용 |
|---|---|
| `SKILL.md` | 스킬 본문(모델이 읽음) |
| `reference/format.md` | 시각 자료 형식. 페디 「형식 사양」의 사본 |
| `reference/craft.md` | 잘 만드는 법, AI 티 기준 |
| `examples/motor-3d.html` | 부품 조립 3D의 본(영구자석 동기전동기, 공개 모형 없이 코드 부품으로 조립) |
| `examples/heart-3d.html` | 3D 실물 모형의 본(BodyParts3D CC BY 4.0 심장 88조각, 파일 안 WebGL, 1.4MB) |
| `tools/bp3d_heart_build.py`, `tools/heart-3d.template.html` | BodyParts3D OBJ → 16비트 좌표 묶음 → 위 3D 본 만들기(개발용, 플러그인에는 안 들어감) |
| `examples/labeled-anatomy.html` | 실물 그림의 본(Servier Medical Art 심장 그림 CC BY 4.0 위 이름표 10개, 이름 가리기, 출처 한 줄) |
| `examples/labeled-figure.html` | 실물 그림·구조도의 본(바탕 그림 위 이름표·지시선·층, 이름 가리기) |
| `examples/pitch-compare-2d.html` | 멈춘 2D의 본(소리의 높낮이, 같은 시간 칸 세 줄을 나란히, 조작 없음) |
| `examples/refraction-2d.html` | 값을 바꾸는 2D의 본(빛의 굴절, 파면을 식대로 그려 원리가 그림에 보임, 바깥 요청 없음) |
| `reference/starter.html` | 시작 파일(바탕색·글꼴, 폰 글자 크기를 지키는 `draw()`, 이름표 겹침을 푸는 `fitLabels`, 가져온 그림을 까는 `imageBase`) |
| `tools/extract_media.py` | 교수 PDF·PPT 에서 쪽마다 그림 꺼내기(`--pages` 로 쪽 통째 떠내기). lecturemaker 의 같은 도구에 PyMuPDF·쪽 떠내기를 더함 |
| `tools/check_sim.py` | `check_sim.mjs` 의 「꼭」 검사를 파이썬으로(Node 없는 채팅 코드 실행 칸용) |
| `chat/시각자료-지시문.md`, `chat/시작틀.html` | 스킬 기능 없는 채팅(ChatGPT 프로젝트, Gemini Gem, claude.ai)용 지시문과 시작틀. 둘을 함께 첨부. 올린 그림은 요청대로 쓰되 볼 수 없으면 고치지 않음, 막힘이 깨지는 비교를 열자마자, 요청에 막힘이 있으면 묻지 않고 바로 만듦, 내기 전 스크립트 실행 확인, 페디 3D 재료 묶기. |
| `tools/find_image.py` | Wikimedia Commons 에서 CC0·CC BY 그림만 찾아 받고 출처 목록을 적음 |
| `tools/inline_assets.py` | 결과 HTML 안의 상대 경로 그림을 `data:` 로 바꿔 한 파일로 만듦 |
| `scripts/check_sim.mjs` | 형식 검사(페디 깨짐 확인과 같은 항목). `--render` 는 playwright 가 있을 때 1280×800·390×844 에서 격리 틀처럼 돌려 봄 |
| `index.html` | 6종 모음 화면(개발용, zip 에 안 들어감) |

## 검사

```bash
node scripts/check_sim.mjs out/이름.html --render --shots out/shots/
```

모양이 정답인 것(장기·기구·작품)은 AI가 지어 그리지 않고 가져온다(교수가 올린 파일 속 그림 → 인터넷이 되면 공개 그림 → 장면·인물만 이미지 생성 → 교수에게 교재 그림 요청 → 까닭 적은 도식). 스킬 안에 그림을 미리 채워 두지 않는다(주제가 늘면 감당 못 함). 결과 맨 위 「재료:」 줄이 없으면 검사기가 막는다.

## 설치

| 쓰는 곳 | 설치 |
|---|---|
| Claude Code | `/plugin marketplace add room821/lecture-simulator` 다음 `/plugin install lecture-sim@room821-sim` |
| Claude 웹·앱 | 릴리스 `lecture-sim.zip` 을 설정 > 기능 > 스킬에 올림 |
| Codex | `git clone https://github.com/room821/lecture-simulator ~/.agents/skills/lecture-sim` |
| Gemini CLI | `gemini skills install https://github.com/room821/lecture-simulator` |
| ChatGPT·Gemini 웹 | 릴리스 `lecture-sim-chat.md`(지시문)와 `lecture-sim-starter.html`(시작틀)을 프로젝트·Gem 에 함께 첨부 |

교안 스킬은 [room821/lecturemaker](https://github.com/room821/lecturemaker).

## 개발자 설치(Claude Code, Codex)

```bash
./install.sh   # ~/.claude/skills/lecture-sim, ~/.agents/skills/lecture-sim 로 연결
```
