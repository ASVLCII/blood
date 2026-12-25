<div align="center">

<img src="docs/assets/blood.svg" alt="Blood" width="320">

**Một ngôn ngữ nhanh đến mức khó tin để xây dựng mọi thứ.**

[Trang chủ](https://blood-lang.org) · [Bắt đầu](#bắt-đầu) · [Hướng dẫn](docs/guide/README.md) · [Ví dụ](examples/README.md)

</div>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.zht.md">繁體中文</a> |
  <a href="README.vi.md">Tiếng Việt</a>
</p>

https://github.com/user-attachments/assets/57507bdd-90f0-4909-9957-9301376fa681

> [!WARNING]
> **Blood đang ở giai đoạn pre-alpha sơ khai và sẽ thay đổi rất nhiều, không đảm bảo tương thích ngược trước bản 1.0.**
> Bộ kiểm tra quyền sở hữu (ownership checker) vẫn còn [các hạn chế đã biết](.github/SECURITY.md#what-blood-does-and-doesnt-protect). Phần mật mã học và TLS chưa được kiểm toán bảo mật. **Không sử dụng chúng trong môi trường production.**

Blood là một ngôn ngữ lập trình hệ thống. Nó biên dịch ra mã native và WebAssembly.

- **Kiểm tra gia tăng (incremental).** `blood check` tái sử dụng kết quả trước đó, và `blood test` bỏ qua các bài kiểm thử có kết quả không thể thay đổi. Trên chính 3,6 triệu dòng mã của Blood, việc kiểm tra một thay đổi một dòng trong một hàm của trình biên dịch chỉ mất khoảng 0,2 giây.
- **Dễ kiểm thử.** Các hàm liệt kê rõ những dịch vụ chúng sử dụng (như hệ thống tệp hoặc đồng hồ), nhờ vậy bài kiểm thử có thể thay thế chúng. Trình biên dịch giải quyết các lời gọi dịch vụ ngay tại thời điểm biên dịch.
  - **Kiểm thử dựa trên thuộc tính (property-based testing)** chạy bài kiểm thử với dữ liệu sinh tự động và thu gọn lỗi về các ví dụ nhỏ.
  - **Kiểm tra mô hình (model checking)** kiểm tra một điều kiện trên mọi trạng thái có thể đạt tới của một mô hình hữu hạn, sử dụng thư viện [`verify`](pkg/verify/).
- **An toàn bộ nhớ.** Blood kiểm tra quyền sở hữu tại thời điểm biên dịch, không có bộ thu gom rác (GC) và không cần tham số lifetime.
- **Đồng thời có cấu trúc (structured concurrency).** Các tác vụ có thể chạy đua (race), chạy song song hoặc có giới hạn thời gian. Một phạm vi (scope) luôn chờ toàn bộ tác vụ con kết thúc trước khi trả về.
- **Sinh mã tại thời điểm biên dịch.** `@derive` tự động sinh mã JSON, dòng lệnh và HTTP.
- **Tích hợp sẵn đầy đủ.** Kho mã nguồn đi kèm các thư viện cho [UI native, SQL, HTTP và nhiều hơn nữa](#tích-hợp-sẵn).
- **WebAssembly gọn nhẹ.** Mô-đun benchmark của chúng tôi [nhỏ hơn 25% đến 27% so với phiên bản Rust](bench/wasm/README.md#size) sau khi nén gzip.

## Bắt đầu

Chạy các lệnh sau trong terminal:

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh &&
  sh install.sh
export PATH="$HOME/.blood/bin:$PATH"

blood new hello && cd hello
blood test
blood run
```

Hoặc dán prompt này vào coding agent của bạn:

```text
Set up Blood from https://github.com/anomalyco/blood and read its skill.
```

| Nền tảng | Yêu cầu |
|---|---|
| macOS 15+ trên Apple Silicon | Xcode Command Line Tools |
| Linux x86-64 | glibc 2.27+, Clang 16+, CPU Intel Haswell hoặc AMD Zen trở lên |
| Linux arm64 | glibc 2.27+, Clang 16+, CPU AWS Graviton2 hoặc Raspberry Pi 5 trở lên |
| Windows 10/11 x86-64 | Thử nghiệm, xem [hướng dẫn cho Windows](docs/windows-bootstrap.md) |

Để build cho CPU cũ hơn, đặt `BLOOD_CPU=generic`. Bản build WebAssembly cần `wasm-ld`. Xem [`docs/targets.md`](docs/targets.md) để biết tất cả giá trị `--target`.

Trên macOS và Linux, `blood update` cài đặt bản phát hành mới nhất, và Blood sẽ tự tải phiên bản trình biên dịch mà dự án ghim nếu bạn chưa có. Trên Windows, hãy chạy lại trình cài đặt. Blood không gửi dữ liệu sử dụng và không bao giờ tự động kiểm tra cập nhật.

Từ bản v0.0.23, Blood lưu cache bên ngoài dự án của bạn, tại `~/.cache/blood` (`%LOCALAPPDATA%\blood\cache` trên Windows). Xem [cách di chuyển, giới hạn hoặc xóa cache](docs/compiler-workflow.md#the-cache).

## Ví dụ

Dán một ví dụ vào cuối tệp `main.blood` trong dự án `hello` và chạy `blood test`.

### Thay thế dịch vụ trong bài kiểm thử

`provide` cấp cho `page_size` một hệ thống tệp trong bộ nhớ cho bài kiểm thử này.

```rust
fn page_size() -> u64 needs { std.sys.Fs } {
    let text = std.sys.Fs.read_text("page_size.txt") ?? ""
    std.num.parse_u64(text.trim()) ?? 25
}

test "read the page size from a file" {
    provide { std.sys.MemFs } {
        std.sys.write_text("page_size.txt", "50\n")?
        assert page_size() == 50
    }
}
```

### Phát hiện lỗi phân trang

Bài kiểm thử thuộc tính này thất bại vì `page_count` làm tròn xuống khi trang cuối chỉ đầy một phần.

```rust
fn page_count(rows: u64) -> u64 { rows / 25 }

test "all rows fit on the pages" (seed: u64, mut random: std.Tape) {
    let rows = random.pick(1000)
    assert page_count(rows) * 25 >= rows
}
```

Với seed 0, `blood test` thu gọn đầu vào từ 535 hàng xuống còn 1 hàng. Chạy lệnh `--replay` được in ra sẽ hiển thị `assertion_failed: 0 < 1`.

### Chạy đua hai yêu cầu

`race` lấy kết quả đầu tiên, hủy yêu cầu mô phỏng còn lại và chờ nó dừng hẳn.

```rust
test "the faster replica responds first" {
    provide { std.tasks.Tasks.Deterministic } {
        let source = race {
            { std.tasks.sleep(std.time.millis(40))?; "primary" },
            { std.tasks.sleep(std.time.millis(10))?; "replica" },
        }
        assert source == "replica"
    }
}
```

## Tích hợp sẵn

Blood có sẵn các thư viện riêng cho UI native, cơ sở dữ liệu, mạng, định dạng dữ liệu, nén và nhiều hơn nữa. Chúng nằm chung kho mã nguồn với trình biên dịch.

### Ứng dụng native

Thư viện `ui` kết xuất cửa sổ native bằng GPU và bao gồm các điều khiển, bố cục, văn bản và hoạt ảnh.

<img src="docs/assets/ui.png" alt="Ứng dụng checklist phát hành với bốn công tắc, thanh tiến độ và nút Publish" width="400">

Đoạn mã này kết xuất các công tắc và nút bấm, và xử lý sự kiện nhấp vào chúng. [Toàn bộ ứng dụng](pkg/ui/examples/checklist.blood) chỉ dài 64 dòng.

```rust
v.col("card", ui.Box { style: card }) { mut v =>
    for i in 0..4u64 {
        if i > 0 { ui.kit.divider_h(mut v, "d${i}", .Dark) }
        ui.kit.switch(mut v, ITEMS[i], ITEMS[i], s.done[i], .Toggle(i), .Dark)
    }
}
ui.kit.button(mut v, "publish", label, btn, .Dark, .Publish)
```

```rust
fn on(mut s: State, move msg: Msg, move cmds: ui.Cmds<Msg>) -> ui.Cmds<Msg> {
    match msg {
        .Toggle(i) => { s.done[i] = !s.done[i]; s.published = false }
        .Publish => s.published = true
    }
    move cmds
}
```

Để chạy ứng dụng:

```sh
git clone https://github.com/anomalyco/blood && cd blood
blood run ui.checklist.main
```

Trên macOS, `ui` cần Xcode Command Line Tools 16.3 trở lên. Trên Linux, nó cần Clang 19 trở lên, driver Vulkan, `wgpu-native` v29 trong `/usr/local`, cùng các gói phát triển (development) của Wayland, XCB, xkbcommon, FreeType, HarfBuzz và Fontconfig. Ứng dụng trình duyệt dùng gói [`ui.web`](pkg/ui/web/) riêng.

### SQL

`sql` ánh xạ kết quả truy vấn vào struct. Ví dụ này dùng `bsqlite`, một bản triển khai SQLite viết bằng Blood. Ngoài ra còn có client PostgreSQL. Để dùng trong dự án, hãy [thêm các gói](docs/guide/packages.md) `sql` và `sql.sqlite`.

```rust
@derive(sql.Row)
struct Order { customer: str, total: i64 }

test "find orders over 100" {
    provide { std.sys.Clock.Live, sql.sqlite.Memory } {
        sql.exec_script("CREATE TABLE orders(customer TEXT, total INTEGER)")?
        let _ = sql.exec(
            "INSERT INTO orders(customer, total) VALUES(?, ?), (?, ?)",
            [sql.text("Acme"), sql.int(45), sql.text("Beacon"), sql.int(180)],
        )?
        let query = "SELECT customer, total FROM orders WHERE total > ?"
        let rows = sql.query_as<Order>(query, [sql.int(100)])?
        assert rows.len() == 1 && rows[0].customer == "Beacon"
    }
}
```

### HTTP và JSON

`@derive(http.Api)` sinh cả router lẫn client từ một định nghĩa duy nhất. Bài kiểm thử gọi API mà không cần mở socket. Ví dụ này cần gói `http`.

```rust
@derive(std.Json, Eq, Show)
struct User { id: i64, name: str }

@derive(http.Api)
service Users {
    @http.get(path: "/users/{id}")
    fn get(id: i64) -> User
}

layer Users.Live: Users {
    fn get(id: i64) -> User { User { id, name: "Ada" } }
}

test "get a user" {
    provide { Users.Live, Users.Http.App, http.Call.Loopback } {
        assert Users.Http.Client { base: "http://local" }.get(42)?.name == "Ada"
    }
}
```

### Các thư viện khác

| Lĩnh vực | Các gói |
|---|---|
| Ứng dụng và terminal | [`ui`](pkg/ui/), [`tui`](pkg/tui/), [`terminal`](pkg/terminal/), [`vt`](pkg/vt/), [`motion`](pkg/motion/) |
| Cơ sở dữ liệu | [`sql`](pkg/sql/), [`bsqlite`](pkg/bsqlite/), [`pg`](pkg/pg/), [`redis`](pkg/redis/), [`kv`](pkg/kv/) |
| Mạng và giám sát | [`http`](pkg/http/), [`grpc`](pkg/grpc/), [`jsonrpc`](pkg/jsonrpc/), [`otel`](pkg/otel/), [`metrics`](pkg/metrics/) |
| Định dạng dữ liệu | [`toml`](pkg/toml/), [`yaml`](pkg/yaml/), [`csv`](pkg/csv/), [`cbor`](pkg/cbor/), [`msgpack`](pkg/msgpack/), [`proto`](pkg/proto/), [`md`](pkg/md/) |
| Nén và lưu trữ | [`std.compress`](std/compress/) (deflate, gzip, zstd), [`lz4`](pkg/lz4/), [`xz`](pkg/xz/), [`snappy`](pkg/snappy/), [`zip`](pkg/zip/), [`tar`](pkg/tar/) |
| Văn bản | [`regex`](pkg/regex/), [`diff`](pkg/diff/), [`fuzzy`](pkg/fuzzy/), [`syntax`](pkg/syntax/) |
| Hình ảnh, âm thanh và toán học | [`image`](pkg/image/), [`audio`](pkg/audio/), [`color`](pkg/color/), [`math`](pkg/math/) |

### Công cụ

Lệnh `blood` hỗ trợ build, kiểm tra, lint, kiểm thử, benchmark và profile mã nguồn. Nó cũng quản lý gói và tích hợp sẵn language server. [Hỗ trợ trình soạn thảo](editors/README.md) bao gồm VS Code, Zed, Neovim và Sublime Text.

## Kho mã nguồn

| Thư mục | Nội dung |
|---|---|
| [`examples/`](examples/README.md) | Các chương trình nhỏ |
| [`apps/`](apps/) | Các ứng dụng bao gồm [`bgrep`](apps/bgrep/), [`bfd`](apps/bfd/) và [`bjq`](apps/bjq/) |
| [`std/`](std/) | Thư viện chuẩn |
| [`pkg/`](pkg/) | Các gói chính thức (first-party) |
| [`editors/`](editors/README.md) | Cấu hình trình soạn thảo cho VS Code, Zed, Neovim và Sublime Text |
| [`compiler/`](compiler/) | Trình biên dịch tự viết bằng chính nó (self-hosting) |
| [`bench/wasm/`](bench/wasm/README.md) | Benchmark WebAssembly |
| [`skills/blood/`](skills/blood/SKILL.md) | Hướng dẫn cho coding agent |

## Báo lỗi và giấy phép

Chào mừng bạn gửi báo cáo lỗi và ý tưởng tại [issues](https://github.com/anomalyco/blood/issues). Hiện tại chúng tôi không nhận pull request từ bên ngoài. Vui lòng báo cáo các lỗ hổng bảo mật một cách [riêng tư](.github/SECURITY.md).

Blood được phát hành theo [giấy phép MIT](LICENSE).
