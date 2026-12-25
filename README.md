# ⚡ Pika & Lita — Bạn Pika Dạy Tiếng Anh Hàng Ngày Cho Tuệ Nhi (Lita)

Ứng dụng web tương tác cá nhân hóa cho **Tuệ Nhi (biệt danh Lita)** luyện **Vỡ Lòng (ABC, Đếm số 1–100, Xem giờ)**, **Phản xạ Giao tiếp song ngữ 1 kèm 1**, **Phát âm bản xứ chuẩn Quốc tế Anh–Mỹ (US) / Anh–Anh (UK) kèm IPA**, **Ghép vần (Phonics)** và **Nghe – Viết (Dictation)** theo khung **Oxford Phonics World** và **Everybody Up**.

## Tính năng chính
0. **🔤 Chương trình Vỡ Lòng (Mới — theo *Oxford Phonics World 1* + *Everybody Up Starter* + *Duolingo ABC* + *Khan Academy Kids*):**
   - **Bảng chữ cái A–Z (26 chữ):** phát âm chữ + âm Phonics + 2 từ minh họa, nút đọc tự động cả bảng A–Z, **bảng tập tô chữ cảm ứng** bằng ngón tay/chuột, và mini-game **Đố tìm chữ**.
   - **Đếm số 0–20 & tròn chục 10–100:** hình minh họa đếm trực quan theo đúng số lượng, nút đếm tự động `1 → 10`, luyện nói số bằng mic, và mini-game **Đố đếm hình**.
   - **Giao tiếp đời thường vỡ lòng (36 mẫu câu / 6 tình huống):** Chào hỏi, Cảm xúc, Ở nhà, Ở lớp, Màu & Cơ thể, Ăn uống & Xin phép — có sẵn câu đáp lại của Pika và chấm điểm nói theo.
1. **🎤 Luyện Nói & Chấm Điểm (48 câu / 8 Unit):**
   - Nghe giọng mẫu (`0.8x` nghe rõ âm cuối hoặc `1.0x`), thu âm, nghe lại giọng của bé.
   - Chấm điểm tự động thang 100 + 1–3 sao, tô màu từng từ (xanh / vàng / đỏ), chạm từng từ để nghe đọc riêng, phát hiện lỗi thiếu âm cuối (`-s`, `-d`, `-t`, `-k`, `-p`).
2. **🗣️ Trò Chuyện Cùng Pika (8 chủ đề hàng ngày):**
   - Hỗ trợ chế độ **Rảnh tay (Hands-free)** trò chuyện liên tục với Pikachu hoạt ảnh.
   - Có nút Dịch tiếng Việt, Mẹo sửa câu nhẹ nhàng, 3 gợi ý trả lời kèm loa nghe trước.
   - Chạy sẵn ngay cả khi chưa nhập API Key, hoặc gắn **Gemini API Key** để Pika trò chuyện AI tự do không giới hạn.
3. **🎧 Nghe & Viết (Phonics & Dictation — 3 cấp độ):**
   - Cấp 1: Ghép vần Phonics (24 từ theo nhóm âm).
   - Cấp 2: Nghe viết từ (24 từ vựng trọng tâm, có nút gợi ý chữ đầu).
   - Cấp 3: Nghe viết câu (20 câu ngắn).
   - Kèm nút "Nói thử từ này" cộng sao và tạo bài mới bằng AI.
4. **📒 Sổ Ôn Tập & Tiến Độ:**
   - Tự động lưu sao, chuỗi ngày học (Streak 🔥), tiến độ từng Unit, và **danh sách từ bé hay phát âm / viết sai** vào trình duyệt (`localStorage`) để bé luyện lại cho đến khi thuộc.
   - Hỗ trợ sao lưu / khôi phục dữ liệu (`.json`) khi đổi điện thoại hoặc iPad.
5. **📱 Tối ưu Điện thoại, iPad (Safari iOS/iPadOS) & Cài như App (PWA):**
   - Hỗ trợ "Thêm vào Màn hình chính" trên iPhone / iPad / Android.
   - Tối ưu thu âm (`audio/mp4` trên Safari, `audio/webm` trên Chrome/Android) và tự động chống xung đột mic trên iOS.

## Hướng dẫn cho bố mẹ
1. Mở trang web bằng **Safari** (trên iPhone/iPad) hoặc **Chrome / Edge** (trên Android / máy tính) để micro nhận diện giọng nói tốt nhất.
2. Bấm **⚙️ Cài đặt** góc trên bên phải để:
   - Nhập tên bé để Pika gọi tên thân thiện.
   - (Tùy chọn) Dán **Gemini API Key** miễn phí lấy từ [Google AI Studio](https://aistudio.google.com/apikey) rồi bấm **Kiểm tra Key** & **Lưu**.
3. Trên điện thoại: chọn nút **Chia sẻ → Thêm vào MH chính** (iOS) hoặc **Cài đặt ứng dụng** (Android) để bé bấm icon Pika học mỗi ngày.
