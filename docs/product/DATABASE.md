# DATABASE — Thiết kế PostgreSQL

> PostgreSQL 16 + Prisma. Quy ước: bảng `snake_case` số nhiều, cột `snake_case` (Prisma map bằng `@map`). Khóa chính `uuid` (v7 sinh ở ứng dụng, để sắp xếp theo thời gian). Thời gian `timestamptz` (UTC). Nhãn: **[MVP]**, **[MVP-Full]** (thuộc MVP, làm sau MVP-Lite) hoặc **[P2]**.
> Nguyên tắc: **schema MVP gọn** — 18 bảng domain (kể cả bảng nối và `approved_emails`) + 3 bảng hạ tầng nhỏ (`sessions`, `webhook_deliveries`, `outbox_events`). MVP-Full thêm bảng `push_subscriptions` và cột `users.leaderboard_opt_in` (quyết định 16/11/2026, DECISIONS ADR-08); bảng xếp hạng tính bằng một truy vấn lúc đọc, không lưu điểm; learning-hub#76 thêm `users.discord_user_id`, `users.discord_username` và `outbox_events.idempotency_key`. Các bảng P2 chỉ mô tả ngắn, chưa tạo migration, trừ `user_badges` (§3.16d), `certificates` (§3.16e), `notifications`, `notification_preferences` (§3.16f) và `peer_reviews` (§3.16k), đã làm.

## 1. Phân loại dữ liệu

| Loại | Bảng | Nguồn sự thật |
| --- | --- | --- |
| Nội dung (đọc là chính) | `tracks`, `modules`, `lessons`, `exercises`, `exercise_prerequisites`, `content_versions` | **Git** (DB là bản sao có chỉ mục; catalog chỉ được ghi khi **publish** một content version, sync chỉ ghi `content_versions`) |
| Người dùng & quyền | `users`, `roles`, `user_roles`, `approved_emails` | DB |
| Học tập | `enrollments`, `lesson_progress`, `submissions`, `test_runs`, `review_cards`, `review_settings` | DB |
| Mentoring | `mentor_assignments`, `track_mentors`, `reviews`, `review_comments`, `review_thanks`, `content_reports`, `questions`, `answers`, `qa_reports`, `peer_reviews` | DB |
| Vận hành | `audit_logs` | DB |
| Thông báo (MVP-Full) | `push_subscriptions` | DB |
| Thông báo trong app (P2, F13) | `notifications`, `notification_preferences` | DB |
| Phase 2 | `certificates`, `achievements`, `user_achievements` | DB |

## 2. ERD

```mermaid
erDiagram
  users ||--o{ user_roles : has
  users |o--o{ approved_emails : "added by"
  roles ||--o{ user_roles : grants
  content_versions ||--o{ tracks : "introduced in"
  tracks ||--o{ modules : contains
  tracks ||--o{ track_download_blobs : "offers files (#170)"
  modules ||--o{ lessons : contains
  modules ||--o{ exercises : contains
  lessons |o--o{ exercises : "related to"
  exercises ||--o{ exercise_prerequisites : "requires"
  users ||--o{ hint_unlocks : opens
  exercises ||--o{ hint_unlocks : "hint opened"
  users ||--o{ enrollments : enrolls
  tracks ||--o{ enrollments : "enrolled by"
  users ||--o{ lesson_progress : tracks
  lessons ||--o{ lesson_progress : "tracked in"
  users ||--o{ submissions : submits
  exercises ||--o{ submissions : "answered by"
  content_versions ||--o{ submissions : "against"
  submissions ||--o{ test_runs : "tested by"
  submissions ||--o{ reviews : "reviewed in"
  users ||--o{ reviews : writes
  reviews ||--o{ review_comments : has
  reviews ||--o| review_thanks : "thanked in"
  users ||--o{ mentor_assignments : "mentee"
  users ||--o{ mentor_assignments : "mentor"
  tracks |o--o{ mentor_assignments : "scoped to"
  users ||--o{ track_mentors : "looks after"
  tracks ||--o{ track_mentors : "looked after by"
  tracks ||--o{ cohorts : "run as"
  cohorts ||--o{ cohort_milestones : "has"
  modules ||--o{ cohort_milestones : "due in"
  users ||--o{ audit_logs : acts
  users ||--o{ certificates : "earns (P2)"
  tracks ||--o{ certificates : "certified in (P2)"
  users ||--o{ push_subscriptions : "subscribes (MVP-Full)"
  users ||--o{ notifications : "receives (P2)"
  users ||--o| notification_preferences : "chooses (P2)"
  users ||--o{ user_badges : "earns (P2)"
  users ||--o{ content_reports : "reports / handles"
  tracks ||--o{ content_reports : "reported in"
  users ||--o{ review_cards : "reviews (P2)"
  users ||--o| review_settings : "chooses (P2)"
```

Ghi chú: `exercise_prerequisites` là quan hệ tự tham chiếu `exercises`↔`exercises`. Mentor/mentee đều là `users` (hai FK trong `mentor_assignments`).

## 3. Chi tiết bảng

Ký hiệu: PK, FK, UQ (unique), IX (index). Mọi bảng có `created_at timestamptz not null default now()`; bảng có `updated_at` ghi rõ.

