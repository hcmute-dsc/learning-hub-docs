# BACKEND-DESIGN — NestJS

> NestJS + TypeScript, REST, OpenAPI (`@nestjs/swagger`), Prisma, Zod (qua `nestjs-zod`) cho validation DTO, Pino, Jest/Vitest (đề xuất **Vitest** cho `packages/shared` & web; **Jest** cho Nest vì tích hợp sẵn — chọn một và ghi trong `CONTRIBUTING`).

## 1. Cấu trúc thư mục

```
learning-hub/                  # monorepo (pnpm workspace)
  apps/
    api/
      src/
        main.ts
        app.module.ts          # nối module + gắn adapter vào port
        modules/
          identity/            # đăng nhập, session, guard
          users/               # hồ sơ, vai trò
          catalog/             # đọc track/module/lesson/exercise (published)
          content/             # sync từ Git, validate, versions, publish
          learning/            # enrollment, lesson progress, dashboard tiến độ
          submissions/         # nộp bài, vòng đời submission
          assessments/         # test_runs, chấm quiz, nhận kết quả CI
          reviews/             # review + comment
          mentorship/          # track_mentors (mentor phụ trách track), mentor_assignments
          mentor-path/         # mentor_applications: thành viên đăng ký làm mentor (learning-hub#143)
          peer-reviews/        # [P2] review chéo bài project (learning-hub#142), peer_reviews
          qa/                  # hỏi đáp dưới bài học/bài tập: questions, answers, qa_reports
          spaced-review/       # [P2] "Ôn tập 5 phút": review_cards, review_settings
          notifications/       # phát thông báo (port NotificationChannel)
          audit/               # ghi/đọc audit_logs
        integrations/
          github/              # OAuth, Octokit, webhook, ContentSource adapter
          discord/             # webhook sender (P2: bot discord.js)
          webpush/             # [MVP-Full] WebPushChannel (VAPID, thư viện web-push)
          sql-checker/         # [MVP-Full] HTTP client gọi service sql-checker qua mạng nội bộ
        common/                # guards, filters, pipes, decorators, errors, pagination
        infrastructure/        # prisma, config (zod env), logging, scheduler, clock
      prisma/
        schema.prisma
        migrations/
        seed.ts
      test/                    # e2e (supertest) + factories
    web/                       # Next.js (xem FRONTEND-DESIGN)
  packages/
    shared/                    # Zod schema + type dùng chung, error codes, client OpenAPI sinh tự động
    content/                   # @hub/content: Zod schema file nội dung, parser/validator, CLI hub-content-validate
  content-example/             # cây nội dung mẫu nhỏ cho dev/test (sync bằng LocalDirContentSource)
  infra/                       # docker-compose, Caddyfile, workflows mẫu
  docs/
```

Cấu trúc mỗi module:

```
modules/submissions/
  submissions.module.ts
  api/            controllers, dto (zod)           # lớp trình bày
  application/    services (use case), event handlers
  domain/         entities/value objects/policies, domain events, errors   # chỉ khi có quy tắc đáng kể
  infrastructure/ prisma repositories, mapper
  ports/          interfaces module cần (vd RepoReader)
  index.ts        chỉ export API công khai (service, event, type)
```

**Domain model chỉ ở nơi có luật nghiệp vụ**: `submissions` (vòng đời trạng thái, trạng thái exercise và điều kiện mở khóa bài), `learning` (tiến độ, hoàn thành track), `mentorship` (state machine assignment), `content` (validate toàn vẹn). `users`, `catalog`, `audit` là CRUD/đọc, không cần lớp domain.

## 2. Module

Ký hiệu: C = controllers, S = application services, R = repositories, E = domain events phát ra, D = phụ thuộc.

### identity
- **Trách nhiệm:** OAuth GitHub flow, tạo/đóng session, guard xác thực, đọc email đã xác minh (`GET /user/emails`) và khớp với `approved_emails` (kiểm tra org: tùy chọn).
- C: `AuthController` (`GET /auth/github/login`, `GET /auth/github/callback`, `POST /auth/logout`, `GET /auth/me`).
- S: `AuthService`, `SessionService`. R: `SessionRepository`. Port: `IdentityProvider`.
- E: `UserLoggedIn`. D: `users`, `common`.

### users
- **Trách nhiệm:** hồ sơ, vai trò, tìm người dùng.
- C: `UsersController` (`GET /users/me`, `PATCH /users/me`), `AdminUsersController` (`GET/PATCH /admin/users`, `PUT /admin/users/{id}/roles`), `AdminApprovedEmailsController` (`GET/PUT /admin/approved-emails`, chỉ admin).
- S: `UsersService`, `RolesService`. R: `UserRepository`, `UserRoleRepository`.
- E: `UserRegistered`, `RoleGranted`, `RoleRevoked`. D: `common`.

