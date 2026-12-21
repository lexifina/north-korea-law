# 북한: git으로 보는 법의 역사

**한국어** · **[Read it in English](README.en.md)**

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="이 저장소의 북한 법: 담고 있는 것, 시행 연도별 변경, 공식 출처 대비 완전성, 담긴 내용의 정확성" src="data/effort-light.svg" width="880">
</picture>

북한의 법을 git 이력으로 담았습니다. 여기 있는 모든 나라가 공유하는 설계를 따릅니다: 항목마다 파일 하나, 시행된 날짜에 판본마다 커밋 하나, 그리고 각 변경을 만든 기록을 커밋의 작성자로 둡니다. 조선민주주의인민공화국의 사회주의헌법과 법률을, 대한민국 통일부가 북한정보포털에 게재한 그대로(2차 사본) 한국어로 담고 있으며, 법령 목록과 북한의 조약 관련 행위도 함께 담고 있습니다. `git blame`은 각 줄의 근거가 된 기록을 알려 주고, `git log`는 한 법률이나 조약에 관한 모든 항목을 나열하며, 날짜를 고르면 그날의 기록을 볼 수 있습니다.

[lexifina/global-law](https://github.com/lexifina/global-law)의 일부입니다. 모든 나라의 법을 담는 하나의 git 이력으로, 이 저장소는 북한의 국가 법이며 global-law는 이를 `north-korea/national/acts/`에서 읽습니다.

**현재 담긴 것:** 헌법([`헌법/`](헌법/README.md)) 6개 판본(1998-09-05, 2010-04-09, 2016-06-29, 2019-08-29, 2023-09-27, 2026-03-23)과 `법/<분야>/<법명>/` 아래 3개 부문의 법률 15개([`형법`](법/형·민사부문/형법/README.md), `형사소송법`, `민법`, `가족법`, `사회주의로동법`, 외국인투자 관련 법률 등), 56개 날짜별 판본의 조문 2,414개; [`STRUCTURE.md`](STRUCTURE.md)를 보십시오. 이와 함께 종전대로: [`catalogue/`](catalogue/README.md)에는 WIPO Lex가 기록한 법률과 기타 법령 25건(사회주의헌법, 형법과 형사소송법, 대부분 지식재산·외국인투자·무역에 관한 법률 18건, 시행규정 4건)이 제목, 날짜(1950년~2025년), 링크와 함께 나열되어 있습니다. [`treaties/`](treaties/README.md)에는 유엔 사무총장에게 기탁된 다자조약 31건에 대한 행위 38건(가입 19, 서명 10, 비준 6, 승인 2, 수락 1)이 1973년 5월 19일부터 2016년 12월 6일까지 기록되어 있고, [`wipo-treaties/`](wipo-treaties/README.md)에는 WIPO Lex가 기록한 46개 조약에서의 북한의 지위가 있습니다. [`legal-system/`](legal-system/README.md)에는 Wikidata의 몇 가지 사실이 있으며, 그 가운데 헌법에 관한 항목 6개가 있습니다. [`data/laws.csv`](data/laws.csv)는 커밋이 귀속된 기록 107건을 나열하고, [`REPRODUCE.md`](REPRODUCE.md)는 파일을 만든 방법을 설명합니다.

**2차 사본인 이유.** 북한은 읽을 수 있는 공식 법령을 온라인에 게시하지 않으므로(북한 자체 서버에는 접속하지 않습니다), 법령 본문은 통일부의 북한법령 데이터베이스(<https://nkinfo.unikorea.go.kr/NKLaw>)의 것이며, 모든 판본이 `Source-status: secondary copy` 트레일러로 이를 밝힙니다.

조문마다 파일 하나입니다: `헌법/제001조.md`는 헌법 제1조, `법/형·민사부문/형법/제061조.md`는 형법 제61조입니다. 다른 항목도 각각 파일 하나입니다: `catalogue/law-21231.md`는 1972년 12월 27일 채택되고 2019년 8월 29일까지 수정된 사회주의헌법에 대한 WIPO Lex의 항목입니다. 유엔 조약은 각각 유엔 조약 컬렉션 번호로 이름 붙인 파일 하나입니다: `treaties/untc-iv-11.md`는 아동의 권리에 관한 협약(IV-11)입니다.

법령 본문은 포털이 게재한 그대로 한국어이며, 그 밖의 기록은 WIPO Lex, 유엔 조약 컬렉션, Wikidata가 제공하는 대로 영어입니다.

## git 명령으로 묻기

| 질문 | 명령 |
| --- | --- |
| 헌법 제58조의 모든 판본 | `git log -p --word-diff -- 헌법/제058조.md` |
| 아동의 권리에 관한 협약에 대해 북한이 한 모든 행위 | `git log -p --word-diff -- treaties/untc-iv-11.md` |
| 각 줄은 어떤 행위가 썼는가? | `git blame treaties/untc-iv-11.md` |
| 협약 기록의 모든 판본과 각 판본의 날짜 | `git log --format="%h %(trailers:key=In-force,valueonly,separator=) %an" -- treaties/untc-iv-11.md` |
| 1990년 9월 1일 당시의 기록 | `python tools/on.py 1990-09-01 treaties untc-iv-11` |

**git 밖에서도** 이 기록을 무료로 공개 제공합니다:

- **[Claude에게 북한에 대해 묻기](https://global-law.lexifina.com/v1/try_claude?country=north-korea)**: 첫 질문이 준비된 상태로 Claude를 엽니다.
- **[ChatGPT에게 묻기](https://global-law.lexifina.com/v1/try_chatgpt?country=north-korea)**: ChatGPT에서 같은 질문.
- **[저희 사이트에서 북한 기록 검색](https://lexifina.com/law?country=north-korea&q=copyright)**: 제목 목록에서 "copyright"(저작권)를 검색합니다. 계정이 필요 없습니다.
- **[개발자 REST API](https://global-law.lexifina.com/v1/search_law?query=copyright&jurisdiction=north-korea)**: 같은 검색을 JSON으로, 키 없이. [문서는 여기](https://lexifina.com/api/global-law)에 있습니다.

두 어시스턴트 모두 무료 Global law 커넥터(MCP, `https://global-law.lexifina.com/mcp`)를 통해 기록을 읽습니다. 처음 사용할 때 채팅이 커넥터를 추가하는 링크를 줍니다. 한국어나 영어로 물어보십시오.

**직접 쉽게 호스팅하기.** git과 Python만 있으면 되고, 도구는 여러분의 컴퓨터에서 실행됩니다:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add north-korea/national/acts
python3 tools/law.py show 2026-01-01 north-korea/national/acts/treaties/untc-iv-11.md
```

Claude Code, Cursor, VS Code 또는 Codex에서 열면, 이 클론은 같은 도구를 가진 로컬 MCP 서버도 시작합니다([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## 날짜

각 커밋은 아시아/평양 시각 정오로 날짜가 매겨지고, 그 날을 `In-force:` 트레일러에 담습니다:

- 법령 본문은 포털이 기록한 대로, 그 법을 채택하거나 마지막으로 수정한 결정(최고인민회의 또는 최고인민회의 상임위원회 정령)의 날짜입니다(`In-force-basis: adoption-decree (as recorded by the Ministry of Unification North Korea Information Portal)`). 별도의 관보는 없습니다. 포털이 자체 기록 없이 게재한 옛 판본은 그 해 또는 그 이전의 마지막 기록된 결정에 맞춥니다(`Date-rule: edition-year`). [`STRUCTURE.md`](STRUCTURE.md)를 보십시오;
- WIPO Lex의 법률은 WIPO Lex가 기록한 날짜(공포, 발효, 시행 또는 채택 순): 지식재산법만 2025년 11월 1일 발효일로, 나머지는 모두 채택일로 날짜가 매겨집니다. 그 뒤의 "amended up to" 날짜는 파일 안에만 있습니다;
- 조약은 유엔 조약 컬렉션이나 WIPO Lex가 기록한 북한의 행위 날짜이며, Wikidata의 사실은 국가 수립일(1948년 9월 9일), 그다음은 읽은 날(2026년 10월 30일)입니다;
- git은 1970년 이전 날짜를 저장할 수 없으므로, 그 이전의 커밋 3개는 1970-01-01부터 1초 간격으로 날짜가 매겨지고, 실제 날짜는 `In-force:`에 있습니다. 날짜는 `git log --before`가 아니라 `tools/on.py`로 물어보십시오.

유엔 조약 행위는 각각 그 행위에(`Accession: Vienna Convention on Diplomatic Relations ...`), WIPO Lex 조약 행위는 각각 그 조약에, 날마다의 목록 항목은 그 날짜로 이름 붙인 기록에(`Catalogue entries of 1998-01-14`) 존재할 수 없는 이메일 주소와 함께 귀속됩니다. `legal-system/`, `wipo-treaties/`, `treaties/`의 첫 판본(현존하는 가장 오래된 판본)은 출처와 관계없이 빌드의 단일 발행자 이름 `Wikidata and the UN Treaty Collection (facts only)`에 귀속됩니다.

## 검증 방법

- `tools/check_repo.py`는 모든 판본을 시행일과 그 전날에 git에서 다시 읽어 코퍼스(이 저장소에는 없으며, 해시는 `data/corpus.sha256`에 있습니다)와 비교합니다. 또한 모든 커밋의 트레일러가 파싱되는지, `main`에 병합 커밋이 없는지, 미래 날짜의 커밋이 없는지 확인합니다.
- `tools/build.py`는 그 하나의 코퍼스 파일로 이력을 쓰며, 같은 코퍼스는 같은 커밋 해시를 냅니다. [`REPRODUCE.md`](REPRODUCE.md)는 이 빌드에 대해 검증이 아직 실행되지 않았고 두 번째 빌드와 비교하지 않았음을 기록합니다.
- `data/versions.json`은 각 판본의 출처를 제공합니다. 사실만 가져옵니다: 제목, 주제, 날짜, 링크.
- [vulnerabilities/](vulnerabilities/): global-law의 탐지기가 찾고 사람이 확인한, 이 법의 입법상 오류일 수 있는 부분. 아직 실행하지 않았습니다.

## 보여 주지 않는 것

- **법률의 모든 판본.** 포털이 게재한 판본(2004년~2026년)만 있으므로, 한 법률의 이력은 채택이 아니라 가장 오래된 게재 판본에서 시작하며, 두 판본 사이의 수정은 하나의 판본이 됩니다. 정령이나 규정은 없으며, 당 규정도 없습니다(포털이 날짜를 제공하지 않습니다).
- **북한 법률의 대부분.** 목록은 WIPO Lex의 것으로, 대부분 지식재산·외국인투자·무역법이며 모든 법률의 목록이 아닙니다. 판례는 없습니다.
- **수정과 법이 시행된 날.** 법률은 채택일로 날짜가 매겨지며, WIPO Lex가 적은 수정은 별도의 판본이 아닙니다.
- **대부분의 조약 행위.** 일부 유엔 조약 컬렉션 지위 페이지와 WIPO Lex 목록의 조약만 있으며, 양자조약, 조약 본문, 유보나 선언은 없습니다.
- **1997년 자유권규약 통지.** 시민적 및 정치적 권리에 관한 국제규약에서 탈퇴한다는 북한의 통지(1997년 8월 25일)는 행위로 표시되지 않습니다. 유엔 사무총장의 입장은 탈퇴가 불가능하다는 것입니다.

## 출처

| 출처 | 종류 | 과거 판본 | 비고 |
| --- | --- | --- | --- |
| [통일부 북한정보포털: 북한법령](https://nkinfo.unikorea.go.kr/NKLaw) | 한국어 법령 본문(2차 사본). 출처를 밝히면 비상업적 이용 무료 | 예, 각 게재 판본을 그 판본이 반영한 결정의 날짜에 | 2026년 11월 27일 읽음 |
| [WIPO Lex](https://www.wipo.int/wipolex/en/members/profile/KP) | 법률과 조약 목록(CC BY 4.0) | 예, 각 항목을 기록된 날짜에 | 법률 25건과 조약 46건: 제목, 주제, 날짜, 링크. 2026년 10월 30일 읽음 |
| [유엔 조약 컬렉션](https://treaties.un.org/) | 유엔 사무총장에게 기탁된 다자조약의 지위 페이지 | 예, 각 행위를 그 날짜에 | 사실만: 조약, 행위, 날짜, 기탁처. 2026년 10월 29일 읽음 |
| [Wikidata](https://www.wikidata.org/wiki/Q423) | 공개 사실(CC0) | 한 시점의 스냅숏 | 법체계에 관한 사실, 커뮤니티가 편집한 그대로 |

## 라이선스

[`LICENSE`](LICENSE)를 보십시오. 법령 본문은 통일부 북한정보포털의 것으로, 그 조건(비상업적 이용, 출처 표시, 문언 무변경)에 따라 사용합니다. 그 밖의 기록은 조약 본문 없이 사실만 가져옵니다: 조약 이름, 행위, 날짜, 그리고 WIPO Lex의 제목, 주제, 날짜, 링크. WIPO Lex의 콘텐츠는 CC BY 4.0이며(출처: 세계지식재산기구, 이 저장소를 보증하지 않음), Wikidata의 콘텐츠는 CC0입니다. Lexifina의 배열, 표, 커밋 메시지, 도구는 CC0 1.0입니다.

어떤 AI 모델도 법령 본문을 쓰거나 번역하거나 고치지 않았습니다. 스크립트는 AI 모델이 작성했으며, 이력을 빌드할 때 모델은 실행되지 않습니다([`REPRODUCE.md`](REPRODUCE.md) 참조).

## 시각화

- [visualisations/](visualisations/): 이 저장소에서 그린 차트. 아직 그리지 않았습니다.

## 더 보기

[lexifina/global-law](https://github.com/lexifina/global-law)에서:

- [FEATURES.md](https://github.com/lexifina/global-law/blob/main/FEATURES.md): 모든 기능, 그리고 모든 코퍼스가 지원해야 하는 것(`git blame`, `law.py`, MCP 도구)
- [FAQ.md](https://github.com/lexifina/global-law/blob/main/FAQ.md): 질문과 답변 · [CONTRIBUTING.md](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md): 변경 제안 · [MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md): MCP 서버 · [REPRODUCE.md](https://github.com/lexifina/global-law/blob/main/REPRODUCE.md): 만든 방법 · [CHANGELOG.md](https://github.com/lexifina/global-law/blob/main/CHANGELOG.md)
- [FRESHNESS.md](https://github.com/lexifina/global-law/blob/main/FRESHNESS.md): 각 코퍼스가 얼마나 최신인지 · [Monitoring](https://github.com/lexifina/global-law/tree/main/monitoring): 업데이트가 돌아가고 있는지 · [WATCHING.md](https://github.com/lexifina/global-law/blob/main/WATCHING.md): 각 공식 출처의 변경을 지켜보는 방법
- [performance/](https://github.com/lexifina/global-law/tree/main/performance): 도구의 속도, 측정값
- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): 세계 법의 차트와 다리
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): 공포된 입법의 오류