### 3.1 `users` [MVP]
**Mục đích:** tài khoản thành viên, định danh qua GitHub.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| github_id | bigint | not null, UQ — định danh ổn định (login có thể đổi) |
| github_login | text | not null, IX |
| display_name | text | not null |
| email | citext | null, UQ (partial: `where email is not null`) |
| avatar_url | text | null |
| status | text | `pending` (chờ duyệt) \| `active` \| `suspended`; default `pending`, tự thành `active` nếu có email đã xác minh trên GitHub khớp `approved_emails` (hoặc là admin bootstrap) |
| last_login_at | timestamptz | null |
| leaderboard_opt_in | boolean | not null default false — [MVP-Full] chỉ người tự bật mới xuất hiện trên bảng xếp hạng (ADR-08); đã làm ([learning-hub#5](https://github.com/hcmute-dsc/learning-hub/issues/5)) |
| discord_user_id | text | null, UQ, CHECK chỉ chữ số (snowflake) — [MVP-Full] tài khoản Discord thành viên tự kết nối trong `/settings` (OAuth2 scope `identify`), chỉ để tag trong bài đăng bảng xếp hạng tuần; **không** phải đồng ý lên bảng ([learning-hub#76](https://github.com/hcmute-dsc/learning-hub/issues/76)) |
| discord_username | text | null — tên Discord lúc kết nối, hiện trong `/settings` |
| show_achievements | boolean | not null default true — [P2] `false` ẩn huy hiệu và streak trên dashboard và hồ sơ (PRD §6.1, F12) |
| study_reminders | boolean | not null default true — [MVP-Full] `false` tắt nhắc học lại trong `/settings` (§3.16i, [learning-hub#136](https://github.com/hcmute-dsc/learning-hub/issues/136)) |
| updated_at, deleted_at | timestamptz | `deleted_at` = xóa mềm |

Quan hệ: 1–N `user_roles`, `enrollments`, `submissions`, …

### 3.1b `approved_emails` [MVP]
**Mục đích:** danh sách email thành viên do CLB duy trì để tự duyệt tài khoản (quyết định 16/11/2026). Khi đăng nhập, mọi email **đã xác minh** trên GitHub của người dùng được so với bảng này; khớp → `users.status = 'active'`.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| email | citext | PK — lưu đã `trim` + chữ thường |
| note | text | null — vd "Gen 7", "form 2026-11" |
| added_by | uuid | FK → users, null (import bởi hệ thống/seed) |
| created_at | timestamptz | |

Không có FK tới `users` theo email (chỉ dùng lúc khớp). Admin nhập thêm hoặc **thay toàn bộ** danh sách trong một giao dịch. Dữ liệu cá nhân: chỉ admin đọc/ghi; mọi thay đổi ghi `audit_logs` (`approved_emails.import`/`approved_emails.replace`, metadata chỉ số lượng thêm/bớt); không xuất cho member/mentor.

### 3.2 `roles` [MVP]
Danh mục vai trò (seed cố định): `member`, `mentor`, `content_maintainer`, `admin`.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | smallint | PK |
| code | text | not null, UQ |
| description | text | |

*Permission:* MVP **không** có bảng `permissions` riêng; ma trận quyền nằm trong code (`policies`) và tài liệu SECURITY. Lý do: 4 vai trò cố định, bảng permission tăng độ phức tạp mà chưa có lợi. Thêm khi có yêu cầu quyền động (P2).

### 3.3 `user_roles` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| user_id | uuid | FK → users, on delete cascade |
| role_id | smallint | FK → roles |
| granted_by | uuid | FK → users, null (system) |
| PK | (user_id, role_id) | |

### 3.4 `content_versions` [MVP]
**Mục đích:** mỗi lần sync nội dung từ Git tạo một version, truy vết tới commit; publish version đó mới ghi catalog.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| source_repo | text | not null, vd `hcmute-dsc/learning-hub-content` (với registry: repo registry, commit là commit của registry) |
| commit_sha | char(40) | not null, check `~ '^[0-9a-f]{40}$'` |
| status | text | `draft` (sync hợp lệ, chưa publish) \| `published` \| `superseded` (bị version publish sau thay) \| `rejected` (sync không qua validate) |
| summary | jsonb | `draft`: diff theo loại (track/module/lesson/exercise: added/changed/removed/unchanged); `rejected`: danh sách lỗi `{path, message}` |
| summary.solutionsFrom | (trong `summary`) | `{repo, commitSha}` của repo checker riêng tư mà lời giải tham khảo được đọc lúc sync/publish, `null` khi tắt (`SOLUTIONS_SOURCE=none`) — learning-hub#46 |
| track_sources | jsonb | null; chỉ khi đọc qua registry (ADR-10): `{"<slug track>": {"repo": "owner/learning-hub-track-<slug>", "commitSha": "…"}}`, để footer, ảnh và link sửa bài trỏ tới repo của track (migration `20261118000100_track_sources`) |
| roadmap | jsonb | null; bản đồ học đã resolve từ `roadmap.yaml` và các track ở commit đó (CONTENT-SPECIFICATION §3.11): `{ lanes: [{id, title, summary}], nodes: [{id, lane, title, summary, track, module, planned, row}], edges: [{from, to, kind}] }`. Ghi khi sync và khi publish; `GET /roadmap` đọc bản của version `published`. `null` với version sync trước learning-hub#187: publish lại bản đang live sẽ điền (migration `20261202100000_content_version_roadmap`) |
| summary.roadmapChanged | (trong `summary`) | bản đồ khác bản đang live (lúc sync) hoặc bản bị thay (lúc publish); so sánh không phụ thuộc thứ tự key của JSONB; `null` khi nội dung không hợp lệ — learning-hub#187 |
| synced_by, published_by | uuid | FK → users, null |
| published_at | timestamptz | null |
| UQ | (source_repo, commit_sha) | một commit = một version |
| partial UQ | `status = 'published'` | **chỉ 1 version published tại một thời điểm** (`create unique index … on content_versions ((true)) where status='published'`) |

Sync idempotent nhờ UQ `(source_repo, commit_sha)`. Publish (1 giao dịch): version published trước → `superseded`; upsert item mới/đổi (theo `id = uid`, so `content_hash`) với `content_version_id` = version này; item biến mất → `status = archived`; thay `exercise_prerequisites`; version → `published`.

### 3.5 `tracks` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK = `uid` trong track.yaml (UUID, khuyến nghị v7), ổn định giữa các lần sync — xem CONTENT-SPECIFICATION §2. Module/lesson/exercise cũng vậy |
| slug | text | not null, UQ |
| title | text | not null |
| summary | text | |
| level | text | `beginner` \| `intermediate` \| `advanced` |
| language | text | default `vi` |
| est_hours | smallint | |
| position | int | thứ tự hiển thị |
| tags | text[] | GIN index |
| outcomes | text[] | default `{}` — `outcomes:` của `track.yaml` (bắt buộc, CONTENT-SPECIFICATION §3.1) theo thứ tự trong file, hiện ở mục "Bạn sẽ học được gì" của trang track và JSON-LD `teaches`. Hàng ghi trước migration còn rỗng: `CatalogWriter.snapshot` coi track rỗng outcomes là đã đổi, nên lần sync + publish sau sẽ điền. Migration `20261201170000_track_outcomes` (learning-hub#167) |
| maintainers | text[] | default `{}` — `maintainers:` của `track.yaml` (bắt buộc, ít nhất một) theo thứ tự trong file, hiện ở mục "Người đóng góp" trên trang track cho khách (learning-hub#337). Tên và avatar lấy từ `users` theo login (không phân biệt hoa thường); login chưa đăng nhập lần nào chỉ hiện login. Hàng ghi trước migration còn rỗng: `trackSnapshotHash` coi là đã đổi, nên lần sync + publish sau sẽ điền. Migration `20261205100000_track_maintainers` |
| starter_repo | text | null — `owner/repo` của repo mẫu của track (một repo cho cả track, mỗi bài `code` một thư mục) |
| setup_md | text | null — `docs/setup.md` của track, trang "Cài đặt" (CONTENT-SPECIFICATION §3.1b). Migration `20261119190000_track_docs` |
| resources_md | text | null — `docs/resources.md` của track, trang "Tài liệu thêm" (§3.1b) |
| glossary | jsonb | null — `glossary.yaml` của track, trang "Từ vựng" (CONTENT-SPECIFICATION §3.1c): mảng `{term, anchor, expansion, literal, meaning, example, see}` theo thứ tự trong file; null khi track không có. Migration `20261123120000_track_glossary` |
| downloads | jsonb | null — `downloads:` của `track.yaml`, file tải ở tab "Chuẩn bị máy" (CONTENT-SPECIFICATION §3.1d): mảng `{slug, title, files: [{path, size, sha256, text}]}` theo thứ tự trong file, **không** có bytes (bytes ở `track_download_blobs`, §3.5b); null khi track không có. Migration `20261201180000_track_downloads` (learning-hub#170) |
| status | text | `active` \| `archived` (bị gỡ khỏi Git khi publish, hoặc `status: archived` trong track.yaml) |
| content_version_id | uuid | FK → content_versions (version **published** gần nhất thêm/sửa bản ghi; sync không đổi cột này) |
| source_path | text | đường dẫn trong repo |
| content_hash | text | sha256 nội dung đã chuẩn hóa, để diff khi sync và để publish bỏ qua thứ không đổi |
| updated_at | timestamptz | |

IX: `(status, position)`, GIN `(tags)`.

### 3.5b `track_download_blobs` [MVP-Full]

**Mục đích:** bytes của các file mà track cho tải ở tab "Chuẩn bị máy" (CONTENT-SPECIFICATION §3.1d, learning-hub#170), để người học lấy `docker-compose.yml`, `setup/`… mà không cần clone repo (repo track có thể private). `tracks.downloads` liệt kê gói và file; mỗi file trỏ tới đây bằng `sha256`, nên một file có trong hai gói chỉ lưu một lần. `CatalogWriter` xoá rồi ghi lại các dòng của track mỗi khi publish ghi dòng track (cùng transaction), nên bytes luôn theo phiên bản nội dung đã publish. Giới hạn kích thước (1 MB/file, 10 MB và 200 file/gói) do validator kiểm tra trước khi publish. Migration `20261201180000_track_downloads`.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| track_id | uuid | PK (cùng `sha256`), FK → tracks, on delete cascade |
| sha256 | text | PK (cùng `track_id`), sha256 hex của nội dung |
| size_bytes | int | số byte |
| content | bytea | nội dung **đúng từng byte** như trong repo (CSV UTF-16 vẫn là UTF-16) |

### 3.6 `modules` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| track_id | uuid | FK → tracks, on delete restrict |
| slug | text | UQ `(track_id, slug)` |
| title, summary | text | |
| position | int | UQ `(track_id, position)` deferrable |
| status, content_version_id, source_path, content_hash, updated_at | | như `tracks` |

### 3.7 `lessons` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| module_id | uuid | FK → modules |
| slug | text | UQ `(module_id, slug)` |
| title | text | |
| summary | text | null — `summary` trong front matter (CONTENT-SPECIFICATION §3.3): một đoạn ≤ 400 ký tự, có link/`code` inline; hiện dưới tên bài trong mục lục track, đầu trang bài và meta description. Null khi bài không có. Bài không có `summary` giữ hash cũ nên không cần điền lại. Migration `20261201190000_lesson_summary` (learning-hub#171) |
| body_md | text | Markdown đã đọc từ Git (nội dung lớn, nhưng < ~200 KB) |
| est_minutes | smallint | |
| terms | text[] | default `{}` — `terms:` trong front matter: từ bài này giới thiệu, viết như trong file (§3.1c). Migration `20261123120000_track_glossary` |
| position | int | UQ `(module_id, position)` deferrable |
| status, content_version_id, source_path, content_hash, updated_at | | |

### 3.8 `exercises` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| module_id | uuid | FK → modules |
| lesson_id | uuid | FK → lessons, null (bài gắn với lesson nào) |
| slug | text | UQ `(module_id, slug)` |
| title | text | |
| type | text | `code` (CI chấm) \| `quiz` (chấm trong app) \| `project` (mentor review) \| `self_check` (tự đối chiếu, không chấm) |
| difficulty | text | `easy` \| `medium` \| `hard` |
| statement_md | text | đề bài |
| spec | jsonb | cấu hình theo type: quiz (câu hỏi/đáp án), code (`starterPath` trong repo mẫu của track, workflow, ngôn ngữ) |
| hints | jsonb | [P2] not null default `'[]'`; `[{position, cost, bodyMd}]` từ `hints/NN.md` (CONTENT-SPECIFICATION §3.7). API chỉ trả `bodyMd` của hint member đã mở (SECURITY §2) |
| solution_md | text | [P2] null; lời giải tham khảo đọc từ repo checker **riêng tư** lúc publish (§3.8). API chỉ trả khi member đã hoàn thành bài (SECURITY §2) |
| approaches | jsonb | [learning-hub#324] not null default `'[]'`; `[{position, slug, title, bodyMd}]` từ `approaches/<slug>.md` (CONTENT-SPECIFICATION §3.12). API chỉ trả tiêu đề và nội dung sau lần nộp đầu tiên của member (`canSeeApproaches`); trước đó chỉ trả số lượng. Migration `20261203100000_exercise_approaches` |
| mentor_notes_md | text | null; từ `mentor-notes.md` của bài (CONTENT-SPECIFICATION §3.10, learning-hub#43). Chỉ trang review của mentor/admin trả về; nội dung vẫn công khai trong repo track (migration `20261119140000_exercise_mentor_notes`) |
| requires_review | boolean | not null default false (project mặc định true) |
| capstone | boolean | not null default false; `capstone: true` trong `exercise.yaml` (CONTENT-SPECIFICATION §3.6): dự án cuối khóa của track, chỉ trên bài `project`, tối đa một bài mỗi track (validator kiểm). Migration `20261201090000_showcase` (learning-hub#140) |
| position | int | |
| status, content_version_id, source_path, content_hash, updated_at | | |

Check: `type in (...)`; `spec` được validate bằng Zod (`@hub/content`) khi sync và publish. `hints` và `solution_md` không bao giờ được trả nguyên cho member: `exercise-view.ts` chỉ chọn phần member được xem (migration `20261119000100_exercise_hints`).

### 3.9 `exercise_prerequisites` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| exercise_id | uuid | FK → exercises, cascade |
| required_exercise_id | uuid | FK → exercises |
| PK | (exercise_id, required_exercise_id) | |
| check | `exercise_id <> required_exercise_id` | |

Chống vòng: kiểm tra DAG trong bước validate content (không dùng trigger).

### 3.9b `hint_unlocks` [P2]
**Mục đích:** ghi ai mở hint nào của bài nào (PRD F11), để tính số liệu. Mở hint **không** trừ điểm.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| user_id | uuid | FK → users |
| exercise_id | uuid | FK → exercises (restrict) |
| position | int | thứ tự hint, như `NN` của `hints/NN.md`; check `position >= 1` |
| opened_at | timestamptz | default now() |
| PK | (user_id, exercise_id, position) | mở lại cùng hint không thêm dòng |

IX: `(exercise_id)` (thống kê theo bài). Hint mở **theo thứ tự**, và chỉ khi số lần nộp ≥ `cost` của hint (quy tắc ở `submissions/hints.ts`). Nếu nội dung đổi số hint, dòng có `position` lớn hơn số hint hiện có bị bỏ qua khi hiển thị. Migration `20261119000100_exercise_hints`.

### 3.10 `enrollments` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| user_id | uuid | FK → users |
| track_id | uuid | FK → tracks |
| status | text | `active` \| `completed` \| `dropped` |
| cohort | text | null = tự học; nếu có là `cohorts.code` của một đợt thuộc track này ([learning-hub#134](https://github.com/hcmute-dsc/learning-hub/issues/134)): API chỉ nhận mã của đợt có thật, chưa kết thúc. Báo cáo `/admin/reports` vẫn lọc theo cột này |
| enrolled_at, completed_at | timestamptz | |
| UQ | (user_id, track_id) | enroll idempotent |
| IX | (track_id, status) | thống kê |

### 3.10b `cohorts` và `cohort_milestones` [MVP-Full]

Đợt học ([learning-hub#134](https://github.com/hcmute-dsc/learning-hub/issues/134)): admin tạo ở `/admin/cohorts` một đợt của một track, có ngày bắt đầu, ngày kết thúc và các mốc theo tuần (xong một chương trước một ngày). Thành viên vào đợt khi ghi danh kèm mã đợt hoặc qua link mời `/tracks/<slug>?cohort=<code>`; `enrollments.cohort` lưu `code`. Không đổi được mã và track sau khi tạo; chỉ xoá được đợt chưa ai tham gia. Migration `20261201010000_cohorts`.

`cohorts`:

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| track_id | uuid | FK → tracks (restrict) |
| code | text | UQ; dạng slug chữ thường, tối đa 40 ký tự (CHECK); nằm trong link mời |
| title | text | tên đợt, vd "Git & GitHub Study Jam 2026" |
| starts_on, ends_on | date | ngày theo giờ VN; CHECK `ends_on >= starts_on` |
| created_by | uuid | FK → users (admin tạo), set null |
| created_at, updated_at | timestamptz | |
| IX | (track_id) | |

`cohort_milestones` (sửa đợt thì thay cả danh sách mốc):

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| cohort_id | uuid | FK → cohorts (cascade) |
| position | int | thứ tự mốc, từ 1; UQ (cohort_id, position) |
| title | text | vd "Tuần 2: xong chương 3" |
| module_id | uuid | FK → modules (restrict); chương của track, mỗi chương một mốc |
| due_on | date | hạn, nằm trong thời gian của đợt |

Một người **đạt mốc** khi xong mọi bài tập còn hoạt động của chương (chương không có bài tập thì xét bài học). Trang đợt chỉ hiện tỉ lệ người học đạt từng mốc (không tính admin/mentor) và tiến độ của chính người xem, không hiện tên ai.

### 3.11 `lesson_progress` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| user_id | uuid | FK → users |
| lesson_id | uuid | FK → lessons |
| status | text | `in_progress` \| `completed` |
| completed_at | timestamptz | |
| PK | (user_id, lesson_id) | |

Tiến độ **exercise** không có bảng riêng: suy ra từ `submissions` (có submission `passed`/`approved`). Giảm trùng dữ liệu; tạo view `v_exercise_progress` (xem §6).

### 3.12 `submissions` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| user_id | uuid | FK → users |
| exercise_id | uuid | FK → exercises |
| content_version_id | uuid | FK → content_versions — đề tại thời điểm nộp |
| attempt | int | not null; UQ `(user_id, exercise_id, attempt)` |
| source_type | text | `github_pr` \| `github_commit` \| `quiz_answers` \| `self_check` \| `link` (bài `project` chỉ nộp URL, review thủ công) \| `sql_query` ([MVP-Full] câu truy vấn chấm bằng `sql-checker`, lưu ở `answers.sql`) |
| repo_full_name | text | vd `linh/dsc-git-ex1` |
| pr_number, head_sha | int, char(40) | null theo source_type |
| source_url | text | |
| answers | jsonb | cho quiz |
| note | text | |
| status | text | `submitted`, `testing`, `passed`, `failed`, `awaiting_review`, `approved`, `changes_requested`, `errored` |
| idempotency_key | text | UQ `(user_id, idempotency_key)` where not null |
| shared_at | timestamptz | null = không chia sẻ (mặc định). Thời điểm thành viên bật "Chia sẻ lời giải" (§3.16m, learning-hub#40); CHECK chỉ khi `source_type` là `github_pr`, `github_commit`, `link` |
| submitted_at, updated_at | timestamptz | |

IX: `(user_id, exercise_id, attempt desc)`, `(status, submitted_at)` (hàng đợi), `(repo_full_name, head_sha)` (map webhook), `(exercise_id, submitted_at desc) where shared_at is not null` (lời giải cộng đồng, §3.16m).
Quy tắc: submission **bất biến** về nội dung bài nộp; chỉ `status`/`updated_at` đổi, và `shared_at` do chính thành viên bật/tắt (không đổi `updated_at`). Không xóa cứng (xem retention).

### 3.12b `test_runs` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| submission_id | uuid | FK → submissions, cascade |
| provider | text | `github_checker` (repo `learning-hub-checker`) \| `internal_quiz` \| `sql_checker` ([MVP-Full], ADR-07) (tương lai: `runner`) |
| external_run_id | bigint | null; UQ `(provider, external_run_id)` — chống webhook trùng |
| status | text | `queued`, `running`, `passed`, `failed`, `errored` |
| summary | jsonb | số test pass/fail, thời lượng, thông báo ngắn (≤ 8 KB, đã lọc) |
| run_url | text | link log trên GitHub |
| started_at, finished_at | timestamptz | |

IX: `(submission_id, created_at desc)`.

### 3.13 `reviews` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| submission_id | uuid | FK → submissions |
| reviewer_id | uuid | FK → users (mentor) |
| status | text | `in_progress` \| `approved` \| `changes_requested` |
| summary_md | text | |
| submitted_at | timestamptz | khi kết luận |
| praised_at | timestamptz | null; lúc mentor đã review bài (hoặc admin) bấm "Khen bài này" ([learning-hub#156](https://github.com/hcmute-dsc/learning-hub/issues/156), migration `20261201110000_review_praise`). CHECK `praised_at is null or status = 'approved'`. Bỏ khen thì về null; khen lần hai giữ thời điểm cũ. Bản tin tuần (§3.16b `club_digest_posts`) chọn bài theo cột này |
| partial UQ | `(submission_id) where status='in_progress'` | tối đa 1 review đang mở |
| partial IX | `(praised_at) where praised_at is not null` | bản tin tuần đọc lời khen của một tuần |

### 3.14 `review_comments` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| review_id | uuid | FK → reviews, cascade |
| author_id | uuid | FK → users |
| file_path | text | null (comment chung) |
| line_start, line_end | int | null |
| body_md | text | CHECK 1–2000 ký tự (migration `20261123000000_review_thread`) |
| parent_id | uuid | FK → review_comments, null (trả lời) |
| resolved_at | timestamptz | |

**Trao đổi sau review (learning-hub#41):** sau khi mentor hoàn thành review, thành viên nộp bài, mentor đã review và admin viết tin nhắn trên review đó. Tin nhắn là dòng `review_comments` với `file_path` null; tối đa 100 tin mỗi review. Mentor khác không đọc được. Tin mới báo qua chuông cho phía còn lại, không chép nội dung tin vào thông báo.

### 3.14b `review_thanks` [MVP-Full, learning-hub#41]
Lời cảm ơn của thành viên cho mentor, một lần cho mỗi review đã xong.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| review_id | uuid | FK → reviews, cascade; UQ (một lời cảm ơn mỗi review) |
| mentee_id | uuid | FK → users (người nộp bài) |
| mentor_id | uuid | FK → users (người review) |
| body | text | CHECK 1–280 ký tự, chữ thường (không Markdown) |
| is_public | boolean | default false. Chỉ mentor bật; bật thì hiện trên hồ sơ `/u/[login]` của mentor, kèm tên người gửi |
| created_at | timestamptz | |

IX `(mentor_id, is_public, created_at desc)`.

### 3.15 `mentor_assignments` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| mentee_id | uuid | FK → users |
| mentor_id | uuid | FK → users, **null khi `requested`** |
| track_id | uuid | FK → tracks, null (cả CLB) |
| status | text | `requested` \| `active` \| `declined` \| `ended` |
| request_note | text | |
| decided_by | uuid | FK → users |
| started_at, ended_at | timestamptz | |
| check | `mentor_id is null or mentor_id <> mentee_id` | |
| partial UQ | `(mentee_id, track_id) where status in ('requested','active')` | 1 yêu cầu/assignment mở mỗi track (dùng `coalesce(track_id, '0000…')` cho null) |

Admin gán ở `/admin/mentors?track=` (US-11, [learning-hub#120](https://github.com/hcmute-dsc/learning-hub/issues/120)):
- Chỉ thành viên đã ghi danh track (enrollment không `dropped`) mới được gán mentor. Mentor phải là tài khoản `active` có vai trò `mentor`.
- Gán mới tạo dòng `active` (`decided_by` = admin, `started_at`). Đổi mentor thì dòng cũ thành `ended` (ghi `ended_at`) rồi tạo dòng mới. Bỏ mentor thì dòng thành `ended`. Không xoá dòng nào.
- Thành viên đã tự xin mentor (dòng `requested`, #7): admin gán thì chính dòng đó chuyển sang `active`; admin bỏ thì thành `declined`.
- Một mentor kèm tối đa `MENTOR_MAX_MENTEES` dòng `active` trên mọi track. Số này được đếm rồi ghi dưới advisory lock theo mentor, nên hai admin không cùng lấy được chỗ cuối.
- Audit: `mentor.assign` / `mentor.unassign`, metadata gồm `menteeLogin`, `track`, `mentorLogin`, `previousMentorLogin`.
- Hàng đợi review đọc các dòng `active` để làm bộ lọc "Mentee của tôi" và đếm mentee không hoạt động.

### 3.15b `track_mentors` [MVP-Full]

Mentor phụ trách một track ([learning-hub#120](https://github.com/hcmute-dsc/learning-hub/issues/120)). Admin giao ở `/admin/mentors`; trang track hiện tên mentor phụ trách cho thành viên. Một track có nhiều mentor, một mentor phụ trách nhiều track. Không xoá dòng: bỏ giao thì ghi `ended_at`/`ended_by`, nên lịch sử ai phụ trách track nào vẫn còn. Migration `20261126000000_track_mentors`.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| track_id | uuid | FK → tracks (restrict) |
| mentor_id | uuid | FK → users (restrict); lúc giao phải `active`, chưa xoá, có vai trò `mentor` (admin không tự đủ điều kiện) |
| assigned_by | uuid | FK → users (admin giao), set null |
| started_at | timestamptz | default now() |
| ended_at | timestamptz | null = đang phụ trách |
| ended_by | uuid | FK → users (admin bỏ giao), set null |
| trainee | boolean | default false; `true` = "Mentor tập sự" (§3.16n), từ lúc duyệt đơn tới khi admin kết thúc ở `/admin/mentors` |
| guide_mentor_id | uuid | null; FK → users, set null — mentor hướng dẫn người tập sự, lúc giao phải đang phụ trách cùng track và không phải chính người đó |
| check | `ended_at is null or ended_at >= started_at` | |
| partial UQ | `(track_id, mentor_id) where ended_at is null` | một dòng mở mỗi track/mentor; hai admin bấm cùng lúc → 409 |

IX `(mentor_id)`. Mentor bị thu vai trò `mentor` hoặc bị tạm khóa vẫn giữ dòng mở nhưng không hiện ở `/admin/mentors` và trang track; cấp lại vai trò thì các track hiện lại. Audit: `mentor.track_assign`, `mentor.track_end` (metadata `mentorId`, `mentorLogin`, `track`; khi giao thêm `trainee`, `guideLogin`), `mentor.trainee_end` (admin kết thúc tập sự, learning-hub#143). Hai cột `trainee`, `guide_mentor_id` thêm ở migration `20261201160000_mentor_applications`.

### 3.15c `review_cards`, `review_settings` [P2, learning-hub#141]

**Mục đích:** "Ôn tập 5 phút": thẻ ôn theo khoảng cách cho từng thành viên, lấy từ thuật ngữ (glossary) của bài học đã hoàn thành và câu hỏi của quiz đã hoàn thành. Thẻ được tạo khi thành viên mở `/spaced-review` (widget trên bảng điều khiển chỉ đếm, không ghi). Không tính vào bảng xếp hạng, không tạo submission. Migration `20261201070000_review_cards`.

`review_cards`:

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| user_id | uuid | FK → users (cascade) |
| source_kind | text | check in (`glossary`, `quiz`) |
| source_id | uuid | `glossary`: id track; `quiz`: id exercise. Không FK (trỏ tới hai bảng); nguồn đã mất thì thẻ không hiện |
| source_key | text | `glossary`: anchor thuật ngữ; `quiz`: id câu hỏi; check độ dài 1–200 |
| step | smallint | default 0; check 0–3; chỉ số trong lịch 1, 3, 7, 21 ngày |
| due_on | date | ngày đến hạn theo giờ VN |
| last_result | text | null trước lần trả lời đầu; check in (`correct`, `wrong`) |
| last_reviewed_at | timestamptz | |
| created_at | timestamptz | default now() |
| UQ | `(user_id, source_kind, source_id, source_key)` | một thẻ mỗi nguồn; hai tab tạo cùng lúc thì giữ thẻ có trước |

IX `(user_id, due_on)`. Quy tắc lịch (`modules/spaced-review/schedule.ts`, pure function có unit test): trả lời đúng thì chờ khoảng của bước hiện tại (1, 3, 7, rồi 21 ngày mãi) và lên một bước; sai thì về bước 0, ôn lại ngày mai. Mỗi buổi tối đa 10 thẻ: thẻ đến hạn trước (đến hạn lâu nhất trước), thẻ mới chỉ thêm cho đủ 10, tính cả các thẻ đã trả lời trong ngày (giờ VN), nên mở lại trang trong ngày không tạo thêm thẻ mới; xen kẽ thuật ngữ và câu quiz. Chỉ lưu câu trả lời khi thẻ còn đến hạn, nên hai tab không đẩy một thẻ lên hai bước. Câu quiz được chấm ở server bằng cùng quy tắc với lần làm quiz.

`review_settings`: bật/tắt ôn tập.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| user_id | uuid | PK, FK → users (cascade) |
| enabled | boolean | default true; không có dòng = bật |
| updated_at | timestamptz | |

Tắt thì ẩn widget trên bảng điều khiển; thẻ và lịch được giữ. Đây là lựa chọn cá nhân nên không ghi Nhật ký.

### 3.16 `audit_logs` [MVP]
| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | bigint | PK identity (ghi tuần tự) |
| actor_id | uuid | FK → users, null (system) |
| action | text | vd `content.publish`, `role.grant`, `mentor.assign` |
| entity_type, entity_id | text | |
| metadata | jsonb | không chứa token/secret |
| ip, user_agent | inet, text | tùy chọn |
| created_at | timestamptz | |

IX: `(entity_type, entity_id)`, `(actor_id, created_at desc)`. Append-only (REVOKE UPDATE/DELETE cho role ứng dụng).

### 3.16b Bảng hạ tầng [MVP]
Ba bảng kỹ thuật nhỏ, không thuộc domain học tập (cùng hai bảng ghi bài đăng Discord):

| Bảng | Cột chính | Ràng buộc / index |
| --- | --- | --- |
| `sessions` | `id` (text, token ngẫu nhiên đã băm sha256) PK, `user_id` FK→users cascade, `expires_at`, `last_seen_at`, `user_agent`, `ip` | IX `(user_id)`, IX `(expires_at)` để dọn dẹp |
| `webhook_deliveries` | `delivery_id` (text) PK — `X-GitHub-Delivery`, `event`, `received_at`, `processed_at` null | chống xử lý trùng; dọn sau 30 ngày |
| `outbox_events` | `id` bigint identity PK, `type`, `payload jsonb`, `status` (`pending`\|`sent`\|`failed`), `attempts` int, `next_attempt_at`, `last_error` | IX `(status, next_attempt_at)`; hàng đợi thông báo có retry (§3.16f). `type`: `inbox.review_completed`, `inbox.review_requested`, `inbox.track_published`, `inbox.study_reminder` (learning-hub#136), `email.digest`, `discord.leaderboard_week` (bài đăng bảng xếp hạng tuần, learning-hub#76). `idempotency_key` text null UQ: dòng thứ hai cùng key không được ghi (vd `leaderboard-week:2026-W47`). Các tin Discord khác vẫn gửi thẳng, chưa qua bảng này |
| `leaderboard_week_posts` | `week_id` text PK (CHECK `YYYY-Www`), `discord_message_id` text not null (CHECK snowflake), `posted_at`, `updated_at` | [MVP-Full] một dòng mỗi tuần đã đăng bảng xếp hạng lên Discord: giữ id tin để admin sửa bài ("Cập nhật", learning-hub#83). Tin bị xoá trên Discord thì dòng bị xoá cùng dòng outbox của tuần đó để đăng lại |
| `club_digest_posts` | `week_id` text PK (CHECK `YYYY-Www`), `discord_message_id` text null (CHECK snowflake), `note` text default `''` (CHECK ≤ 500 ký tự), `hidden_user_ids` uuid[] default `{}`, `posted_at`, `sent_at` timestamptz null, `updated_at`; CHECK `discord_message_id` null hoặc `sent_at` có giá trị | [MVP-Full] bản tin tuần của CLB trên Discord ([learning-hub#137](https://github.com/hcmute-dsc/learning-hub/issues/137)), một dòng mỗi tuần admin đã đăng. Dòng được ghi **trước** khi gọi Discord và là khoá chống đăng trùng: `sent_at` null nghĩa là đang đăng (quá 10 phút thì coi như request đã chết, cho đăng lại); Discord lỗi thì xoá dòng. `sent_at` được ghi ngay khi Discord nhận bài ([learning-hub#153](https://github.com/hcmute-dsc/learning-hub/issues/153), migration `20261201100000_club_digest_sent_at`): dòng có `sent_at` không bao giờ bị giải phóng, kể cả khi lưu `discord_message_id` lỗi (khi đó tuần vẫn "đã đăng" nhưng không "Cập nhật" được). Bước giành tuần chạy dưới `pg_advisory_xact_lock(hashtextextended('club-digest:<week>', 0))`. Giữ lời mở đầu và danh sách thành viên admin bỏ ra để "Cập nhật". Không lưu nội dung bản tin: mỗi lần xem hoặc sửa đều tính lại từ dữ liệu học, chỉ nêu tên người bật bảng xếp hạng (ADR-08). Mục "Được mentor khen" lấy review có `reviews.praised_at` trong tuần (§3.13, [learning-hub#156](https://github.com/hcmute-dsc/learning-hub/issues/156)), thay cho ngưỡng 90% điểm rubric trước đây: tính theo lúc khen chứ không theo lúc review, để lời khen bấm muộn vẫn lên một bản tin. Bỏ khen sau khi đăng không sửa bài trên Discord, trừ khi admin bấm "Cập nhật" |

### 3.16c `push_subscriptions` [MVP-Full]
**Mục đích:** subscription Web Push của từng thiết bị/trình duyệt (DECISIONS ADR-08, ARCHITECTURE §10).

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| user_id | uuid | FK → users, on delete cascade; IX |
| endpoint | text | not null, UQ — URL push service (chỉ host trong danh sách cho phép, SECURITY §5) |
| p256dh | text | not null — khóa công khai P-256 của trình duyệt (base64url) |
| auth | text | not null — auth secret của subscription (base64url) |
| user_agent | text | null — hiển thị "thiết bị" trong cài đặt (rút gọn) |
| created_at | timestamptz | |
| last_used_at | timestamptz | null — lần gửi thành công gần nhất |

Quy tắc: đăng ký lại cùng `endpoint` → upsert; push service trả 404/410 → xóa dòng; người dùng tắt trên thiết bị → xóa dòng.

### 3.16d `user_badges` [P2]
**Mục đích:** huy hiệu thành viên đã đạt (PRD §6.1, F12; migration `20261118120000_badges`, learning-hub#48).

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| user_id | uuid | FK → users, on delete cascade |
| badge | text | not null — mã huy hiệu như `first_lesson`; CHECK `^[a-z0-9_]{1,40}$` |
| awarded_at | timestamptz | not null default now() |

PK `(user_id, badge)` → cấp huy hiệu idempotent (`insert … on conflict do nothing`). Danh sách huy hiệu và điều kiện nằm trong code (`packages/shared` `achievements.ts`), không có bảng `achievements`: thêm huy hiệu không cần migration, CHECK chỉ kiểm định dạng mã. Mã không còn trong code thì bị bỏ qua khi đọc. Streak không lưu, tính từ `lesson_progress` và `submissions`.

### 3.16e `certificates` [P2]
**Mục đích:** chứng nhận hoàn thành track có link xác minh công khai (PRD F19, quy tắc PRD §6.2; learning-hub#47, migration `20261119000200_certificates`). Tên, track và commit được **chép vào** lúc cấp, để chứng nhận luôn nói đúng điều đã đúng vào ngày cấp.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK |
| code | text | not null, UQ; CHECK `^[a-z2-7]{24}$` — 120 bit ngẫu nhiên, phần không đoán được của `/certificates/:code` |
| user_id | uuid | FK → users (restrict) |
| track_id | uuid | FK → tracks (restrict) |
| recipient_name | text | not null — `users.display_name` lúc cấp |
| track_slug, track_title | text | not null — lúc cấp |
| content_repo | text | not null — repo của track (registry: repo riêng của track, ADR-10) |
| commit_sha | char(40) | not null; CHECK hex chữ thường — commit nội dung đang publish lúc cấp |
| completed_at | timestamptz | not null — `enrollments.completed_at` |
| issued_at | timestamptz | default now() |
| hidden | boolean | default false — ẩn khỏi hồ sơ; link công khai vẫn mở |
| revoked_at | timestamptz | null |
| revoked_by | uuid | null, FK → users (set null) |
| revoke_reason | text | null; ≤ 280 ký tự; CHECK `(revoked_at is null) = (revoke_reason is null)`; chỉ admin thấy |
| UQ | (user_id, track_id) | cấp một lần; race giữa hai request do khóa này quyết định |
| IX | (issued_at desc) | danh sách admin |

Ghi: chỉ `CertificatesRepository` (module `certificates`) đọc/ghi bảng này. Thu hồi dùng `update … where revoked_at is null` nên hai admin bấm cùng lúc chỉ một người thành công (người kia nhận 409).

### 3.16g `content_reports` [MVP-Full, learning-hub#121]
**Mục đích:** "Báo lỗi nội dung": thành viên báo lỗi trên trang bài học, bài tập, Cài đặt / Tài liệu thêm, Từ vựng; admin và mọi mentor xử lý ở `/admin/content-reports`. Migration `20261125120000_content_reports`.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK (v7) |
| reporter_id | uuid | FK → users (restrict) |
| track_id | uuid | FK → tracks (restrict) |
| target_kind | text | CHECK `lesson` \| `exercise` \| `track_page` \| `glossary` |
| target_ref | text | id bài học/bài tập; `setup` \| `resources` cho trang track; `glossary` |
| target_title | text | not null — tên lúc báo (giữ được khi bài đổi tên hay bị lưu trữ) |
| commit_sha | char(40) | null — commit nội dung người báo đang đọc (repo riêng của track với registry); null với nội dung local |
| category | text | CHECK `typo` \| `wrong_knowledge` \| `broken_code` \| `wrong_answer` \| `broken_media` \| `other` |
| description | text | not null; CHECK 1–2000 ký tự |
| quote | text | null; CHECK 1–500 ký tự — đoạn bị sai, chép từ trang |
| status | text | default `open`; CHECK `open` \| `in_progress` \| `resolved` \| `dismissed` |
| handled_by | uuid | null, FK → users (set null) — người đổi trạng thái gần nhất |
| staff_note | text | null; CHECK 1–2000 ký tự — chỉ admin/mentor thấy |
| github_issue_url | text | null — issue đã tạo trong repo track (mỗi báo cáo một issue) |
| github_issue_requested_at | timestamptz | null — đặt khi bắt đầu tạo issue ("giữ chỗ") để hai lần bấm chỉ tạo một issue; xoá khi GitHub lỗi; giữ chỗ cũ hơn 5 phút được lấy lại |
| created_at, updated_at | timestamptz | |
| closed_at | timestamptz | null; CHECK `(status in ('resolved','dismissed')) = (closed_at is not null)` |
| IX | (track_id, status, created_at desc), (status, created_at desc), (reporter_id, created_at desc), (created_at desc) | danh sách theo track/trạng thái; giới hạn 10 báo cáo/24 giờ/người |

Ghi: chỉ module `content-reports` đọc/ghi bảng này. Trình duyệt chỉ gửi id; track, tên và commit do API tra trong catalog. Đổi trạng thái hay ghi chú dùng `update … where status = <cũ> and updated_at = <bản người sửa đã thấy>` nên hai người sửa cùng lúc thì một người nhận 409 và người báo chỉ nhận một thông báo. Giới hạn 10 báo cáo/24 giờ: đếm và ghi trong một transaction sau `pg_advisory_xact_lock` theo id người báo. Chuyển trạng thái hợp lệ: `open` ⇄ `in_progress`, hai trạng thái này → `resolved`/`dismissed`, đã đóng thì chỉ mở lại về `open`. Audit: `content_report.status` (track, từ → sang), `content_report.issue` (repo, link); không chép nội dung báo cáo.

### 3.16k `peer_reviews` [P2, learning-hub#142]
**Mục đích:** review chéo bài project. Thành viên đã có bài được duyệt (`approved`) của một bài project góp ý cho bài của bạn khác cùng bài đó khi bài ấy còn `awaiting_review`. Chỉ là góp ý: không đổi trạng thái bài nộp, không thay kết luận của mentor. Người nộp bài đánh dấu "Hữu ích" hoặc báo cáo góp ý không phù hợp; mentor và admin ẩn, hiện lại hoặc giữ lại góp ý bị báo cáo. Migration `20261201080000_peer_reviews`, `20261201140000_peer_review_feedback`.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK (v7) |
| submission_id | uuid | FK → submissions, on delete cascade |
| reviewer_id | uuid | FK → users (restrict) — người góp ý |
| notes | jsonb | `[{criterion, note}]`, đúng thứ tự các dòng rubric của bài; `note` có thể rỗng, tối đa 1000 ký tự; CHECK là mảng JSON |
| summary | text | nhận xét chung; CHECK 1–2000 ký tự |
| created_at | timestamptz | |
| helpful_at | timestamptz null | người nộp bài đánh dấu "Hữu ích"; chỉ bỏ được trong ngày đã đánh dấu (giờ VN) |
| reported_at | timestamptz null | người nộp bài báo cáo không phù hợp; mỗi góp ý một lần |
| report_reason | text null | lý do, không bắt buộc; CHECK 1–300 ký tự và chỉ có khi đã báo cáo |
| report_closed_at | timestamptz null | mentor/admin đã ẩn hoặc giữ lại: báo cáo không còn mở; CHECK chỉ có khi đã báo cáo |
| hidden_at | timestamptz null | mentor/admin ẩn: người nộp bài không còn thấy; staff vẫn thấy, nhãn "Đã ẩn" |
| UQ | (submission_id, reviewer_id) | mỗi người góp ý một lần cho một bài nộp; bấm hai lần → 409 |
| IX | (reviewer_id, created_at desc) | giới hạn 5 góp ý/ngày/người (ngày theo giờ Việt Nam) |
| IX một phần | (reported_at) where `reported_at is not null and report_closed_at is null and hidden_at is null` | báo cáo đang mở, cho hàng đợi review (chỉ có trong SQL migration) |

Ghi: chỉ module `peer-reviews` đọc/ghi bảng này. Ẩn danh: người nộp bài thấy "Một bạn cùng học"; mentor và admin thấy tên người góp ý (trừ khi chính họ là người nộp). Chỉ người nộp, mentor và admin đọc được góp ý của một bài; người nộp không nhận góp ý đã ẩn.

- **Hữu ích:** chỉ người nộp bài, một dấu mỗi góp ý. Hồ sơ `/u/<login>` hiện **số** góp ý hữu ích một người đã đưa (`PeerReviewStatsReader.helpfulGiven`, cũng dành cho lộ trình thành viên → mentor learning-hub#143): không nội dung, không link bài, không xếp hạng; bỏ góp ý đã ẩn. Chỉ tính dấu **từ trước 0:00 hôm nay** (giờ VN), và dấu đã tính thì không bỏ được nữa: nếu không, người nộp bài có thể đánh dấu (hoặc bỏ dấu) rồi xem hồ sơ nào tăng/giảm để biết ai góp ý. Vì cùng lý do, không báo cáo được góp ý đang đánh dấu hữu ích và ngược lại.
- **Báo cáo và ẩn:** báo cáo đang mở (`reported_at` có, `report_closed_at` và `hidden_at` chưa có) hiện ở đầu hàng đợi review (`GET /peer-reviews/reports`) và trên trang review của bài đó. Ẩn thì đóng báo cáo đang mở; hiện lại không mở lại báo cáo; "giữ lại" chỉ đóng báo cáo.
- **Hai người bấm cùng lúc:** mọi thay đổi ghi bằng `update … where <các cột như lúc đọc>`; bên thua nhận 409 và không phát event, nên audit không ghi đôi. Số "hữu ích" là `count` trên một cột nên không thể cộng đôi.
- **Audit:** `peer_review.report` (người làm là người nộp bài; có lý do hay không), `peer_review.hide`, `peer_review.unhide`, `peer_review.dismiss` (mentor/admin); metadata chỉ có id bài nộp, người nộp, người góp ý; không chép nội dung góp ý hay lý do. Audit chỉ admin đọc nên ghi id người góp ý không làm lộ ẩn danh.

### 3.16j `questions`, `answers`, `qa_reports` [P2, learning-hub#139]
**Mục đích:** "Hỏi đáp" công khai dưới mỗi bài học và bài tập: thành viên hỏi, trả lời, đánh dấu đã giải quyết và câu trả lời hữu ích; thành viên báo cáo bài không phù hợp; mentor và admin ẩn bài vi phạm. Migration `20261201050000_lesson_questions` (phần 1) và `20261201150000_qa_reports` (phần 2: báo cáo).

`questions`:

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK (v7) |
| author_id | uuid | FK → users (restrict) |
| track_id | uuid | FK → tracks (restrict) — track của bài, chép vào để đếm câu hỏi theo track |
| target_kind | text | CHECK `lesson` \| `exercise` |
| target_id | uuid | id bài học hoặc bài tập (API kiểm bài còn publish) |
| title | text | null; CHECK 1–150 ký tự |
| body | text | Markdown; CHECK 1–4000 ký tự |
| status | text | default `open`; CHECK `open` \| `resolved` \| `hidden` (`hidden` do mentor/admin ẩn; hiện lại thì về `open`) |
| created_at, updated_at | timestamptz | |
| IX | (target_kind, target_id, created_at desc), (track_id, status), (author_id, created_at desc) | danh sách dưới bài; câu hỏi đang mở theo track; giới hạn đăng/24 giờ |

`answers`:

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK (v7) |
| question_id | uuid | FK → questions (cascade) |
| author_id | uuid | FK → users (restrict) |
| body | text | Markdown; CHECK 1–4000 ký tự |
| hidden | boolean | default false — mentor/admin ẩn |
| helpful | boolean | default false — người hỏi hoặc mentor/admin đánh dấu hữu ích |
| created_at, updated_at | timestamptz | |
| IX | (question_id, created_at), (author_id, created_at desc) | |

Ghi: chỉ module `qa` đọc/ghi hai bảng này. **Che đáp án:** dưới bài tập, API không gửi nội dung câu trả lời cho thành viên chưa hoàn thành bài đó, trừ câu trả lời của chính họ và câu trả lời cho câu hỏi họ đặt; mentor và admin luôn thấy. Thành viên không thấy bài đã ẩn; staff thấy, có nhãn "Đã ẩn". Giới hạn 20 bài (câu hỏi + câu trả lời)/24 giờ/người: đếm và ghi trong một transaction sau `pg_advisory_xact_lock` theo id người đăng. Đổi trạng thái câu hỏi dùng `update … where status = <cũ>` nên hai lần bấm cùng lúc chỉ một lần thành công (lần kia 409). Audit: `qa.hide`, `qa.unhide` (loại bài, id, track); không chép nội dung bài.

`qa_reports` (phần 2):

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK (v7) |
| reporter_id | uuid | FK → users (restrict) |
| question_id | uuid | null; FK → questions (cascade) |
| answer_id | uuid | null; FK → answers (cascade). CHECK đúng một trong `question_id`, `answer_id` có giá trị |
| reason | text | null; CHECK 1–300 ký tự — lý do ngắn, không bắt buộc |
| status | text | default `open`; CHECK `open` \| `hidden` (staff ẩn bài) \| `dismissed` (staff giữ bài) |
| resolved_by | uuid | null; FK → users (set null) |
| resolved_at | timestamptz | null; CHECK `status = 'open'` đúng khi `resolved_at` null |
| created_at | timestamptz | |
| UQ | (reporter_id, question_id), (reporter_id, answer_id) | mỗi thành viên báo cáo một bài một lần (NULL không trùng nhau, nên mỗi khóa chỉ áp cho loại bài của nó) |
| IX | (status, created_at), (question_id), (answer_id) | danh sách báo cáo đang mở; đóng báo cáo khi ẩn bài |

Ghi báo cáo: chỉ module `qa`. Không báo cáo bài của mình, bài đã ẩn (404), hay câu trả lời còn bị che vì spoiler (403). Lần thứ hai → unique key → 409, kể cả hai lần bấm cùng lúc. Ẩn bài (`PATCH … {hidden: true}`) đóng mọi báo cáo đang mở của bài thành `hidden`; ẩn câu hỏi đóng cả báo cáo trên các câu trả lời của nó. "Bỏ qua báo cáo" đóng thành `dismissed`. Audit: `qa.report` (loại bài, id báo cáo, câu hỏi, track, có lý do hay không; **không** chép lý do) và `qa.report_resolve` (loại bài, câu hỏi, track, `outcome` `hidden`/`dismissed`, số báo cáo đã đóng).

**Người giúp đỡ** (không thêm cột): số câu trả lời của một người có `helpful = true`, `hidden = false` và câu hỏi chưa ẩn; đếm bằng `QaHelperReader.helpfulAnswers(userId)` (module `qa` export, lộ trình member→mentor learning-hub#143 dùng lại), dùng index `(author_id, created_at desc)`. Hồ sơ `/u/<login>` hiện nhãn khi số này ≥ 1, chỉ hiện con số.

**Câu hỏi chưa có trả lời** (trang `/admin/qa`): `status = 'open'`, không có câu trả lời nào `hidden = false`, track `active`, trong các track mentor đang phụ trách (`track_mentors` mở, §3.15b; admin: mọi track); dùng index `(track_id, status)`. Bài học/bài tập đã gỡ bị bỏ ra.

### 3.16f `notifications`, `notification_preferences` [P2, F13]
**Mục đích:** chuông thông báo trong app và email tóm tắt tuỳ chọn (learning-hub#49). Migration `20261119120000_notifications`.

Luồng: domain event → listener ghi `outbox_events` (chỉ id) → worker trong API (mỗi 15 giây, `FOR UPDATE SKIP LOCKED`) tìm người nhận và ghi `notifications`, hoặc gửi email. Lỗi thử lại với backoff 1, 2, 4… phút, tối đa 8 lần rồi `status = 'failed'` kèm `last_error`.

`notifications` — một dòng cho mỗi người nhận:

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK (v7) |
| user_id | uuid | FK → users, on delete cascade |
| type | text | CHECK `review_completed` \| `review_requested` \| `track_published` \| `review_message` \| `review_thanks` \| `content_report` \| `mentor_assignment` \| `study_reminder` \| `qa_reply` \| `peer_review` \| `mentor_application` (migration nào thêm loại mới cũng ghi lại đủ danh sách này) |
| payload | jsonb | `{title, body, link, extra?}`: chữ dựng sẵn lúc ghi, `link` là đường dẫn trong web; `extra` `{label, link}` là link phụ dưới chữ (vd hồ sơ mentor, learning-hub#136); đọc chuông không cần join |
| source_event_id | bigint | null — dòng `outbox_events` đã sinh ra nó; UQ `(source_event_id, user_id)` nên chạy lại không tạo trùng |
| read_at | timestamptz | null = chưa đọc |
| created_at | timestamptz | |

IX `(user_id, read_at, created_at desc)`. Người nhận: `review_completed` → thành viên nộp bài; `review_requested` → mentor và admin đang active (admin mở được trang review), trừ người nộp; `track_published` → mọi thành viên active, chỉ khi publish có **lộ trình mới** (sửa bài vẫn chỉ báo Discord); `review_message` → thành viên và mentor của review, trừ người viết (admin viết thì cả hai nhận); `review_thanks` → mentor được cảm ơn (learning-hub#41); `content_report` → người gửi báo lỗi nội dung, khi báo cáo chuyển sang `resolved` hoặc `dismissed` (learning-hub#121; không báo khi chính người xử lý là người gửi). `mentor_assignment` → khi admin gán, đổi hoặc bỏ mentor của mentee (learning-hub#131, migration `20261127000000_mentor_assignment_bell`): mentee ("Bạn có mentor ở …", link hồ sơ mentor; bỏ mentor thì "Bạn tạm chưa có mentor ở …"), mentor mới ("Bạn kèm thêm … ở …", link `/review?track=&mentee=`), mentor cũ khi đổi hoặc bỏ; không báo cho chính admin vừa thao tác. `study_reminder` → thành viên ngừng học 5 ngày (§3.16i, learning-hub#136): "Bạn đang ở bài X của <track>, còn N bài là xong chương", link bài tiếp theo; có mentor thì thêm "Mentor <tên> có thể giúp bạn" và `extra` = hồ sơ mentor. `qa_reply` → người hỏi, khi người khác trả lời câu hỏi của họ dưới bài học/bài tập (learning-hub#139, migration `20261201050000_lesson_questions`); chuông không chép nội dung câu trả lời (có thể chứa lời giải), link tới `/<lessons|exercises>/<id>#q-<id câu hỏi>`. `peer_review` → thành viên có bài project vừa nhận góp ý chéo (learning-hub#142, migration `20261201080000_peer_reviews`): "Một bạn cùng học góp ý bài …", link `/exercises/<id>#peer-<submissionId>`; không nêu tên người góp ý, không chép nội dung góp ý. `mentor_application` → người đăng ký làm mentor, khi admin duyệt hoặc từ chối (§3.16n, learning-hub#143): duyệt thì "Bạn đã là mentor của …", link `/review`, tập sự có mentor hướng dẫn thì `extra` = hồ sơ người hướng dẫn; từ chối thì link `/u/<login>#mentor-path`; ghi chú của admin không nằm trong chuông hay email.

`notification_preferences` — lựa chọn email tóm tắt; không có dòng = tắt (mặc định):

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| user_id | uuid | PK, FK → users, on delete cascade |
| email_digest | boolean | default false |
| unsubscribe_token | text | UQ — 32 byte ngẫu nhiên (base64url) trong link huỷ của email |
| last_digest_at | timestamptz | null — lần xếp hàng email gần nhất; đặt = lúc bật để email đầu chỉ có thông báo sau khi bật |
| updated_at | timestamptz | |

IX một phần `(last_digest_at) where email_digest`. Email gửi sau 8:00 giờ VN, mỗi ngày một lần, chỉ khi có thông báo chưa đọc mới; địa chỉ là `users.email` của tài khoản active.

### 3.16l `showcase_entries` [P2, learning-hub#140]
**Mục đích:** trang trưng bày dự án cuối khóa. Khi bài capstone của thành viên được mentor duyệt, thành viên đăng nó lên `/showcase` với mô tả ngắn và link demo (tuỳ chọn), và gỡ xuống bất kỳ lúc nào. Migration `20261201090000_showcase`.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK (v7) |
| user_id | uuid | FK → users (restrict) |
| exercise_id | uuid | FK → exercises (restrict) — bài có `capstone = true` |
| track_id | uuid | FK → tracks (restrict) — chép từ bài, để lọc theo track không cần join |
| title | text | not null; CHECK ≤ 80 ký tự — tên dự án do thành viên đặt (API bắt buộc 1–80). Dòng có trước migration `20261201123000_showcase_title` là `''`, API trả tên bài tập thay vào |
| description | text | not null; CHECK 1–500 ký tự, thành viên tự viết |
| repo_url | text | not null; CHECK `https://…`, tối đa 500 ký tự — chép từ link của bài nộp **đã duyệt** mới nhất; thành viên không tự nhập |
| demo_url | text | null; CHECK `https://…`, tối đa 500 ký tự |
| published_at | timestamptz | default now() |
| updated_at | timestamptz | |
| UQ | (user_id, exercise_id) | mỗi thành viên một dự án mỗi capstone; đăng lại là sửa dòng cũ |
| IX | (track_id, published_at desc), (published_at desc) | danh sách mới nhất, lọc theo track |

Ghi: chỉ module `showcase` đọc/ghi bảng này; nó chỉ đọc `exercises.capstone` và `submissions` đã duyệt. Gỡ dự án là xoá dòng. Thành viên bị khoá hoặc đã xoá không hiện trên trang (dòng vẫn giữ). Link chỉ nhận `https:` (không `javascript:`, `data:`, không `user:pass@`), kiểm cả ở Zod và CHECK. Audit: `showcase.remove` khi admin gỡ dự án của người khác (chủ dự án, track); thành viên tự đăng hay tự gỡ không ghi audit. Lọc theo đợt (`GET /showcase?cohort=`) đọc `enrollments.cohort` của chủ dự án trong `track_id` của dự án; không lưu đợt trong bảng này. Ảnh chụp dự án và bình chọn "dự án được yêu thích" làm ở phần sau của learning-hub#140.

### 3.16m Lời giải cộng đồng: `submissions.shared_at` [P2, learning-hub#40]
**Mục đích:** làm xong bài thì xem được lời giải các bạn khác chọn chia sẻ, giống mục "Community solutions" của Exercism. Không có bảng riêng: một cột `shared_at` trên `submissions` (§3.12). Migration `20261201120000_community_solutions`.

| Phần | Ghi chú |
| --- | --- |
| `shared_at` | timestamptz, null = không chia sẻ (mặc định). Bật thì ghi thời điểm, tắt thì về null: bài nộp rời danh sách ngay |
| CHECK `submissions_shared_source_chk` | `shared_at is null or source_type in ('github_pr', 'github_commit', 'link')`. Quiz sẽ lộ đáp án; self-check không có gì để chia sẻ |
| IX `submissions_shared_idx` | `(exercise_id, submitted_at desc) where shared_at is not null`: danh sách của một bài, mới nhất trước; chỉ dòng đã chia sẻ |

Quy tắc (hàm thuần `apps/api/src/modules/submissions/community-solutions.ts`, có unit test):
- Chỉ chủ bài nộp bật/tắt được (bài của người khác → 404). Chỉ **bật** được cho bài nộp đã hoàn thành bài tập: `approved`, hoặc `passed` khi bài không cần review (cùng định nghĩa `completesExercise` trong `exercise-state.ts`); chưa xong → 409. **Tắt** thì lúc nào cũng được.
- Bật/tắt không đổi `updated_at`: cột này là thời điểm hoàn thành của bài `passed` (bảng xếp hạng, mục tiêu tuần, báo cáo). Câu update so khớp `updated_at`, nên nếu grader vừa đổi bài nộp thì trả 409, không ghi đè.
- Danh sách dưới một bài: **mỗi thành viên một lời giải**, là bài nộp mới nhất đang chia sẻ mà vẫn hoàn thành bài và có link `https://` an toàn. Mới nhất trước, tối đa 50. Thành viên bị khoá hoặc đã xoá không hiện (dòng vẫn giữ).
- Ai xem: xem SECURITY §2. Chỉ trả login GitHub, tên hiển thị, avatar, link, ngày nộp; không bao giờ có email hay ghi chú (`note`) của bài nộp.
- Chỉ bài `code` (gồm bài SQL nộp bằng PR/commit) và `project`. Khi có `source_type = 'sql_query'` (§3.12, MVP-Full) thì cân nhắc thêm vào CHECK để chia sẻ câu SQL.
- Không ghi audit: thành viên đổi dữ liệu của chính mình (như tự gỡ dự án ở §3.16l).

### 3.16h `weekly_goals`, `vacation_weeks` [MVP-Full, learning-hub#135]
**Mục đích:** mục tiêu tuần và tuần nghỉ phép (PRD §6.1; migration `20261201020000_weekly_goals`). Tuần đặt tên bằng ngày thứ Hai (giờ VN), kiểu `date`.

`weekly_goals`: mỗi lần đổi mục tiêu là một dòng của tuần đó; mục tiêu áp dụng từ `week_start` tới dòng kế tiếp, nên đổi không sửa tuần cũ.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| user_id | uuid | FK → users, on delete cascade |
| week_start | date | thứ Hai của tuần đặt mục tiêu; CHECK `isodow = 1` |
| target | int | CHECK 1–20 (như `WEEKLY_GOAL_MIN/MAX` trong `packages/shared`) |
| updated_at | timestamptz | đổi hai lần trong một tuần thì giữ lần sau |

PK `(user_id, week_start)`.

`vacation_weeks`: tuần nghỉ phép thành viên đã xin. Lượt hệ thống tự dùng **không** lưu, tính lại khi đọc.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| user_id | uuid | FK → users, on delete cascade |
| week_start | date | thứ Hai của tuần nghỉ; CHECK `isodow = 1` |
| created_at | timestamptz | |

PK `(user_id, week_start)`; UQ `(user_id, date_trunc('month', week_start))` → một lượt mỗi tháng, hai lần bấm cùng lúc thì một lần bị 409.

### 3.16i `study_reminders` [MVP-Full, learning-hub#136]
**Mục đích:** nhắc học lại thành viên ngừng học. Migration `20261201030000_study_reminders` (cũng thêm `users.study_reminders` và loại chuông `study_reminder`).

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK (v7) |
| user_id | uuid | FK → users, on delete cascade |
| track_id | uuid | FK → tracks (restrict) — track được nhắc |
| day | date | ngày giờ VN của lần chạy; UQ `(user_id, day)` |
| sent_at | timestamptz | default now() |
| IX | (user_id, track_id) | đọc lịch sử nhắc của mỗi track |

Job hằng ngày trong API (`learning/study-reminders/`, khởi động trong `main.ts`, chạy từ 19:00 giờ VN, kiểm tra mỗi 10 phút). Chọn thành viên `active`, `study_reminders = true`, có enrollment `active` ở track `active`, và 5 ngày không học: không hoàn thành bài học, không nộp bài, không đăng ký track mới. Mỗi người tối đa 1 lời nhắc mỗi ngày, về track học gần nhất; mỗi track tối đa 1 lần mỗi 7 ngày; dừng track đó sau 3 lần nhắc liên tiếp mà thành viên chưa học lại. Quy tắc là pure function trong `reminder-rules.ts`. Ghi dòng `(user_id, day)` trước là "giữ chỗ": khởi động lại hay chạy nhiều tiến trình API cũng không nhắc trùng. Sau đó event `learning.study_reminder_due` → outbox `inbox.study_reminder` → chuông (và email tóm tắt nếu đã bật). Chỉ `StudyReminderRepository` ghi bảng này.

### 3.16n `mentor_applications` [P2, learning-hub#143]
**Mục đích:** lộ trình từ thành viên lên mentor. Thành viên đủ điều kiện gợi ý thấy nút "Đăng ký làm mentor" cho một lộ trình đã hoàn thành; admin duyệt hoặc từ chối ở `/admin/mentors`. Duyệt thì cấp vai trò `mentor` (nếu chưa có) và giao track (`track_mentors`, §3.15b), mặc định là "Mentor tập sự" kèm một mentor hướng dẫn. Không xoá dòng: đơn đã xử lý là lịch sử. Migration `20261201160000_mentor_applications` (cũng thêm `track_mentors.trainee`, `track_mentors.guide_mentor_id` và loại chuông `mentor_application`).

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| id | uuid | PK (v7) |
| user_id | uuid | FK → users (restrict) — người đăng ký |
| track_id | uuid | FK → tracks (restrict) |
| motivation | text null | động lực, không bắt buộc; CHECK ≤ 500 ký tự |
| status | text | CHECK `pending` \| `approved` \| `rejected`; default `pending` |
| decided_by | uuid null | FK → users (admin), set null |
| decided_at | timestamptz null | CHECK có khi và chỉ khi `status <> 'pending'` |
| decision_note | text null | góp ý khi từ chối, thành viên đọc trên hồ sơ; CHECK ≤ 500 ký tự |
| created_at | timestamptz | |
| partial UQ | `(user_id, track_id) where status = 'pending'` | một đơn đang chờ mỗi thành viên mỗi track; bấm hai lần → 409. Bị từ chối thì đăng ký lại được |
| IX | (status, created_at) | danh sách đơn chờ của admin, cũ nhất trước |
| IX | (user_id) | thẻ "Lộ trình lên mentor" của thành viên |

**Điều kiện gợi ý** (pure function `mentor-path-rules.ts`, hằng số trong `@hub/shared` `mentor-path.ts`), cho từng lộ trình:

1. Đã hoàn thành lộ trình đó (`CompletedTracksReader`, giống chứng nhận).
2. Ít nhất **3** câu trả lời Hỏi đáp được đánh dấu hữu ích (`MENTOR_PATH_MIN_HELPFUL_ANSWERS`, đếm bằng `QaHelperReader.helpfulAnswers`, §3.16j). Nhãn "Người giúp đỡ" chỉ cần 1; mentor trả lời câu hỏi hằng tuần nên 3 cho thấy thói quen chứ không phải một lần, mà vẫn đạt được trong một kỳ với CLB vài chục thành viên hoạt động.
3. Ít nhất **2** góp ý chéo được đánh dấu hữu ích (`MENTOR_PATH_MIN_HELPFUL_PEER_REVIEWS`, `PeerReviewStatsReader.helpfulGiven`, §3.16k). Thấp hơn vì góp ý chéo chỉ có ở bài project; 2 đủ cho thấy thành viên đọc bài người khác và góp ý tử tế, việc chính của review.

Hai số đếm tính trên toàn CLB, nên giống nhau cho mọi lộ trình. Đây là điều kiện **gợi ý**: server kiểm tra lại khi thành viên đăng ký, nhưng admin vẫn cấp vai trò mentor bằng tay được (trang Thành viên). Mentor đang phụ trách lộ trình không thấy nút.

- **Duyệt và hai admin bấm cùng lúc:** đơn được "nhận" bằng `update … where status = 'pending'` trước khi cấp quyền; bên thua nhận 409, không cấp gì. Sau đó `UsersService.addRole` (transaction serializable như đổi vai trò, audit `role.set`) và `TrackMentorsService.assign` (audit `mentor.track_assign`). Giao track lỗi thì đơn quay về `pending` để admin sửa lựa chọn và thử lại; vai trò đã cấp thì giữ (đã có audit).
- **Mentor tập sự:** `track_mentors.trainee = true` và `guide_mentor_id` (không bắt buộc: track mới có thể chưa có mentor nào). Hồ sơ `/u/<login>` hiện nhãn "Mentor tập sự" khi còn dòng mở `trainee = true` ở track đang hoạt động và người đó còn vai trò mentor. **Kết thúc:** admin bấm chip "tập sự · kết thúc" ở `/admin/mentors` (thường sau kỳ đầu); không tự hết hạn theo ngày, để admin xem người đó đã sẵn sàng chưa. Audit `mentor.trainee_end`.
- **Audit:** `mentor_application.approve` (metadata `applicantLogin`, `track`, `trainee`, `guideLogin`), `mentor_application.reject` (kèm `note`; chỉ admin đọc nhật ký).
- Chỉ module `mentor-path` đọc/ghi bảng này.

### 3.17 Phase 2 (chưa migrate)
- Huy hiệu: đã làm bằng `user_badges` (§3.16d) thay cho thiết kế cũ `achievements` + `user_achievements`.

## 4. Ràng buộc quan trọng (tóm tắt)

1. Một commit nội dung = một `content_version`; chỉ một version `published`.
2. `enrollments (user, track)` duy nhất → enroll idempotent. `certificates (user, track)` duy nhất → cấp chứng nhận một lần.
3. `submissions (user, exercise, attempt)` duy nhất; `idempotency_key` chống nộp trùng do bấm hai lần.
4. `test_runs (provider, external_run_id)` duy nhất → webhook gửi lại không tạo bản ghi trùng.
5. Tối đa 1 `review` đang mở / submission; mentor không tự review bài của chính mình (check ở tầng service + kiểm tra `reviewer_id <> submissions.user_id`).
6. `mentor_assignments`: không tự làm mentor của mình; một assignment mở mỗi mentee/track. `track_mentors`: một dòng mở mỗi track/mentor. `mentor_applications`: một đơn đang chờ mỗi thành viên/track (§3.16n).
   `qa_reports`: mỗi thành viên báo cáo một câu hỏi hoặc câu trả lời một lần (§3.16j).
7. FK `on delete restrict` cho nội dung ← dữ liệu người dùng (không xóa cứng nội dung đã có bài nộp).
8. Check enum bằng `check (col in (…))` thay vì Postgres `enum` để migration đổi giá trị dễ hơn (Prisma dùng `String` + Zod/TS union).

## 5. Index khuyến nghị (ngoài PK/UQ ở trên)

| Bảng | Index | Phục vụ |
| --- | --- | --- |
| submissions | `(status, submitted_at)` where status in (`awaiting_review`) | Hàng đợi mentor |
| submissions | `(user_id, submitted_at desc)` | Lịch sử cá nhân |
| submissions | `(repo_full_name, head_sha)` | Khớp webhook |
| submissions | `(exercise_id, submitted_at desc)` where `shared_at is not null` | Lời giải cộng đồng (§3.16m) |
| lesson_progress | `(user_id, status)` | Dashboard |
| enrollments | `(user_id, status)` | Dashboard |
| lessons/exercises | `(module_id, position)` | Render module |
| audit_logs | `(created_at)` BRIN | Truy vấn theo thời gian |
| tracks | GIN `(tags)`; `to_tsvector` trên title+summary khi cần tìm kiếm | Lọc/tìm |

## 6. View dẫn xuất (Prisma `@@view` hoặc SQL migration)

- `v_exercise_progress(user_id, exercise_id, state)` — `completed` nếu có submission `approved`, hoặc `passed` khi `requires_review = false`; ngược lại `attempted`/`not_started`.
- `v_track_progress(user_id, track_id, completed, total)` — đếm lesson hoàn thành + exercise completed.
- Bảng xếp hạng [MVP-Full] (đã làm, [learning-hub#5](https://github.com/hcmute-dsc/learning-hub/issues/5)): một truy vấn trong API (`modules/leaderboard/leaderboard.repository.ts`) thay cho view `v_leaderboard_term`, cùng quy tắc: chỉ user `active` có `leaderboard_opt_in = true`; đếm exercise hoàn thành **lần đầu** trong khoảng thời gian (submission `approved`, hoặc `passed` khi `requires_review = false`; thời điểm = lúc review `approved`, nếu không thì `submissions.updated_at`); trọng số `self_check` thấp hơn (env `LEADERBOARD_WEIGHT_SELF_CHECK` = 1, `LEADERBOARD_WEIGHT_GRADED` = 3, chốt theo học kỳ); `rank` = dense rank theo điểm, **không** dùng thời gian/tốc độ. Kỳ tính theo giờ VN: HK1 1/9–31/1, HK2 1/2–30/6, hè 1/7–31/8 (`term.ts`). API trả top 10 + dòng của người xem. Bài đăng Discord hằng tuần (learning-hub#76) dùng lại truy vấn này với cửa sổ 7 ngày (thứ Hai → thứ Hai), top 5. Chưa lọc theo `cohort`. Không bảng điểm lưu trữ, không xếp hạng toàn thời gian.

## 7. Chiến lược migration

- Prisma Migrate: mỗi thay đổi một migration nhỏ, đặt tên có ngày; `prisma migrate deploy` trong bước khởi động container (CI/CD), **không** dùng `db push` ở production.
- Check/partial unique/BRIN/GIN không biểu diễn được bằng Prisma schema → viết trong file SQL của migration (`--create-only` rồi sửa tay) và ghi chú rõ trong PR.
- Nguyên tắc **expand → migrate → contract**: thêm cột nullable → backfill → siết ràng buộc ở release sau; không đổi tên cột trong một bước.
- Seed: `prisma/seed.ts` chèn `roles`, 1 admin (từ biến môi trường `BOOTSTRAP_ADMIN_GITHUB_LOGIN`). Seed **không** chèn track demo: nội dung demo local có được bằng cách sync + publish `content-example` (`CONTENT_SOURCE=local`).
- Test: CI chạy migration trên Postgres container trống + so sánh với `prisma migrate diff` để phát hiện drift.
- Sao lưu: `pg_dump` hằng ngày, giữ 14 ngày; thử khôi phục mỗi học kỳ.

## 8. Chính sách xóa mềm

| Bảng | Chính sách |
| --- | --- |
| users | Xóa mềm (`deleted_at`, `status`). Khi người dùng yêu cầu xóa: ẩn danh hóa (`display_name = 'Thành viên đã xóa'`, xóa email/avatar/github_login, giữ `github_id` băm) nhưng giữ submission/review để mentor còn lịch sử. |
| tracks/modules/lessons/exercises | Không xóa cứng; `status = 'archived'` khi bị gỡ khỏi Git; vẫn truy cập được nếu đã có enrollment/submission. |
| submissions, test_runs, reviews, review_comments | Không xóa mềm lẻ; bất biến. Xóa chỉ khi hết thời hạn lưu giữ. |
| enrollments | `status = 'dropped'` thay vì xóa. |
| approved_emails | Xóa cứng khi admin gỡ hoặc thay danh sách (thay đổi đã ghi `audit_logs`). Gỡ email không tự khóa tài khoản đã `active`. |
| notifications, notification_preferences | Xóa cứng theo user (cascade); thông báo tự xóa sau 90 ngày. |
| push_subscriptions | Xóa cứng khi người dùng tắt, push service báo hết hạn (404/410) hoặc user bị xóa/ẩn danh. |
| audit_logs | Append-only, không xóa trước hạn. |

Mọi truy vấn mặc định lọc `deleted_at is null` qua Prisma middleware/extension; ngoại lệ phải tường minh.

## 9. Lưu giữ dữ liệu (đề xuất, cần Ban chủ nhiệm duyệt)

| Dữ liệu | Thời hạn |
| --- | --- |
| Tài khoản + tiến độ | Trong thời gian là thành viên + 12 tháng sau khi rời CLB, rồi ẩn danh hóa |
| Submission/review | 24 tháng sau lần nộp cuối, rồi xóa hoặc ẩn danh |
| `test_runs.summary` | 6 tháng (log đầy đủ nằm ở GitHub) |
| audit_logs | 24 tháng |
| content_versions | Giữ vô thời hạn (nhỏ) |
| approved_emails | Đến khi người đó rời CLB; admin rà soát danh sách mỗi học kỳ |
| notifications | 90 ngày (worker xóa) |
| outbox_events | Dòng `sent` chưa tự dọn; xóa tay dòng cũ hơn 90 ngày khi bảng lớn |
| push_subscriptions | Đến khi tắt/hết hạn; xóa nếu `last_used_at` (hoặc `created_at`) quá 90 ngày |
