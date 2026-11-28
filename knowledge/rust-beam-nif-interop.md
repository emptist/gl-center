# Rust ↔ BEAM 互操作 — NIF / Port / 协议扩展

> 创建日期：2026-11-28
> 定位：跨语言 FFI 边界参考，补 `gleam-beam-interop.md` 的纯 BEAM 互通（Gleam↔Elixir↔Erlang 零 FFI）
> 触发场景：BEAM 上做桌面 GUI，需要托盘 / AppKit / 多显示器等 BEAM 生态没有原生好体验的东西

---

## 1. 为什么 BEAM 需要 Rust

BEAM 语言（Gleam / Elixir / Erlang）互相调用就是同一种 `.beam` 格式，零开销，这是 BEAM 最漂亮的特性。但有些东西 BEAM 生态**确实没有**或者**原生体验不够好**：

| 需求 | BEAM 原生方案 | 问题 | Rust 替代 |
|------|--------------|------|----------|
| **macOS 托盘** | Erlang OTP `wx`（wxWidgets）的 `wxTaskBarIcon` | wx 在 macOS 上托盘质感不如 AppKit（位置、动画、响应速度） | `tray-icon` crate（直接绑 AppKit） |
| **多显示器遮罩** | 同上 wx | wx 多窗口管理在 macOS 笨重 | `iced` 多窗口 + `Monitor::primary()` |
| **全局快捷键** | `hotkey` crate（Carbon event tap） | NIF 复杂度 | 同左，包成 NIF |
| **AppKit API** | 无 | macOS 专属 | `objc2` crate |
| **高精度计时** | `erlang:monotonic_time()` 够用 | — | — |
| **加密/哈希** | `crypto` 模块（NIF） | 够用，BEAM 自带 | — |

原则：**BEAM 上的业务逻辑 / actor / OTP supervisor 全写 Gleam，只有 BEAM 搞不定的系统级 API 才下沉 Rust NIF**。别反过来——不要把 actor 模型、热升级、容错丢了去换 Rust。

---

## 2. 三条互操作路径

### 路径 A：`rustler` NIF（推荐）

Rust crate 被编译进 BEAM VM，Erlang/Elixir 直接调函数，Gleam 通过 `@external(erlang, ...)` 透明调用。**零进程边界，类型安全**。

```
┌───────── BEAM VM ─────────┐
│                           │
│  Gleam  ──@external(erlang)──▶  Rustler NIF (shared library)
│     │                                       │
│     └───────── 返回 BEAM term ◀─────────────┘
│                                             
└──────────────────────────────┘
```

| 组件 | 版本（2026-11） | 作用 |
|------|----------------|------|
| `rustler` | 0.39.0（2026-10） | Rust 侧安全封装，Erlang term ↔ Rust struct 自动编解码 |
| `gleam_erlang` | 1.x | Gleam 侧 `@external(erlang, ...)` 桥，调用任何 Erlang NIF |
| `gleam_export` | — | 把 Gleam 编译成 `.beam`，NIF 可直接 import |

### 路径 B：Port / stdio 协议（plushie 在做）

BEAM 进程和 Rust 进程**通过 stdin/stdout 传字节**，用 MessagePack / ETF / JSON 之类协议。进程边界清晰，崩了互不影响。

```
┌─────── BEAM ───────┐     ┌─────── Rust ───────┐
│                    │     │                    │
│  gleam_otp actor   │─────▶  plushie renderer  │
│                    │◀─────│  (iced + tray)    │
└────────────────────┘     └────────────────────┘
        stdin/stdout + MessagePack wire protocol
```

**plushie 的架构就是路径 B**——Gleam/Elixir/Python/TS 写 UI 描述，Rust renderer 单独跑。这个项目（EyePet）的托盘就是在 Rust renderer 侧实现的，Gleam 侧没有托盘概念。

