# Muse Learning

Muse 스킬과 학습 방법을 모아두는 개인 저장소다.

실제 실행은 Muse 작업 공간에 설치된 스킬이 담당하고, 이 저장소는 백업·버전 관리·재설치용 보관본이다. 여기 파일을 고쳐도 설치된 스킬에 자동 반영되지는 않는다.

## 스킬 목록

| 스킬 | 설명 |
| --- | --- |
| [muse-active-learning](skills/muse-active-learning/SKILL.md) | 어려운 작업에서 막혔을 때 기억 확인 → 외부 조사 → 검증 → 방법 기록으로 이어지는 능동 학습 절차 (한글판). 간단한 작업은 거치지 않는다. |
| [muse-xkit](skills/muse-xkit/SKILL.md) | API 키·로그인 없이 X 게시글·댓글 읽기, 계정 글, 키워드 검색, 트렌드 확인 (한글판, 검사한 commit 50907f2 고정). |
| [ui-ux-pro-max](skills/ui-ux-pro-max/SKILL.md) | 업종·목적별 UI 디자인 패턴·스타일·색상·폰트·체크리스트 추천 (한글판, 검사한 commit 24355cf 고정, 로컬 데이터만 사용). |
| [scrapling](skills/scrapling/SKILL.md) | 웹사이트 데이터 수집·크롤링·마크다운 추출 (한글판, v0.5.3 고정, Muse 작업 공간 venv에 설치). |

## 설치 방법

1. `skills/` 아래 원하는 스킬 폴더를 Muse 커스텀 스킬 폴더(`~/workspace/custom-skills/`)에 복사한다.
2. 스킬에 `templates/AGENTS-추가문.md`가 있으면 그 내용을 `~/AGENTS.md`에 추가한다.
3. `templates/방법.md`가 있고 `~/memory/방법.md`가 아직 없으면 복사해 방법 기록을 시작한다.

## 출처

- muse-active-learning 원본: https://github.com/shuo4476-ship-it/muse-active-learning (MIT License)
- muse-xkit 원본: https://github.com/Jonnyhlkw/muse-xkit (MIT License)
- ui-ux-pro-max 원본: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (MIT License)
- scrapling 원본: https://github.com/D4Vinci/Scrapling (BSD-3-Clause License)
- 이 저장소의 한글판은 원본을 번역하고, 간단한 작업 제외·승인 조건 축소 등 사용 방식에 맞게 조정한 버전이다.
