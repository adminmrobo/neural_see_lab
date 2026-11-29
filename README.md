**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 신경망이 보는 법 연구실 — 신경망은 고양이를 어떻게 "볼까" (neural_see_lab)

> 사진 한 장이 숫자가 되고, 선이 되고, 귀·눈·입이 되어 "고양이"라는 답이 나오기까지 무슨 일이 일어날까?

박사가 내일 아침 쪽지시험을 예고했습니다. 범위는 「신경망이 우리를 '보는' 방식」 네 단계, 본 문항 4개에 보너스 1개.
숫자에 약한 인턴1 시아와 "왜"를 말로 하기 어려운 인턴2 모아가 조수 하루와 함께 준비합니다.
출제위원 박사(원리와 함정)·초파리 연구원(생물의 눈과 비교)·주판봇(직접 계산)이 출제 가이드를 주고, 미공개 식구 X1~X3가 교보재(픽셀 격자판·필터 카드·풀링 체·부품 스티커)를 나르며 진행을 돕습니다.

- 사이트: https://adminmrobo.github.io/neural_see_lab/
- 저장소: https://github.com/adminmrobo/neural_see_lab
- 분야: 인공지능 (컴퓨터 비전 · 합성곱 신경망)
- 참고 영상: 사용자가 제공한 짧은 영상 「HOW A NEURAL NET SEES · PART 8」(약 20초, 제작자 표기 없음)의 4단계 흐름. 그림·숫자·코드·대사는 이 연구실이 새로 만들었습니다.

글 · 안상선 (www.ahnboat.xyz) · (주)M-Robo 대표

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 구성 (한 페이지 · `index.html`)

| 차례 | 내용 | 실험 도구 |
|---|---|---|
| 처음 오신 분께 · 출제 가이드 · 큰 그림 | 3줄 요약, 출제위원 세 명의 출제 방향, 두 인턴의 약점과 하루의 처방, 문항 ↔ 단계 대응표 | — |
| 1 사진은 숫자 격자 (시험 1번) | 픽셀마다 진하기 숫자 하나, 16×16 = 256개 | 픽셀 격자판 (픽셀을 눌러 바꾸기) |
| 2 3×3 필터가 196곳을 훑는다 (시험 2번) | 곱해서 더하기, 부호는 방향·크기는 세기 | 필터 훑기 (필터 카드 4장, 재생·한 자리씩) |
| 3 ReLU와 풀링 (시험 3번) | 음수는 0, 2×2마다 최댓값, 14×14 → 7×7 | ReLU 스위치·풀링 체 (최댓값 vs 평균) |
| 4 깊은 층이 부품·전체로 (시험 4번) | 보는 범위 3 → 18, 부품의 개수가 아니라 자리까지 | 보는 범위 막대 · 부품 판정 (뒤섞인 고양이) |
| 대결 | 1픽셀 옮긴 고양이: 풀링한 지도 vs 풀링 안 한 지도 | 옮기는 방향 고르기 |
| 본 시험 | 쪽지시험 4문항 + 보너스, 입력 채점(저장 안 함), 문항별 해설과 돌아갈 단계 | — |
| 정리 · 아웃트로 · 지식 색인 · 꾸러미 | 시험 전날 밤 한 장, 비유의 한계, 다음 공부(역전파) | 색인 검색, 온톨로지·서지 내려받기 |

## 핵심 숫자 (`code/analysis.py` 재현)

| 무엇 | 값 |
|---|---|
| 16×16 그림의 숫자 / 3×3 필터가 멈추는 자리 | 256개 / 196곳 (14×14) |
| 손계산 예 (세로 경계 필터) | 자리 15번 +2.5, 자리 71번 −3.0 (반대 방향 경계) |
| 고양이 세로 경계 지도: 양수 / 음수 | 59곳 / 59곳 |
| 1픽셀 옮긴 고양이의 지도 닮음 (오른쪽 · 아래) | 풀링 83.4% · 83.8% / 풀링 안 함 64.4% · 49.5% |
| 2픽셀 옮긴 고양이 (오른쪽) | 풀링 64.3% / 풀링 안 함 37.1% |
| 보는 범위 (1층 필터 → 3층 필터) | 3 → 4 → 8 → 10 → 18 |
| 부품 판정 (찾은 부품 · 개수 판정 · 자리 판정) | 고양이 5·○·○ / 뒤섞인 고양이 5·○·× / 집 3·×·× / 컵 1·×·× |

## 데이터와 숫자 표시 원칙

- 그림 4장(고양이·집·컵·뒤섞인 고양이)은 16×16, 진하기 0·0.5·1로 만든 설명용입니다.
- 필터 네 장은 사람이 정한 소벨 필터(세로·가로)와 그 반대 방향입니다. 실제 신경망의 필터는 수십~수백 장이고 학습으로 정해집니다.
- 부품 탐지기는 고양이의 풀링 지도에서 귀·눈·입 자리를 떼어 만든 본보기이고, "찾음" 문턱 80%와 판정 규칙(개수 4개 이상 / 귀 → 눈 → 입 순서와 좌우 배치)도 설명용으로 사람이 정했습니다.
- 페이지 안 모든 실험은 `build/nsee.js`가 브라우저에서 직접 계산하고, 같은 계산을 `code/analysis.py`가 `data/results.json`에 남깁니다. `build/check_numbers.js`가 둘이 같은지 맞춰 봅니다.

## 폴더

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 다시 만들기

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

캐릭터 그림은 `adminmrobo/ahnboat_lab_explainer`의 캐릭터 팩(`packs/character/character_pack`)에서 가져옵니다. 다른 곳에 받아 두었다면 `LAB_PACK` 환경 변수로 경로를 알려 주세요.

캐릭터(박사·조수 하루·초파리 연구원·주판봇·인턴 시아·인턴 모아·X1~X3)의 이름·설정·그림 저작권은 안상선에게 있으며 허락 없이 쓸 수 없습니다.

---

<a id="en"></a>

# Neural Vision Lab — How a neural network "sees" a cat (neural_see_lab)

> How does one photo become numbers, then lines, then ears, eyes, and mouth, until it outputs the answer "cat"?

The Doctor has announced a pop quiz for tomorrow morning. The scope is the four stages of "How neural networks see us." Four main questions, plus one bonus.
Intern 1 Sia, who struggles with numbers, and Intern 2 Moa, who finds it hard to explain "why" in words, prepare with the assistant Haru.
The question writers, the Doctor (principles and traps), the Fruit Fly Researcher (comparison with living eyes), and AbaBot (direct calculation), provide the question guide, while the unreleased team members X1–X3 carry the teaching aids (pixel grid, filter cards, pooling sieve, part stickers) and help the session along.

- Site: https://adminmrobo.github.io/neural_see_lab/index.en.html
- Repository: https://github.com/adminmrobo/neural_see_lab
- Field: Artificial intelligence (computer vision · convolutional neural networks)
- Reference video: the four-stage flow of a short video you provided, "HOW A NEURAL NET SEES · PART 8" (about 20 seconds, no creator credit). The pictures, numbers, code, and dialogue were newly made by this lab.

Text · Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is a supported one, it switches you to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open directly in that language.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (one page · `index.html`)

| Contents | Content | Experiment tools |
|---|---|---|
| For first-time visitors · question guide · the big picture | Three-line summary, the question-writing direction of the three question writers, the two interns' weak spots with Haru's prescription, and the step-by-question correspondence table | — |
| 1 A photo is a grid of numbers (quiz question 1) | One darkness number per pixel, 16×16 = 256 numbers | Pixel grid (click pixels to change them) |
| 2 A 3×3 filter scans 196 positions (quiz question 2) | Multiply and add; the sign is direction, the size is strength | Filter scan (4 filter cards, play or one step at a time) |
| 3 ReLU and pooling (quiz question 3) | Negatives become 0; the maximum of each 2×2 block; 14×14 → 7×7 | ReLU switch · pooling sieve (max vs average) |
| 4 Deeper layers see parts, then the whole (quiz question 4) | Field of view 3 → 18; it's the position, not just the number of parts | Field-of-view bar · part judging (scrambled cat) |
| Showdown | A cat shifted by one pixel: pooled map vs unpooled map | Choose the direction to shift |
| Pop quiz | 4 quiz questions + bonus, answers entered and graded (not saved), per-question explanations and the step to revisit | — |
| Summary · outro · knowledge index · package | One sheet for the night before the test, the limits of the analogy, and what to study next (backpropagation) | Index search, download ontology and bibliography |

## Key numbers (reproduced by `code/analysis.py`)

| Item | Value |
|---|---|
| Numbers in the 16×16 picture / positions where the 3×3 filter stops | 256 / 196 positions (14×14) |
| Hand calculation example (vertical edge filter) | Position 15 +2.5, position 71 −3.0 (edges in opposite directions) |
| Vertical edge map of the cat: positive / negative | 59 positions / 59 positions |
| Map similarity for the cat shifted by one pixel (right · down) | With pooling 83.4% · 83.8% / without pooling 64.4% · 49.5% |
| Cat shifted by two pixels (right) | With pooling 64.3% / without pooling 37.1% |
| Field of view (1st-layer filter → 3rd-layer filter) | 3 → 4 → 8 → 10 → 18 |
| Part judging (parts found · count judgment · position judgment) | Cat 5·○·○ / scrambled cat 5·○·× / house 3·×·× / cup 1·×·× |

## Data and number display principles

- The four pictures (cat, house, cup, scrambled cat) are 16×16 illustrative drawings made with darkness values of 0, 0.5, and 1.
- The four filters are the Sobel filters chosen by a person (vertical and horizontal) and their opposites. Real neural network filters number in the dozens to hundreds and are set through learning.
- The part detectors are models made by cutting out the ear, eye, and mouth positions from the cat's pooled map. The 80% "found" threshold and the judging rules (4 or more parts / order ear → eye → mouth and left-right placement) are also chosen by a person for illustration.
- Every experiment on the page is computed directly in the browser by `build/nsee.js`, and the same calculation is recorded to `data/results.json` by `code/analysis.py`. `build/check_numbers.js` checks that the two match.

## Folder

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Rebuild

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Character art is taken from the character pack in `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). If you have downloaded it elsewhere, tell me the path via the `LAB_PACK` environment variable.

The names, settings, and artwork copyright of the characters (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, and X1–X3) belong to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 神经网络如何看 实验室 — 神经网络究竟如何“看”猫 (neural_see_lab)

> 一张照片如何变成数字，再变成线条，又变成耳朵、眼睛和嘴，最后得出“猫”这个答案？

博士预告了明早的小测验。范围是《神经网络如何“看”我们》的四个步骤，正式题 4 道，加分题 1 道。
不擅长数字的实习生西娅和说不清“为什么”的实习生茉雅，与助手 Haru 一起备考。
出题委员博士（原理与陷阱）、果蝇研究员（生物的眼睛对比）、算盘宝（直接计算）给出出题指南，未公开的伙伴 X1~X3 搬运教具（像素网格板、滤波卡、池化筛、部件贴纸）推进进程。

- 网站：https://adminmrobo.github.io/neural_see_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/neural_see_lab
- 领域：人工智能（计算机视觉 · 卷积神经网络）
- 参考视频：用户提供的短视频《HOW A NEURAL NET SEES · PART 8》（约 20 秒，未标注制作者）的四步流程。图、数字、代码和台词均由本实验室重新制作。

作者 · 安相善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（单页 · `index.html`）

| 目录 | 内容 | 实验工具 |
|---|---|---|
| 致初次到访者 · 出题指南 · 全局概览 | 三句话总结、三位出题委员的出题方向、两位实习生的弱点与 Haru 的处方、题目与步骤对照表 | — |
| 1 照片是数字网格（测验第 1 题） | 每个像素一个深浅数字，16×16 = 256 个 | 像素网格板（点击像素即可修改） |
| 2 3×3 滤波器扫过 196 个位置（测验第 2 题） | 相乘再相加，符号表示方向，大小表示强度 | 滤波器扫描（滤波卡 4 张，播放·逐格移动） |
| 3 ReLU 与池化（测验第 3 题） | 负数变 0，每 2×2 取最大值，14×14 → 7×7 | ReLU 开关·池化筛（最大值 vs 平均值） |
| 4 深层从部件到整体（测验第 4 题） | 视野范围 3 → 18，看的是位置而不只是零件个数 | 视野范围条 · 部件判定（被打乱的猫） |
| 对决 | 猫平移 1 个像素：池化后的图 vs 未池化的图 | 选择移动方向 |
| 正式测验 | 4 道小测验 + 加分题，输入即评分（不保存），逐题解析与应回到的步骤 | — |
| 总结 · 结语 · 知识索引 · 文献包 | 考前一晚的小结，类比的局限，下一步学习（反向传播） | 索引搜索，下载本体·文献 |

## 关键数字（复现 `code/analysis.py`）

| 内容 | 数值 |
|---|---|
| 16×16 图的数字 / 3×3 滤波器停留的位置 | 256 个 / 196 个位置（14×14） |
| 手算示例（竖向边界滤波器） | 位置 15 号 +2.5，位置 71 号 −3.0（方向相反的边界） |
| 猫的竖向边界图：正值 / 负值 | 59 处 / 59 处 |
| 猫平移 1 个像素后的图相似度（右 · 下） | 池化 83.4% · 83.8% / 不池化 64.4% · 49.5% |
| 猫平移 2 个像素（右） | 池化 64.3% / 不池化 37.1% |
| 视野范围（1 层滤波器 → 3 层滤波器） | 3 → 4 → 8 → 10 → 18 |
| 部件判定（找到的部件 · 数量判定 · 位置判定） | 猫 5·○·○ / 被打乱的猫 5·○·× / 房子 3·×·× / 杯子 1·×·× |

## 数据与数字显示原则

- 四张图（猫、房子、杯子、被打乱的猫）为 16×16，深浅取 0·0.5·1，仅供说明。
- 四个滤波器是人工设定的索贝尔滤波器（竖向、横向）及其反向。真实神经网络的滤波器有数十到数百个，由学习决定。
- 部件检测器是从猫的池化图中截取耳朵、眼睛、嘴的位置制作的范例；“找到”阈值 80% 与判定规则（数量 4 个以上 / 耳→眼→嘴的顺序与左右排布）也是人工设定，仅供说明。
- 页面中的所有实验都由 `build/nsee.js` 在浏览器中直接计算，同样的计算由 `code/analysis.py` 输出到 `data/results.json`。`build/check_numbers.js` 会核对两者是否一致。

## 文件夹

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

角色插画取自 `adminmrobo/ahnboat_lab_explainer` 的角色包（`packs/character/character_pack`）。如果你已下载到其他位置，请通过 `LAB_PACK` 环境变量告知路径。

角色（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# ニューラルネットワークが見る仕組みラボ — ニューラルネットは猫をどう「見る」のか (neural_see_lab)

> 一枚の写真が数字になり、線になり、耳・目・口になって、「猫」という答えが出てくるまでに何が起きているのか？

博士が明朝の小テストを予告しました。範囲は「ニューラルネットワークが私たちを『見る』仕組み」の4段階、本問4問とボーナス1問。
数字が苦手なインターンのシアと、「なぜ」を言葉にしにくいインターンのモアが、助手のハルと一緒に準備します。
出題委員の博士（原理と落とし穴）・ショウジョウバエ研究員（生き物の目との比較）・アバボット（直接計算）が出題ガイドを出し、未公開の仲間X1〜X3が教材（ピクセルの格子板・フィルターカード・プーリングのふるい・部品シール）を運んで進行を助けます。

- サイト：https://adminmrobo.github.io/neural_see_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/neural_see_lab
- 分野：人工知能（コンピュータビジョン · 畳み込みニューラルネットワーク）
- 参考動画：利用者が提供した短い動画「HOW A NEURAL NET SEES · PART 8」（約20秒、制作者表記なし）の4段階の流れ。図・数字・コード・台詞はこのラボが新たに作りました。

文 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（1ページ · `index.html`）

| 目次 | 内容 | 実験ツール |
|---|---|---|
| はじめての方へ · 出題ガイド · 全体像 | 3行要約、出題委員3人の出題の方向、2人のインターンの弱点とハルの処方、問い ↔ 段階の対応表 | — |
| 1 写真は数字の格子 (試験1番) | ピクセルごとに濃さの数字が1つ、16×16 = 256個 | ピクセルの格子板（ピクセルを押して変える） |
| 2 3×3フィルターが196か所を走査する (試験2番) | 掛けて足す、符号は方向・大きさは強さ | フィルターの走査（フィルターカード4枚、再生・1マスずつ） |
| 3 ReLUとプーリング (試験3番) | 負の数は0、2×2ごとに最大値、14×14 → 7×7 | ReLUのスイッチ・プーリングのふるい（最大値 vs 平均） |
| 4 深い層が部品・全体へ (試験4番) | 見る範囲 3 → 18、部品の個数ではなく場所まで | 見る範囲のバー · 部品の判定（ばらばらの猫） |
| 対決 | 1ピクセルずらした猫：プーリングしたマップ vs プーリングなしのマップ | ずらす方向を選ぶ |
| 本番の試験 | 小テスト4問＋ボーナス、入力して採点（保存なし）、問題ごとの解説と戻る段階 | — |
| まとめ · エンディング · 知識索引 · パッケージ | 試験前夜の1枚、たとえの限界、次の勉強（誤差逆伝播法） | 索引の検索、オントロジー・書誌のダウンロード |

## 主な数字（`code/analysis.py` で再現）

| 何 | 値 |
|---|---|
| 16×16の絵の数字 / 3×3フィルターが止まる場所 | 256個 / 196か所 (14×14) |
| 手計算の例（縦の境界フィルター） | 位置15番 +2.5、位置71番 −3.0（反対向きの境界） |
| 猫の縦の境界マップ：正の数 / 負の数 | 59か所 / 59か所 |
| 1ピクセルずらした猫のマップの類似（右 · 下） | プーリングあり 83.4% · 83.8% / プーリングなし 64.4% · 49.5% |
| 2ピクセルずらした猫（右） | プーリングあり 64.3% / プーリングなし 37.1% |
| 見る範囲（1層のフィルター → 3層のフィルター） | 3 → 4 → 8 → 10 → 18 |
| 部品の判定（見つけた部品 · 個数の判定 · 場所の判定） | 猫 5·○·○ / ばらばらの猫 5·○·× / 家 3·×·× / カップ 1·×·× |

## データと数字の表示の原則

- 4枚の絵（猫・家・カップ・ばらばらの猫）は16×16で、濃さ0・0.5・1で作った説明用です。
- フィルター4枚は、人が決めたソーベルフィルター（縦・横）とその反対向きです。実際のニューラルネットワークのフィルターは数十〜数百枚あり、学習で決まります。
- 部品検出器は猫のプーリングマップから耳・目・口の場所を切り出して作った見本で、「見つけた」しきい値80%や判定ルール（個数4つ以上 / 耳 → 目 → 口の順と左右の配置）も説明用に人が決めたものです。
- ページ内のすべての実験は `build/nsee.js` がブラウザで直接計算し、同じ計算を `code/analysis.py` が `data/results.json` に残します。`build/check_numbers.js` が両者が一致するか照合します。

## フォルダ

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

キャラクター画像は `adminmrobo/ahnboat_lab_explainer` のキャラクターパック（`packs/character/character_pack`）から取り込みます。別の場所に保存してある場合は、`LAB_PACK` 環境変数でパスを教えてください。

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）の名前・設定・画像の著作権は アン・サンソン にあり、許可なく使用できません。

---

<a id="uz"></a>

# Neyron tarmoq qanday ko'radi laboratoriyasi — neyron tarmoq mushukni qanday "ko'radi" (neural_see_lab)

> Bir suratning raqamlarga aylanib, chiziqqa, quloq-ko'z-og'izga aylanib, "mushuk" javobi chiqquncha nima bo'ladi?

Doktor ertaga ertalab qisqa test e'lon qildi. Mavzu — "Neyron tarmoq bizni qanday "ko'radi"" to'rt bosqichi; asosiy savollar 4 ta, bonus 1 ta.
Raqamlarga zaif stajyor 1 Sia va "nima uchun"ni so'zlab bera olmaydigan stajyor 2 Moa yordamchi Haru bilan birga tayyorlanadi.
Tuzuvchilar doktor (tamoyil va tuzoqlar), meva pashshasi tadqiqotchisi (ko'z va qiyoslash), hisobchi-bot (to'g'ridan-to'g'ri hisob) tavsiyalar beradi, oshkor etilmagan X1–X3 o'quv vositalarini (piksel panjarasi, filtr kartalari, pooling elagi, qism yopishtiruvchilar) olib keladi.

- Sayt: https://adminmrobo.github.io/neural_see_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/neural_see_lab
- Soha: Sun'iy intellekt (kompyuter ko'rishi · konvolyutsion neyron tarmoqlar)
- Yo'riqnoma videosi: foydalanuvchi bergan qisqa video "HOW A NEURAL NET SEES · PART 8" (taxminan 20 soniya, muallif ko'rsatilmagan) dagi 4 bosqichli oqim. Rasmlar, raqamlar, kod va replikalar bu laboratoriya tomonidan yangidan yaratilgan.

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko'riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banneridan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Tez ochish |
|---|---|---|
| 한국어 | `index.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (bitta sahifa · `index.html`)

| Mundarija | Mazmun | Tajriba vositalari |
|---|---|---|
| Birinchi marta kelganlar uchun · test tuzish yo'riqnomasi · umumiy manzara | 3 qatorli xulosa, uchta tuzuvchining yo'nalishi, ikki stajyorning zaif tomoni va Haruning tavsiyasi, savol ↔ bosqich jadvali | — |
| 1 Surat — raqamlar panjarasi (test 1-savol) | Har pikselga bitta tiniqlik raqami, 16×16 = 256 ta | Piksel panjarasi (pikselni bosib o'zgartirish) |
| 2 3×3 filtr 196 joyni aylanib chiqadi (test 2-savol) | Ko'paytirib qo'shish, ishora — yo'nalish, kattalik — kuch | Filtrni aylantirish (4 ta filtr kartasi, ijro etish · katakma-katak) |
| 3 ReLU va pooling (test 3-savol) | Manfiy — 0, har 2×2 dan maksimal, 14×14 → 7×7 | ReLU kaliti · pooling elagi (maksimal va o'rtacha) |
| 4 Chuqur qatlam qismlardan butungacha (test 4-savol) | Ko'rish doirasi 3 → 18, qismlar soni emas, joylashuvi ham muhim | Ko'rish doirasi tayoqchasi · qism tekshiruvi (aralashgan mushuk) |
| Bellashuv | 1 piksel siljigan mushuk: pooling bilan xarita va pooling-siz xarita | Siljish yo'nalishini tanlang |
| Asosiy test | Test 4 savol + bonus, javobni kiritib baholash (saqlanmaydi), har savol bo'yicha izoh va qaytish bosqichi | — |
| Xulosa · xotima · bilimlar indeksi · to'plam | Imtihon oldidan bir varaq, tasvirning chegarasi, keyingi o'quv (teskari tarqalish) | Indeksni qidirish, ontologiya va bibliografiyani yuklab olish |

## Asosiy raqamlar (`code/analysis.py` bilan qayta hisoblanadi)

| Nima | Qiymat |
|---|---|
| 16×16 rasm raqamlari / 3×3 filtr to'xtaydigan joylar | 256 ta / 196 joy (14×14) |
| Qo'lda hisob (vertikal chegara filtri) | 15-joy +2,5, 71-joy −3,0 (teskari yo'nalishdagi chegara) |
| Mushuk vertikal chegara xaritasi: musbat / manfiy | 59 joy / 59 joy |
| 1 piksel siljigan mushukning xarita o'xshashligi (o'ngga · pastga) | Pooling bilan 83,4% · 83,8% / pooling-siz 64,4% · 49,5% |
| 2 piksel siljigan mushuk (o'ngga) | Pooling bilan 64,3% / pooling-siz 37,1% |
| Ko'rish doirasi (1-qatlam filtri → 3-qatlam filtri) | 3 → 4 → 8 → 10 → 18 |
| Qism tekshiruvi (topilgan qismlar · soni bo'yicha · joylashuv bo'yicha) | Mushuk 5·○·○ / aralashgan mushuk 5·○·× / uy 3·×·× / piyola 1·×·× |

## Ma'lumot va raqamlarni ko'rsatish tamoyili

- To'rtta rasm (mushuk, uy, piyola, aralashgan mushuk) 16×16, qoramtirligi 0·0,5·1 bilan tushuntirish uchun yasalgan.
- To'rtta filtr odam tanlagan Sobel filtri (vertikal, gorizontal) va ularning teskari yo'nalishidir. Haqiqiy neyron tarmoqdagi filtrlar o'nlab-yuzlab bo'ladi va o'rganish orqali aniqlanadi.
- Qism detektori mushukning pooling xaritasidan quloq, ko'z, og'iz joylarini ajratib olingan namunadir; "topildi" chegarasi 80% va tekshiruv qoidalari (qismlar soni 4 tadan ko'p / quloq → ko'z → og'iz tartibi va chap-o'ng joylashuvi) ham tushuntirish uchun odam tomonidan belgilangan.
- Sahifadagi barcha tajribalar `build/nsee.js` orqali brauzerda to'g'ridan-to'g'ri hisoblanadi, xuddi shu hisob `code/analysis.py` orqali `data/results.json` ga yoziladi. `build/check_numbers.js` ikkalasi bir xil ekanini tekshiradi.

## Papka

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Personaj rasmlari `adminmrobo/ahnboat_lab_explainer` dagi personaj to'plamidan (`packs/character/character_pack`) olinadi. Boshqa joyga yuklab olgan bo'lsangiz, yo'lni `LAB_PACK` muhit o'zgaruvchisi orqali ko'rsating.

Personajlarning (Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi, hisobchi-bot, stajyor Sia, stajyor Moa, X1–X3) ismlari, sozlamalari va rasm mualliflik huquqi Ahn Sangsunga tegishli, ruxsatsiz foydalanib bo'lmaydi.

---

<a id="ru"></a>

# Лаборатория «Как нейросеть видит» — как нейросеть «видит» кошку (neural_see_lab)

> Как из одной фотографии получаются числа, линии, уши, глаза и рот и в конце — ответ «кошка»?

Доктор объявил завтрашнюю контрольную. Тема — «Как нейросеть нас „видит“», четыре основных вопроса и один бонус.
Стажёрка Сия, которой трудно даются числа, и стажёрка Моа, которой сложно объяснить «почему», готовятся вместе с ассистенткой Хару.
Составители вопросов — доктор (принципы и ловушки), исследователь-дрозофила (сравнение с глазами живых существ) и АбаБот (прямые вычисления) — дают методические указания, а секретные помощники X1–X3 переносят учебные материалы (сетка пикселей, карточки фильтров, сито пулинга, наклейки с деталями) и помогают ходу занятия.

- Сайт: https://adminmrobo.github.io/neural_see_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/neural_see_lab
- Область: искусственный интеллект (компьютерное зрение · сверточные нейронные сети)
- Видео-источник: короткий ролик «HOW A NEURAL NET SEES · PART 8» (около 20 секунд, автор не указан), предоставленный пользователем, — поток из четырёх этапов. Картинки, числа, код и реплики созданы этой лабораторией заново.

Текст · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Серия доступна в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (одна страница · `index.html`)

| Содержание | Содержание | Экспериментальные инструменты |
|---|---|---|
| Для тех, кто пришёл впервые · руководство для составителя · общая картина | Три строки резюме, направления трёх составителей, слабые места двух стажёров и рецепт Хару, таблица соответствия вопросов и этапов | — |
| 1 Фото — сетка чисел (вопрос 1) | Для каждого пикселя одно число тёмности, 16×16 = 256 штук | Сетка пикселей (нажмите на пиксель, чтобы изменить) |
| 2 Фильтр 3×3 обходит 196 позиций (вопрос 2) | Перемножить и сложить, знак — направление, величина — сила | Обход фильтром (4 карточки фильтров, воспроизведение и шаг по одному пикселю) |
| 3 ReLU и пулинг (вопрос 3) | Отрицательные значения становятся 0, в каждом блоке 2×2 — максимум, 14×14 → 7×7 | Переключатель ReLU · сито пулинга (максимум и среднее) |
| 4 Глубокие слои — детали и целое (вопрос 4) | Поле зрения 3 → 18, важно не количество деталей, а их расположение | Полоса поля зрения · классификация деталей (перемешанная кошка) |
| Соревнование | Кошка, сдвинутая на 1 пиксель: карта с пулингом против карты без пулинга | Выберите направление сдвига |
| Контрольная работа | 4 вопроса и бонус, проверка введённых ответов (не сохраняется), подробные разборы по каждому вопросу и шаг, к которому нужно вернуться | — |
| Итоги · заключение · указатель знаний · пакет | Шпаргалка на вечер перед контрольной, границы аналогии, следующая тема (обратное распространение ошибки) | Поиск по указателю, загрузка онтологии и библиографии |

## Ключевые числа (воспроизводятся `code/analysis.py`)

| Что | Значение |
|---|---|
| Числа в картинке 16×16 / позиции остановки фильтра 3×3 | 256 / 196 позиций (14×14) |
| Пример ручного расчёта (фильтр вертикальных границ) | Позиция 15: +2.5, позиция 71: −3.0 (граница противоположного направления) |
| Карта вертикальных границ кошки: положительные / отрицательные | 59 / 59 позиций |
| Сходство карты кошки, сдвинутой на 1 пиксель (вправо · вниз) | С пулингом 83.4% · 83.8% / без пулинга 64.4% · 49.5% |
| Кошка, сдвинутая на 2 пикселя (вправо) | С пулингом 64.3% / без пулинга 37.1% |
| Поле зрения (фильтр 1-го слоя → фильтр 3-го слоя) | 3 → 4 → 8 → 10 → 18 |
| Классификация деталей (найденные детали · подсчёт · проверка расположения) | Кошка 5·○·○ / перемешанная кошка 5·○·× / дом 3·×·× / чашка 1·×·× |

## Принцип данных и чисел

- Четыре картинки (кошка, дом, чашка, перемешанная кошка) размером 16×16 с тёмностью 0, 0.5 и 1 созданы для объяснения.
- Четыре фильтра — это фильтры Собеля, выбранные человеком (вертикальный и горизонтальный) и их противоположные варианты. У настоящих нейросетей фильтров десятки–сотни, и они подбираются обучением.
- Детектор деталей — учебный образец, вырезанный из карты пулинга кошки по местам ушей, глаз и рта. Порог «найдено» 80% и правила классификации (4 и более деталей / порядок ухо → глаз → рот и их расположение слева направо) также заданы человеком для объяснения.
- Все эксперименты страницы считает `build/nsee.js` прямо в браузере, а тот же расчёт в `code/analysis.py` сохраняет в `data/results.json`. `build/check_numbers.js` сверяет, что результаты совпадают.

## Папка

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Как пересобрать

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Картинки персонажей берутся из набора персонажей репозитория `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). Если вы скачали его в другое место, укажите путь переменной окружения `LAB_PACK`.

Имена, описания и изображения персонажей (доктор, ассистентка Хару, исследователь-дрозофила, АбаБот, стажёрка Сия, стажёрка Моа, X1–X3) принадлежат Ан Сансуну; без разрешения их использование запрещено.

---

<a id="vi"></a>

# Phòng thí nghiệm Mạng nơ-ron nhìn thế nào — Mạng nơ-ron "nhìn" con mèo ra sao (neural_see_lab)

> Một bức ảnh biến thành các con số, rồi thành đường nét, rồi thành tai·mắt·miệng, và cuối cùng ra đáp án "mèo" — chuyện gì xảy ra ở giữa?

Tiến sĩ đã báo bài kiểm tra ngắn sáng mai. Phạm vi là bốn bước của "cách mạng nơ-ron nhìn chúng ta", gồm 4 câu chính và 1 điểm thưởng.
Trợ lý tập sự Sia dễ vấp với số và Moa khó nói được "vì sao" bằng lời, cùng trợ lý Haru chuẩn bị bài.
Các người ra đề Tiến sĩ (nguyên lý và bẫy), Ruồi giấm (so với mắt sinh học) và AbaBot (tự tính toán) đưa hướng dẫn ra đề; các nhân vật bí mật X1–X3 mang đồ dùng (lưới điểm ảnh, thẻ bộ lọc, rây gộp, nhãn bộ phận) và hỗ trợ tiến trình.

- Trang web: https://adminmrobo.github.io/neural_see_lab/index.vi.html
- Kho lưu trữ: https://github.com/adminmrobo/neural_see_lab
- Lĩnh vực: Trí tuệ nhân tạo (thị giác máy tính · mạng nơ-ron tích chập)
- Video tham khảo: luồng 4 bước của video ngắn do người dùng cung cấp "HOW A NEURAL NET SEES · PART 8" (khoảng 20 giây, không ghi tác giả). Hình, số, mã và lời thoại do phòng thí nghiệm này tạo mới.

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 Chọn ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào sau địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (một trang · `index.html`)

| Mục lục | Nội dung | Công cụ thí nghiệm |
|---|---|---|
| Gửi người mới · hướng dẫn ra đề · bức tranh lớn | Tóm tắt 3 dòng, hướng ra đề của ba người ra đề, điểm yếu của hai trợ lý tập sự và cách xử lý của Haru, bảng đối chiếu câu hỏi ↔ bước | — |
| 1 Ảnh là lưới số (câu 1) | Mỗi điểm ảnh một số đậm nhạt, 16×16 = 256 | Lưới điểm ảnh (bấm điểm để đổi) |
| 2 Bộ lọc 3×3 quét 196 vị trí (câu 2) | Nhân rồi cộng, dấu là hướng·độ lớn là cường độ | Quét bộ lọc (4 thẻ bộ lọc, phát·từng ô một) |
| 3 ReLU và gộp (câu 3) | Số âm thành 0, mỗi ô 2×2 lấy cực đại, 14×14 → 7×7 | Công tắc ReLU · rây gộp (cực đại vs trung bình) |
| 4 Lớp sâu thành bộ phận·tổng thể (câu 4) | Vùng nhìn 3 → 18, xét vị trí chứ không chỉ số lượng bộ phận | Thanh vùng nhìn · phân loại bộ phận (mèo bị xáo trộn) |
| Đối đầu | Mèo dịch 1 điểm ảnh: bản đồ có gộp vs bản đồ không gộp | Chọn hướng dịch |
| Bài kiểm tra | 4 câu chính + điểm thưởng, chấm điểm nhập tay (không lưu), giải thích từng câu và bước cần quay lại | — |
| Tổng kết · lời kết · chỉ mục tri thức · gói | Một trang ghi chú đêm trước kỳ thi, giới hạn của phép ví von, bài học kế tiếp (lan truyền ngược) | Tìm trong chỉ mục, tải gói ontology·thư mục |

## Số liệu chính (tái tạo bằng `code/analysis.py`)

| Gì | Giá trị |
|---|---|
| Số của ảnh 16×16 / vị trí dừng của bộ lọc 3×3 | 256 số / 196 vị trí (14×14) |
| Ví dụ tính tay (bộ lọc biên dọc) | Vị trí 15 +2,5, vị trí 71 −3,0 (biên ngược hướng) |
| Bản đồ biên dọc của mèo: dương / âm | 59 vị trí / 59 vị trí |
| Độ tương đồng bản đồ của mèo dịch 1 điểm ảnh (phải · dưới) | Có gộp 83,4% · 83,8% / Không gộp 64,4% · 49,5% |
| Mèo dịch 2 điểm ảnh (phải) | Có gộp 64,3% / Không gộp 37,1% |
| Vùng nhìn (bộ lọc lớp 1 → bộ lọc lớp 3) | 3 → 4 → 8 → 10 → 18 |
| Phân loại bộ phận (bộ phận tìm được · phán theo số lượng · phán theo vị trí) | Mèo 5·○·○ / Mèo bị xáo trộn 5·○·× / Nhà 3·×·× / Cốc 1·×·× |

## Nguyên tắc dữ liệu và hiển thị số

- Bốn ảnh (mèo·nhà·cốc·mèo bị xáo trộn) có kích thước 16×16, độ đậm 0·0,5·1, chỉ dùng để giải thích.
- Bốn bộ lọc là bộ lọc Sobel do người chọn (dọc·ngang) và các bản đảo ngược. Bộ lọc của mạng nơ-ron thực tế có hàng chục đến hàng trăm cái và được xác định khi học.
- Bộ dò bộ phận là mẫu cắt các vị trí tai·mắt·miệng từ bản đồ gộp của mèo, ngưỡng "tìm thấy" 80% và quy tắc phán (số lượng từ 4 trở lên / thứ tự tai → mắt → miệng và bố cục trái phải) cũng do người đặt để giải thích.
- Mọi thí nghiệm trên trang đều được `build/nsee.js` tính trực tiếp trên trình duyệt, còn `code/analysis.py` tính lại cùng phép tính và ghi vào `data/results.json`. `build/check_numbers.js` kiểm tra hai bên có khớp nhau không.

## Thư mục

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Cách dựng lại

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Hình nhân vật được lấy từ bộ nhân vật (`packs/character/character_pack`) của `adminmrobo/ahnboat_lab_explainer`. Nếu bạn đã tải về nơi khác, hãy chỉ đường dẫn bằng biến môi trường `LAB_PACK`.

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ, trợ lý Haru, Ruồi giấm, AbaBot, trợ lý tập sự Sia, Moa và X1–X3) thuộc về Ahn Sangsun và không được sử dụng khi chưa được cho phép.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Neural Vision Lab — How a neural network "sees" a cat (neural_see_lab)

> How does one photo become numbers, then lines, then ears, eyes, and mouth, until it outputs the answer "cat"?

The Doctor has announced a pop quiz for tomorrow morning. The scope is the four stages of "How neural networks see us." Four main questions, plus one bonus.
Intern 1 Sia, who struggles with numbers, and Intern 2 Moa, who finds it hard to explain "why" in words, prepare with the assistant Haru.
The question writers, the Doctor (principles and traps), the Fruit Fly Researcher (comparison with living eyes), and AbaBot (direct calculation), provide the question guide, while the unreleased team members X1–X3 carry the teaching aids (pixel grid, filter cards, pooling sieve, part stickers) and help the session along.

- Site: https://adminmrobo.github.io/neural_see_lab/index.en.html
- Repository: https://github.com/adminmrobo/neural_see_lab
- Field: Artificial intelligence (computer vision · convolutional neural networks)
- Reference video: the four-stage flow of a short video you provided, "HOW A NEURAL NET SEES · PART 8" (about 20 seconds, no creator credit). The pictures, numbers, code, and dialogue were newly made by this lab.

Text · Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is a supported one, it switches you to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open directly in that language.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (one page · `index.html`)

| Contents | Content | Experiment tools |
|---|---|---|
| For first-time visitors · question guide · the big picture | Three-line summary, the question-writing direction of the three question writers, the two interns' weak spots with Haru's prescription, and the step-by-question correspondence table | — |
| 1 A photo is a grid of numbers (quiz question 1) | One darkness number per pixel, 16×16 = 256 numbers | Pixel grid (click pixels to change them) |
| 2 A 3×3 filter scans 196 positions (quiz question 2) | Multiply and add; the sign is direction, the size is strength | Filter scan (4 filter cards, play or one step at a time) |
| 3 ReLU and pooling (quiz question 3) | Negatives become 0; the maximum of each 2×2 block; 14×14 → 7×7 | ReLU switch · pooling sieve (max vs average) |
| 4 Deeper layers see parts, then the whole (quiz question 4) | Field of view 3 → 18; it's the position, not just the number of parts | Field-of-view bar · part judging (scrambled cat) |
| Showdown | A cat shifted by one pixel: pooled map vs unpooled map | Choose the direction to shift |
| Pop quiz | 4 quiz questions + bonus, answers entered and graded (not saved), per-question explanations and the step to revisit | — |
| Summary · outro · knowledge index · package | One sheet for the night before the test, the limits of the analogy, and what to study next (backpropagation) | Index search, download ontology and bibliography |

## Key numbers (reproduced by `code/analysis.py`)

| Item | Value |
|---|---|
| Numbers in the 16×16 picture / positions where the 3×3 filter stops | 256 / 196 positions (14×14) |
| Hand calculation example (vertical edge filter) | Position 15 +2.5, position 71 −3.0 (edges in opposite directions) |
| Vertical edge map of the cat: positive / negative | 59 positions / 59 positions |
| Map similarity for the cat shifted by one pixel (right · down) | With pooling 83.4% · 83.8% / without pooling 64.4% · 49.5% |
| Cat shifted by two pixels (right) | With pooling 64.3% / without pooling 37.1% |
| Field of view (1st-layer filter → 3rd-layer filter) | 3 → 4 → 8 → 10 → 18 |
| Part judging (parts found · count judgment · position judgment) | Cat 5·○·○ / scrambled cat 5·○·× / house 3·×·× / cup 1·×·× |

## Data and number display principles

- The four pictures (cat, house, cup, scrambled cat) are 16×16 illustrative drawings made with darkness values of 0, 0.5, and 1.
- The four filters are the Sobel filters chosen by a person (vertical and horizontal) and their opposites. Real neural network filters number in the dozens to hundreds and are set through learning.
- The part detectors are models made by cutting out the ear, eye, and mouth positions from the cat's pooled map. The 80% "found" threshold and the judging rules (4 or more parts / order ear → eye → mouth and left-right placement) are also chosen by a person for illustration.
- Every experiment on the page is computed directly in the browser by `build/nsee.js`, and the same calculation is recorded to `data/results.json` by `code/analysis.py`. `build/check_numbers.js` checks that the two match.

## Folder

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Rebuild

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Character art is taken from the character pack in `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). If you have downloaded it elsewhere, tell me the path via the `LAB_PACK` environment variable.

