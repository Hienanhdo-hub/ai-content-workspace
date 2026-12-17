  Được luôn — bỏ chữ NGƯỜI DẪN CHUYỆN và bỏ bộ đếm CẢNH 01/15 còn giúp khung hình sạch và đậm chất điện ảnh hơn nữa! Dưới đây là trọn bộ repo + tool + công thức prompt đúng theo pipeline vừa chạy thành công
  trên máy bạn để lần sau bạn chỉ cần dán kịch bản vào là AI dựng ra video y hệt.                                                                                                                             
  ──────                                                                                                                                                                                                      
  1. Bộ Repo & Tool cần có                                                                                                                                                                                    
                                                                                                                                                                                                              
   Thành phần                             │ Repo / Tool                                                                 │ Vai trò
  ────────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────────
   Mẫu thiết kế & Runtime                 │ lumtekvn/lumreels[1] (reels.lumtek.net[2])                                  │ Lấy trực tiếp 2 file chuẩn mẫu templates/guidance/145.md (3D sandbox 6-hộp),
                                          │                                                                             │ templates/guidance/004.md (hồ sơ điều tra, mưa, vòng manh mối, con dấu đỏ) và
                                          │                                                                             │ engine/runtime/scene.js
   Đồ họa 3D WebGL                        │ Three.js (three@0.160.0/build/three.min.js bản UMD)                         │ Dựng nhân vật 6-hộp, decal biểu cảm, bối cảnh 3D, ánh sáng/bóng mềm, khối chữ 3D
   Font tiếng Việt                        │ Baloo 2 (800), JetBrains Mono (700), Montserrat (800/900), Be Vietnam Pro   │ Hiển thị đủ dấu tiếng Việt (cả bản latin + vietnamese)
                                          │ (500/700)                                                                   │
   Giọng đọc tiếng Việt (local, miễn phí) │ VoiceStudio (/Users/mac/hienanhdo/VoiceStudio/.venv/bin/python) gồm Kokoro- │ Tổng hợp đa giọng tiếng Việt (dẫn chuyện, nhân vật, thì thầm) chạy trên Apple
                                          │ 82M (mlx-community/Kokoro-82M-bf16) + OmniVoice (k2-fsa/OmniVoice)          │ Silicon MPS
   Âm thanh & Đóng gói                    │ Python (numpy, PIL) + FFmpeg                                                │ Tạo nhạc nền u ám bi thương + SFX theo từng mốc timeline.json, tự ducking nhạc khi
                                          │                                                                             │ có thoại, thêm echo (aecho), ghép MP4 H.264 + AAC 48kHz
   Render 3D tốc độ cao                   │ Google Chrome for Testing (Chromium của Playwright) + CDP --remote-         │ Render WebGL trực tiếp trên GPU Apple Silicon Metal song song 4 luồng, xuất
                                          │ debugging-pipe (--use-gl=angle --use-angle=metal)                           │ 1080×1920 @ 30fps
                                                                                                                                                                                                              
  [1]: lumtekvn/lumreels https://github.com/lumtekvn/lumreels                                                                                                                                                 
  [2]: reels.lumtek.net https://reels.lumtek.net/#mau                                                                                                                                                         
                                                                                                                                                                                                              
  │ Tham chiếu mẫu chạy thật trên máy bạn: toàn bộ code mẫu đang nằm sẵn tại thư mục storage/song_kyung_jin_3d gồm: storage/song_kyung_jin_3d/script_data.py, storage/song_kyung_jin_3d/generate_voices.py,   
  │ storage/song_kyung_jin_3d/generate_audio_fx.py, storage/song_kyung_jin_3d/render_3d.py và thư mục storage/song_kyung_jin_3d/scene.                                                                        
  ──────                                                                                                                                                                                                      
  2. Công thức 5 bước (Pipeline chuẩn)                                                                                                                                                                        
                                                                                                                                                                                                              
  1. Giọng đọc & Timeline (generate_voices.py): Dùng OmniVoice sinh từng câu thoại theo hồ sơ giọng nói, tính thời lượng mỗi cảnh bằng max(thời_lượng_kịch_bản, độ_dài_lời_đọc + khoảng_nghỉ) → xuất          
  voices_master.wav và timeline.json.                                                                                                                                                                         
  2. Nhạc nền u ám bi thương & SFX (generate_audio_fx.py): Sinh nhạc nền piano/cello/dây/bass trầm bám sát từng mốc giây của timeline.json (ngắt đột ngột ở cảnh cao trào, lặng trước cảnh bi kịch) + SFX từng
  cảnh → trộn master_audio.m4a (ducking -10.5 dB khi có tiếng nói).                                                                                                                                           
  3. Dựng thế giới 3D & Overlay (scene/):                                                                                                                                                                     
      • characters.js: Nhân vật khối 6-hộp chuẩn #145, decal mặt đặt nổi ở z = 0.676 (tránh bị chìm vào đầu bo góc 0.66).                                                                                     
      • worlds.js: Toàn bộ bối cảnh 3D, góc máy (chú ý đặt camera phía trước mặt nhân vật + đủ sáng), khối chữ 3D nổi.                                                                                        
      • overlays.js: Hiệu ứng mẫu #004 (mưa, sương, vòng manh mối SVG, con dấu mực đỏ, phụ đề Baloo 2 viền đen đậm) — tắt sạch nhãn NGƯỜI DẪN CHUYỆN và chữ CẢNH XX / 15.                                     
  4. Cổng kiểm tra ảnh xem trước (render_3d.py --preview-only): Chụp nhanh 16 khung hình đại diện (qa_preview_3d.jpg, mất ~1 giây) để soi mặt nhân vật, góc máy, ánh sáng và phụ đề trước khi render thật.    
  5. Render Full 30fps (render_3d.py --render-all --workers 4): Render song song 4 tiến trình Chromium Metal → ghép master_audio.m4a → kiểm tra bằng ffprobe, volumedetect và qa_grid_3d.jpg.                 
  ──────                                                                                                                                                                                                      
  3. Prompt mẫu để lần sau chỉ cần dán kịch bản                                                                                                                                                               
                                                                                                                                                                                                              
  Bạn lưu đoạn prompt này lại, lần sau chỉ cần thay phần [DÁN KỊCH BẢN CỦA BẠN VÀO ĐÂY]:                                                                                                                      
                                                                                                                                                                                                              
    Hãy làm video dọc 3D (1080x1920, 30fps, H.264 + AAC 48kHz stereo) theo đúng pipeline trong thư mục mẫu `/Users/mac/hienanhdo/moneyprinterturbo/storage/song_kyung_jin_3d/` và 2 mẫu chính thức từ repo    
    https://github.com/lumtekvn/lumreels:                                                                                                                                                                     
    - Mẫu #145 (`templates/guidance/145.md`): thế giới & nhân vật 3D khối 6-hộp bằng Three.js, vật liệu CanvasTexture, bóng mềm, chữ nổi 3D ở các điểm nhấn kịch tính.                                        
    - Mẫu #004 (`templates/guidance/004.md`): không khí hồ sơ điều tra/tâm lý, gõ máy chữ năm/địa điểm ở cảnh mở đầu, vòng khoanh manh mối SVG, mưa xiên/sương mờ, tia chớp + con dấu mực đỏ loang ở cao      
    trào/kết luận.                                                                                                                                                                                            
                                                                                                                                                                                                              
    Yêu cầu bắt buộc:                                                                                                                                                                                         
    1. Thư mục xuất: tạo thư mục mới trong `storage/<ten_du_an>_3d/` (không sửa file git của repo).                                                                                                           
    2. Giọng đọc: dùng OmniVoice trong `/Users/mac/hienanhdo/VoiceStudio/.venv/bin/python` (tái sử dụng giọng mẫu Kokoro có sẵn), tách giọng rõ từng nhân vật theo hồ sơ giọng nói trong kịch bản, căn thời   
    lượng cảnh theo lời đọc thật (`timeline.json`) để không bị cắt chữ.                                                                                                                                       
    3. Âm thanh: nhạc nền u ám, bi thương (piano trầm, cello/strings, bass căng thẳng, ngắt nhạc đúng nhịp cao trào) + SFX riêng cho từng cảnh, tự ducking -10.5 dB khi có thoại.                             
    4. Giao diện & Phụ đề sạch sẽ:                                                                                                                                                                            
       - BỎ hoàn toàn nhãn/badge "NGƯỜI DẪN CHUYỆN" (và không hiện badge tên người nói cho lời kể; chỉ hiện phụ đề trực tiếp).                                                                                
       - BỎ hoàn toàn dòng chữ "CẢNH 01 / 15", "CẢNH XX / 15" và các nhãn HUD thừa trên góc màn hình.                                                                                                         
       - Dùng phụ đề tiếng Việt đậm viền đen (`Baloo 2` 800, đủ dấu NFC, tô màu nổi 1 cụm từ khóa/nhịp), không che mặt nhân vật.                                                                              
    5. Kỹ thuật render & kiểm tra:                                                                                                                                                                            
       - Đặt decal mặt nhân vật 3D nổi rõ trước mặt đầu (`z = 0.676`), đảm bảo mọi cảnh đều thấy rõ biểu cảm và không bị vật cản che camera.                                                                  
       - Render bằng Chromium WebGL Metal (`--remote-debugging-pipe`, chạy `--preview-only` ra lưới ảnh QA để kiểm tra trực quan từng cảnh trước, sửa sạch lỗi góc máy rồi mới chạy `--render-all --workers   
       4`).                                                                                                                                                                                                   
                                                                                                                                                                                                              
    Dưới đây là kịch bản (Hồ sơ nhân vật + Phân cảnh chi tiết):                                                                                                                                               
    [DÁN KỊCH BẢN CỦA BẠN VÀO ĐÂY]                                                                                                                                                                            
                                                                                                                                                                                                              
  │ Mẹo thêm: Bạn có thể dùng lệnh /learn để lưu hẳn công thức này thành kỹ năng riêng cho agent nhớ tự động ở các phiên sau. Ngoài ra, nếu bạn muốn mình bỏ luôn chữ NGƯỜI DẪN CHUYỆN và CẢNH 01/15 khỏi     
  video                                                                                                                                                                                                       
  │ hiện tại (storage/song_kyung_jin_3d/song_kyung_jin_3d_final.mp4) rồi render lại thì nhắn mình nhé, chỉ cần sửa storage/song_kyung_jin_3d/scene/overlays.js và chạy lại ~3 phút là xong.                   

