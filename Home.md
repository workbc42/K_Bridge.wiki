# Documentation

프로젝트 문서 모음

## Contents
- API 스펙: `API.md`
- API 라우트 구조: `API_ROUTES.md`
- DB 스키마: `DB_SCHEMA.md`
- PostgreSQL 영속화 런북: `POSTGRES_PERSISTENCE.md`
- Windows 로컬 PostgreSQL 설치 가이드: `LOCAL_POSTGRES_SETUP_WINDOWS.md`
- 요구사항: `REQUIREMENTS.md`
- 프론트 디자인: `FRONTEND_DESIGN.md`
- Stitch 디자인 핸드오프: `STITCH_DASHBOARD_HANDOFF.md`
- 인코딩 가이드: `ENCODING.md`
- 개발 분기 로그: `DEV_BRANCH_LOG.md`
- 오늘 문서 상태 요약: `TODAY_MD_STATUS_2026-02-11.md`
- CI/Build/Test 오류 수정 리포트: `CI_BUILD_TEST_FIX_2026-02-11.md`
- 기타: `ARCHITECTURE.md`, `DEPLOYMENT.md`, `SETUP.md`, `FAQ.md`

## Wiki 동기화
GitHub Wiki는 별도 repo로 동작하므로, `docs/` 내용을 자동으로 동기화하도록 GitHub Actions를 설정했습니다.

### 초기 1회 설정
1. GitHub repo → `Settings` → `Secrets and variables` → `Actions`
2. `New repository secret` 클릭
3. 이름: `WIKI_SYNC_TOKEN`
4. 값: `repo` 권한이 있는 GitHub Personal Access Token

### 동작 방식
- `main` 브랜치에 `docs/**` 변경이 push되면 자동으로 Wiki에 반영됩니다.
- 필요 시 GitHub Actions에서 `Sync docs to wiki` 워크플로우를 수동 실행할 수 있습니다.
- `docs/README.md`는 Wiki의 `Home.md`로 자동 복사됩니다.
- `docs/` 폴더 구조를 기반으로 Wiki `_Sidebar.md`가 자동 생성됩니다.
- `_Sidebar.md` 링크 텍스트는 각 파일의 첫 줄 헤더(`# 제목`)를 사용합니다.
- `_Sidebar.md`는 API/DB/Setup/General 섹션으로 정렬됩니다.
- `docs/README.md` 하단에 `Wiki Index` 섹션이 자동 추가됩니다.
- `docs/.wikiignore`에 경로를 적으면 Wiki 동기화 대상에서 제외됩니다(한 줄에 하나).

## Wiki Index
- [Home](Home)

### API
- [﻿# API 스펙](API)
- [﻿# 백엔드 API 스펙 → 라우트/컨트롤러 구조 정리](API_ROUTES)

### DB
- [﻿# DB 스키마 구체화](DB_SCHEMA)

### Setup
- [﻿# 설치 가이드](SETUP)
- [﻿# 배포 가이드](DEPLOYMENT)

### General
- [﻿# 데이터베이스 스키마](DATABASE)
- [﻿# 아키텍처 문서](ARCHITECTURE)
- [﻿# CI Error Fix Report (2026-02-11)](CI_BUILD_TEST_FIX_2026-02-11)
- [﻿# 기여 가이드](CONTRIBUTING)
- [﻿# Development Branch Log](DEV_BRANCH_LOG)
- [﻿# 한글 깨짐 원인 점검 및 UTF-8 정상화](ENCODING)
- [﻿# 자주 묻는 질문](FAQ)
- [﻿# 프론트 기본 화면/디자인 골격](FRONTEND_DESIGN)
- [K_Bridge GitHub 워크플로 가이드](GitHub_워크플로가이드)
- [﻿# 내부 주문 접수 대시보드 프리뷰](INTERNAL_DASHBOARD)
- [﻿# 내부 대시보드 프리뷰 코드 (UI + 스타일)](INTERNAL_DASHBOARD_CODE)
- [﻿# 내부 대시보드 레이아웃 기획 보완안](INTERNAL_DASHBOARD_LAYOUT_REVIEW)
- [﻿# 내부 대시보드 기획/설계 정리](INTERNAL_DASHBOARD_PLAN)
- [﻿# 내부 대시보드 스켈레톤 설계 문서](INTERNAL_DASHBOARD_SKELETON)
- [﻿# Local PostgreSQL Setup (Windows)](LOCAL_POSTGRES_SETUP_WINDOWS)
- [﻿# 주문 히스토리/추천 MVP 스키마](ORDER_HISTORY_SCHEMA)
- [﻿# PostgreSQL Persistence Runbook](POSTGRES_PERSISTENCE)
- [﻿# 추천/재주문 MVP UI·플로우](REORDER_RECOMMEND_FLOW)
- [﻿# 요구사항 정의서](REQUIREMENTS)
- [﻿# Stitch Handoff: Frontend Dashboard Design Spec](STITCH_DASHBOARD_HANDOFF)
- [﻿# Today MD Status (2026-02-11)](TODAY_MD_STATUS_2026-02-11)
- [﻿# GitHub Wiki 자동 동기화 가이드](WIKI_SYNC_GUIDE)
- [HPHour 메뉴 및 관리자 대시보드 개발 작업 내역](hphour/work_log_20260213)