The names, settings, and artwork copyright of the characters (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, and X1–X3) belong to Ahn Sangsun and may not be used without permission.

---

<a id="en"></a>

# Neural Vision Lab — How a neural network "sees" a cat (neural_see_lab)

> How does one photo become numbers, then lines, then ears, eyes, and mouth, until it outputs the answer "cat"?

The Doctor has announced a pop quiz for tomorrow morning. The scope is the four stages of "How neural networks see us." Four main questions, plus one bonus.
Intern 1 Sia, who struggles with numbers, and Intern 2 Moa, who finds it hard to explain "why" in words, prepare with the assistant Haru.
The question writers, the Doctor (principles and traps), the Fruit Fly Researcher (comparison with living eyes), and AbaBot (direct calculation), provide the question guide, while the unreleased team members X1–X3 carry the teaching aids (pixel grid, filter cards, pooling sieve, part stickers) and help the session along.

- Site: https://adminmrobo.github.io/neural_see_lab/index.en.html
- Repository: https://github.com/adminmrobo/neural_see_lab
- Field: Artificial intelligence (computer vision · convolutional neural networks)
- Reference video: the four-stage flow of a short video you provided, "HOW A NEURAL NET SEES · PART 8" (about 20 seconds, no creator credit). The pictures, numbers, code, and dialogue were newly made by this lab.

Text · Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is a supported one, it switches you to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open directly in that language.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (one page · `index.html`)

| Contents | Content | Experiment tools |
|---|---|---|
| For first-time visitors · question guide · the big picture | Three-line summary, the question-writing direction of the three question writers, the two interns' weak spots with Haru's prescription, and the step-by-question correspondence table | — |
| 1 A photo is a grid of numbers (quiz question 1) | One darkness number per pixel, 16×16 = 256 numbers | Pixel grid (click pixels to change them) |
| 2 A 3×3 filter scans 196 positions (quiz question 2) | Multiply and add; the sign is direction, the size is strength | Filter scan (4 filter cards, play or one step at a time) |
| 3 ReLU and pooling (quiz question 3) | Negatives become 0; the maximum of each 2×2 block; 14×14 → 7×7 | ReLU switch · pooling sieve (max vs average) |
| 4 Deeper layers see parts, then the whole (quiz question 4) | Field of view 3 → 18; it's the position, not just the number of parts | Field-of-view bar · part judging (scrambled cat) |
| Showdown | A cat shifted by one pixel: pooled map vs unpooled map | Choose the direction to shift |
| Pop quiz | 4 quiz questions + bonus, answers entered and graded (not saved), per-question explanations and the step to revisit | — |
| Summary · outro · knowledge index · package | One sheet for the night before the test, the limits of the analogy, and what to study next (backpropagation) | Index search, download ontology and bibliography |

## Key numbers (reproduced by `code/analysis.py`)

| Item | Value |
|---|---|
| Numbers in the 16×16 picture / positions where the 3×3 filter stops | 256 / 196 positions (14×14) |
| Hand calculation example (vertical edge filter) | Position 15 +2.5, position 71 −3.0 (edges in opposite directions) |
| Vertical edge map of the cat: positive / negative | 59 positions / 59 positions |
| Map similarity for the cat shifted by one pixel (right · down) | With pooling 83.4% · 83.8% / without pooling 64.4% · 49.5% |
| Cat shifted by two pixels (right) | With pooling 64.3% / without pooling 37.1% |
| Field of view (1st-layer filter → 3rd-layer filter) | 3 → 4 → 8 → 10 → 18 |
| Part judging (parts found · count judgment · position judgment) | Cat 5·○·○ / scrambled cat 5·○·× / house 3·×·× / cup 1·×·× |

## Data and number display principles

- The four pictures (cat, house, cup, scrambled cat) are 16×16 illustrative drawings made with darkness values of 0, 0.5, and 1.
- The four filters are the Sobel filters chosen by a person (vertical and horizontal) and their opposites. Real neural network filters number in the dozens to hundreds and are set through learning.
- The part detectors are models made by cutting out the ear, eye, and mouth positions from the cat's pooled map. The 80% "found" threshold and the judging rules (4 or more parts / order ear → eye → mouth and left-right placement) are also chosen by a person for illustration.
- Every experiment on the page is computed directly in the browser by `build/nsee.js`, and the same calculation is recorded to `data/results.json` by `code/analysis.py`. `build/check_numbers.js` checks that the two match.

## Folder

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Rebuild

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Character art is taken from the character pack in `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). If you have downloaded it elsewhere, tell me the path via the `LAB_PACK` environment variable.

The names, settings, and artwork copyright of the characters (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, and X1–X3) belong to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 神经网络如何看 实验室 — 神经网络究竟如何“看”猫 (neural_see_lab)

> 一张照片如何变成数字，再变成线条，又变成耳朵、眼睛和嘴，最后得出“猫”这个答案？

博士预告了明早的小测验。范围是《神经网络如何“看”我们》的四个步骤，正式题 4 道，加分题 1 道。
不擅长数字的实习生西娅和说不清“为什么”的实习生茉雅，与助手 Haru 一起备考。
出题委员博士（原理与陷阱）、果蝇研究员（生物的眼睛对比）、算盘宝（直接计算）给出出题指南，未公开的伙伴 X1~X3 搬运教具（像素网格板、滤波卡、池化筛、部件贴纸）推进进程。

- 网站：https://adminmrobo.github.io/neural_see_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/neural_see_lab
- 领域：人工智能（计算机视觉 · 卷积神经网络）
- 参考视频：用户提供的短视频《HOW A NEURAL NET SEES · PART 8》（约 20 秒，未标注制作者）的四步流程。图、数字、代码和台词均由本实验室重新制作。

作者 · 安相善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（单页 · `index.html`）

| 目录 | 内容 | 实验工具 |
|---|---|---|
| 致初次到访者 · 出题指南 · 全局概览 | 三句话总结、三位出题委员的出题方向、两位实习生的弱点与 Haru 的处方、题目与步骤对照表 | — |
| 1 照片是数字网格（测验第 1 题） | 每个像素一个深浅数字，16×16 = 256 个 | 像素网格板（点击像素即可修改） |
| 2 3×3 滤波器扫过 196 个位置（测验第 2 题） | 相乘再相加，符号表示方向，大小表示强度 | 滤波器扫描（滤波卡 4 张，播放·逐格移动） |
| 3 ReLU 与池化（测验第 3 题） | 负数变 0，每 2×2 取最大值，14×14 → 7×7 | ReLU 开关·池化筛（最大值 vs 平均值） |
| 4 深层从部件到整体（测验第 4 题） | 视野范围 3 → 18，看的是位置而不只是零件个数 | 视野范围条 · 部件判定（被打乱的猫） |
| 对决 | 猫平移 1 个像素：池化后的图 vs 未池化的图 | 选择移动方向 |
| 正式测验 | 4 道小测验 + 加分题，输入即评分（不保存），逐题解析与应回到的步骤 | — |
| 总结 · 结语 · 知识索引 · 文献包 | 考前一晚的小结，类比的局限，下一步学习（反向传播） | 索引搜索，下载本体·文献 |

## 关键数字（复现 `code/analysis.py`）

| 内容 | 数值 |
|---|---|
| 16×16 图的数字 / 3×3 滤波器停留的位置 | 256 个 / 196 个位置（14×14） |
| 手算示例（竖向边界滤波器） | 位置 15 号 +2.5，位置 71 号 −3.0（方向相反的边界） |
| 猫的竖向边界图：正值 / 负值 | 59 处 / 59 处 |
| 猫平移 1 个像素后的图相似度（右 · 下） | 池化 83.4% · 83.8% / 不池化 64.4% · 49.5% |
| 猫平移 2 个像素（右） | 池化 64.3% / 不池化 37.1% |
| 视野范围（1 层滤波器 → 3 层滤波器） | 3 → 4 → 8 → 10 → 18 |
| 部件判定（找到的部件 · 数量判定 · 位置判定） | 猫 5·○·○ / 被打乱的猫 5·○·× / 房子 3·×·× / 杯子 1·×·× |

## 数据与数字显示原则

- 四张图（猫、房子、杯子、被打乱的猫）为 16×16，深浅取 0·0.5·1，仅供说明。
- 四个滤波器是人工设定的索贝尔滤波器（竖向、横向）及其反向。真实神经网络的滤波器有数十到数百个，由学习决定。
- 部件检测器是从猫的池化图中截取耳朵、眼睛、嘴的位置制作的范例；“找到”阈值 80% 与判定规则（数量 4 个以上 / 耳→眼→嘴的顺序与左右排布）也是人工设定，仅供说明。
- 页面中的所有实验都由 `build/nsee.js` 在浏览器中直接计算，同样的计算由 `code/analysis.py` 输出到 `data/results.json`。`build/check_numbers.js` 会核对两者是否一致。

## 文件夹

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

角色插画取自 `adminmrobo/ahnboat_lab_explainer` 的角色包（`packs/character/character_pack`）。如果你已下载到其他位置，请通过 `LAB_PACK` 环境变量告知路径。

角色（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# ニューラルネットワークが見る仕組みラボ — ニューラルネットは猫をどう「見る」のか (neural_see_lab)

> 一枚の写真が数字になり、線になり、耳・目・口になって、「猫」という答えが出てくるまでに何が起きているのか？

博士が明朝の小テストを予告しました。範囲は「ニューラルネットワークが私たちを『見る』仕組み」の4段階、本問4問とボーナス1問。
数字が苦手なインターンのシアと、「なぜ」を言葉にしにくいインターンのモアが、助手のハルと一緒に準備します。
出題委員の博士（原理と落とし穴）・ショウジョウバエ研究員（生き物の目との比較）・アバボット（直接計算）が出題ガイドを出し、未公開の仲間X1〜X3が教材（ピクセルの格子板・フィルターカード・プーリングのふるい・部品シール）を運んで進行を助けます。

- サイト：https://adminmrobo.github.io/neural_see_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/neural_see_lab
- 分野：人工知能（コンピュータビジョン · 畳み込みニューラルネットワーク）
- 参考動画：利用者が提供した短い動画「HOW A NEURAL NET SEES · PART 8」（約20秒、制作者表記なし）の4段階の流れ。図・数字・コード・台詞はこのラボが新たに作りました。

文 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（1ページ · `index.html`）

| 目次 | 内容 | 実験ツール |
|---|---|---|
| はじめての方へ · 出題ガイド · 全体像 | 3行要約、出題委員3人の出題の方向、2人のインターンの弱点とハルの処方、問い ↔ 段階の対応表 | — |
| 1 写真は数字の格子 (試験1番) | ピクセルごとに濃さの数字が1つ、16×16 = 256個 | ピクセルの格子板（ピクセルを押して変える） |
| 2 3×3フィルターが196か所を走査する (試験2番) | 掛けて足す、符号は方向・大きさは強さ | フィルターの走査（フィルターカード4枚、再生・1マスずつ） |
| 3 ReLUとプーリング (試験3番) | 負の数は0、2×2ごとに最大値、14×14 → 7×7 | ReLUのスイッチ・プーリングのふるい（最大値 vs 平均） |
| 4 深い層が部品・全体へ (試験4番) | 見る範囲 3 → 18、部品の個数ではなく場所まで | 見る範囲のバー · 部品の判定（ばらばらの猫） |
| 対決 | 1ピクセルずらした猫：プーリングしたマップ vs プーリングなしのマップ | ずらす方向を選ぶ |
| 本番の試験 | 小テスト4問＋ボーナス、入力して採点（保存なし）、問題ごとの解説と戻る段階 | — |
| まとめ · エンディング · 知識索引 · パッケージ | 試験前夜の1枚、たとえの限界、次の勉強（誤差逆伝播法） | 索引の検索、オントロジー・書誌のダウンロード |

## 主な数字（`code/analysis.py` で再現）

| 何 | 値 |
|---|---|
| 16×16の絵の数字 / 3×3フィルターが止まる場所 | 256個 / 196か所 (14×14) |
| 手計算の例（縦の境界フィルター） | 位置15番 +2.5、位置71番 −3.0（反対向きの境界） |
| 猫の縦の境界マップ：正の数 / 負の数 | 59か所 / 59か所 |
| 1ピクセルずらした猫のマップの類似（右 · 下） | プーリングあり 83.4% · 83.8% / プーリングなし 64.4% · 49.5% |
| 2ピクセルずらした猫（右） | プーリングあり 64.3% / プーリングなし 37.1% |
| 見る範囲（1層のフィルター → 3層のフィルター） | 3 → 4 → 8 → 10 → 18 |
| 部品の判定（見つけた部品 · 個数の判定 · 場所の判定） | 猫 5·○·○ / ばらばらの猫 5·○·× / 家 3·×·× / カップ 1·×·× |

## データと数字の表示の原則

- 4枚の絵（猫・家・カップ・ばらばらの猫）は16×16で、濃さ0・0.5・1で作った説明用です。
- フィルター4枚は、人が決めたソーベルフィルター（縦・横）とその反対向きです。実際のニューラルネットワークのフィルターは数十〜数百枚あり、学習で決まります。
- 部品検出器は猫のプーリングマップから耳・目・口の場所を切り出して作った見本で、「見つけた」しきい値80%や判定ルール（個数4つ以上 / 耳 → 目 → 口の順と左右の配置）も説明用に人が決めたものです。
- ページ内のすべての実験は `build/nsee.js` がブラウザで直接計算し、同じ計算を `code/analysis.py` が `data/results.json` に残します。`build/check_numbers.js` が両者が一致するか照合します。

## フォルダ

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

キャラクター画像は `adminmrobo/ahnboat_lab_explainer` のキャラクターパック（`packs/character/character_pack`）から取り込みます。別の場所に保存してある場合は、`LAB_PACK` 環境変数でパスを教えてください。

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）の名前・設定・画像の著作権は アン・サンソン にあり、許可なく使用できません。

---

<a id="uz"></a>

# Neyron tarmoq qanday ko'radi laboratoriyasi — neyron tarmoq mushukni qanday "ko'radi" (neural_see_lab)

> Bir suratning raqamlarga aylanib, chiziqqa, quloq-ko'z-og'izga aylanib, "mushuk" javobi chiqquncha nima bo'ladi?

Doktor ertaga ertalab qisqa test e'lon qildi. Mavzu — "Neyron tarmoq bizni qanday "ko'radi"" to'rt bosqichi; asosiy savollar 4 ta, bonus 1 ta.
Raqamlarga zaif stajyor 1 Sia va "nima uchun"ni so'zlab bera olmaydigan stajyor 2 Moa yordamchi Haru bilan birga tayyorlanadi.
Tuzuvchilar doktor (tamoyil va tuzoqlar), meva pashshasi tadqiqotchisi (ko'z va qiyoslash), hisobchi-bot (to'g'ridan-to'g'ri hisob) tavsiyalar beradi, oshkor etilmagan X1–X3 o'quv vositalarini (piksel panjarasi, filtr kartalari, pooling elagi, qism yopishtiruvchilar) olib keladi.

- Sayt: https://adminmrobo.github.io/neural_see_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/neural_see_lab
- Soha: Sun'iy intellekt (kompyuter ko'rishi · konvolyutsion neyron tarmoqlar)
- Yo'riqnoma videosi: foydalanuvchi bergan qisqa video "HOW A NEURAL NET SEES · PART 8" (taxminan 20 soniya, muallif ko'rsatilmagan) dagi 4 bosqichli oqim. Rasmlar, raqamlar, kod va replikalar bu laboratoriya tomonidan yangidan yaratilgan.

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko'riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banneridan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Tez ochish |
|---|---|---|
| 한국어 | `index.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (bitta sahifa · `index.html`)

