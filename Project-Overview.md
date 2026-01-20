# Project Overview

## 목적
- 브라우저 확장프로그램에서 사용자가 드래그/스크랩한 내용을 임시 저장(Draft)하고,
  추천값(프로젝트/단계/소제목)을 확인 후 최종 저장(Scrap)하는 백엔드 API를 제공한다.

## 핵심 플로우 (MVP)
1) Draft 생성 (추천 포함)
2) Draft 커밋 → Scrap 생성 + Draft 삭제
3) Scrap 목록 조회 / 상세 조회
4) Project 생성/수정/삭제/조회
5) 최근 저장 Scrap 기반 프로젝트 3개 조회 

## 인증/사용자 식별
- MVP에서는 로그인 없이 `X-User-Id` 헤더로 사용자 식별한다.
- 모든 API 요청은 `X-User-Id`를 포함해야 한다.

## 도메인 개요
- Projects: 사용자가 관리하는 프로젝트 목록
- Drafts: 임시 저장 (TTL 정책)
- Scraps: 최종 저장 데이터 (rawHTML 등)

## 기술 스택
- Spring Boot, JPA/Hibernate, Flyway
- PostgreSQL
- LLM 연동 (Gemini)
- 배포: GHCR + EC2 (Docker)