适合场景：BEAM 进程和 Rust 进程**生命周期不同**（比如 GUI renderer 崩了重启）。

### 路径 C：纯 NIF（不用 rustler，直接写 C）

`erl_nif.h` + `@external(erlang, ..., "nif")` 调。能用但**别碰**——手动 term 编解码、手动 NIF 资源管理，容易崩。rustler 就是为了解决这个问题才写的。

### 路径 D：任何 C ABI 语言 → Rust 胶水 → rustler NIF（终极包络）

rustler 只认 Rust crate，不认 C 头文件。但 Rust 能通过 `extern "C"` / `#[no_mangle]` 暴露 C ABI，也能通过 `bindgen` / `libloading` 加载任何动态库。所以整条链可以拉得很长：

```
 Go (cgo)     Zig (export fn)   Nim {.export.}   Swift (CLibrary)   C++ (extern "C")
     │              │                 │               │                  │
     └──────────────┴────────┬────────┴───────────────┴──────────────────┘
                             │  产出 C ABI / .so / .dylib
                             ▼
                    Rust 胶水层 (FFI safe 包装)
                             │  rustler::nif 宏自动 term 编解码
                             ▼
                     rustler NIF (.so/.dylib)
                             │  gleam_erlang @external(erlang, ...)
                             ▼
                      BEAM VM (Gleam / Elixir / Erlang)
```

Rust 这层胶水干三件事：
1. **内存安全边界** — 把裸指针、生命周期、线程不安全的 C API 包成 Rust safe struct
2. **类型适配** — C 类型（`int*`, `char*`, `void*`）↔ Rust 类型（`i32`, `String`, `Option<T>`）↔ BEAM term
3. **资源管理** — 用 `rustler::ResourceArc` 包裹外部句柄，让 BEAM GC 管生命周期

例子：把一个 Go 写的图片压缩库（通过 cgo 产出 `.dylib`）包成 NIF：

```rust
// go_image_nif/src/lib.rs — Rust 胶水层
use rustler::{Binary, NifResult, Env};
use std::ffi::CString;

// 链接 Go 产出的 dylib（cgo -buildmode=c-shared）
#[link(name = "goimg")]
extern "C" {
    fn compress_go(input: *const u8, input_len: usize, output: *mut u8, output_cap: usize) -> i64;
}

#[rustler::nif]
fn compress<'env>(env: Env<'env>, input: Binary<'env>) -> NifResult<Binary<'env>> {
    let cap = input.len() / 2; // 压缩后大约一半
    let mut out = vec![0u8; cap];
    let written = unsafe {
        compress_go(input.as_slice().as_ptr(), input.len(), out.as_mut_ptr(), cap)
    };
    if written < 0 {
        return Err(rustler::Error::Term(Box::new("compress failed")));
    }
    out.truncate(written as usize);
    Ok(Binary::from_bytes(env, &out))
}

rustler::init!("Elixir.GoImageNif", [compress]);
```

Gleam 侧零感知：

```gleam
@external(erlang, "Elixir.GoImageNif", "compress")
pub fn compress(input: BitArray) -> BitArray
```

**这意味着什么？** Gleam 能用到的库生态不再只限于 hex.pm + crates.io——**任何能产出 C ABI 的语言写的库，都能进**。BEAM 的 actor 模型 + OTP 容错 + 几乎无限的系统级库包络，这是真的全栈了。

风险提示：胶水层要小心内存泄漏（外部库分配的内存谁 free？）、线程模型（Go runtime 和 BEAM scheduler 互操作会不会死锁？）、ABI 稳定性（Go 升级 cgo 产出的符号会不会变？）。这些都在 Rust 胶水层里集中处理，不泄漏到上层 Gleam。

---

## 3. 例子：把 `tray-icon` 包成 BEAM NIF

### 3.1 Rust 侧（tray_nif crate）

