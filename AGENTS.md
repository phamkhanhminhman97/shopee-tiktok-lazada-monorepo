<!-- workspace:start -->
> Repo này nằm trong `minhman-workspace`. Trước khi làm việc, đọc [`../../AGENTS.md`](../../AGENTS.md):
> quy tắc chung cho Claude Code, Codex, Antigravity và bộ nhớ chung ở `../../ai/`.
> Về git, an toàn và công cụ, file đó thắng nếu file này nói khác.
<!-- workspace:end -->

# shopee-tiktok-lazada-monorepo, chỉ dẫn cho agent

Bốn gói npm TypeScript gọi API của Shopee, TikTok Shop và Lazada. Repo **công khai**, tài liệu cho người dùng gói viết bằng tiếng Anh. Lần ra bản cuối là 12/10/2026, số trên npm khớp với repo (kiểm 02/01/2027).

| Thư mục trong `packages/` | Tên trên npm | Bản |
|---|---|---|
| `shopee-api-client` | `shopee-api-client` | 2.4.0 |
| `tiktokshops-api-client` | `tiktokshops-api-client` | 1.2.0 |
| `lazada-api-client` | `lazada-api-client` | 1.3.0 |
| `shopee-tiktok-lazada-api` | **`shopee-tiktokshops-lazada-api`** (khác tên thư mục) | 5.0.1, chỉ xuất lại ba gói trên |

## Đọc gì trước

| Việc | Đọc |
|---|---|
| Cách dùng gói, danh sách API | [`README.md`](README.md), README của từng gói |
| Đã đổi gì, giới hạn đã biết | `CHANGELOG.md` của từng gói (gói gộp không có) |
| Quy ước sửa mã, chọn patch, minor hay major | [`CONTRIBUTING.md`](CONTRIBUTING.md) |
| Ra bản mới | [`docs/RELEASE.md`](docs/RELEASE.md) |

## Bản đồ mã

Ba gói client cùng một cách xếp dưới `src/module/<sàn>/`.

| Chỗ | Chứa gì |
|---|---|
| `index.ts` | Lớp `ShopeeModule`, `TiktokModule`, `LazadaModule` và các hàm gọi thẳng |
| `submodules/` | Nhóm hàm theo mảng, ví dụ `tiktok.finance.*` |
| `api/` | Hàm gọi từng đường dẫn |
| `dto/request/`, `dto/response/` | Kiểu dữ liệu, tên trường giữ sát tài liệu của sàn |
| `common/` | Ký yêu cầu, thử lại, webhook |
| `test/fixtures/official-manifest.json` (ở gốc gói) | Danh sách API chính thức mà test đối chiếu |

**File sinh tự động, không sửa tay:** `*-official.*.ts` và `official-manifest.json` (`npm run sync:tiktok`, `sync:lazada`), `common/api-types.ts`, `official-manifest.json` và các file `buybox`, `business-insights`, `product-ssp` của Shopee (`npm run sync:shopee`, đầu file có dòng "Do not edit by hand"), `docs/API.md` của TikTok và Lazada (`npm run docs:api`). Các lệnh `sync:*` tải dữ liệu từ trang của sàn.

## Kiểm trước khi báo xong

Máy này chưa cài `node_modules` (02/01/2027), chạy `npm ci` trước. CI chạy trên Node 20, 22 và 24.

```sh
npm run check-all-in-one-deps
npm test                  # build từng gói rồi chạy test, test đọc dist/
npm run docs:api:check    # lỗi thì chạy npm run docs:api rồi commit kết quả
npm run pack:all          # chỉ chạy thử, không đăng
```

Chạy một file test: `npm run build:shopee && node --test packages/shopee-api-client/test/signing.test.js`.

## Push làm gì

- Push `main` chạy workflow `Release`. Có file trong `.changeset/` thì nó mở pull request "Version Packages", **merge pull request đó là đăng lên npm**. Không có changeset và các bản đã có trên npm thì không đăng gì.
- Đổi mã của gói thì thêm changeset. `npm run changeset` hỏi từng bước trên terminal, nên agent viết thẳng file `.changeset/<tên>.md` theo mẫu của công cụ. Chỉ merge pull request ra bản khi người dùng yêu cầu. Chỉ đổi tài liệu ở gốc repo thì không cần.
- Không chạy `npm run release`, `publish-*` hay `version-*` ở máy, trừ khi người dùng yêu cầu theo đường dự phòng trong `docs/RELEASE.md`.
- Gói gộp không tự tăng bản khi ba gói kia ra bản mới. Đợt 12/10/2026 chỉ sửa dải phụ thuộc trong repo, còn 5.0.1 trên npm vẫn ghi dải cũ (`^2.3.0`, `^1.0.6`, `^1.1.0`). Muốn ra bản mới cho nó thì changeset phải ghi cả `shopee-tiktokshops-lazada-api`.

## Dễ sai

- Shopee có năm loại API (shop, merchant, user, principal, public), mỗi loại ký bằng một định danh khác nhau, và chữ ký tính trên đường dẫn đầy đủ có `/api/v2`.
- Cách ký mới của Shopee và các kiểu dữ liệu sinh tự động của TikTok theo tài liệu của sàn, **chưa thử với shop thật**.
- Không đưa khoá, token, mã shop hay dữ liệu khách vào mã, test hoặc ví dụ.
