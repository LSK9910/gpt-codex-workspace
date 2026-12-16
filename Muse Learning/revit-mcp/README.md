# Revit MCP 레퍼런스

HeerimAddin Muse 브리지에 핵심 도구를 이식할 때 참고한 오픈소스 Revit MCP
프로젝트들이다. 필요한데 없는 기능은 여기서 다시 가져와 이식한다.
조사/고정 시점: 2026-12-16.

## 프로젝트

### Horizun Revit MCP
- 저장소: https://github.com/HorizunGroup/horizun-revit-mcp
- 고정 커밋: e68495e77e3e7e272c935ffa7ae008a17511852e
- 라이선스: Apache-2.0 (Community 110 tools)
- 특징: dry-run 먼저 → 확인 토큰으로 적용 → 결과 재읽기 검증. 건축/구조/도면/수량/내보내기.
  DWG-to-BIM, MEP 라우팅, 패밀리 작성, 간섭 체크는 Pro 유료판 전용.
- 규모: src/Horizun.Revit 832파일 약 27.5만 줄. 통째 이식 대신 패턴/도구 선별 참고.

### RevitCortex
- 저장소: https://github.com/LuDattilo/RevitCortex
- 고정 커밋: 8b2556daefb2bf88f0a7a17bf28f2352fe0b0e33
- 라이선스: MIT (173 tools, Revit 2023-2027)
- 특징: 요소/뷰/시트/일람표/파라미터/재료/작성/내보내기/감사/IFC. 순수 C#.
  한국어 로케일 미지원(EN/IT/FR/DE)이라 파라미터명 매칭 주의.
- 규모: src/RevitCortex.Tools 193파일 약 4.2만 줄.

### mcp-servers-for-revit
- 저장소: https://github.com/mcp-servers-for-revit/mcp-servers-for-revit
- 고정 커밋: 86cf7057785f2423fc0d0892c9a5d9c93deb1aa3
- 라이선스: MIT (26 tools)
- 특징: Node MCP 서버 + WebSocket 플러그인. send_code_to_revit는 Roslyn 동적 컴파일로
  C# 코드를 Revit 안에서 실행한다.
- 규모: commandset 107파일 약 1.6만 줄.

## Heerim 브리지 이식 현황

전송 통로는 파일 큐(Documents\HeerimBridge inbox/outbox JSON)를 쓰고,
도구는 HeerimAddin 코드베이스에 맞춰 새로 작성한다.
쓰기 명령은 dryRun 기본값 true + 트랜잭션 + Undo 가능 원칙.

- v16: ping/selection_info/list_grids/list_imports/list_import_lines/move_element
- v17: create_wall
- v18: document_info/list_levels/list_views/list_sheets/list_elements/get_element/
  list_types/list_rooms/snapshot/execute_plan(기존 AI 채팅 계획 실행)/
  create_level/create_grid/copy_element/rotate_element/mirror_element/
  delete_elements(confirmCount 필수)/set_parameter/change_type/
  join_elements/unjoin_elements/pin_element/select_elements/
  create_sheet/create_floor_plan_view/place_view_on_sheet

## 아직 없는 기능 (필요해지면 위에서 가져올 것)

- 태그/치수 자동 배치, 일람표 작성/수정
- 내보내기(PDF/DWG/IFC/NWC), 수량/물량 산출
- MEP(덕트/배관 라우팅), 커튼월, 계단, 난간
- 패밀리 로드/배치 일반화, 그룹/어셈블리, 워크셋 관리
- 간섭 체크, 링크 관리, DWG-to-BIM
- 코드 실행 게이트(send_code 방식)는 보안 검토 후 별도 결정
