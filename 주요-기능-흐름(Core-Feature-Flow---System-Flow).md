# 주요 기능 흐름(Core Feature Flow / System Flow)

## 구성 요소
- Browser Extension: 드래그/스크랩 → Draft 생성 요청
- Backend API: 추천/저장/조회/요약 제공
- PostgreSQL: 프로젝트/드래프트/스크랩 저장
- LLM Provider: 추천/요약 생성 (실패 시 폴백)

## 전체 흐름 (Draft → Commit)
1) 확장프로그램이 사용자가 드래그한 텍스트를 전송
2) 백엔드가 프로젝트 컨텍스트 기반으로 추천 생성(LLM/휴리스틱)
3) Draft 저장(TTL) 후 draftId + 추천 반환
4) 사용자가 추천을 확정/수정 후 commit 요청
5) Scrap 생성 및 저장 + Draft 삭제(트랜잭션)

## 시퀀스 다이어그램 
```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant X as Extension
  participant B as Backend
  participant D as PostgreSQL
  participant L as LLM

  U->>X: 드래그/스크랩 완료
  X->>B: POST /api/drafts (plain text)
  B->>D: 최근 컨텍스트 조회
  B->>L: 추천 생성 요청
  alt LLM 성공
    L-->>B: 추천 결과
  else LLM 실패/타임아웃
    B->>D: 최근 스크랩 기반 폴백
  end
  B->>D: Draft 저장 (TTL)
  B-->>X: draftId + recommendation

  U->>X: 추천 확정 후 저장
  X->>B: POST /api/drafts/{draftId}/commit
  B->>D: Draft 검증/만료 체크
  B->>D: Scrap 생성/저장
  B->>D: Draft 삭제
  B-->>X: scrapId 반환
