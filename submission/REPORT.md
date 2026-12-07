# LAB 21 · Báo cáo (1 trang)

Nhóm: Doan Van Hiep – 2A202603565, lớp L3A (bài cá nhân) · Máy: laptop Windows 11, GPU NVIDIA RTX 3050 Laptop 6GB (Ampere → bf16), Python 3.12 · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: [K5-L3A-Track3-Day21-DoanVanHiep-2A202603565-LoRASFT](https://github.com/hiep0405/K5-L3A-Track3-Day21-DoanVanHiep-2A202603565-LoRASFT) · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: chưa upload, sẽ cập nhật link Drive/HF sau (adapter `adapters/n21-lora` 50 MB; GGUF `n21-Q4_K_M` 379 MB, `n21-Q8_0` 610 MB, `n21-f16` 1.2 GB) · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5) để dựng môi trường, chạy script và soạn nháp nhận xét/báo cáo. Mọi số liệu lấy từ `results/`.

## 1 · Mask audit
Ở dòng mẫu A-0002 (quyết định 3/4), chỉ 37 / 1194 token (3.1%) mang loss: khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối. System prompt, câu user, các tool-call trước đó và mọi `<tool_response>` đều là context không tính loss. Lý do là tool result là lời của database chứ không phải của model; train lên nó thì model học tự bịa observation. Mode `everything` đẩy phần mang loss lên 100% (1194 token), gồm cả tool result.

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear (10.09M tham số train, 1.67%), lr 2e-4 cosine, warmup 10, 1 epoch, effective batch 8 (batch 1 × grad accum 8 vì VRAM 6GB), max_length 1536, seed 21 · rows: 1040 (360 trajectory tool; pool 1058 → 782 sau lọc verdict → 727 sau khử trùng; 3.1% token mang loss) · thời gian: 26.9 phút (130 step).
Loss giảm từ 0.68 (step 5) xuống 0.016 (step 30) rồi ~0.005 ở cuối. Con số này chỉ cho biết model chép lại rất tốt khoảng 34k token quyết định trên dữ liệu train (vốn sinh theo template). Nó không nói model có gọi đúng tool trên task dev chưa thấy hay không, nên tôi không dùng loss để kết luận mà dựa vào bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, cùng task IDs cho mọi run, temperature 0.7, tất cả nhãn `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.27 | 13249 |
| adapted | zero | 0.93 | 3531 |
| regression: contract còn lại (SQL, cùng prompt few) | base → adapted | 0.17 → 0.33 | 1623 → 1223 |

Base zero-shot chỉ được 0.07 pass^k, nên few-shot là baseline cần thắng.

Kết luận: Trên contract A (tool-call), adapter dùng prompt zero thắng prompt mạnh nhất của base. pass^3 tăng từ 0.27 lên 0.93 (16 → 56/60 task đạt cả 3 lượt). Token / task giải được giảm khoảng 3.8 lần (13249 → 3531), vì prompt ngắn hơn (1052 so với 1916 token/call) và ít lượt hỏng hơn. Base hỏng chủ yếu vì bỏ luật vận hành: huỷ/từ chối hoặc trả lời mà không gọi `get_shipment`, và không thực hiện hành động (đổi xe, tạo ticket, nhắn khách). Adapted còn 10 lượt hỏng (7 lượt không đổi trạng thái xe, 3 lượt chưa huỷ lô). Contract B (SQL) không bị hỏng mà còn tăng (0.17 → 0.33), nhưng phần lớn là nhờ format: base few-shot sai luật "đúng một khối ```sql```" ở 54/180 lượt (format 0.70), còn adapted thì 1.00. Các lỗi "kết quả lệch" (thiếu `LIMIT`, lọc sai cột) vẫn còn ở cả hai. Vì vậy tôi không coi đây là bằng chứng adapter viết SQL giỏi hơn. Cái giá phải trả: 27 phút GPU để train, và run adapted trên HF (LoRA chưa merge) chạy lâu hơn (625 s so với 281 s cho 180 episode).

## 4 · Export
Chạy lại 30 task dev tool đầu tiên, k = 3, qua `llama-server --jinja` (llama.cpp b12977, bản Windows CPU), cùng task IDs với điểm trước export.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.93 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.93 |
| n21-Q4_K_M.gguf | 396.7 | 0.87 |

Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự), và format tool-call vẫn là 1.00 ở cả ba file, nên export không làm hỏng contract. f16 và Q8_0 giữ điểm (28–29/30 task so với 28/30 trước export; chênh 1 task nằm trong nhiễu sampling). Q4_K_M mất 2 task (26/30) với pass^1 vẫn 0.96: lỗi là 4 lượt quên đổi trạng thái xe. Tôi nghĩ Q4 làm model kém ổn định hơn một chút, nhưng 30 task là quá ít để khẳng định chắc.

## 5 · Điều chúng tôi chưa chắc
- Mẫu nhỏ: 60 task dev mỗi contract (export chỉ 30), k = 3, một seed train (21), một lần chạy. Mỗi task là 0.017 pass^k ở bước 3 và 0.033 ở bước 4, nên các chênh lệch nhỏ (như f16 0.97 so với HF 0.93) không có ý nghĩa.
- Dữ liệu LogiX là synthetic và sinh theo template: task dev khác ID với train nhưng cách hỏi và luật giống nhau. Kết quả 0.93 đo khả năng tổng quát trong cùng phân phối, không phải với người dùng thật.
- Base chỉ được thử `zero` và `few` (4 ví dụ), chưa chạy `--many`; baseline có thể mạnh hơn nếu cho nhiều ví dụ hơn.
- Khác cấu hình chuẩn do máy: train batch 1 × accum 8 (thay vì 2 × 4), eval `--batch 8` (thay vì 16, nên seed sampling của từng batch khác Colab). Tôi phải tắt hub kernels của transformers (`USE_HUB_KERNELS=NO`) vì kernel liger cần `triton`, không có trên Windows. GGUF chạy trên CPU (gpu_layers = 0, như mặc định của script).
- Regression SQL tăng chủ yếu nhờ format. Tính từ `trials`, chỉ xét các lượt đúng format thì tỉ lệ đúng gần như ngang nhau: base 56/126 (0.44), adapted 75/180 (0.42). Adapter không làm SQL giỏi hơn, và có thể kém hơn một chút; với chừng này lượt chạy thì tôi không phân biệt được.
