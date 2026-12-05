# CONTENT-SPECIFICATION — Quản lý nội dung bằng Git

> Nội dung học nằm trong **mỗi track một repo** `learning-hub-track-<slug>`, **tách khỏi mã nguồn ứng dụng**; repo `learning-hub-content` là **registry** ghi commit được publish của từng track (DECISIONS ADR-10). Git là nguồn sự thật; PostgreSQL giữ bản sao có chỉ mục (DECISIONS ADR-05). Mọi bản publish truy vết được tới **commit SHA**.

## 1. Cấu trúc repo

Có hai loại repo:

**Repo track** `learning-hub-track-<slug>` (tạo từ template `learning-hub-track-template`). Chứa **đúng một** thư mục `tracks/<slug>/`, với `<slug>` trùng `slug` trong `track.yaml` và trong registry:

```
learning-hub-track-sql-30-days/
  README.md  CONTRIBUTING.md  AGENTS.md  CODEOWNERS  LICENSE
  .github/workflows/validate.yml      # gọi workflow dùng chung trong learning-hub
  tracks/
    sql-30-days/
      track.yaml
      modules/…                       # như cây bên dưới
```

**Registry** `learning-hub-content`:

```
learning-hub-content/
  README.md  CONTRIBUTING.md  CODEOWNERS
  tracks.yaml                         # danh sách track: slug, repo, commit
  roadmap.yaml                        # bản đồ học: nhánh, ô, quan hệ giữa các track (§3.11)
  .github/workflows/validate.yml      # tải mọi track ở commit đã ghim, validate cùng nhau
```

```yaml
# tracks.yaml
tracks:
  - slug: sql-30-days
    repo: hcmute-dsc/learning-hub-track-sql-30-days
    commit: 0123456789abcdef0123456789abcdef01234567   # 40 ký tự hex, không dùng tên nhánh
```

Cây thư mục của một track (giống nhau ở mọi repo track; trước ADR-10 cả cây này nằm trong `learning-hub-content`):

```
learning-hub-track-<slug>/
  README.md  CONTRIBUTING.md  CODEOWNERS  LICENSE
  schema/                       # (tuỳ chọn, tương lai) JSON Schema sinh từ Zod để editor gợi ý; nguồn chuẩn là Zod trong @hub/content (§4)
    track.schema.json  module.schema.json  lesson.schema.json  exercise.schema.json
  tracks/
    sql-30-days/
      track.yaml
      docs/                             # (tuỳ chọn) trang cấp track, §3.1b
        setup.md                        # trang "Cài đặt"
        resources.md                    # trang "Tài liệu thêm"
      glossary.yaml                     # (tuỳ chọn) từ vựng của track, §3.1c
      docker-compose.yml, setup/        # (tuỳ chọn) file người học tải ở tab Chuẩn bị máy (`downloads`), §3.1d
      modules/
        01-foundations/
          module.yaml
          lessons/
            01-intro-to-sql.md            # front-matter + Markdown
            03-select-where.md
          exercises/
            select-where-basic/
              exercise.yaml               # metadata + spec
              statement.md                # đề bài
              hints/                      # P2
                01.md
              mentor-notes.md             # tuỳ chọn: ghi chú cho mentor khi review — CÔNG KHAI, xem §3.10
              assets/                     # ảnh, dữ liệu mẫu nhỏ
              # KHÔNG có solution/ ở repo công khai — xem §3.8
    git-github-basics/
      …
  shared/                       # ảnh/dataset dùng chung (nhỏ)
  tools/                        # script import/convert (Node/TS); validate dùng CLI `hub-content-validate` của @hub/content
```

Quy tắc đặt tên: thư mục `kebab-case`; tiền tố số (`01-`) chỉ để sắp xếp trong editor — **thứ tự thật nằm ở `position` hoặc `order` trong YAML** để đổi thứ tự không đổi đường dẫn/ID.

## 2. Định danh ổn định

Mỗi đối tượng có `uid` (**UUID**, khuyến nghị **UUID v7**; sinh một lần, không bao giờ đổi) và `slug` (có thể đổi). `uid` phải là UUID (không dùng ULID) vì DB dùng thẳng `uid` làm khóa chính kiểu `uuid` (`tracks.id = uid`…) ⇒ đổi tên/di chuyển thư mục không làm mất tiến độ. Công cụ `pnpm content:new` (dự kiến) sinh `uid`. Validator từ chối `uid` không phải UUID hoặc trùng trong toàn repo; `uid` bị sửa được phát hiện lúc sync/publish (kiểm tra khóa tự nhiên, §4).

## 3. Schema

Ví dụ ở dạng YAML; schema chính thức là **Zod** trong package `@hub/content` (`packages/content/src/schemas.ts` của monorepo `learning-hub`). Mọi file là **strict**: trường lạ (vd gõ sai tên trường) bị từ chối. Trường **bắt buộc** đánh dấu `*`.

### 3.1 Track — `track.yaml`

```yaml
uid: 0193a000-0000-7000-8000-000000000001   # *  UUID (v7)
slug: sql-30-days                    # *  duy nhất trong repo
title: "30 ngày học SQL"             # *
summary: "Từ SELECT tới window function với PostgreSQL 16."   # *
language: vi                         # *  vi | en
level: beginner                      # *  beginner | intermediate | advanced
estimatedHours: 30
tags: [sql, postgresql, database]
prerequisites: []                    # track slug nên học trước; thành cạnh "cần học trước" trên bản đồ học (§3.11)
outcomes:                            # *  "sau khi học xong bạn có thể…"
  - Viết truy vấn SELECT/JOIN/GROUP BY đúng và đọc được kế hoạch thực thi cơ bản
maintainers: [github:tiennhm]        # * ít nhất 1 (xem Ownership)
license: CC-BY-SA-4.0                # *  nội dung
starterRepo: hcmute-dsc/git-github-exercises  # bắt buộc nếu track có bài `code`: MỘT template repo cho cả track
source:                              # nếu import
  repo: hcmute-dsc/sql-challenge
  commit: 0123abc…
position: 10                         # thứ tự trong catalog
status: active                       # active | archived
modules: [01-foundations, 02-aggregation]   # *  thứ tự module (tên thư mục)
downloads:                           # tuỳ chọn: file thành viên tải ở tab "Chuẩn bị máy" (§3.1d)
  - slug: setup                      # tên file zip: <track>-<slug>.zip
    title: "Bộ file cài đặt: Docker Compose và dữ liệu DSC Shop"
    paths: [docker-compose.yml, setup/]   # file hoặc thư mục, tính từ tracks/<slug>/
```

### 3.1b Trang cấp track — `docs/setup.md`, `docs/resources.md` (learning-hub#44)

Hai file **tuỳ chọn** trong thư mục track, giống trang "Installation" và "Resources" của một track Exercism:

