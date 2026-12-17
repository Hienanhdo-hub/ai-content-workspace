
# 3D Story Reels — Workflow & Prompt Template

> Bộ repo, công cụ và pipeline dựng video dọc 3D theo phong cách điện ảnh. Tài liệu tổng hợp cấu hình, quy trình render và prompt mẫu để tái sử dụng.

---

## 1. Repo & công cụ

| Thành phần | Repo / Công cụ | Vai trò |
|---|---|---|
| **Mẫu thiết kế & runtime** | [lumtekvn/lumreels](https://github.com/lumtekvn/lumreels) · [Reels Lumtek](https://reels.lumtek.net/#mau) | Tham chiếu mẫu #145 (3D sandbox 6 hộp), #004 (hồ sơ điều tra) và `engine/runtime/scene.js`. |
| **Đồ họa 3D WebGL** | Three.js `0.160.0` | Dựng nhân vật, decal biểu cảm, bối cảnh 3D, ánh sáng và chữ 3D. |
| **Font tiếng Việt** | Baloo 2, JetBrains Mono, Montserrat, Be Vietnam Pro | Hiển thị tiếng Việt đầy đủ dấu. |
| **Giọng đọc** | VoiceStudio · Kokoro-82M · OmniVoice | Tổng hợp nhiều giọng đọc trên Apple Silicon MPS. |
| **Âm thanh** | Python (`numpy`, `PIL`) · FFmpeg | Tạo nhạc nền, SFX, ducking và ghép MP4. |
| **Render 3D** | Chrome for Testing · Playwright · Chromium CDP | Render WebGL bằng GPU Apple Silicon Metal. |

### Đường dẫn môi trường

- **VoiceStudio Python:** `/Users/mac/hienanhdo/VoiceStudio/.venv/bin/python`
- **Kokoro:** `mlx-community/Kokoro-82M-bf16`
- **OmniVoice:** `k2-fsa/OmniVoice`

### Cấu trúc thư mục mẫu

```text
storage/song_kyung_jin_3d/
├── script_data.py
├── generate_voices.py
├── generate_audio_fx.py
├── render_3d.py
└── scene/
```

---

## 2. Pipeline dựng video

### Bước 1 — Giọng đọc & Timeline

**Script:** `generate_voices.py`

- Dùng OmniVoice tạo từng câu thoại theo hồ sơ giọng nói.
- Tính thời lượng cảnh theo công thức:

```python
duration = max(script_duration, voice_duration + pause)
```

- Xuất `voices_master.wav` và `timeline.json`.

### Bước 2 — Nhạc nền & SFX

**Script:** `generate_audio_fx.py`

- Nhạc nền piano, cello, strings và bass trầm.
- Đồng bộ âm thanh theo `timeline.json`.
- Tạo SFX riêng cho từng cảnh.
- Ducking nhạc khoảng **-10.5 dB** khi có thoại.
- Xuất `master_audio.m4a`.

### Bước 3 — Dựng thế giới 3D & Overlay

Thư mục: `scene/`

| File | Nhiệm vụ |
|---|---|
| `characters.js` | Dựng nhân vật 6 hộp; decal khuôn mặt tại `z = 0.676`. |
| `worlds.js` | Dựng bối cảnh 3D, góc máy, ánh sáng và chữ 3D. |
| `overlays.js` | Tạo mưa, sương, vòng manh mối SVG, con dấu đỏ và phụ đề. |

**Quy chuẩn giao diện:**

- Không hiển thị badge `NGƯỜI DẪN CHUYỆN`.
- Không hiển thị badge tên người nói cho lời kể.
- Không hiển thị bộ đếm `CẢNH XX / 15`.
- Không để các nhãn HUD thừa.
- Phụ đề dùng Baloo 2 ExtraBold, có viền đen.
- Tô màu nổi một số từ khóa quan trọng.
- Không để phụ đề che mặt nhân vật.

### Bước 4 — Preview & QA

```bash
python render_3d.py --preview-only
```

- Chụp 16 khung hình đại diện.
- Tạo `qa_preview_3d.jpg`.
- Kiểm tra biểu cảm, góc máy, ánh sáng và phụ đề.

### Bước 5 — Render Full

```bash
python render_3d.py --render-all --workers 4
```

- Render song song bằng Chromium Metal.
- Ghép với `master_audio.m4a`.
- Xuất video H.264 + AAC.
- Kiểm tra bằng `ffprobe`, `volumedetect` và `qa_grid_3d.jpg`.

---

## 3. Prompt mẫu cho kịch bản mới

> Thay nội dung trong phần `[DÁN KỊCH BẢN CỦA BẠN VÀO ĐÂY]` mỗi lần sử dụng.

```text
Hãy làm video dọc 3D (1080x1920, 30fps, H.264 + AAC 48kHz stereo)
theo pipeline trong thư mục mẫu:

/Users/mac/hienanhdo/moneyprinterturbo/storage/song_kyung_jin_3d/

Tham chiếu hai mẫu từ repo:
https://github.com/lumtekvn/lumreels

- Mẫu #145: Thế giới và nhân vật 3D khối 6 hộp bằng Three.js,
  vật liệu CanvasTexture, bóng mềm và chữ 3D nổi.

- Mẫu #004: Không khí hồ sơ điều tra/tâm lý, hiệu ứng gõ máy chữ,
  vòng khoanh manh mối SVG, mưa xiên, sương mờ, tia chớp
  và con dấu mực đỏ ở cao trào.

YÊU CẦU BẮT BUỘC

1. Thư mục xuất
   - Tạo thư mục mới trong storage/<ten_du_an>_3d/.
   - Không sửa file Git của repo gốc.

2. Giọng đọc
   - Dùng OmniVoice tại:
     /Users/mac/hienanhdo/VoiceStudio/.venv/bin/python
   - Tái sử dụng giọng mẫu Kokoro có sẵn.
   - Tách giọng rõ ràng cho từng nhân vật.
   - Căn thời lượng cảnh theo lời đọc thực tế bằng timeline.json.

3. Âm thanh
   - Nhạc nền u ám: piano trầm, cello/strings, bass.
   - Điều chỉnh nhạc theo cao trào.
   - Tạo SFX riêng cho từng cảnh.
   - Ducking khoảng -10.5 dB khi có thoại.

4. Giao diện & phụ đề
   - BỎ hoàn toàn badge "NGƯỜI DẪN CHUYỆN".
   - Không hiện badge tên người nói cho lời kể.
   - BỎ hoàn toàn dòng "CẢNH 01 / 15", "CẢNH XX / 15".
   - Không hiển thị các nhãn HUD thừa.
   - Dùng phụ đề Baloo 2 ExtraBold, viền đen, đủ dấu NFC.
   - Nhấn màu một số từ khóa quan trọng.
   - Không để phụ đề che mặt nhân vật.

5. Render & kiểm tra
   - Đặt decal mặt nhân vật tại z = 0.676.
   - Đảm bảo biểu cảm rõ trong mọi cảnh.
   - Render bằng Chromium WebGL Metal.
   - Chạy --preview-only để tạo lưới ảnh QA.
   - Kiểm tra và sửa lỗi trước khi render toàn bộ.
   - Sau đó chạy --render-all --workers 4.

KỊCH BẢN:

[DÁN KỊCH BẢN CỦA BẠN VÀO ĐÂY]
```

---

## 4. Ghi chú

- Có thể dùng lệnh `/learn` để lưu công thức thành kỹ năng riêng cho agent.
- Nếu cần chỉnh giao diện video hiện tại, kiểm tra `storage/song_kyung_jin_3d/scene/overlays.js`.
- Video mẫu: `storage/song_kyung_jin_3d/song_kyung_jin_3d_final.mp4`.

---

## 5. Checklist trước khi render

- [ ] Đã tạo thư mục dự án mới.
- [ ] Đã kiểm tra hồ sơ giọng nói.
- [ ] Đã tạo `voices_master.wav`.
- [ ] Đã tạo `timeline.json`.
- [ ] Đã tạo `master_audio.m4a`.
- [ ] Đã kiểm tra decal khuôn mặt và góc máy.
- [ ] Đã loại bỏ badge và bộ đếm cảnh.
- [ ] Đã kiểm tra `qa_preview_3d.jpg`.
- [ ] Đã render và kiểm tra video đầu ra.
