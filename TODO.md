# TODO — django-ninja-aio-crud

> Tracked improvement tasks, organized by priority.

---

## Completed

| # | Task | File(s) | Version | Description |
|---|------|---------|---------|-------------|
| 39 | ~~Django 6.1 / Ninja 1.8 support~~ | `pyproject.toml`, CI dependency locks | v3.0.3 | Verify the latest stable releases with SQLite, PostgreSQL and library integration tests while retaining the minimum supported versions. |
| 1 | ~~Bounded `_relation_cache`~~ | `models/utils.py` | v2.25.0 | LRU cache (`maxsize=512`). |
| 2 | ~~Mutable default arguments~~ | `schemas/helpers.py` | — | Not a bug: Pydantic v2 deep-copies. |
| 3 | ~~Bulk operations~~ | `models/utils.py`, `views/api.py` | v2.27.0 | Bulk create/update/delete with partial success. |
| 4 | ~~Custom actions decorator~~ | `decorators/actions.py`, `views/api.py` | v2.27.0 | `@action` for detail/list endpoints. |
| 5 | ~~Ordering / sorting~~ | `views/api.py` | v2.27.0 | `ordering_fields` and `default_ordering`. |
| 6 | ~~Granular permission system~~ | `views/mixins.py`, `exceptions.py` | v2.28.0 | `PermissionViewSetMixin`, `RoleBasedPermissionMixin`, `ForbiddenError`. |
| 7 | ~~Auto-generate Django Admin~~ | `admin.py`, `models/serializers.py` | v2.28.0 | `@register_admin`, `as_admin()`, `model_admin_factory()`. |
| 8 | ~~Cursor-based pagination~~ | `views/api.py`, `helpers/api.py` | v2.28.0 | List views return QuerySet to `@paginate`. |
| 9 | ~~Bulk response fields~~ | `views/api.py`, `models/utils.py` | v2.28.0 | `bulk_response_fields` attribute. |
| 10 | ~~Partial update validation~~ | `models/utils.py`, `views/api.py` | v2.28.0 | `require_update_fields = True`. |
| 11 | ~~Operation hooks~~ | `views/api.py` | v2.28.0 | `on_before_operation`, `on_before_object_operation`, `on_list_queryset`. |
| 12 | ~~Soft delete mixin~~ | `views/mixins.py` | v2.29.0 | `SoftDeleteViewSetMixin` — flag-based delete, auto-filter, `POST /restore`, `DELETE /hard-delete`. |
| 13 | ~~Performance: N+1 M2M batch~~ | `helpers/api.py` | v2.29.0 | Batched `filter(pk__in=...)` in M2M validation instead of per-PK queries. |
| 14 | ~~Performance: batch field resolve~~ | `models/utils.py` | v2.29.0 | Single `sync_to_async` for all field objects instead of N thread pool switches. |
| 15 | ~~Performance: COUNT optimization~~ | `views/api.py` | v2.29.0 | `.acount()` instead of `.values(pk).acount()` subquery. |
| 16 | ~~Performance: prefetch without refetch~~ | `models/utils.py` | v2.29.0 | `aprefetch_related_objects` instead of full object refetch after update. |
| 17 | ~~Performance: cache key id()~~ | `models/utils.py` | v2.29.0 | `id()` O(1) instead of `str()` O(n) for cache keys. |
| 18 | ~~Performance: cached_property~~ | `models/utils.py` | v2.29.0 | `pk_field_type`, `model_fields`, `model_name`, `model_pk_name` computed once. |
| 19 | ~~Performance: no .copy() on cache~~ | `models/utils.py` | v2.29.0 | Removed redundant list copies on cache hit/miss. |
| 20 | ~~Performance: getattr vs model_dump~~ | `views/api.py` | v2.29.0 | `_get_pk` uses direct attribute access instead of full schema serialization. |
| 21 | ~~Multi-field search~~ | `views/mixins.py` | v2.29.0 | `SearchViewSetMixin` — `?search=` across configurable fields with OR logic, composable with all filter mixins. |
| 22 | ~~Reactive model hooks~~ | `models/hooks.py`, `models/serializers.py`, `models/utils.py` | v2.30.0 | `@on_create`, `@on_update("status")`, `@on_delete` on ModelSerializer AND Serializer. Field-level triggers, async/sync support, zero extra DB queries for change detection. |
| 23 | ~~Swagger UI branding~~ | `docs.py`, `api.py`, `templates/` | v2.30.0 | `Branding` dataclass with `logo_url`, `primary_color`, `favicon_url`, `custom_css`. Auto-activates `BrandedSwagger` template. |
| 24 | ~~JWT Cookie Auth (BFF)~~ | `auth.py` | v2.30.0 | `AsyncJwtCookie` for HttpOnly cookie JWT auth. `JwtAuthMixin` eliminates duplication. `set_jwt_cookie`/`delete_jwt_cookie` helpers with auto-safe `secure` flag. |
| 25 | ~~Per-operation response schemas~~ | `views/api.py` | v2.31.0 | `schema_create_out`, `schema_update_out`, `schema_delete_out` on `APIViewSet`. Each mutating endpoint can return a distinct schema; `schema_delete_out` switches delete from 204 to 200 with the serialized deleted object. |
| 26 | ~~NinjaAIORouter~~ | `ninja_aio/router.py`, `ninja_aio/api.py` | v2.32.0 | Composable router with `.view()` and `.viewset()` decorators. Attach via `api.add_router()` or `@api.router()`. Enables versioned and domain-separated API layouts. |
| 27 | ~~Field selection~~ | `ninja_aio/views/mixins.py` | v2.33.0 | `FieldSelectionViewSetMixin` — `?fields=id,name,email` on list and retrieve. Reduces payload. Unknown field names ignored; falls back to full response. |
| 28 | ~~`@on` detail action shorthand~~ | `ninja_aio/decorators/actions.py`, `ninja_aio/views/api.py` | v2.33.0 | `@on("publish")` pre-fetches the object, runs `on_before_operation` + `on_before_object_operation`, passes `obj` to the handler — zero boilerplate. |
| 29 | ~~AI Agent Integration (MCP)~~ | `ninja_aio/mcp/`, `ninja_aio/apps.py`, `ninja_aio/management/` | v2.34.0 | Exposes registered `APIViewSet`s (CRUD, bulk, `@action`/`@on`) and `APIView`s as MCP tools for any MCP client. `NinjaAIOMCPServer`/`run_mcp_server`, `python manage.py mcp_server`. |
| 30 | ~~Performance: dropped select_related/prefetch_related~~ | `models/utils.py` | v2.34.2 | `queryset_request` hook no longer discards read/detail-scoped query optimizations; fixed N+1 on list/retrieve with relations. |
| 31 | ~~Performance: duplicate FK resolution in bulk ops~~ | `models/utils.py` | v2.34.2 | Request-scoped `fk_cache` dedupes repeated FK lookups across a `bulk_create_s`/`bulk_update_s` batch. |
| 32 | ~~Performance: duplicate fetch on delete~~ | `views/api.py`, `models/utils.py` | v2.34.2 | `delete_s(instance=...)` skips the redundant re-fetch when `schema_delete_out` is set. |
| 33 | ~~Nested writes~~ | `models/serializers.py`, `models/utils.py` | v2.35.0 | `CreateSerializer.nested` creates owned reverse-FK children atomically, including grandchildren, validation, hooks, and per-parent rollback in bulk calls. Create-only. |
| 34 | ~~Auto admin inlines~~ | `admin.py` | v2.35.0 | Reverse FK/O2O inlines with explicit `fk_name`, editable child fields, standard M2M widgets, and deferred relation discovery during app startup. |
| 35 | ~~Configurable error schema~~ | `views/api.py`, `views/mixins.py`, `helpers/api.py` | v2.36.0 | `API.error_schema` (default `GenericMessageSchema`) replaces the hardcoded schema in every generated CRUD/M2M endpoint's error responses — override once on a shared base class to document a project's own error contract. |
| 36 | ~~M2M serializer queryset scope~~ | `helpers/api.py` | v3.0.1 | Add/remove validation and related lists honor the configured serializer's request scope in both execution modes. |
| 37 | ~~Async transaction ownership~~ | `decorators/views.py`, `models/utils.py` | v3.0.1 | Reserve the database worker through writes and hooks, preserving independent rollback, nested savepoints and cancellation. |
| 38 | ~~Custom PATCH supplied fields~~ | `models/serializers.py` | v3.0.1 | Preserve supplied-field information when revalidating custom update schemas, leaving omitted defaults unchanged. |

