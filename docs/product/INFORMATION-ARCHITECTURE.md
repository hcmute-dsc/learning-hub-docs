# INFORMATION-ARCHITECTURE — Kiến trúc thông tin

> Nhãn: **[MVP]**, **[P2]**. Route tương ứng ở FRONTEND-DESIGN §3.

## 1. Điều hướng chính

Thanh menu trên cùng (learning-hub#97) có ba phần, giống nhau trên mọi trang:

```
[logo HCMUTE DSC → trang chủ]   link chính (≤ 4)                 [🔔] [avatar ▾ menu tài khoản]
```

| Vị trí | Mục | Hiển thị cho |
| --- | --- | --- |
| Link chính | **Bảng điều khiển** · **Lộ trình** · **Xếp hạng** | member trở lên (khách: **Lộ trình** và **Bản đồ học**, hai mục công khai, cạnh nút **Đăng nhập**; learning-hub#165, #187) |
| Link chính thứ 4 | **Trưng bày** (`/showcase`, §12) | member không phải mentor/admin |
| Link chính thứ 4 | **Review** + số bài đang chờ chưa ai nhận (`GET /reviews/queue/count`) | mentor, admin (với họ **Trưng bày** nằm trong menu tài khoản, ngay dưới **Hồ sơ của tôi**) |
| Bên phải | 🔔 thông báo trong app | tài khoản `active` |
| Menu tài khoản (avatar) | tên, @login · **Bản đồ học** (`/roadmap`, learning-hub#187: thành viên đã đủ 4 link chính) · **Hồ sơ của tôi** · **Cài đặt** (theme, thông báo, bảng xếp hạng, Discord) · **Quản trị** · **Đăng xuất** | mọi người đã đăng nhập; **Quản trị** chỉ khi có ít nhất một tab quản trị (admin → Tổng quan, mentor → Thành viên, content_maintainer → Nội dung) |
| Footer | Site CLB, Đóng góp nội dung, GitHub | tất cả |

Quy tắc:

- Thanh chính tối đa **4 link**. Mục mới cho một vai trò hẹp đi vào menu tài khoản hoặc khu Quản trị, không thêm link lên thanh.
- **Điện thoại (< md, 768px)**: thanh chỉ còn logo, 🔔 và nút avatar (☰). Link chính nằm ở đầu menu tài khoản, nên không link nào bị mất.
- Menu tài khoản theo mẫu *menu button* của WAI-ARIA: Enter/Space/↓ mở và focus mục đầu, ↑ mở ở mục cuối, ↓/↑/Home/End di chuyển, Esc đóng và trả focus về nút, Tab hoặc bấm ra ngoài thì đóng.
- **Tab quản trị** (§9) là hàng tab riêng trong khu `/admin`. Trên điện thoại hàng tab cuộn ngang, không có thanh cuộn, mép mờ để báo còn tab, tab đang mở tự cuộn vào giữa.
- Ẩn một link chỉ để gọn; trang và API vẫn tự kiểm tra vai trò.
- Quy tắc vai trò nằm ở `apps/web/src/components/site/nav.ts` (có test).

## 2. Sitemap

**Trang công khai** (learning-hub#165): khách chưa đăng nhập xem được `/`, `/tracks`, `/tracks/<slug>` (tổng quan, "Bạn sẽ học được gì", mục lục chương và bài, mentor), `/tracks/<slug>/setup`, `/resources`, `/glossary` và `/contribute`, giống trang khóa học của Udemy hay Coursera. Tài khoản `pending` cũng thấy giao diện khách. Nội dung bài học, bài tập và mọi trang khác vẫn cần đăng nhập.

- Nút **"Đăng nhập để học"** trên trang lộ trình dẫn tới `/login?next=/tracks/<slug>` (giữ cả `?cohort=` nếu có). Mở một trang cần đăng nhập (ví dụ `/lessons/<id>`) thì được chuyển sang `/login?next=<trang đó>`. Đăng nhập GitHub xong thì quay về đúng trang.
- Cho máy tìm kiếm: `/sitemap.xml` chỉ liệt kê trang công khai. `/robots.txt` chặn các trang cần đăng nhập. Mỗi trang công khai có description, canonical, Open Graph và Twitter card; trang lộ trình có JSON-LD `Course` (`apps/web/src/lib/seo.ts`).

```mermaid
flowchart TD
  Home[" Landing"]
  Login["login"]
  Pending["pending"]
  Dash["dashboard"]
  Tracks["tracks"]
  Track["tracks/slug"]
  TrackDocs["tracks/slug/setup, resources"]
  TrackStats["tracks/slug/stats"]
  Module["tracks/slug/module"]
  Lesson["lessons/id"]
  Exercise["exercises/id"]
  Sub["submissions/id"]
  MySubs["me/submissions"]
  MyMentor["me/mentorship"]
  Profile["me/profile"]
  Settings["me/settings"]
  SpacedReview["spaced-review"]
  Leader["leaderboard"]
  Showcase["showcase"]
  Cert["certificates/code"]
  Review["review"]
  ReviewOne["review/submissionId"]
  Mentees["mentor/mentees"]
  AdminUsers["admin/users"]
  AdminMentor["admin/mentorship"]
  AdminContent["admin/content"]
  AdminVer["admin/content/versions/id"]
  AdminAudit["admin/audit"]
  AdminReportsContent["admin/content-reports"]
  AdminQa["admin/qa"]
  Contribute["contribute"]
  Home --> Login --> Pending
  Login --> Dash
  Dash --> Tracks --> Track --> Module --> Lesson
  Track --> TrackDocs
  Track --> TrackStats
  Dash --> TrackDocs
  Module --> Exercise --> Sub
  Dash --> MySubs
  Dash --> MyMentor
  Dash --> Profile --> Settings
  Dash --> Leader
  Dash --> Showcase
  Exercise --> Showcase
  Profile --> Showcase
  Cert --> Showcase
  Dash --> SpacedReview
  Dash --> Review --> ReviewOne
  Review --> Mentees
  Dash --> AdminUsers
  Dash --> AdminMentor
  Dash --> AdminContent --> AdminVer
  Dash --> AdminAudit
  Dash --> AdminReportsContent
  Dash --> AdminQa
  Dash --> Contribute
```

## 3. Dashboard (member)

Khối theo thứ tự ưu tiên:
1. **Tiếp tục học** — một thẻ lớn: bài kế tiếp (lesson/exercise) của track gần nhất. [MVP]
   Trước thẻ này: **Cài đặt cho <track>** khi track vừa enroll có trang "Cài đặt" và thành viên chưa xong mục nào của track (learning-hub#44). [MVP-Full]
2. **Việc cần làm** — bài `changes_requested` cần sửa, bài đang `testing`, yêu cầu mentor đang chờ. [MVP]
3. **Lộ trình của tôi** — danh sách track đã enroll với vòng tiến độ, nhãn đợi (`cohort`). [MVP]
4. **Mentor của tôi** — tên, nút nhắn (liên kết Discord), bài đang chờ review. [MVP]
5. **Gợi ý** — track liên quan chưa enroll. [P2]
6. **Huy hiệu & streak** (tuỳ chọn, tắt được). [P2]
   Phía trên: **Mục tiêu tuần** — vòng tiến độ của tuần (giờ VN, từ thứ Hai), số tuần liên tiếp đạt mục tiêu, ô đổi mục tiêu và nút "Nghỉ tuần này / tuần sau"; ẩn cùng công tắc với huy hiệu (PRD §6.1, learning-hub#135). [MVP-Full]
7. **Ôn tập 5 phút** — số thẻ cần ôn hôm nay và nút "Bắt đầu ôn" tới `/spaced-review`; tắt được ở Cài đặt ([learning-hub#141](https://github.com/hcmute-dsc/learning-hub/issues/141)). Trang ôn hiện tối đa 10 thẻ, từng thẻ một: thuật ngữ (nghĩ nghĩa, bấm "Xem nghĩa", tự chấm "Nhớ" / "Quên") hoặc câu quiz cũ (server chấm, hiện đáp án và giải thích); sau mỗi thẻ ghi ngày ôn lại (1, 3, 7, 21 ngày; quên thì ngày mai). Không tính vào bảng xếp hạng. [P2]

Dashboard mentor (trong `/review` + `/mentor/mentees`): số bài chờ, bài chờ lâu nhất, mentee có hoạt động gần đây/không hoạt động ≥ 14 ngày. [MVP]
`/review` lọc theo track và mentee qua URL (`?track=&mentee=`, giữ khi tải lại); ô lọc mentee và số "mentee không hoạt động" chỉ hiện khi mentor có mentee `active` trong `mentor_assignments` (E8). "Không hoạt động" = không nộp bài, không có tiến độ bài học trong 14 ngày, tính từ ngày bắt đầu kèm cặp.
Dashboard admin (`/admin`): số thành viên `pending`, số track published, version draft chờ publish, hàng đợi review quá hạn, số test_run lỗi 7 ngày. [MVP-Full]

## 4. Cấu trúc Learning Path (Track)

```
Track  (catalog card: tiêu đề, level, giờ ước tính, tags, số bài, người đóng góp)
 └─ Trang Track
     • Tab: Tổng quan · Cài đặt · Tài liệu thêm · Từ vựng · Thống kê (mỗi tab chỉ có khi track có docs/setup.md, docs/resources.md, glossary.yaml; Thống kê chỉ cho admin và mentor)
     • Giới thiệu + "Sau khi học bạn có thể…" (outcomes)
     • Điều kiện tiên quyết (track khuyến nghị)
     • Lộ trình: danh sách Module (có % tiến độ)
     • Người duy trì / tác giả, giấy phép, Cập nhật lần cuối (sha)
     • CTA: Bắt đầu / Tiếp tục
```

## 5. Course & lesson

```
Module
 ├─ Lesson 1 … n   (đọc)
 └─ Exercise 1 … n (làm)
```
Trang **Lesson** gồm: breadcrumb (Track › Module › Lesson), mục tiêu bài, nội dung Markdown (lần đầu mỗi từ mới có gạch chân chấm và chú thích), hộp "Từ mới trong bài" thu gọn ở cuối nội dung (khi bài có `terms:`, CONTENT-SPECIFICATION §3.1c), mục lục (desktop), khối "Bài tập liên quan", điều hướng Trước/Sau, nút **Đánh dấu đã học**, nút **Báo lỗi nội dung** (hộp thoại ghi rõ bài/trang và lộ trình đang báo; loại lỗi là các nút chọn có icon (radio, dùng phím mũi tên); mô tả viết Markdown với tab Viết / Xem trước, nút chèn khối code và mẫu "Sai: … / Nên là: …"; đoạn trích (font code) lấy từ chữ đang bôi đen; `Ctrl/⌘+Enter` để gửi; cũng có trên trang bài tập, Từ vựng, Cài đặt / Tài liệu thêm; tối đa 10 lần/24 giờ, learning-hub#121, [#125](https://github.com/hcmute-dsc/learning-hub/issues/125)), mục **Hỏi đáp** ở cuối trang [P2] (cũng có trên trang bài tập; đặt câu hỏi, trả lời, viết Markdown với cùng bộ render an toàn như báo lỗi nội dung; câu hỏi chưa ai trả lời lên trước; người hỏi, mentor và admin đánh dấu "đã giải quyết" và câu trả lời "hữu ích"; mentor và admin ẩn bài vi phạm; dưới bài tập, câu trả lời bị che cho đến khi người xem làm xong bài, trừ người đặt câu hỏi đó; tối đa 20 bài/24 giờ; nút "Báo cáo" (lý do ngắn, không bắt buộc) dưới bài của người khác, đã báo thì hiện "Đã báo cáo"; mentor và admin thấy nhãn "⚠ Bị báo cáo (N)" cạnh nút Ẩn, dẫn tới `/admin/qa`; [learning-hub#139](https://github.com/hcmute-dsc/learning-hub/issues/139)), liên kết "Sửa trên GitHub" [P2] (chỉ admin, mentor và content_maintainer thấy, cả trên trang Từ vựng và Cài đặt / Tài liệu thêm; thành viên dùng nút "Báo lỗi nội dung", [learning-hub#122](https://github.com/hcmute-dsc/learning-hub/issues/122)), dấu thời gian cập nhật.
Trang **Module**: danh sách xen kẽ lesson/exercise theo thứ tự đề xuất, trạng thái từng mục (khóa/chưa/đang/xong).

## 6. Trải nghiệm bài tập (Exercise)

Bố cục hai cột (desktop):
- **Trái:** đề bài (`statement.md`), ví dụ, tiêu chí hoàn thành, hint [P2].
- **Phải:** khung hành động theo `type`:
  - `code`: bước 1 "Tạo repo của track từ template" (nút, chỉ hiện nếu bạn chưa có repo cho track này), bước 2 "Làm bài trong thư mục `<starterPath>` và mở PR", bước 3 "Dán URL PR" → Nộp.
  - `quiz`: câu hỏi, nút Kiểm tra, kết quả + giải thích ngay.
  - `self_check`: checklist + đáp án gập + "Tôi đã hoàn thành".
  - `project`: yêu cầu + rubric + dán URL repo/PR.
- Header: tiêu đề, độ khó, thời lượng, trạng thái (`ExerciseState`), prerequisite chưa đạt (nếu khóa).
- `project` [P2, learning-hub#142]: dưới lịch sử nộp bài có khung **Góp ý cho bạn khác**, chỉ hiện khi bạn đã có bài được duyệt: một bài của bạn khác đang chờ mentor (link bài, ghi chú), form góp ý theo từng dòng rubric (không bắt buộc) và nhận xét chung, số góp ý hôm nay (tối đa 5). Mỗi lần nộp trong **Lịch sử** có khối **Góp ý chéo** ("Một bạn cùng học", chỉ để tham khảo); trang `/review/[submissionId]` của mentor hiện cùng khối đó kèm tên người góp ý.

- Bài **capstone** (dự án cuối khóa, `capstone: true`) [P2, [learning-hub#140](https://github.com/hcmute-dsc/learning-hub/issues/140)]: dưới khung góp ý có khung **Trang trưng bày dự án**. Trước khi mentor duyệt: một dòng giải thích và link tới `/showcase`. Sau khi duyệt: link mã nguồn (bài nộp đã duyệt, chỉ xem, không sửa được), form **Tên dự án** (≤ 80 ký tự), **Giới thiệu ngắn** (≤ 500 ký tự), **Link demo** (`https://`, không bắt buộc), nút **Đăng lên trang trưng bày** / **Lưu thay đổi**, và **Gỡ dự án xuống** khi đã đăng.

## 7. Trải nghiệm bài nộp (Submission)

`/submissions/[id]`: tiêu đề bài + lần thử (#attempt); **trạng thái dạng dòng thời gian** (Đã nộp → Đang chạy test → Kết quả → Chờ review → Duyệt/Cần sửa); khối **Kết quả test** (pass/fail, số test, thời lượng, tóm tắt, link log GitHub); khối **Review** (nhận xét tổng, các comment theo file/dòng); **Lịch sử các lần nộp** (so sánh trạng thái); nút "Nộp lại", "Chạy lại test", "Nhờ mentor review".

## 8. Mentor dashboard

- **Hàng đợi** (`/review`): bảng/thẻ; cột: mentee, bài, track, nộp lúc, thời gian chờ, kết quả test; lọc (mentee của tôi / toàn track / chưa ai nhận); nút "Nhận review".
- **Màn hình review**: 2 cột — trái: liên kết/diff PR + kết quả test + lịch sử lần nộp; phải: form review (comment theo dòng, nhận xét tổng, chọn `approved`/`changes_requested`).
- **Mentee của tôi** (`/mentor/mentees`): danh sách, tiến độ từng track, hoạt động gần nhất, ghi chú riêng của mentor [P2].
- **Yêu cầu mentoring**: danh sách `requested` để nhận/từ chối.
- **Mentor phụ trách** (trang Track) [MVP-Full]: khối liệt kê mentor admin giao cho track (ảnh, tên, @login, link `/u/<login>`), nằm trên "Nội dung lộ trình"; ẩn khi chưa có ai ([learning-hub#120](https://github.com/hcmute-dsc/learning-hub/issues/120)).
- **Đợt học** (`/tracks/<slug>/cohort`) [MVP-Full] ([learning-hub#134](https://github.com/hcmute-dsc/learning-hub/issues/134)): tên đợt, ngày, "Tuần X/Y", số người học; tiến độ của mình ("Đi trước", "Đúng hạn", "Chậm N mốc"); từng mốc có hạn, chương, thanh % người trong đợt đã đạt và dấu "Bạn đã xong". Không hiện tên ai. Mentor/admin mở đợt bất kỳ bằng `?code=`. Link mời `/tracks/<slug>?cohort=<code>` hiện banner "Tham gia đợt …" trên trang track (đã ở trong đợt hoặc đợt đã kết thúc thì báo như vậy). Thành viên trong đợt thấy chip "Đợt … · Tuần X/Y · mốc tới: …" trên trang track và Bảng điều khiển, bấm vào là tới trang đợt.
- **Thống kê track** (`/tracks/<slug>/stats`) [P2]: admin và mọi mentor xem được mọi track (giống hàng đợi review); người khác không thấy tab, mở link thì thấy thông báo không có quyền. Bố cục ([learning-hub#126](https://github.com/hcmute-dsc/learning-hub/issues/126)): màn hình đầu đọc được ngay số liệu chính, biểu đồ tuần và phễu chương; desktop hai cột, mobile một cột; màu theo theme sáng/tối. Gồm: chọn khoảng thời gian 7 / 14 / 30 / 90 ngày (`?days=`, mặc định 14); chọn đợt học (`?cohort=`, mặc định "Tất cả", có mục "Chưa gắn đợt"; chỉ hiện khi track có đợt) để mọi số liệu chỉ tính người học của đợt đó ([learning-hub#152](https://github.com/hcmute-dsc/learning-hub/issues/152)); 5 thẻ số liệu tính tới lúc xem trang (ghi danh, đang học, hoàn thành %, bài chờ review lúc xem, review trung vị) có mức tăng/giảm so với kỳ trước cùng độ dài (mũi tên + dấu, xanh = tốt, đỏ = xấu; bài chờ review không so sánh); biểu đồ cột 12 tuần (ghi danh và đang học; trục, lưới, chú thích, tooltip khi rê chuột hoặc focus bàn phím, bảng ẩn cho trình đọc màn hình; tuần từ thứ Hai, giờ VN); phễu theo chương (thanh = số ghi danh, đậm = xong cả chương, nhạt = đã bắt đầu; đánh dấu chương mất nhiều người nhất, tính bằng số người bắt đầu chương so với chương ngay trước); phân bố tiến độ (0–25–50–75–100%); chờ review lâu nhất; chi tiết từng bài gom theo chương, thu gọn mặc định, mỗi bài có số người xong, % so với bài cùng loại ngay trước trong chương (bài học so với bài học, bài tập so với bài tập, vì đánh dấu đã đọc bài học là tùy ý; nhiều hơn bài trước thì ghi "tăng"), thanh nhỏ và nhãn "Rời đi nhiều" khi mất trên 30% người so với bài trước (bài trước có ít nhất 3 người); bài tập khó (nộp lần đầu chưa đạt), học viên không hoạt động ≥ 7 ngày hoặc chưa từng hoạt động sau 7 ngày ghi danh (link `/u/<login>`) để mentor hỏi thăm. Chưa có ai ghi danh: một thẻ hướng dẫn (gửi link trang track cho thành viên HCMUTE DSC, họ đăng nhập GitHub rồi bấm "Bắt đầu học") thay cho các biểu đồ toàn số 0. Admin có link chéo với `/admin/reports?track=…` cùng khoảng ngày và cùng đợt; dòng "Báo lỗi nội dung đang mở: N" dẫn tới `/admin/content-reports?track=…&status=open` (learning-hub#121). Đã làm ([learning-hub#118](https://github.com/hcmute-dsc/learning-hub/issues/118))

## 9. Admin dashboard

| Khu | Trang | Chức năng |
| --- | --- | --- |
| Tổng quan | `/admin` | chỉ admin: số thành viên (active/pending/suspended), bản publish và bản nháp chờ, bài chờ review và bài chờ lâu nhất, hoạt động 7 ngày; mỗi ô mở tab chi tiết. Vai trò khác vào thẳng tab đầu tiên được mở |
| Người dùng | `/admin/users` | duyệt `pending`, gán vai trò, tạm khóa |
| Email được duyệt | `/admin/approved-emails` | dán/thay danh sách email thành viên (chỉ admin) |
| Mentor [MVP-Full] | `/admin/mentors` | chỉ admin: mọi mentor đang hoạt động (ảnh, tên, link hồ sơ), track phụ trách (chip, nút × để bỏ, ô chọn + nút "Thêm" để giao track), số mentee đang kèm. Bỏ giao giữ lịch sử, mỗi lần giao/bỏ ghi nhật ký ([learning-hub#120](https://github.com/hcmute-dsc/learning-hub/issues/120)). Mục "Mentee theo track" (US-11): chọn track bằng chip (`?track=`, mặc định track đầu tiên); bảng thành viên đã ghi danh gồm tên kèm link hồ sơ, ô chọn mentor có nút "Lưu" và ngày bắt đầu; trong ô chọn, mentor phụ trách track đứng trước, mỗi mentor ghi "n/max mentee", mentor đã đủ thì không chọn được cho thành viên mới; đầu bảng có dòng tóm tắt số thành viên đã có mentor. Đầu trang là mục **"Đơn đăng ký làm mentor"** (learning-hub#143, §13): mỗi đơn có người đăng ký, lộ trình, ngày gửi, số câu trả lời và góp ý chéo hữu ích, động lực; khối **Duyệt** (ô "Mentor tập sự trong kỳ đầu" bật sẵn, ô chọn mentor hướng dẫn trong các mentor của track) và khối **Từ chối** (góp ý không bắt buộc). Trong bảng mentor, track của mentor tập sự có chip "tập sự · kết thúc" (hỏi lại trước khi kết thúc). |
| Nội dung | `/admin/content` | danh sách version (draft/published), nút Sync, xem diff & lỗi validate, Publish/Reject |
| Nhật ký | `/admin/audit` | tìm theo người/hành động/thời gian |
| Đợt học [MVP-Full] | `/admin/cohorts` | chỉ admin: danh sách đợt (tên, track, mã, ngày, số người, số mốc) với nút "Chép link mời", "Sửa", "Xoá" (chỉ khi chưa ai tham gia); form tạo đợt: track, mã, tên, ngày bắt đầu/kết thúc, mốc (chương + tên + hạn), nút "Chia đều các chương theo tuần" (hạn vào Chủ nhật). Mỗi lần tạo/sửa/xoá ghi nhật ký |
| Báo cáo [P2] | `/admin/reports` | chỉ admin: khoảng ngày (nút nhanh Tuần này / Tuần trước / 30 ngày qua / Tháng này), lọc track và đợt; số tổng M1–M8 (TRIAL-P0 §4.1), bảng theo track + đợt, bảng từng người học (GitHub login, không email); tải CSV tổng hợp hoặc từng người, có tùy chọn ẩn danh; mỗi lần tải ghi Nhật ký. Đã làm ([learning-hub#34](https://github.com/hcmute-dsc/learning-hub/issues/34)) |
| Báo lỗi [MVP-Full] | `/admin/content-reports` | admin và mọi mentor: báo lỗi nội dung thành viên gửi, lọc theo lộ trình và trạng thái (Mới / Đang xử lý / Đã sửa / Không sửa, kèm số lượng); mỗi báo cáo: loại lỗi, bài (link), mô tả (Markdown, cùng bộ render với bản xem trước: HTML hiện thành chữ, ảnh hiện thành link chứ không tải, link `nofollow`; learning-hub#125), đoạn trích, @login người báo, commit; đổi trạng thái, ghi chú chỉ staff thấy, nút "Tạo issue trên GitHub" (issue không ghi người báo). Đóng báo cáo thì người báo nhận thông báo chuông ([learning-hub#121](https://github.com/hcmute-dsc/learning-hub/issues/121)) |
| Hỏi đáp [P2] | `/admin/qa` | admin và mọi mentor ([learning-hub#139](https://github.com/hcmute-dsc/learning-hub/issues/139)): **Bị báo cáo** — bài thành viên báo cáo ở mọi lộ trình, gom theo bài (lộ trình › bài, tác giả, đoạn trích, từng người báo cáo + lý do), nút "Ẩn câu hỏi/câu trả lời" và "Bỏ qua báo cáo (giữ bài)"; **Chưa có trả lời** — câu hỏi đang mở chưa có câu trả lời nào (bài ẩn không tính) trong lộ trình mentor phụ trách (admin: mọi lộ trình), chờ lâu nhất ở trên, link tới câu hỏi để trả lời ngay trên trang bài. Mentor chưa phụ trách lộ trình nào thấy lời nhắc thay cho danh sách. Đặt cạnh "Báo lỗi" vì mentor đã xử lý việc thành viên gửi lên ở đây |

## 10. Trang đóng góp `/contribute` [MVP đơn giản]

Giải thích 5 bước đóng góp nội dung, liên kết tới `learning-hub-content`, hướng dẫn validate cục bộ, danh sách việc "good first content" (do maintainer gắn nhãn).

## 11. Bảng xếp hạng & cài đặt thông báo [MVP-Full]

**Bảng xếp hạng** (`/leaderboard`, DECISIONS ADR-08): bộ chọn kỳ/đợt (mặc định kỳ hiện tại) · bảng **top 10** (hạng, tên hiển thị, avatar, số bài hoàn thành có trọng số) · dòng **"Hạng của bạn"** · ghi chú cách tính (chỉ người đã opt-in, `self_check` trọng số thấp hơn, không tính tốc độ, reset mỗi kỳ). Người chưa opt-in thấy lời mời bật tại cài đặt. Không có xếp hạng toàn thời gian.

**Cài đặt** (`/me/settings`):
- **Thông báo:** công tắc Web Push cho thiết bị hiện tại; danh sách thiết bị đã bật (tên trình duyệt, lần dùng cuối, nút gỡ); sự kiện nhận: bài được review, yêu cầu review mới (mentor), track mới publish; hướng dẫn iOS "Thêm vào Màn hình chính". Discord vẫn là kênh thứ hai.
- **Bảng xếp hạng:** "Hiện tôi trên bảng xếp hạng" (mặc định tắt).
- **Nhắc học lại** (learning-hub#136): công tắc trong phần Thông báo, mặc định bật; 5 ngày không học thì chuông nhắc bài tiếp theo.
- **Ôn tập 5 phút** (`#spaced-review`): "Hiện Ôn tập 5 phút" (mặc định bật). Tắt thì widget biến mất khỏi bảng điều khiển, lịch ôn vẫn giữ (learning-hub#141).

## 12. Trang trưng bày dự án `/showcase` [P2]

Dự án cuối khóa thành viên tự đăng sau khi mentor duyệt ([learning-hub#140](https://github.com/hcmute-dsc/learning-hub/issues/140)). Chỉ thành viên đã đăng nhập xem được (giống API).

- **Đầu trang:** "🎨 Trưng bày dự án", một dòng giải thích cách đăng (ở trang bài capstone, §6).
- **Bộ lọc** (nằm trong URL nên chia sẻ được): **Lộ trình** (`?track=`) và **Đợt học** (`?cohort=`: mã đợt, hoặc `-` = "Tự học (không theo đợt)"). Chưa chọn lộ trình thì menu đợt liệt kê mọi đợt kèm tên lộ trình; chọn một đợt thì tự chọn lộ trình của đợt đó; đổi lộ trình thì bỏ đợt không thuộc lộ trình mới. `?member=<login>` chỉ hiện dự án của một người, có dòng "Xem dự án của mọi người" để bỏ lọc.
- **Thẻ dự án** (lưới 1 / 2 / 3 cột theo màn hình), mới nhất trước: lộ trình, tên dự án, avatar + tên thành viên (link `/u/<login>`), ngày đăng, giới thiệu, link mã nguồn và link demo (mở tab mới). Chủ dự án và admin thấy nút **Gỡ khỏi trang trưng bày** (hỏi lại trước khi gỡ).
- **Trống:** "Chưa có dự án nào…" (hoặc "…khớp bộ lọc này").
- **Link tới trang:** thanh menu (§1), khung capstone ở trang bài tập (§6), mục **Dự án trưng bày** ở hồ sơ `/u/<login>` (thẻ dự án + "Xem ở trang trưng bày"), và dòng "Xem dự án cuối khóa trên trang trưng bày" ở trang chứng nhận khi người xem đã đăng nhập, chứng nhận còn hiệu lực và chủ chứng nhận có dự án trong lộ trình đó.
- **Chưa làm** (phần sau của #140): ảnh chụp dự án, bình chọn "dự án được yêu thích".

## 13. Lộ trình lên mentor [P2]

[learning-hub#143](https://github.com/hcmute-dsc/learning-hub/issues/143). Chọn chỗ ít xâm phạm nhất: không thêm trang, không thêm thẻ dashboard.

- **Thẻ "Lộ trình lên mentor"** (`#mentor-path`) trên hồ sơ `/u/<login>`, **chỉ khi người xem là chủ hồ sơ** (API cũng chỉ trả dữ liệu của người gọi). Gồm: dòng "Chỉ bạn thấy phần này"; 3 điều kiện có ✅/⬜ và tiến độ ("Có 2/3 câu trả lời Hỏi đáp được đánh dấu hữu ích", "Có 1/2 góp ý chéo…", "Hoàn thành lộ trình…"); mỗi lộ trình đã hoàn thành một dòng: nút **"Đăng ký làm mentor"** khi đủ điều kiện (bấm thì mở ô "Vì sao bạn muốn làm mentor …?", không bắt buộc, đếm ký tự /500, nút "Gửi đơn" và "Huỷ"), hoặc "Đơn đăng ký đang chờ admin duyệt", "Bạn đang là mentor của lộ trình này", "Hoàn thành các điều kiện trên để đăng ký". Sau lần bị từ chối: "Đơn trước chưa được duyệt. Bạn có thể đăng ký lại" và khung "Góp ý của admin: …". Chưa xong lộ trình nào: dòng hướng dẫn kèm link "Xem lộ trình".
- **Nhãn "Mentor tập sự"** cạnh vai trò trên hồ sơ (mọi người đã đăng nhập thấy): "🎓 Mentor tập sự · <track> (hướng dẫn: <tên>)", mất khi admin kết thúc tập sự.
- **Chuông** `mentor_application`: duyệt → "Bạn đã là mentor của …" (link hàng đợi review, link phụ hồ sơ mentor hướng dẫn); từ chối → link tới thẻ trên hồ sơ.
- **Admin:** mục "Đơn đăng ký làm mentor" ở `/admin/mentors` (§9).