```toml
# tray_nif/Cargo.toml
[package]
name = "tray_nif"
version = "0.1.0"
edition = "2024"

[dependencies]
rustler = "0.39"
tray-icon = "0.17"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

```rust
// tray_nif/src/lib.rs
use rustler::{Atom, Env, NifResult, Term, Binary};
use tray_icon::{TrayIconBuilder, menu::{Menu, MenuItem}};
use std::sync::Mutex;

static TRAY: Mutex<Option<TrayIcon>> = Mutex::new(None);

// Atom 常量——Gleam/Elixir 侧的 variant tag
mod atoms {
    rustler::atoms! {
        ok,
        error,
        tray_created,
        tray_not_found,
        click,
    }
}

/// 创建托盘，返回 Atom `tray_created`
#[rustler::nif]
fn create(icon_path: Binary) -> Atom {
    let icon_image = tray_icon::image::Image::from_path(icon_path.as_slice())
        .expect("valid icon file");

    let menu = Menu::new();
    menu.append(&MenuItem::new("退出", true, None)).unwrap();

    let tray = TrayIconBuilder::new()
        .with_tooltip("EyePet")
        .with_icon(icon_image)
        .with_menu(Box::new(menu))
        .build()
        .expect("tray builds");

    *TRAY.lock().unwrap() = Some(tray);
    atoms::tray_created()
}

/// 更新 tooltip（倒计时），返回 ok / error
#[rustler::nif]
fn set_tooltip(tooltip: String) -> NifResult<Atom> {
    let tray = TRAY.lock().unwrap();
    match tray.as_ref() {
        Some(t) => { t.set_tooltip(tooltip).map_err(|_| rustler::Error::Term(Box::new("fail")))?; Ok(atoms::ok()) }
        None => Ok(atoms::error())
    }
}

/// 销毁托盘
#[rustler::nif]
fn destroy() -> NifResult<Atom> {
    let mut tray = TRAY.lock().unwrap();
    *tray = None;  // Drop 自动清理
    Ok(atoms::ok())
}

// NIF 初始化函数
rustler::init!("Elixir.TrayNif", [create, set_tooltip, destroy]);
```

### 3.2 BEAM 侧（Gleam 调用）

```gleam
// src/tray.gleam
import gleam_erlang
import gleam_erlang.{Ok, Error}
import gleam/result.{Result}

/// 创建托盘。返回 `TrayCreated` 或 `TrayError(message)`
///
/// Rust NIF 会先通过 `rustler::init!` 注册为 Erlang module `Elixir.TrayNif`。
/// gleam_erlang 的 `@external` 桥直接调它——Gleam 不需要知道底层是 NIF。
@external(erlang, "Elixir.TrayNif", "create")
pub fn create(icon_path: String) -> String

/// 更新 tooltip（比如每秒刷的倒计时 "20:35"）
@external(erlang, "Elixir.TrayNif", "set_tooltip")
pub fn set_tooltip(tooltip: String) -> Bool

/// 销毁托盘
@external(erlang, "Elixir.TrayNif", "destroy")
pub fn destroy() -> Bool
```

### 3.3 BEAM 侧（Elixir——Rustler 的 native 语言）

```elixir
# lib/tray_nif.ex
defmodule TrayNif do
  use Rustler, otp_app: :my_app, source: "tray_nif"

  # 函数签名和 Rust NIF 完全一致
  def create(icon_path), do: :erlang.nif_error(:nif_not_loaded)
  def set_tooltip(tooltip), do: :erlang.nif_error(:nif_not_loaded)
  def destroy(), do: :erlang.nif_error(:nif_not_loaded)
end
```

注意：**Elixir 是 Rustler 的一等公民**——`use Rustler` 宏自动生成 stub，编译时自动调 `cargo build`。Gleam 侧用 `@external(erlang, ...)` 桥调用是完全透明的，不需要 Rustler 宏。

### 3.4 Elixir → Rust → Gleam 事件回流

Rust 托盘点击事件需要回传给 Gleam actor。两条路：

**（a）进程消息（最简）**

```rust
// Rust NIF: 点击事件发回指定 BEAM PID
use rustler::{LocalPid, Encoder};

