# Pluginy Floating Island (WASM)

Pluginy działają jako moduły WebAssembly w trwałym procesie Rust. Host trzyma instancję pluginu między zdarzeniami, wywołuje `fi_plugin_init` po załadowaniu i `fi_plugin_on_event` przy zdarzeniach aplikacji. Po dodaniu lub wymianie pliku kliknij w ustawieniach **Odśwież pluginy**.

## Zdarzenia

Host wysyła pluginowi JSON:

```json
{"event":"media.updated","data":{"title":"...","status":"Playing"}}
```

Obecne zdarzenia:

- `media.updated` — zmiana stanu sesji mediów; pozycja jest zaokrąglana do sekund, żeby ograniczyć spam
- `notification.received` — nowe powiadomienie
- `shelf.changed` — zmieniła się lista ścieżek na półce

## ABI hosta

Plugin eksportuje:

- `fi_plugin_init()`
- `fi_plugin_alloc(size: i32) -> i32`
- `fi_plugin_free(ptr: i32, size: i32)`
- `fi_plugin_on_event(ptr: i32, len: i32) -> i32`
- liniową pamięć `memory`

Importy hosta z modułu `floating_island`:

- `log(ptr, len)` — zapisuje komunikat do dziennika aplikacji
- `emit_action(ptr, len)` — przekazuje JSON akcji do hosta

Dozwolone akcje: `media.play_pause`, `media.next`, `media.previous`, `shelf.add` z istniejącą ścieżką pliku oraz `log`. Inne akcje są odrzucane.

## Minimalny przykład Rust

Utwórz bibliotekę:

```powershell
rustup target add wasm32-unknown-unknown
cargo new --lib hello_plugin
cd hello_plugin
```

W `Cargo.toml` ustaw:

```toml
[lib]
crate-type = ["cdylib"]
```

W `src/lib.rs`:

```rust
use std::alloc::{alloc, dealloc, Layout};

#[link(wasm_import_module = "floating_island")]
unsafe extern "C" {
    fn log(ptr: i32, len: i32);
    fn emit_action(ptr: i32, len: i32);
}

#[unsafe(no_mangle)]
pub extern "C" fn fi_plugin_init() {}

#[unsafe(no_mangle)]
pub extern "C" fn fi_plugin_alloc(size: i32) -> i32 {
    if size <= 0 {
        return 0;
    }
    let Ok(layout) = Layout::from_size_align(size as usize, 8) else {
        return 0;
    };
    unsafe { alloc(layout) as i32 }
}

#[unsafe(no_mangle)]
pub extern "C" fn fi_plugin_free(ptr: i32, size: i32) {
    if ptr == 0 || size <= 0 {
        return;
    }
    if let Ok(layout) = Layout::from_size_align(size as usize, 8) {
        unsafe { dealloc(ptr as *mut u8, layout) };
    }
}

#[unsafe(no_mangle)]
pub extern "C" fn fi_plugin_on_event(ptr: i32, len: i32) -> i32 {
    if ptr < 0 || len < 0 {
        return 0;
    }
    let event = unsafe { std::slice::from_raw_parts(ptr as *const u8, len as usize) };
    let Ok(event) = std::str::from_utf8(event) else {
        return 0;
    };
    if event.contains("\"event\":\"notification.received\"") {
        let action = br#"{"type":"media.play_pause"}"#;
        unsafe { emit_action(action.as_ptr() as i32, action.len() as i32) };
    }
    let message = b"hello plugin received an event";
    unsafe { log(message.as_ptr() as i32, message.len() as i32) };
    0
}
```

Zbuduj i skopiuj plik WASM:

```powershell
cargo build --target wasm32-unknown-unknown --release
New-Item -ItemType Directory -Force ..\..\plugins | Out-Null
Copy-Item target\wasm32-unknown-unknown\release\hello_plugin.wasm ..\..\plugins\
```

Restart albo użycie **Odśwież pluginy** w ustawieniach ładuje plugin. Kod WASM nie ma dostępu do plików, sieci ani Win32; może korzystać wyłącznie z powyższych importów hosta. Host ogranicza pamięć i budżet instrukcji każdego wywołania.