---

## High Priority

| # | Task | File(s) | Description |
|---|------|---------|-------------|
| 24 | Multi-tenancy mixin | `views/mixins.py` | `TenantViewSetMixin` — auto tenant filtering on all queries from header or JWT claim. |
| 25 | Aggregation endpoints | `views/mixins.py` | `AggregationViewSetMixin` — COUNT, SUM, AVG, MIN, MAX on list views for dashboards. |
| 28 | File upload mixin | `views/mixins.py` | `FileUploadViewSetMixin` — `POST /{pk}/upload` with `multipart/form-data`, configurable storage (local, S3). |
| 30 | Admin actions from ViewSet | `admin.py` | `@action` endpoints become available as Django Admin actions. `@action("publish")` → admin "Publish selected" action. |
| 31 | ETag / Conditional requests | `views/api.py` | HTTP caching with `ETag`, `If-None-Match`, `If-Modified-Since` on retrieve/list. |
| 32 | Deadlock retry in `aatomic` | `decorators/views.py` | Configurable exponential backoff with deadlock detection. |
| 36 | Redeploy 1.x/2.x docs with the v3 theme | `docs-legacy/` | At the v3 release: preview with `python docs-legacy/migrate.py build --out /tmp/legacy-site`, then `python docs-legacy/migrate.py deploy` (with `GITHUB_TOKEN` set) and push `gh-pages`. |

