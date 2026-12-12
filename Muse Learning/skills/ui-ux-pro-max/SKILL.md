---
name: ui-ux-pro-max
description: 웹·앱 UI를 새로 만들거나 기존 화면 디자인을 손볼 때 사용한다. 업종·목적에 맞는 디자인 패턴, 스타일, 색상, 폰트, 피해야 할 요소, 접근성 체크리스트를 로컬 데이터로 추천받는다.
---

# UI/UX 디자인 추천 (UI UX Pro Max 한글판)

원본: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (MIT)
설치 버전: commit 24355cfcc5296872bd9ebda9fe523f8b92230075 (2026-12-12 검사 후 고정 설치. 스크립트는 네트워크 호출 없이 로컬 CSV 데이터만 사용한다.)

## 언제 쓰나

- 새 웹페이지·앱·대시보드 화면을 만들 때
- 기존 화면의 색상, 폰트, 레이아웃을 개선할 때
- 디자인 방향을 정하기 전에 후보를 비교할 때

단순한 문구 수정, 버그 수정, 데이터 작업에는 쓰지 않는다.

## 명령

```bash
# 디자인 시스템 전체 추천
python3 ~/workspace/custom-skills/ui-ux-pro-max/scripts/design_system.py "<영어 설명>" -p "<프로젝트 이름>"
python3 ~/workspace/custom-skills/ui-ux-pro-max/scripts/design_system.py "<영어 설명>" -p "<프로젝트 이름>" --format markdown

# 개별 검색 (스타일, 색상, 폰트 등)
python3 ~/workspace/custom-skills/ui-ux-pro-max/scripts/search.py --help
```

검색어는 영어가 잘 맞는다. 예: `fintech stock dashboard dark`, `beauty spa landing page`, `ai chat companion app`

## 규칙

- 추천 결과는 참고안이다. 사용자의 기존 취향(젊고 캐주얼한 방향, 한글 UI)과 프로젝트의 기존 테마가 우선한다. 기존 앱을 손볼 때는 전체를 갈아엎지 말고 색상·폰트·체크리스트처럼 맞는 부분만 골라 적용한다.
- 패턴 추천은 랜딩페이지 쪽으로 치우칠 수 있다. 대시보드·도구형 화면에서는 구조 추천을 그대로 따르지 않는다.
- 적용 전 체크리스트(대비 4.5:1, 포커스 표시, 반응형 너비, 모션 줄이기)를 확인한다.
- 추천을 적용할 때는 무엇을 왜 바꿨는지 사용자에게 짧게 알린다.