### catalog
- **Trách nhiệm:** đọc nội dung đã publish (track/module/lesson/exercise) và quan hệ prerequisite.
- C: `TracksController`, `RoadmapController` (`GET /roadmap`, learning-hub#187), `LessonsController`, `ExercisesController` (chỉ GET).
- S: `CatalogQueryService`. R: `CatalogRepository` (đọc; ghi do `content` thực hiện qua `CatalogWriter` port nội bộ của catalog).
- E: không. D: `common`.

### content
- **Trách nhiệm:** đọc repo nội dung qua `ContentSource`, validate (parser/validator dùng chung trong `packages/content` = `@hub/content`) + kiểm tra khóa tự nhiên so với DB, ghi `content_version`, diff, publish.
- **Sync** (`POST /admin/content/sync`, tuỳ chọn `commitSha`): đọc cây file tại commit SHA → validate → ghi `content_version` `draft` + `summary` diff (thêm/sửa/xóa/không đổi theo loại), hoặc `rejected` + danh sách lỗi (trả **422**). Idempotent theo `(source_repo, commit_sha)`, kể cả khi hai yêu cầu chạy song song: yêu cầu sau trả bản đã có thay vì lỗi trùng khóa (learning-hub#297). **Không ghi** bảng catalog.
- **Publish** (`POST .../{id}/publish`): đọc lại nguồn tại đúng commit SHA đã ghim, validate lại, rồi trong **một giao dịch**: version published trước → `superseded`; upsert chỉ item mới/đổi (theo `uid`, so `content_hash`) và gắn `content_version_id`; item biến mất → `archived` (không xóa cứng); thay `exercise_prerequisites`; version → `published`. Body tùy chọn `{ announce?: boolean }` (learning-hub#300): mặc định chỉ đăng Discord khi có lộ trình mới hoặc bài học/bài tập mới (bài sửa chỉ ghi số, không nêu tên; chỉ sửa hoặc gỡ bài thì không đăng); `announce: true` (ô "Thông báo lên Discord" ở hộp thoại Publish) đăng tin đầy đủ kể cả khi chỉ sửa. Chuông thông báo trong app chỉ báo lộ trình mới.
- **Áp dụng lại** (cùng endpoint, với version đang `published`, learning-hub#167): ghi lại commit đang dùng vào catalog, theo kế hoạch tính trên dữ liệu hiện tại. Dùng sau khi app thêm một cột catalog mới (vd `tracks.outcomes`), vì nội dung không đổi nên `sync` (mỗi commit chỉ một version) không tạo được bản nháp. Giữ `published_by`, `published_at` và diff của lần publish gốc; ghi `reappliedAt`, `reappliedDiff` vào `summary`. Event `content.published` có `reapplied: true`: audit vẫn ghi, Discord và chuông thông báo bỏ qua. Version `superseded` publish lại là rollback; `rejected` thì không publish được.
- C: `AdminContentController` (`POST /admin/content/sync`, `GET /admin/content/versions`, `GET .../{id}`, `POST .../{id}/publish`, `POST .../{id}/reject` [Full]). CLI cho MVP-Lite (chưa có UI admin): `pnpm --filter @hub/api content:sync [--sha <sha>] [--publish]`, gọi cùng service.
- S: `ContentSyncService`, `ContentPublisher`, `ContentDiffService` (validator là `parseContent()` của `@hub/content`). R: `ContentVersionRepository`. Port: `ContentSource` (`LocalDirContentSource` cho dev/test, `GithubContentSource`; chọn bằng env `CONTENT_SOURCE` — ARCHITECTURE §7).
- E: `ContentVersionDrafted`, `ContentVersionPublished`. D: `catalog` (qua `CatalogWriter`), `audit` (qua event).

### learning
- **Trách nhiệm:** enroll, lesson progress, tiến độ track, mục "Tiếp tục học", hoàn thành track, dashboard. Trạng thái khóa/mở của exercise **không** tính ở đây: lấy từ `ExerciseStateService` của `submissions`.
- C: `EnrollmentsController`, `MyEnrollmentsController` (`GET /me/enrollments`), `MyRoadmapController` (`GET /me/roadmap`, luật thuần `roadmap-progress.ts`), `LessonsController` (`GET /lessons/{id}`, `PUT /lessons/{id}/progress`).
- S: `EnrollmentService`, `ProgressService`, `LessonService`; luật thuần trong `progress.ts`. R: `EnrollmentRepository`, `LessonProgressRepository`.
- E: `Enrolled`, `LessonCompleted`, `TrackCompleted`. D: `catalog`, `submissions` (chiều phụ thuộc: learning → submissions → catalog). Lắng nghe `SubmissionPassed` (sau này cả `SubmissionApproved`) để ghi hoàn thành track; khi đọc tiến độ cũng kiểm tra lại (lưới an toàn).

### submissions
- **Trách nhiệm:** tạo submission (idempotent), kiểm tra nguồn bài nộp, vòng đời trạng thái, danh sách/chi tiết.
- C: `SubmissionsController` (`POST /exercises/{id}/submissions`, `GET /submissions/{id}`, `GET /me/submissions`, `POST /submissions/{id}/rerun`).
- S: `SubmitSolutionService`, `SubmissionStateMachine` (domain). R: `SubmissionRepository`. Port: `RepoReader`.
- Trạng thái exercise của member (gồm khóa/mở theo prerequisite) là hàm thuần trong `submissions/exercise-state.ts` (`exerciseState`, `statesWithPrerequisites`); `ExerciseStateService` nạp dữ liệu và được export cho `learning`.
- Lời giải cộng đồng [P2, learning-hub#40]: `CommunitySolutionsController` (`GET /exercises/{id}/community-solutions`, `PUT /submissions/{id}/share`), `CommunitySolutionsService`; luật (bài nộp nào chia sẻ được, mỗi người một lời giải, ai xem) là hàm thuần trong `submissions/community-solutions.ts`. Cột `submissions.shared_at` (DATABASE §3.16m). Không có `@Roles`: quyền phụ thuộc dữ liệu nên service kiểm.
- E: `SubmissionCreated`, `SubmissionPassed`, `SubmissionFailed`, `SubmissionAwaitingReview`, `SubmissionApproved`, `SubmissionChangesRequested`. D: `catalog`, `common`. **Không bao giờ** import `learning` (learning phụ thuộc submissions, không ngược lại).

### assessments
- **Trách nhiệm:** tạo/cập nhật `test_runs`; chấm quiz trong app; xử lý kết quả CI nhận từ adapter; đối soát.
- C: `QuizAttemptController` (`POST /exercises/{id}/quiz-attempts`). Webhook controller **ở `integrations/github`**, gọi `AssessmentsService.recordCiResult()` qua port `CiResultReceiver` do `assessments` sở hữu.
- S: `QuizGradingService`, `CiResultService`, `ReconcileJob`. R: `TestRunRepository`.
- [MVP-Full] Port `SqlChecker` (adapter `integrations/sql-checker`): gửi `{submissionId, exerciseUid, sql}` tới service `sql-checker`, ghi `test_runs` (`provider = sql_checker`) — DECISIONS ADR-07, ARCHITECTURE §7.
- E: `TestRunFinished`. D: `submissions`, `catalog`.

### reviews
- **Trách nhiệm:** hàng đợi review, mở review, comment, kết luận.
- C: `ReviewQueueController` (`GET /reviews/queue`), `ReviewsController` (`POST /submissions/{id}/reviews`, `POST /reviews/{id}/comments`, `POST /reviews/{id}/complete`, `PUT /reviews/{id}/praise`).
- S: `ReviewService`, `ReviewPolicy`. R: `ReviewRepository`, `ReviewCommentRepository`.
- E: `ReviewCompleted`. D: `submissions`, `mentorship`.

### mentorship
- **Trách nhiệm:** yêu cầu mentor, gán, kết thúc, danh sách mentee.
- C: `MentorshipController` (`POST /mentorship/requests`, `GET /me/mentorship`, `GET /mentor/mentees`), `AdminMentorshipController` (`POST /admin/mentorship/{id}/assign`).
- S: `MentorshipService`, `AssignmentStateMachine` (domain). R: `MentorAssignmentRepository`.
- Cấu hình (chốt theo học kỳ, không hard-code): `MENTOR_MAX_MENTEES` (mặc định 5, số mentee `active` của một mentor trên mọi track; env của api, có trong `.env.example`), `REVIEW_TARGET_HOURS` (mặc định 72, chỉ là mục tiêu để hiển thị/đo). MVP đọc từ env; sau có thể chuyển thành setting admin.
- E: `MentorRequested`, `MentorAssigned`, `MentorshipEnded`. D: `users`.
- Đọc cho module khác: `MentorTracksReader.activeFor(mentorId)` — các track đang `active` mà mentor phụ trách (`track_mentors` chưa kết thúc, learning-hub#120). `qa` dùng để lọc "Câu hỏi chưa có trả lời". `MentorTracksReader.traineeTracks(mentorId)` — track đang là "Mentor tập sự" kèm mentor hướng dẫn (learning-hub#143, nhãn trên hồ sơ). `TrackMentorsService` cũng được export: `assign(…, { trainee, guideMentorId })` cho lộ trình lên mentor, `endTraineeship` (event `mentorship.trainee_ended`, audit `mentor.trainee_end`).

### mentor-path [P2]
- **Trách nhiệm:** lộ trình từ thành viên lên mentor ([learning-hub#143](https://github.com/hcmute-dsc/learning-hub/issues/143), DATABASE §3.16n): thẻ tiến độ của thành viên, "Đăng ký làm mentor", admin duyệt/từ chối. Không module nào import module này.
- C: `MyMentorPathController` (`/me/mentor-path`, `/me/mentor-applications`), `AdminMentorApplicationsController` (`/admin/mentors/applications`, `@Roles('admin')`), `MentorTraineeController` (`/members/{login}/mentor-trainee`). S: `MentorPathService`; luật (điều kiện, trạng thái từng track, khi nào từ chối đăng ký/duyệt) là pure function trong `mentor-path-rules.ts`. Ngưỡng là hằng số trong `@hub/shared`: `MENTOR_PATH_MIN_HELPFUL_ANSWERS = 3`, `MENTOR_PATH_MIN_HELPFUL_PEER_REVIEWS = 2`.
- Duyệt: nhận đơn bằng update có điều kiện (chống hai admin), rồi `UsersService.addRole(actor, user, 'mentor')` và `TrackMentorsService.assign`, nên audit `role.set` và `mentor.track_assign` giống thao tác tay; lỗi thì trả đơn về `pending`.
- E: `mentor_path.application_decided` (audit `mentor_application.approve`/`reject`, chuông `mentor_application`). D: `learning` (`CompletedTracksReader`), `qa` (`QaHelperReader`), `peer-reviews` (`PeerReviewStatsReader`), `mentorship` (`MentorTracksReader`, `TrackMentorsService`), `users` (`addRole`, login → user).

### peer-reviews [P2]
- **Trách nhiệm:** review chéo bài project (learning-hub#142, DATABASE §3.16k). Thành viên đã có bài được duyệt góp ý theo rubric cho bài cùng bài tập của bạn khác đang chờ mentor. Chỉ góp ý: không đổi bài nộp. Ẩn danh với người nộp; mentor và admin thấy tên.
- C: `PeerReviewsController`, `PeerFeedbackController`. S: `PeerReviewsService`, `PeerFeedbackService` ("Hữu ích", báo cáo, ẩn/hiện lại/giữ lại); luật thuần trong `peer-review-rules.ts` (ai được góp ý/đọc, khớp rubric, ẩn danh, chọn bài để mời, giới hạn 5 góp ý/ngày theo giờ VN) và `peer-feedback-rules.ts` (chỉ người nộp đánh dấu/báo cáo, dấu hữu ích đã tính thì không bỏ được, 409 khi trạng thái vừa đổi).
- Reader cho module khác: `PeerReviewStatsReader.helpfulGiven(userId)` (số góp ý hữu ích, cho hồ sơ và lộ trình thành viên → mentor learning-hub#143).
- E: `PeerReviewGiven` (`peer_review.given`), `PeerReviewReported` (`peer_review.reported`), `PeerReviewModerated` (`peer_review.moderated`). D: `submissions` (rubric, người nộp, đã hoàn thành chưa, tên bài cho danh sách báo cáo), `users` (tên cho mentor, login → id cho hồ sơ).

### qa [P2]
- **Trách nhiệm:** "Hỏi đáp" dưới bài học và bài tập ([learning-hub#139](https://github.com/hcmute-dsc/learning-hub/issues/139), DATABASE §3.16j): hỏi, trả lời, đã giải quyết / hữu ích, che đáp án dưới bài tập, mentor/admin ẩn bài; phần 2: thành viên báo cáo bài, nhãn "Người giúp đỡ" trên hồ sơ, trang staff `/admin/qa` (bài bị báo cáo, câu hỏi chưa có trả lời).
- C: `QaController` (`/qa/...`), `QaHelperController` (`GET /members/{login}/qa-helper`). S: `QaService` (thread, hỏi, trả lời, đổi trạng thái), `QaReportsService` (báo cáo, bỏ qua, đóng báo cáo khi ẩn bài, dấu báo cáo trong thread), `QaStaffService` (danh sách cho `/admin/qa`). Luật thuần trong `qa-rules.ts` (che đáp án, ai báo cáo được, gom báo cáo, phạm vi câu hỏi chưa trả lời, ngưỡng người giúp đỡ).
- Đọc cho module khác: `QaHelperReader.helpfulAnswers(userId)` — số câu trả lời được đánh dấu hữu ích mà thành viên còn thấy (lộ trình member→mentor, learning-hub#143).
- E: `qa.answer_posted` (chuông `qa_reply`), `qa.moderated` (audit `qa.hide`/`qa.unhide`), `qa.reported` (audit `qa.report`), `qa.reports_resolved` (audit `qa.report_resolve`). Không event nào chép nội dung bài hay lý do báo cáo. D: `catalog` (bài còn publish, tiêu đề), `submissions` (đã hoàn thành bài tập chưa), `mentorship` (`MentorTracksReader`), `users` (login → user cho hồ sơ).

### showcase
- **Trách nhiệm:** trang trưng bày dự án cuối khóa ([learning-hub#140](https://github.com/hcmute-dsc/learning-hub/issues/140)): thành viên đăng bài capstone đã được duyệt, sửa, gỡ; admin gỡ được mọi dự án. Bảng `showcase_entries` (DATABASE §3.16l).
- C: `ShowcaseController`. S: `ShowcaseService`; luật (link repo lấy từ bài nộp đã duyệt, ai được gỡ) là pure function trong `showcase-rules.ts`.
- E: `ShowcaseEntryRemovedByAdmin` (audit `showcase.remove`). D: chỉ đọc `exercises.capstone`, `submissions` đã duyệt, `enrollments.cohort` và `cohorts` (lọc theo đợt), `certificates` (lọc theo chứng nhận).

### notifications
- **Trách nhiệm:** nhận domain event, chọn kênh/mẫu tin, gửi qua port `NotificationChannel`; (P2, đã làm) chuông trong app và email tóm tắt: `InboxListener` ghi `outbox_events`, `OutboxWorker` (khởi động trong `main.ts`, không chạy trong CLI) gọi `NotificationDispatcher` để ghi `notifications` cho từng người nhận hoặc gửi email qua port `MailSender` (adapter SMTP `integrations/email`, no-op khi thiếu `SMTP_HOST`/`SMTP_FROM`). DATABASE §3.16f. Nhắc học lại (learning-hub#136): `StudyReminderJob` trong `learning` (khởi động trong `main.ts`) phát `learning.study_reminder_due` mang sẵn chữ cần dùng, `InboxListener` ghi outbox `inbox.study_reminder`; notifications không đọc gì của learning. DATABASE §3.16i.
- C: (P2) `InboxController`, `UnsubscribeController`; [MVP-Full] `PushSubscriptionsController`. S: `NotificationDispatcher`. Port: `NotificationChannel` (adapter Discord + [MVP-Full] `WebPushChannel`, bảng `push_subscriptions`).
- D: lắng nghe event, `users`.

### audit
- **Trách nhiệm:** lắng nghe event "có ý nghĩa quản trị" và ghi `audit_logs`; API đọc cho admin (`GET /admin/audit-logs`).
- D: `common` (không phụ thuộc module khác; nhận event).

### integrations/github
Adapter: `GithubIdentityProvider`, `GithubContentSource` (GitHub REST, token tuỳ chọn ở MVP-Lite), `GithubRepoReader`, `GithubWebhookController`, `GithubAppAuth` (JWT → installation token). Không chứa luật nghiệp vụ; chỉ dịch giữa GitHub và port.

### integrations/discord
Adapter: `DiscordWebhookChannel` implements `NotificationChannel`. (P2) `DiscordBot` dùng `discord.js`.

## 3. Quy ước API

### 3.1 Phiên bản
Tiền tố URL: `/api/v1/...`. Thay đổi phá vỡ → `/api/v2`; v1 giữ tối thiểu 1 học kỳ. Thêm trường mới là tương thích.

### 3.2 Phân trang
Mặc định **cursor-based** cho danh sách có thể lớn (submissions, audit, queue): `?limit=20&cursor=<opaque>`; trả `{ "data": [...], "page": { "nextCursor": "…", "limit": 20 } }`. Danh sách nhỏ (tracks) dùng offset: `?page=1&pageSize=20` → `page: { page, pageSize, total }`. Tối đa `limit/pageSize = 100`.

### 3.3 Lọc & sắp xếp
Lọc bằng query param tường minh: `?level=beginner&tag=sql&status=awaiting_review`. Sắp xếp: `?sort=-submittedAt,title` (tiền tố `-` giảm dần), chỉ cho phép danh sách trắng trường (index-backed). Không cho phép filter tuỳ ý trên cột không có index.

### 3.4 Validation
Zod schema ở `packages/shared` (dùng chung với web). DTO = `createZodDto(schema)`; `ZodValidationPipe` toàn cục: strip trường lạ, từ chối sai kiểu → 422 (xem 3.6). Biến môi trường cũng validate bằng Zod lúc khởi động.

### 3.5 Xác thực & phân quyền
- Cookie session (`__Host-sid`) cho web; không có token trong localStorage. (Client không phải trình duyệt: P2, PAT riêng có scope.)
- `AuthGuard` toàn cục (mặc định yêu cầu đăng nhập, `@Public()` để mở), `RolesGuard` (`@Roles('mentor')`), và **policy theo tài nguyên** trong service (`ReviewPolicy.canReview(user, submission)`).
- CSRF: `SameSite=Lax` + kiểm tra header `Origin`/`X-CSRF-Token` cho request thay đổi dữ liệu.

### 3.6 Định dạng lỗi
Theo tinh thần RFC 9457 (problem+json):

```json
{
  "type": "https://hub.hcmute-dsc.io.vn/errors/exercise-locked",
  "title": "Bài tập đang bị khóa",
  "status": 409,
  "code": "EXERCISE_LOCKED",
  "detail": "Cần hoàn thành 'sql-select-basics' trước.",
  "errors": [{ "path": "exerciseId", "message": "prerequisite chưa đạt" }],
  "requestId": "01J…"
}
```

| HTTP | Dùng khi |
| --- | --- |
| 400 | JSON/tham số sai cú pháp |
| 401 | chưa đăng nhập |
| 403 | không đủ quyền |
| 404 | không tồn tại (hoặc ẩn vì quyền) |
| 409 | xung đột trạng thái (đã enroll, đã có review mở, bài bị khóa) |
| 422 | dữ liệu hợp cú pháp nhưng sai ràng buộc (Zod) |
| 429 | rate limit (kèm `Retry-After`) |
| 502/503 | lỗi GitHub/Discord hoặc DB |

### 3.7 Idempotency
- `POST /exercises/{id}/submissions` yêu cầu header `Idempotency-Key` (UUID); lưu vào `submissions.idempotency_key` (UQ theo user). Gửi lại cùng key → trả lại submission cũ (200), khác nội dung cùng key → 422.
- Enroll: idempotent theo UQ `(user, track)`.
- Webhook GitHub: idempotent theo `X-GitHub-Delivery` + UQ `(provider, external_run_id)`.
- Sync content: idempotent theo `(source_repo, commit_sha)` (sync lại cùng commit trả version đã có).

### 3.8 Khác
- Thời gian ISO-8601 UTC; id là UUID; trường JSON `camelCase` (map với cột `snake_case` ở repository).
- `ETag`/`If-None-Match` cho `GET` nội dung (lesson) để giảm tải.
- Tài liệu: Swagger UI `/api/docs` (chỉ non-production hoặc sau auth); `openapi.json` được CI xuất và sinh client TypeScript vào `packages/shared`.
- Rate limit: `@nestjs/throttler` — 100 req/phút/IP mặc định, 10/phút cho `POST submissions`, 5/phút cho auth endpoints.

## 4. Endpoint đại diện

| Method + Path | Quyền | Phase | Ghi chú |
| --- | --- | --- | --- |
| `GET /auth/github/login` | public | MVP | redirect GitHub |
| `GET /auth/me` | đã đăng nhập | MVP | user + roles |
| `GET /tracks?level=&tag=&page=` | đã đăng nhập | MVP | chỉ published |
| `GET /tracks/{slug}` | đã đăng nhập | MVP | gồm module + lesson + exercise tóm tắt, trạng thái mở khóa; `docs: {setup, resources}` cho biết track có trang nào (`setup` cũng đúng khi track chỉ có `downloads`); `hasGlossary` cho biết có tab "Từ vựng"; `hasDownloads` cho biết tab "Chuẩn bị máy" có gói tải (learning-hub#170); mỗi lesson có `summary` (null khi không có, learning-hub#171) |
| `GET /tracks/{slug}/docs/{page}` | đã đăng nhập | MVP-Full | `page` = `setup` \| `resources`: Markdown của trang "Cài đặt"/"Tài liệu thêm" kèm `source` (repo, commit, đường dẫn file). 404 nếu track không có trang đó (learning-hub#44). `hasDownloads` (chỉ `setup`): track có gói tải; khi đó trang tồn tại dù không có `docs/setup.md` (`bodyMd` rỗng) |
| `GET /tracks/{slug}/downloads` | member | MVP-Full | Gói file tải ở tab "Chuẩn bị máy" (`downloads:` của `track.yaml`, CONTENT-SPECIFICATION §3.1d, [learning-hub#170](https://github.com/hcmute-dsc/learning-hub/issues/170)): `{ track: {slug, title}, bundles: [{ slug, title, size, files: [{ path, size, text }] }] }`. `bundles` rỗng khi track không có gói; track không có hoặc đã lưu trữ → 404. Không phải `@Public()` (khác các route đọc catalog khác): `@Roles('member')`. Type `TrackDownloadsView` (`packages/shared`) |
| `GET /tracks/{slug}/downloads/{bundle}.zip` | member | MVP-Full | Cả gói, dựng zip lúc tải (`fflate`, tối đa 10 MB): file nằm dưới thư mục `<track-slug>/` theo đường dẫn trong track, nên giải nén rồi `docker compose up -d` chạy được. `Content-Type: application/zip`, `Content-Disposition: attachment; filename="<track>-<bundle>.zip"`. Gói không có → 404; tên không dạng `<slug>.zip` → 422 |
| `GET /tracks/{slug}/downloads/{bundle}/files/{path…}?download=1` | member | MVP-Full | Một file của gói, đúng từng byte. File văn bản UTF-8 → `text/plain; charset=utf-8` (trang xem file trên web); file khác → `application/octet-stream` + attachment; `?download=1` → luôn attachment. `path` chỉ được so khớp **chính xác** với danh sách đã lưu (không dùng để mở file), nên `..` hay đường dẫn lạ → 404. Mọi câu trả lời có `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, `Cache-Control: private, no-cache` |
| `GET /tracks/{slug}/glossary` | đã đăng nhập | MVP-Full | Từ vựng của track (`glossary.yaml`, CONTENT-SPECIFICATION §3.1c): từng từ kèm `anchor`, `see` (từ + anchor) và `lessons` (bài có từ đó trong `terms:`, theo thứ tự đọc), cùng `source` của file. 404 nếu track không có từ điển (learning-hub#106) |
| `GET /tracks/{slug}/stats?days=&cohort=` | mentor, admin | P2 | Thống kê một track ([learning-hub#118](https://github.com/hcmute-dsc/learning-hub/issues/118), [#126](https://github.com/hcmute-dsc/learning-hub/issues/126)). `days` ∈ {7, 14, 30, 90}, mặc định 14; giá trị khác → 422. `cohort` (tuỳ chọn, [learning-hub#152](https://github.com/hcmute-dsc/learning-hub/issues/152)): mã đợt học, hoặc `-` = người học chưa gắn đợt (như `/admin/reports`); sai dạng mã → 422; có `cohort` thì mọi số liệu chỉ tính người học có `enrollments.cohort` của track bằng mã đó; mã không có ai → số liệu rỗng, không lỗi (như `/admin/reports`). Response có `cohort` (đợt đang lọc hoặc `null`) và `cohorts` (`{ code, title }` các đợt của track, mới nhất trước) cho ô chọn đợt. `period` = `days` ngày VN gần nhất (tới hôm nay) kèm `days`; `previous` = `{ period, totals }` của `days` ngày ngay trước đó, để so sánh ("+3 so với kỳ trước"). `totals` (ghi danh, đang học trong kỳ, hoàn thành + %, bài chờ review lúc xem, số review và trung vị giờ review trong kỳ), `progress` (số người học theo tiến độ 0–25, 25–50, 50–75, 75–100% và 100% = xong mọi bài hoặc đã được ghi nhận hoàn thành track); `previous.totals.awaitingReview` vẫn là số bài chờ lúc xem trang (như kỳ này), nên trang không so sánh nó, `funnel` (mỗi chương: số người xong cả chương và số người đã bắt đầu = xong ít nhất một bài; từng bài học rồi bài tập theo thứ tự nội dung: số người đã xong), `hardest` (bài quiz/code có tỉ lệ nộp lần đầu chưa đạt cao nhất; bài chờ review lâu nhất, tối đa 10), `weekly` (12 tuần thứ Hai → Chủ nhật giờ VN: số ghi danh, số người hoạt động), `inactive` (chưa xong, không đánh dấu bài/nộp bài ≥ 7 ngày, hoặc chưa từng hoạt động sau 7 ngày ghi danh: login, tiến độ, hoạt động gần nhất). Người học, "xong" và "bài còn hoạt động" giống `GET /admin/reports`, nên số tổng khớp báo cáo cùng track và `period`. Quyền: mọi mentor và admin xem được mọi track, giống hàng đợi review (#30); member → 403, slug sai hoặc track đã lưu trữ → 404. Schema: `trackStatsSchema` (`packages/shared`) |
| `POST /tracks/{slug}/enrollments` | member | MVP | idempotent; `{ cohort? }` phải là mã một đợt chưa kết thúc của track (sai → 404, đã kết thúc → 409); đã ghi danh mà gửi mã khác thì chuyển sang đợt đó |
| `GET /tracks/{slug}/cohort?code=` | đã đăng nhập | MVP-Full | Trang đợt ([learning-hub#134](https://github.com/hcmute-dsc/learning-hub/issues/134)): đợt của người xem; `code` chỉ cho mentor/admin (member mở đợt khác → 403, không có đợt → 404). `{ code, title, track, startsOn, endsOn, week: { phase, week, weeks }, learners, milestones: [{ position, title, moduleTitle, dueOn, reachedPercent, done }], standing: ahead \| on_time \| behind(n) \| null }`; tuần tính từ thứ Hai, giờ VN; không có tên người |
| `GET /tracks/{slug}/cohort/invite?code=` | đã đăng nhập | MVP-Full | banner link mời: `{ code, title, startsOn, endsOn, joined, ended }`; mã không thuộc track → 404 |
| `POST /tracks/{slug}/cohort` | đã đăng nhập | MVP-Full | `{ code }` → 204: vào đợt, ghi danh trước nếu cần (cùng kiểm tra như ghi danh kèm `cohort`) |
| `GET /me/cohorts` | đã đăng nhập | MVP-Full | chip đợt trên Bảng điều khiển và trang track: `[{ trackSlug, code, title, week, next }]` |
| `GET /me/enrollments` | member | MVP | kèm % tiến độ; `hasSetup` khi track có trang "Cài đặt"; `level` và `tags` của track để vẽ lục giác như ở danh mục (learning-hub#317) |
| `GET /roadmap` | public | MVP-Full | Bản đồ học ([learning-hub#187](https://github.com/hcmute-dsc/learning-hub/issues/187), CONTENT-SPECIFICATION §3.11): bản đồ của version `published`, điền title/summary/level/giờ học và `href` từ catalog hiện tại. `{ lanes, nodes: [{ id, lane, row, kind: track \| module \| planned, title, summary, trackSlug, trackTitle, moduleSlug, modulePosition, href, level, estHours }], edges: [{ from, to, kind }], rows }`. Track/chương đã lưu trữ → `planned`, `href: null`; nhánh không còn ô bị bỏ. Chưa có bản đồ → rỗng. Không có dữ liệu thành viên. Type `RoadmapView` |
| `GET /me/roadmap` | member | MVP-Full | Vị trí của người gọi trên bản đồ: `{ nodes: { [id]: { status: done \| in_progress \| not_started, percent, items: {done, total} } }, current: { nodeId, next } \| null }`. Ô track theo cùng luật dashboard (enrollment `completed` hoặc xong mọi bài → done; đã ghi danh → in_progress); ô chương đếm bài của chương đó (xong hết → done, xong ≥ 1 → in_progress); ô planned và track chưa ghi danh không có trong `nodes`. `current` = ô track của enrollment active mới nhất, `next` = bài "Tiếp tục". Chỉ đọc, không ghi hoàn thành. Type `MyRoadmapProgress` |
| `GET /lessons/{id}` | member | MVP | body Markdown; `summary`: tóm tắt một đoạn có link/`code` inline, null khi không có (learning-hub#171); `terms`: mục từ điển của các từ bài này giới thiệu, theo thứ tự `terms:` (hộp "Từ mới trong bài", chú thích lần đầu) |
| `PUT /lessons/{id}/progress` | member | MVP | `{status}` |
| `GET /exercises/{id}` | member | MVP | 403/409 nếu khóa. Có `previous`/`next`: mục kế bên theo thứ tự đọc của track, như `GET /lessons/{id}` ([learning-hub#182](https://github.com/hcmute-dsc/learning-hub/issues/182)) |
| `POST /exercises/{id}/submissions` | member | MVP | header Idempotency-Key |
| `POST /exercises/{id}/quiz-attempts` | member | MVP | chấm tức thì |
| `POST /exercises/{id}/hints/{position}` | member | P2 | mở một hint (F11): 201 lần đầu, 200 nếu đã mở; 409 nếu sai thứ tự, chưa đủ `cost` lần nộp hoặc bài đang khóa; 404 nếu không có hint đó. `GET /exercises/{id}` trả `hints` (chỉ hint đã mở) và `solution` (nội dung chỉ khi member đã hoàn thành bài) |
| `GET /submissions/{id}` | chủ bài / mentor được giao / admin | MVP | + `testRuns[]`, `reviews[]` |
| `GET /me/submissions?exerciseId=` | member | MVP | cursor. Mỗi `SubmissionView` có `shared` (đang chia sẻ) và `canShare` (PR/commit/link đã hoàn thành bài, learning-hub#40) |
| `GET /exercises/{id}/community-solutions` | đã đăng nhập | P2 | lời giải cộng đồng ([learning-hub#40](https://github.com/hcmute-dsc/learning-hub/issues/40)): `{ applies, unlocked, total, solutions }`. `applies = false` với bài `quiz`/`self_check`. `solutions` (mỗi thành viên active một lời giải: `member` {id, githubLogin, displayName, avatarUrl}, `sourceType`, `sourceUrl`, `submittedAt`, `mine`; mới nhất trước, tối đa 50) chỉ có khi người xem đã hoàn thành bài hoặc là mentor/admin; nếu chưa thì `[]`, chỉ có `total`. Không bao giờ có email |
| `PUT /submissions/{id}/share` | chủ bài nộp | P2 | `{ shared: boolean }` (`shareSubmissionSchema`) → `{ shared }`. Bật chỉ cho bài nộp đã hoàn thành bài (approved, hoặc passed khi không cần review) loại PR/commit/link, nếu không thì 409; tắt lúc nào cũng được. Bài của người khác hoặc không có → 404. Gửi lại cùng giá trị thì không đổi gì; không đổi `updated_at` |
| `POST /mentorship/requests` | member | MVP | |
| `GET /reviews/queue?track=&mentee=` | mentor | MVP | cũ nhất trước, tối đa 200 dòng; `track` = slug, `mentee` = GitHub login (không phân biệt hoa thường); kèm `stats` (đang chờ, đã nhận, quá hạn, chờ lâu nhất, mentee không hoạt động ≥ 14 ngày) và `options` (track, mentee của mentor) |
| `GET /reviews/queue/count` | mentor | MVP | `{ unclaimed }`: số bài đang chờ mà chưa mentor nào nhận, mọi track. Số trên link "Review" ở thanh menu (learning-hub#97); một câu `count`, không trả dòng |
| `GET /reviews/submissions/{submissionId}` | mentor | MVP | trang review một bài nộp: bài nộp, các lần trước, đề bài, rubric và `exercise.mentorNotesMd` (ghi chú cho mentor, CONTENT-SPECIFICATION §3.10; `null` nếu bài không có). Đây là endpoint duy nhất trả ghi chú mentor |
| `POST /submissions/{id}/reviews` | mentor | MVP | mở review (409 nếu đã có) |
| `POST /reviews/{id}/comments` | reviewer | MVP | chưa làm (comment theo dòng code). Trao đổi sau review dùng `/reviews/{id}/messages` bên dưới |
| `POST /reviews/{id}/complete` | reviewer | MVP | `{outcome: approved\|changes_requested, summaryMd, rubricScores?, praised?}`; `praised: true` ("Khen bài này") chỉ đi với `approved` (422 nếu không) và lưu `reviews.praised_at` = lúc hoàn thành ([learning-hub#156](https://github.com/hcmute-dsc/learning-hub/issues/156)) |
| `PUT /reviews/{id}/praise` | mentor đã review bài đó, hoặc admin | MVP-Full | `{praised: boolean}` → `{praisedAt}` ([learning-hub#156](https://github.com/hcmute-dsc/learning-hub/issues/156)): khen hoặc bỏ khen một review `approved`. 403 với mentor khác và với bài của chính mình (kể cả admin), 409 khi review chưa `approved`. Khen lần hai giữ thời điểm cũ, không ghi gì. Bỏ khen luôn được; bản tin đã đăng không tự sửa. Ghi audit `review.praise` / `review.unpraise`. Thành viên thấy nhãn "Mentor khen" qua `CompletedReview.praisedAt` |
| `GET /reviews/{id}/thread` | thành viên nộp bài, mentor đã review, admin | MVP-Full | trao đổi sau review (learning-hub#41): tin nhắn cũ trước, lời cảm ơn, `canPost`/`canThank`/`canShowThanks`; 403 với người khác, kể cả mentor khác |
| `POST /reviews/{id}/messages` | như trên | MVP-Full | `{bodyMd}` 1–2000 ký tự; 409 khi review chưa xong hoặc đã đủ 100 tin |
| `POST /reviews/{id}/thanks` | thành viên nộp bài | MVP-Full | `{body}` 1–280 ký tự, một lần mỗi review (409 lần hai) |
| `PUT /reviews/{id}/thanks/visibility` | mentor đã review | MVP-Full | `{isPublic}`: hiện/ẩn lời cảm ơn trên hồ sơ; admin cũng không đổi được |
| `GET /members/{login}/thanks` | thành viên | MVP-Full | lời cảm ơn mentor đã cho hiện, mới nhất trước, tối đa 20 |
| `GET /mentor/mentees` | mentor | MVP | |
| `GET /exercises/{id}/peer-review` | đã đăng nhập | P2 | khung "Góp ý cho bạn khác" (learning-hub#142): `{completed, blocker, rubric, doneToday, dailyLimit, candidate}`; `candidate` là một bài nộp `awaiting_review` của người khác cùng bài, ít góp ý nhất rồi cũ nhất, bỏ bài mình đã góp ý; `null` khi không có; `blocker` khi chưa xong bài, không phải project hoặc hết lượt hôm nay |
| `POST /submissions/{id}/peer-reviews` | đã đăng nhập, đã có bài được duyệt của bài đó | P2 | `{notes: [{criterion, note ≤ 1000}], summary 1–2000}` (`peerReviewSchema`), `notes` đúng các dòng rubric theo thứ tự (sai → 422) → 201; bài của mình hoặc chưa xong bài → 403; bài không còn chờ review, đã góp ý, đủ 5 góp ý hôm nay → 409; báo chuông `peer_review` cho người nộp |
| `GET /submissions/{id}/peer-reviews` | người nộp, mentor, admin | P2 | góp ý cũ trước; `reviewer` chỉ có khi người xem là mentor/admin và không phải người nộp; người nộp không nhận góp ý đã ẩn; mỗi góp ý có `helpful`, `helpfulLocked`, `report {reason, reportedAt, open}`, `hidden`, `canReact`, `canModerate`; 403 với người khác |
| `PUT /peer-reviews/{id}/helpful` | người nộp bài | P2 | `{helpful}` (`peerHelpfulSchema`); gửi lại giá trị cũ không đổi gì; người khác → 403, góp ý đã ẩn → 404, đã báo cáo hoặc bỏ dấu đã tính (từ hôm trước) → 409 |
| `POST /peer-reviews/{id}/report` | người nộp bài | P2 | `{reason? ≤ 300}` (`peerReportSchema`) → 201; người khác → 403, đã ẩn → 404, đã báo cáo hoặc đang đánh dấu hữu ích → 409; audit `peer_review.report` |
| `PUT /peer-reviews/{id}/moderation` | mentor, admin | P2 | `{action}`: `hide`, `unhide` hoặc `dismiss` (`peerModerationSchema`); ẩn thì đóng báo cáo đang mở; trên bài của chính mình → 403; người khác vừa xử lý → 409; audit `peer_review.<action>` |
| `GET /peer-reviews/reports` | mentor, admin | P2 | báo cáo đang mở, cũ nhất trước, tối đa 50: `{peerReviewId, submissionId, exerciseTitle, reason, reportedAt}`; bỏ bài của chính người xem; hiện ở đầu `/review` |
| `GET /members/{login}/peer-review-stats` | thành viên | P2 | `{helpfulGiven}`: số góp ý chéo hữu ích, chỉ tính dấu từ trước hôm nay (giờ VN), bỏ góp ý đã ẩn; 404 như hồ sơ |
| `POST /admin/mentorship/{id}/assign` | admin | MVP | |
| `POST /admin/content/sync` | content_maintainer, admin | MVP | `{commitSha?}` → version `draft` + diff; 422 + danh sách lỗi (version `rejected`); không ghi catalog |
| `POST /admin/content/versions/{id}/publish` | admin | MVP | đọc lại tại commit SHA đã ghim, validate lại, ghi catalog trong 1 giao dịch; 422 nếu không còn hợp lệ |
| `GET /admin/overview` | admin | MVP-Full | chỉ số đếm: thành viên theo trạng thái, bản publish + số bản nháp, số bài chờ review + bài chờ lâu nhất, hoạt động 7 ngày (đăng nhập, bài nộp, dòng audit); không có tên hay email |
| `GET /admin/club-digest` | admin | MVP-Full | Bản tin tuần của CLB ([learning-hub#137](https://github.com/hcmute-dsc/learning-hub/issues/137)): `{ weekId, startsAt, endsAt, enabled, state: not_posted|posting|posted, postedAt, editable, updatedAt, note, hiddenUserIds, preview }`, luôn là tuần trước (thứ Hai → thứ Hai, giờ VN). `preview`: ai xong chặng/track (chỉ người bật bảng xếp hạng), tối đa 2 bài được mentor khen (review được bấm "Khen bài này", tính theo tuần của `reviews.praised_at`; khen sớm nhất trước, mỗi người một bài, chỉ người bật bảng xếp hạng; [learning-hub#153](https://github.com/hcmute-dsc/learning-hub/issues/153), [#156](https://github.com/hcmute-dsc/learning-hub/issues/156)), track sôi nổi nhất (đếm bài hoàn thành lần đầu; trên Discord không ghi số thành viên khi dưới 3), số review và mentor review nhiều nhất. `editable: false` khi bài đã lên Discord nhưng không lưu được message id |
| `POST /admin/club-digest/post` | admin | MVP-Full | `{ weekId, note ≤ 500, hiddenUserIds ≤ 200 }` → đăng một lần mỗi tuần, không tag ai, mọi chữ qua `escapeDiscord`. `weekId` là tuần admin đã xem trước: khác tuần hiện tại thì 409 với `errors[0].path = "weekId"`. 409 khác: chưa cấu hình webhook, không có gì để đăng, hoặc tuần đã đăng (tính cả khi đã lên Discord mà lưu message id lỗi); 502: Discord lỗi (dòng bị xoá, đăng lại được). Ghi audit `club_digest.post` (chỉ số người được nêu tên và số người ẩn) |
| `POST /admin/club-digest/update` | admin | MVP-Full | cùng body (cũng kiểm `weekId`) → tính lại rồi sửa chính tin cũ. 409 nếu chưa đăng, lệch tuần, hoặc không có message id; 404 nếu tin đã bị xoá trên Discord (dòng bị xoá, đăng lại được). Ghi audit `club_digest.update` |
| `GET /admin/reports` | admin | P2 | `?from=&to=` (ngày giờ VN, gồm cả hai đầu, mặc định thứ Hai tuần này → hôm nay, tối đa 366 ngày; sai → 422) `&track=&cohort=` (`cohort=-` = chưa gắn đợt). Tiến độ theo track + đợt (M1–M8 của TRIAL-P0) và bảng từng người học; người học = ghi danh, không phải admin/mentor; chỉ GitHub login, không email; tính trực tiếp, không lưu ([learning-hub#34](https://github.com/hcmute-dsc/learning-hub/issues/34)) |
| `GET /admin/reports/export` | admin | P2 | cùng tham số + `table=summary\|members`, `anonymize=true` (login → "Người học 001"); `text/csv` UTF-8 có BOM, ô chữ bắt đầu bằng `= + - @` (cả dạng full-width) được thêm `'` chống CSV injection; ghi audit `report.export` (bảng, bộ lọc, số dòng; không chép dữ liệu) |
| `POST /content-reports` | đã đăng nhập | MVP-Full | "Báo lỗi nội dung" ([learning-hub#121](https://github.com/hcmute-dsc/learning-hub/issues/121)): `{ target: {kind: lesson\|exercise, id} \| {kind: track_page, track, page: setup\|resources} \| {kind: glossary, track}, category, description ≤ 2000, quote? ≤ 500 }` → 201 `{ id }`. API tra track, tên và commit trong catalog (404 nếu bài không còn publish); tối đa 10 báo cáo/24 giờ/người (429; đếm và ghi dưới advisory lock nên gửi song song cũng không vượt). Schema `createContentReportSchema` |
| `GET /qa/questions?kind=lesson\|exercise&id=` | đã đăng nhập | P2 | "Hỏi đáp" ([learning-hub#139](https://github.com/hcmute-dsc/learning-hub/issues/139)): câu hỏi dưới bài (tối đa 100; câu hỏi đang mở chưa có trả lời lên trước, rồi mới nhất trước) kèm câu trả lời, `canModerate`, `spoilerHidden`. Dưới bài tập, `body` của câu trả lời là `null` với thành viên chưa hoàn thành bài, trừ câu trả lời của chính họ và câu trả lời cho câu hỏi họ đặt; thành viên không nhận bài đã ẩn. Tác giả chỉ có login, tên, avatar, nhãn Mentor; không email. 404 nếu bài không còn publish |
| `POST /qa/questions` | đã đăng nhập | P2 | `{ target: {kind, id}, title? ≤ 150, body ≤ 4000 }` → 201 `{ id }`; tối đa 20 câu hỏi + câu trả lời/24 giờ/người (429, đếm dưới advisory lock). Schema `createQuestionSchema` |
| `POST /qa/questions/{id}/answers` | đã đăng nhập | P2 | `{ body ≤ 4000 }` → 201 `{ id }`; câu hỏi đã ẩn → 404; cùng giới hạn 20/24 giờ; người khác trả lời thì chuông `qa_reply` cho người hỏi (event `qa.answer_posted`) |
| `PATCH /qa/questions/{id}` | đã đăng nhập | P2 | đúng một trường: `{resolved}` (người hỏi, mentor, admin; lặp lại → 409) hoặc `{hidden}` (mentor, admin; ghi audit `qa.hide`/`qa.unhide`) → 204 |
| `PATCH /qa/answers/{id}` | đã đăng nhập | P2 | `{helpful}` (người hỏi, mentor, admin) hoặc `{hidden}` (mentor, admin; ghi audit) → 204 |
| `POST /qa/questions/{id}/report`, `POST /qa/answers/{id}/report` | đã đăng nhập | P2 | `{ reason? ≤ 300 }` → 201 `{ id }`. Không báo cáo bài của mình (403), bài đã ẩn (404), câu trả lời còn bị che vì spoiler (403); lần hai → 409 (unique key). Audit `qa.report` không chép lý do. Thread (`GET /qa/questions`) có thêm `reportCount` (chỉ staff, số báo cáo đang mở) và `reportedByMe` |
| `GET /qa/staff` | mentor, admin | P2 | trang `/admin/qa`: `reported` (báo cáo đang mở ở mọi track, gom theo bài, cũ nhất trước, tối đa 200 báo cáo; người báo cáo, lý do, đoạn trích bài), `unanswered` (câu hỏi đang mở không có câu trả lời nào chưa ẩn, trong track mentor phụ trách; admin mọi track; bỏ bài đã gỡ; cũ nhất trước, tối đa 50), `scope` |
| `POST /qa/reports/dismiss` | mentor, admin | P2 | `{ post: question\|answer, id }` → 204: giữ bài, báo cáo đang mở thành `dismissed`; không còn báo cáo mở → 409. Ẩn bài bằng `PATCH … {hidden: true}` thì báo cáo thành `hidden`. Audit `qa.report_resolve` (`outcome`, số báo cáo) |
| `GET /members/{login}/qa-helper` | thành viên | P2 | `{ helpfulAnswers, helper }`: chỉ con số, không nội dung; câu trả lời đã ẩn hoặc dưới câu hỏi đã ẩn không tính. 404 như hồ sơ |
| `GET /content-reports?track=&status=` | mentor, admin | MVP-Full | danh sách mới nhất trước (tối đa 200), `counts` theo trạng thái, `options.tracks`, `canCreateIssues`; chỉ GitHub login của người báo, không email |
| `GET /content-reports/counts?track=` | mentor, admin | MVP-Full | số báo cáo theo trạng thái (trang thống kê track hiện số `open`) |
| `PATCH /content-reports/{id}` | mentor, admin | MVP-Full | `{status?, staffNote?, updatedAt}` (`updatedAt` = bản người sửa đã thấy); chuyển trạng thái sai, hoặc báo cáo đã bị người khác sửa → 409; đóng (`resolved`/`dismissed`) thì báo chuông cho người gửi; ghi audit `content_report.status` |
| `POST /content-reports/{id}/github-issue` | mentor, admin | MVP-Full | tạo issue trong repo của track (loại lỗi, mô tả, đoạn trích, link bài, commit; **không** có người báo). Mô tả (Markdown) và đoạn trích đều nằm trong fence `~` dài hơn mọi chuỗi `~` trong chữ (mô tả có info string `markdown`), nên GitHub không render gì của thành viên: không `@mention`, không liên kết `#123`, không HTML, kể cả qua entity như `&commat;` (learning-hub#125: lọc Markdown của GitHub bằng regex không an toàn). Issue có dòng dẫn tới trang Báo lỗi của Learning Hub (`/admin/content-reports?track=<slug>`, chỉ staff) để xem mô tả đã render qua port `IssueTracker`, bằng **GitHub App của org** (`GITHUB_APP_CLIENT_ID`, `GITHUB_APP_PRIVATE_KEY`; token cài đặt chỉ cho repo đó, quyền `issues: write`; thiếu cấu hình → 503, nút bị ẩn). Giữ chỗ trước khi gọi GitHub nên bấm hai lần chỉ có một issue (lần sau 409); đã có issue hoặc báo cáo đã đóng → 409; nội dung local → 422; ghi audit `content_report.issue` |
| `PUT /admin/users/{id}/roles` | admin | MVP | ghi audit |
| `GET /admin/cohorts` | admin | MVP-Full | `{ cohorts: [{ id, code, title, track, startsOn, endsOn, members, milestones }], tracks: [{ slug, title, modules }] }` |
| `POST /admin/cohorts` | admin | MVP-Full | `{ trackSlug, code, title, startsOn, endsOn, milestones: [{ moduleId, title, dueOn }] }` → 204; mã trùng → 409; ngày sai, chương không thuộc track hoặc lặp, hạn ngoài đợt → 422 (liệt kê từng lỗi); ghi audit `cohort.create` |
| `PUT /admin/cohorts/{id}` | admin | MVP-Full | như trên nhưng không có `trackSlug`, `code`; thay cả danh sách mốc; ghi audit `cohort.update` |
| `DELETE /admin/cohorts/{id}` | admin | MVP-Full | → 204; đã có người tham gia → 409; ghi audit `cohort.delete` |
| `GET /admin/mentors` | admin | MVP-Full | "Mentor" ([learning-hub#120](https://github.com/hcmute-dsc/learning-hub/issues/120)): `{ mentors: [{ mentor, tracks: [{slug, title, since, trainee, guide}], activeMentees }], tracks }` (`trainee`, `guide` từ learning-hub#143). Mentor = tài khoản `active` có vai trò `mentor`, kể cả chưa phụ trách track nào; `tracks` là các track đang hoạt động để chọn |
| `POST /admin/mentors/{mentorId}/tracks` | admin | MVP-Full | `{ trackSlug }` → 204. Track không có hoặc đã lưu trữ → 404; tài khoản không phải mentor đang hoạt động → 409; đã phụ trách track đó → 409; ghi audit `mentor.track_assign` |
| `DELETE /admin/mentors/{mentorId}/tracks/{slug}` | admin | MVP-Full | → 204, ghi `ended_at` (giữ lịch sử); không đang phụ trách → 404; ghi audit `mentor.track_end` |
| `DELETE /admin/mentors/{mentorId}/tracks/{slug}/trainee` | admin | P2 | Kết thúc "Mentor tập sự" ([learning-hub#143](https://github.com/hcmute-dsc/learning-hub/issues/143)) → 204; mentor vẫn phụ trách track. Không phải tập sự ở track đó → 404; admin khác vừa kết thúc → 204, không ghi đôi. Audit `mentor.trainee_end` |
| `GET /me/mentor-path` | đã đăng nhập | P2 | Thẻ "Lộ trình lên mentor" ([learning-hub#143](https://github.com/hcmute-dsc/learning-hub/issues/143)), chỉ dữ liệu của người gọi: `{ conditions: [{key, have, need, met}], tracks: [{slug, title, completedAt, state: not_eligible \| can_apply \| pending \| mentor, lastApplication}] }`; `tracks` = lộ trình đã hoàn thành còn hoạt động |
| `POST /me/mentor-applications` | đã đăng nhập | P2 | `{ trackSlug, motivation? }` (≤ 500 ký tự) → 204. Track không có/đã lưu trữ → 404; chưa đủ điều kiện, đang là mentor track đó, hoặc đã có đơn chờ → 409 |
| `GET /admin/mentors/applications` | admin | P2 | đơn đang chờ, cũ nhất trước, tối đa 100: `{ id, applicant, track, motivation, createdAt, helpfulAnswers, helpfulPeerReviews, guides }` (`guides` = mentor đang phụ trách track, bỏ chính người đăng ký) |
| `POST /admin/mentors/applications/{id}/approve` | admin | P2 | `{ trainee = true, guideMentorId = null }` → 204: cấp vai trò mentor nếu chưa có, giao track, tập sự kèm người hướng dẫn. Đơn đã xử lý (kể cả admin khác vừa bấm) → 409; người hướng dẫn không phụ trách track hoặc là chính người đăng ký → 409; track đã lưu trữ, tài khoản không hoạt động, đã phụ trách track → 409. Audit `role.set` (nếu cấp), `mentor.track_assign`, `mentor_application.approve`; chuông cho người đăng ký |
| `POST /admin/mentors/applications/{id}/reject` | admin | P2 | `{ note? }` (≤ 500 ký tự) → 204; đơn đã xử lý → 409. Audit `mentor_application.reject`; chuông cho người đăng ký (không chép ghi chú) |
| `GET /members/{login}/mentor-trainee` | đã đăng nhập | P2 | `{ tracks: [{slug, title, guide}] }`: track người đó đang là Mentor tập sự; rỗng thì hồ sơ không hiện nhãn. 404 như hồ sơ |
| `GET /admin/mentors/mentees?track=` | admin | MVP-Full | US-11: `{ track, maxMentees, mentors: [{ mentor, activeMentees, inTrack }], members: [{ member, mentor, since }] }`. `members` = thành viên active đã ghi danh track (không `dropped`), theo tên; `mentors` = mentor đang hoạt động, ai phụ trách track này đứng trước. Track không có hoặc đã lưu trữ → 404 |
| `PUT /admin/mentors/mentees/{menteeId}` | admin | MVP-Full | `{ trackSlug, mentorId \| null }` → 204. Gán, đổi (dòng cũ `ended`) hoặc bỏ (`null`); chọn lại đúng mentor đang có thì không đổi gì. 409 khi: tự làm mentor của mình, thành viên chưa ghi danh, người được chọn không phải mentor đang hoạt động, mentor đã đủ `MENTOR_MAX_MENTEES`. Ghi audit `mentor.assign` / `mentor.unassign` |
| `GET /tracks/{slug}/mentors` | đã đăng nhập | MVP-Full | mentor đang phụ trách track (`PersonRef[]`: id, githubLogin, displayName, avatarUrl), ai phụ trách lâu nhất đứng trước; không có email |
| `POST /admin/users/{id}/approve` | admin, mentor | MVP | `pending` → `active`, ghi audit |
| `GET /admin/approved-emails` | admin | MVP | danh sách email được duyệt; không mở cho vai trò khác |
| `PUT /admin/approved-emails` | admin | MVP | `{emails[], note?, mode: replace\|append}`; chuẩn hóa chữ thường, 1 giao dịch; audit chỉ ghi số lượng thêm/bớt |
| `POST /exercises/{id}/self-check` | member | MVP | `{completed:true}` cho bài `self_check` |
| `GET /admin/audit-logs` | admin | MVP | cursor |
| `POST /integrations/github/webhook` | chữ ký HMAC | MVP | không dùng session |
| `GET /certificates/{code}` | public | P2 | trang xác minh F19: tên lúc cấp, track, ngày, repo + commit, `status: valid\|revoked`; không email/id; 404 nếu mã sai định dạng hoặc không có |
| `GET /me/certificates` | member | P2 | mọi chứng nhận của mình (kể cả ẩn/thu hồi); cấp bù cho track đã hoàn thành trước đó |
| `PATCH /me/certificates/{code}` | member | P2 | `{hidden}`; mã của người khác → 404 |
| `GET /members/{login}/certificates` | đã đăng nhập | P2 | chứng nhận hiện trên hồ sơ (không ẩn, không thu hồi) |
| `GET /admin/certificates` | admin | P2 | 200 chứng nhận mới nhất, kèm login và lý do thu hồi |
| `POST /admin/certificates/{code}/revoke` | admin | P2 | `{reason}` 3–280 ký tự; 409 nếu đã thu hồi; ghi audit `certificate.revoke` |
| `GET /showcase?track=&cohort=&member=&certificate=` | đã đăng nhập | P2 | trang trưng bày ([learning-hub#140](https://github.com/hcmute-dsc/learning-hub/issues/140)): `{ filters, options: { tracks, cohorts }, entries }`, mới nhất trước (tối đa 200); chỉ track đang hoạt động và thành viên active; mỗi dự án có `canRemove` (chủ dự án hoặc admin). `cohort` = mã đợt hoặc `-` (không theo đợt), xét theo `enrollments.cohort` của chủ dự án **trong lộ trình của dự án**, cùng quy ước `cohortFilter` của báo cáo; `options.cohorts` = các đợt của track đang hoạt động (`{ code, title, trackSlug }`, mới nhất trước). `certificate` = mã chứng nhận: chỉ dự án của chủ chứng nhận trong lộ trình đó (chứng nhận không có hoặc đã thu hồi → rỗng), để trang chứng nhận công khai link tới dự án mà không lộ login. Luật lọc là pure function `showcaseEntryWhere`. Schema `showcaseQuerySchema` |
| `GET /showcase/capstones/{exerciseId}` | đã đăng nhập | P2 | `{ repoUrl, entry }` của chính người xem: `repoUrl` = link bài nộp đã duyệt mới nhất (null khi chưa duyệt), `entry` = dự án đã đăng hoặc null. Bài không phải capstone đang hoạt động → 404 |
| `PUT /showcase/capstones/{exerciseId}` | đã đăng nhập | P2 | `{ title 1–80, description 1–500, demoUrl? }` → `ShowcaseEntry`; đăng hoặc sửa dự án của chính mình. Chưa có bài nộp được duyệt → 409; link chỉ nhận `https://`. Schema `publishShowcaseSchema` |
| `DELETE /showcase/{id}` | đã đăng nhập | P2 | → 204; chủ dự án hoặc admin (người khác → 403); admin gỡ dự án của người khác thì ghi audit `showcase.remove` |
| `GET /me/achievements` | member | P2 | |
| `GET /me/weekly-goal` | member | MVP-Full | mục tiêu tuần (PRD §6.1): `target`, `done`, `chain`, tuần nghỉ phép sắp tới, `autoVacations`, `canTakeVacation {current,next}`; `{data:null}` khi tắt thành tích |
| `PUT /me/weekly-goal` | member | MVP-Full | `{target}` 1–20; áp dụng từ tuần này, không sửa tuần cũ; 403 khi tắt thành tích |
| `POST /me/weekly-goal/vacation` | member | MVP-Full | `{week: current\|next}`; 409 khi tháng của thứ Hai tuần đó đã dùng lượt (kể cả lượt hệ thống tự dùng) |
| `DELETE /me/weekly-goal/vacation/{weekStart}` | member | MVP-Full | huỷ tuần nghỉ chưa bắt đầu (trả lại lượt); 409 nếu tuần đã bắt đầu, 404 nếu không có |
| `GET /me/spaced-review` | member | P2 | buổi ôn hôm nay (tối đa 10 thẻ), tạo thẻ mới cần dùng; câu quiz không kèm đáp án ([learning-hub#141](https://github.com/hcmute-dsc/learning-hub/issues/141)) |
| `GET /me/spaced-review/summary` | member | P2 | `{enabled, dueCount}` cho widget bảng điều khiển; không ghi gì |
| `POST /me/spaced-review/cards/{id}/answer` | member | P2 | `{kind:'glossary', remembered}` hoặc `{kind:'quiz', answer}`; trả `{correct, nextDueOn, intervalDays, quiz?}`; thẻ của người khác → 404, sai loại → 422, chưa đến hạn hoặc đã trả lời → 409 |
| `GET/PUT /me/spaced-review/settings` | member | P2 | `{enabled}`, mặc định bật |
| `GET /me/notifications` | member | P2 | 20 mới nhất của mình + `unreadCount` |
| `GET /me/notifications/unread-count` | member | P2 | `{data:{count}}` cho chuông trên header |
| `POST /me/notifications/{id}/read` | member | P2 | 204; id không phải của mình → 404 |
| `POST /me/notifications/read-all` | member | P2 | 204 |
| `GET/PUT /me/notifications/settings` | member | P2 | `{emailDigest}`; trả thêm `emailAvailable` (server có SMTP), `hasEmail`; bật khi không có SMTP/email → 409 |
| `POST /notifications/unsubscribe` | công khai (token) | P2 | `{token}` từ link email → tắt email tóm tắt; 204 |
| `POST /me/push-subscriptions` | member | MVP-Full | `{endpoint, keys:{p256dh, auth}}`; upsert theo `endpoint`; 422 nếu host không thuộc danh sách push service |
| `DELETE /me/push-subscriptions/{id}` | member | MVP-Full | chỉ subscription của mình |
| `PATCH /me/settings` | member | MVP-Full | `{leaderboardOptIn}`, `{studyReminders}` (learning-hub#136) |
| `GET /leaderboard` | member | MVP-Full | `?term=&cohort=`; top 10 + dòng của người xem; chỉ người opt-in; từ view `v_leaderboard_term` |

Ví dụ:

```http
POST /api/v1/exercises/0192…/submissions
Idempotency-Key: 6f1c0f5e-…
Content-Type: application/json

{ "sourceType": "github_pr", "url": "https://github.com/linh/dsc-git-ex1/pull/1", "note": "Em đã thêm .gitignore" }
```
```http
HTTP/1.1 202 Accepted
{ "data": { "id": "0192…", "attempt": 2, "status": "submitted", "exerciseId": "0192…" } }
```

## 5. Sự kiện domain (tóm tắt)

| Event | Phát bởi | Người nghe |
| --- | --- | --- |
| `UserRegistered` | users | audit |
| `SubmissionCreated` | submissions | assessments (khởi tạo `test_run` `queued`) |
| `TestRunFinished` | assessments | submissions (cập nhật trạng thái) |
| `SubmissionAwaitingReview` | submissions | notifications (kênh mentor) |
| `ReviewCompleted` | reviews | submissions (→ `approved`/`changes_requested`), notifications (member), learning |
| `SubmissionPassed/Approved` | submissions | learning (hoàn thành exercise/enrollment) |
| `Enrolled`, `LessonCompleted`, `TrackCompleted` | learning | audit, notifications (sau này) |
| `MentorRequested/Assigned` | mentorship | notifications |
| `PeerReviewGiven` | peer-reviews | notifications (chuông `peer_review` cho người nộp, không nêu người góp ý) |
| `PeerReviewReported`, `PeerReviewModerated` | peer-reviews | audit (`peer_review.report`, `.hide`, `.unhide`, `.dismiss`; chỉ id) |
| `ContentVersionPublished` | content | notifications, audit |
| `RoleGranted/Revoked` | users | audit |

Event in-process, đồng bộ trong cùng request cho phần phải nhất quán (cập nhật trạng thái), bất đồng bộ (sau commit) cho phản ứng phụ (thông báo).

## 6. Kiểm thử

| Tầng | Công cụ | Phạm vi |
| --- | --- | --- |
| Unit | Jest | state machine, policy, validator, grading |
| Integration | Jest + Postgres container (testcontainers hoặc service CI) | repository + Prisma + ràng buộc DB |
| E2E | supertest | luồng nộp bài, webhook (có chữ ký), review |
| Contract | OpenAPI snapshot | CI fail nếu thay đổi phá vỡ chưa bump version |
| Boundary | eslint-plugin-boundaries | vòng phụ thuộc |