| Mundarija | Mazmun | Tajriba vositalari |
|---|---|---|
| Birinchi marta kelganlar uchun · test tuzish yo'riqnomasi · umumiy manzara | 3 qatorli xulosa, uchta tuzuvchining yo'nalishi, ikki stajyorning zaif tomoni va Haruning tavsiyasi, savol ↔ bosqich jadvali | — |
| 1 Surat — raqamlar panjarasi (test 1-savol) | Har pikselga bitta tiniqlik raqami, 16×16 = 256 ta | Piksel panjarasi (pikselni bosib o'zgartirish) |
| 2 3×3 filtr 196 joyni aylanib chiqadi (test 2-savol) | Ko'paytirib qo'shish, ishora — yo'nalish, kattalik — kuch | Filtrni aylantirish (4 ta filtr kartasi, ijro etish · katakma-katak) |
| 3 ReLU va pooling (test 3-savol) | Manfiy — 0, har 2×2 dan maksimal, 14×14 → 7×7 | ReLU kaliti · pooling elagi (maksimal va o'rtacha) |
| 4 Chuqur qatlam qismlardan butungacha (test 4-savol) | Ko'rish doirasi 3 → 18, qismlar soni emas, joylashuvi ham muhim | Ko'rish doirasi tayoqchasi · qism tekshiruvi (aralashgan mushuk) |
| Bellashuv | 1 piksel siljigan mushuk: pooling bilan xarita va pooling-siz xarita | Siljish yo'nalishini tanlang |
| Asosiy test | Test 4 savol + bonus, javobni kiritib baholash (saqlanmaydi), har savol bo'yicha izoh va qaytish bosqichi | — |
| Xulosa · xotima · bilimlar indeksi · to'plam | Imtihon oldidan bir varaq, tasvirning chegarasi, keyingi o'quv (teskari tarqalish) | Indeksni qidirish, ontologiya va bibliografiyani yuklab olish |

## Asosiy raqamlar (`code/analysis.py` bilan qayta hisoblanadi)

| Nima | Qiymat |
|---|---|
| 16×16 rasm raqamlari / 3×3 filtr to'xtaydigan joylar | 256 ta / 196 joy (14×14) |
| Qo'lda hisob (vertikal chegara filtri) | 15-joy +2,5, 71-joy −3,0 (teskari yo'nalishdagi chegara) |
| Mushuk vertikal chegara xaritasi: musbat / manfiy | 59 joy / 59 joy |
| 1 piksel siljigan mushukning xarita o'xshashligi (o'ngga · pastga) | Pooling bilan 83,4% · 83,8% / pooling-siz 64,4% · 49,5% |
| 2 piksel siljigan mushuk (o'ngga) | Pooling bilan 64,3% / pooling-siz 37,1% |
| Ko'rish doirasi (1-qatlam filtri → 3-qatlam filtri) | 3 → 4 → 8 → 10 → 18 |
| Qism tekshiruvi (topilgan qismlar · soni bo'yicha · joylashuv bo'yicha) | Mushuk 5·○·○ / aralashgan mushuk 5·○·× / uy 3·×·× / piyola 1·×·× |

## Ma'lumot va raqamlarni ko'rsatish tamoyili

- To'rtta rasm (mushuk, uy, piyola, aralashgan mushuk) 16×16, qoramtirligi 0·0,5·1 bilan tushuntirish uchun yasalgan.
- To'rtta filtr odam tanlagan Sobel filtri (vertikal, gorizontal) va ularning teskari yo'nalishidir. Haqiqiy neyron tarmoqdagi filtrlar o'nlab-yuzlab bo'ladi va o'rganish orqali aniqlanadi.
- Qism detektori mushukning pooling xaritasidan quloq, ko'z, og'iz joylarini ajratib olingan namunadir; "topildi" chegarasi 80% va tekshiruv qoidalari (qismlar soni 4 tadan ko'p / quloq → ko'z → og'iz tartibi va chap-o'ng joylashuvi) ham tushuntirish uchun odam tomonidan belgilangan.
- Sahifadagi barcha tajribalar `build/nsee.js` orqali brauzerda to'g'ridan-to'g'ri hisoblanadi, xuddi shu hisob `code/analysis.py` orqali `data/results.json` ga yoziladi. `build/check_numbers.js` ikkalasi bir xil ekanini tekshiradi.

## Papka

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Personaj rasmlari `adminmrobo/ahnboat_lab_explainer` dagi personaj to'plamidan (`packs/character/character_pack`) olinadi. Boshqa joyga yuklab olgan bo'lsangiz, yo'lni `LAB_PACK` muhit o'zgaruvchisi orqali ko'rsating.

Personajlarning (Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi, hisobchi-bot, stajyor Sia, stajyor Moa, X1–X3) ismlari, sozlamalari va rasm mualliflik huquqi Ahn Sangsunga tegishli, ruxsatsiz foydalanib bo'lmaydi.

---

<a id="ru"></a>

# Лаборатория «Как нейросеть видит» — как нейросеть «видит» кошку (neural_see_lab)

> Как из одной фотографии получаются числа, линии, уши, глаза и рот и в конце — ответ «кошка»?

Доктор объявил завтрашнюю контрольную. Тема — «Как нейросеть нас „видит“», четыре основных вопроса и один бонус.
Стажёрка Сия, которой трудно даются числа, и стажёрка Моа, которой сложно объяснить «почему», готовятся вместе с ассистенткой Хару.
Составители вопросов — доктор (принципы и ловушки), исследователь-дрозофила (сравнение с глазами живых существ) и АбаБот (прямые вычисления) — дают методические указания, а секретные помощники X1–X3 переносят учебные материалы (сетка пикселей, карточки фильтров, сито пулинга, наклейки с деталями) и помогают ходу занятия.

- Сайт: https://adminmrobo.github.io/neural_see_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/neural_see_lab
- Область: искусственный интеллект (компьютерное зрение · сверточные нейронные сети)
- Видео-источник: короткий ролик «HOW A NEURAL NET SEES · PART 8» (около 20 секунд, автор не указан), предоставленный пользователем, — поток из четырёх этапов. Картинки, числа, код и реплики созданы этой лабораторией заново.

Текст · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Серия доступна в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (одна страница · `index.html`)

| Содержание | Содержание | Экспериментальные инструменты |
|---|---|---|
| Для тех, кто пришёл впервые · руководство для составителя · общая картина | Три строки резюме, направления трёх составителей, слабые места двух стажёров и рецепт Хару, таблица соответствия вопросов и этапов | — |
| 1 Фото — сетка чисел (вопрос 1) | Для каждого пикселя одно число тёмности, 16×16 = 256 штук | Сетка пикселей (нажмите на пиксель, чтобы изменить) |
| 2 Фильтр 3×3 обходит 196 позиций (вопрос 2) | Перемножить и сложить, знак — направление, величина — сила | Обход фильтром (4 карточки фильтров, воспроизведение и шаг по одному пикселю) |
| 3 ReLU и пулинг (вопрос 3) | Отрицательные значения становятся 0, в каждом блоке 2×2 — максимум, 14×14 → 7×7 | Переключатель ReLU · сито пулинга (максимум и среднее) |
| 4 Глубокие слои — детали и целое (вопрос 4) | Поле зрения 3 → 18, важно не количество деталей, а их расположение | Полоса поля зрения · классификация деталей (перемешанная кошка) |
| Соревнование | Кошка, сдвинутая на 1 пиксель: карта с пулингом против карты без пулинга | Выберите направление сдвига |
| Контрольная работа | 4 вопроса и бонус, проверка введённых ответов (не сохраняется), подробные разборы по каждому вопросу и шаг, к которому нужно вернуться | — |
| Итоги · заключение · указатель знаний · пакет | Шпаргалка на вечер перед контрольной, границы аналогии, следующая тема (обратное распространение ошибки) | Поиск по указателю, загрузка онтологии и библиографии |

## Ключевые числа (воспроизводятся `code/analysis.py`)

| Что | Значение |
|---|---|
| Числа в картинке 16×16 / позиции остановки фильтра 3×3 | 256 / 196 позиций (14×14) |
| Пример ручного расчёта (фильтр вертикальных границ) | Позиция 15: +2.5, позиция 71: −3.0 (граница противоположного направления) |
| Карта вертикальных границ кошки: положительные / отрицательные | 59 / 59 позиций |
| Сходство карты кошки, сдвинутой на 1 пиксель (вправо · вниз) | С пулингом 83.4% · 83.8% / без пулинга 64.4% · 49.5% |
| Кошка, сдвинутая на 2 пикселя (вправо) | С пулингом 64.3% / без пулинга 37.1% |
| Поле зрения (фильтр 1-го слоя → фильтр 3-го слоя) | 3 → 4 → 8 → 10 → 18 |
| Классификация деталей (найденные детали · подсчёт · проверка расположения) | Кошка 5·○·○ / перемешанная кошка 5·○·× / дом 3·×·× / чашка 1·×·× |

## Принцип данных и чисел

- Четыре картинки (кошка, дом, чашка, перемешанная кошка) размером 16×16 с тёмностью 0, 0.5 и 1 созданы для объяснения.
- Четыре фильтра — это фильтры Собеля, выбранные человеком (вертикальный и горизонтальный) и их противоположные варианты. У настоящих нейросетей фильтров десятки–сотни, и они подбираются обучением.
- Детектор деталей — учебный образец, вырезанный из карты пулинга кошки по местам ушей, глаз и рта. Порог «найдено» 80% и правила классификации (4 и более деталей / порядок ухо → глаз → рот и их расположение слева направо) также заданы человеком для объяснения.
- Все эксперименты страницы считает `build/nsee.js` прямо в браузере, а тот же расчёт в `code/analysis.py` сохраняет в `data/results.json`. `build/check_numbers.js` сверяет, что результаты совпадают.

## Папка

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Как пересобрать

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Картинки персонажей берутся из набора персонажей репозитория `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). Если вы скачали его в другое место, укажите путь переменной окружения `LAB_PACK`.

Имена, описания и изображения персонажей (доктор, ассистентка Хару, исследователь-дрозофила, АбаБот, стажёрка Сия, стажёрка Моа, X1–X3) принадлежат Ан Сансуну; без разрешения их использование запрещено.

---

<a id="vi"></a>

# Phòng thí nghiệm Mạng nơ-ron nhìn thế nào — Mạng nơ-ron "nhìn" con mèo ra sao (neural_see_lab)

> Một bức ảnh biến thành các con số, rồi thành đường nét, rồi thành tai·mắt·miệng, và cuối cùng ra đáp án "mèo" — chuyện gì xảy ra ở giữa?

Tiến sĩ đã báo bài kiểm tra ngắn sáng mai. Phạm vi là bốn bước của "cách mạng nơ-ron nhìn chúng ta", gồm 4 câu chính và 1 điểm thưởng.
Trợ lý tập sự Sia dễ vấp với số và Moa khó nói được "vì sao" bằng lời, cùng trợ lý Haru chuẩn bị bài.
Các người ra đề Tiến sĩ (nguyên lý và bẫy), Ruồi giấm (so với mắt sinh học) và AbaBot (tự tính toán) đưa hướng dẫn ra đề; các nhân vật bí mật X1–X3 mang đồ dùng (lưới điểm ảnh, thẻ bộ lọc, rây gộp, nhãn bộ phận) và hỗ trợ tiến trình.

- Trang web: https://adminmrobo.github.io/neural_see_lab/index.vi.html
- Kho lưu trữ: https://github.com/adminmrobo/neural_see_lab
- Lĩnh vực: Trí tuệ nhân tạo (thị giác máy tính · mạng nơ-ron tích chập)
- Video tham khảo: luồng 4 bước của video ngắn do người dùng cung cấp "HOW A NEURAL NET SEES · PART 8" (khoảng 20 giây, không ghi tác giả). Hình, số, mã và lời thoại do phòng thí nghiệm này tạo mới.

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 Chọn ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào sau địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (một trang · `index.html`)

| Mục lục | Nội dung | Công cụ thí nghiệm |
|---|---|---|
| Gửi người mới · hướng dẫn ra đề · bức tranh lớn | Tóm tắt 3 dòng, hướng ra đề của ba người ra đề, điểm yếu của hai trợ lý tập sự và cách xử lý của Haru, bảng đối chiếu câu hỏi ↔ bước | — |
| 1 Ảnh là lưới số (câu 1) | Mỗi điểm ảnh một số đậm nhạt, 16×16 = 256 | Lưới điểm ảnh (bấm điểm để đổi) |
| 2 Bộ lọc 3×3 quét 196 vị trí (câu 2) | Nhân rồi cộng, dấu là hướng·độ lớn là cường độ | Quét bộ lọc (4 thẻ bộ lọc, phát·từng ô một) |
| 3 ReLU và gộp (câu 3) | Số âm thành 0, mỗi ô 2×2 lấy cực đại, 14×14 → 7×7 | Công tắc ReLU · rây gộp (cực đại vs trung bình) |
| 4 Lớp sâu thành bộ phận·tổng thể (câu 4) | Vùng nhìn 3 → 18, xét vị trí chứ không chỉ số lượng bộ phận | Thanh vùng nhìn · phân loại bộ phận (mèo bị xáo trộn) |
| Đối đầu | Mèo dịch 1 điểm ảnh: bản đồ có gộp vs bản đồ không gộp | Chọn hướng dịch |
| Bài kiểm tra | 4 câu chính + điểm thưởng, chấm điểm nhập tay (không lưu), giải thích từng câu và bước cần quay lại | — |
| Tổng kết · lời kết · chỉ mục tri thức · gói | Một trang ghi chú đêm trước kỳ thi, giới hạn của phép ví von, bài học kế tiếp (lan truyền ngược) | Tìm trong chỉ mục, tải gói ontology·thư mục |

## Số liệu chính (tái tạo bằng `code/analysis.py`)

| Gì | Giá trị |
|---|---|
| Số của ảnh 16×16 / vị trí dừng của bộ lọc 3×3 | 256 số / 196 vị trí (14×14) |
| Ví dụ tính tay (bộ lọc biên dọc) | Vị trí 15 +2,5, vị trí 71 −3,0 (biên ngược hướng) |
| Bản đồ biên dọc của mèo: dương / âm | 59 vị trí / 59 vị trí |
| Độ tương đồng bản đồ của mèo dịch 1 điểm ảnh (phải · dưới) | Có gộp 83,4% · 83,8% / Không gộp 64,4% · 49,5% |
| Mèo dịch 2 điểm ảnh (phải) | Có gộp 64,3% / Không gộp 37,1% |
| Vùng nhìn (bộ lọc lớp 1 → bộ lọc lớp 3) | 3 → 4 → 8 → 10 → 18 |
| Phân loại bộ phận (bộ phận tìm được · phán theo số lượng · phán theo vị trí) | Mèo 5·○·○ / Mèo bị xáo trộn 5·○·× / Nhà 3·×·× / Cốc 1·×·× |

## Nguyên tắc dữ liệu và hiển thị số

- Bốn ảnh (mèo·nhà·cốc·mèo bị xáo trộn) có kích thước 16×16, độ đậm 0·0,5·1, chỉ dùng để giải thích.
- Bốn bộ lọc là bộ lọc Sobel do người chọn (dọc·ngang) và các bản đảo ngược. Bộ lọc của mạng nơ-ron thực tế có hàng chục đến hàng trăm cái và được xác định khi học.
- Bộ dò bộ phận là mẫu cắt các vị trí tai·mắt·miệng từ bản đồ gộp của mèo, ngưỡng "tìm thấy" 80% và quy tắc phán (số lượng từ 4 trở lên / thứ tự tai → mắt → miệng và bố cục trái phải) cũng do người đặt để giải thích.
- Mọi thí nghiệm trên trang đều được `build/nsee.js` tính trực tiếp trên trình duyệt, còn `code/analysis.py` tính lại cùng phép tính và ghi vào `data/results.json`. `build/check_numbers.js` kiểm tra hai bên có khớp nhau không.

## Thư mục

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Cách dựng lại

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Hình nhân vật được lấy từ bộ nhân vật (`packs/character/character_pack`) của `adminmrobo/ahnboat_lab_explainer`. Nếu bạn đã tải về nơi khác, hãy chỉ đường dẫn bằng biến môi trường `LAB_PACK`.

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ, trợ lý Haru, Ruồi giấm, AbaBot, trợ lý tập sự Sia, Moa và X1–X3) thuộc về Ahn Sangsun và không được sử dụng khi chưa được cho phép.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 神经网络如何看 实验室 — 神经网络究竟如何“看”猫 (neural_see_lab)

> 一张照片如何变成数字，再变成线条，又变成耳朵、眼睛和嘴，最后得出“猫”这个答案？

博士预告了明早的小测验。范围是《神经网络如何“看”我们》的四个步骤，正式题 4 道，加分题 1 道。
不擅长数字的实习生西娅和说不清“为什么”的实习生茉雅，与助手 Haru 一起备考。
出题委员博士（原理与陷阱）、果蝇研究员（生物的眼睛对比）、算盘宝（直接计算）给出出题指南，未公开的伙伴 X1~X3 搬运教具（像素网格板、滤波卡、池化筛、部件贴纸）推进进程。

- 网站：https://adminmrobo.github.io/neural_see_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/neural_see_lab
- 领域：人工智能（计算机视觉 · 卷积神经网络）
- 参考视频：用户提供的短视频《HOW A NEURAL NET SEES · PART 8》（约 20 秒，未标注制作者）的四步流程。图、数字、代码和台词均由本实验室重新制作。

作者 · 安相善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（单页 · `index.html`）

| 目录 | 内容 | 实验工具 |
|---|---|---|
| 致初次到访者 · 出题指南 · 全局概览 | 三句话总结、三位出题委员的出题方向、两位实习生的弱点与 Haru 的处方、题目与步骤对照表 | — |
| 1 照片是数字网格（测验第 1 题） | 每个像素一个深浅数字，16×16 = 256 个 | 像素网格板（点击像素即可修改） |
| 2 3×3 滤波器扫过 196 个位置（测验第 2 题） | 相乘再相加，符号表示方向，大小表示强度 | 滤波器扫描（滤波卡 4 张，播放·逐格移动） |
| 3 ReLU 与池化（测验第 3 题） | 负数变 0，每 2×2 取最大值，14×14 → 7×7 | ReLU 开关·池化筛（最大值 vs 平均值） |
| 4 深层从部件到整体（测验第 4 题） | 视野范围 3 → 18，看的是位置而不只是零件个数 | 视野范围条 · 部件判定（被打乱的猫） |
| 对决 | 猫平移 1 个像素：池化后的图 vs 未池化的图 | 选择移动方向 |
| 正式测验 | 4 道小测验 + 加分题，输入即评分（不保存），逐题解析与应回到的步骤 | — |
| 总结 · 结语 · 知识索引 · 文献包 | 考前一晚的小结，类比的局限，下一步学习（反向传播） | 索引搜索，下载本体·文献 |

## 关键数字（复现 `code/analysis.py`）

| 内容 | 数值 |
|---|---|
| 16×16 图的数字 / 3×3 滤波器停留的位置 | 256 个 / 196 个位置（14×14） |
| 手算示例（竖向边界滤波器） | 位置 15 号 +2.5，位置 71 号 −3.0（方向相反的边界） |
| 猫的竖向边界图：正值 / 负值 | 59 处 / 59 处 |
| 猫平移 1 个像素后的图相似度（右 · 下） | 池化 83.4% · 83.8% / 不池化 64.4% · 49.5% |
| 猫平移 2 个像素（右） | 池化 64.3% / 不池化 37.1% |
| 视野范围（1 层滤波器 → 3 层滤波器） | 3 → 4 → 8 → 10 → 18 |
| 部件判定（找到的部件 · 数量判定 · 位置判定） | 猫 5·○·○ / 被打乱的猫 5·○·× / 房子 3·×·× / 杯子 1·×·× |

## 数据与数字显示原则

- 四张图（猫、房子、杯子、被打乱的猫）为 16×16，深浅取 0·0.5·1，仅供说明。
- 四个滤波器是人工设定的索贝尔滤波器（竖向、横向）及其反向。真实神经网络的滤波器有数十到数百个，由学习决定。
- 部件检测器是从猫的池化图中截取耳朵、眼睛、嘴的位置制作的范例；“找到”阈值 80% 与判定规则（数量 4 个以上 / 耳→眼→嘴的顺序与左右排布）也是人工设定，仅供说明。
- 页面中的所有实验都由 `build/nsee.js` 在浏览器中直接计算，同样的计算由 `code/analysis.py` 输出到 `data/results.json`。`build/check_numbers.js` 会核对两者是否一致。

## 文件夹

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

角色插画取自 `adminmrobo/ahnboat_lab_explainer` 的角色包（`packs/character/character_pack`）。如果你已下载到其他位置，请通过 `LAB_PACK` 环境变量告知路径。

角色（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安相善所有，未经许可不得使用。

---

<a id="en"></a>

# Neural Vision Lab — How a neural network "sees" a cat (neural_see_lab)

> How does one photo become numbers, then lines, then ears, eyes, and mouth, until it outputs the answer "cat"?

The Doctor has announced a pop quiz for tomorrow morning. The scope is the four stages of "How neural networks see us." Four main questions, plus one bonus.
Intern 1 Sia, who struggles with numbers, and Intern 2 Moa, who finds it hard to explain "why" in words, prepare with the assistant Haru.
The question writers, the Doctor (principles and traps), the Fruit Fly Researcher (comparison with living eyes), and AbaBot (direct calculation), provide the question guide, while the unreleased team members X1–X3 carry the teaching aids (pixel grid, filter cards, pooling sieve, part stickers) and help the session along.

- Site: https://adminmrobo.github.io/neural_see_lab/index.en.html
- Repository: https://github.com/adminmrobo/neural_see_lab
- Field: Artificial intelligence (computer vision · convolutional neural networks)
- Reference video: the four-stage flow of a short video you provided, "HOW A NEURAL NET SEES · PART 8" (about 20 seconds, no creator credit). The pictures, numbers, code, and dialogue were newly made by this lab.

Text · Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is a supported one, it switches you to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open directly in that language.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (one page · `index.html`)

| Contents | Content | Experiment tools |
|---|---|---|
| For first-time visitors · question guide · the big picture | Three-line summary, the question-writing direction of the three question writers, the two interns' weak spots with Haru's prescription, and the step-by-question correspondence table | — |
| 1 A photo is a grid of numbers (quiz question 1) | One darkness number per pixel, 16×16 = 256 numbers | Pixel grid (click pixels to change them) |
| 2 A 3×3 filter scans 196 positions (quiz question 2) | Multiply and add; the sign is direction, the size is strength | Filter scan (4 filter cards, play or one step at a time) |
| 3 ReLU and pooling (quiz question 3) | Negatives become 0; the maximum of each 2×2 block; 14×14 → 7×7 | ReLU switch · pooling sieve (max vs average) |
| 4 Deeper layers see parts, then the whole (quiz question 4) | Field of view 3 → 18; it's the position, not just the number of parts | Field-of-view bar · part judging (scrambled cat) |
| Showdown | A cat shifted by one pixel: pooled map vs unpooled map | Choose the direction to shift |
| Pop quiz | 4 quiz questions + bonus, answers entered and graded (not saved), per-question explanations and the step to revisit | — |
| Summary · outro · knowledge index · package | One sheet for the night before the test, the limits of the analogy, and what to study next (backpropagation) | Index search, download ontology and bibliography |

## Key numbers (reproduced by `code/analysis.py`)

| Item | Value |
|---|---|
| Numbers in the 16×16 picture / positions where the 3×3 filter stops | 256 / 196 positions (14×14) |
| Hand calculation example (vertical edge filter) | Position 15 +2.5, position 71 −3.0 (edges in opposite directions) |
| Vertical edge map of the cat: positive / negative | 59 positions / 59 positions |
| Map similarity for the cat shifted by one pixel (right · down) | With pooling 83.4% · 83.8% / without pooling 64.4% · 49.5% |
| Cat shifted by two pixels (right) | With pooling 64.3% / without pooling 37.1% |
| Field of view (1st-layer filter → 3rd-layer filter) | 3 → 4 → 8 → 10 → 18 |
| Part judging (parts found · count judgment · position judgment) | Cat 5·○·○ / scrambled cat 5·○·× / house 3·×·× / cup 1·×·× |

## Data and number display principles

- The four pictures (cat, house, cup, scrambled cat) are 16×16 illustrative drawings made with darkness values of 0, 0.5, and 1.
- The four filters are the Sobel filters chosen by a person (vertical and horizontal) and their opposites. Real neural network filters number in the dozens to hundreds and are set through learning.
- The part detectors are models made by cutting out the ear, eye, and mouth positions from the cat's pooled map. The 80% "found" threshold and the judging rules (4 or more parts / order ear → eye → mouth and left-right placement) are also chosen by a person for illustration.
- Every experiment on the page is computed directly in the browser by `build/nsee.js`, and the same calculation is recorded to `data/results.json` by `code/analysis.py`. `build/check_numbers.js` checks that the two match.

## Folder

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Rebuild

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Character art is taken from the character pack in `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). If you have downloaded it elsewhere, tell me the path via the `LAB_PACK` environment variable.

The names, settings, and artwork copyright of the characters (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, and X1–X3) belong to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 神经网络如何看 实验室 — 神经网络究竟如何“看”猫 (neural_see_lab)

> 一张照片如何变成数字，再变成线条，又变成耳朵、眼睛和嘴，最后得出“猫”这个答案？

博士预告了明早的小测验。范围是《神经网络如何“看”我们》的四个步骤，正式题 4 道，加分题 1 道。
不擅长数字的实习生西娅和说不清“为什么”的实习生茉雅，与助手 Haru 一起备考。
出题委员博士（原理与陷阱）、果蝇研究员（生物的眼睛对比）、算盘宝（直接计算）给出出题指南，未公开的伙伴 X1~X3 搬运教具（像素网格板、滤波卡、池化筛、部件贴纸）推进进程。

- 网站：https://adminmrobo.github.io/neural_see_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/neural_see_lab
- 领域：人工智能（计算机视觉 · 卷积神经网络）
- 参考视频：用户提供的短视频《HOW A NEURAL NET SEES · PART 8》（约 20 秒，未标注制作者）的四步流程。图、数字、代码和台词均由本实验室重新制作。

作者 · 安相善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（单页 · `index.html`）

| 目录 | 内容 | 实验工具 |
|---|---|---|
| 致初次到访者 · 出题指南 · 全局概览 | 三句话总结、三位出题委员的出题方向、两位实习生的弱点与 Haru 的处方、题目与步骤对照表 | — |
| 1 照片是数字网格（测验第 1 题） | 每个像素一个深浅数字，16×16 = 256 个 | 像素网格板（点击像素即可修改） |
| 2 3×3 滤波器扫过 196 个位置（测验第 2 题） | 相乘再相加，符号表示方向，大小表示强度 | 滤波器扫描（滤波卡 4 张，播放·逐格移动） |
| 3 ReLU 与池化（测验第 3 题） | 负数变 0，每 2×2 取最大值，14×14 → 7×7 | ReLU 开关·池化筛（最大值 vs 平均值） |
| 4 深层从部件到整体（测验第 4 题） | 视野范围 3 → 18，看的是位置而不只是零件个数 | 视野范围条 · 部件判定（被打乱的猫） |
| 对决 | 猫平移 1 个像素：池化后的图 vs 未池化的图 | 选择移动方向 |
| 正式测验 | 4 道小测验 + 加分题，输入即评分（不保存），逐题解析与应回到的步骤 | — |
| 总结 · 结语 · 知识索引 · 文献包 | 考前一晚的小结，类比的局限，下一步学习（反向传播） | 索引搜索，下载本体·文献 |

## 关键数字（复现 `code/analysis.py`）

| 内容 | 数值 |
|---|---|
| 16×16 图的数字 / 3×3 滤波器停留的位置 | 256 个 / 196 个位置（14×14） |
| 手算示例（竖向边界滤波器） | 位置 15 号 +2.5，位置 71 号 −3.0（方向相反的边界） |
| 猫的竖向边界图：正值 / 负值 | 59 处 / 59 处 |
| 猫平移 1 个像素后的图相似度（右 · 下） | 池化 83.4% · 83.8% / 不池化 64.4% · 49.5% |
| 猫平移 2 个像素（右） | 池化 64.3% / 不池化 37.1% |
| 视野范围（1 层滤波器 → 3 层滤波器） | 3 → 4 → 8 → 10 → 18 |
| 部件判定（找到的部件 · 数量判定 · 位置判定） | 猫 5·○·○ / 被打乱的猫 5·○·× / 房子 3·×·× / 杯子 1·×·× |

## 数据与数字显示原则

- 四张图（猫、房子、杯子、被打乱的猫）为 16×16，深浅取 0·0.5·1，仅供说明。
- 四个滤波器是人工设定的索贝尔滤波器（竖向、横向）及其反向。真实神经网络的滤波器有数十到数百个，由学习决定。
- 部件检测器是从猫的池化图中截取耳朵、眼睛、嘴的位置制作的范例；“找到”阈值 80% 与判定规则（数量 4 个以上 / 耳→眼→嘴的顺序与左右排布）也是人工设定，仅供说明。
- 页面中的所有实验都由 `build/nsee.js` 在浏览器中直接计算，同样的计算由 `code/analysis.py` 输出到 `data/results.json`。`build/check_numbers.js` 会核对两者是否一致。

## 文件夹

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

角色插画取自 `adminmrobo/ahnboat_lab_explainer` 的角色包（`packs/character/character_pack`）。如果你已下载到其他位置，请通过 `LAB_PACK` 环境变量告知路径。

角色（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# ニューラルネットワークが見る仕組みラボ — ニューラルネットは猫をどう「見る」のか (neural_see_lab)

> 一枚の写真が数字になり、線になり、耳・目・口になって、「猫」という答えが出てくるまでに何が起きているのか？

博士が明朝の小テストを予告しました。範囲は「ニューラルネットワークが私たちを『見る』仕組み」の4段階、本問4問とボーナス1問。
数字が苦手なインターンのシアと、「なぜ」を言葉にしにくいインターンのモアが、助手のハルと一緒に準備します。
出題委員の博士（原理と落とし穴）・ショウジョウバエ研究員（生き物の目との比較）・アバボット（直接計算）が出題ガイドを出し、未公開の仲間X1〜X3が教材（ピクセルの格子板・フィルターカード・プーリングのふるい・部品シール）を運んで進行を助けます。

- サイト：https://adminmrobo.github.io/neural_see_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/neural_see_lab
- 分野：人工知能（コンピュータビジョン · 畳み込みニューラルネットワーク）
- 参考動画：利用者が提供した短い動画「HOW A NEURAL NET SEES · PART 8」（約20秒、制作者表記なし）の4段階の流れ。図・数字・コード・台詞はこのラボが新たに作りました。

文 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（1ページ · `index.html`）

| 目次 | 内容 | 実験ツール |
|---|---|---|
| はじめての方へ · 出題ガイド · 全体像 | 3行要約、出題委員3人の出題の方向、2人のインターンの弱点とハルの処方、問い ↔ 段階の対応表 | — |
| 1 写真は数字の格子 (試験1番) | ピクセルごとに濃さの数字が1つ、16×16 = 256個 | ピクセルの格子板（ピクセルを押して変える） |
| 2 3×3フィルターが196か所を走査する (試験2番) | 掛けて足す、符号は方向・大きさは強さ | フィルターの走査（フィルターカード4枚、再生・1マスずつ） |
| 3 ReLUとプーリング (試験3番) | 負の数は0、2×2ごとに最大値、14×14 → 7×7 | ReLUのスイッチ・プーリングのふるい（最大値 vs 平均） |
| 4 深い層が部品・全体へ (試験4番) | 見る範囲 3 → 18、部品の個数ではなく場所まで | 見る範囲のバー · 部品の判定（ばらばらの猫） |
| 対決 | 1ピクセルずらした猫：プーリングしたマップ vs プーリングなしのマップ | ずらす方向を選ぶ |
| 本番の試験 | 小テスト4問＋ボーナス、入力して採点（保存なし）、問題ごとの解説と戻る段階 | — |
| まとめ · エンディング · 知識索引 · パッケージ | 試験前夜の1枚、たとえの限界、次の勉強（誤差逆伝播法） | 索引の検索、オントロジー・書誌のダウンロード |

## 主な数字（`code/analysis.py` で再現）

| 何 | 値 |
|---|---|
| 16×16の絵の数字 / 3×3フィルターが止まる場所 | 256個 / 196か所 (14×14) |
| 手計算の例（縦の境界フィルター） | 位置15番 +2.5、位置71番 −3.0（反対向きの境界） |
| 猫の縦の境界マップ：正の数 / 負の数 | 59か所 / 59か所 |
| 1ピクセルずらした猫のマップの類似（右 · 下） | プーリングあり 83.4% · 83.8% / プーリングなし 64.4% · 49.5% |
| 2ピクセルずらした猫（右） | プーリングあり 64.3% / プーリングなし 37.1% |
| 見る範囲（1層のフィルター → 3層のフィルター） | 3 → 4 → 8 → 10 → 18 |
| 部品の判定（見つけた部品 · 個数の判定 · 場所の判定） | 猫 5·○·○ / ばらばらの猫 5·○·× / 家 3·×·× / カップ 1·×·× |

## データと数字の表示の原則

- 4枚の絵（猫・家・カップ・ばらばらの猫）は16×16で、濃さ0・0.5・1で作った説明用です。
- フィルター4枚は、人が決めたソーベルフィルター（縦・横）とその反対向きです。実際のニューラルネットワークのフィルターは数十〜数百枚あり、学習で決まります。
- 部品検出器は猫のプーリングマップから耳・目・口の場所を切り出して作った見本で、「見つけた」しきい値80%や判定ルール（個数4つ以上 / 耳 → 目 → 口の順と左右の配置）も説明用に人が決めたものです。
- ページ内のすべての実験は `build/nsee.js` がブラウザで直接計算し、同じ計算を `code/analysis.py` が `data/results.json` に残します。`build/check_numbers.js` が両者が一致するか照合します。

## フォルダ

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

キャラクター画像は `adminmrobo/ahnboat_lab_explainer` のキャラクターパック（`packs/character/character_pack`）から取り込みます。別の場所に保存してある場合は、`LAB_PACK` 環境変数でパスを教えてください。

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）の名前・設定・画像の著作権は アン・サンソン にあり、許可なく使用できません。

---

<a id="uz"></a>

# Neyron tarmoq qanday ko'radi laboratoriyasi — neyron tarmoq mushukni qanday "ko'radi" (neural_see_lab)

> Bir suratning raqamlarga aylanib, chiziqqa, quloq-ko'z-og'izga aylanib, "mushuk" javobi chiqquncha nima bo'ladi?

Doktor ertaga ertalab qisqa test e'lon qildi. Mavzu — "Neyron tarmoq bizni qanday "ko'radi"" to'rt bosqichi; asosiy savollar 4 ta, bonus 1 ta.
Raqamlarga zaif stajyor 1 Sia va "nima uchun"ni so'zlab bera olmaydigan stajyor 2 Moa yordamchi Haru bilan birga tayyorlanadi.
Tuzuvchilar doktor (tamoyil va tuzoqlar), meva pashshasi tadqiqotchisi (ko'z va qiyoslash), hisobchi-bot (to'g'ridan-to'g'ri hisob) tavsiyalar beradi, oshkor etilmagan X1–X3 o'quv vositalarini (piksel panjarasi, filtr kartalari, pooling elagi, qism yopishtiruvchilar) olib keladi.

- Sayt: https://adminmrobo.github.io/neural_see_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/neural_see_lab
- Soha: Sun'iy intellekt (kompyuter ko'rishi · konvolyutsion neyron tarmoqlar)
- Yo'riqnoma videosi: foydalanuvchi bergan qisqa video "HOW A NEURAL NET SEES · PART 8" (taxminan 20 soniya, muallif ko'rsatilmagan) dagi 4 bosqichli oqim. Rasmlar, raqamlar, kod va replikalar bu laboratoriya tomonidan yangidan yaratilgan.

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko'riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banneridan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Tez ochish |
|---|---|---|
| 한국어 | `index.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (bitta sahifa · `index.html`)

| Mundarija | Mazmun | Tajriba vositalari |
|---|---|---|
| Birinchi marta kelganlar uchun · test tuzish yo'riqnomasi · umumiy manzara | 3 qatorli xulosa, uchta tuzuvchining yo'nalishi, ikki stajyorning zaif tomoni va Haruning tavsiyasi, savol ↔ bosqich jadvali | — |
| 1 Surat — raqamlar panjarasi (test 1-savol) | Har pikselga bitta tiniqlik raqami, 16×16 = 256 ta | Piksel panjarasi (pikselni bosib o'zgartirish) |
| 2 3×3 filtr 196 joyni aylanib chiqadi (test 2-savol) | Ko'paytirib qo'shish, ishora — yo'nalish, kattalik — kuch | Filtrni aylantirish (4 ta filtr kartasi, ijro etish · katakma-katak) |
| 3 ReLU va pooling (test 3-savol) | Manfiy — 0, har 2×2 dan maksimal, 14×14 → 7×7 | ReLU kaliti · pooling elagi (maksimal va o'rtacha) |
| 4 Chuqur qatlam qismlardan butungacha (test 4-savol) | Ko'rish doirasi 3 → 18, qismlar soni emas, joylashuvi ham muhim | Ko'rish doirasi tayoqchasi · qism tekshiruvi (aralashgan mushuk) |
| Bellashuv | 1 piksel siljigan mushuk: pooling bilan xarita va pooling-siz xarita | Siljish yo'nalishini tanlang |
| Asosiy test | Test 4 savol + bonus, javobni kiritib baholash (saqlanmaydi), har savol bo'yicha izoh va qaytish bosqichi | — |
| Xulosa · xotima · bilimlar indeksi · to'plam | Imtihon oldidan bir varaq, tasvirning chegarasi, keyingi o'quv (teskari tarqalish) | Indeksni qidirish, ontologiya va bibliografiyani yuklab olish |

## Asosiy raqamlar (`code/analysis.py` bilan qayta hisoblanadi)

| Nima | Qiymat |
|---|---|
| 16×16 rasm raqamlari / 3×3 filtr to'xtaydigan joylar | 256 ta / 196 joy (14×14) |
| Qo'lda hisob (vertikal chegara filtri) | 15-joy +2,5, 71-joy −3,0 (teskari yo'nalishdagi chegara) |
| Mushuk vertikal chegara xaritasi: musbat / manfiy | 59 joy / 59 joy |
| 1 piksel siljigan mushukning xarita o'xshashligi (o'ngga · pastga) | Pooling bilan 83,4% · 83,8% / pooling-siz 64,4% · 49,5% |
| 2 piksel siljigan mushuk (o'ngga) | Pooling bilan 64,3% / pooling-siz 37,1% |
| Ko'rish doirasi (1-qatlam filtri → 3-qatlam filtri) | 3 → 4 → 8 → 10 → 18 |
| Qism tekshiruvi (topilgan qismlar · soni bo'yicha · joylashuv bo'yicha) | Mushuk 5·○·○ / aralashgan mushuk 5·○·× / uy 3·×·× / piyola 1·×·× |

## Ma'lumot va raqamlarni ko'rsatish tamoyili

- To'rtta rasm (mushuk, uy, piyola, aralashgan mushuk) 16×16, qoramtirligi 0·0,5·1 bilan tushuntirish uchun yasalgan.
- To'rtta filtr odam tanlagan Sobel filtri (vertikal, gorizontal) va ularning teskari yo'nalishidir. Haqiqiy neyron tarmoqdagi filtrlar o'nlab-yuzlab bo'ladi va o'rganish orqali aniqlanadi.
- Qism detektori mushukning pooling xaritasidan quloq, ko'z, og'iz joylarini ajratib olingan namunadir; "topildi" chegarasi 80% va tekshiruv qoidalari (qismlar soni 4 tadan ko'p / quloq → ko'z → og'iz tartibi va chap-o'ng joylashuvi) ham tushuntirish uchun odam tomonidan belgilangan.
- Sahifadagi barcha tajribalar `build/nsee.js` orqali brauzerda to'g'ridan-to'g'ri hisoblanadi, xuddi shu hisob `code/analysis.py` orqali `data/results.json` ga yoziladi. `build/check_numbers.js` ikkalasi bir xil ekanini tekshiradi.

## Papka

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Personaj rasmlari `adminmrobo/ahnboat_lab_explainer` dagi personaj to'plamidan (`packs/character/character_pack`) olinadi. Boshqa joyga yuklab olgan bo'lsangiz, yo'lni `LAB_PACK` muhit o'zgaruvchisi orqali ko'rsating.

Personajlarning (Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi, hisobchi-bot, stajyor Sia, stajyor Moa, X1–X3) ismlari, sozlamalari va rasm mualliflik huquqi Ahn Sangsunga tegishli, ruxsatsiz foydalanib bo'lmaydi.

---

<a id="ru"></a>

# Лаборатория «Как нейросеть видит» — как нейросеть «видит» кошку (neural_see_lab)

> Как из одной фотографии получаются числа, линии, уши, глаза и рот и в конце — ответ «кошка»?

Доктор объявил завтрашнюю контрольную. Тема — «Как нейросеть нас „видит“», четыре основных вопроса и один бонус.
Стажёрка Сия, которой трудно даются числа, и стажёрка Моа, которой сложно объяснить «почему», готовятся вместе с ассистенткой Хару.
Составители вопросов — доктор (принципы и ловушки), исследователь-дрозофила (сравнение с глазами живых существ) и АбаБот (прямые вычисления) — дают методические указания, а секретные помощники X1–X3 переносят учебные материалы (сетка пикселей, карточки фильтров, сито пулинга, наклейки с деталями) и помогают ходу занятия.

- Сайт: https://adminmrobo.github.io/neural_see_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/neural_see_lab
- Область: искусственный интеллект (компьютерное зрение · сверточные нейронные сети)
- Видео-источник: короткий ролик «HOW A NEURAL NET SEES · PART 8» (около 20 секунд, автор не указан), предоставленный пользователем, — поток из четырёх этапов. Картинки, числа, код и реплики созданы этой лабораторией заново.

Текст · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Серия доступна в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (одна страница · `index.html`)

| Содержание | Содержание | Экспериментальные инструменты |
|---|---|---|
| Для тех, кто пришёл впервые · руководство для составителя · общая картина | Три строки резюме, направления трёх составителей, слабые места двух стажёров и рецепт Хару, таблица соответствия вопросов и этапов | — |
| 1 Фото — сетка чисел (вопрос 1) | Для каждого пикселя одно число тёмности, 16×16 = 256 штук | Сетка пикселей (нажмите на пиксель, чтобы изменить) |
| 2 Фильтр 3×3 обходит 196 позиций (вопрос 2) | Перемножить и сложить, знак — направление, величина — сила | Обход фильтром (4 карточки фильтров, воспроизведение и шаг по одному пикселю) |
| 3 ReLU и пулинг (вопрос 3) | Отрицательные значения становятся 0, в каждом блоке 2×2 — максимум, 14×14 → 7×7 | Переключатель ReLU · сито пулинга (максимум и среднее) |
| 4 Глубокие слои — детали и целое (вопрос 4) | Поле зрения 3 → 18, важно не количество деталей, а их расположение | Полоса поля зрения · классификация деталей (перемешанная кошка) |
| Соревнование | Кошка, сдвинутая на 1 пиксель: карта с пулингом против карты без пулинга | Выберите направление сдвига |
| Контрольная работа | 4 вопроса и бонус, проверка введённых ответов (не сохраняется), подробные разборы по каждому вопросу и шаг, к которому нужно вернуться | — |
| Итоги · заключение · указатель знаний · пакет | Шпаргалка на вечер перед контрольной, границы аналогии, следующая тема (обратное распространение ошибки) | Поиск по указателю, загрузка онтологии и библиографии |

## Ключевые числа (воспроизводятся `code/analysis.py`)

| Что | Значение |
|---|---|
| Числа в картинке 16×16 / позиции остановки фильтра 3×3 | 256 / 196 позиций (14×14) |
| Пример ручного расчёта (фильтр вертикальных границ) | Позиция 15: +2.5, позиция 71: −3.0 (граница противоположного направления) |
| Карта вертикальных границ кошки: положительные / отрицательные | 59 / 59 позиций |
| Сходство карты кошки, сдвинутой на 1 пиксель (вправо · вниз) | С пулингом 83.4% · 83.8% / без пулинга 64.4% · 49.5% |
| Кошка, сдвинутая на 2 пикселя (вправо) | С пулингом 64.3% / без пулинга 37.1% |
| Поле зрения (фильтр 1-го слоя → фильтр 3-го слоя) | 3 → 4 → 8 → 10 → 18 |
| Классификация деталей (найденные детали · подсчёт · проверка расположения) | Кошка 5·○·○ / перемешанная кошка 5·○·× / дом 3·×·× / чашка 1·×·× |

## Принцип данных и чисел

- Четыре картинки (кошка, дом, чашка, перемешанная кошка) размером 16×16 с тёмностью 0, 0.5 и 1 созданы для объяснения.
- Четыре фильтра — это фильтры Собеля, выбранные человеком (вертикальный и горизонтальный) и их противоположные варианты. У настоящих нейросетей фильтров десятки–сотни, и они подбираются обучением.
- Детектор деталей — учебный образец, вырезанный из карты пулинга кошки по местам ушей, глаз и рта. Порог «найдено» 80% и правила классификации (4 и более деталей / порядок ухо → глаз → рот и их расположение слева направо) также заданы человеком для объяснения.
- Все эксперименты страницы считает `build/nsee.js` прямо в браузере, а тот же расчёт в `code/analysis.py` сохраняет в `data/results.json`. `build/check_numbers.js` сверяет, что результаты совпадают.

## Папка

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Как пересобрать

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Картинки персонажей берутся из набора персонажей репозитория `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). Если вы скачали его в другое место, укажите путь переменной окружения `LAB_PACK`.

