# 시각 자료 스킬 (lecture-sim)

AI에게 「(주제) 시각 자료 만들어 줘」라고 하면 대학 수업용 시각 자료를 **HTML 한 파일**로 만들어 주는 스킬이에요. 이름표 단 실물 그림, 나란히 놓은 비교, 넘겨 보는 몇 컷, 움직이는 과정, 값을 바꾸는 시뮬, 돌려 보는 3D까지 돼요. [페디(phedy.ai)](https://phedy.ai) 반에 그대로 올려 수업 화면에 띄우거나 학생이 폰으로 열어 볼 수 있어요. Claude, Codex, Gemini, ChatGPT 어디서나 쓸 수 있어요.

| 돌려 보는 3D | 이름표 단 실물 그림 | 값을 바꾸는 시뮬 |
|---|---|---|
| ![심장 3D 모형](docs/heart-3d.jpg) | ![이름표 단 심장 그림](docs/labeled-anatomy.jpg) | ![빛의 굴절 시뮬](docs/refraction-2d.jpg) |

## 무엇을 해 주나

- **막힘 하나를 깨는 화면:** 학생이 그 주제에서 흔히 틀리게 아는 것 하나를 골라, 먼저 맞혀 볼 질문 → 조작 하나 → 바로 보이는 답 순서로 짜요. 조작과 그래프를 늘어놓지 않아요.
- **모양은 지어 그리지 않고 가져와요:** 장기·기구·작품처럼 모양이 정답인 것은 교수가 올린 파일 속 그림, 공개 라이선스(CC0·CC BY) 그림, 페디 3D 재료 순으로 찾아 쓰고 출처를 화면에 적어요.
- **3D 해부 모형 연결:** 심장·뼈대·소화·호흡·뇌·비뇨·눈은 다듬어 둔 공개 3D 모형을 페디 연결(MCP)로 찾아, 도식과 같은 시간 막대로 함께 움직여요.
- **폰에서도 보이게:** 1280×800과 390×844 두 화면에서 글자 크기와 이름표 겹침을 검사해요.
- **형식 검사:** 페디에 올렸을 때 깨지는 것(바깥 요청, 큰 파일, 빠진 출처)을 만든 뒤 스스로 검사해요.

## 설치

교안 스킬과 함께 쓰는 게 좋아요. 교안 스킬 쪽 [설치 안내](https://github.com/room821/lecturemaker#설치)의 `phedy-lecture.zip`이나 Claude Code 마켓으로 두 스킬을 한 번에 넣을 수 있어요. 시각 자료 스킬만 넣으려면:

### 대화창에서 쓰는 사람(교수)

| 쓰는 곳 | 설치 |
|---|---|
| Claude(claude.ai·데스크톱 앱) | [릴리스](https://github.com/room821/lecture-simulator/releases/latest)에서 `lecture-sim.zip`을 받아 사용자 지정(Customize) → 스킬 → 올리기. 설정 → 기능에서 「코드 실행 및 파일 만들기」를 켜 두세요. 페디 연결은 아래 「페디 연결」대로 더해요 |
| Gemini(웹·Mac 앱) | [릴리스](https://github.com/room821/lecture-simulator/releases/latest)의 **`lecture-sim-gemini.zip`**(Gemini용으로 줄인 판)을 맞춤설정 → 스킬 → 만들기 → 업로드. 쓸 때는 입력창에 `@lecture-sim`을 붙이고 「HTML 한 파일로」까지 적어 요청해요. 안 적으면 그림 한 장을 그려 줄 때가 있어요(폰 앱에서는 아직 못 올려요) |
| ChatGPT(스킬 메뉴가 있는 계정) | [릴리스](https://github.com/room821/lecture-simulator/releases/latest)의 `lecture-sim.zip`을 스킬 → 추가 → 컴퓨터에서 업로드. 쓸 때는 위쪽을 **Work**로 바꾸고 입력창 `+`에서 lecture sim을 골라 요청해요. Chat에서는 스킬이 불리지 않아요 |
| ChatGPT(스킬 메뉴가 없는 계정) | 스킬을 올릴 수 없어서 [릴리스](https://github.com/room821/lecture-simulator/releases/latest)의 `lecture-sim-chat.md`(지시문)와 `lecture-sim-starter.html`(시작틀)을 프로젝트에 함께 올려 써요 |

### 코딩 도구에서 쓰는 사람

| 쓰는 곳 | 설치 |
|---|---|
| Claude Code | `/plugin marketplace add room821/lecture-simulator` 다음 `/plugin install lecture-sim@room821-sim`. 페디 연결(MCP)이 함께 켜져요 |
| Codex | `codex plugin marketplace add room821/lecturemaker` 다음 `codex plugin add lecture-sim@room821` (교안 스킬 마켓에 함께 있어요) |
| Gemini CLI | `gemini skills install https://github.com/room821/lecture-simulator` |
| Cursor 등 그 밖의 도구 | `npx skills add room821/lecture-simulator -g` — 설치된 AI 도구(Cursor, Codex, Claude Code 등)를 찾아 한 번에 깔아 줘요(Node 필요) |

## 페디 연결(MCP)

3D 해부 모형 같은 페디 재료를 찾는 연결이에요. 로그인 없이 쓰는 읽기 전용 도구 둘(`search_materials`, `get_material`)이 있어요. 없어도 스킬은 돌아가지만, 있으면 3D 모형을 더 정확히 골라 써요.

주소: `https://phedy.ai/api/mcp` (Streamable HTTP)

| 쓰는 곳 | 더하는 법 |
|---|---|
| Claude Code | 플러그인으로 설치하면 자동으로 켜져요. 따로 더하려면 `claude mcp add --transport http phedy https://phedy.ai/api/mcp` |
| Claude(claude.ai·데스크톱 앱) | `phedy-lecture.zip` 플러그인으로 넣었으면 이미 들어 있어요. 아니면 설정 → 커넥터 → 커스텀 커넥터 추가에 위 주소를 넣어요 |
| ChatGPT·Gemini 웹 | 연결 없이 써요. 인터넷이 되면 스킬이 공개 목록을 직접 읽어요 |
| Codex | `codex mcp add phedy --url https://phedy.ai/api/mcp` |
| Gemini CLI | `gemini mcp add --scope user --transport http phedy https://phedy.ai/api/mcp` |

연결을 못 쓰는 곳에서도 인터넷이 되면 스킬이 공개 목록([room821/phedy-materials](https://github.com/room821/phedy-materials))을 직접 읽어요.

## 쓰는 법

새 대화에서 이렇게 요청해요.

```
(과목) n주차 「(주제)」 시각 자료 만들어 줘.
(무엇을 바꾸면) (무엇이) 어떻게 바뀌는지 보이게.
```

```
(교재 그림을 붙이고)
이 그림으로 (주제) 구조 시각 자료 만들어 줘. 주요 부위에 이름 달고, 이름 가리고 맞혀 보기도.
```

```
(주제)를 3D로 돌려 보면서 (과정)이 어떻게 일어나는지 보는 시각 자료 만들어 줘.
```

결과로 `.html` 한 파일이 나와요. 페디 반 → n주차 → 시각 자료 → 파일 올리기로 올리면 돼요. 브라우저에서 바로 열어 볼 수도 있어요.

## 필요한 것

- **코드 실행이 되는 환경**에서 가장 잘 돼요. Python 3이면 되고, 교수 PDF·PPT에서 그림을 꺼낼 때 PyMuPDF를 써요.
- 공개 그림 찾기와 3D 재료는 인터넷이 되는 환경에서만 써요. 안 되면 올린 파일 속 그림이나 코드로 그린 도식으로 만들어요.
- 검사에서 실제 화면까지 돌려 보려면 Node와 playwright가 필요해요. 없어도 형식 검사는 돼요.

## 교안 스킬과 함께

교안(슬라이드)은 [교안 스킬(room821/lecturemaker)](https://github.com/room821/lecturemaker)이 만들어요. 두 스킬을 함께 설치하면 「n주차 교안이랑 시각 자료 같이 만들어 줘」처럼 요청할 수 있어요.

---

## 개발자용

### 구조

| 경로 | 내용 |
|---|---|
| `SKILL.md` | 스킬 본문(모델이 읽음) |
| `reference/format.md` | 시각 자료 형식(페디 형식 사양 사본) |
| `reference/craft.md` | 잘 만드는 법, AI 티 기준 |
| `reference/materials.md` | 페디 3D 재료를 찾고 도식과 묶는 법 |
| `reference/starter.html` | 시작 파일(바탕색·글꼴, 폰 글자 크기를 지키는 `draw()`, 이름표 겹침을 푸는 `fitLabels`, 가져온 그림을 까는 `imageBase`) |
| `examples/heart-3d.html` | 3D 실물 모형의 본(공개 3D 모형을 다듬어 파일 안 WebGL로) |
| `examples/motor-3d.html` | 부품 조립 3D의 본(공개 모형 없이 코드 부품으로 조립) |
| `examples/labeled-anatomy.html` | 실물 그림의 본(공개 그림 위 이름표, 이름 가리기, 출처 한 줄) |
| `examples/labeled-figure.html` | 구조도의 본(바탕 그림 위 이름표·지시선·층) |
| `examples/pitch-compare-2d.html` | 멈춘 2D 비교의 본(같은 칸 여러 줄을 나란히, 조작 없음) |
| `examples/refraction-2d.html` | 값을 바꾸는 2D의 본(식대로 그려 원리가 그림에 보임) |
| `scripts/check_sim.mjs` | 형식 검사(페디 깨짐 확인과 같은 항목). `--render`는 playwright가 있을 때 두 화면에서 돌려 봄 |
| `tools/check_sim.py` | 위 검사의 「꼭 고칠 것」을 파이썬으로(Node 없는 코드 실행 칸용) |
| `tools/extract_media.py` | 교수 PDF·PPT에서 쪽마다 그림 꺼내기 |
| `tools/find_image.py` | Wikimedia Commons에서 CC0·CC BY 그림만 찾아 받고 출처 목록을 적음 |
| `tools/inline_assets.py` | 결과 HTML 안의 상대 경로 그림을 `data:`로 바꿔 한 파일로 만듦 |
| `tools/bp3d_heart_build.py`, `tools/heart-3d.template.html` | 3D 본 만들기(개발용, zip에 안 들어감) |
| `chat/` | 스킬 기능 없는 채팅(ChatGPT·Gemini 웹)용 지시문과 시작틀 |
| `.claude-plugin/`, `.mcp.json` | Claude Code 플러그인·마켓 정보, 페디 연결 |
| `index.html` | 예시 모음 화면(개발용, zip에 안 들어감) |

### 검사

```bash
node scripts/check_sim.mjs out/이름.html --render --shots out/shots/
```

### 릴리스 zip 만들기

zip은 교안 스킬 저장소의 `scripts/build_plugin.sh`가 두 스킬을 함께 묶어 만들어요(두 저장소를 같은 폴더에 받아 두고 실행).

### 로컬에서 고치며 쓰기

```bash
./install.sh   # ~/.claude/skills/lecture-sim, ~/.agents/skills/lecture-sim 로 연결
```

## 라이선스

- 코드·문서·예시: [MIT](LICENSE). 수업, 연구, 학교·회사 업무 어디에나 자유롭게 쓰고 고쳐서 다시 내도 돼요. 저작권 표시와 라이선스 문구만 남겨 주세요.
- 아래 예시 속 그림은 MIT가 아니라 원래 라이선스를 따라요. 다시 쓸 때는 출처를 함께 적어 주세요.
  - `examples/heart-3d.html`, `docs/heart-3d.jpg`의 심장 3D 모형: BodyParts3D, © The Database Center for Life Science, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (다듬음: 룸821)
  - `examples/labeled-anatomy.html`, `docs/labeled-anatomy.jpg`의 심장 그림: [Servier Medical Art](https://smart.servier.com), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (이름표를 더해 고침)
- 페디 3D 재료([room821/phedy-materials](https://github.com/room821/phedy-materials))는 이 저장소에 들어 있지 않고 주소로 불러 써요. 재료의 라이선스(코드 비상업, 모형 CC BY 4.0)는 그 저장소를 따라요.
- 글꼴(Pretendard, OFL 1.1)도 주소로 불러와요.
- 스킬로 만든 시각 자료는 만든 사람의 것이에요. 공개 그림을 가져다 쓴 경우에는 화면에 적힌 출처를 지워서는 안 돼요.

## 만든 곳

[room821](https://phedy.ai) · 문의는 [페디](https://phedy.ai) 사이트의 문의하기로 보내 주세요.
