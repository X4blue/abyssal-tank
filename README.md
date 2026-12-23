# Abyssal Tank 2.6 — Rust + Bevy + wgpu + WGSL + ECS + WebAssembly

Bản viết lại hoàn chỉnh của **Abyssal Tank 2.6** trên kiến trúc game engine hiện đại:

| Thành phần | Công nghệ |
| --- | --- |
| Ngôn ngữ chính | **Rust** (Edition 2021) |
| Game engine | **Bevy 0.15** |
| Đồ họa GPU | **wgpu** (mặc định WebGL2 trên trình duyệt; có feature `webgpu`) |
| Shader ánh sáng, nước | **WGSL** (`assets/shaders/*.wgsl`) |
| Quản lý sinh vật | **Bevy ECS** (Components, Resources, Events, Plugins) |
| Chạy trình duyệt | **WebAssembly** (`wasm32-unknown-unknown` + **Trunk**) |

## Cấu trúc dự án

```text
abyssal-tank-bevy/
├── Cargo.toml                 # Cấu hình Rust, Bevy 0.15, wgpu, WebP, MP3, wasm32
├── Trunk.toml                 # Đóng gói và serve WebAssembly
├── index.html                 # Trang host WebAssembly canvas
├── assets/
│   ├── textures/              # Giữ nguyên toàn bộ tranh nền WebP & atlas.webp
│   ├── audio/                 # Giữ nguyên Reef.mp3, Grove.mp3, Trench.mp3
│   └── shaders/
│       ├── water_atmosphere.wgsl   # Tia sáng thể tích, caustics, hấp thụ ánh sáng theo độ sâu
│       ├── bioluminescence.wgsl    # Màn tối vực sâu + tối đa 16 nguồn phát sáng động & hạt lấp lánh
│       └── creature_wave.wgsl      # Uốn lượn sinh vật, chớp sát thương & làm mờ khi đói/nghỉ
└── src/
    ├── main.rs                # Điểm vào ứng dụng
    ├── lib.rs                 # Khởi tạo Bevy App, Plugins, Material2d, Assets
    ├── species.rs             # 8 loài cá, vùng sống, phát quang & vùng cắt atlas.webp
    ├── levels.rs              # 3 bể, 15 màn Phiêu lưu, 4 pet đồng hành & 3 nâng cấp
    ├── state.rs               # Resources quản lý trạng thái bể, hành trình, chiến đấu, âm thanh
    ├── storage.rs             # Lưu/tải tiến độ qua localStorage (WASM) hoặc JSON (native)
    ├── shaders.rs             # AsBindGroup kết nối WGSL với wgpu
    └── plugins/
        ├── aquarium.rs        # Parallax 3 tầng sinh cảnh, cập nhật uniform shader, bọt khí, sinh vật phù du
        ├── fish.rs            # ECS sinh vật: bơi đàn, tìm mồi, tuổi thọ, đói/hồi phục, sinh sản
        ├── combat.rs          # Hải đăng, ngọc rơi (tan chậm 50% khi được soi), sứa, cua giáp, lươn đỏ
        ├── nursery.rs         # Vườn ấp trứng & pet đồng hành (Sao Nhặt Ngọc tự nhặt ngọc)
        ├── audio.rs           # Crossfade 1,6 giây giữa Reef.mp3, Grove.mp3, Trench.mp3
        └── ui.rs              # Giao diện tiếng Việt (HUD, cửa hàng, sổ sinh vật, hành trình, âm thanh...)
```

## Cách biên dịch và chạy

### 1. Cài đặt công cụ (một lần)
```bash
rustup target add wasm32-unknown-unknown
cargo install trunk
```

### 2. Chạy trên trình duyệt (WebAssembly + WebGL2 fallback)
```bash
trunk serve --release
```
Mở `http://127.0.0.1:3000/`.

Để build bản dùng **WebGPU** trực tiếp (trình duyệt hỗ trợ WebGPU):
```bash
trunk build --release --features webgpu --no-default-features
```

### 3. Chạy bản native desktop (Vulkan / Metal / DX12)
```bash
cargo run --release
```
