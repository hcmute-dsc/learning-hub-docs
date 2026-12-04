# DESIGN-SYSTEM — chuẩn giao diện của Learning Hub

> Tài liệu này là **luật khi code giao diện** cho `apps/web`: token màu, thang chữ và khoảng cách, icon, component dùng chung, mẫu tương tác, câu chữ và checklist khả năng tiếp cận. [FRONTEND-DESIGN](FRONTEND-DESIGN.md) mô tả kiến trúc frontend; khi hai tài liệu nói khác nhau về giao diện, theo tài liệu này.
>
> Nguồn: issue [learning-hub#236](https://github.com/hcmute-dsc/learning-hub/issues/236) và đợt audit UX ngày 02/12/2026. Đợt audit đếm được khoảng 25 kiểu nút chính, 9 giá trị bo góc, emoji làm icon ở 81 file, và màu cam mang 5–6 nghĩa.

**Ở đâu trong code**

| Thứ | Chỗ |
| --- | --- |
| Token màu | `apps/web/src/app/globals.css` (biến `--success`… và khối `@theme inline`) |
| Component | `apps/web/src/components/ui/` |
| Primitive shadcn/ui (Dialog, Menu, Tabs…) | `apps/web/src/components/ui/primitives/` (cấu hình: `apps/web/components.json`) |
| Nối tên màu shadcn sang token | khối "shadcn/ui bridge" trong `globals.css` |
| Xem mọi token và component, cả hai theme | trang `/admin/ui` (chỉ admin) |
| Chặn mẫu bị cấm trong CI | `scripts/check-ui-rules.mjs` + `scripts/ui-rules-baseline.json` |
| Nhãn tiếng Việt của enum | `apps/web/src/lib/labels.ts` |

**Áp dụng thế nào:** code mới theo tài liệu này ngay. Code cũ đổi dần theo các issue UX; không cần sửa hết một lần. Khi sửa một file cũ, đổi luôn phần mình chạm vào.

---

## 1. Nguyên tắc

1. **Rõ ràng hơn trang trí.** Mỗi phần tử trên màn hình phải giúp người học hiểu hoặc làm gì đó. Bỏ được mà không mất thông tin thì bỏ.
2. **Mỗi màn hình một hành động chính.** Chỉ một nút `primary`. Các hành động khác là `secondary` hoặc `ghost`.
3. **Màu theo nghĩa, không theo sở thích.** Chọn token theo nghĩa (`success`, `warning`…), không chọn theo tông màu (§2).
4. **Một icon, một nghĩa.** Icon lấy từ bảng cố định (§5), không dùng emoji thay icon.
5. **Mobile first.** Viết class cho điện thoại trước, rồi thêm `sm:`/`md:`/`lg:` (test `mobile-first.test.ts`).
6. **Ai cũng dùng được.** Đạt WCAG 2.2 AA (§9). Trạng thái luôn có chữ, không chỉ có màu.
7. **Viết như người hướng dẫn.** Dùng tiếng Việt đơn giản và xưng "bạn". Nói chuyện gì xảy ra và bước tiếp theo (§8).

### 1.1. Không "AI slop"

"AI slop" là các mẫu giao diện trông như do máy sinh ra hàng loạt: đẹp mắt lúc đầu nhưng không mang thông tin. Đừng dùng các mẫu sau:

| Đừng | Thay bằng | Ví dụ đã gặp trong Hub |
| --- | --- | --- |
| Emoji làm icon | `<Icon name="…" />` (§5) | 🛠️ vừa là "bài tập", vừa là "Quản trị", vừa là "báo lỗi" |
| Lưới thẻ giống hệt nhau cho mọi lựa chọn | Một khối chính nổi bật, các lựa chọn phụ thành một hàng link nhỏ | 5 thẻ "Bắt đầu từ đâu…" cùng cỡ ở `/dashboard`; "Tiếp tục học" bị chìm |
| Gradient, glow, xoay hoặc nhún khi hover mà không có lý do | Nền `surface` phẳng, viền `--border` | Emoji xoay `-rotate-6` khi hover thẻ |
| Animation trên nội dung chính | Chỉ animation phản hồi thao tác (§4) | `motion-fade-up` trên đề bài và panel "Làm bài" |
| Câu cổ vũ chung chung | Thông tin cụ thể | "Giữ vững phong độ nhé!" → "Tuần này: 7 bài" |
| Tiêu đề kiểu marketing ở trang công cụ | Tên trang ngắn | "**6 lộ trình** để bạn học bằng cách làm" → "Lộ trình học" |
| Nhãn phụ lặp lại tên menu | Bỏ hẳn | "🏆 BẢNG XẾP HẠNG" phía trên h1 "Bảng xếp hạng" |
| Lặp cùng một thông tin 2–3 lần trên một màn hình | Hiện một lần, ở chỗ hợp nhất | Bài kế tiếp vừa ở nút "Tiếp tục", vừa ở thẻ "Tiếp theo" |
| Badge không thêm thông tin, trông như nút | Chữ `muted` thường | Badge cam "6 kết quả" |
| Nhiều chú thích xám nhỏ | Một dòng mô tả, đặt đúng chỗ | "5 ngày có học" gắn vào ô "Lộ trình hoàn thành" |
| Empty state chỉ có emoji và câu cổ vũ | `EmptyState`: lý do + một hành động | 🌱 "Dự án đầu tiên có thể là của bạn!" |

---

## 2. Màu ngữ nghĩa

### 2.1. Sáu tone

| Tone | Nghĩa | Dùng cho | Không dùng cho |
| --- | --- | --- | --- |
| `brand` | Hành động chính, mục đang chọn, "đang làm" | Nút primary, link, tab đang mở, thẻ "Đang học" | Trình độ, vai trò, cảnh báo, "đã xong" |
| `success` | Đã xong, đạt | "Hoàn thành", "Đã lưu", "Đạt", thanh tiến độ 100% | Độ khó "Dễ" (dùng `neutral` hoặc `info`) |
| `warning` | Cần chú ý nhưng chưa hỏng | "Quá hạn", "Cần sửa", quiz chưa đạt | Lỗi thật (dùng `danger`) |
| `danger` | Lỗi, thao tác phá hủy | Lỗi form, lỗi API, nút "Xóa", "Gỡ" | Trạng thái "quá hạn" bình thường |
| `info` | Tin, ghi chú trung tính | Thông báo đợt học, mẹo | Hành động |
| `neutral` | Nhãn, metadata | Trình độ, loại bài, tag, "Chưa làm" | Thứ cần người dùng làm ngay |

**Luật:**
- **Cấm `orange-*` của Tailwind.** Nó gần trùng `brand-500` (#f0622d), nên "cảnh báo" nhìn như "hành động chính". Cảnh báo dùng `warning` (amber). CI chặn `orange-*` mới (§10).
- Không dùng `green-*` lẫn `emerald-*` cho "thành công". Dùng `success`.
- Nhóm nhãn cùng loại mà cần phân biệt (vai trò Mentor / Biên tập / Ban chủ nhiệm; trình độ) thì dùng tone khác nhau hoặc `neutral` kèm chữ. Không cho cả nhóm cùng màu `brand`.
- Màu chỉ nhắc lại nghĩa đã có trong chữ hoặc icon (WCAG 1.4.1).

### 2.2. Bốn vai trò của mỗi tone

Mỗi tone có 4 class Tailwind. Biến thể tối nằm trong biến CSS, nên component **không cần `dark:`**.

| Vai trò | Class | Dùng cho |
| --- | --- | --- |
| chữ | `text-<tone>` | Chữ và icon |
| nền nhạt | `bg-<tone>-soft` | Nền badge, alert |
| viền | `border-<tone>-line` | Viền trên nền nhạt |
| nền đặc | `bg-<tone>-solid` | Nền dưới chữ trắng (nút, chấm trạng thái) |

Ngoài ra có `bg-brand-solid-hover` và `bg-danger-solid-hover` cho nút. Các token cũ vẫn dùng như trước: `--bg`, `--surface`, `--text`, `--muted`, `--border` và thang `brand-50…700`.

### 2.3. Giá trị và độ tương phản

Tỉ lệ tương phản đo theo WCAG 2.x. Chữ cần ≥ 4,5:1 (AA). "Chữ / surface" đo trên `--surface` (#ffffff sáng, #161b22 tối). "Chữ / soft" là chữ đặt trên nền nhạt của chính tone đó. "Trắng / solid" là chữ trắng trên nền đặc.

**Theme sáng**

| Tone | chữ | soft | line | solid | Chữ / surface | Chữ / soft | Trắng / solid |
| --- | --- | --- | --- | --- | --- | --- | --- |
| brand | `#be3d0e` | `#fef1ec` | `#fbd9cc` | `#be3d0e` | 5,44 | 4,92 | 5,44 |
| success | `#15803d` | `#f0fdf4` | `#bbf7d0` | `#15803d` | 5,02 | 4,79 | 5,02 |
| warning | `#b45309` | `#fffbeb` | `#fde68a` | `#b45309` | 5,02 | 4,84 | 5,02 |
| danger | `#b91c1c` | `#fef2f2` | `#fecaca` | `#b91c1c` | 6,47 | 5,91 | 6,47 |
| info | `#0369a1` | `#f0f9ff` | `#bae6fd` | `#0369a1` | 5,93 | 5,57 | 5,93 |
| neutral | `#5b6475` | `#f1f3f7` | `#e3e7ef` | `#475569` | 5,96 | 5,36 | 7,58 |

**Theme tối** (solid giữ như theme sáng)

| Tone | chữ | soft | line | Chữ / surface | Chữ / soft |
| --- | --- | --- | --- | --- | --- |
| brand | `#f39a77` | `#372624` | `#6d3726` | 7,99 | 6,62 |
| success | `#4ade80` | `#18352b` | `#1b5f3a` | 9,93 | 7,61 |
| warning | `#fbbf24` | `#372f1f` | `#6f4f19` | 10,36 | 7,92 |
| danger | `#f87171` | `#372127` | `#6d2b30` | 6,25 | 5,39 |
| info | `#38bdf8` | `#153040` | `#135272` | 8,07 | 6,41 |
| neutral | `#9aa4b2` | `#2a3038` | `#4b525c` | 6,86 | 5,28 |

Nền `soft` của theme tối là màu tone pha 15% trên `--surface`; `line` pha 40%. Muốn đổi một giá trị: đổi trong `globals.css`, đo lại cả ba cột (ví dụ bằng WebAIM Contrast Checker), rồi cập nhật bảng này.

---

## 3. Chữ, khoảng cách, bo góc, bóng

### 3.1. Thang chữ

| Vai trò | Class | Ghi chú |
| --- | --- | --- |
| Tiêu đề trang (h1) | `text-2xl font-bold sm:text-3xl` | Dùng `PageHeader`. Chỉ trang chủ có hero lớn hơn |
| Tiêu đề khối (h2) | `text-xl font-semibold` | |
| Tiêu đề thẻ (h3) | `text-base font-semibold` hoặc `text-lg` | |
| Nội dung | `text-base` (16px) | Bài học, đề bài |
| Phụ, mô tả, nút, ô nhập | `text-sm` (14px) | Mô tả dùng thêm `muted` |
| Nhỏ nhất | `text-xs` (12px) | Badge, chú thích. **Không** dùng `text-[10px]`, `text-[11px]` |

Font: `font-sans` (font hệ thống) cho chữ; `font-mono` cho code, mã, slug và số đếm cần thẳng hàng. Độ rộng dòng đọc tối đa khoảng `max-w-3xl`.

Nhãn kiểu dòng lệnh (`PromptLabel`, §6.9) cũng dùng `font-mono`, nhưng chỉ cho **nhãn ngắn** (breadcrumb, dòng trạng thái, số liệu). Đoạn văn, nội dung bài và đề bài luôn dùng `font-sans`.

### 3.2. Khoảng cách

Theo lưới 4px của Tailwind. Chỉ dùng các bậc sau:

| Bậc | Dùng cho |
| --- | --- |
| `gap-1`, `gap-1.5` (4–6px) | Icon cạnh chữ, chip trong một hàng |
| `gap-2` (8px) | Các nút trong một nhóm |
| `gap-3`, `p-3` (12px) | Trong thẻ nhỏ, ô form |
| `gap-4`, `p-4` (16px) | Lưới thẻ, padding thẻ thường; lề trang trên điện thoại |
| `space-y-6` (24px) | Giữa các khối của một trang |
| `space-y-8` (32px) | Giữa các phần lớn |

### 3.3. Bo góc

Chỉ có 3 giá trị:

| Class | Dùng cho |
| --- | --- |
| `rounded-lg` | Control: nút, ô nhập, select, alert, ô nhỏ |
| `rounded-2xl` | Thẻ, khối `surface`, empty state, dialog |
| `rounded-full` | Chip, badge, avatar, chấm trạng thái |

Không dùng `rounded`, `rounded-md`, `rounded-xl`, `rounded-3xl` trong code mới.

### 3.4. Bóng đổ

| Class | Dùng cho |
| --- | --- |
| (không bóng) | Mặc định. Thẻ phân tách bằng viền `--border` |
| `shadow-sm` | Nút primary và danger; thẻ nổi nhẹ trên nền `--bg` |
| `shadow-lg` / `shadow-xl` | Chỉ cho lớp nổi: menu, popover, dialog |

Không dùng glow màu (`shadow-brand-*`) và không dùng bóng để trang trí.

---

## 4. Chuyển động

- **Chỉ dùng animation để phản hồi thao tác:** nút lún khi bấm (`press`), huy hiệu mới bật ra (`motion-pop`), thanh tải trang (`nav-progress-bar`), icon `loading` quay khi đang chờ.
- **Không** dùng animation cho nội dung chính. Code mới không gắn `motion-fade-up` vào đề bài, bài học, panel hay danh sách chính, và không có thẻ xoay hoặc nhún khi hover. `lift` chỉ dùng cho thẻ là link.
- Thời lượng: 100–200 ms cho phản hồi, tối đa 350 ms. Không dùng delay so le cho cả danh sách dài.
- `prefers-reduced-motion: reduce` tắt mọi animation và transition (`globals.css`). Animation mới không được vượt qua luật này (không dùng `!important` riêng).
- Không có gì nhấp nháy quá 3 lần mỗi giây (WCAG 2.3.1).

---

## 5. Icon

- Bộ icon: [`lucide-react`](https://lucide.dev) (icon nét). Luôn dùng qua `<Icon name="…" />` trong `components/ui/Icon.tsx`. Không import lucide trực tiếp trong trang, để bảng nghĩa còn là nguồn duy nhất.
- **Một tên, một nghĩa, một icon.** Bảng nằm trong `components/ui/icon-meanings.ts`. Test `icon-meanings.test.ts` kiểm không có icon hay nghĩa nào bị dùng hai lần. Cần nghĩa mới thì thêm một dòng vào cả `icon-meanings.ts` lẫn `Icon.tsx`; không mượn icon đang có nghĩa khác.
- Icon mặc định có `aria-hidden`: chữ bên cạnh mang nghĩa. Icon đứng một mình (nút chuông, nút đóng) phải có `label` hoặc nút chứa nó phải có `aria-label`.
- Cỡ: `sm` (16px) cạnh `text-xs`/`text-sm`; `md` (20px) cạnh chữ thường; `lg` (32px) trong empty state. Màu lấy từ chữ (`currentColor`), nên đặt `text-success`… ở thẻ cha.
- **Emoji chỉ dùng cho huy hiệu** (`components/achievements`, `achievements.ts`): đó là "phần thưởng". Ở mọi chỗ khác, emoji không được làm icon (CI chặn trong `components/`, §10). Ký tự chữ như `✓ → ↗ ©` không phải emoji, dùng được trong câu chữ.
- **Lục giác của track** (`HexIcon`, luật trong `lib/track-icon.ts` `trackVisual`): màu và nhãn theo **chủ đề** (SQL `info`, Docker `warning`, Git `brand`…), còn **trình độ** viết bằng số dưới nhãn: `1` cơ bản, `2` trung cấp, `3` nâng cao (`level` trong `track.yaml`). Nhờ vậy các track cùng chủ đề vẫn một màu nhưng khác nhau bằng chữ, không chỉ bằng màu (learning-hub#317). Mọi chỗ hiện lục giác của track đều gọi `trackVisual`, không tự chọn nhãn hay màu.

| Tên | Icon lucide | Nghĩa |
| --- | --- | --- |
| `track` | Route | Lộ trình |
| `roadmap` | Map | Bản đồ học |
| `lesson` | BookOpen | Bài học |
| `exercise` | Wrench | Bài tập |
| `quiz` | ListChecks | Quiz |
| `project` | FolderGit2 | Dự án, trưng bày |
| `hint` | Lightbulb | Gợi ý |
| `locked` | Lock | Đang khóa |
| `done` | CircleCheck | Hoàn thành |
| `duration` | Clock | Thời lượng |
| `level` | Gauge | Trình độ |
| `streak` | Flame | Chuỗi ngày học |
| `review` | MessageSquareText | Review, nhận xét của mentor |
| `mentoring` | Handshake | Mentoring |
| `qa` | MessagesSquare | Hỏi đáp |
| `leaderboard` | Trophy | Bảng xếp hạng |
| `certificate` | Award | Chứng nhận |
| `member` | User | Thành viên, hồ sơ |
| `admin` | Settings2 | Quản trị |
| `settings` | SlidersHorizontal | Cài đặt tài khoản |
| `notification` | Bell | Thông báo |
| `report` | Flag | Báo lỗi nội dung |
| `info` | Info | Thông tin |
| `warning` | TriangleAlert | Cảnh báo, cần chú ý |
| `error` | CircleAlert | Lỗi |
| `check` | Check | Đã lưu, đã chọn |
| `loading` | LoaderCircle | Đang tải (tự quay) |
| `empty` | Inbox | Chưa có gì (empty state) |
| `search` | Search | Tìm |
| `filter` | ListFilter | Lọc |
| `add` | Plus | Thêm, tạo |
| `edit` | Pencil | Sửa |
| `delete` | Trash2 | Xóa, gỡ |
| `close` | X | Đóng, bỏ |
| `copy` | Copy | Chép |
| `external` | ExternalLink | Mở trang ngoài Hub |
| `next` | ArrowRight | Đi tiếp, xem thêm |
| `back` | ArrowLeft | Quay lại |
| `expand` | ChevronDown | Mở rộng, menu |

---

## 6. Component (`apps/web/src/components/ui/`)

Logic chọn class nằm trong file thuần, có unit test (`button-styles.ts`, `tone.ts`, `form-field.ts`, `icon-meanings.ts`). Component chỉ ghép class với markup. Xem trực tiếp ở `/admin/ui`.

### 6.0. Thư viện nền: shadcn/ui

Quyết định ngày 02/12/2026 ([learning-hub#285](https://github.com/hcmute-dsc/learning-hub/issues/285)), sau khi so sánh antd, PrimeReact và shadcn/ui:

- **[shadcn/ui](https://ui.shadcn.com) là nền chính.** Component dựng trên Radix (đã lo bàn phím, focus, ARIA), code được chép vào `components/ui/primitives/` nên sửa được như code của mình. Màu lấy từ token qua khối "shadcn/ui bridge" trong `globals.css`, nên tự theo thương hiệu và theme tối.
  - Lý do: hợp với Next 15, Tailwind 4 và Server Components; trang thường không tải thêm JS; giao diện mang nhận diện riêng của CLB.
- **PrimeReact chỉ dùng cho component chuyên biệt** khi shadcn/ui không có và tự làm thì tốn nhiều công, ví dụ bảng dữ liệu phức tạp ở trang quản trị. Khi đó:
  - ghi lý do trong PR;
  - bọc component trong `components/ui/` trước, trang chỉ import bản bọc.
- **Không dùng antd, MUI** hay bộ thứ hai cho cùng một loại component.
- **Mỗi loại chỉ có một bộ:** một Button, một Dialog, một Select, một Dropdown… Hai bộ cùng loại làm giao diện mất nhất quán.
  - Button là `components/ui/Button` (§6.1). Không thêm Button của shadcn: các primitive cần nút đều dùng `buttonClass`.
  - Ô nhập là `controlClass` (§6.7). `Input`, `Textarea`, `Select` của primitives cũng dùng nó.
- **CI chặn** import `radix-ui`, `@radix-ui/*`, `primereact`, `antd`, `@mui/*` ngoài `components/ui/` (§10).

### 6.1. `Button` và `ButtonLink`

| Prop | Giá trị | Mặc định |
| --- | --- | --- |
| `variant` | `primary`, `secondary`, `ghost`, `danger` | `primary` |
| `size` | `sm`, `md` | `md` |
| `block` | `true` thì rộng hết khung | `false` |
| `type` (`Button`) | `button`, `submit`, `reset` | **`button`**: nút gửi form phải ghi `type="submit"` |
| còn lại | mọi prop của `<button>` / `next/link` | |

- `primary`: hành động chính, tối đa một nút trên màn hình.
- `secondary`: hành động phụ, **nút lọc** ("Lọc"), "Hủy" trong dialog.
- `ghost`: hành động nhẹ trong danh sách hoặc thanh công cụ.
- `danger`: chỉ cho thao tác xóa, gỡ, khóa. Luôn đi cùng xác nhận (§7.3).
- `ButtonLink` cho link trông như nút (nó điều hướng, nên là `<a>`). Không dùng `<button onClick={router.push}>`.
- Cỡ: cao 44px trên điện thoại (`min-h-11`); từ `sm` gọn lại 32px (`sm`) hoặc 40px (`md`).
- Đang gửi: tắt nút (`disabled`), đổi chữ ("Đang gửi…") và đặt `aria-busy`.

### 6.2. `Badge`

Props: `tone` (6 tone, mặc định `neutral`), `icon?` (tên icon), `children`. Dùng cho trạng thái hoặc nhãn ngắn, không bấm được. Không dùng badge cho số đếm thông thường ("6 kết quả" là chữ `muted`).

### 6.3. `Icon`

Props: `name` (bắt buộc), `size` (`sm | md | lg`, mặc định `md`), `label?` (có thì đọc như ảnh), `className?`. Xem §5.

### 6.4. `PageHeader`

Props: `title`, `description?`, `actions?`. Dùng ở đầu mọi trang, trừ trang chủ. Trên điện thoại, `actions` xuống dưới tiêu đề. Không đặt nhãn phụ, emoji hay banner gradient phía trên h1.

### 6.5. `EmptyState`

Props: `icon?` (mặc định `empty`), `title`, `description?`, `action?` (thường là `ButtonLink`). Dùng khi danh sách rỗng. `title` nói **vì sao** rỗng; `action` là bước tiếp theo. Khi rỗng do bộ lọc, hành động là "Bỏ lọc".

### 6.6. `Alert`

Props: `tone` (`info | success | warning | danger`, mặc định `info`), `title?`, `children?`, `className?`. Mỗi tone có icon cố định. `danger` có `role="alert"` (đọc ngay); các tone còn lại có `role="status"` (đọc khi rảnh).

Dùng cho kết quả của một thao tác (lỗi API sau khi gửi, "Đã lưu") hoặc trạng thái của cả trang. Lỗi của một ô nằm dưới ô đó (`FormField`), không nằm trong Alert. `ProblemAlert` sẽ chuyển sang dùng phần hiển thị của `Alert`.

### 6.7. `FormField` và `controlClass`

Props: `id`, `label`, `hint?`, `error?`, `required?`, `children` là một hàm nhận props của control:

```tsx
<FormField id="code" label="Mã đợt" hint="Chữ thường, số và dấu gạch ngang." error={errors.code}>
  {(p) => <input {...p} name="code" className={controlClass(!!errors.code)} />}
</FormField>
```

`FormField` tự gắn `id`, `aria-describedby` (lỗi trước, gợi ý sau), `aria-invalid` và `required`. Lỗi hiện dưới ô với `role="alert"`. `controlClass(invalid)` cho input, select và textarea cùng một kiểu (cao 44px trên điện thoại, viền `danger` khi sai).

### 6.8. Primitive shadcn/ui (`components/ui/primitives/`)

Import thẳng từ file tương ứng, ví dụ `import { Dialog, DialogContent } from '@/components/ui/primitives/dialog'`. Cách dùng chi tiết xem [tài liệu shadcn/ui](https://ui.shadcn.com/docs/components) và ví dụ ở `/admin/ui` (`components/admin/PrimitivesShowcase.tsx`).

| Cần | Dùng | Ghi chú |
| --- | --- | --- |
| Hộp thoại có form, nội dung dài | `Dialog` | Nút "Đóng" ở chân: `DialogFooter showCloseButton`. |
| Hỏi lại trước thao tác phá hủy | `AlertDialog` | `AlertDialogAction variant="danger"` + `AlertDialogCancel` ("Hủy"). Xem §7.3. |
| Panel trượt bên cạnh (chi tiết một mục, bộ lọc trên điện thoại) | `Sheet` | |
| Menu thao tác của một dòng hoặc một thẻ | `DropdownMenu` | Mục phá hủy: `DropdownMenuItem variant="destructive"`. |
| Nội dung nhỏ nổi lên khi bấm (bộ lọc, chọn nhanh) | `Popover` | |
| Giải thích nút chỉ có icon | `Tooltip` | Nút vẫn cần `aria-label`; tooltip không thay nhãn. `TooltipProvider` đã có ở root layout. |
| Báo kết quả ngắn sau thao tác | `toast.success(...)` từ `sonner` | `<Toaster />` đã có ở root layout. Xem §7.2. |
| Chuyển giữa các phần cùng trang (Windows/macOS/Linux) | `Tabs` | `tab-strip.ts` cũ đổi dần sang đây. |
| Câu hỏi thường gặp, phần ẩn/hiện | `Accordion` | |
| Ô nhập | `Input`, `Textarea`, `Select`, `Checkbox`, `RadioGroup`, `Switch`, `Label` | Đặt trong `FormField` để có nhãn, gợi ý, lỗi. |
| Bảng | `Table` | Trên điện thoại vẫn dùng `.stack-table` cho bảng nhiều cột. |
| Phân trang, đường dẫn | `Pagination`, `Breadcrumb` | |
| Khung nội dung, tiến độ | `Card`, `Progress` | |
| Đang tải | `Skeleton` | Cùng kích thước với nội dung thật. Xem §7.5. |
| Đường kẻ phân cách | `Separator` | |

Primitive giữ các class `dark:` sẵn có của shadcn (ví dụ `dark:bg-input/30`) vì chúng chỉ dùng tên màu trong khối bridge; luật "không `dark:`" ở §10 áp cho component tự viết.

Chữ mặc định đã là tiếng Việt ("Đóng", "Trang trước", "Phân trang"…). Khi thêm primitive mới thì dịch luôn các nhãn ẩn (`sr-only`, `aria-label`).

Còn làm ở issue riêng: chuyển các hộp thoại tự viết (`components/admin/ConfirmDialog.tsx`, `RoadmapPanel`, `QaForms`…) sang `Dialog`, `AlertDialog` hoặc `Sheet`.

### 6.9. `PromptLabel` và `PromptGlyph`

Nhãn ngắn kiểu dòng lệnh, nối các trang trong với chất "terminal" của hero trang chủ ([learning-hub#318](https://github.com/hcmute-dsc/learning-hub/issues/318)). File `components/ui/PromptLabel.tsx`, helper thuần `prompt-label.ts`.

- `PromptLabel`: props `symbol?` (`$` mặc định, `~/`, `/`, `>`), `className?`, `children`. Ví dụ `<PromptLabel className="muted">12 bài học, 8 bài tập</PromptLabel>` hiện `$ 12 bài học, 8 bài tập`.
- `PromptGlyph`: chỉ ký hiệu, màu `text-brand`. Dùng khi tự ghép, như trong `Breadcrumbs`.
- `Breadcrumbs prompt`: đường dẫn hiện dạng `~/Lộ trình/Tên track/Module $`. Đang dùng ở breadcrumb trang bài học, trang bài tập và header track; các trang khác giữ kiểu `›`.

Quy tắc:

- Ký hiệu (`$`, `~/`, `/`) luôn có `aria-hidden="true"`, để trình đọc màn hình chỉ đọc tên mục, không đọc "dollar", "tilde". Ý nghĩa phải nằm ở chữ, không nằm ở ký hiệu.
- Chỉ cho nhãn ngắn một dòng. Không dùng cho đoạn văn, nút hay tiêu đề.
- Nhãn dài tự xuống dòng (`break-words`), không tràn ngang ở 375px.

---

## 7. Mẫu dùng chung

### 7.1. Form và lỗi tại ô

- Mọi ô có `label` nhìn thấy được; không dùng placeholder thay label.
- Ô có định dạng riêng thì ghi gợi ý **trước khi** người dùng nhập ("Chữ thường, số và dấu gạch ngang. Không đổi được sau khi tạo.").
- Kiểm tra bằng code của mình, với `noValidate` trên form và câu lỗi tiếng Việt. Không để câu mặc định của trình duyệt ("Please match the requested format").
- Khi gửi mà có lỗi:
  - hiện lỗi dưới từng ô (`FormField error`);
  - focus vào ô sai đầu tiên;
  - lỗi `errors[].path` từ API được map sang ô tương ứng, bằng tên người dùng thấy ("Mốc 1", không phải `milestones.0`).
- Câu lỗi nói cách sửa: "Hãy nhập tên hiển thị", không chỉ "Không hợp lệ".
- Lỗi API chung dùng `Alert tone="danger"`, chỉ một câu tiếng Việt. Không in `title` tiếng Anh, tên trường kỹ thuật hay lỗi Zod thô. Lỗi ≥ 500 kèm mã yêu cầu (`requestId`) ở dòng nhỏ để báo Ban kỹ thuật.
- Nút gửi: tắt khi đang gửi và đổi chữ. Nếu nút bị tắt vì thiếu dữ liệu, ghi lý do bên cạnh.

### 7.2. Thông báo thành công

- Sau khi gửi thành công, luôn nói ra: `Alert tone="success"`, dòng "✓ Đã lưu" trong vùng `aria-live="polite"`, hoặc toast (`toast.success("Đã lưu hồ sơ")`) khi trang không đổi chỗ. Không chỉ xóa trắng form. Lỗi cần sửa ở ô nào thì hiện tại ô đó, không dùng toast.
- Câu cụ thể: "Đã gửi câu hỏi", "Đã gửi góp ý (2/3 bài hôm nay)".
- Công tắc tự lưu: ghi rõ "Các tùy chọn dưới đây được lưu ngay khi bạn bấm", và báo "Đã lưu" cạnh công tắc sau khi API trả về thành công.

### 7.3. Xác nhận trước thao tác phá hủy

- Xóa, gỡ, hủy kết nối, bỏ nhận review, kết thúc vai trò: **luôn** hỏi lại bằng `AlertDialog` (§6.8). **Không dùng `window.confirm`**: hộp thoại gốc ghi "OK/Cancel" theo ngôn ngữ trình duyệt (CI chặn, §10).
- Tiêu đề là câu hỏi cụ thể: "Gỡ dự án "Todo API" khỏi trang trưng bày?". Nội dung nói hậu quả và có hoàn tác được không.
- Nút xác nhận là **động từ** ("Gỡ dự án", "Bỏ nhận", "Xóa đợt"), variant `danger`. Nút còn lại là "Hủy", variant `secondary`.
- Thao tác hoàn tác được (ẩn, lưu trữ) có thể bỏ hộp thoại nếu có nút "Hoàn tác" ngay sau đó.

### 7.4. Empty state

Dùng `EmptyState`. Gồm icon nét, một câu nói lý do, và một hành động tiếp theo. Rỗng vì bộ lọc thì hành động là "Bỏ lọc". Rỗng vì chưa có dữ liệu thì chỉ cách tạo hoặc nơi nên đi. Không dùng emoji và câu cổ vũ.

### 7.5. Đang tải

- Trang server render: thanh `NavProgress` ở đầu trang là đủ.
- Không thêm `loading.tsx` cho route có luồng "nút → API → `router.refresh`", vì nó làm mất nội dung đang xem.
- Khối tải chậm trong trang: `Skeleton` cùng kích thước với nội dung thật, hoặc `Icon name="loading"` kèm chữ "Đang tải…".
- Nút đang chạy: đổi chữ và đặt `aria-busy`, không chỉ hiện spinner.

### 7.6. Lỗi

- Lỗi trong form: §7.1.
- Lỗi trang (`error.tsx`) nói ba điều:
  - chuyện gì xảy ra;
  - nút "Thử lại";
  - nơi xin hỗ trợ, kèm mã lỗi nếu có (chỉ hiện câu "gửi mã này" khi thật sự có mã).

  Có link "Về Bảng điều khiển".
- 404 và 403: nói rõ trang không có hoặc bạn không có quyền, và có link về trang hợp lý.

### 7.7. Điều hướng

- Mỗi trang có đúng một h1 (`PageHeader`). Tiêu đề tab trình duyệt (`metadata.title`) khớp h1.
- Tên tab và mục menu trùng tên trang mà nó mở ("Báo lỗi" mở trang "Báo lỗi nội dung" thì đổi một trong hai cho khớp).
- Mục đang mở dùng `brand` và `aria-current="page"`.
- Link ra site khác có icon `external` và nói rõ đích ("Mở trang Mentoring").
- Trang sâu (bài học, bài tập) có đường về lộ trình chứa nó.

### 7.8. Màn hình 375px

- Thiết kế và kiểm ở 375px trước. Không có cuộn ngang ở cấp trang (test `mobile-first.test.ts` chặn độ rộng cố định lớn hơn 20rem khi không có breakpoint).
- Lề trang 16px (`px-4`). Lưới thẻ một cột trên điện thoại, nhiều cột từ `sm`/`lg`.
- Bảng dữ liệu dùng `.stack-table`: mỗi hàng thành một thẻ trên điện thoại.
- Nhóm nút được xuống dòng (`flex-wrap`). Chữ dài được ngắt (`min-w-0`, `break-words`).
- Không dùng `max-*:` hay `@media (max-width)`.

### 7.9. Vùng chạm

- Mọi thứ bấm được cao ít nhất **44px trên điện thoại** (`min-h-11`), từ `sm` có thể gọn hơn. Tối thiểu tuyệt đối 24×24px (WCAG 2.5.8).
- Các vùng chạm cách nhau ít nhất 8px (`gap-2`).
- Link trong đoạn văn không cần 44px, nhưng không đặt hai link nhỏ sát nhau.

---

## 8. Câu chữ

### 8.1. Giọng văn

- Xưng "bạn", câu ngắn, động từ đứng đầu nút ("Lưu hồ sơ", "Nộp bài", "Bỏ lọc").
- Nói thông tin cụ thể, không cổ vũ chung chung, không dùng dấu "!" để tạo hứng khởi.
- Tiếng Việt trước. Thuật ngữ kỹ thuật giữ tiếng Anh khi người học sẽ gặp lại nó ngoài đời (commit, pull request, Docker image), nhưng không dùng tiếng Anh cho khái niệm của Hub.
- Không lộ trạng thái nội bộ ("chưa được cấu hình gửi email"). Nói điều người dùng làm được ("Sắp có") hoặc ẩn đi.

### 8.2. Bảng thuật ngữ giao diện

| Dùng | Không dùng | Ghi chú |
| --- | --- | --- |
| lộ trình | track | Trong mọi nhãn, bộ lọc, cột bảng. `track` chỉ còn trong code và URL |
| chương | module | |
| bài học | lesson | |
| bài tập | exercise | Loại: Code, Quiz, Dự án, Tự kiểm tra |
| nộp bài | submit | |
| bài nộp | submission | |
| tiêu chí chấm | rubric | Ở mọi chỗ, kể cả form của mentor |
| góp ý chéo | peer review | |
| hỏi đáp | Q&A | |
| đợt học | cohort | |
| trưng bày dự án | showcase | |
| bản đồ học | roadmap | |
| huy hiệu | badge, achievement | |
| chứng nhận | certificate | |
| Cài đặt | | Chỉ cho `/settings` (tài khoản) |
| Chuẩn bị máy | Cài đặt | Trang cài công cụ của một lộ trình |
| Tiến độ | Báo cáo | Tab quản trị về tiến độ học |
| Báo lỗi nội dung | Báo cáo | Báo sai sót trong bài |
| Báo vi phạm | Báo cáo | Báo nội dung xấu trong Hỏi đáp, góp ý chéo |
| bài (đếm) | mục | "2/65 bài đã xong" |
| Mentoring (chương trình kèm cặp của CLB) | mentoring | Là site ngoài: ghi rõ và có icon `external` |

Nhãn của enum (trình độ, trạng thái, loại bài) chỉ viết một lần trong `apps/web/src/lib/labels.ts`.

### 8.3. Chính tả

- Dấu đặt kiểu mới, thống nhất: **hủy, xóa, hóa, khóa, thủy, tùy, quý**. Không viết "huỷ", "xoá", "hoá", "khoá", "tuỳ".
- Ngày `dd/mm/yyyy` ("07/12/2026"), giờ 24h ("14:30"). Số thập phân dùng dấu phẩy ("2,5 giờ").
- Dấu ba chấm là một ký tự "…". Không đặt ở cuối tiêu đề ("Bắt đầu từ đâu…" → "Bắt đầu từ đâu").
- Viết hoa chữ đầu câu và tên riêng; không viết hoa toàn bộ nhãn (dùng `uppercase` của CSS nếu thật cần).

---

## 9. Checklist WCAG 2.2 AA cho mỗi PR giao diện

Chép phần liên quan vào PR và đánh dấu. Mẫu PR có mục "Theo DESIGN-SYSTEM".

**Nhìn thấy**
- [ ] Chữ ≥ 4,5:1, chữ lớn và viền control ≥ 3:1, ở **cả hai theme** (1.4.3, 1.4.11). Dùng token ở §2 là đạt sẵn.
- [ ] Trạng thái có chữ hoặc icon, không chỉ màu (1.4.1).
- [ ] Phóng to 200% và ở 375px không mất nội dung, không cuộn ngang (1.4.4, 1.4.10).
- [ ] Không có chữ nhỏ hơn 12px.

**Bàn phím và focus**
- [ ] Làm được mọi thao tác chỉ bằng bàn phím, thứ tự Tab hợp lý (2.1.1, 2.4.3).
- [ ] Focus luôn thấy rõ và không bị header dính che (2.4.7, 2.4.11).
- [ ] Dialog: focus vào dialog khi mở, Esc để đóng, focus trả về nút đã mở nó.

**Chạm và chuột**
- [ ] Vùng chạm ≥ 24×24px; trên điện thoại ≥ 44px theo chuẩn Hub (2.5.8).
- [ ] Thao tác kéo có cách khác bằng một lần bấm (2.5.7).

**Cấu trúc và tên**
- [ ] Một h1, heading đúng thứ tự, có landmark (1.3.1, 2.4.6).
- [ ] Mọi control có tên đọc được: label, `aria-label` cho nút chỉ có icon (4.1.2, 2.5.3: tên đọc chứa chữ nhìn thấy).
- [ ] Icon trang trí có `aria-hidden` (component `Icon` đã làm sẵn).
- [ ] `metadata.title` mô tả trang (2.4.2).

**Form và thông báo**
- [ ] Lỗi gắn với ô (`aria-invalid`, `aria-describedby`), nói cách sửa, focus vào ô sai đầu tiên (3.3.1, 3.3.3).
- [ ] Có label hoặc gợi ý trước khi nhập (3.3.2).
- [ ] Không bắt nhập lại thông tin đã nhập trong cùng luồng (3.3.7).
- [ ] Kết quả gửi (thành công, lỗi) được đọc qua `role="status"` hoặc `role="alert"` (4.1.3).
- [ ] Thao tác phá hủy có xác nhận (3.3.4).

**Chuyển động**
- [ ] Animation mới tắt được bằng `prefers-reduced-motion`, không nhấp nháy (2.3.1, 2.3.3).

**Kiểm**
- [ ] Đã xem ở 375px và desktop, theme sáng và tối (dùng `/admin/ui` cho component).
- [ ] Đã thử bằng bàn phím; nếu được, chạy axe DevTools trên trang đã đổi.

---

## 10. Giữ chuẩn

- **CI (`scripts/check-ui-rules.mjs`)** chạy cạnh `check-boundaries` và trong `pnpm lint`. Script fail khi code mới có:
  - class Tailwind `orange-*` trong `apps/web/src`;
  - `window.confirm` trong `apps/web/src`;
  - emoji trong `apps/web/src/components`, trừ `components/achievements`;
  - import thư viện UI (`radix-ui`, `@radix-ui/*`, `primereact`, `antd`, `@mui/*`) ngoài `apps/web/src/components/ui/` (§6.0).
  - màu Tailwind thô có số (`bg-red-50`, `text-gray-600`…) trong file `.ts`/`.tsx`: dùng token theo nghĩa (§2);
  - mã màu viết tay trong class (`bg-[#123456]`);
  - class `dark:` ngoài `components/ui/primitives`: token đã tự đổi theo theme;
  - import `lucide-react` ngoài `components/ui`: dùng `<Icon name="…" />` (§5).

  Comment không bị tính.
- **Luật ngắn cho người và AI agent:** [`apps/web/AGENTS.md`](https://github.com/hcmute-dsc/learning-hub/blob/main/apps/web/AGENTS.md) tóm tắt tài liệu này. Claude Code, Codex, Cursor và Copilot tự đọc file đó khi sửa code trong `apps/web`. Đổi luật ở đây thì sửa file đó trong cùng đợt.
- **Baseline chỉ giảm.** Code cũ đang vi phạm nằm trong `scripts/ui-rules-baseline.json` (số lần theo từng file). Thêm vi phạm thì CI fail. Sửa bớt thì CI cũng fail, kèm lời nhắc chạy:

  ```bash
  node scripts/check-ui-rules.mjs --update
  ```

  Lệnh này hạ baseline; commit file baseline trong cùng PR. Người review kiểm diff của baseline: nó chỉ được giảm.
- **Trang `/admin/ui`** (chỉ admin) hiện mọi token và component, có nút đổi theme Sáng/Tối tạm thời. Đổi token hay component thì xem trang này ở 375px và cả hai theme.
- **Test có sẵn:**
  - `named-groups.test.ts`: chỉ dùng group có tên (`group/row`);
  - `mobile-first.test.ts`: mobile first;
  - test của từng helper trong `components/ui`.
- **Thêm primitive shadcn/ui:** trong `apps/web`, chạy `npx shadcn@latest add <tên>` (file vào `components/ui/primitives/`). Sau đó:
  1. Bỏ Button của shadcn nếu lệnh thêm vào; đổi sang `buttonClass`.
  2. Dịch nhãn ẩn sang tiếng Việt.
  3. Kiểm màu chỉ dùng tên trong khối "shadcn/ui bridge"; thiếu thì thêm một dòng nối sang token, không đặt màu riêng.
  4. Thêm ví dụ vào `PrimitivesShowcase.tsx` và một dòng vào bảng §6.8.
- **Thêm component mới vào `components/ui`:**
  1. Logic chọn class đặt trong file `.ts` thuần, kèm test.
  2. Component nhỏ, chỉ dùng token (không `dark:`, không `orange-*`).
  3. Thêm vào `/admin/ui`.
  4. Ghi props và "khi nào dùng" vào §6.