| File | Trang trên site | Viết gì |
| --- | --- | --- |
| `docs/setup.md` | **Chuẩn bị máy** (`/tracks/<slug>/setup`; tên cũ "Cài đặt", đổi ở learning-hub#258) | công cụ cần cài (Docker Desktop, WSL2, PostgreSQL…), từng bước cho Windows/macOS/Linux, và cách **tự kiểm tra** trên máy (lệnh chạy thử, kết quả mong đợi) |
| `docs/resources.md` | **Tài liệu thêm** (`/tracks/<slug>/resources`) | sách, trang tham khảo, video để học sâu hơn |

- Markdown thuần, **không front matter** và không cần tiêu đề `#`: site tự đặt tiêu đề "Chuẩn bị máy" / "Tài liệu thêm". Theo cùng luật Markdown như bài học (§4); ảnh tương đối tính từ thư mục `docs/` (ví dụ `../assets/docker-desktop.png`).
- Không có file thì không có trang và không có tab. Trang track chỉ hiện tab "Tổng quan · Chuẩn bị máy · Tài liệu thêm" khi track có ít nhất một trang.
- Track có `docs/setup.md`: dashboard nhắc thành viên mở trang **Chuẩn bị máy** ngay sau khi enroll, đến khi họ xong mục đầu tiên của track.
- Sync/publish lưu hai trang theo phiên bản nội dung như mọi trường của track (DATABASE `tracks.setup_md`, `tracks.resources_md`). Sửa trang làm track hiện "Sửa" trong bản nháp.
- Ví dụ: `learning-hub/content-example/tracks/sql-sample/docs/` và `tracks/example-track/docs/` trong `learning-hub-track-template`.

**Tham chiếu nội bộ phải là link** (learning-hub-content#55). Câu nào nhắc tới trang, mục, bài, chương hay bài tập khác của track thì gắn **link tương đối** tới file đó, kèm `#anchor` khi nói tới một mục. Web đổi link thành trang trên Hub (learning-hub#194, #209), và validator kiểm tra file và anchor có thật (§4).

| Nhắc tới | Viết (ví dụ từ `modules/01-x/lessons/02-y.md`) |
| --- | --- |
| Tab Chuẩn bị máy, mục 2 | `[mục 2 của Chuẩn bị máy](../../../docs/setup.md#2-cài-git)` |
| Tab Tài liệu thêm / Từ vựng | `[Tài liệu thêm](../../../docs/resources.md)`, `[Từ vựng](../../../glossary.yaml)` |
| Bài khác | `[bài Commit đầu tiên](../../02-commits/lessons/01-first-commit.md)` |
| Bài tập | `[bài tập Repo đầu tiên](../../02-commits/exercises/first-repo/statement.md)` |
| Mục trong cùng trang | `[ở trên](#3-đặt-tên-và-email)` |

Anchor là id của heading theo kiểu GitHub, giữ chữ tiếng Việt: chữ thường, bỏ dấu câu, khoảng trắng thành `-` ("## 2. Cài Git" → `2-cài-git`; heading trùng tên thêm `-1`, `-2`). Không viết "tab **Cài đặt**": tab đó giờ tên là **Chuẩn bị máy**.

### 3.1c Từ vựng — `glossary.yaml` (learning-hub#106)

File **tuỳ chọn** cạnh `track.yaml`: danh sách chữ tiếng Anh của track, mỗi chữ có dạng đầy đủ và nghĩa đen tiếng Việt. Đây là chỗ để track làm đúng tiêu chí T1 của `TEACHING.md` (template track): người học biết `init` là *initialize*, "khởi tạo", chứ không chỉ thuộc lệnh.

```yaml
- term: init                 # *  chữ người học gặp, giữ tiếng Anh
  expansion: initialize      #    dạng đầy đủ, khi term là viết tắt hoặc rút gọn
  literal: khởi tạo          #    nghĩa đen của chữ
  meaning: Tạo thư mục ẩn .git để Git bắt đầu theo dõi thư mục này.   # *  nghĩa trong track
  example: git init          #    một lệnh hoặc một dòng có dùng chữ này
  see: [repository]          #    từ liên quan, phải có trong cùng file
```

| Trường | Bắt buộc | Giới hạn |
| --- | --- | --- |
| `term` | có | 1–60 ký tự, không có khoảng trắng ở đầu/cuối, có ít nhất một chữ cái hoặc chữ số |
| `expansion`, `literal` | không | ≤ 120 ký tự |
| `meaning` | có | ≤ 500 ký tự, văn bản thường (không render Markdown) |
| `example` | không | ≤ 200 ký tự, hiện dạng code |
| `see` | không | ≤ 10 từ |

- Thứ tự trong file không quan trọng: site xếp A–Z. Tối đa 500 từ; file rỗng (`[]`) là lỗi, không cần từ điển thì xoá file.
- **So khớp từ**: `see:` và `terms:` của bài học (§3.3) so với `term` **không phân biệt hoa thường và dấu câu**: `Pull request`, `pull-request` và `PULL REQUEST` là cùng một từ. Vì vậy hai `term` chỉ khác hoa thường/dấu câu bị báo trùng. Cùng quy tắc đó tạo **anchor** của từ trên trang: `pull request` → `#pull-request`, `HEAD~1` → `#head-1`.
- Bài học khai báo từ nó giới thiệu bằng `terms:` trong front matter (§3.3). Từ đó site làm ba việc:
  - tab **Từ vựng** (`/tracks/<slug>/glossary`) cạnh "Cài đặt" và "Tài liệu thêm": từ xếp A–Z, có ô tìm (không cần gõ dấu), mỗi từ có anchor và dòng "Học ở bài …" (các bài có từ đó trong `terms:`, theo thứ tự đọc);
  - hộp **Từ mới trong bài** ở cuối nội dung bài, thu gọn sẵn (bấm để mở), theo thứ tự trong `terms:`: chú thích lần đầu đã giải nghĩa trong lúc đọc, hộp để ôn lại (learning-hub#114);
  - **chú thích lần đầu**: lần đầu mỗi từ trong `terms:` xuất hiện trong nội dung bài, chữ đó có gạch chân chấm; chạm hoặc nhấn Enter thì hiện chú thích (dạng đầy đủ, nghĩa đen, nghĩa, ví dụ, link sang tab Từ vựng). Không gạch chân trong khối code, inline code, tiêu đề và link. Chỉ những từ trong `terms:` của **chính bài đó** được chú thích, để trang không gạch chân khắp nơi.
- Muốn từ được chú thích thì phải viết nó trong câu văn thường, không chỉ trong code: "Lệnh `git init` *khởi tạo* … một **repository**" chú thích được `repository`, còn `init` chỉ nằm trong code nên chỉ có ở hộp Từ mới.
- Không có file thì không có tab Từ vựng. Bài có `terms:` mà track không có `glossary.yaml` là lỗi.
- Sync/publish lưu từ điển theo phiên bản nội dung như mọi trường của track (DATABASE `tracks.glossary`, `lessons.terms`). Sửa `glossary.yaml` làm track hiện "Sửa"; sửa `terms:` làm bài đó hiện "Sửa".
- Ví dụ: `learning-hub/content-example/tracks/git-github-basics/glossary.yaml` và `tracks/example-track/glossary.yaml` trong `learning-hub-track-template`.

**`summary` của track và chương** (learning-hub#164): 1–2 câu, nhận Markdown inline tối giản:

- Link `[chữ](/tracks/actions-docker)` tới trang trong site, hoặc `[chữ](https://…)` ra ngoài (mở tab mới). Link khác (`http:`, `//host`, đường dẫn tương đối, `javascript:`) chỉ hiện chữ. Đường dẫn không được chứa dấu cách hay `)`.
- Code `` `docker compose` ``.
- Không có in đậm, danh sách hay xuống dòng. Ở thẻ track trong danh sách `/tracks` và thẻ `<meta name="description">`, cú pháp bị bỏ, chỉ còn chữ.
- Chỉ link tới track đã publish; link tới track chưa có sẽ ra 404.

### 3.1d Tải file — `downloads` trong `track.yaml` (learning-hub#170)

Trường **tuỳ chọn** của `track.yaml`: các file của track mà người học cần trên máy (ví dụ `docker-compose.yml`, schema, dữ liệu mẫu) để **tải trên web**, không cần `git clone` hay quyền đọc repo. Nhờ vậy repo track có thể chuyển sang private.

```yaml
downloads:
  - slug: setup                       # tên file zip: <track>-<slug>.zip
    title: "Bộ file cài đặt: Docker Compose và dữ liệu DSC Shop"
    paths: [docker-compose.yml, setup/]   # file hoặc thư mục, tính từ tracks/<slug>/
```

| Trường | Luật |
| --- | --- |
| `slug` | bắt buộc, kebab-case, không trùng trong track (tối đa 10 gói mỗi track) |
| `title` | bắt buộc, 1–120 ký tự, hiện trên thẻ của gói |
| `paths` | bắt buộc, 1–50 mục. Mỗi mục là một **file** hoặc một **thư mục** (có hay không có `/` ở cuối đều được): thư mục lấy mọi file bên trong, kể cả thư mục con |

- **Path:** tương đối với `tracks/<slug>/`, dùng `/`. Không được có `..`, `.`, phần rỗng (`a//b`), dấu `\`, hay đường dẫn tuyệt đối (`/etc`, `C:/`). Path phải tồn tại trong repo tại commit được publish. Symlink không được đọc (nguồn nội dung bỏ qua symlink, §8), nên path trỏ vào symlink báo "không tồn tại".
- **Bỏ qua** `.gitkeep` và `.gitignore`. **Không cho** `mentor-notes.md` (chỉ mentor xem, §3.10).
- **Giới hạn:** mỗi file ≤ **1 MB**; mỗi gói ≤ **10 MB** tổng và ≤ **200 file**.
- **Giữ nguyên từng byte** (CSV UTF-16 vẫn là UTF-16). File văn bản UTF-8 (không có byte NUL) xem và chép được trên web; file khác chỉ tải về.
- **Trên site:** tab **Chuẩn bị máy** có một thẻ cho mỗi gói: tiêu đề, tổng dung lượng, nút **Tải .zip** và danh sách file. Bấm một file để mở trang xem, có nút Chép và Tải file. Track có `downloads` mà không có `docs/setup.md` vẫn có tab Cài đặt. Zip có thư mục gốc `<track-slug>/` chứa các file theo đúng đường dẫn trong track: giải nén, mở terminal trong thư mục đó rồi `docker compose up -d`.
- **Link trong bài:** link tương đối (trong bài học hoặc trang track) trỏ vào **một file** của gói sẽ mở trang xem file trên hub; trỏ vào **một thư mục** của gói sẽ mở thẻ của gói ở tab Chuẩn bị máy. Link khác vẫn ra GitHub như cũ. Ví dụ, từ `modules/00-start/lessons/01-intro.md`: `[docker-compose.yml](../../../docker-compose.yml)`. Ảnh vẫn lấy từ GitHub (chưa đổi).
- **Chỉ thành viên đã đăng nhập** tải được (SECURITY §2). Khách thấy thẻ "Đăng nhập để tải".
- Sync/publish lưu danh sách file và bytes theo phiên bản nội dung, như mọi trường của track (DATABASE `tracks.downloads`, `track_download_blobs`). Hash của track tính `path` và sha256 của từng file, nên sửa một file trong gói làm track hiện "Sửa" trong bản nháp. Track không có `downloads` giữ nguyên hash cũ.
- Ví dụ: `learning-hub/content-example/tracks/sql-sample/` (gói `setup`, có một CSV UTF-16).

### 3.2 Module — `module.yaml`

```yaml
uid: 0193a000-0000-7000-8000-000000000002
slug: foundations
title: "Nền tảng và truy vấn đơn giản"
summary: "Ngày 1–7"
lessons: [01-intro-to-sql, 03-select-where]       # thứ tự lesson (tên file, không .md)
exercises: [select-where-basic, order-limit-basic] # thứ tự exercise (tên thư mục)
```

### 3.3 Lesson — `lessons/*.md`

```markdown
---
uid: 0193a000-0000-7000-8000-000000000003
slug: select-where
title: "SELECT và WHERE: truy vấn và lọc dữ liệu"
summary: "Lấy đúng các cột cần bằng `SELECT` và lọc hàng bằng `WHERE`."  # tuỳ chọn, 1 đoạn, ≤ 400 ký tự
estimatedMinutes: 40
objectives:
  - Viết được câu SELECT lấy đúng các cột cần
prerequisites:             # lesson hoặc exercise cần biết trước, dạng <track>/<module>/<slug>
  - sql-30-days/foundations/intro-to-sql
authors: [github:tiennhm]
license: CC-BY-SA-4.0
terms: [SELECT, WHERE, row]  # từ bài này giới thiệu, phải có trong glossary.yaml của track (§3.1c)
---

Nội dung Markdown (CommonMark + bảng + khối code có ngôn ngữ). Ảnh dùng đường dẫn tương đối `./assets/…`.
```

**Tóm tắt bài (`summary`)** ([learning-hub#171](https://github.com/hcmute-dsc/learning-hub/issues/171)): tuỳ chọn, **một đoạn** (không có dòng trống), tối đa **400 ký tự** sau khi bỏ khoảng trắng đầu/cuối. Nhận cú pháp inline giống `summary` của track: link `[chữ](/đường-dẫn)` hoặc `[chữ](https://…)` và `code`; link khác chỉ hiện chữ. Web hiện tóm tắt dưới tên bài trong mục lục track (chữ nhỏ, tối đa 2 dòng; link chỉ hiện chữ vì cả dòng đã là link), ở đầu trang bài học, và dùng bản bỏ cú pháp làm `<meta name="description">` của trang bài. Viết dài nhiều dòng thì dùng `summary: >-` (YAML gộp các dòng thành một). Bài không ghi `summary` giữ nguyên `content_hash` như trước khi có trường này.

**Lệnh khác nhau theo hệ điều hành** ([learning-hub#181](https://github.com/hcmute-dsc/learning-hub/issues/181)): viết mỗi phiên bản trong một khối code riêng và ghi hệ điều hành trong meta của fence, `os=` nhận `windows`, `macos`, `linux` hoặc nhiều giá trị cách nhau bằng dấu phẩy (không dấu cách, chữ thường). Các khối có `os=` đặt liền nhau (chỉ cách nhau bởi dòng trống) thành **một bộ tab**:

````markdown
Gọi thử server vừa chạy:

```powershell os=windows
curl.exe http://localhost:8080
```

```bash os=macos,linux
curl http://localhost:8080
```
````

- Hub hiện bộ tab **Windows | macOS | Linux** (chỉ các hệ điều hành có khối), mỗi khối giữ nút Chép riêng; khối `macos,linux` hiện ở cả hai tab. Tab mở sẵn là hệ điều hành của máy người xem; người xem đổi tab thì lựa chọn được nhớ (trình duyệt) và mọi bộ tab trên trang đổi theo. Chưa có JS thì mọi khối hiện kèm nhãn hệ điều hành.
- Trên GitHub các khối vẫn hiện bình thường, lần lượt từng khối.
- Dùng cho bài học, đề bài, hint, `docs/setup.md`, `docs/resources.md`. Khối không có `os=` hiện như cũ; một khối có `os=` đứng riêng là bộ tab chỉ có một tab.
- **Quy tắc viết:** lệnh khác nhau theo hệ điều hành thì dùng tab `os=`, **không** viết một lệnh rồi thêm câu kiểu "Trên Windows gõ `curl.exe …`". Người học nhìn tab của máy mình là chép được ngay, không phải đọc cả đoạn để biết dòng nào dành cho mình. Lệnh giống nhau trên mọi máy thì để một khối, không cần `os=`.
- Validator từ chối giá trị `os` lạ (`os=ubuntu`, `os=Windows`, `os=`) và một hệ điều hành có hai khối trong cùng bộ tab (§4).
- Ví dụ: `content-example/tracks/git-github-basics/.../lessons/first-commit.md`.

Giới hạn: Markdown ≤ 200 KB; ảnh ≤ 500 KB/ảnh (dự kiến, chưa kiểm tra). **Ngoài khối code**, validator từ chối `<script>`, `<iframe>`, `javascript:` và thuộc tính sự kiện inline (`onclick=`…); bên trong khối ``` hoặc inline code thì được phép (vd bài HTML cần minh họa `<script>`). Web vẫn sanitize khi render.

### 3.4 Exercise — `exercise.yaml` + `statement.md`

```yaml
uid: 0193a000-0000-7000-8000-000000000004
slug: select-where-basic
title: "Lọc khách hàng theo thành phố"
type: code                 # *  code | quiz | self_check | project
difficulty: easy           # *  easy | medium | hard
lesson: select-where       # slug lesson liên quan, phải cùng module (tuỳ chọn)
estimatedMinutes: 20
requiresReview: false      # mặc định: true nếu type = project, ngược lại false
capstone: false            # true: dự án cuối khóa của track (chỉ type = project, tối đa một bài mỗi track)
prerequisites:             # chỉ exercise, dạng <track>/<module>/<slug>; phải hoàn thành trước (DAG, không vòng)
  - sql-30-days/foundations/intro-check
tags: [select, where]
approaches:                # tuỳ chọn, tối đa 6 mục; cách giải "Đào sâu", xem 3.12
  - slug: where-equals
    title: Dùng dấu bằng (=)
authors: [github:tiennhm]
license: CC-BY-SA-4.0
spec:                      # *  tuỳ theo type, xem 3.5
  ...
```

`statement.md` **bắt buộc** cho mọi exercise (kể cả `quiz`).

**Dự án cuối khóa (`capstone`)** ([learning-hub#140](https://github.com/hcmute-dsc/learning-hub/issues/140)): một bài `project` có `capstone: true` là dự án cuối khóa của track. Khi mentor duyệt bài nộp, thành viên được đăng dự án lên trang trưng bày `/showcase` với mô tả ngắn và link demo; link repo là link bài nộp đã duyệt. Validator báo lỗi nếu `capstone: true` nằm trên bài không phải `project`, hoặc một track có hơn một bài capstone. Bài không ghi `capstone` (hay ghi `false`) giữ nguyên `content_hash` như trước khi có trường này.

### 3.5 `spec` theo loại

**`code`** (chấm bằng `learning-hub-checker`):
```yaml
spec:
  starterPath: select-where-basic       # thư mục của bài này trong `starterRepo` của track
  checker:
    workflow: check-exercise.yml            # workflow trong learning-hub-checker
    tests: exercises/sql-30-days/select-where-basic   # thư mục test ẩn trong checker repo
  runtime: { language: sql, timeoutSeconds: 120 }               # timeoutSeconds ≤ 600, mặc định 120
  submit: { kind: github_pr, allowedPaths: ["solution.sql"] }   # kind: github_pr | github_commit; allowedPaths: file thành viên được sửa
```

**Repo mẫu theo track (đã chốt 16/11/2026):** mỗi track có bài `code` khai báo **một** `starterRepo` trong `track.yaml` (vd `hcmute-dsc/git-github-exercises`), mỗi bài `code` là một thư mục `starterPath` trong repo đó. Thành viên bấm "Use this template" **một lần** cho cả track, repo nằm trong **tài khoản cá nhân** (công khai), làm từng bài trong thư mục của bài và mở PR. Org CLB chỉ chứa repo mẫu, nên số repo trong org không tăng theo số bài nộp. `submit.allowedPaths` tính từ `starterPath`. Validator báo lỗi nếu track có bài `code` mà thiếu `starterRepo`.

**`quiz`**:
```yaml
spec:
  shuffle: true               # mặc định false
  passScore: 0.7              # 0–1, mặc định 0.7
  questions:                  # ≥ 1 câu; `id` duy nhất trong bài
    - id: q1
      type: single            # single | multiple | short_text
      prompt: "`NULL = NULL` trả về gì?"
      options: [TRUE, FALSE, NULL]   # ≥ 2 option
      answer: 2               # single: 1 chỉ số; khi chấm ở server, KHÔNG gửi `answer` xuống client
      explanation: "So sánh với NULL cho kết quả NULL (logic ba trị)."
    - id: q2
      type: multiple
      prompt: "Mệnh đề nào dùng để lọc dữ liệu?"
      options: [WHERE, HAVING, ORDER BY]
      answer: [0, 1]          # multiple: mảng chỉ số
    - id: q3
      type: short_text        # không có options
      prompt: "Từ khóa nào sắp xếp kết quả?"
      answer: ["ORDER BY", "order by"]   # short_text: mảng chuỗi được chấp nhận
```

**`self_check`**: `spec: { checklist: [..] }` (≥ 1 mục) — member tự đánh dấu hoàn thành; đáp án gập nằm trong `statement.md` (§3.8).

**`project`**: `spec: { deliverable: github_repo_or_pr, rubric: [ {criterion: "...", weight: 2} ] }` — `deliverable`: `github_repo_or_pr` hoặc `link`; `rubric` ≥ 1 mục, `weight` số nguyên 1–100 (mặc định 1; có thể là điểm, ví dụ rubric 100 điểm của dự án cuối khóa SQL). Mentor đánh giá theo rubric.

### 3.6 Test cases (cho `code`)
Test ẩn nằm trong `learning-hub-checker` (repo riêng, chỉ Ban kỹ thuật có quyền ghi) để thành viên không đọc/sửa được. Định dạng test do exercise quyết định (vd so sánh kết quả truy vấn với tập kỳ vọng); ví dụ test hiển thị công khai (2–3 ca) đặt trong `statement.md` hoặc `examples:` trong `exercise.yaml`. Tác giả content gửi test qua PR vào checker repo (review bởi CODEOWNERS), liên kết bằng `spec.checker.tests`.

### 3.6b Bài SQL chấm được — đề xuất (learning-hub#322, ADR-11)

> **Trạng thái: đề xuất, chưa chốt.** Chờ người duyệt ADR-11. Khi duyệt, mục này được chuyển thành quy định chính thức.

Bài `code` có `runtime.language: sql` được chấm bằng `sql-checker` (ADR-07 mục 2) trên dataset DSC Shop của track (`setup/init/`). Đáp án **không** nằm trong `exercise.yaml` hay `statement.md`, vì cả hai đều công khai; đáp án nằm trong repo checker private, cùng nguyên tắc với test ẩn (§3.6).

```yaml
spec:
  starterPath: select-where-basic       # như §3.5; học viên sửa solution.sql
  checker:
    kind: sql                           # đề xuất: sql-checker chấm bằng so kết quả
    reference: exercises/sql-30-days/select-where-basic/reference.sql   # trong learning-hub-checker (private), KHÔNG có trong content repo
    dataset: setup/init                 # schema + seed của track, nạp trước khi chấm
    orderSensitive: auto                # auto: có ORDER BY trong reference.sql thì so theo thứ tự, không thì so như tập hợp
  runtime: { language: sql, timeoutSeconds: 10 }   # SQL thường chạy dưới 1 giây; mặc định của §3.5 (120 s) là quá dài cho bài SQL
  submit: { kind: github_pr, allowedPaths: ["solution.sql"] }
```

Quy tắc chấm (đề xuất):
- **Chỉ đọc** theo mặc định: truy vấn chạy trong `BEGIN READ ONLY … ROLLBACK`. Bài sửa dữ liệu (`INSERT`/`UPDATE`/`DELETE`) khai báo `mutates: true` và chạy trong một schema dùng một lần, rồi so trạng thái bảng với `reference.sql`.
- **So kết quả:** cùng số cột, cùng tên cột (tên alias), cùng số dòng, cùng giá trị từng ô. Số so theo giá trị (không so chuỗi), `NULL` chỉ khớp `NULL`.
- **Giới hạn:** `statement_timeout`, số dòng và kích thước kết quả tối đa do `sql-checker` đặt (ARCHITECTURE §7); vượt giới hạn thì báo lỗi, không chấm.
- Thông điệp phản hồi cho học viên chỉ nói cột/dòng nào lệch, không lộ đáp án.

Bài không chấm được theo quy tắc trên (khái niệm, "giải thích vì sao", truy vấn không xác định) giữ `self_check` hoặc `quiz` (§3.5).

### 3.7 Hints (P2, learning-hub#46)
Mỗi hint là một file `hints/NN.md` trong thư mục exercise: `01.md`, `02.md`… đánh số liên tục từ `01`, tối đa 10 hint. Thành viên mở **lần lượt** từng hint. Front matter không bắt buộc:

```markdown
---
cost: 1        # số lần nộp tối thiểu trước khi mở được hint này; mặc định 0
---

Dùng `WHERE` để giữ lại các dòng có `city` đúng bằng chuỗi cần tìm.
```

`cost` là "mềm": mở hint **không** trừ điểm, hub chỉ ghi lại ai đã mở hint nào (DATABASE `hint_unlocks`). Hint theo cùng luật Markdown như bài học (§4). Ví dụ: `content-example/tracks/sql-sample/.../select-where-basic/hints/`.

### 3.8 Solutions (P2)
Repo content là **công khai** (khuyến khích đóng góp) ⇒ lời giải và test ẩn **không** được đặt ở đây (validator báo lỗi nếu thấy `solution.md` hay thư mục `solution/` trong thư mục exercise). Chúng nằm ở `learning-hub-checker` (**riêng tư**): `exercises/<track-slug>/<exercise-slug>/{tests/, solution.md}`. Hai exercise cùng slug trong một track thì lời giải bị coi là mơ hồ (lỗi validate): đặt slug khác nhau.

- API đọc lời giải lúc sync và publish, ở commit mới nhất của nhánh `SOLUTIONS_BRANCH` (commit ghi vào `content_versions.summary.solutionsFrom`). Repo checker không được ghim trong `tracks.yaml`, nên chỉ sửa lời giải thì lời giải mới lên site cùng lần publish nội dung kế tiếp.
- Hub chỉ trả lời giải cho member **khi đã hoàn thành bài** (trạng thái `completed`: bài đạt, hoặc được mentor duyệt nếu bài cần review). Nộp mà chưa đạt thì chưa thấy (CLB chốt trên learning-hub#53). Mentor/admin luôn xem được (SECURITY §2). Không muốn có lời giải cho bài nào thì không tạo `solution.md` cho bài đó.
- Dev/test dùng `learning-hub/checker-example/` (cùng cấu trúc) với `SOLUTIONS_SOURCE=local`.

Với `self_check`, đáp án gập cần hiển thị ngay nên nằm trong `statement.md` công khai (chấp nhận được vì không chấm điểm).

### 3.9 Prerequisites
Hai tầng: `lesson.prerequisites` (khuyến nghị, hiển thị; trỏ tới lesson **hoặc** exercise) và `exercise.prerequisites` (bắt buộc, khóa bài; **chỉ** trỏ tới exercise). Tham chiếu theo đường dẫn logic `<track>/<module>/<slug>` (slug, không phải tên thư mục). Đồ thị prerequisite của exercise phải là **DAG** (validator kiểm tra vòng).

### 3.10 Ghi chú cho mentor — `mentor-notes.md` (tuỳ chọn, learning-hub#43)
Mỗi exercise có thể có file `mentor-notes.md` cạnh `statement.md` (giống "mentor notes" của Exercism): những điểm cần xem khi review, lỗi hay gặp, cách góp ý. Nhờ đó các mentor review đồng đều, mentor mới đỡ bỡ ngỡ.

```markdown
## Khi review bài này
- PR chỉ sửa `ABOUT.md`; file khác bị sửa thì nhắc thành viên tách ra.

## Lỗi hay gặp
- Mở PR vào repo template gốc thay vì repo của mình.
```

- Markdown thuần, **không** front matter; cùng luật Markdown như bài học (§4). File rỗng là lỗi validate: không cần ghi chú thì đừng tạo file.
- Sync/publish lưu ghi chú theo phiên bản nội dung như các trường khác (DATABASE `exercises.mentor_notes_md`). Sửa ghi chú làm exercise được tính là "đã đổi" trong diff.
- Hub chỉ hiện ghi chú trên trang review `/review/[submissionId]` cho `mentor`/`admin`; API không trả ghi chú cho member (SECURITY §2).
- **Lưu ý: repo track công khai, nên ghi chú cũng công khai**: ai cũng đọc được trên GitHub. Hub chỉ ẩn ghi chú khỏi giao diện thành viên, **không** giữ bí mật. **Không đặt đáp án, lời giải hay test cần giấu ở đây**: chúng thuộc repo checker riêng tư (§3.6, §3.8). Ghi chú nên nói *cần xem gì*, không nói *đáp án là gì*.
- Ví dụ: `content-example/tracks/git-github-basics/.../first-pull-request/mentor-notes.md` và bài mẫu trong `learning-hub-track-template`.

### 3.11 Bản đồ học — `roadmap.yaml` trong registry (learning-hub#187)

Trang [`/roadmap`](https://learn.hcmute-dsc.io.vn/roadmap) ("Bản đồ học", giống roadmap.sh) cho người học thấy:

- mọi chủ đề của mọi track;
- quan hệ giữa các chủ đề;
- mình đang ở đâu trên bản đồ.

Dữ liệu là `roadmap.yaml` ở **gốc registry** `learning-hub-content`, cạnh `tracks.yaml`. Bản đồ nối các track nằm ở nhiều repo khác nhau, nên không thuộc riêng track nào.

```yaml
lanes:                                 # *  các nhánh; màn hình rộng: mỗi nhánh một cột
  - id: docker                         # *  kebab-case, duy nhất
    title: "Docker"                    # *  ≤ 80 ký tự
    summary: "Đóng gói ứng dụng…"      #    ≤ 300 ký tự, inline Markdown
nodes:                                 # *  các ô; trong một nhánh, giữ thứ tự trong file
  - id: docker-basics                  # *  kebab-case, duy nhất
    lane: docker                       # *  id của một nhánh
    track: docker-basics               #    cả track: title/summary/giờ học lấy từ track
  - id: actions-docker-ci
    lane: combined
    track: actions-docker
    module: actions-docker             #    một chương: `slug` trong module.yaml của track đó
    title: "CI/CD với Docker"          #    ghi đè tên track/chương
    summary: "…"                       #    ghi đè summary
  - id: git-github
    lane: ci
    title: "Git và GitHub"             #    bắt buộc với planned
    planned: true                      #    chưa có track: "Sắp có", không có link
edges:
  - { from: docker-basics, to: docker-intermediate, kind: prerequisite }  # cần học trước
  - { from: actions-docker, to: docker-intermediate, kind: next }         # nên học tiếp
  - { from: github-actions-basics, to: discord-webhook-automation, kind: optional }  # liên quan
```

Validator kiểm tra các luật sau (`@hub/content` `roadmap.ts`):

- **Id:** `id` của nhánh và của ô là duy nhất. `lane` của ô phải có trong `lanes`.
- **Ô:**
  - Một ô hoặc có `track` (có thể thêm `module`), hoặc là `planned: true` kèm `title`; không được có cả hai.
  - `track` phải có trong registry. `module` phải là slug của một chương trong track đó.
  - Mỗi track có tối đa **một** ô "cả track". Số ô chương thì không giới hạn.
- **Cạnh:** trỏ tới ô có thật, không tự trỏ vào chính nó, mỗi cặp ô chỉ nối một lần. Các cạnh **không được tạo vòng**.
- **`prerequisites:` của `track.yaml`:**
  - Tự thành cạnh `prerequisite` giữa hai ô "cả track", trừ khi file đã nối cặp đó.
  - Slug không phải là track khác trong registry thì báo lỗi.
- **Track chưa có ô:**
  - Track **active** chưa có ô nào được tự thêm vào nhánh `other` ("Lộ trình khác"), xếp theo `position`. Vì vậy track mới không bao giờ thiếu trên bản đồ.
  - File có thể tự khai báo nhánh `other` để đặt tên khác cho nhánh này.
  - Không có `roadmap.yaml` thì mọi track nằm trong một nhánh "Các lộ trình".
- **Hàng (row):** được tính sẵn, không dùng thư viện đồ thị. Một ô nằm dưới mọi ô có cạnh trỏ vào nó, và dưới ô đứng trước nó trong cùng nhánh.

**Thêm, tách hoặc đổi tên track:** sửa `roadmap.yaml` trong cùng PR registry với `tracks.yaml`, không cần sửa code. CI `validate` của registry kiểm tra file này cùng mọi track ở commit đã ghim (`tools/assemble-registry.mjs` copy cả `roadmap.yaml`).

**Sync và publish:**

- Sync đọc file từ chính commit registry và lưu bản đồ đã resolve vào `content_versions.roadmap` (DATABASE).
- `summary.roadmapChanged` cho biết bản đồ có khác bản đang live không.
- Bản đồ lên site cùng lần publish. Rollback thì bản đồ cũng về theo.
- Trên site, ô trỏ tới track hoặc chương đã lưu trữ hiện như `planned` (không có link).

Ví dụ: `learning-hub/content-example/roadmap.yaml`.

### 3.12 Đào sâu — `approaches/*.md` (learning-hub#324)
Mỗi exercise có thể có thư mục `approaches/`: mỗi cách giải một file Markdown `<slug>.md` gồm ý tưởng, code và khi nào nên dùng (giống tab "Dig Deeper" của Exercism). File được khai báo trong `exercise.yaml` để giữ thứ tự hiển thị:

```yaml
approaches:                # tuỳ chọn, tối đa 6 mục
  - slug: where-equals     # trùng tên file approaches/where-equals.md (kebab-case)
    title: Dùng dấu bằng (=)
```

- Mỗi mục trong `approaches:` phải có file `approaches/<slug>.md` không rỗng; mỗi file trong `approaches/` phải được liệt kê; slug không trùng nhau.
- File là Markdown thường, không có front matter, và tuân theo luật nội dung của §4 (không HTML thô, không script).
- Trang bài tập có tab **"Đào sâu"**. Thành viên chỉ thấy tiêu đề và nội dung sau **lần nộp đầu tiên** (`canSeeApproaches` trong API); trước đó API chỉ gửi số lượng. Mentor và admin luôn xem được.
- Repo nội dung là công khai, nên các file này cũng đọc được trên GitHub. Khóa trên giao diện chỉ là hướng dẫn học tập, giống ghi chú mentor (§3.10). Lời giải cần giấu hẳn thì đặt ở repo checker riêng tư (§3.8). "Đào sâu" khác "Lời giải tham khảo" (§3.8, mở khi bài đạt).

## 4. Validation

Validator/parser nằm trong monorepo ứng dụng, package **`@hub/content`** (`packages/content`), dùng **Zod** làm nguồn sự thật cho schema (JSON Schema trong `schema/` chỉ là tuỳ chọn/tương lai). Cùng một code chạy ở ba nơi:

- **CLI** `hub-content-validate [dir]` (mặc định thư mục hiện tại): in mọi lỗi theo file, **exit 1** nếu có lỗi ⇒ CI của `learning-hub-content` chạy nó để chặn PR; contributor chạy cục bộ.
- **API**: module `content` gọi parser khi sync và khi publish (BACKEND-DESIGN §2).
- **Dev/test**: cây nội dung mẫu nhỏ ở `learning-hub/content-example` (cùng cấu trúc §1).

Validator không dừng ở lỗi đầu tiên: trả về **toàn bộ** lỗi (đường dẫn file + thông điệp) để contributor sửa một lần.

| Kiểm tra | Lỗi nếu | Trạng thái |
| --- | --- | --- |
| Schema | thiếu trường bắt buộc, sai enum/kiểu, **trường lạ** (strict); YAML/front-matter hỏng | Đã làm |
| `uid` | không phải UUID, hoặc trùng trong toàn repo | Đã làm |
| `slug` | track slug trùng trong repo; module/lesson/exercise slug trùng trong cùng cha | Đã làm |
| Tham chiếu | module/lesson/exercise được liệt kê nhưng không tồn tại; `exercise.lesson` không phải lesson cùng module; `lesson.prerequisites` không trỏ tới lesson/exercise nào; `exercise.prerequisites` không trỏ tới exercise | Đã làm |
| Prerequisite graph | đồ thị prerequisite của exercise có vòng (phải là DAG) | Đã làm |
| Bản đồ học | `roadmap.yaml` sai luật §3.11: nhánh/ô trùng id, ô trỏ tới track hoặc chương không có, cạnh trỏ tới ô không có hoặc tạo vòng; `prerequisites:` của track trỏ tới track không có | Đã làm (learning-hub#187) |
| File | file mồ côi (module/lesson/exercise có trong thư mục nhưng không được liệt kê); exercise thiếu `statement.md` | Đã làm |
| Nội dung | Markdown > 200 KB; `<script>`, `<iframe>`, `javascript:`, thuộc tính sự kiện inline **ngoài khối code** | Đã làm |
| Tab hệ điều hành | fence có `os=` với giá trị không phải `windows`/`macos`/`linux`; một hệ điều hành có hai khối trong cùng bộ tab (§3.3) | Đã làm |
| Quiz | `answer` ngoài phạm vi option, ít hơn 2 option, `id` câu hỏi trùng | Đã làm |
| Hint | tên file không phải `NN.md`; số thứ tự có chỗ trống; quá 10 hint; hint rỗng; front matter sai (`cost` ngoài 0–100, trường lạ) | Đã làm |
| Trang track | file `.md` khác `setup.md`/`resources.md` trong `docs/` của track (thường do gõ sai tên); trang rỗng; trang có front matter; Markdown vi phạm luật nội dung | Đã làm |
| Từ vựng | `glossary.yaml` sai schema hoặc rỗng; `term` trùng (không phân biệt hoa thường/dấu câu); `see:` trỏ tới từ không có hoặc tới chính nó; `terms:` của bài trỏ tới từ không có, liệt kê một từ hai lần, hoặc track không có `glossary.yaml` (§3.1c) | Đã làm |
| Lời giải | `solution.md`/`solution/` nằm trong repo nội dung công khai; lời giải trong repo checker trùng hai exercise cùng slug; Markdown của lời giải vi phạm luật nội dung | Đã làm |
| Ghi chú mentor | `mentor-notes.md` rỗng, có front matter, hoặc vi phạm luật Markdown (§3.10) | Đã làm |
| Đào sâu | `approaches:` quá 6 mục hoặc trùng slug; mục không có file hoặc file rỗng; file trong `approaches/` không được liệt kê, tên không phải kebab-case `.md`, hoặc Markdown vi phạm luật nội dung (§3.12) | Đã làm (learning-hub#324) |
| Tải file | `downloads` sai schema hoặc `slug` trùng; path có `..`, `.`, `\`, là đường dẫn tuyệt đối, không tồn tại (kể cả symlink) hoặc chứa `mentor-notes.md`; gói rỗng; file > 1 MB; gói > 10 MB hoặc > 200 file (§3.1d) | Đã làm |
| Khóa tự nhiên (lúc sync/publish, cần DB) | item mới dùng lại khóa tự nhiên (cha + slug, hoặc track slug) của bản ghi đang có với `id` khác ⇒ thường do `uid` bị sửa | Đã làm (API) |
| Link nội bộ | link hoặc ảnh tương đối trong `.md` của track (ngoài code) trỏ tới file/thư mục không có trong `tracks/<slug>/`; `#anchor` không khớp heading nào của trang đích (id tính như web, §3.1b). Báo kèm số dòng. Link ra ngoài `tracks/<slug>/` không kiểm | Đã làm (learning-hub#307) |
| Link ngoài | link `https://` chết (cảnh báo, không fail) | Dự kiến |
| Secret | secret lọt vào nội dung (gitleaks) | Dự kiến — bước CI của content repo |
| Ảnh | ảnh > 500 KB | Dự kiến |
| Giấy phép | thiếu `license`/`authors` khi có `source` (nội dung import phải giữ giấy phép gốc, §10) | Dự kiến |
| Code exercise | `spec.checker` tồn tại trong checker repo (job CI chéo repo, tuỳ chọn) | Dự kiến |

Kết quả lưu trong `content_versions.summary`: diff khi `draft`, danh sách lỗi khi `rejected` (§5).

## 5. Phiên bản & truy vết

- Với registry, `C` là commit của `learning-hub-content`; mỗi track còn lưu **repo và commit nguồn** của nó (từ `tracks.yaml`) để footer, link "Sửa trên GitHub" và ảnh trỏ đúng repo track.
- Mỗi sync tại commit `C` tạo `content_versions(commit_sha = C)`: `draft` (kèm diff thêm/sửa/xóa/không đổi theo loại) nếu hợp lệ, `rejected` (kèm danh sách lỗi) nếu không. Sync idempotent theo `(source_repo, commit_sha)` và **không ghi** bảng catalog.
- `published` chỉ do admin bấm publish (MVP-Lite: maintainer chạy CLI `content:sync --publish`): đọc lại nguồn **tại đúng commit SHA đã ghim**, validate lại, rồi ghi catalog trong một giao dịch (USER-FLOWS §10).
- Đối tượng nội dung lưu `content_version_id` (version **published** gần nhất thay đổi nó) và `content_hash` (sha256 nội dung chuẩn hóa) để publish chỉ upsert bản ghi mới/đổi. Item biến mất khỏi Git → `status = archived`, không xóa cứng.
- `submissions.content_version_id` lưu version lúc nộp ⇒ biết bài được chấm theo đề nào.
- Release có nhãn người đọc được: tag Git `v2027.03.1` (CalVer) trên content repo; `content_versions.summary.tag` lưu tag nếu có.
- Hiển thị cuối mỗi lesson: "Cập nhật lần cuối: `<ngày>` · `<sha ngắn>` · Sửa trên GitHub".
- Đổi **phá vỡ** (xóa exercise đã có người nộp, đổi tiêu chí chấm): CI gắn nhãn `breaking`; hub không xóa mà `archived`; thông báo mentor.

## 6. Quy trình Pull Request

**Trong repo track** (mentor của track làm):

1. Fork/branch từ `main`, viết nội dung, chạy `hub-content-validate .` (CLI của `@hub/content`) + `pnpm content:preview` (dự kiến).
2. Mở PR dùng template (mục đích, loại thay đổi, kiểm tra tự làm, có breaking không).
3. CI bắt buộc: validate (`hub-content-validate`); link check, gitleaks, build preview (dự kiến, chưa làm).
4. Review: ≥ 1 maintainer của track (theo `CODEOWNERS`); thay đổi `exercise` loại `code` cần thêm 1 người ở Ban kỹ thuật (liên quan test ẩn).
5. Merge vào `main` (squash). Branch protection: không push trực tiếp.

**Publish qua registry** (Ban chủ nhiệm duyệt):

6. Mở PR vào `learning-hub-content` đổi `commit` của track trong `tracks.yaml` sang commit mới trên `main` của repo track. Mô tả PR tóm tắt thay đổi (link các PR của repo track).
7. CI của registry tải **mọi** track ở commit đã ghim và validate cùng nhau (slug/uid trùng giữa các track, prerequisite chéo track).
8. Ban chủ nhiệm duyệt, squash merge → hub tạo `content_version` draft (webhook, nút Sync, hoặc CLI `content:sync` ở MVP-Lite) → admin xem diff và publish.

## 7. Sở hữu nội dung

| Cấp | Chủ sở hữu | Quyền |
| --- | --- | --- |
| Registry `learning-hub-content` | Ban kỹ thuật + Chủ nhiệm | duyệt PR publish (đổi commit trong `tracks.yaml`), quản lý checker |
| Repo track | team của track (mentor) | admin repo track; Ban kỹ thuật giữ quyền admin để bàn giao |
| Track | `maintainers` trong `track.yaml` (CODEOWNERS sinh/kiểm tra tự động) | duyệt PR của track |
| Bài viết | `authors` | ghi nhận công; được sửa bài mình |
Khi maintainer rời CLB: Ban kỹ thuật gán lại trong cùng PR dọn dẹp học kỳ; track không có maintainer **không được publish bản mới**.

## 8. Lớp trừu tượng `ContentSource`

Ứng dụng không phụ thuộc cấu trúc GitHub; chỉ phụ thuộc interface:

```ts
interface ContentSource {
  /** commit hiện tại của nhánh được cấu hình */
  getHead(): Promise<{ sha: string; committedAt: Date }>;
  /** danh sách file (đường dẫn tương đối) tại sha */
  listFiles(sha: string): Promise<string[]>;
  /** đọc 1 file tại sha, dạng văn bản UTF-8 */
  readFile(sha: string, path: string): Promise<string>;
  /** đọc 1 file tại sha, đúng từng byte: file của `downloads` (§3.1d) */
  readBytes(sha: string, path: string): Promise<Uint8Array>;
}
```

`listFiles` **không** trả symlink (GitHub: blob mode `120000`; thư mục local: không phải file thường), nên nội dung và gói tải không thể trỏ ra ngoài repo. Sync chỉ đọc bytes của các file mà `downloads` khai báo (`wantedDownloadFiles` trong `@hub/content`), không đọc cả repo.

Bộ phân tích (`parseContent()` trong `@hub/content`) nhận nội dung file đọc qua `ContentSource` và trả về mô hình nội dung (`ContentTree`) + danh sách lỗi — **không biết** GitHub; module `content` của API nối hai phần này. Triển khai:

| Triển khai | Dùng khi | Ghi chú |
| --- | --- | --- |
| `LocalDirContentSource` | dev/test (vd `content-example`) | commit SHA = sha1 trên danh sách đường dẫn (đã sắp xếp) + nội dung file; publish **báo lỗi rõ** nếu thư mục đã đổi kể từ lúc sync (SHA không còn khớp) |
| `GithubContentSource` | MVP | đọc repo/branch cấu hình qua GitHub REST: `commits/{branch}` (HEAD), `git/trees/{sha}?recursive=1`, `contents/{path}?ref={sha}`; chạy không cần token với repo công khai, token tuỳ chọn để nâng rate limit; đích dài hạn là GitHub App (SECURITY §10) |
| `RegistryContentSource` | production sau ADR-10 | đọc `tracks.yaml` của registry tại HEAD, rồi đọc `tracks/<slug>/…` của từng repo track tại commit đã ghim (cùng các gọi REST như `GithubContentSource`); báo lỗi khi repo track chứa thư mục track khác slug, commit không đủ 40 ký tự hex, hoặc slug trùng |
| `GitlabContentSource`, `TarballContentSource` | tương lai | |

Cấu hình (env): `CONTENT_SOURCE=local|github|registry` (`registry` đọc `CONTENT_REPO` như registry), `CONTENT_LOCAL_DIR`, `CONTENT_REPO` (vd `hcmute-dsc/learning-hub-content`), `CONTENT_BRANCH`, `CONTENT_GITHUB_TOKEN` (tuỳ chọn).

Thay đổi cấu trúc thư mục chỉ ảnh hưởng parser + schema trong `@hub/content`, và có `contentSpecVersion` trong `tracks/…` hoặc file gốc `content.config.yaml` để hỗ trợ nhiều phiên bản schema.

## 9. Import tài liệu hiện có

| Nguồn | Cách import | Việc cần làm | Trạng thái |
| --- | --- | --- | --- |
| `sql-challenge/lessons/*.md` (30 bài + 3 ôn tập) | Script `tools/import-sql-challenge`: mỗi file → `lessons/NN-slug.md` giữ nguyên Markdown, tự sinh front-matter (`title` từ H1, `objectives` từ "Sau bài này bạn có thể", `prerequisites` từ "Cần biết trước"); ngày ôn tập → module riêng | Tách bài tập ở cuối mỗi bài thành `exercise.yaml` (`self_check` trước, `code` cho một số bài chọn lọc); chuyển ảnh `lessons/img` vào `assets/`; dataset DSC Shop nằm ở `tracks/sql-30-days/setup` (bài SQL không cần repo nộp bài) | Verified (cấu trúc bài); phần bài tập cần đọc từng bài |
| `html-css/src/data/exercises.json` | Script convert → `exercise.yaml` | Cần đọc file để ánh xạ trường; xác nhận nguồn/tác giả trong mô tả PR (§10) | Partially verified |
| `mentoring-program/src/diagrams/*.ts` | Giữ nguyên ở MVP; P2 chuyển roadmap thành YAML | — | Verified |
| `it-quiz` | Ánh xạ ngân hàng câu hỏi → `quiz` | Xác nhận định dạng; xác nhận nguồn/tác giả trong mô tả PR (§10) | Unknown |
| Study Jam Git & GitHub (slide/Tài liệu) | Viết lại thành track `git-github-basics` | Tìm tài liệu gốc | Requires human confirmation |

Quy trình import: chạy script → PR → validate → maintainer rà soát từng track → publish. Ghi `source.repo/commit` để truy vết. Không xóa site VitePress cho đến khi hub phục vụ track tương đương.

## 10. Giấy phép
**Đã chốt (16/11/2026, giao tech lead quyết):**
- Nội dung **import giữ giấy phép gốc**: sql-challenge là MIT → track `sql-30-days` dùng `license: MIT`, giữ ghi nhận tác giả (`authors`) và link nguồn (`source`).
- Nội dung **mới** mặc định **CC BY-SA 4.0** cho văn bản/hình, **MIT** cho mã mẫu (ghi tại `LICENSE` và từng file qua `license`).
- Trước khi import tài liệu bên thứ ba (it-quiz, dữ liệu html-css, …), người import **xác nhận nguồn/tác giả trong mô tả PR**; maintainer không merge nếu thiếu.
