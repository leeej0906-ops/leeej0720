# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 현재 상태

이 프로젝트는 **구현 이전 단계**다. 저장소에는 현재 `prd.md`(제품 스펙)와 에디터 설정만 있으며, 코드·빌드 시스템·테스트는 아직 없다. `prd.md`가 진실의 원천이므로, 코드를 작성하기 전에 반드시 먼저 읽는다.

## 무엇을 만드는가

"영화감상 클래스" 예약 문의 관리 서비스 — Supabase를 백엔드로 쓰는 2페이지 정적 사이트다.

- **`index.html`** — 고객용 공개 페이지. 서비스 소개 + 예약 문의 폼(Create). 로그인 없음.
- **`admin.html`** — 사장 전용 페이지. 로그인 폼 → 접수 내역 표, 각 행에 확정/삭제 버튼, 로그아웃 (Read / Update / Delete).

데이터 모델 (Supabase 단일 테이블): 이름, 연락처, 희망 날짜, 요청사항, 상태(기본값 "대기", "대기"/"확정"만), 접수 시각(자동). 정렬은 접수 시각 내림차순("최신순").

## 핵심 아키텍처 제약: 보안은 UI가 아니라 RLS에 있다

브라우저가 Supabase를 직접 호출하므로, `admin.html`에서 버튼을 숨기는 것만으로는 아무것도 보호되지 않는다. 모든 접근 제어는 **반드시 Supabase의 Row Level Security(RLS) 정책**으로 테이블에서 강제해야 한다.

- `anon`(비로그인): **INSERT만 허용.** SELECT / UPDATE / DELETE 전면 차단 — 그렇지 않으면 누구나 API로 전체 고객의 이름+연락처를 조회하거나 접수를 수정·삭제할 수 있다.
- `authenticated`(사장): SELECT / UPDATE / DELETE 허용하되, RLS 조건에서 **관리자 이메일 1개로만 제한**한다.

고객 회원가입도, 관리자 가입 기능도 없다 — 관리자 계정 1개는 Supabase 대시보드에서 직접 생성한다. 누가 무엇을 할 수 있는지에 대한 변경은 페이지 마크업이 아니라 RLS 정책에 반영해야 한다. `prd.md`에 정의된 5가지 CRUD 흐름을 넘어서는 기능은 추가하지 않는다.