Имена, описания и изображения персонажей (доктор, ассистентка Хару, исследователь-дрозофила, АбаБот, стажёрка Сия, стажёрка Моа, X1–X3) принадлежат Ан Сансуну; без разрешения их использование запрещено.

---

<a id="vi"></a>

# Phòng thí nghiệm Mạng nơ-ron nhìn thế nào — Mạng nơ-ron "nhìn" con mèo ra sao (neural_see_lab)

> Một bức ảnh biến thành các con số, rồi thành đường nét, rồi thành tai·mắt·miệng, và cuối cùng ra đáp án "mèo" — chuyện gì xảy ra ở giữa?

Tiến sĩ đã báo bài kiểm tra ngắn sáng mai. Phạm vi là bốn bước của "cách mạng nơ-ron nhìn chúng ta", gồm 4 câu chính và 1 điểm thưởng.
Trợ lý tập sự Sia dễ vấp với số và Moa khó nói được "vì sao" bằng lời, cùng trợ lý Haru chuẩn bị bài.
Các người ra đề Tiến sĩ (nguyên lý và bẫy), Ruồi giấm (so với mắt sinh học) và AbaBot (tự tính toán) đưa hướng dẫn ra đề; các nhân vật bí mật X1–X3 mang đồ dùng (lưới điểm ảnh, thẻ bộ lọc, rây gộp, nhãn bộ phận) và hỗ trợ tiến trình.

- Trang web: https://adminmrobo.github.io/neural_see_lab/index.vi.html
- Kho lưu trữ: https://github.com/adminmrobo/neural_see_lab
- Lĩnh vực: Trí tuệ nhân tạo (thị giác máy tính · mạng nơ-ron tích chập)
- Video tham khảo: luồng 4 bước của video ngắn do người dùng cung cấp "HOW A NEURAL NET SEES · PART 8" (khoảng 20 giây, không ghi tác giả). Hình, số, mã và lời thoại do phòng thí nghiệm này tạo mới.

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 Chọn ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào sau địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (một trang · `index.html`)

| Mục lục | Nội dung | Công cụ thí nghiệm |
|---|---|---|
| Gửi người mới · hướng dẫn ra đề · bức tranh lớn | Tóm tắt 3 dòng, hướng ra đề của ba người ra đề, điểm yếu của hai trợ lý tập sự và cách xử lý của Haru, bảng đối chiếu câu hỏi ↔ bước | — |
| 1 Ảnh là lưới số (câu 1) | Mỗi điểm ảnh một số đậm nhạt, 16×16 = 256 | Lưới điểm ảnh (bấm điểm để đổi) |
| 2 Bộ lọc 3×3 quét 196 vị trí (câu 2) | Nhân rồi cộng, dấu là hướng·độ lớn là cường độ | Quét bộ lọc (4 thẻ bộ lọc, phát·từng ô một) |
| 3 ReLU và gộp (câu 3) | Số âm thành 0, mỗi ô 2×2 lấy cực đại, 14×14 → 7×7 | Công tắc ReLU · rây gộp (cực đại vs trung bình) |
| 4 Lớp sâu thành bộ phận·tổng thể (câu 4) | Vùng nhìn 3 → 18, xét vị trí chứ không chỉ số lượng bộ phận | Thanh vùng nhìn · phân loại bộ phận (mèo bị xáo trộn) |
| Đối đầu | Mèo dịch 1 điểm ảnh: bản đồ có gộp vs bản đồ không gộp | Chọn hướng dịch |
| Bài kiểm tra | 4 câu chính + điểm thưởng, chấm điểm nhập tay (không lưu), giải thích từng câu và bước cần quay lại | — |
| Tổng kết · lời kết · chỉ mục tri thức · gói | Một trang ghi chú đêm trước kỳ thi, giới hạn của phép ví von, bài học kế tiếp (lan truyền ngược) | Tìm trong chỉ mục, tải gói ontology·thư mục |

## Số liệu chính (tái tạo bằng `code/analysis.py`)

| Gì | Giá trị |
|---|---|
| Số của ảnh 16×16 / vị trí dừng của bộ lọc 3×3 | 256 số / 196 vị trí (14×14) |
| Ví dụ tính tay (bộ lọc biên dọc) | Vị trí 15 +2,5, vị trí 71 −3,0 (biên ngược hướng) |
| Bản đồ biên dọc của mèo: dương / âm | 59 vị trí / 59 vị trí |
| Độ tương đồng bản đồ của mèo dịch 1 điểm ảnh (phải · dưới) | Có gộp 83,4% · 83,8% / Không gộp 64,4% · 49,5% |
| Mèo dịch 2 điểm ảnh (phải) | Có gộp 64,3% / Không gộp 37,1% |
| Vùng nhìn (bộ lọc lớp 1 → bộ lọc lớp 3) | 3 → 4 → 8 → 10 → 18 |
| Phân loại bộ phận (bộ phận tìm được · phán theo số lượng · phán theo vị trí) | Mèo 5·○·○ / Mèo bị xáo trộn 5·○·× / Nhà 3·×·× / Cốc 1·×·× |

## Nguyên tắc dữ liệu và hiển thị số

- Bốn ảnh (mèo·nhà·cốc·mèo bị xáo trộn) có kích thước 16×16, độ đậm 0·0,5·1, chỉ dùng để giải thích.
- Bốn bộ lọc là bộ lọc Sobel do người chọn (dọc·ngang) và các bản đảo ngược. Bộ lọc của mạng nơ-ron thực tế có hàng chục đến hàng trăm cái và được xác định khi học.
- Bộ dò bộ phận là mẫu cắt các vị trí tai·mắt·miệng từ bản đồ gộp của mèo, ngưỡng "tìm thấy" 80% và quy tắc phán (số lượng từ 4 trở lên / thứ tự tai → mắt → miệng và bố cục trái phải) cũng do người đặt để giải thích.
- Mọi thí nghiệm trên trang đều được `build/nsee.js` tính trực tiếp trên trình duyệt, còn `code/analysis.py` tính lại cùng phép tính và ghi vào `data/results.json`. `build/check_numbers.js` kiểm tra hai bên có khớp nhau không.

## Thư mục

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Cách dựng lại

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Hình nhân vật được lấy từ bộ nhân vật (`packs/character/character_pack`) của `adminmrobo/ahnboat_lab_explainer`. Nếu bạn đã tải về nơi khác, hãy chỉ đường dẫn bằng biến môi trường `LAB_PACK`.

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ, trợ lý Haru, Ruồi giấm, AbaBot, trợ lý tập sự Sia, Moa và X1–X3) thuộc về Ahn Sangsun và không được sử dụng khi chưa được cho phép.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ニューラルネットワークが見る仕組みラボ — ニューラルネットは猫をどう「見る」のか (neural_see_lab)

> 一枚の写真が数字になり、線になり、耳・目・口になって、「猫」という答えが出てくるまでに何が起きているのか？

博士が明朝の小テストを予告しました。範囲は「ニューラルネットワークが私たちを『見る』仕組み」の4段階、本問4問とボーナス1問。
数字が苦手なインターンのシアと、「なぜ」を言葉にしにくいインターンのモアが、助手のハルと一緒に準備します。
出題委員の博士（原理と落とし穴）・ショウジョウバエ研究員（生き物の目との比較）・アバボット（直接計算）が出題ガイドを出し、未公開の仲間X1〜X3が教材（ピクセルの格子板・フィルターカード・プーリングのふるい・部品シール）を運んで進行を助けます。

- サイト：https://adminmrobo.github.io/neural_see_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/neural_see_lab
- 分野：人工知能（コンピュータビジョン · 畳み込みニューラルネットワーク）
- 参考動画：利用者が提供した短い動画「HOW A NEURAL NET SEES · PART 8」（約20秒、制作者表記なし）の4段階の流れ。図・数字・コード・台詞はこのラボが新たに作りました。

文 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（1ページ · `index.html`）

| 目次 | 内容 | 実験ツール |
|---|---|---|
| はじめての方へ · 出題ガイド · 全体像 | 3行要約、出題委員3人の出題の方向、2人のインターンの弱点とハルの処方、問い ↔ 段階の対応表 | — |
| 1 写真は数字の格子 (試験1番) | ピクセルごとに濃さの数字が1つ、16×16 = 256個 | ピクセルの格子板（ピクセルを押して変える） |
| 2 3×3フィルターが196か所を走査する (試験2番) | 掛けて足す、符号は方向・大きさは強さ | フィルターの走査（フィルターカード4枚、再生・1マスずつ） |
| 3 ReLUとプーリング (試験3番) | 負の数は0、2×2ごとに最大値、14×14 → 7×7 | ReLUのスイッチ・プーリングのふるい（最大値 vs 平均） |
| 4 深い層が部品・全体へ (試験4番) | 見る範囲 3 → 18、部品の個数ではなく場所まで | 見る範囲のバー · 部品の判定（ばらばらの猫） |
| 対決 | 1ピクセルずらした猫：プーリングしたマップ vs プーリングなしのマップ | ずらす方向を選ぶ |
| 本番の試験 | 小テスト4問＋ボーナス、入力して採点（保存なし）、問題ごとの解説と戻る段階 | — |
| まとめ · エンディング · 知識索引 · パッケージ | 試験前夜の1枚、たとえの限界、次の勉強（誤差逆伝播法） | 索引の検索、オントロジー・書誌のダウンロード |

## 主な数字（`code/analysis.py` で再現）

| 何 | 値 |
|---|---|
| 16×16の絵の数字 / 3×3フィルターが止まる場所 | 256個 / 196か所 (14×14) |
| 手計算の例（縦の境界フィルター） | 位置15番 +2.5、位置71番 −3.0（反対向きの境界） |
| 猫の縦の境界マップ：正の数 / 負の数 | 59か所 / 59か所 |
| 1ピクセルずらした猫のマップの類似（右 · 下） | プーリングあり 83.4% · 83.8% / プーリングなし 64.4% · 49.5% |
| 2ピクセルずらした猫（右） | プーリングあり 64.3% / プーリングなし 37.1% |
| 見る範囲（1層のフィルター → 3層のフィルター） | 3 → 4 → 8 → 10 → 18 |
| 部品の判定（見つけた部品 · 個数の判定 · 場所の判定） | 猫 5·○·○ / ばらばらの猫 5·○·× / 家 3·×·× / カップ 1·×·× |

## データと数字の表示の原則

- 4枚の絵（猫・家・カップ・ばらばらの猫）は16×16で、濃さ0・0.5・1で作った説明用です。
- フィルター4枚は、人が決めたソーベルフィルター（縦・横）とその反対向きです。実際のニューラルネットワークのフィルターは数十〜数百枚あり、学習で決まります。
- 部品検出器は猫のプーリングマップから耳・目・口の場所を切り出して作った見本で、「見つけた」しきい値80%や判定ルール（個数4つ以上 / 耳 → 目 → 口の順と左右の配置）も説明用に人が決めたものです。
- ページ内のすべての実験は `build/nsee.js` がブラウザで直接計算し、同じ計算を `code/analysis.py` が `data/results.json` に残します。`build/check_numbers.js` が両者が一致するか照合します。

## フォルダ

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

キャラクター画像は `adminmrobo/ahnboat_lab_explainer` のキャラクターパック（`packs/character/character_pack`）から取り込みます。別の場所に保存してある場合は、`LAB_PACK` 環境変数でパスを教えてください。

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）の名前・設定・画像の著作権は アン・サンソン にあり、許可なく使用できません。

---

<a id="en"></a>

# Neural Vision Lab — How a neural network "sees" a cat (neural_see_lab)

> How does one photo become numbers, then lines, then ears, eyes, and mouth, until it outputs the answer "cat"?

The Doctor has announced a pop quiz for tomorrow morning. The scope is the four stages of "How neural networks see us." Four main questions, plus one bonus.
Intern 1 Sia, who struggles with numbers, and Intern 2 Moa, who finds it hard to explain "why" in words, prepare with the assistant Haru.
The question writers, the Doctor (principles and traps), the Fruit Fly Researcher (comparison with living eyes), and AbaBot (direct calculation), provide the question guide, while the unreleased team members X1–X3 carry the teaching aids (pixel grid, filter cards, pooling sieve, part stickers) and help the session along.

- Site: https://adminmrobo.github.io/neural_see_lab/index.en.html
- Repository: https://github.com/adminmrobo/neural_see_lab
- Field: Artificial intelligence (computer vision · convolutional neural networks)
- Reference video: the four-stage flow of a short video you provided, "HOW A NEURAL NET SEES · PART 8" (about 20 seconds, no creator credit). The pictures, numbers, code, and dialogue were newly made by this lab.

Text · Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is a supported one, it switches you to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open directly in that language.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (one page · `index.html`)

| Contents | Content | Experiment tools |
|---|---|---|
| For first-time visitors · question guide · the big picture | Three-line summary, the question-writing direction of the three question writers, the two interns' weak spots with Haru's prescription, and the step-by-question correspondence table | — |
| 1 A photo is a grid of numbers (quiz question 1) | One darkness number per pixel, 16×16 = 256 numbers | Pixel grid (click pixels to change them) |
| 2 A 3×3 filter scans 196 positions (quiz question 2) | Multiply and add; the sign is direction, the size is strength | Filter scan (4 filter cards, play or one step at a time) |
| 3 ReLU and pooling (quiz question 3) | Negatives become 0; the maximum of each 2×2 block; 14×14 → 7×7 | ReLU switch · pooling sieve (max vs average) |
| 4 Deeper layers see parts, then the whole (quiz question 4) | Field of view 3 → 18; it's the position, not just the number of parts | Field-of-view bar · part judging (scrambled cat) |
| Showdown | A cat shifted by one pixel: pooled map vs unpooled map | Choose the direction to shift |
| Pop quiz | 4 quiz questions + bonus, answers entered and graded (not saved), per-question explanations and the step to revisit | — |
| Summary · outro · knowledge index · package | One sheet for the night before the test, the limits of the analogy, and what to study next (backpropagation) | Index search, download ontology and bibliography |

## Key numbers (reproduced by `code/analysis.py`)

| Item | Value |
|---|---|
| Numbers in the 16×16 picture / positions where the 3×3 filter stops | 256 / 196 positions (14×14) |
| Hand calculation example (vertical edge filter) | Position 15 +2.5, position 71 −3.0 (edges in opposite directions) |
| Vertical edge map of the cat: positive / negative | 59 positions / 59 positions |
| Map similarity for the cat shifted by one pixel (right · down) | With pooling 83.4% · 83.8% / without pooling 64.4% · 49.5% |
| Cat shifted by two pixels (right) | With pooling 64.3% / without pooling 37.1% |
| Field of view (1st-layer filter → 3rd-layer filter) | 3 → 4 → 8 → 10 → 18 |
| Part judging (parts found · count judgment · position judgment) | Cat 5·○·○ / scrambled cat 5·○·× / house 3·×·× / cup 1·×·× |

## Data and number display principles

- The four pictures (cat, house, cup, scrambled cat) are 16×16 illustrative drawings made with darkness values of 0, 0.5, and 1.
- The four filters are the Sobel filters chosen by a person (vertical and horizontal) and their opposites. Real neural network filters number in the dozens to hundreds and are set through learning.
- The part detectors are models made by cutting out the ear, eye, and mouth positions from the cat's pooled map. The 80% "found" threshold and the judging rules (4 or more parts / order ear → eye → mouth and left-right placement) are also chosen by a person for illustration.
- Every experiment on the page is computed directly in the browser by `build/nsee.js`, and the same calculation is recorded to `data/results.json` by `code/analysis.py`. `build/check_numbers.js` checks that the two match.

## Folder

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Rebuild

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Character art is taken from the character pack in `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). If you have downloaded it elsewhere, tell me the path via the `LAB_PACK` environment variable.

The names, settings, and artwork copyright of the characters (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, and X1–X3) belong to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 神经网络如何看 实验室 — 神经网络究竟如何“看”猫 (neural_see_lab)

> 一张照片如何变成数字，再变成线条，又变成耳朵、眼睛和嘴，最后得出“猫”这个答案？

博士预告了明早的小测验。范围是《神经网络如何“看”我们》的四个步骤，正式题 4 道，加分题 1 道。
不擅长数字的实习生西娅和说不清“为什么”的实习生茉雅，与助手 Haru 一起备考。
出题委员博士（原理与陷阱）、果蝇研究员（生物的眼睛对比）、算盘宝（直接计算）给出出题指南，未公开的伙伴 X1~X3 搬运教具（像素网格板、滤波卡、池化筛、部件贴纸）推进进程。

- 网站：https://adminmrobo.github.io/neural_see_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/neural_see_lab
- 领域：人工智能（计算机视觉 · 卷积神经网络）
- 参考视频：用户提供的短视频《HOW A NEURAL NET SEES · PART 8》（约 20 秒，未标注制作者）的四步流程。图、数字、代码和台词均由本实验室重新制作。

作者 · 安相善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（单页 · `index.html`）

| 目录 | 内容 | 实验工具 |
|---|---|---|
| 致初次到访者 · 出题指南 · 全局概览 | 三句话总结、三位出题委员的出题方向、两位实习生的弱点与 Haru 的处方、题目与步骤对照表 | — |
| 1 照片是数字网格（测验第 1 题） | 每个像素一个深浅数字，16×16 = 256 个 | 像素网格板（点击像素即可修改） |
| 2 3×3 滤波器扫过 196 个位置（测验第 2 题） | 相乘再相加，符号表示方向，大小表示强度 | 滤波器扫描（滤波卡 4 张，播放·逐格移动） |
| 3 ReLU 与池化（测验第 3 题） | 负数变 0，每 2×2 取最大值，14×14 → 7×7 | ReLU 开关·池化筛（最大值 vs 平均值） |
| 4 深层从部件到整体（测验第 4 题） | 视野范围 3 → 18，看的是位置而不只是零件个数 | 视野范围条 · 部件判定（被打乱的猫） |
| 对决 | 猫平移 1 个像素：池化后的图 vs 未池化的图 | 选择移动方向 |
| 正式测验 | 4 道小测验 + 加分题，输入即评分（不保存），逐题解析与应回到的步骤 | — |
| 总结 · 结语 · 知识索引 · 文献包 | 考前一晚的小结，类比的局限，下一步学习（反向传播） | 索引搜索，下载本体·文献 |

## 关键数字（复现 `code/analysis.py`）

| 内容 | 数值 |
|---|---|
| 16×16 图的数字 / 3×3 滤波器停留的位置 | 256 个 / 196 个位置（14×14） |
| 手算示例（竖向边界滤波器） | 位置 15 号 +2.5，位置 71 号 −3.0（方向相反的边界） |
| 猫的竖向边界图：正值 / 负值 | 59 处 / 59 处 |
| 猫平移 1 个像素后的图相似度（右 · 下） | 池化 83.4% · 83.8% / 不池化 64.4% · 49.5% |
| 猫平移 2 个像素（右） | 池化 64.3% / 不池化 37.1% |
| 视野范围（1 层滤波器 → 3 层滤波器） | 3 → 4 → 8 → 10 → 18 |
| 部件判定（找到的部件 · 数量判定 · 位置判定） | 猫 5·○·○ / 被打乱的猫 5·○·× / 房子 3·×·× / 杯子 1·×·× |

## 数据与数字显示原则

- 四张图（猫、房子、杯子、被打乱的猫）为 16×16，深浅取 0·0.5·1，仅供说明。
- 四个滤波器是人工设定的索贝尔滤波器（竖向、横向）及其反向。真实神经网络的滤波器有数十到数百个，由学习决定。
- 部件检测器是从猫的池化图中截取耳朵、眼睛、嘴的位置制作的范例；“找到”阈值 80% 与判定规则（数量 4 个以上 / 耳→眼→嘴的顺序与左右排布）也是人工设定，仅供说明。
- 页面中的所有实验都由 `build/nsee.js` 在浏览器中直接计算，同样的计算由 `code/analysis.py` 输出到 `data/results.json`。`build/check_numbers.js` 会核对两者是否一致。

## 文件夹

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

角色插画取自 `adminmrobo/ahnboat_lab_explainer` 的角色包（`packs/character/character_pack`）。如果你已下载到其他位置，请通过 `LAB_PACK` 环境变量告知路径。

角色（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# ニューラルネットワークが見る仕組みラボ — ニューラルネットは猫をどう「見る」のか (neural_see_lab)

> 一枚の写真が数字になり、線になり、耳・目・口になって、「猫」という答えが出てくるまでに何が起きているのか？

博士が明朝の小テストを予告しました。範囲は「ニューラルネットワークが私たちを『見る』仕組み」の4段階、本問4問とボーナス1問。
数字が苦手なインターンのシアと、「なぜ」を言葉にしにくいインターンのモアが、助手のハルと一緒に準備します。
出題委員の博士（原理と落とし穴）・ショウジョウバエ研究員（生き物の目との比較）・アバボット（直接計算）が出題ガイドを出し、未公開の仲間X1〜X3が教材（ピクセルの格子板・フィルターカード・プーリングのふるい・部品シール）を運んで進行を助けます。

- サイト：https://adminmrobo.github.io/neural_see_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/neural_see_lab
- 分野：人工知能（コンピュータビジョン · 畳み込みニューラルネットワーク）
- 参考動画：利用者が提供した短い動画「HOW A NEURAL NET SEES · PART 8」（約20秒、制作者表記なし）の4段階の流れ。図・数字・コード・台詞はこのラボが新たに作りました。

文 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（1ページ · `index.html`）

| 目次 | 内容 | 実験ツール |
|---|---|---|
| はじめての方へ · 出題ガイド · 全体像 | 3行要約、出題委員3人の出題の方向、2人のインターンの弱点とハルの処方、問い ↔ 段階の対応表 | — |
| 1 写真は数字の格子 (試験1番) | ピクセルごとに濃さの数字が1つ、16×16 = 256個 | ピクセルの格子板（ピクセルを押して変える） |
| 2 3×3フィルターが196か所を走査する (試験2番) | 掛けて足す、符号は方向・大きさは強さ | フィルターの走査（フィルターカード4枚、再生・1マスずつ） |
| 3 ReLUとプーリング (試験3番) | 負の数は0、2×2ごとに最大値、14×14 → 7×7 | ReLUのスイッチ・プーリングのふるい（最大値 vs 平均） |
| 4 深い層が部品・全体へ (試験4番) | 見る範囲 3 → 18、部品の個数ではなく場所まで | 見る範囲のバー · 部品の判定（ばらばらの猫） |
| 対決 | 1ピクセルずらした猫：プーリングしたマップ vs プーリングなしのマップ | ずらす方向を選ぶ |
| 本番の試験 | 小テスト4問＋ボーナス、入力して採点（保存なし）、問題ごとの解説と戻る段階 | — |
| まとめ · エンディング · 知識索引 · パッケージ | 試験前夜の1枚、たとえの限界、次の勉強（誤差逆伝播法） | 索引の検索、オントロジー・書誌のダウンロード |

## 主な数字（`code/analysis.py` で再現）

| 何 | 値 |
|---|---|
| 16×16の絵の数字 / 3×3フィルターが止まる場所 | 256個 / 196か所 (14×14) |
| 手計算の例（縦の境界フィルター） | 位置15番 +2.5、位置71番 −3.0（反対向きの境界） |
| 猫の縦の境界マップ：正の数 / 負の数 | 59か所 / 59か所 |
| 1ピクセルずらした猫のマップの類似（右 · 下） | プーリングあり 83.4% · 83.8% / プーリングなし 64.4% · 49.5% |
| 2ピクセルずらした猫（右） | プーリングあり 64.3% / プーリングなし 37.1% |
| 見る範囲（1層のフィルター → 3層のフィルター） | 3 → 4 → 8 → 10 → 18 |
| 部品の判定（見つけた部品 · 個数の判定 · 場所の判定） | 猫 5·○·○ / ばらばらの猫 5·○·× / 家 3·×·× / カップ 1·×·× |

## データと数字の表示の原則

- 4枚の絵（猫・家・カップ・ばらばらの猫）は16×16で、濃さ0・0.5・1で作った説明用です。
- フィルター4枚は、人が決めたソーベルフィルター（縦・横）とその反対向きです。実際のニューラルネットワークのフィルターは数十〜数百枚あり、学習で決まります。
- 部品検出器は猫のプーリングマップから耳・目・口の場所を切り出して作った見本で、「見つけた」しきい値80%や判定ルール（個数4つ以上 / 耳 → 目 → 口の順と左右の配置）も説明用に人が決めたものです。
- ページ内のすべての実験は `build/nsee.js` がブラウザで直接計算し、同じ計算を `code/analysis.py` が `data/results.json` に残します。`build/check_numbers.js` が両者が一致するか照合します。

## フォルダ

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

キャラクター画像は `adminmrobo/ahnboat_lab_explainer` のキャラクターパック（`packs/character/character_pack`）から取り込みます。別の場所に保存してある場合は、`LAB_PACK` 環境変数でパスを教えてください。

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）の名前・設定・画像の著作権は アン・サンソン にあり、許可なく使用できません。

---

<a id="uz"></a>

# Neyron tarmoq qanday ko'radi laboratoriyasi — neyron tarmoq mushukni qanday "ko'radi" (neural_see_lab)

> Bir suratning raqamlarga aylanib, chiziqqa, quloq-ko'z-og'izga aylanib, "mushuk" javobi chiqquncha nima bo'ladi?

Doktor ertaga ertalab qisqa test e'lon qildi. Mavzu — "Neyron tarmoq bizni qanday "ko'radi"" to'rt bosqichi; asosiy savollar 4 ta, bonus 1 ta.
Raqamlarga zaif stajyor 1 Sia va "nima uchun"ni so'zlab bera olmaydigan stajyor 2 Moa yordamchi Haru bilan birga tayyorlanadi.
Tuzuvchilar doktor (tamoyil va tuzoqlar), meva pashshasi tadqiqotchisi (ko'z va qiyoslash), hisobchi-bot (to'g'ridan-to'g'ri hisob) tavsiyalar beradi, oshkor etilmagan X1–X3 o'quv vositalarini (piksel panjarasi, filtr kartalari, pooling elagi, qism yopishtiruvchilar) olib keladi.

- Sayt: https://adminmrobo.github.io/neural_see_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/neural_see_lab
- Soha: Sun'iy intellekt (kompyuter ko'rishi · konvolyutsion neyron tarmoqlar)
- Yo'riqnoma videosi: foydalanuvchi bergan qisqa video "HOW A NEURAL NET SEES · PART 8" (taxminan 20 soniya, muallif ko'rsatilmagan) dagi 4 bosqichli oqim. Rasmlar, raqamlar, kod va replikalar bu laboratoriya tomonidan yangidan yaratilgan.

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko'riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banneridan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Tez ochish |
|---|---|---|
| 한국어 | `index.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (bitta sahifa · `index.html`)