pub fn emit_click(pid: &LocalPid, msg: &str, env: Env) {
    let term = (atoms::click(), msg).encode(env);
    env.send(pid, term);
}
```

Gleam 侧 actor 收到 `{"click", "退出"}` 后路由。

**（b）注册回调函数**

```gleam
// Gleam 侧把一个 actor PID 注册给 NIF
@external(erlang, "Elixir.TrayNif", "register_callback")
pub fn register_callback(pid: Dynamic) -> Bool
```

### 3.5 编译 & 打包

```bash
# 编译 Rust NIF（作为 Elixir 依赖）
cd my_elixir_app
mix deps.get           # 拉 Rustler
mix compile            # 自动 cargo build，产出 priv/native/tray_nif.so

# Gleam 项目要先 export 成 Erlang shipment 再打包 NIF
gleam export erlang-shipment && cd build/erlang-shipment
# 把 tray_nif.so 放进 priv/native/ 再 run.sh
```

---

## 4. 什么时候选哪条路径

| | 路径 A（rustler NIF） | 路径 B（Port + 协议） |
|---|---|---|
| **进程边界** | 无边界，同一 VM | 独立进程 |
| **性能** | 函数调用级（~ns） | IPC（~μs） |
| **BEAM 侧** | `@external` 直接调 | 自己写协议解析 |
| **Rust 侧** | rustler 宏自动生成 | 自己处理 stdin/stdout |
| **崩溃影响** | NIF 崩 = VM 崩（注意：**不要在 NIF 里做阻塞 IO**） | Rust 崩了 BEAM 继续跑 |
| **托盘场景** | ✅ 托盘是长期存活的单次构建，崩了就是崩了 | ✅ plushie 的 renderer 就是 Port 模式，托盘跟着 renderer 走 |
| **窗口管理** | 多窗口创建是有状态的，NIF 里持 Mutex 可行 | ✅ plushie renderer 就是这么做的 |
| **推荐场景** | 托盘 API 封装、简单计算密集型、加密 | 完整 GUI renderer、生命周期独立的子系统 |

**EyePet 场景推荐：路径 B**——因为 plushie 本身就是 Port + 协议架构，托盘跟着 renderer 走，不需要额外的 rustler。但如果有一天想把 plushie renderer 换掉、托盘独立运行，NIF（路径 A）更干净。

---

## 5. 和现有文档的关系

```
gleam-beam-interop.md          ← 纯 BEAM 内部互通（Gleam↔Elixir↔Erlang，零 FFI）
    │
    ├── 同一层，不同边界
    ▼
rust-beam-nif-interop.md        ← 跨语言 FFI（Rust ↔ BEAM via NIF / Port）
    │
    └── 交叉引用
plushie-cross-platform-measured.md  ← plushie 本身就是路径 B 实现
```

---

## 6. 参考

| | |
|---|---|
| rustler | https://rustler.hexdocs.pm/（0.39.0, 2026-10） |
| rustler examples | https://github.com/rusterlium/rustler/tree/master/examples |
| tray-icon crate | https://crates.io/crates/tray-icon（0.17） |
| gleam_erlang | https://hex.pm/packages/gleam_erlang（1.x） |
| plushie wire protocol | https://hexdocs.pm/plushie_gleam/wire-protocol.html |
| 纯 BEAM interop | `knowledge/gleam-beam-interop.md` |
| BEAM doors（同一 VM 里一切可通） | `knowledge/beam-doors-measured.md` |
| plushie 是协议层 | `knowledge/plushie-cross-platform-measured.md` |
| speak_engl 桌面目标（plushie_gleam 实战） | `knowledge/gleam-beam-interop-case-study.md` |
