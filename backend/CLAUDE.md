# CLAUDE.md — backend/

FastAPI + SQLAlchemy 2.x 백엔드 전용 가이드.

## 디렉터리 구조

```
backend/
  pyproject.toml
  Dockerfile
  Makefile
  alembic.ini
  .env.example
  app/
    main.py                 # FastAPI 진입점, RegistryError 핸들러
    config.py               # pydantic-settings 환경변수
    exceptions.py           # RegistryError (code, message, status_code)
    api/
      auth.py               # POST /auth/login, /logout; GET /auth/me (단일 관리자)
      projects.py           # /projects (생성은 관리자, 조회는 키 프로젝트로 제한)
      admin_projects.py     # /admin/projects (관리자 전용)
      admin_api_keys.py     # /admin/api-keys 발급·목록·폐기 (관리자 전용)
      entities.py           # POST/GET/PATCH /entities
      aliases.py            # POST/GET /entities/{id}/aliases, GET /resolve, PATCH alias 비활성화
      contexts.py           # POST/GET /entities/{id}/contexts
      relations.py          # POST /relations, GET /entities/{id}/relations
      tags.py               # POST/DELETE /entities/{id}/tags, GET /tags
      ingest.py             # POST /ingest/batch
      bundles.py            # POST /context-bundle
      search.py             # GET /search
      export.py             # GET /export/agents-md, GET /export/openapi
      validate.py           # POST /validate-references
    auth/
      dependencies.py       # Actor(관리자 쿠키 | Bearer API Key), get_actor / require_admin / require_write
      policy.py             # 권한 규칙 (관리자 전체, 키는 자기 프로젝트 + 공개 엔티티)
    domain/
      enums.py              # EntityType, EntityStatus, ContextType, RelationType, Locale
      models.py             # SQLAlchemy ORM (Entity, EntityAlias, Project, ApiKey, …) + UtcDateTime
      schemas.py            # Pydantic v2 request/response
    repository/             # DB 접근 계층
      entity_repository.py
      alias_repository.py
      context_repository.py
      relation_repository.py
      api_key_repository.py
      project_repository.py
      history_repository.py
    service/                # 비즈니스 로직
      entity_service.py
      alias_service.py
      context_service.py
      relation_service.py
      auth_service.py       # 관리자 로그인(env 비교), JWT 발급, API Key 발급·검증
      project_service.py    # 프로젝트 생성·수정
      bundle_service.py
      ingest_service.py
      search_service.py
      export_service.py     # AGENTS.md / OpenAPI 3.1.0 export
      validate_service.py   # PR 참조 검증 (UUID / alias 일괄 검증)
    mcp/
      server.py             # FastMCP 인스턴스 (streamable_http_path="/")
      tools.py              # 7개 read-only tool (프로젝트 범위 필터 적용)
      http_auth.py          # /api/v1/mcp API Key 인증 ASGI 미들웨어
      scope.py              # per-request 프로젝트 가시성 헬퍼
    db/
      session.py            # async_session_factory, SQLite PRAGMA(WAL·FK·busy_timeout) + BEGIN IMMEDIATE
      migrations/           # Alembic (versions/001_baseline.py, render_as_batch)
  tests/
    conftest.py
    test_project_api.py
    test_admin_projects_api.py
    test_auth_single_admin.py
    test_sqlite_specific.py
    test_entity_api.py
    test_entity_list_api.py
    test_alias_resolve.py
    test_alias_deactivate.py
    test_context_api.py
    test_context_bundle.py
    test_tag_api.py
    test_history_api.py
    test_revision_compare_api.py
    test_ingest_batch.py
    test_mcp_tools.py
    test_relation_api.py
    test_domain_schemas.py
    test_examples.py
    test_search_api.py
    test_export_agents_md.py
    test_export_openapi.py
    test_validate_references_api.py
    test_audit_log.py
    test_observability.py
```

## 개발 환경

```bash
# 의존성 설치 (backend/ 에서)
uv pip install -e ".[dev]"
# 의존성을 바꾼 뒤 (pyproject.toml 수정 후)
make lock   # uv.lock(로컬 전용, gitignore) 갱신 + requirements.lock(커밋 대상) 재생성
# (uv.lock은 로컬 저장소 주소가 기록돼 gitignore. 이미지는 requirements.lock을 --require-hashes로 설치)

# 개발 서버 (hot-reload)
uvicorn app.main:app --reload --port 8000

# 테스트 — 반드시 .venv 파이썬 사용
.venv/bin/pytest tests/ -q
.venv/bin/pytest tests/test_alias_resolve.py -v     # 단일 파일
.venv/bin/pytest tests/ -k "ambiguous" -v           # 키워드 필터

# DB 마이그레이션
alembic upgrade head
alembic revision --autogenerate -m "describe change"

# MCP 서버는 api 앱에 streamable-http로 마운트됨 (/api/v1/mcp). 단독 실행 없음.
# uvicorn app.main:app 기동 후 http://localhost:8000/api/v1/mcp 로 접속.
```