---

## Medium Priority

| # | Task | File(s) | Description |
|---|------|---------|-------------|
| 33 | Idempotency keys | `decorators/`, `views/api.py` | `Idempotency-Key` header on POST — cache response, return cached on retry. Prevents double-creation for payments/orders. |
| 34 | API Explorer in Django Admin | `admin.py`, `templates/` | Embedded API tester in admin panel — browse endpoints, send requests, see responses. Swagger-like but inside admin. |
| 35 | Admin validator sync | `admin.py`, `forms.py` | Admin forms auto-use `CreateSerializer`/`UpdateSerializer` Pydantic validators. Single source of truth for validation. |
| 36 | Admin audit log | `admin.py`, `models/` | Unified audit log for API + admin actions. Same table, same format — who changed what, from where. |
| 37 | Admin dashboard widget | `admin.py`, `templates/` | Home widget showing model counts, recent changes, API stats. Zero config. |
| 38 | Field-level read permissions | `models/serializers.py` | Show/hide fields in ReadSerializer based on user role. |
| 39 | Optimistic locking | `models/utils.py` | Version field for concurrency control on updates. |
| 40 | Bulk M2M set replacement | `helpers/api.py` | "Replace entire set" operation alongside add/remove on M2M endpoints. |
| 41 | Nested resource routing | `views/api.py`, `helpers/` | `/authors/{id}/books/` with full CRUD on sub-resources. |
| 42 | Export mixin | `views/mixins.py` | `ExportViewSetMixin` — CSV/JSON export of filtered querysets. |
| 43 | Audit trail mixin | `views/mixins.py` | Auto-log create/update/delete to audit table with `created_by`, `changed_fields`, `timestamp`. |
| 44 | Draft/Publish pattern | `views/mixins.py` | `DraftPublishViewSetMixin` — draft/published state management. |
| 45 | Webhook mixin | `views/mixins.py` | Async HTTP POST to configured URLs on CRUD events with retry. |
| 46 | Nested validation error paths | `exceptions.py` | Full field paths for nested object validation failures. |
| 47 | Auto-form generation | `forms.py` (new) | Generate Django Forms from `schema_in` — server-side rendering with HTMX/Alpine.js. Template tag `{% ninja_form "articles" "create" %}`. |
| 48 | Response compression | `api.py`, `middleware/` | Auto GZip/Brotli for large responses. Configurable threshold. |

---

## Low Priority

| # | Task | Description |
|---|------|-------------|
| 50 | Metrics / instrumentation hooks | Optional hook points for Prometheus, StatsD — operation counts, latencies. |
| 51 | Read operation caching | `@cache_query` decorator with configurable TTL and invalidation. |
| 52 | Batch transaction endpoint | `POST /batch` executing multiple CRUD operations in a single atomic transaction. |
| 53 | Rate limiting per-viewset | Granular throttling per endpoint beyond global NinjaAIO throttling. |
| 54 | Health check endpoint | Auto-generated `/health` with DB connectivity check. |
| 55 | Async savepoint management | Expose savepoints in `AsyncAtomicContextManager`. |