| Mundarija | Mazmun | Tajriba vositalari |
|---|---|---|
| Birinchi marta kelganlar uchun · test tuzish yo'riqnomasi · umumiy manzara | 3 qatorli xulosa, uchta tuzuvchining yo'nalishi, ikki stajyorning zaif tomoni va Haruning tavsiyasi, savol ↔ bosqich jadvali | — |
| 1 Surat — raqamlar panjarasi (test 1-savol) | Har pikselga bitta tiniqlik raqami, 16×16 = 256 ta | Piksel panjarasi (pikselni bosib o'zgartirish) |
| 2 3×3 filtr 196 joyni aylanib chiqadi (test 2-savol) | Ko'paytirib qo'shish, ishora — yo'nalish, kattalik — kuch | Filtrni aylantirish (4 ta filtr kartasi, ijro etish · katakma-katak) |
| 3 ReLU va pooling (test 3-savol) | Manfiy — 0, har 2×2 dan maksimal, 14×14 → 7×7 | ReLU kaliti · pooling elagi (maksimal va o'rtacha) |
| 4 Chuqur qatlam qismlardan butungacha (test 4-savol) | Ko'rish doirasi 3 → 18, qismlar soni emas, joylashuvi ham muhim | Ko'rish doirasi tayoqchasi · qism tekshiruvi (aralashgan mushuk) |
| Bellashuv | 1 piksel siljigan mushuk: pooling bilan xarita va pooling-siz xarita | Siljish yo'nalishini tanlang |
| Asosiy test | Test 4 savol + bonus, javobni kiritib baholash (saqlanmaydi), har savol bo'yicha izoh va qaytish bosqichi | — |
| Xulosa · xotima · bilimlar indeksi · to'plam | Imtihon oldidan bir varaq, tasvirning chegarasi, keyingi o'quv (teskari tarqalish) | Indeksni qidirish, ontologiya va bibliografiyani yuklab olish |

## Asosiy raqamlar (`code/analysis.py` bilan qayta hisoblanadi)

| Nima | Qiymat |
|---|---|
| 16×16 rasm raqamlari / 3×3 filtr to'xtaydigan joylar | 256 ta / 196 joy (14×14) |
| Qo'lda hisob (vertikal chegara filtri) | 15-joy +2,5, 71-joy −3,0 (teskari yo'nalishdagi chegara) |
| Mushuk vertikal chegara xaritasi: musbat / manfiy | 59 joy / 59 joy |
| 1 piksel siljigan mushukning xarita o'xshashligi (o'ngga · pastga) | Pooling bilan 83,4% · 83,8% / pooling-siz 64,4% · 49,5% |
| 2 piksel siljigan mushuk (o'ngga) | Pooling bilan 64,3% / pooling-siz 37,1% |
| Ko'rish doirasi (1-qatlam filtri → 3-qatlam filtri) | 3 → 4 → 8 → 10 → 18 |
| Qism tekshiruvi (topilgan qismlar · soni bo'yicha · joylashuv bo'yicha) | Mushuk 5·○·○ / aralashgan mushuk 5·○·× / uy 3·×·× / piyola 1·×·× |

## Ma'lumot va raqamlarni ko'rsatish tamoyili

- To'rtta rasm (mushuk, uy, piyola, aralashgan mushuk) 16×16, qoramtirligi 0·0,5·1 bilan tushuntirish uchun yasalgan.
- To'rtta filtr odam tanlagan Sobel filtri (vertikal, gorizontal) va ularning teskari yo'nalishidir. Haqiqiy neyron tarmoqdagi filtrlar o'nlab-yuzlab bo'ladi va o'rganish orqali aniqlanadi.
- Qism detektori mushukning pooling xaritasidan quloq, ko'z, og'iz joylarini ajratib olingan namunadir; "topildi" chegarasi 80% va tekshiruv qoidalari (qismlar soni 4 tadan ko'p / quloq → ko'z → og'iz tartibi va chap-o'ng joylashuvi) ham tushuntirish uchun odam tomonidan belgilangan.
- Sahifadagi barcha tajribalar `build/nsee.js` orqali brauzerda to'g'ridan-to'g'ri hisoblanadi, xuddi shu hisob `code/analysis.py` orqali `data/results.json` ga yoziladi. `build/check_numbers.js` ikkalasi bir xil ekanini tekshiradi.

## Papka

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Personaj rasmlari `adminmrobo/ahnboat_lab_explainer` dagi personaj to'plamidan (`packs/character/character_pack`) olinadi. Boshqa joyga yuklab olgan bo'lsangiz, yo'lni `LAB_PACK` muhit o'zgaruvchisi orqali ko'rsating.

Personajlarning (Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi, hisobchi-bot, stajyor Sia, stajyor Moa, X1–X3) ismlari, sozlamalari va rasm mualliflik huquqi Ahn Sangsunga tegishli, ruxsatsiz foydalanib bo'lmaydi.

---

<a id="ru"></a>

# Лаборатория «Как нейросеть видит» — как нейросеть «видит» кошку (neural_see_lab)

> Как из одной фотографии получаются числа, линии, уши, глаза и рот и в конце — ответ «кошка»?

Доктор объявил завтрашнюю контрольную. Тема — «Как нейросеть нас „видит“», четыре основных вопроса и один бонус.
Стажёрка Сия, которой трудно даются числа, и стажёрка Моа, которой сложно объяснить «почему», готовятся вместе с ассистенткой Хару.
Составители вопросов — доктор (принципы и ловушки), исследователь-дрозофила (сравнение с глазами живых существ) и АбаБот (прямые вычисления) — дают методические указания, а секретные помощники X1–X3 переносят учебные материалы (сетка пикселей, карточки фильтров, сито пулинга, наклейки с деталями) и помогают ходу занятия.

- Сайт: https://adminmrobo.github.io/neural_see_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/neural_see_lab
- Область: искусственный интеллект (компьютерное зрение · сверточные нейронные сети)
- Видео-источник: короткий ролик «HOW A NEURAL NET SEES · PART 8» (около 20 секунд, автор не указан), предоставленный пользователем, — поток из четырёх этапов. Картинки, числа, код и реплики созданы этой лабораторией заново.

Текст · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Серия доступна в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (одна страница · `index.html`)

| Содержание | Содержание | Экспериментальные инструменты |
|---|---|---|
| Для тех, кто пришёл впервые · руководство для составителя · общая картина | Три строки резюме, направления трёх составителей, слабые места двух стажёров и рецепт Хару, таблица соответствия вопросов и этапов | — |
| 1 Фото — сетка чисел (вопрос 1) | Для каждого пикселя одно число тёмности, 16×16 = 256 штук | Сетка пикселей (нажмите на пиксель, чтобы изменить) |
| 2 Фильтр 3×3 обходит 196 позиций (вопрос 2) | Перемножить и сложить, знак — направление, величина — сила | Обход фильтром (4 карточки фильтров, воспроизведение и шаг по одному пикселю) |
| 3 ReLU и пулинг (вопрос 3) | Отрицательные значения становятся 0, в каждом блоке 2×2 — максимум, 14×14 → 7×7 | Переключатель ReLU · сито пулинга (максимум и среднее) |
| 4 Глубокие слои — детали и целое (вопрос 4) | Поле зрения 3 → 18, важно не количество деталей, а их расположение | Полоса поля зрения · классификация деталей (перемешанная кошка) |
| Соревнование | Кошка, сдвинутая на 1 пиксель: карта с пулингом против карты без пулинга | Выберите направление сдвига |
| Контрольная работа | 4 вопроса и бонус, проверка введённых ответов (не сохраняется), подробные разборы по каждому вопросу и шаг, к которому нужно вернуться | — |
| Итоги · заключение · указатель знаний · пакет | Шпаргалка на вечер перед контрольной, границы аналогии, следующая тема (обратное распространение ошибки) | Поиск по указателю, загрузка онтологии и библиографии |

## Ключевые числа (воспроизводятся `code/analysis.py`)

| Что | Значение |
|---|---|
| Числа в картинке 16×16 / позиции остановки фильтра 3×3 | 256 / 196 позиций (14×14) |
| Пример ручного расчёта (фильтр вертикальных границ) | Позиция 15: +2.5, позиция 71: −3.0 (граница противоположного направления) |
| Карта вертикальных границ кошки: положительные / отрицательные | 59 / 59 позиций |
| Сходство карты кошки, сдвинутой на 1 пиксель (вправо · вниз) | С пулингом 83.4% · 83.8% / без пулинга 64.4% · 49.5% |
| Кошка, сдвинутая на 2 пикселя (вправо) | С пулингом 64.3% / без пулинга 37.1% |
| Поле зрения (фильтр 1-го слоя → фильтр 3-го слоя) | 3 → 4 → 8 → 10 → 18 |
| Классификация деталей (найденные детали · подсчёт · проверка расположения) | Кошка 5·○·○ / перемешанная кошка 5·○·× / дом 3·×·× / чашка 1·×·× |

## Принцип данных и чисел

- Четыре картинки (кошка, дом, чашка, перемешанная кошка) размером 16×16 с тёмностью 0, 0.5 и 1 созданы для объяснения.
- Четыре фильтра — это фильтры Собеля, выбранные человеком (вертикальный и горизонтальный) и их противоположные варианты. У настоящих нейросетей фильтров десятки–сотни, и они подбираются обучением.
- Детектор деталей — учебный образец, вырезанный из карты пулинга кошки по местам ушей, глаз и рта. Порог «найдено» 80% и правила классификации (4 и более деталей / порядок ухо → глаз → рот и их расположение слева направо) также заданы человеком для объяснения.
- Все эксперименты страницы считает `build/nsee.js` прямо в браузере, а тот же расчёт в `code/analysis.py` сохраняет в `data/results.json`. `build/check_numbers.js` сверяет, что результаты совпадают.

## Папка

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Как пересобрать

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Картинки персонажей берутся из набора персонажей репозитория `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). Если вы скачали его в другое место, укажите путь переменной окружения `LAB_PACK`.

Имена, описания и изображения персонажей (доктор, ассистентка Хару, исследователь-дрозофила, АбаБот, стажёрка Сия, стажёрка Моа, X1–X3) принадлежат Ан Сансуну; без разрешения их использование запрещено.

---

<a id="vi"></a>

# Phòng thí nghiệm Mạng nơ-ron nhìn thế nào — Mạng nơ-ron "nhìn" con mèo ra sao (neural_see_lab)

> Một bức ảnh biến thành các con số, rồi thành đường nét, rồi thành tai·mắt·miệng, và cuối cùng ra đáp án "mèo" — chuyện gì xảy ra ở giữa?

Tiến sĩ đã báo bài kiểm tra ngắn sáng mai. Phạm vi là bốn bước của "cách mạng nơ-ron nhìn chúng ta", gồm 4 câu chính và 1 điểm thưởng.
Trợ lý tập sự Sia dễ vấp với số và Moa khó nói được "vì sao" bằng lời, cùng trợ lý Haru chuẩn bị bài.
Các người ra đề Tiến sĩ (nguyên lý và bẫy), Ruồi giấm (so với mắt sinh học) và AbaBot (tự tính toán) đưa hướng dẫn ra đề; các nhân vật bí mật X1–X3 mang đồ dùng (lưới điểm ảnh, thẻ bộ lọc, rây gộp, nhãn bộ phận) và hỗ trợ tiến trình.

- Trang web: https://adminmrobo.github.io/neural_see_lab/index.vi.html
- Kho lưu trữ: https://github.com/adminmrobo/neural_see_lab
- Lĩnh vực: Trí tuệ nhân tạo (thị giác máy tính · mạng nơ-ron tích chập)
- Video tham khảo: luồng 4 bước của video ngắn do người dùng cung cấp "HOW A NEURAL NET SEES · PART 8" (khoảng 20 giây, không ghi tác giả). Hình, số, mã và lời thoại do phòng thí nghiệm này tạo mới.

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 Chọn ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào sau địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (một trang · `index.html`)

| Mục lục | Nội dung | Công cụ thí nghiệm |
|---|---|---|
| Gửi người mới · hướng dẫn ra đề · bức tranh lớn | Tóm tắt 3 dòng, hướng ra đề của ba người ra đề, điểm yếu của hai trợ lý tập sự và cách xử lý của Haru, bảng đối chiếu câu hỏi ↔ bước | — |
| 1 Ảnh là lưới số (câu 1) | Mỗi điểm ảnh một số đậm nhạt, 16×16 = 256 | Lưới điểm ảnh (bấm điểm để đổi) |
| 2 Bộ lọc 3×3 quét 196 vị trí (câu 2) | Nhân rồi cộng, dấu là hướng·độ lớn là cường độ | Quét bộ lọc (4 thẻ bộ lọc, phát·từng ô một) |
| 3 ReLU và gộp (câu 3) | Số âm thành 0, mỗi ô 2×2 lấy cực đại, 14×14 → 7×7 | Công tắc ReLU · rây gộp (cực đại vs trung bình) |
| 4 Lớp sâu thành bộ phận·tổng thể (câu 4) | Vùng nhìn 3 → 18, xét vị trí chứ không chỉ số lượng bộ phận | Thanh vùng nhìn · phân loại bộ phận (mèo bị xáo trộn) |
| Đối đầu | Mèo dịch 1 điểm ảnh: bản đồ có gộp vs bản đồ không gộp | Chọn hướng dịch |
| Bài kiểm tra | 4 câu chính + điểm thưởng, chấm điểm nhập tay (không lưu), giải thích từng câu và bước cần quay lại | — |
| Tổng kết · lời kết · chỉ mục tri thức · gói | Một trang ghi chú đêm trước kỳ thi, giới hạn của phép ví von, bài học kế tiếp (lan truyền ngược) | Tìm trong chỉ mục, tải gói ontology·thư mục |

## Số liệu chính (tái tạo bằng `code/analysis.py`)

| Gì | Giá trị |
|---|---|
| Số của ảnh 16×16 / vị trí dừng của bộ lọc 3×3 | 256 số / 196 vị trí (14×14) |
| Ví dụ tính tay (bộ lọc biên dọc) | Vị trí 15 +2,5, vị trí 71 −3,0 (biên ngược hướng) |
| Bản đồ biên dọc của mèo: dương / âm | 59 vị trí / 59 vị trí |
| Độ tương đồng bản đồ của mèo dịch 1 điểm ảnh (phải · dưới) | Có gộp 83,4% · 83,8% / Không gộp 64,4% · 49,5% |
| Mèo dịch 2 điểm ảnh (phải) | Có gộp 64,3% / Không gộp 37,1% |
| Vùng nhìn (bộ lọc lớp 1 → bộ lọc lớp 3) | 3 → 4 → 8 → 10 → 18 |
| Phân loại bộ phận (bộ phận tìm được · phán theo số lượng · phán theo vị trí) | Mèo 5·○·○ / Mèo bị xáo trộn 5·○·× / Nhà 3·×·× / Cốc 1·×·× |

## Nguyên tắc dữ liệu và hiển thị số

- Bốn ảnh (mèo·nhà·cốc·mèo bị xáo trộn) có kích thước 16×16, độ đậm 0·0,5·1, chỉ dùng để giải thích.
- Bốn bộ lọc là bộ lọc Sobel do người chọn (dọc·ngang) và các bản đảo ngược. Bộ lọc của mạng nơ-ron thực tế có hàng chục đến hàng trăm cái và được xác định khi học.
- Bộ dò bộ phận là mẫu cắt các vị trí tai·mắt·miệng từ bản đồ gộp của mèo, ngưỡng "tìm thấy" 80% và quy tắc phán (số lượng từ 4 trở lên / thứ tự tai → mắt → miệng và bố cục trái phải) cũng do người đặt để giải thích.
- Mọi thí nghiệm trên trang đều được `build/nsee.js` tính trực tiếp trên trình duyệt, còn `code/analysis.py` tính lại cùng phép tính và ghi vào `data/results.json`. `build/check_numbers.js` kiểm tra hai bên có khớp nhau không.

## Thư mục

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Cách dựng lại

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Hình nhân vật được lấy từ bộ nhân vật (`packs/character/character_pack`) của `adminmrobo/ahnboat_lab_explainer`. Nếu bạn đã tải về nơi khác, hãy chỉ đường dẫn bằng biến môi trường `LAB_PACK`.

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ, trợ lý Haru, Ruồi giấm, AbaBot, trợ lý tập sự Sia, Moa và X1–X3) thuộc về Ahn Sangsun và không được sử dụng khi chưa được cho phép.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Neyron tarmoq qanday ko'radi laboratoriyasi — neyron tarmoq mushukni qanday "ko'radi" (neural_see_lab)

> Bir suratning raqamlarga aylanib, chiziqqa, quloq-ko'z-og'izga aylanib, "mushuk" javobi chiqquncha nima bo'ladi?

Doktor ertaga ertalab qisqa test e'lon qildi. Mavzu — "Neyron tarmoq bizni qanday "ko'radi"" to'rt bosqichi; asosiy savollar 4 ta, bonus 1 ta.
Raqamlarga zaif stajyor 1 Sia va "nima uchun"ni so'zlab bera olmaydigan stajyor 2 Moa yordamchi Haru bilan birga tayyorlanadi.
Tuzuvchilar doktor (tamoyil va tuzoqlar), meva pashshasi tadqiqotchisi (ko'z va qiyoslash), hisobchi-bot (to'g'ridan-to'g'ri hisob) tavsiyalar beradi, oshkor etilmagan X1–X3 o'quv vositalarini (piksel panjarasi, filtr kartalari, pooling elagi, qism yopishtiruvchilar) olib keladi.

- Sayt: https://adminmrobo.github.io/neural_see_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/neural_see_lab
- Soha: Sun'iy intellekt (kompyuter ko'rishi · konvolyutsion neyron tarmoqlar)
- Yo'riqnoma videosi: foydalanuvchi bergan qisqa video "HOW A NEURAL NET SEES · PART 8" (taxminan 20 soniya, muallif ko'rsatilmagan) dagi 4 bosqichli oqim. Rasmlar, raqamlar, kod va replikalar bu laboratoriya tomonidan yangidan yaratilgan.

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko'riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banneridan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Tez ochish |
|---|---|---|
| 한국어 | `index.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (bitta sahifa · `index.html`)

| Mundarija | Mazmun | Tajriba vositalari |
|---|---|---|
| Birinchi marta kelganlar uchun · test tuzish yo'riqnomasi · umumiy manzara | 3 qatorli xulosa, uchta tuzuvchining yo'nalishi, ikki stajyorning zaif tomoni va Haruning tavsiyasi, savol ↔ bosqich jadvali | — |
| 1 Surat — raqamlar panjarasi (test 1-savol) | Har pikselga bitta tiniqlik raqami, 16×16 = 256 ta | Piksel panjarasi (pikselni bosib o'zgartirish) |
| 2 3×3 filtr 196 joyni aylanib chiqadi (test 2-savol) | Ko'paytirib qo'shish, ishora — yo'nalish, kattalik — kuch | Filtrni aylantirish (4 ta filtr kartasi, ijro etish · katakma-katak) |
| 3 ReLU va pooling (test 3-savol) | Manfiy — 0, har 2×2 dan maksimal, 14×14 → 7×7 | ReLU kaliti · pooling elagi (maksimal va o'rtacha) |
| 4 Chuqur qatlam qismlardan butungacha (test 4-savol) | Ko'rish doirasi 3 → 18, qismlar soni emas, joylashuvi ham muhim | Ko'rish doirasi tayoqchasi · qism tekshiruvi (aralashgan mushuk) |
| Bellashuv | 1 piksel siljigan mushuk: pooling bilan xarita va pooling-siz xarita | Siljish yo'nalishini tanlang |
| Asosiy test | Test 4 savol + bonus, javobni kiritib baholash (saqlanmaydi), har savol bo'yicha izoh va qaytish bosqichi | — |
| Xulosa · xotima · bilimlar indeksi · to'plam | Imtihon oldidan bir varaq, tasvirning chegarasi, keyingi o'quv (teskari tarqalish) | Indeksni qidirish, ontologiya va bibliografiyani yuklab olish |

## Asosiy raqamlar (`code/analysis.py` bilan qayta hisoblanadi)

| Nima | Qiymat |
|---|---|
| 16×16 rasm raqamlari / 3×3 filtr to'xtaydigan joylar | 256 ta / 196 joy (14×14) |
| Qo'lda hisob (vertikal chegara filtri) | 15-joy +2,5, 71-joy −3,0 (teskari yo'nalishdagi chegara) |
| Mushuk vertikal chegara xaritasi: musbat / manfiy | 59 joy / 59 joy |
| 1 piksel siljigan mushukning xarita o'xshashligi (o'ngga · pastga) | Pooling bilan 83,4% · 83,8% / pooling-siz 64,4% · 49,5% |
| 2 piksel siljigan mushuk (o'ngga) | Pooling bilan 64,3% / pooling-siz 37,1% |
| Ko'rish doirasi (1-qatlam filtri → 3-qatlam filtri) | 3 → 4 → 8 → 10 → 18 |
| Qism tekshiruvi (topilgan qismlar · soni bo'yicha · joylashuv bo'yicha) | Mushuk 5·○·○ / aralashgan mushuk 5·○·× / uy 3·×·× / piyola 1·×·× |

## Ma'lumot va raqamlarni ko'rsatish tamoyili

- To'rtta rasm (mushuk, uy, piyola, aralashgan mushuk) 16×16, qoramtirligi 0·0,5·1 bilan tushuntirish uchun yasalgan.
- To'rtta filtr odam tanlagan Sobel filtri (vertikal, gorizontal) va ularning teskari yo'nalishidir. Haqiqiy neyron tarmoqdagi filtrlar o'nlab-yuzlab bo'ladi va o'rganish orqali aniqlanadi.
- Qism detektori mushukning pooling xaritasidan quloq, ko'z, og'iz joylarini ajratib olingan namunadir; "topildi" chegarasi 80% va tekshiruv qoidalari (qismlar soni 4 tadan ko'p / quloq → ko'z → og'iz tartibi va chap-o'ng joylashuvi) ham tushuntirish uchun odam tomonidan belgilangan.
- Sahifadagi barcha tajribalar `build/nsee.js` orqali brauzerda to'g'ridan-to'g'ri hisoblanadi, xuddi shu hisob `code/analysis.py` orqali `data/results.json` ga yoziladi. `build/check_numbers.js` ikkalasi bir xil ekanini tekshiradi.

## Papka

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Personaj rasmlari `adminmrobo/ahnboat_lab_explainer` dagi personaj to'plamidan (`packs/character/character_pack`) olinadi. Boshqa joyga yuklab olgan bo'lsangiz, yo'lni `LAB_PACK` muhit o'zgaruvchisi orqali ko'rsating.

Personajlarning (Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi, hisobchi-bot, stajyor Sia, stajyor Moa, X1–X3) ismlari, sozlamalari va rasm mualliflik huquqi Ahn Sangsunga tegishli, ruxsatsiz foydalanib bo'lmaydi.

---

<a id="en"></a>

# Neural Vision Lab — How a neural network "sees" a cat (neural_see_lab)

> How does one photo become numbers, then lines, then ears, eyes, and mouth, until it outputs the answer "cat"?

The Doctor has announced a pop quiz for tomorrow morning. The scope is the four stages of "How neural networks see us." Four main questions, plus one bonus.
Intern 1 Sia, who struggles with numbers, and Intern 2 Moa, who finds it hard to explain "why" in words, prepare with the assistant Haru.
The question writers, the Doctor (principles and traps), the Fruit Fly Researcher (comparison with living eyes), and AbaBot (direct calculation), provide the question guide, while the unreleased team members X1–X3 carry the teaching aids (pixel grid, filter cards, pooling sieve, part stickers) and help the session along.

- Site: https://adminmrobo.github.io/neural_see_lab/index.en.html
- Repository: https://github.com/adminmrobo/neural_see_lab
- Field: Artificial intelligence (computer vision · convolutional neural networks)
- Reference video: the four-stage flow of a short video you provided, "HOW A NEURAL NET SEES · PART 8" (about 20 seconds, no creator credit). The pictures, numbers, code, and dialogue were newly made by this lab.

Text · Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is a supported one, it switches you to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open directly in that language.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (one page · `index.html`)

| Contents | Content | Experiment tools |
|---|---|---|
| For first-time visitors · question guide · the big picture | Three-line summary, the question-writing direction of the three question writers, the two interns' weak spots with Haru's prescription, and the step-by-question correspondence table | — |
| 1 A photo is a grid of numbers (quiz question 1) | One darkness number per pixel, 16×16 = 256 numbers | Pixel grid (click pixels to change them) |
| 2 A 3×3 filter scans 196 positions (quiz question 2) | Multiply and add; the sign is direction, the size is strength | Filter scan (4 filter cards, play or one step at a time) |
| 3 ReLU and pooling (quiz question 3) | Negatives become 0; the maximum of each 2×2 block; 14×14 → 7×7 | ReLU switch · pooling sieve (max vs average) |
| 4 Deeper layers see parts, then the whole (quiz question 4) | Field of view 3 → 18; it's the position, not just the number of parts | Field-of-view bar · part judging (scrambled cat) |
| Showdown | A cat shifted by one pixel: pooled map vs unpooled map | Choose the direction to shift |
| Pop quiz | 4 quiz questions + bonus, answers entered and graded (not saved), per-question explanations and the step to revisit | — |
| Summary · outro · knowledge index · package | One sheet for the night before the test, the limits of the analogy, and what to study next (backpropagation) | Index search, download ontology and bibliography |

## Key numbers (reproduced by `code/analysis.py`)

| Item | Value |
|---|---|
| Numbers in the 16×16 picture / positions where the 3×3 filter stops | 256 / 196 positions (14×14) |
| Hand calculation example (vertical edge filter) | Position 15 +2.5, position 71 −3.0 (edges in opposite directions) |
| Vertical edge map of the cat: positive / negative | 59 positions / 59 positions |
| Map similarity for the cat shifted by one pixel (right · down) | With pooling 83.4% · 83.8% / without pooling 64.4% · 49.5% |
| Cat shifted by two pixels (right) | With pooling 64.3% / without pooling 37.1% |
| Field of view (1st-layer filter → 3rd-layer filter) | 3 → 4 → 8 → 10 → 18 |
| Part judging (parts found · count judgment · position judgment) | Cat 5·○·○ / scrambled cat 5·○·× / house 3·×·× / cup 1·×·× |

## Data and number display principles

- The four pictures (cat, house, cup, scrambled cat) are 16×16 illustrative drawings made with darkness values of 0, 0.5, and 1.
- The four filters are the Sobel filters chosen by a person (vertical and horizontal) and their opposites. Real neural network filters number in the dozens to hundreds and are set through learning.
- The part detectors are models made by cutting out the ear, eye, and mouth positions from the cat's pooled map. The 80% "found" threshold and the judging rules (4 or more parts / order ear → eye → mouth and left-right placement) are also chosen by a person for illustration.
- Every experiment on the page is computed directly in the browser by `build/nsee.js`, and the same calculation is recorded to `data/results.json` by `code/analysis.py`. `build/check_numbers.js` checks that the two match.

## Folder

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Rebuild

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Character art is taken from the character pack in `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). If you have downloaded it elsewhere, tell me the path via the `LAB_PACK` environment variable.

The names, settings, and artwork copyright of the characters (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, and X1–X3) belong to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 神经网络如何看 实验室 — 神经网络究竟如何“看”猫 (neural_see_lab)

> 一张照片如何变成数字，再变成线条，又变成耳朵、眼睛和嘴，最后得出“猫”这个答案？

博士预告了明早的小测验。范围是《神经网络如何“看”我们》的四个步骤，正式题 4 道，加分题 1 道。
不擅长数字的实习生西娅和说不清“为什么”的实习生茉雅，与助手 Haru 一起备考。
出题委员博士（原理与陷阱）、果蝇研究员（生物的眼睛对比）、算盘宝（直接计算）给出出题指南，未公开的伙伴 X1~X3 搬运教具（像素网格板、滤波卡、池化筛、部件贴纸）推进进程。

- 网站：https://adminmrobo.github.io/neural_see_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/neural_see_lab
- 领域：人工智能（计算机视觉 · 卷积神经网络）
- 参考视频：用户提供的短视频《HOW A NEURAL NET SEES · PART 8》（约 20 秒，未标注制作者）的四步流程。图、数字、代码和台词均由本实验室重新制作。

作者 · 安相善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（单页 · `index.html`）

| 目录 | 内容 | 实验工具 |
|---|---|---|
| 致初次到访者 · 出题指南 · 全局概览 | 三句话总结、三位出题委员的出题方向、两位实习生的弱点与 Haru 的处方、题目与步骤对照表 | — |
| 1 照片是数字网格（测验第 1 题） | 每个像素一个深浅数字，16×16 = 256 个 | 像素网格板（点击像素即可修改） |
| 2 3×3 滤波器扫过 196 个位置（测验第 2 题） | 相乘再相加，符号表示方向，大小表示强度 | 滤波器扫描（滤波卡 4 张，播放·逐格移动） |
| 3 ReLU 与池化（测验第 3 题） | 负数变 0，每 2×2 取最大值，14×14 → 7×7 | ReLU 开关·池化筛（最大值 vs 平均值） |
| 4 深层从部件到整体（测验第 4 题） | 视野范围 3 → 18，看的是位置而不只是零件个数 | 视野范围条 · 部件判定（被打乱的猫） |
| 对决 | 猫平移 1 个像素：池化后的图 vs 未池化的图 | 选择移动方向 |
| 正式测验 | 4 道小测验 + 加分题，输入即评分（不保存），逐题解析与应回到的步骤 | — |
| 总结 · 结语 · 知识索引 · 文献包 | 考前一晚的小结，类比的局限，下一步学习（反向传播） | 索引搜索，下载本体·文献 |

## 关键数字（复现 `code/analysis.py`）

| 内容 | 数值 |
|---|---|
| 16×16 图的数字 / 3×3 滤波器停留的位置 | 256 个 / 196 个位置（14×14） |
| 手算示例（竖向边界滤波器） | 位置 15 号 +2.5，位置 71 号 −3.0（方向相反的边界） |
| 猫的竖向边界图：正值 / 负值 | 59 处 / 59 处 |
| 猫平移 1 个像素后的图相似度（右 · 下） | 池化 83.4% · 83.8% / 不池化 64.4% · 49.5% |
| 猫平移 2 个像素（右） | 池化 64.3% / 不池化 37.1% |
| 视野范围（1 层滤波器 → 3 层滤波器） | 3 → 4 → 8 → 10 → 18 |
| 部件判定（找到的部件 · 数量判定 · 位置判定） | 猫 5·○·○ / 被打乱的猫 5·○·× / 房子 3·×·× / 杯子 1·×·× |

## 数据与数字显示原则

- 四张图（猫、房子、杯子、被打乱的猫）为 16×16，深浅取 0·0.5·1，仅供说明。
- 四个滤波器是人工设定的索贝尔滤波器（竖向、横向）及其反向。真实神经网络的滤波器有数十到数百个，由学习决定。
- 部件检测器是从猫的池化图中截取耳朵、眼睛、嘴的位置制作的范例；“找到”阈值 80% 与判定规则（数量 4 个以上 / 耳→眼→嘴的顺序与左右排布）也是人工设定，仅供说明。
- 页面中的所有实验都由 `build/nsee.js` 在浏览器中直接计算，同样的计算由 `code/analysis.py` 输出到 `data/results.json`。`build/check_numbers.js` 会核对两者是否一致。

## 文件夹

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

角色插画取自 `adminmrobo/ahnboat_lab_explainer` 的角色包（`packs/character/character_pack`）。如果你已下载到其他位置，请通过 `LAB_PACK` 环境变量告知路径。

角色（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# ニューラルネットワークが見る仕組みラボ — ニューラルネットは猫をどう「見る」のか (neural_see_lab)

> 一枚の写真が数字になり、線になり、耳・目・口になって、「猫」という答えが出てくるまでに何が起きているのか？

博士が明朝の小テストを予告しました。範囲は「ニューラルネットワークが私たちを『見る』仕組み」の4段階、本問4問とボーナス1問。
数字が苦手なインターンのシアと、「なぜ」を言葉にしにくいインターンのモアが、助手のハルと一緒に準備します。
出題委員の博士（原理と落とし穴）・ショウジョウバエ研究員（生き物の目との比較）・アバボット（直接計算）が出題ガイドを出し、未公開の仲間X1〜X3が教材（ピクセルの格子板・フィルターカード・プーリングのふるい・部品シール）を運んで進行を助けます。

- サイト：https://adminmrobo.github.io/neural_see_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/neural_see_lab
- 分野：人工知能（コンピュータビジョン · 畳み込みニューラルネットワーク）
- 参考動画：利用者が提供した短い動画「HOW A NEURAL NET SEES · PART 8」（約20秒、制作者表記なし）の4段階の流れ。図・数字・コード・台詞はこのラボが新たに作りました。

文 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（1ページ · `index.html`）

| 目次 | 内容 | 実験ツール |
|---|---|---|
| はじめての方へ · 出題ガイド · 全体像 | 3行要約、出題委員3人の出題の方向、2人のインターンの弱点とハルの処方、問い ↔ 段階の対応表 | — |
| 1 写真は数字の格子 (試験1番) | ピクセルごとに濃さの数字が1つ、16×16 = 256個 | ピクセルの格子板（ピクセルを押して変える） |
| 2 3×3フィルターが196か所を走査する (試験2番) | 掛けて足す、符号は方向・大きさは強さ | フィルターの走査（フィルターカード4枚、再生・1マスずつ） |
| 3 ReLUとプーリング (試験3番) | 負の数は0、2×2ごとに最大値、14×14 → 7×7 | ReLUのスイッチ・プーリングのふるい（最大値 vs 平均） |
| 4 深い層が部品・全体へ (試験4番) | 見る範囲 3 → 18、部品の個数ではなく場所まで | 見る範囲のバー · 部品の判定（ばらばらの猫） |
| 対決 | 1ピクセルずらした猫：プーリングしたマップ vs プーリングなしのマップ | ずらす方向を選ぶ |
| 本番の試験 | 小テスト4問＋ボーナス、入力して採点（保存なし）、問題ごとの解説と戻る段階 | — |
| まとめ · エンディング · 知識索引 · パッケージ | 試験前夜の1枚、たとえの限界、次の勉強（誤差逆伝播法） | 索引の検索、オントロジー・書誌のダウンロード |

## 主な数字（`code/analysis.py` で再現）

| 何 | 値 |
|---|---|
| 16×16の絵の数字 / 3×3フィルターが止まる場所 | 256個 / 196か所 (14×14) |
| 手計算の例（縦の境界フィルター） | 位置15番 +2.5、位置71番 −3.0（反対向きの境界） |
| 猫の縦の境界マップ：正の数 / 負の数 | 59か所 / 59か所 |
| 1ピクセルずらした猫のマップの類似（右 · 下） | プーリングあり 83.4% · 83.8% / プーリングなし 64.4% · 49.5% |
| 2ピクセルずらした猫（右） | プーリングあり 64.3% / プーリングなし 37.1% |
| 見る範囲（1層のフィルター → 3層のフィルター） | 3 → 4 → 8 → 10 → 18 |
| 部品の判定（見つけた部品 · 個数の判定 · 場所の判定） | 猫 5·○·○ / ばらばらの猫 5·○·× / 家 3·×·× / カップ 1·×·× |

## データと数字の表示の原則

- 4枚の絵（猫・家・カップ・ばらばらの猫）は16×16で、濃さ0・0.5・1で作った説明用です。
- フィルター4枚は、人が決めたソーベルフィルター（縦・横）とその反対向きです。実際のニューラルネットワークのフィルターは数十〜数百枚あり、学習で決まります。
- 部品検出器は猫のプーリングマップから耳・目・口の場所を切り出して作った見本で、「見つけた」しきい値80%や判定ルール（個数4つ以上 / 耳 → 目 → 口の順と左右の配置）も説明用に人が決めたものです。
- ページ内のすべての実験は `build/nsee.js` がブラウザで直接計算し、同じ計算を `code/analysis.py` が `data/results.json` に残します。`build/check_numbers.js` が両者が一致するか照合します。

## フォルダ

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

キャラクター画像は `adminmrobo/ahnboat_lab_explainer` のキャラクターパック（`packs/character/character_pack`）から取り込みます。別の場所に保存してある場合は、`LAB_PACK` 環境変数でパスを教えてください。

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）の名前・設定・画像の著作権は アン・サンソン にあり、許可なく使用できません。

---

<a id="uz"></a>

# Neyron tarmoq qanday ko'radi laboratoriyasi — neyron tarmoq mushukni qanday "ko'radi" (neural_see_lab)

> Bir suratning raqamlarga aylanib, chiziqqa, quloq-ko'z-og'izga aylanib, "mushuk" javobi chiqquncha nima bo'ladi?

Doktor ertaga ertalab qisqa test e'lon qildi. Mavzu — "Neyron tarmoq bizni qanday "ko'radi"" to'rt bosqichi; asosiy savollar 4 ta, bonus 1 ta.
Raqamlarga zaif stajyor 1 Sia va "nima uchun"ni so'zlab bera olmaydigan stajyor 2 Moa yordamchi Haru bilan birga tayyorlanadi.
Tuzuvchilar doktor (tamoyil va tuzoqlar), meva pashshasi tadqiqotchisi (ko'z va qiyoslash), hisobchi-bot (to'g'ridan-to'g'ri hisob) tavsiyalar beradi, oshkor etilmagan X1–X3 o'quv vositalarini (piksel panjarasi, filtr kartalari, pooling elagi, qism yopishtiruvchilar) olib keladi.

- Sayt: https://adminmrobo.github.io/neural_see_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/neural_see_lab
- Soha: Sun'iy intellekt (kompyuter ko'rishi · konvolyutsion neyron tarmoqlar)
- Yo'riqnoma videosi: foydalanuvchi bergan qisqa video "HOW A NEURAL NET SEES · PART 8" (taxminan 20 soniya, muallif ko'rsatilmagan) dagi 4 bosqichli oqim. Rasmlar, raqamlar, kod va replikalar bu laboratoriya tomonidan yangidan yaratilgan.

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko'riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banneridan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Tez ochish |
|---|---|---|
| 한국어 | `index.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (bitta sahifa · `index.html`)

| Mundarija | Mazmun | Tajriba vositalari |
|---|---|---|
| Birinchi marta kelganlar uchun · test tuzish yo'riqnomasi · umumiy manzara | 3 qatorli xulosa, uchta tuzuvchining yo'nalishi, ikki stajyorning zaif tomoni va Haruning tavsiyasi, savol ↔ bosqich jadvali | — |
| 1 Surat — raqamlar panjarasi (test 1-savol) | Har pikselga bitta tiniqlik raqami, 16×16 = 256 ta | Piksel panjarasi (pikselni bosib o'zgartirish) |
| 2 3×3 filtr 196 joyni aylanib chiqadi (test 2-savol) | Ko'paytirib qo'shish, ishora — yo'nalish, kattalik — kuch | Filtrni aylantirish (4 ta filtr kartasi, ijro etish · katakma-katak) |
| 3 ReLU va pooling (test 3-savol) | Manfiy — 0, har 2×2 dan maksimal, 14×14 → 7×7 | ReLU kaliti · pooling elagi (maksimal va o'rtacha) |
| 4 Chuqur qatlam qismlardan butungacha (test 4-savol) | Ko'rish doirasi 3 → 18, qismlar soni emas, joylashuvi ham muhim | Ko'rish doirasi tayoqchasi · qism tekshiruvi (aralashgan mushuk) |
| Bellashuv | 1 piksel siljigan mushuk: pooling bilan xarita va pooling-siz xarita | Siljish yo'nalishini tanlang |
| Asosiy test | Test 4 savol + bonus, javobni kiritib baholash (saqlanmaydi), har savol bo'yicha izoh va qaytish bosqichi | — |
| Xulosa · xotima · bilimlar indeksi · to'plam | Imtihon oldidan bir varaq, tasvirning chegarasi, keyingi o'quv (teskari tarqalish) | Indeksni qidirish, ontologiya va bibliografiyani yuklab olish |

## Asosiy raqamlar (`code/analysis.py` bilan qayta hisoblanadi)

| Nima | Qiymat |
|---|---|
| 16×16 rasm raqamlari / 3×3 filtr to'xtaydigan joylar | 256 ta / 196 joy (14×14) |
| Qo'lda hisob (vertikal chegara filtri) | 15-joy +2,5, 71-joy −3,0 (teskari yo'nalishdagi chegara) |
| Mushuk vertikal chegara xaritasi: musbat / manfiy | 59 joy / 59 joy |
| 1 piksel siljigan mushukning xarita o'xshashligi (o'ngga · pastga) | Pooling bilan 83,4% · 83,8% / pooling-siz 64,4% · 49,5% |
| 2 piksel siljigan mushuk (o'ngga) | Pooling bilan 64,3% / pooling-siz 37,1% |
| Ko'rish doirasi (1-qatlam filtri → 3-qatlam filtri) | 3 → 4 → 8 → 10 → 18 |
| Qism tekshiruvi (topilgan qismlar · soni bo'yicha · joylashuv bo'yicha) | Mushuk 5·○·○ / aralashgan mushuk 5·○·× / uy 3·×·× / piyola 1·×·× |

## Ma'lumot va raqamlarni ko'rsatish tamoyili

- To'rtta rasm (mushuk, uy, piyola, aralashgan mushuk) 16×16, qoramtirligi 0·0,5·1 bilan tushuntirish uchun yasalgan.
- To'rtta filtr odam tanlagan Sobel filtri (vertikal, gorizontal) va ularning teskari yo'nalishidir. Haqiqiy neyron tarmoqdagi filtrlar o'nlab-yuzlab bo'ladi va o'rganish orqali aniqlanadi.
- Qism detektori mushukning pooling xaritasidan quloq, ko'z, og'iz joylarini ajratib olingan namunadir; "topildi" chegarasi 80% va tekshiruv qoidalari (qismlar soni 4 tadan ko'p / quloq → ko'z → og'iz tartibi va chap-o'ng joylashuvi) ham tushuntirish uchun odam tomonidan belgilangan.
- Sahifadagi barcha tajribalar `build/nsee.js` orqali brauzerda to'g'ridan-to'g'ri hisoblanadi, xuddi shu hisob `code/analysis.py` orqali `data/results.json` ga yoziladi. `build/check_numbers.js` ikkalasi bir xil ekanini tekshiradi.

## Papka

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Personaj rasmlari `adminmrobo/ahnboat_lab_explainer` dagi personaj to'plamidan (`packs/character/character_pack`) olinadi. Boshqa joyga yuklab olgan bo'lsangiz, yo'lni `LAB_PACK` muhit o'zgaruvchisi orqali ko'rsating.

Personajlarning (Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi, hisobchi-bot, stajyor Sia, stajyor Moa, X1–X3) ismlari, sozlamalari va rasm mualliflik huquqi Ahn Sangsunga tegishli, ruxsatsiz foydalanib bo'lmaydi.

---

<a id="ru"></a>

# Лаборатория «Как нейросеть видит» — как нейросеть «видит» кошку (neural_see_lab)

> Как из одной фотографии получаются числа, линии, уши, глаза и рот и в конце — ответ «кошка»?

Доктор объявил завтрашнюю контрольную. Тема — «Как нейросеть нас „видит“», четыре основных вопроса и один бонус.
Стажёрка Сия, которой трудно даются числа, и стажёрка Моа, которой сложно объяснить «почему», готовятся вместе с ассистенткой Хару.
Составители вопросов — доктор (принципы и ловушки), исследователь-дрозофила (сравнение с глазами живых существ) и АбаБот (прямые вычисления) — дают методические указания, а секретные помощники X1–X3 переносят учебные материалы (сетка пикселей, карточки фильтров, сито пулинга, наклейки с деталями) и помогают ходу занятия.

- Сайт: https://adminmrobo.github.io/neural_see_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/neural_see_lab
- Область: искусственный интеллект (компьютерное зрение · сверточные нейронные сети)
- Видео-источник: короткий ролик «HOW A NEURAL NET SEES · PART 8» (около 20 секунд, автор не указан), предоставленный пользователем, — поток из четырёх этапов. Картинки, числа, код и реплики созданы этой лабораторией заново.

Текст · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Серия доступна в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (одна страница · `index.html`)

| Содержание | Содержание | Экспериментальные инструменты |
|---|---|---|
| Для тех, кто пришёл впервые · руководство для составителя · общая картина | Три строки резюме, направления трёх составителей, слабые места двух стажёров и рецепт Хару, таблица соответствия вопросов и этапов | — |
| 1 Фото — сетка чисел (вопрос 1) | Для каждого пикселя одно число тёмности, 16×16 = 256 штук | Сетка пикселей (нажмите на пиксель, чтобы изменить) |
| 2 Фильтр 3×3 обходит 196 позиций (вопрос 2) | Перемножить и сложить, знак — направление, величина — сила | Обход фильтром (4 карточки фильтров, воспроизведение и шаг по одному пикселю) |
| 3 ReLU и пулинг (вопрос 3) | Отрицательные значения становятся 0, в каждом блоке 2×2 — максимум, 14×14 → 7×7 | Переключатель ReLU · сито пулинга (максимум и среднее) |
| 4 Глубокие слои — детали и целое (вопрос 4) | Поле зрения 3 → 18, важно не количество деталей, а их расположение | Полоса поля зрения · классификация деталей (перемешанная кошка) |
| Соревнование | Кошка, сдвинутая на 1 пиксель: карта с пулингом против карты без пулинга | Выберите направление сдвига |
| Контрольная работа | 4 вопроса и бонус, проверка введённых ответов (не сохраняется), подробные разборы по каждому вопросу и шаг, к которому нужно вернуться | — |
| Итоги · заключение · указатель знаний · пакет | Шпаргалка на вечер перед контрольной, границы аналогии, следующая тема (обратное распространение ошибки) | Поиск по указателю, загрузка онтологии и библиографии |

## Ключевые числа (воспроизводятся `code/analysis.py`)

| Что | Значение |
|---|---|
| Числа в картинке 16×16 / позиции остановки фильтра 3×3 | 256 / 196 позиций (14×14) |
| Пример ручного расчёта (фильтр вертикальных границ) | Позиция 15: +2.5, позиция 71: −3.0 (граница противоположного направления) |
| Карта вертикальных границ кошки: положительные / отрицательные | 59 / 59 позиций |
| Сходство карты кошки, сдвинутой на 1 пиксель (вправо · вниз) | С пулингом 83.4% · 83.8% / без пулинга 64.4% · 49.5% |
| Кошка, сдвинутая на 2 пикселя (вправо) | С пулингом 64.3% / без пулинга 37.1% |
| Поле зрения (фильтр 1-го слоя → фильтр 3-го слоя) | 3 → 4 → 8 → 10 → 18 |
| Классификация деталей (найденные детали · подсчёт · проверка расположения) | Кошка 5·○·○ / перемешанная кошка 5·○·× / дом 3·×·× / чашка 1·×·× |

## Принцип данных и чисел

- Четыре картинки (кошка, дом, чашка, перемешанная кошка) размером 16×16 с тёмностью 0, 0.5 и 1 созданы для объяснения.
- Четыре фильтра — это фильтры Собеля, выбранные человеком (вертикальный и горизонтальный) и их противоположные варианты. У настоящих нейросетей фильтров десятки–сотни, и они подбираются обучением.
- Детектор деталей — учебный образец, вырезанный из карты пулинга кошки по местам ушей, глаз и рта. Порог «найдено» 80% и правила классификации (4 и более деталей / порядок ухо → глаз → рот и их расположение слева направо) также заданы человеком для объяснения.
- Все эксперименты страницы считает `build/nsee.js` прямо в браузере, а тот же расчёт в `code/analysis.py` сохраняет в `data/results.json`. `build/check_numbers.js` сверяет, что результаты совпадают.

## Папка

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Как пересобрать

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Картинки персонажей берутся из набора персонажей репозитория `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). Если вы скачали его в другое место, укажите путь переменной окружения `LAB_PACK`.

Имена, описания и изображения персонажей (доктор, ассистентка Хару, исследователь-дрозофила, АбаБот, стажёрка Сия, стажёрка Моа, X1–X3) принадлежат Ан Сансуну; без разрешения их использование запрещено.

---

<a id="vi"></a>

# Phòng thí nghiệm Mạng nơ-ron nhìn thế nào — Mạng nơ-ron "nhìn" con mèo ra sao (neural_see_lab)

> Một bức ảnh biến thành các con số, rồi thành đường nét, rồi thành tai·mắt·miệng, và cuối cùng ra đáp án "mèo" — chuyện gì xảy ra ở giữa?

Tiến sĩ đã báo bài kiểm tra ngắn sáng mai. Phạm vi là bốn bước của "cách mạng nơ-ron nhìn chúng ta", gồm 4 câu chính và 1 điểm thưởng.
Trợ lý tập sự Sia dễ vấp với số và Moa khó nói được "vì sao" bằng lời, cùng trợ lý Haru chuẩn bị bài.
Các người ra đề Tiến sĩ (nguyên lý và bẫy), Ruồi giấm (so với mắt sinh học) và AbaBot (tự tính toán) đưa hướng dẫn ra đề; các nhân vật bí mật X1–X3 mang đồ dùng (lưới điểm ảnh, thẻ bộ lọc, rây gộp, nhãn bộ phận) và hỗ trợ tiến trình.

- Trang web: https://adminmrobo.github.io/neural_see_lab/index.vi.html
- Kho lưu trữ: https://github.com/adminmrobo/neural_see_lab
- Lĩnh vực: Trí tuệ nhân tạo (thị giác máy tính · mạng nơ-ron tích chập)
- Video tham khảo: luồng 4 bước của video ngắn do người dùng cung cấp "HOW A NEURAL NET SEES · PART 8" (khoảng 20 giây, không ghi tác giả). Hình, số, mã và lời thoại do phòng thí nghiệm này tạo mới.

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 Chọn ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào sau địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (một trang · `index.html`)

| Mục lục | Nội dung | Công cụ thí nghiệm |
|---|---|---|
| Gửi người mới · hướng dẫn ra đề · bức tranh lớn | Tóm tắt 3 dòng, hướng ra đề của ba người ra đề, điểm yếu của hai trợ lý tập sự và cách xử lý của Haru, bảng đối chiếu câu hỏi ↔ bước | — |
| 1 Ảnh là lưới số (câu 1) | Mỗi điểm ảnh một số đậm nhạt, 16×16 = 256 | Lưới điểm ảnh (bấm điểm để đổi) |
| 2 Bộ lọc 3×3 quét 196 vị trí (câu 2) | Nhân rồi cộng, dấu là hướng·độ lớn là cường độ | Quét bộ lọc (4 thẻ bộ lọc, phát·từng ô một) |
| 3 ReLU và gộp (câu 3) | Số âm thành 0, mỗi ô 2×2 lấy cực đại, 14×14 → 7×7 | Công tắc ReLU · rây gộp (cực đại vs trung bình) |
| 4 Lớp sâu thành bộ phận·tổng thể (câu 4) | Vùng nhìn 3 → 18, xét vị trí chứ không chỉ số lượng bộ phận | Thanh vùng nhìn · phân loại bộ phận (mèo bị xáo trộn) |
| Đối đầu | Mèo dịch 1 điểm ảnh: bản đồ có gộp vs bản đồ không gộp | Chọn hướng dịch |
| Bài kiểm tra | 4 câu chính + điểm thưởng, chấm điểm nhập tay (không lưu), giải thích từng câu và bước cần quay lại | — |
| Tổng kết · lời kết · chỉ mục tri thức · gói | Một trang ghi chú đêm trước kỳ thi, giới hạn của phép ví von, bài học kế tiếp (lan truyền ngược) | Tìm trong chỉ mục, tải gói ontology·thư mục |

## Số liệu chính (tái tạo bằng `code/analysis.py`)

| Gì | Giá trị |
|---|---|
| Số của ảnh 16×16 / vị trí dừng của bộ lọc 3×3 | 256 số / 196 vị trí (14×14) |
| Ví dụ tính tay (bộ lọc biên dọc) | Vị trí 15 +2,5, vị trí 71 −3,0 (biên ngược hướng) |
| Bản đồ biên dọc của mèo: dương / âm | 59 vị trí / 59 vị trí |
| Độ tương đồng bản đồ của mèo dịch 1 điểm ảnh (phải · dưới) | Có gộp 83,4% · 83,8% / Không gộp 64,4% · 49,5% |
| Mèo dịch 2 điểm ảnh (phải) | Có gộp 64,3% / Không gộp 37,1% |
| Vùng nhìn (bộ lọc lớp 1 → bộ lọc lớp 3) | 3 → 4 → 8 → 10 → 18 |
| Phân loại bộ phận (bộ phận tìm được · phán theo số lượng · phán theo vị trí) | Mèo 5·○·○ / Mèo bị xáo trộn 5·○·× / Nhà 3·×·× / Cốc 1·×·× |

## Nguyên tắc dữ liệu và hiển thị số

- Bốn ảnh (mèo·nhà·cốc·mèo bị xáo trộn) có kích thước 16×16, độ đậm 0·0,5·1, chỉ dùng để giải thích.
- Bốn bộ lọc là bộ lọc Sobel do người chọn (dọc·ngang) và các bản đảo ngược. Bộ lọc của mạng nơ-ron thực tế có hàng chục đến hàng trăm cái và được xác định khi học.
- Bộ dò bộ phận là mẫu cắt các vị trí tai·mắt·miệng từ bản đồ gộp của mèo, ngưỡng "tìm thấy" 80% và quy tắc phán (số lượng từ 4 trở lên / thứ tự tai → mắt → miệng và bố cục trái phải) cũng do người đặt để giải thích.
- Mọi thí nghiệm trên trang đều được `build/nsee.js` tính trực tiếp trên trình duyệt, còn `code/analysis.py` tính lại cùng phép tính và ghi vào `data/results.json`. `build/check_numbers.js` kiểm tra hai bên có khớp nhau không.

## Thư mục

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Cách dựng lại

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Hình nhân vật được lấy từ bộ nhân vật (`packs/character/character_pack`) của `adminmrobo/ahnboat_lab_explainer`. Nếu bạn đã tải về nơi khác, hãy chỉ đường dẫn bằng biến môi trường `LAB_PACK`.

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ, trợ lý Haru, Ruồi giấm, AbaBot, trợ lý tập sự Sia, Moa và X1–X3) thuộc về Ahn Sangsun và không được sử dụng khi chưa được cho phép.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория «Как нейросеть видит» — как нейросеть «видит» кошку (neural_see_lab)

> Как из одной фотографии получаются числа, линии, уши, глаза и рот и в конце — ответ «кошка»?

Доктор объявил завтрашнюю контрольную. Тема — «Как нейросеть нас „видит“», четыре основных вопроса и один бонус.
Стажёрка Сия, которой трудно даются числа, и стажёрка Моа, которой сложно объяснить «почему», готовятся вместе с ассистенткой Хару.
Составители вопросов — доктор (принципы и ловушки), исследователь-дрозофила (сравнение с глазами живых существ) и АбаБот (прямые вычисления) — дают методические указания, а секретные помощники X1–X3 переносят учебные материалы (сетка пикселей, карточки фильтров, сито пулинга, наклейки с деталями) и помогают ходу занятия.

- Сайт: https://adminmrobo.github.io/neural_see_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/neural_see_lab
- Область: искусственный интеллект (компьютерное зрение · сверточные нейронные сети)
- Видео-источник: короткий ролик «HOW A NEURAL NET SEES · PART 8» (около 20 секунд, автор не указан), предоставленный пользователем, — поток из четырёх этапов. Картинки, числа, код и реплики созданы этой лабораторией заново.

Текст · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Серия доступна в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (одна страница · `index.html`)

| Содержание | Содержание | Экспериментальные инструменты |
|---|---|---|
| Для тех, кто пришёл впервые · руководство для составителя · общая картина | Три строки резюме, направления трёх составителей, слабые места двух стажёров и рецепт Хару, таблица соответствия вопросов и этапов | — |
| 1 Фото — сетка чисел (вопрос 1) | Для каждого пикселя одно число тёмности, 16×16 = 256 штук | Сетка пикселей (нажмите на пиксель, чтобы изменить) |
| 2 Фильтр 3×3 обходит 196 позиций (вопрос 2) | Перемножить и сложить, знак — направление, величина — сила | Обход фильтром (4 карточки фильтров, воспроизведение и шаг по одному пикселю) |
| 3 ReLU и пулинг (вопрос 3) | Отрицательные значения становятся 0, в каждом блоке 2×2 — максимум, 14×14 → 7×7 | Переключатель ReLU · сито пулинга (максимум и среднее) |
| 4 Глубокие слои — детали и целое (вопрос 4) | Поле зрения 3 → 18, важно не количество деталей, а их расположение | Полоса поля зрения · классификация деталей (перемешанная кошка) |
| Соревнование | Кошка, сдвинутая на 1 пиксель: карта с пулингом против карты без пулинга | Выберите направление сдвига |
| Контрольная работа | 4 вопроса и бонус, проверка введённых ответов (не сохраняется), подробные разборы по каждому вопросу и шаг, к которому нужно вернуться | — |
| Итоги · заключение · указатель знаний · пакет | Шпаргалка на вечер перед контрольной, границы аналогии, следующая тема (обратное распространение ошибки) | Поиск по указателю, загрузка онтологии и библиографии |

## Ключевые числа (воспроизводятся `code/analysis.py`)

| Что | Значение |
|---|---|
| Числа в картинке 16×16 / позиции остановки фильтра 3×3 | 256 / 196 позиций (14×14) |
| Пример ручного расчёта (фильтр вертикальных границ) | Позиция 15: +2.5, позиция 71: −3.0 (граница противоположного направления) |
| Карта вертикальных границ кошки: положительные / отрицательные | 59 / 59 позиций |
| Сходство карты кошки, сдвинутой на 1 пиксель (вправо · вниз) | С пулингом 83.4% · 83.8% / без пулинга 64.4% · 49.5% |
| Кошка, сдвинутая на 2 пикселя (вправо) | С пулингом 64.3% / без пулинга 37.1% |
| Поле зрения (фильтр 1-го слоя → фильтр 3-го слоя) | 3 → 4 → 8 → 10 → 18 |
| Классификация деталей (найденные детали · подсчёт · проверка расположения) | Кошка 5·○·○ / перемешанная кошка 5·○·× / дом 3·×·× / чашка 1·×·× |

## Принцип данных и чисел

- Четыре картинки (кошка, дом, чашка, перемешанная кошка) размером 16×16 с тёмностью 0, 0.5 и 1 созданы для объяснения.
- Четыре фильтра — это фильтры Собеля, выбранные человеком (вертикальный и горизонтальный) и их противоположные варианты. У настоящих нейросетей фильтров десятки–сотни, и они подбираются обучением.
- Детектор деталей — учебный образец, вырезанный из карты пулинга кошки по местам ушей, глаз и рта. Порог «найдено» 80% и правила классификации (4 и более деталей / порядок ухо → глаз → рот и их расположение слева направо) также заданы человеком для объяснения.
- Все эксперименты страницы считает `build/nsee.js` прямо в браузере, а тот же расчёт в `code/analysis.py` сохраняет в `data/results.json`. `build/check_numbers.js` сверяет, что результаты совпадают.

## Папка

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Как пересобрать

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Картинки персонажей берутся из набора персонажей репозитория `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). Если вы скачали его в другое место, укажите путь переменной окружения `LAB_PACK`.

Имена, описания и изображения персонажей (доктор, ассистентка Хару, исследователь-дрозофила, АбаБот, стажёрка Сия, стажёрка Моа, X1–X3) принадлежат Ан Сансуну; без разрешения их использование запрещено.

---

<a id="en"></a>

# Neural Vision Lab — How a neural network "sees" a cat (neural_see_lab)

> How does one photo become numbers, then lines, then ears, eyes, and mouth, until it outputs the answer "cat"?

The Doctor has announced a pop quiz for tomorrow morning. The scope is the four stages of "How neural networks see us." Four main questions, plus one bonus.
Intern 1 Sia, who struggles with numbers, and Intern 2 Moa, who finds it hard to explain "why" in words, prepare with the assistant Haru.
The question writers, the Doctor (principles and traps), the Fruit Fly Researcher (comparison with living eyes), and AbaBot (direct calculation), provide the question guide, while the unreleased team members X1–X3 carry the teaching aids (pixel grid, filter cards, pooling sieve, part stickers) and help the session along.

- Site: https://adminmrobo.github.io/neural_see_lab/index.en.html
- Repository: https://github.com/adminmrobo/neural_see_lab
- Field: Artificial intelligence (computer vision · convolutional neural networks)
- Reference video: the four-stage flow of a short video you provided, "HOW A NEURAL NET SEES · PART 8" (about 20 seconds, no creator credit). The pictures, numbers, code, and dialogue were newly made by this lab.

Text · Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is a supported one, it switches you to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open directly in that language.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (one page · `index.html`)

| Contents | Content | Experiment tools |
|---|---|---|
| For first-time visitors · question guide · the big picture | Three-line summary, the question-writing direction of the three question writers, the two interns' weak spots with Haru's prescription, and the step-by-question correspondence table | — |
| 1 A photo is a grid of numbers (quiz question 1) | One darkness number per pixel, 16×16 = 256 numbers | Pixel grid (click pixels to change them) |
| 2 A 3×3 filter scans 196 positions (quiz question 2) | Multiply and add; the sign is direction, the size is strength | Filter scan (4 filter cards, play or one step at a time) |
| 3 ReLU and pooling (quiz question 3) | Negatives become 0; the maximum of each 2×2 block; 14×14 → 7×7 | ReLU switch · pooling sieve (max vs average) |
| 4 Deeper layers see parts, then the whole (quiz question 4) | Field of view 3 → 18; it's the position, not just the number of parts | Field-of-view bar · part judging (scrambled cat) |
| Showdown | A cat shifted by one pixel: pooled map vs unpooled map | Choose the direction to shift |
| Pop quiz | 4 quiz questions + bonus, answers entered and graded (not saved), per-question explanations and the step to revisit | — |
| Summary · outro · knowledge index · package | One sheet for the night before the test, the limits of the analogy, and what to study next (backpropagation) | Index search, download ontology and bibliography |

## Key numbers (reproduced by `code/analysis.py`)

| Item | Value |
|---|---|
| Numbers in the 16×16 picture / positions where the 3×3 filter stops | 256 / 196 positions (14×14) |
| Hand calculation example (vertical edge filter) | Position 15 +2.5, position 71 −3.0 (edges in opposite directions) |
| Vertical edge map of the cat: positive / negative | 59 positions / 59 positions |
| Map similarity for the cat shifted by one pixel (right · down) | With pooling 83.4% · 83.8% / without pooling 64.4% · 49.5% |
| Cat shifted by two pixels (right) | With pooling 64.3% / without pooling 37.1% |
| Field of view (1st-layer filter → 3rd-layer filter) | 3 → 4 → 8 → 10 → 18 |
| Part judging (parts found · count judgment · position judgment) | Cat 5·○·○ / scrambled cat 5·○·× / house 3·×·× / cup 1·×·× |

## Data and number display principles

- The four pictures (cat, house, cup, scrambled cat) are 16×16 illustrative drawings made with darkness values of 0, 0.5, and 1.
- The four filters are the Sobel filters chosen by a person (vertical and horizontal) and their opposites. Real neural network filters number in the dozens to hundreds and are set through learning.
- The part detectors are models made by cutting out the ear, eye, and mouth positions from the cat's pooled map. The 80% "found" threshold and the judging rules (4 or more parts / order ear → eye → mouth and left-right placement) are also chosen by a person for illustration.
- Every experiment on the page is computed directly in the browser by `build/nsee.js`, and the same calculation is recorded to `data/results.json` by `code/analysis.py`. `build/check_numbers.js` checks that the two match.

## Folder

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Rebuild

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Character art is taken from the character pack in `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). If you have downloaded it elsewhere, tell me the path via the `LAB_PACK` environment variable.

The names, settings, and artwork copyright of the characters (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, and X1–X3) belong to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 神经网络如何看 实验室 — 神经网络究竟如何“看”猫 (neural_see_lab)

> 一张照片如何变成数字，再变成线条，又变成耳朵、眼睛和嘴，最后得出“猫”这个答案？

博士预告了明早的小测验。范围是《神经网络如何“看”我们》的四个步骤，正式题 4 道，加分题 1 道。
不擅长数字的实习生西娅和说不清“为什么”的实习生茉雅，与助手 Haru 一起备考。
出题委员博士（原理与陷阱）、果蝇研究员（生物的眼睛对比）、算盘宝（直接计算）给出出题指南，未公开的伙伴 X1~X3 搬运教具（像素网格板、滤波卡、池化筛、部件贴纸）推进进程。

- 网站：https://adminmrobo.github.io/neural_see_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/neural_see_lab
- 领域：人工智能（计算机视觉 · 卷积神经网络）
- 参考视频：用户提供的短视频《HOW A NEURAL NET SEES · PART 8》（约 20 秒，未标注制作者）的四步流程。图、数字、代码和台词均由本实验室重新制作。

作者 · 安相善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（单页 · `index.html`）

| 目录 | 内容 | 实验工具 |
|---|---|---|
| 致初次到访者 · 出题指南 · 全局概览 | 三句话总结、三位出题委员的出题方向、两位实习生的弱点与 Haru 的处方、题目与步骤对照表 | — |
| 1 照片是数字网格（测验第 1 题） | 每个像素一个深浅数字，16×16 = 256 个 | 像素网格板（点击像素即可修改） |
| 2 3×3 滤波器扫过 196 个位置（测验第 2 题） | 相乘再相加，符号表示方向，大小表示强度 | 滤波器扫描（滤波卡 4 张，播放·逐格移动） |
| 3 ReLU 与池化（测验第 3 题） | 负数变 0，每 2×2 取最大值，14×14 → 7×7 | ReLU 开关·池化筛（最大值 vs 平均值） |
| 4 深层从部件到整体（测验第 4 题） | 视野范围 3 → 18，看的是位置而不只是零件个数 | 视野范围条 · 部件判定（被打乱的猫） |
| 对决 | 猫平移 1 个像素：池化后的图 vs 未池化的图 | 选择移动方向 |
| 正式测验 | 4 道小测验 + 加分题，输入即评分（不保存），逐题解析与应回到的步骤 | — |
| 总结 · 结语 · 知识索引 · 文献包 | 考前一晚的小结，类比的局限，下一步学习（反向传播） | 索引搜索，下载本体·文献 |

## 关键数字（复现 `code/analysis.py`）

| 内容 | 数值 |
|---|---|
| 16×16 图的数字 / 3×3 滤波器停留的位置 | 256 个 / 196 个位置（14×14） |
| 手算示例（竖向边界滤波器） | 位置 15 号 +2.5，位置 71 号 −3.0（方向相反的边界） |
| 猫的竖向边界图：正值 / 负值 | 59 处 / 59 处 |
| 猫平移 1 个像素后的图相似度（右 · 下） | 池化 83.4% · 83.8% / 不池化 64.4% · 49.5% |
| 猫平移 2 个像素（右） | 池化 64.3% / 不池化 37.1% |
| 视野范围（1 层滤波器 → 3 层滤波器） | 3 → 4 → 8 → 10 → 18 |
| 部件判定（找到的部件 · 数量判定 · 位置判定） | 猫 5·○·○ / 被打乱的猫 5·○·× / 房子 3·×·× / 杯子 1·×·× |

## 数据与数字显示原则

- 四张图（猫、房子、杯子、被打乱的猫）为 16×16，深浅取 0·0.5·1，仅供说明。
- 四个滤波器是人工设定的索贝尔滤波器（竖向、横向）及其反向。真实神经网络的滤波器有数十到数百个，由学习决定。
- 部件检测器是从猫的池化图中截取耳朵、眼睛、嘴的位置制作的范例；“找到”阈值 80% 与判定规则（数量 4 个以上 / 耳→眼→嘴的顺序与左右排布）也是人工设定，仅供说明。
- 页面中的所有实验都由 `build/nsee.js` 在浏览器中直接计算，同样的计算由 `code/analysis.py` 输出到 `data/results.json`。`build/check_numbers.js` 会核对两者是否一致。

## 文件夹

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

角色插画取自 `adminmrobo/ahnboat_lab_explainer` 的角色包（`packs/character/character_pack`）。如果你已下载到其他位置，请通过 `LAB_PACK` 环境变量告知路径。

角色（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# ニューラルネットワークが見る仕組みラボ — ニューラルネットは猫をどう「見る」のか (neural_see_lab)

> 一枚の写真が数字になり、線になり、耳・目・口になって、「猫」という答えが出てくるまでに何が起きているのか？

博士が明朝の小テストを予告しました。範囲は「ニューラルネットワークが私たちを『見る』仕組み」の4段階、本問4問とボーナス1問。
数字が苦手なインターンのシアと、「なぜ」を言葉にしにくいインターンのモアが、助手のハルと一緒に準備します。
出題委員の博士（原理と落とし穴）・ショウジョウバエ研究員（生き物の目との比較）・アバボット（直接計算）が出題ガイドを出し、未公開の仲間X1〜X3が教材（ピクセルの格子板・フィルターカード・プーリングのふるい・部品シール）を運んで進行を助けます。

- サイト：https://adminmrobo.github.io/neural_see_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/neural_see_lab
- 分野：人工知能（コンピュータビジョン · 畳み込みニューラルネットワーク）
- 参考動画：利用者が提供した短い動画「HOW A NEURAL NET SEES · PART 8」（約20秒、制作者表記なし）の4段階の流れ。図・数字・コード・台詞はこのラボが新たに作りました。

文 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（1ページ · `index.html`）

| 目次 | 内容 | 実験ツール |
|---|---|---|
| はじめての方へ · 出題ガイド · 全体像 | 3行要約、出題委員3人の出題の方向、2人のインターンの弱点とハルの処方、問い ↔ 段階の対応表 | — |
| 1 写真は数字の格子 (試験1番) | ピクセルごとに濃さの数字が1つ、16×16 = 256個 | ピクセルの格子板（ピクセルを押して変える） |
| 2 3×3フィルターが196か所を走査する (試験2番) | 掛けて足す、符号は方向・大きさは強さ | フィルターの走査（フィルターカード4枚、再生・1マスずつ） |
| 3 ReLUとプーリング (試験3番) | 負の数は0、2×2ごとに最大値、14×14 → 7×7 | ReLUのスイッチ・プーリングのふるい（最大値 vs 平均） |
| 4 深い層が部品・全体へ (試験4番) | 見る範囲 3 → 18、部品の個数ではなく場所まで | 見る範囲のバー · 部品の判定（ばらばらの猫） |
| 対決 | 1ピクセルずらした猫：プーリングしたマップ vs プーリングなしのマップ | ずらす方向を選ぶ |
| 本番の試験 | 小テスト4問＋ボーナス、入力して採点（保存なし）、問題ごとの解説と戻る段階 | — |
| まとめ · エンディング · 知識索引 · パッケージ | 試験前夜の1枚、たとえの限界、次の勉強（誤差逆伝播法） | 索引の検索、オントロジー・書誌のダウンロード |

## 主な数字（`code/analysis.py` で再現）

| 何 | 値 |
|---|---|
| 16×16の絵の数字 / 3×3フィルターが止まる場所 | 256個 / 196か所 (14×14) |
| 手計算の例（縦の境界フィルター） | 位置15番 +2.5、位置71番 −3.0（反対向きの境界） |
| 猫の縦の境界マップ：正の数 / 負の数 | 59か所 / 59か所 |
| 1ピクセルずらした猫のマップの類似（右 · 下） | プーリングあり 83.4% · 83.8% / プーリングなし 64.4% · 49.5% |
| 2ピクセルずらした猫（右） | プーリングあり 64.3% / プーリングなし 37.1% |
| 見る範囲（1層のフィルター → 3層のフィルター） | 3 → 4 → 8 → 10 → 18 |
| 部品の判定（見つけた部品 · 個数の判定 · 場所の判定） | 猫 5·○·○ / ばらばらの猫 5·○·× / 家 3·×·× / カップ 1·×·× |

## データと数字の表示の原則

- 4枚の絵（猫・家・カップ・ばらばらの猫）は16×16で、濃さ0・0.5・1で作った説明用です。
- フィルター4枚は、人が決めたソーベルフィルター（縦・横）とその反対向きです。実際のニューラルネットワークのフィルターは数十〜数百枚あり、学習で決まります。
- 部品検出器は猫のプーリングマップから耳・目・口の場所を切り出して作った見本で、「見つけた」しきい値80%や判定ルール（個数4つ以上 / 耳 → 目 → 口の順と左右の配置）も説明用に人が決めたものです。
- ページ内のすべての実験は `build/nsee.js` がブラウザで直接計算し、同じ計算を `code/analysis.py` が `data/results.json` に残します。`build/check_numbers.js` が両者が一致するか照合します。

## フォルダ

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

キャラクター画像は `adminmrobo/ahnboat_lab_explainer` のキャラクターパック（`packs/character/character_pack`）から取り込みます。別の場所に保存してある場合は、`LAB_PACK` 環境変数でパスを教えてください。

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）の名前・設定・画像の著作権は アン・サンソン にあり、許可なく使用できません。

---

<a id="uz"></a>

# Neyron tarmoq qanday ko'radi laboratoriyasi — neyron tarmoq mushukni qanday "ko'radi" (neural_see_lab)

> Bir suratning raqamlarga aylanib, chiziqqa, quloq-ko'z-og'izga aylanib, "mushuk" javobi chiqquncha nima bo'ladi?

Doktor ertaga ertalab qisqa test e'lon qildi. Mavzu — "Neyron tarmoq bizni qanday "ko'radi"" to'rt bosqichi; asosiy savollar 4 ta, bonus 1 ta.
Raqamlarga zaif stajyor 1 Sia va "nima uchun"ni so'zlab bera olmaydigan stajyor 2 Moa yordamchi Haru bilan birga tayyorlanadi.
Tuzuvchilar doktor (tamoyil va tuzoqlar), meva pashshasi tadqiqotchisi (ko'z va qiyoslash), hisobchi-bot (to'g'ridan-to'g'ri hisob) tavsiyalar beradi, oshkor etilmagan X1–X3 o'quv vositalarini (piksel panjarasi, filtr kartalari, pooling elagi, qism yopishtiruvchilar) olib keladi.

- Sayt: https://adminmrobo.github.io/neural_see_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/neural_see_lab
- Soha: Sun'iy intellekt (kompyuter ko'rishi · konvolyutsion neyron tarmoqlar)
- Yo'riqnoma videosi: foydalanuvchi bergan qisqa video "HOW A NEURAL NET SEES · PART 8" (taxminan 20 soniya, muallif ko'rsatilmagan) dagi 4 bosqichli oqim. Rasmlar, raqamlar, kod va replikalar bu laboratoriya tomonidan yangidan yaratilgan.

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko'riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banneridan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Tez ochish |
|---|---|---|
| 한국어 | `index.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (bitta sahifa · `index.html`)

| Mundarija | Mazmun | Tajriba vositalari |
|---|---|---|
| Birinchi marta kelganlar uchun · test tuzish yo'riqnomasi · umumiy manzara | 3 qatorli xulosa, uchta tuzuvchining yo'nalishi, ikki stajyorning zaif tomoni va Haruning tavsiyasi, savol ↔ bosqich jadvali | — |
| 1 Surat — raqamlar panjarasi (test 1-savol) | Har pikselga bitta tiniqlik raqami, 16×16 = 256 ta | Piksel panjarasi (pikselni bosib o'zgartirish) |
| 2 3×3 filtr 196 joyni aylanib chiqadi (test 2-savol) | Ko'paytirib qo'shish, ishora — yo'nalish, kattalik — kuch | Filtrni aylantirish (4 ta filtr kartasi, ijro etish · katakma-katak) |
| 3 ReLU va pooling (test 3-savol) | Manfiy — 0, har 2×2 dan maksimal, 14×14 → 7×7 | ReLU kaliti · pooling elagi (maksimal va o'rtacha) |
| 4 Chuqur qatlam qismlardan butungacha (test 4-savol) | Ko'rish doirasi 3 → 18, qismlar soni emas, joylashuvi ham muhim | Ko'rish doirasi tayoqchasi · qism tekshiruvi (aralashgan mushuk) |
| Bellashuv | 1 piksel siljigan mushuk: pooling bilan xarita va pooling-siz xarita | Siljish yo'nalishini tanlang |
| Asosiy test | Test 4 savol + bonus, javobni kiritib baholash (saqlanmaydi), har savol bo'yicha izoh va qaytish bosqichi | — |
| Xulosa · xotima · bilimlar indeksi · to'plam | Imtihon oldidan bir varaq, tasvirning chegarasi, keyingi o'quv (teskari tarqalish) | Indeksni qidirish, ontologiya va bibliografiyani yuklab olish |

## Asosiy raqamlar (`code/analysis.py` bilan qayta hisoblanadi)

| Nima | Qiymat |
|---|---|
| 16×16 rasm raqamlari / 3×3 filtr to'xtaydigan joylar | 256 ta / 196 joy (14×14) |
| Qo'lda hisob (vertikal chegara filtri) | 15-joy +2,5, 71-joy −3,0 (teskari yo'nalishdagi chegara) |
| Mushuk vertikal chegara xaritasi: musbat / manfiy | 59 joy / 59 joy |
| 1 piksel siljigan mushukning xarita o'xshashligi (o'ngga · pastga) | Pooling bilan 83,4% · 83,8% / pooling-siz 64,4% · 49,5% |
| 2 piksel siljigan mushuk (o'ngga) | Pooling bilan 64,3% / pooling-siz 37,1% |
| Ko'rish doirasi (1-qatlam filtri → 3-qatlam filtri) | 3 → 4 → 8 → 10 → 18 |
| Qism tekshiruvi (topilgan qismlar · soni bo'yicha · joylashuv bo'yicha) | Mushuk 5·○·○ / aralashgan mushuk 5·○·× / uy 3·×·× / piyola 1·×·× |

## Ma'lumot va raqamlarni ko'rsatish tamoyili

- To'rtta rasm (mushuk, uy, piyola, aralashgan mushuk) 16×16, qoramtirligi 0·0,5·1 bilan tushuntirish uchun yasalgan.
- To'rtta filtr odam tanlagan Sobel filtri (vertikal, gorizontal) va ularning teskari yo'nalishidir. Haqiqiy neyron tarmoqdagi filtrlar o'nlab-yuzlab bo'ladi va o'rganish orqali aniqlanadi.
- Qism detektori mushukning pooling xaritasidan quloq, ko'z, og'iz joylarini ajratib olingan namunadir; "topildi" chegarasi 80% va tekshiruv qoidalari (qismlar soni 4 tadan ko'p / quloq → ko'z → og'iz tartibi va chap-o'ng joylashuvi) ham tushuntirish uchun odam tomonidan belgilangan.
- Sahifadagi barcha tajribalar `build/nsee.js` orqali brauzerda to'g'ridan-to'g'ri hisoblanadi, xuddi shu hisob `code/analysis.py` orqali `data/results.json` ga yoziladi. `build/check_numbers.js` ikkalasi bir xil ekanini tekshiradi.

## Papka

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Personaj rasmlari `adminmrobo/ahnboat_lab_explainer` dagi personaj to'plamidan (`packs/character/character_pack`) olinadi. Boshqa joyga yuklab olgan bo'lsangiz, yo'lni `LAB_PACK` muhit o'zgaruvchisi orqali ko'rsating.

Personajlarning (Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi, hisobchi-bot, stajyor Sia, stajyor Moa, X1–X3) ismlari, sozlamalari va rasm mualliflik huquqi Ahn Sangsunga tegishli, ruxsatsiz foydalanib bo'lmaydi.

---

<a id="ru"></a>

# Лаборатория «Как нейросеть видит» — как нейросеть «видит» кошку (neural_see_lab)

> Как из одной фотографии получаются числа, линии, уши, глаза и рот и в конце — ответ «кошка»?

Доктор объявил завтрашнюю контрольную. Тема — «Как нейросеть нас „видит“», четыре основных вопроса и один бонус.
Стажёрка Сия, которой трудно даются числа, и стажёрка Моа, которой сложно объяснить «почему», готовятся вместе с ассистенткой Хару.
Составители вопросов — доктор (принципы и ловушки), исследователь-дрозофила (сравнение с глазами живых существ) и АбаБот (прямые вычисления) — дают методические указания, а секретные помощники X1–X3 переносят учебные материалы (сетка пикселей, карточки фильтров, сито пулинга, наклейки с деталями) и помогают ходу занятия.

- Сайт: https://adminmrobo.github.io/neural_see_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/neural_see_lab
- Область: искусственный интеллект (компьютерное зрение · сверточные нейронные сети)
- Видео-источник: короткий ролик «HOW A NEURAL NET SEES · PART 8» (около 20 секунд, автор не указан), предоставленный пользователем, — поток из четырёх этапов. Картинки, числа, код и реплики созданы этой лабораторией заново.

Текст · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Серия доступна в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (одна страница · `index.html`)

| Содержание | Содержание | Экспериментальные инструменты |
|---|---|---|
| Для тех, кто пришёл впервые · руководство для составителя · общая картина | Три строки резюме, направления трёх составителей, слабые места двух стажёров и рецепт Хару, таблица соответствия вопросов и этапов | — |
| 1 Фото — сетка чисел (вопрос 1) | Для каждого пикселя одно число тёмности, 16×16 = 256 штук | Сетка пикселей (нажмите на пиксель, чтобы изменить) |
| 2 Фильтр 3×3 обходит 196 позиций (вопрос 2) | Перемножить и сложить, знак — направление, величина — сила | Обход фильтром (4 карточки фильтров, воспроизведение и шаг по одному пикселю) |
| 3 ReLU и пулинг (вопрос 3) | Отрицательные значения становятся 0, в каждом блоке 2×2 — максимум, 14×14 → 7×7 | Переключатель ReLU · сито пулинга (максимум и среднее) |
| 4 Глубокие слои — детали и целое (вопрос 4) | Поле зрения 3 → 18, важно не количество деталей, а их расположение | Полоса поля зрения · классификация деталей (перемешанная кошка) |
| Соревнование | Кошка, сдвинутая на 1 пиксель: карта с пулингом против карты без пулинга | Выберите направление сдвига |
| Контрольная работа | 4 вопроса и бонус, проверка введённых ответов (не сохраняется), подробные разборы по каждому вопросу и шаг, к которому нужно вернуться | — |
| Итоги · заключение · указатель знаний · пакет | Шпаргалка на вечер перед контрольной, границы аналогии, следующая тема (обратное распространение ошибки) | Поиск по указателю, загрузка онтологии и библиографии |

## Ключевые числа (воспроизводятся `code/analysis.py`)

| Что | Значение |
|---|---|
| Числа в картинке 16×16 / позиции остановки фильтра 3×3 | 256 / 196 позиций (14×14) |
| Пример ручного расчёта (фильтр вертикальных границ) | Позиция 15: +2.5, позиция 71: −3.0 (граница противоположного направления) |
| Карта вертикальных границ кошки: положительные / отрицательные | 59 / 59 позиций |
| Сходство карты кошки, сдвинутой на 1 пиксель (вправо · вниз) | С пулингом 83.4% · 83.8% / без пулинга 64.4% · 49.5% |
| Кошка, сдвинутая на 2 пикселя (вправо) | С пулингом 64.3% / без пулинга 37.1% |
| Поле зрения (фильтр 1-го слоя → фильтр 3-го слоя) | 3 → 4 → 8 → 10 → 18 |
| Классификация деталей (найденные детали · подсчёт · проверка расположения) | Кошка 5·○·○ / перемешанная кошка 5·○·× / дом 3·×·× / чашка 1·×·× |

## Принцип данных и чисел

- Четыре картинки (кошка, дом, чашка, перемешанная кошка) размером 16×16 с тёмностью 0, 0.5 и 1 созданы для объяснения.
- Четыре фильтра — это фильтры Собеля, выбранные человеком (вертикальный и горизонтальный) и их противоположные варианты. У настоящих нейросетей фильтров десятки–сотни, и они подбираются обучением.
- Детектор деталей — учебный образец, вырезанный из карты пулинга кошки по местам ушей, глаз и рта. Порог «найдено» 80% и правила классификации (4 и более деталей / порядок ухо → глаз → рот и их расположение слева направо) также заданы человеком для объяснения.
- Все эксперименты страницы считает `build/nsee.js` прямо в браузере, а тот же расчёт в `code/analysis.py` сохраняет в `data/results.json`. `build/check_numbers.js` сверяет, что результаты совпадают.

## Папка

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Как пересобрать

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Картинки персонажей берутся из набора персонажей репозитория `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). Если вы скачали его в другое место, укажите путь переменной окружения `LAB_PACK`.

Имена, описания и изображения персонажей (доктор, ассистентка Хару, исследователь-дрозофила, АбаБот, стажёрка Сия, стажёрка Моа, X1–X3) принадлежат Ан Сансуну; без разрешения их использование запрещено.

---

<a id="vi"></a>

# Phòng thí nghiệm Mạng nơ-ron nhìn thế nào — Mạng nơ-ron "nhìn" con mèo ra sao (neural_see_lab)

> Một bức ảnh biến thành các con số, rồi thành đường nét, rồi thành tai·mắt·miệng, và cuối cùng ra đáp án "mèo" — chuyện gì xảy ra ở giữa?

Tiến sĩ đã báo bài kiểm tra ngắn sáng mai. Phạm vi là bốn bước của "cách mạng nơ-ron nhìn chúng ta", gồm 4 câu chính và 1 điểm thưởng.
Trợ lý tập sự Sia dễ vấp với số và Moa khó nói được "vì sao" bằng lời, cùng trợ lý Haru chuẩn bị bài.
Các người ra đề Tiến sĩ (nguyên lý và bẫy), Ruồi giấm (so với mắt sinh học) và AbaBot (tự tính toán) đưa hướng dẫn ra đề; các nhân vật bí mật X1–X3 mang đồ dùng (lưới điểm ảnh, thẻ bộ lọc, rây gộp, nhãn bộ phận) và hỗ trợ tiến trình.

- Trang web: https://adminmrobo.github.io/neural_see_lab/index.vi.html
- Kho lưu trữ: https://github.com/adminmrobo/neural_see_lab
- Lĩnh vực: Trí tuệ nhân tạo (thị giác máy tính · mạng nơ-ron tích chập)
- Video tham khảo: luồng 4 bước của video ngắn do người dùng cung cấp "HOW A NEURAL NET SEES · PART 8" (khoảng 20 giây, không ghi tác giả). Hình, số, mã và lời thoại do phòng thí nghiệm này tạo mới.

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 Chọn ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào sau địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (một trang · `index.html`)

| Mục lục | Nội dung | Công cụ thí nghiệm |
|---|---|---|
| Gửi người mới · hướng dẫn ra đề · bức tranh lớn | Tóm tắt 3 dòng, hướng ra đề của ba người ra đề, điểm yếu của hai trợ lý tập sự và cách xử lý của Haru, bảng đối chiếu câu hỏi ↔ bước | — |
| 1 Ảnh là lưới số (câu 1) | Mỗi điểm ảnh một số đậm nhạt, 16×16 = 256 | Lưới điểm ảnh (bấm điểm để đổi) |
| 2 Bộ lọc 3×3 quét 196 vị trí (câu 2) | Nhân rồi cộng, dấu là hướng·độ lớn là cường độ | Quét bộ lọc (4 thẻ bộ lọc, phát·từng ô một) |
| 3 ReLU và gộp (câu 3) | Số âm thành 0, mỗi ô 2×2 lấy cực đại, 14×14 → 7×7 | Công tắc ReLU · rây gộp (cực đại vs trung bình) |
| 4 Lớp sâu thành bộ phận·tổng thể (câu 4) | Vùng nhìn 3 → 18, xét vị trí chứ không chỉ số lượng bộ phận | Thanh vùng nhìn · phân loại bộ phận (mèo bị xáo trộn) |
| Đối đầu | Mèo dịch 1 điểm ảnh: bản đồ có gộp vs bản đồ không gộp | Chọn hướng dịch |
| Bài kiểm tra | 4 câu chính + điểm thưởng, chấm điểm nhập tay (không lưu), giải thích từng câu và bước cần quay lại | — |
| Tổng kết · lời kết · chỉ mục tri thức · gói | Một trang ghi chú đêm trước kỳ thi, giới hạn của phép ví von, bài học kế tiếp (lan truyền ngược) | Tìm trong chỉ mục, tải gói ontology·thư mục |

## Số liệu chính (tái tạo bằng `code/analysis.py`)

| Gì | Giá trị |
|---|---|
| Số của ảnh 16×16 / vị trí dừng của bộ lọc 3×3 | 256 số / 196 vị trí (14×14) |
| Ví dụ tính tay (bộ lọc biên dọc) | Vị trí 15 +2,5, vị trí 71 −3,0 (biên ngược hướng) |
| Bản đồ biên dọc của mèo: dương / âm | 59 vị trí / 59 vị trí |
| Độ tương đồng bản đồ của mèo dịch 1 điểm ảnh (phải · dưới) | Có gộp 83,4% · 83,8% / Không gộp 64,4% · 49,5% |
| Mèo dịch 2 điểm ảnh (phải) | Có gộp 64,3% / Không gộp 37,1% |
| Vùng nhìn (bộ lọc lớp 1 → bộ lọc lớp 3) | 3 → 4 → 8 → 10 → 18 |
| Phân loại bộ phận (bộ phận tìm được · phán theo số lượng · phán theo vị trí) | Mèo 5·○·○ / Mèo bị xáo trộn 5·○·× / Nhà 3·×·× / Cốc 1·×·× |

## Nguyên tắc dữ liệu và hiển thị số

- Bốn ảnh (mèo·nhà·cốc·mèo bị xáo trộn) có kích thước 16×16, độ đậm 0·0,5·1, chỉ dùng để giải thích.
- Bốn bộ lọc là bộ lọc Sobel do người chọn (dọc·ngang) và các bản đảo ngược. Bộ lọc của mạng nơ-ron thực tế có hàng chục đến hàng trăm cái và được xác định khi học.
- Bộ dò bộ phận là mẫu cắt các vị trí tai·mắt·miệng từ bản đồ gộp của mèo, ngưỡng "tìm thấy" 80% và quy tắc phán (số lượng từ 4 trở lên / thứ tự tai → mắt → miệng và bố cục trái phải) cũng do người đặt để giải thích.
- Mọi thí nghiệm trên trang đều được `build/nsee.js` tính trực tiếp trên trình duyệt, còn `code/analysis.py` tính lại cùng phép tính và ghi vào `data/results.json`. `build/check_numbers.js` kiểm tra hai bên có khớp nhau không.

## Thư mục

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Cách dựng lại

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Hình nhân vật được lấy từ bộ nhân vật (`packs/character/character_pack`) của `adminmrobo/ahnboat_lab_explainer`. Nếu bạn đã tải về nơi khác, hãy chỉ đường dẫn bằng biến môi trường `LAB_PACK`.

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ, trợ lý Haru, Ruồi giấm, AbaBot, trợ lý tập sự Sia, Moa và X1–X3) thuộc về Ahn Sangsun và không được sử dụng khi chưa được cho phép.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thí nghiệm Mạng nơ-ron nhìn thế nào — Mạng nơ-ron "nhìn" con mèo ra sao (neural_see_lab)

> Một bức ảnh biến thành các con số, rồi thành đường nét, rồi thành tai·mắt·miệng, và cuối cùng ra đáp án "mèo" — chuyện gì xảy ra ở giữa?

Tiến sĩ đã báo bài kiểm tra ngắn sáng mai. Phạm vi là bốn bước của "cách mạng nơ-ron nhìn chúng ta", gồm 4 câu chính và 1 điểm thưởng.
Trợ lý tập sự Sia dễ vấp với số và Moa khó nói được "vì sao" bằng lời, cùng trợ lý Haru chuẩn bị bài.
Các người ra đề Tiến sĩ (nguyên lý và bẫy), Ruồi giấm (so với mắt sinh học) và AbaBot (tự tính toán) đưa hướng dẫn ra đề; các nhân vật bí mật X1–X3 mang đồ dùng (lưới điểm ảnh, thẻ bộ lọc, rây gộp, nhãn bộ phận) và hỗ trợ tiến trình.

- Trang web: https://adminmrobo.github.io/neural_see_lab/index.vi.html
- Kho lưu trữ: https://github.com/adminmrobo/neural_see_lab
- Lĩnh vực: Trí tuệ nhân tạo (thị giác máy tính · mạng nơ-ron tích chập)
- Video tham khảo: luồng 4 bước của video ngắn do người dùng cung cấp "HOW A NEURAL NET SEES · PART 8" (khoảng 20 giây, không ghi tác giả). Hình, số, mã và lời thoại do phòng thí nghiệm này tạo mới.

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 Chọn ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào sau địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (một trang · `index.html`)

| Mục lục | Nội dung | Công cụ thí nghiệm |
|---|---|---|
| Gửi người mới · hướng dẫn ra đề · bức tranh lớn | Tóm tắt 3 dòng, hướng ra đề của ba người ra đề, điểm yếu của hai trợ lý tập sự và cách xử lý của Haru, bảng đối chiếu câu hỏi ↔ bước | — |
| 1 Ảnh là lưới số (câu 1) | Mỗi điểm ảnh một số đậm nhạt, 16×16 = 256 | Lưới điểm ảnh (bấm điểm để đổi) |
| 2 Bộ lọc 3×3 quét 196 vị trí (câu 2) | Nhân rồi cộng, dấu là hướng·độ lớn là cường độ | Quét bộ lọc (4 thẻ bộ lọc, phát·từng ô một) |
| 3 ReLU và gộp (câu 3) | Số âm thành 0, mỗi ô 2×2 lấy cực đại, 14×14 → 7×7 | Công tắc ReLU · rây gộp (cực đại vs trung bình) |
| 4 Lớp sâu thành bộ phận·tổng thể (câu 4) | Vùng nhìn 3 → 18, xét vị trí chứ không chỉ số lượng bộ phận | Thanh vùng nhìn · phân loại bộ phận (mèo bị xáo trộn) |
| Đối đầu | Mèo dịch 1 điểm ảnh: bản đồ có gộp vs bản đồ không gộp | Chọn hướng dịch |
| Bài kiểm tra | 4 câu chính + điểm thưởng, chấm điểm nhập tay (không lưu), giải thích từng câu và bước cần quay lại | — |
| Tổng kết · lời kết · chỉ mục tri thức · gói | Một trang ghi chú đêm trước kỳ thi, giới hạn của phép ví von, bài học kế tiếp (lan truyền ngược) | Tìm trong chỉ mục, tải gói ontology·thư mục |

## Số liệu chính (tái tạo bằng `code/analysis.py`)

| Gì | Giá trị |
|---|---|
| Số của ảnh 16×16 / vị trí dừng của bộ lọc 3×3 | 256 số / 196 vị trí (14×14) |
| Ví dụ tính tay (bộ lọc biên dọc) | Vị trí 15 +2,5, vị trí 71 −3,0 (biên ngược hướng) |
| Bản đồ biên dọc của mèo: dương / âm | 59 vị trí / 59 vị trí |
| Độ tương đồng bản đồ của mèo dịch 1 điểm ảnh (phải · dưới) | Có gộp 83,4% · 83,8% / Không gộp 64,4% · 49,5% |
| Mèo dịch 2 điểm ảnh (phải) | Có gộp 64,3% / Không gộp 37,1% |
| Vùng nhìn (bộ lọc lớp 1 → bộ lọc lớp 3) | 3 → 4 → 8 → 10 → 18 |
| Phân loại bộ phận (bộ phận tìm được · phán theo số lượng · phán theo vị trí) | Mèo 5·○·○ / Mèo bị xáo trộn 5·○·× / Nhà 3·×·× / Cốc 1·×·× |

## Nguyên tắc dữ liệu và hiển thị số

- Bốn ảnh (mèo·nhà·cốc·mèo bị xáo trộn) có kích thước 16×16, độ đậm 0·0,5·1, chỉ dùng để giải thích.
- Bốn bộ lọc là bộ lọc Sobel do người chọn (dọc·ngang) và các bản đảo ngược. Bộ lọc của mạng nơ-ron thực tế có hàng chục đến hàng trăm cái và được xác định khi học.
- Bộ dò bộ phận là mẫu cắt các vị trí tai·mắt·miệng từ bản đồ gộp của mèo, ngưỡng "tìm thấy" 80% và quy tắc phán (số lượng từ 4 trở lên / thứ tự tai → mắt → miệng và bố cục trái phải) cũng do người đặt để giải thích.
- Mọi thí nghiệm trên trang đều được `build/nsee.js` tính trực tiếp trên trình duyệt, còn `code/analysis.py` tính lại cùng phép tính và ghi vào `data/results.json`. `build/check_numbers.js` kiểm tra hai bên có khớp nhau không.

## Thư mục

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Cách dựng lại

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Hình nhân vật được lấy từ bộ nhân vật (`packs/character/character_pack`) của `adminmrobo/ahnboat_lab_explainer`. Nếu bạn đã tải về nơi khác, hãy chỉ đường dẫn bằng biến môi trường `LAB_PACK`.

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ, trợ lý Haru, Ruồi giấm, AbaBot, trợ lý tập sự Sia, Moa và X1–X3) thuộc về Ahn Sangsun và không được sử dụng khi chưa được cho phép.

---

<a id="en"></a>

# Neural Vision Lab — How a neural network "sees" a cat (neural_see_lab)

> How does one photo become numbers, then lines, then ears, eyes, and mouth, until it outputs the answer "cat"?

The Doctor has announced a pop quiz for tomorrow morning. The scope is the four stages of "How neural networks see us." Four main questions, plus one bonus.
Intern 1 Sia, who struggles with numbers, and Intern 2 Moa, who finds it hard to explain "why" in words, prepare with the assistant Haru.
The question writers, the Doctor (principles and traps), the Fruit Fly Researcher (comparison with living eyes), and AbaBot (direct calculation), provide the question guide, while the unreleased team members X1–X3 carry the teaching aids (pixel grid, filter cards, pooling sieve, part stickers) and help the session along.

- Site: https://adminmrobo.github.io/neural_see_lab/index.en.html
- Repository: https://github.com/adminmrobo/neural_see_lab
- Field: Artificial intelligence (computer vision · convolutional neural networks)
- Reference video: the four-stage flow of a short video you provided, "HOW A NEURAL NET SEES · PART 8" (about 20 seconds, no creator credit). The pictures, numbers, code, and dialogue were newly made by this lab.

Text · Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is a supported one, it switches you to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` or similar to the end of the address to open directly in that language.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (one page · `index.html`)

| Contents | Content | Experiment tools |
|---|---|---|
| For first-time visitors · question guide · the big picture | Three-line summary, the question-writing direction of the three question writers, the two interns' weak spots with Haru's prescription, and the step-by-question correspondence table | — |
| 1 A photo is a grid of numbers (quiz question 1) | One darkness number per pixel, 16×16 = 256 numbers | Pixel grid (click pixels to change them) |
| 2 A 3×3 filter scans 196 positions (quiz question 2) | Multiply and add; the sign is direction, the size is strength | Filter scan (4 filter cards, play or one step at a time) |
| 3 ReLU and pooling (quiz question 3) | Negatives become 0; the maximum of each 2×2 block; 14×14 → 7×7 | ReLU switch · pooling sieve (max vs average) |
| 4 Deeper layers see parts, then the whole (quiz question 4) | Field of view 3 → 18; it's the position, not just the number of parts | Field-of-view bar · part judging (scrambled cat) |
| Showdown | A cat shifted by one pixel: pooled map vs unpooled map | Choose the direction to shift |
| Pop quiz | 4 quiz questions + bonus, answers entered and graded (not saved), per-question explanations and the step to revisit | — |
| Summary · outro · knowledge index · package | One sheet for the night before the test, the limits of the analogy, and what to study next (backpropagation) | Index search, download ontology and bibliography |

## Key numbers (reproduced by `code/analysis.py`)

| Item | Value |
|---|---|
| Numbers in the 16×16 picture / positions where the 3×3 filter stops | 256 / 196 positions (14×14) |
| Hand calculation example (vertical edge filter) | Position 15 +2.5, position 71 −3.0 (edges in opposite directions) |
| Vertical edge map of the cat: positive / negative | 59 positions / 59 positions |
| Map similarity for the cat shifted by one pixel (right · down) | With pooling 83.4% · 83.8% / without pooling 64.4% · 49.5% |
| Cat shifted by two pixels (right) | With pooling 64.3% / without pooling 37.1% |
| Field of view (1st-layer filter → 3rd-layer filter) | 3 → 4 → 8 → 10 → 18 |
| Part judging (parts found · count judgment · position judgment) | Cat 5·○·○ / scrambled cat 5·○·× / house 3·×·× / cup 1·×·× |

## Data and number display principles

- The four pictures (cat, house, cup, scrambled cat) are 16×16 illustrative drawings made with darkness values of 0, 0.5, and 1.
- The four filters are the Sobel filters chosen by a person (vertical and horizontal) and their opposites. Real neural network filters number in the dozens to hundreds and are set through learning.
- The part detectors are models made by cutting out the ear, eye, and mouth positions from the cat's pooled map. The 80% "found" threshold and the judging rules (4 or more parts / order ear → eye → mouth and left-right placement) are also chosen by a person for illustration.
- Every experiment on the page is computed directly in the browser by `build/nsee.js`, and the same calculation is recorded to `data/results.json` by `code/analysis.py`. `build/check_numbers.js` checks that the two match.

## Folder

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Rebuild

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Character art is taken from the character pack in `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). If you have downloaded it elsewhere, tell me the path via the `LAB_PACK` environment variable.

The names, settings, and artwork copyright of the characters (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, and X1–X3) belong to Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 神经网络如何看 实验室 — 神经网络究竟如何“看”猫 (neural_see_lab)

> 一张照片如何变成数字，再变成线条，又变成耳朵、眼睛和嘴，最后得出“猫”这个答案？

博士预告了明早的小测验。范围是《神经网络如何“看”我们》的四个步骤，正式题 4 道，加分题 1 道。
不擅长数字的实习生西娅和说不清“为什么”的实习生茉雅，与助手 Haru 一起备考。
出题委员博士（原理与陷阱）、果蝇研究员（生物的眼睛对比）、算盘宝（直接计算）给出出题指南，未公开的伙伴 X1~X3 搬运教具（像素网格板、滤波卡、池化筛、部件贴纸）推进进程。

- 网站：https://adminmrobo.github.io/neural_see_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/neural_see_lab
- 领域：人工智能（计算机视觉 · 卷积神经网络）
- 参考视频：用户提供的短视频《HOW A NEURAL NET SEES · PART 8》（约 20 秒，未标注制作者）的四步流程。图、数字、代码和台词均由本实验室重新制作。

作者 · 安相善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到对应语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构（单页 · `index.html`）

| 目录 | 内容 | 实验工具 |
|---|---|---|
| 致初次到访者 · 出题指南 · 全局概览 | 三句话总结、三位出题委员的出题方向、两位实习生的弱点与 Haru 的处方、题目与步骤对照表 | — |
| 1 照片是数字网格（测验第 1 题） | 每个像素一个深浅数字，16×16 = 256 个 | 像素网格板（点击像素即可修改） |
| 2 3×3 滤波器扫过 196 个位置（测验第 2 题） | 相乘再相加，符号表示方向，大小表示强度 | 滤波器扫描（滤波卡 4 张，播放·逐格移动） |
| 3 ReLU 与池化（测验第 3 题） | 负数变 0，每 2×2 取最大值，14×14 → 7×7 | ReLU 开关·池化筛（最大值 vs 平均值） |
| 4 深层从部件到整体（测验第 4 题） | 视野范围 3 → 18，看的是位置而不只是零件个数 | 视野范围条 · 部件判定（被打乱的猫） |
| 对决 | 猫平移 1 个像素：池化后的图 vs 未池化的图 | 选择移动方向 |
| 正式测验 | 4 道小测验 + 加分题，输入即评分（不保存），逐题解析与应回到的步骤 | — |
| 总结 · 结语 · 知识索引 · 文献包 | 考前一晚的小结，类比的局限，下一步学习（反向传播） | 索引搜索，下载本体·文献 |

## 关键数字（复现 `code/analysis.py`）

| 内容 | 数值 |
|---|---|
| 16×16 图的数字 / 3×3 滤波器停留的位置 | 256 个 / 196 个位置（14×14） |
| 手算示例（竖向边界滤波器） | 位置 15 号 +2.5，位置 71 号 −3.0（方向相反的边界） |
| 猫的竖向边界图：正值 / 负值 | 59 处 / 59 处 |
| 猫平移 1 个像素后的图相似度（右 · 下） | 池化 83.4% · 83.8% / 不池化 64.4% · 49.5% |
| 猫平移 2 个像素（右） | 池化 64.3% / 不池化 37.1% |
| 视野范围（1 层滤波器 → 3 层滤波器） | 3 → 4 → 8 → 10 → 18 |
| 部件判定（找到的部件 · 数量判定 · 位置判定） | 猫 5·○·○ / 被打乱的猫 5·○·× / 房子 3·×·× / 杯子 1·×·× |

## 数据与数字显示原则

- 四张图（猫、房子、杯子、被打乱的猫）为 16×16，深浅取 0·0.5·1，仅供说明。
- 四个滤波器是人工设定的索贝尔滤波器（竖向、横向）及其反向。真实神经网络的滤波器有数十到数百个，由学习决定。
- 部件检测器是从猫的池化图中截取耳朵、眼睛、嘴的位置制作的范例；“找到”阈值 80% 与判定规则（数量 4 个以上 / 耳→眼→嘴的顺序与左右排布）也是人工设定，仅供说明。
- 页面中的所有实验都由 `build/nsee.js` 在浏览器中直接计算，同样的计算由 `code/analysis.py` 输出到 `data/results.json`。`build/check_numbers.js` 会核对两者是否一致。

## 文件夹

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

角色插画取自 `adminmrobo/ahnboat_lab_explainer` 的角色包（`packs/character/character_pack`）。如果你已下载到其他位置，请通过 `LAB_PACK` 环境变量告知路径。

角色（博士、助手 Haru、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安相善所有，未经许可不得使用。

---

<a id="ja"></a>

# ニューラルネットワークが見る仕組みラボ — ニューラルネットは猫をどう「見る」のか (neural_see_lab)

> 一枚の写真が数字になり、線になり、耳・目・口になって、「猫」という答えが出てくるまでに何が起きているのか？

博士が明朝の小テストを予告しました。範囲は「ニューラルネットワークが私たちを『見る』仕組み」の4段階、本問4問とボーナス1問。
数字が苦手なインターンのシアと、「なぜ」を言葉にしにくいインターンのモアが、助手のハルと一緒に準備します。
出題委員の博士（原理と落とし穴）・ショウジョウバエ研究員（生き物の目との比較）・アバボット（直接計算）が出題ガイドを出し、未公開の仲間X1〜X3が教材（ピクセルの格子板・フィルターカード・プーリングのふるい・部品シール）を運んで進行を助けます。

- サイト：https://adminmrobo.github.io/neural_see_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/neural_see_lab
- 分野：人工知能（コンピュータビジョン · 畳み込みニューラルネットワーク）
- 参考動画：利用者が提供した短い動画「HOW A NEURAL NET SEES · PART 8」（約20秒、制作者表記なし）の4段階の流れ。図・数字・コード・台詞はこのラボが新たに作りました。

文 · アン・サンソン（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（1ページ · `index.html`）

| 目次 | 内容 | 実験ツール |
|---|---|---|
| はじめての方へ · 出題ガイド · 全体像 | 3行要約、出題委員3人の出題の方向、2人のインターンの弱点とハルの処方、問い ↔ 段階の対応表 | — |
| 1 写真は数字の格子 (試験1番) | ピクセルごとに濃さの数字が1つ、16×16 = 256個 | ピクセルの格子板（ピクセルを押して変える） |
| 2 3×3フィルターが196か所を走査する (試験2番) | 掛けて足す、符号は方向・大きさは強さ | フィルターの走査（フィルターカード4枚、再生・1マスずつ） |
| 3 ReLUとプーリング (試験3番) | 負の数は0、2×2ごとに最大値、14×14 → 7×7 | ReLUのスイッチ・プーリングのふるい（最大値 vs 平均） |
| 4 深い層が部品・全体へ (試験4番) | 見る範囲 3 → 18、部品の個数ではなく場所まで | 見る範囲のバー · 部品の判定（ばらばらの猫） |
| 対決 | 1ピクセルずらした猫：プーリングしたマップ vs プーリングなしのマップ | ずらす方向を選ぶ |
| 本番の試験 | 小テスト4問＋ボーナス、入力して採点（保存なし）、問題ごとの解説と戻る段階 | — |
| まとめ · エンディング · 知識索引 · パッケージ | 試験前夜の1枚、たとえの限界、次の勉強（誤差逆伝播法） | 索引の検索、オントロジー・書誌のダウンロード |

## 主な数字（`code/analysis.py` で再現）

| 何 | 値 |
|---|---|
| 16×16の絵の数字 / 3×3フィルターが止まる場所 | 256個 / 196か所 (14×14) |
| 手計算の例（縦の境界フィルター） | 位置15番 +2.5、位置71番 −3.0（反対向きの境界） |
| 猫の縦の境界マップ：正の数 / 負の数 | 59か所 / 59か所 |
| 1ピクセルずらした猫のマップの類似（右 · 下） | プーリングあり 83.4% · 83.8% / プーリングなし 64.4% · 49.5% |
| 2ピクセルずらした猫（右） | プーリングあり 64.3% / プーリングなし 37.1% |
| 見る範囲（1層のフィルター → 3層のフィルター） | 3 → 4 → 8 → 10 → 18 |
| 部品の判定（見つけた部品 · 個数の判定 · 場所の判定） | 猫 5·○·○ / ばらばらの猫 5·○·× / 家 3·×·× / カップ 1·×·× |

## データと数字の表示の原則

- 4枚の絵（猫・家・カップ・ばらばらの猫）は16×16で、濃さ0・0.5・1で作った説明用です。
- フィルター4枚は、人が決めたソーベルフィルター（縦・横）とその反対向きです。実際のニューラルネットワークのフィルターは数十〜数百枚あり、学習で決まります。
- 部品検出器は猫のプーリングマップから耳・目・口の場所を切り出して作った見本で、「見つけた」しきい値80%や判定ルール（個数4つ以上 / 耳 → 目 → 口の順と左右の配置）も説明用に人が決めたものです。
- ページ内のすべての実験は `build/nsee.js` がブラウザで直接計算し、同じ計算を `code/analysis.py` が `data/results.json` に残します。`build/check_numbers.js` が両者が一致するか照合します。

## フォルダ

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

キャラクター画像は `adminmrobo/ahnboat_lab_explainer` のキャラクターパック（`packs/character/character_pack`）から取り込みます。別の場所に保存してある場合は、`LAB_PACK` 環境変数でパスを教えてください。

キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3）の名前・設定・画像の著作権は アン・サンソン にあり、許可なく使用できません。

---

<a id="uz"></a>

# Neyron tarmoq qanday ko'radi laboratoriyasi — neyron tarmoq mushukni qanday "ko'radi" (neural_see_lab)

> Bir suratning raqamlarga aylanib, chiziqqa, quloq-ko'z-og'izga aylanib, "mushuk" javobi chiqquncha nima bo'ladi?

Doktor ertaga ertalab qisqa test e'lon qildi. Mavzu — "Neyron tarmoq bizni qanday "ko'radi"" to'rt bosqichi; asosiy savollar 4 ta, bonus 1 ta.
Raqamlarga zaif stajyor 1 Sia va "nima uchun"ni so'zlab bera olmaydigan stajyor 2 Moa yordamchi Haru bilan birga tayyorlanadi.
Tuzuvchilar doktor (tamoyil va tuzoqlar), meva pashshasi tadqiqotchisi (ko'z va qiyoslash), hisobchi-bot (to'g'ridan-to'g'ri hisob) tavsiyalar beradi, oshkor etilmagan X1–X3 o'quv vositalarini (piksel panjarasi, filtr kartalari, pooling elagi, qism yopishtiruvchilar) olib keladi.

- Sayt: https://adminmrobo.github.io/neural_see_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/neural_see_lab
- Soha: Sun'iy intellekt (kompyuter ko'rishi · konvolyutsion neyron tarmoqlar)
- Yo'riqnoma videosi: foydalanuvchi bergan qisqa video "HOW A NEURAL NET SEES · PART 8" (taxminan 20 soniya, muallif ko'rsatilmagan) dagi 4 bosqichli oqim. Rasmlar, raqamlar, kod va replikalar bu laboratoriya tomonidan yangidan yaratilgan.

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko'riladi.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banneridan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Tez ochish |
|---|---|---|
| 한국어 | `index.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Tez ochish](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma (bitta sahifa · `index.html`)

| Mundarija | Mazmun | Tajriba vositalari |
|---|---|---|
| Birinchi marta kelganlar uchun · test tuzish yo'riqnomasi · umumiy manzara | 3 qatorli xulosa, uchta tuzuvchining yo'nalishi, ikki stajyorning zaif tomoni va Haruning tavsiyasi, savol ↔ bosqich jadvali | — |
| 1 Surat — raqamlar panjarasi (test 1-savol) | Har pikselga bitta tiniqlik raqami, 16×16 = 256 ta | Piksel panjarasi (pikselni bosib o'zgartirish) |
| 2 3×3 filtr 196 joyni aylanib chiqadi (test 2-savol) | Ko'paytirib qo'shish, ishora — yo'nalish, kattalik — kuch | Filtrni aylantirish (4 ta filtr kartasi, ijro etish · katakma-katak) |
| 3 ReLU va pooling (test 3-savol) | Manfiy — 0, har 2×2 dan maksimal, 14×14 → 7×7 | ReLU kaliti · pooling elagi (maksimal va o'rtacha) |
| 4 Chuqur qatlam qismlardan butungacha (test 4-savol) | Ko'rish doirasi 3 → 18, qismlar soni emas, joylashuvi ham muhim | Ko'rish doirasi tayoqchasi · qism tekshiruvi (aralashgan mushuk) |
| Bellashuv | 1 piksel siljigan mushuk: pooling bilan xarita va pooling-siz xarita | Siljish yo'nalishini tanlang |
| Asosiy test | Test 4 savol + bonus, javobni kiritib baholash (saqlanmaydi), har savol bo'yicha izoh va qaytish bosqichi | — |
| Xulosa · xotima · bilimlar indeksi · to'plam | Imtihon oldidan bir varaq, tasvirning chegarasi, keyingi o'quv (teskari tarqalish) | Indeksni qidirish, ontologiya va bibliografiyani yuklab olish |

## Asosiy raqamlar (`code/analysis.py` bilan qayta hisoblanadi)

| Nima | Qiymat |
|---|---|
| 16×16 rasm raqamlari / 3×3 filtr to'xtaydigan joylar | 256 ta / 196 joy (14×14) |
| Qo'lda hisob (vertikal chegara filtri) | 15-joy +2,5, 71-joy −3,0 (teskari yo'nalishdagi chegara) |
| Mushuk vertikal chegara xaritasi: musbat / manfiy | 59 joy / 59 joy |
| 1 piksel siljigan mushukning xarita o'xshashligi (o'ngga · pastga) | Pooling bilan 83,4% · 83,8% / pooling-siz 64,4% · 49,5% |
| 2 piksel siljigan mushuk (o'ngga) | Pooling bilan 64,3% / pooling-siz 37,1% |
| Ko'rish doirasi (1-qatlam filtri → 3-qatlam filtri) | 3 → 4 → 8 → 10 → 18 |
| Qism tekshiruvi (topilgan qismlar · soni bo'yicha · joylashuv bo'yicha) | Mushuk 5·○·○ / aralashgan mushuk 5·○·× / uy 3·×·× / piyola 1·×·× |

## Ma'lumot va raqamlarni ko'rsatish tamoyili

- To'rtta rasm (mushuk, uy, piyola, aralashgan mushuk) 16×16, qoramtirligi 0·0,5·1 bilan tushuntirish uchun yasalgan.
- To'rtta filtr odam tanlagan Sobel filtri (vertikal, gorizontal) va ularning teskari yo'nalishidir. Haqiqiy neyron tarmoqdagi filtrlar o'nlab-yuzlab bo'ladi va o'rganish orqali aniqlanadi.
- Qism detektori mushukning pooling xaritasidan quloq, ko'z, og'iz joylarini ajratib olingan namunadir; "topildi" chegarasi 80% va tekshiruv qoidalari (qismlar soni 4 tadan ko'p / quloq → ko'z → og'iz tartibi va chap-o'ng joylashuvi) ham tushuntirish uchun odam tomonidan belgilangan.
- Sahifadagi barcha tajribalar `build/nsee.js` orqali brauzerda to'g'ridan-to'g'ri hisoblanadi, xuddi shu hisob `code/analysis.py` orqali `data/results.json` ga yoziladi. `build/check_numbers.js` ikkalasi bir xil ekanini tekshiradi.

## Papka

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Personaj rasmlari `adminmrobo/ahnboat_lab_explainer` dagi personaj to'plamidan (`packs/character/character_pack`) olinadi. Boshqa joyga yuklab olgan bo'lsangiz, yo'lni `LAB_PACK` muhit o'zgaruvchisi orqali ko'rsating.

Personajlarning (Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi, hisobchi-bot, stajyor Sia, stajyor Moa, X1–X3) ismlari, sozlamalari va rasm mualliflik huquqi Ahn Sangsunga tegishli, ruxsatsiz foydalanib bo'lmaydi.

---

<a id="ru"></a>

# Лаборатория «Как нейросеть видит» — как нейросеть «видит» кошку (neural_see_lab)

> Как из одной фотографии получаются числа, линии, уши, глаза и рот и в конце — ответ «кошка»?

Доктор объявил завтрашнюю контрольную. Тема — «Как нейросеть нас „видит“», четыре основных вопроса и один бонус.
Стажёрка Сия, которой трудно даются числа, и стажёрка Моа, которой сложно объяснить «почему», готовятся вместе с ассистенткой Хару.
Составители вопросов — доктор (принципы и ловушки), исследователь-дрозофила (сравнение с глазами живых существ) и АбаБот (прямые вычисления) — дают методические указания, а секретные помощники X1–X3 переносят учебные материалы (сетка пикселей, карточки фильтров, сито пулинга, наклейки с деталями) и помогают ходу занятия.

- Сайт: https://adminmrobo.github.io/neural_see_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/neural_see_lab
- Область: искусственный интеллект (компьютерное зрение · сверточные нейронные сети)
- Видео-источник: короткий ролик «HOW A NEURAL NET SEES · PART 8» (около 20 секунд, автор не указан), предоставленный пользователем, — поток из четырёх этапов. Картинки, числа, код и реплики созданы этой лабораторией заново.

Текст · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Серия доступна в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` (или другой код).
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (одна страница · `index.html`)

| Содержание | Содержание | Экспериментальные инструменты |
|---|---|---|
| Для тех, кто пришёл впервые · руководство для составителя · общая картина | Три строки резюме, направления трёх составителей, слабые места двух стажёров и рецепт Хару, таблица соответствия вопросов и этапов | — |
| 1 Фото — сетка чисел (вопрос 1) | Для каждого пикселя одно число тёмности, 16×16 = 256 штук | Сетка пикселей (нажмите на пиксель, чтобы изменить) |
| 2 Фильтр 3×3 обходит 196 позиций (вопрос 2) | Перемножить и сложить, знак — направление, величина — сила | Обход фильтром (4 карточки фильтров, воспроизведение и шаг по одному пикселю) |
| 3 ReLU и пулинг (вопрос 3) | Отрицательные значения становятся 0, в каждом блоке 2×2 — максимум, 14×14 → 7×7 | Переключатель ReLU · сито пулинга (максимум и среднее) |
| 4 Глубокие слои — детали и целое (вопрос 4) | Поле зрения 3 → 18, важно не количество деталей, а их расположение | Полоса поля зрения · классификация деталей (перемешанная кошка) |
| Соревнование | Кошка, сдвинутая на 1 пиксель: карта с пулингом против карты без пулинга | Выберите направление сдвига |
| Контрольная работа | 4 вопроса и бонус, проверка введённых ответов (не сохраняется), подробные разборы по каждому вопросу и шаг, к которому нужно вернуться | — |
| Итоги · заключение · указатель знаний · пакет | Шпаргалка на вечер перед контрольной, границы аналогии, следующая тема (обратное распространение ошибки) | Поиск по указателю, загрузка онтологии и библиографии |

## Ключевые числа (воспроизводятся `code/analysis.py`)

| Что | Значение |
|---|---|
| Числа в картинке 16×16 / позиции остановки фильтра 3×3 | 256 / 196 позиций (14×14) |
| Пример ручного расчёта (фильтр вертикальных границ) | Позиция 15: +2.5, позиция 71: −3.0 (граница противоположного направления) |
| Карта вертикальных границ кошки: положительные / отрицательные | 59 / 59 позиций |
| Сходство карты кошки, сдвинутой на 1 пиксель (вправо · вниз) | С пулингом 83.4% · 83.8% / без пулинга 64.4% · 49.5% |
| Кошка, сдвинутая на 2 пикселя (вправо) | С пулингом 64.3% / без пулинга 37.1% |
| Поле зрения (фильтр 1-го слоя → фильтр 3-го слоя) | 3 → 4 → 8 → 10 → 18 |
| Классификация деталей (найденные детали · подсчёт · проверка расположения) | Кошка 5·○·○ / перемешанная кошка 5·○·× / дом 3·×·× / чашка 1·×·× |

## Принцип данных и чисел

- Четыре картинки (кошка, дом, чашка, перемешанная кошка) размером 16×16 с тёмностью 0, 0.5 и 1 созданы для объяснения.
- Четыре фильтра — это фильтры Собеля, выбранные человеком (вертикальный и горизонтальный) и их противоположные варианты. У настоящих нейросетей фильтров десятки–сотни, и они подбираются обучением.
- Детектор деталей — учебный образец, вырезанный из карты пулинга кошки по местам ушей, глаз и рта. Порог «найдено» 80% и правила классификации (4 и более деталей / порядок ухо → глаз → рот и их расположение слева направо) также заданы человеком для объяснения.
- Все эксперименты страницы считает `build/nsee.js` прямо в браузере, а тот же расчёт в `code/analysis.py` сохраняет в `data/results.json`. `build/check_numbers.js` сверяет, что результаты совпадают.

## Папка

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Как пересобрать

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Картинки персонажей берутся из набора персонажей репозитория `adminmrobo/ahnboat_lab_explainer` (`packs/character/character_pack`). Если вы скачали его в другое место, укажите путь переменной окружения `LAB_PACK`.

Имена, описания и изображения персонажей (доктор, ассистентка Хару, исследователь-дрозофила, АбаБот, стажёрка Сия, стажёрка Моа, X1–X3) принадлежат Ан Сансуну; без разрешения их использование запрещено.

---

<a id="vi"></a>

# Phòng thí nghiệm Mạng nơ-ron nhìn thế nào — Mạng nơ-ron "nhìn" con mèo ra sao (neural_see_lab)

> Một bức ảnh biến thành các con số, rồi thành đường nét, rồi thành tai·mắt·miệng, và cuối cùng ra đáp án "mèo" — chuyện gì xảy ra ở giữa?

Tiến sĩ đã báo bài kiểm tra ngắn sáng mai. Phạm vi là bốn bước của "cách mạng nơ-ron nhìn chúng ta", gồm 4 câu chính và 1 điểm thưởng.
Trợ lý tập sự Sia dễ vấp với số và Moa khó nói được "vì sao" bằng lời, cùng trợ lý Haru chuẩn bị bài.
Các người ra đề Tiến sĩ (nguyên lý và bẫy), Ruồi giấm (so với mắt sinh học) và AbaBot (tự tính toán) đưa hướng dẫn ra đề; các nhân vật bí mật X1–X3 mang đồ dùng (lưới điểm ảnh, thẻ bộ lọc, rây gộp, nhãn bộ phận) và hỗ trợ tiến trình.

- Trang web: https://adminmrobo.github.io/neural_see_lab/index.vi.html
- Kho lưu trữ: https://github.com/adminmrobo/neural_see_lab
- Lĩnh vực: Trí tuệ nhân tạo (thị giác máy tính · mạng nơ-ron tích chập)
- Video tham khảo: luồng 4 bước của video ngắn do người dùng cung cấp "HOW A NEURAL NET SEES · PART 8" (khoảng 20 giây, không ghi tác giả). Hình, số, mã và lời thoại do phòng thí nghiệm này tạo mới.

Biên soạn · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng hộp 🌐 Chọn ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào sau địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/neural_see_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (một trang · `index.html`)

| Mục lục | Nội dung | Công cụ thí nghiệm |
|---|---|---|
| Gửi người mới · hướng dẫn ra đề · bức tranh lớn | Tóm tắt 3 dòng, hướng ra đề của ba người ra đề, điểm yếu của hai trợ lý tập sự và cách xử lý của Haru, bảng đối chiếu câu hỏi ↔ bước | — |
| 1 Ảnh là lưới số (câu 1) | Mỗi điểm ảnh một số đậm nhạt, 16×16 = 256 | Lưới điểm ảnh (bấm điểm để đổi) |
| 2 Bộ lọc 3×3 quét 196 vị trí (câu 2) | Nhân rồi cộng, dấu là hướng·độ lớn là cường độ | Quét bộ lọc (4 thẻ bộ lọc, phát·từng ô một) |
| 3 ReLU và gộp (câu 3) | Số âm thành 0, mỗi ô 2×2 lấy cực đại, 14×14 → 7×7 | Công tắc ReLU · rây gộp (cực đại vs trung bình) |
| 4 Lớp sâu thành bộ phận·tổng thể (câu 4) | Vùng nhìn 3 → 18, xét vị trí chứ không chỉ số lượng bộ phận | Thanh vùng nhìn · phân loại bộ phận (mèo bị xáo trộn) |
| Đối đầu | Mèo dịch 1 điểm ảnh: bản đồ có gộp vs bản đồ không gộp | Chọn hướng dịch |
| Bài kiểm tra | 4 câu chính + điểm thưởng, chấm điểm nhập tay (không lưu), giải thích từng câu và bước cần quay lại | — |
| Tổng kết · lời kết · chỉ mục tri thức · gói | Một trang ghi chú đêm trước kỳ thi, giới hạn của phép ví von, bài học kế tiếp (lan truyền ngược) | Tìm trong chỉ mục, tải gói ontology·thư mục |

## Số liệu chính (tái tạo bằng `code/analysis.py`)

| Gì | Giá trị |
|---|---|
| Số của ảnh 16×16 / vị trí dừng của bộ lọc 3×3 | 256 số / 196 vị trí (14×14) |
| Ví dụ tính tay (bộ lọc biên dọc) | Vị trí 15 +2,5, vị trí 71 −3,0 (biên ngược hướng) |
| Bản đồ biên dọc của mèo: dương / âm | 59 vị trí / 59 vị trí |
| Độ tương đồng bản đồ của mèo dịch 1 điểm ảnh (phải · dưới) | Có gộp 83,4% · 83,8% / Không gộp 64,4% · 49,5% |
| Mèo dịch 2 điểm ảnh (phải) | Có gộp 64,3% / Không gộp 37,1% |
| Vùng nhìn (bộ lọc lớp 1 → bộ lọc lớp 3) | 3 → 4 → 8 → 10 → 18 |
| Phân loại bộ phận (bộ phận tìm được · phán theo số lượng · phán theo vị trí) | Mèo 5·○·○ / Mèo bị xáo trộn 5·○·× / Nhà 3·×·× / Cốc 1·×·× |

## Nguyên tắc dữ liệu và hiển thị số

- Bốn ảnh (mèo·nhà·cốc·mèo bị xáo trộn) có kích thước 16×16, độ đậm 0·0,5·1, chỉ dùng để giải thích.
- Bốn bộ lọc là bộ lọc Sobel do người chọn (dọc·ngang) và các bản đảo ngược. Bộ lọc của mạng nơ-ron thực tế có hàng chục đến hàng trăm cái và được xác định khi học.
- Bộ dò bộ phận là mẫu cắt các vị trí tai·mắt·miệng từ bản đồ gộp của mèo, ngưỡng "tìm thấy" 80% và quy tắc phán (số lượng từ 4 trở lên / thứ tự tai → mắt → miệng và bố cục trái phải) cũng do người đặt để giải thích.
- Mọi thí nghiệm trên trang đều được `build/nsee.js` tính trực tiếp trên trình duyệt, còn `code/analysis.py` tính lại cùng phép tính và ghi vào `data/results.json`. `build/check_numbers.js` kiểm tra hai bên có khớp nhau không.

## Thư mục

```
index.html                   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
code/analysis.py             그림·필터·풀링·대결·부품 판정 계산 (모든 본문 숫자의 원본)
data/nsee.json               페이지에 싣는 그림·필터·부품 본보기 자리
data/results.json            analysis.py 결과
build/                       페이지 생성 (python3 build/build_all.py), 숫자 검산(check_numbers.js), 브라우저 점검(check_browser.py)
kg/index/                    지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 감사 보고서
img/                         표지 그림 자리 (cover_00.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Cách dựng lại

```bash
python3 build/build_all.py                              # 숫자 → 페이지 → 지식 색인·꾸러미 → 표지 문서 → 숫자 검산
python3 build/check_browser.py index.html               # 콘솔 오류·390/1280px 가로 넘침·빈 캐릭터 그림 점검 (playwright)
```

Hình nhân vật được lấy từ bộ nhân vật (`packs/character/character_pack`) của `adminmrobo/ahnboat_lab_explainer`. Nếu bạn đã tải về nơi khác, hãy chỉ đường dẫn bằng biến môi trường `LAB_PACK`.

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ, trợ lý Haru, Ruồi giấm, AbaBot, trợ lý tập sự Sia, Moa và X1–X3) thuộc về Ahn Sangsun và không được sử dụng khi chưa được cho phép.