## 환경변수

`.env.example`을 복사해서 `.env` 생성:

```
DATABASE_URL=sqlite+aiosqlite:///./registry.db
ADMIN_LOGIN_ID=admin
ADMIN_PASSWORD=          # 필수 — 없으면 로그인 503
JWT_SECRET=              # 선택 — 없으면 기동마다 새로 생성
```

테스트는 임시 디렉토리의 SQLite 파일(`:memory:` 아님)을 쓰고, `TEST_DATABASE_URL`이 있으면 그것을 우선한다.
`ADMIN_PASSWORD`도 `conftest.py`가 테스트 값으로 주입한다.

## 레이어 구조 및 규칙

```
api/        → HTTP 요청/응답 변환만. 비즈니스 로직 없음.
service/    → 비즈니스 로직. 트랜잭션 경계는 service에서 관리.
repository/ → SQLAlchemy 쿼리만. session을 외부에서 주입받음.
domain/     → enums, ORM models, Pydantic schemas. 순수 데이터 정의.
```

- **service는 repository를 직접 new** (`EntityRepository(session)`) — DI 컨테이너 없음.
- **API 에러는 `RegistryError`** (`app/exceptions.py`)를 raise. `main.py`의 핸들러가 표준 JSON으로 변환.
- **session은 `async with async_session_factory() as session`** 패턴 사용. 커밋은 service에서.

## DB 테이블 요약

| 테이블 | 역할 |
|--------|------|
| `project` | 프로젝트 (id, alias, description, is_active) |
| `api_key` | API Key (key_hash, name, project_id NOT NULL, scope read/write, expires_at, last_used_at, revoked_at) |
| `entity` | UUID, type, canonical_name, status, confidence, project_id |
| `entity_alias` | locale별 alias (unique 제약 없음, is_active로 비활성화) |
| `entity_context` | context_type별 텍스트 (RAG 단위) |
| `entity_relation` | from/to entity 간 관계 (CONTAINS, RELATED_TO, USES 등) |
| `entity_metadata` | JSON 타입별 상세 필드 |
| `entity_tag` | entity ↔ tag 다중 부착 |
| `entity_history` | entity 변경 이력 (field, old_value, new_value) |
| `source_ref` | 원본 문서 참조 |

Entity status: `candidate` → `active` → `deprecated` / `archived`

## 도메인 enum 값 (코드 작성 시 참조)

```python
EntityType:   UI_AREA | FEATURE | INFRA_UNIT | API | CODE_SYMBOL | ISSUE
EntityStatus: candidate | active | deprecated | archived
ContextType:  summary | details | business_rule | validation_rule |
              implementation_hint | security_note | infra_note |
              compatibility_note | exception_case
RelationType: CONTAINS | RELATED_TO | USES | IMPLEMENTED_BY |
              READS_FROM | WRITES_TO | DEPENDS_ON | CALLS
Locale:       ko | en
```

## API 엔드포인트 목록

> `/health`를 제외한 모든 경로는 `API_PREFIX = "/api/v1"` 아래에 있다 (`app/main.py`, Swagger: `/api/v1/docs`). 아래 표는 prefix를 생략해 표기한다. 리버스 프록시 규격은 `docs/12-reverse-proxy.md`.

### 인증

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/auth/login` | 로그인 (JWT 발급) |
| POST | `/auth/logout` | 로그아웃 (세션 무효화) |
| GET | `/auth/me` | 관리자 세션 확인 (API Key는 403) |
| GET/POST | `/admin/api-keys` | API Key 목록·발급 (관리자, `project_id` 필수·`scope`·`expires_at`) |
| DELETE | `/admin/api-keys/{id}` | API Key 폐기 (관리자) |

### 프로젝트

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/projects` | 프로젝트 생성 |
| GET | `/projects` | 프로젝트 목록 |
| GET | `/projects/{id}` | 프로젝트 조회 |

### Registry

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/entities` | entity 생성 (id 지정 가능) |
| GET | `/entities` | entity 목록 조회 (필터·페이징) |
| GET | `/entities/{id}` | entity 조회 |
| PATCH | `/entities/{id}` | entity 수정 (id·type 변경 불가) |
| GET | `/entities/{id}/mockup` | UI_AREA `metadata.mockup` → 목업 HTML 렌더 (text/html, 비-UI_AREA 400, 범위밖 404) |
| POST | `/entities/{id}/aliases` | alias 추가 |
| GET | `/entities/{id}/aliases` | alias 목록 |
| PATCH | `/entities/{id}/aliases/{alias_id}` | alias 비활성화 |
| GET | `/resolve` | alias → entity resolve |
| POST | `/entities/{id}/contexts` | context 추가 |
| GET | `/entities/{id}/contexts` | context 목록 |
| POST | `/entities/{id}/tags` | tag 부착 |
| DELETE | `/entities/{id}/tags/{tag}` | tag 제거 |
| GET | `/entities/{id}/history` | 변경 이력 |
| GET | `/entities/{id}/revisions` | revision 목록 |
| GET | `/entities/{id}/revisions/compare` | revision 비교 |
| POST | `/relations` | relation 생성 |
| GET | `/entities/{id}/relations` | relation 목록 (direction, max_depth) |
| GET | `/search?q=&types=&limit=` | entity 검색 |
| POST | `/context-bundle` | BFS context bundle |
| POST | `/ingest/batch` | 일괄 ingest |
| GET | `/export/agents-md` | AGENTS.md 형식 컨텍스트 내보내기 |
| GET | `/export/openapi` | OpenAPI 3.1.0 spec (JSON/YAML) 내보내기 |
| POST | `/validate-references` | PR 내 참조 일괄 검증 (UUID / alias) |
| GET | `/health` | 헬스체크 |

## MCP Tool 목록

streamable-http로 `api` 앱의 `/api/v1/mcp`에 마운트(read-only, API Key 인증). 모든 tool은
호출자의 API Key 프로젝트 범위(`visible_project_ids`)로 결과를 필터링한다 —
범위 밖 entity는 `ENTITY_NOT_FOUND`로 은닉되거나 결과에서 제외된다.

| Tool | 설명 |
|------|------|
| `resolve_alias` | alias → entity (not_found/resolved/ambiguous) |
| `get_entity` | 참조(UUID/PROJECT@UUID/PROJECT@TAG/PROJECT_ID-TYPE-N)로 entity 조회, deprecated warning 포함 |
| `search_entities` | alias exact → canonical_name partial 순 검색 |
| `get_related_entities` | 관련 entity 조회 (direction, max_depth) |
| `get_context_bundle` | 핵심 tool — BFS로 관련 entity/context/relation 묶음 반환 |
| `get_entity_history` | entity 변경 이력 조회 |
| `validate_references` | ID/alias 유효성 일괄 검증 |

## API 응답 형식

모든 응답: `{"ok": true, "data": {...}}` 또는 `{"ok": false, "error": {"code": "...", "message": "..."}}`.

## 핵심 불변 규칙

- `entity.id` (UUID)는 생성 후 절대 변경 금지. PATCH에서 `id`·`type` 필드 수신 시 무시.
- `entity.short_seq`(짧은 식별자 순번)는 부여 후 불변. project_id 있는 엔티티에만
  `(project_id, type)` 단위로 1부터 발급(`BEGIN IMMEDIATE` 쓰기 직렬화 + `UNIQUE`로 동시성 안전).
  짧은 식별자 `PROJECT_ID-TYPE-N`은 저장하지 않고 `Entity.short_id`로 파생.
- alias는 unique 제약 없음. 중복 resolve 시 `ambiguous` 반환 — 임의 선택 금지.
- deprecated entity는 DELETE 금지. `status=deprecated` + `replacement_entity_id` 기록.
- MCP tool은 read-only만. write tool 추가 금지.

## 참조 패턴 (4종)

`EntityService.resolve_ref`(REST·MCP 공통 chokepoint) + `ref_pattern.parse_ref`에서 처리.

| 패턴 | 예시 | 비고 |
|------|------|------|
| UUID | `71f9e0d0-...` | 전역 |
| PROJECT_ID@UUID | `WEB@71f9e0d0-...` | project 불일치 시 `PROJECT_SCOPE_MISMATCH` |
| PROJECT_ID@TAG | `WEB@auth` | 복수 매칭 시 `AMBIGUOUS_TAG_REF` |
| PROJECT_ID-TYPE-N | `WEB-FEATURE-12` | 짧은 식별자. `(project_id,type,short_seq)` 단일 조회 |

## Batch Ingest 검증 순서

`POST /ingest/batch` 처리 흐름:

1. `source_ref` upsert (같은 URI면 재사용)
2. entity upsert — id 있으면 update, 없으면 insert. **type 변경 시 400 `TYPE_CHANGE_FORBIDDEN`**
3. alias upsert — `(entity_id, locale, alias)` 조합이 active면 스킵
4. context insert
5. relation 검증 — `from_entity_id`/`to_entity_id`가 배치 내부 또는 DB에 존재해야 함. 없으면 400 `INVALID_RELATION_TARGET`
6. relation insert

응답 `BatchIngestResult.entities[]` — 각 입력 entity를 `index`(요청 순서) ↔ 저장된
`entity_id` 매핑으로 반환한다 (`canonical_name`, `operation: created|updated`,
locale별 활성 `aliases` 동봉). `id` 없이 업로드해 서버가 UUID를 발급한 경우에도
재조회 없이 식별자를 확보할 수 있다. relation은 입력 시 id를 직접 지정하므로 제외.

## Context Bundle BFS

`POST /context-bundle` 알고리즘:

1. `root_ids` 존재 검증 → 없으면 404
2. root entity 조회
3. BFS로 relation graph 탐색 (`max_depth` 제한)
4. `include_types` / `include_relations` 필터 적용
5. 모든 entity의 context 조회
6. `token_budget` 초과 시 우선순위 컷:
   `summary > business_rule > validation_rule > implementation_hint > security_note > infra_note > details > compatibility_note > exception_case`
7. deprecated entity → `warnings`에 추가 (`replacement_entity_id` 포함)

## 테스트 구조

```
conftest.py                    DB 픽스처 (schema drop/create, table clean), 공유 fixture
test_project_api.py            프로젝트 CRUD, 키 범위 엔티티 접근
test_admin_projects_api.py     관리자 프로젝트 관리 API
test_auth_single_admin.py      관리자 로그인(503/401), 키 발급·scope·만료·폐기, X-API-Key 거부
test_sqlite_specific.py        tz 붙은 timestamp, 동시 short_seq, FK cascade
test_entity_api.py             Entity CRUD, PATCH 제한, deprecated
test_entity_list_api.py        GET /entities 목록 조회, 필터·페이징
test_alias_resolve.py          ambiguous/resolved/not_found, locale/type 필터
test_alias_deactivate.py       alias 비활성화 (PATCH)
test_context_api.py            Context 추가/조회, 필터
test_context_bundle.py         depth, token_budget, deprecated warning
test_tag_api.py                tag 부착/제거, 다중 tag
test_history_api.py            entity 변경 이력 조회
test_revision_compare_api.py   revision 목록 및 비교 API
test_ingest_batch.py           upsert, type 변경 금지, relation 검증
test_mcp_tools.py              MCP 7개 tool 직접 호출
test_relation_api.py           relation 생성/조회, direction/depth
test_domain_schemas.py         Pydantic 스키마 검증
test_examples.py               docs/10 예제 기반 DoD 통합 테스트
test_search_api.py             GET /search (alias exact, canonical partial, type filter)
test_export_agents_md.py       GET /export/agents-md — AGENTS.md 포맷 검증
test_export_openapi.py         GET /export/openapi — JSON/YAML OpenAPI 3.1.0 검증
test_validate_references_api.py POST /validate-references — valid/ambiguous/missing 분류
test_audit_log.py              Audit Log 기록 및 조회
test_observability.py          Observability 엔드포인트
test_entity_mockup_api.py      GET /entities/{id}/mockup — UI_AREA 렌더, 비-UI_AREA 400, 범위밖 404, XSS 이스케이프
```

테스트는 **실제 SQLite 파일 DB**에서 실행 (앱과 같은 PRAGMA·트랜잭션 설정). mock DB 사용 금지.

각 테스트는 `_clean_tables` fixture로 테이블 전체 truncate 후 실행.

## 주의사항
- MCP server는 **streamable-http** transport로 `api` 앱의 `/api/v1/mcp`에 마운트 (`app/main.py`의 `app.mount(f"{API_PREFIX}/mcp", McpApiKeyAuthMiddleware(mcp.streamable_http_app()))`). stdio(`python -m app.mcp`)는 폐기. 클라이언트는 `http://<host>:8000/api/v1/mcp`로 접속하며 `Authorization: Bearer <api-key>` 헤더 필수 (`X-API-Key` 폐기). Host 헤더는 기본 `localhost`만 허용하고(DNS rebinding 방어, 그 외 421) `MCP_ALLOWED_HOSTS`(쉼표 구분)로 추가한다 — compose는 게이트웨이용 `api:*`. 외부 에이전트의 권장 진입점은 프론트 BFF `:3000/api/v1/mcp` (단계 C 스트리밍 프록시, 백엔드와 같은 경로) — `:8000`은 루프백/dev용. lifespan에서 `mcp.session_manager.run()`을 `AsyncExitStack`으로 기동한다.
- `pyproject.toml`의 `mcp>=1.0.0` 의존성은 시스템 Python이 아닌 `.venv`에만 설치됨 — 항상 `.venv/bin/python` 사용.
