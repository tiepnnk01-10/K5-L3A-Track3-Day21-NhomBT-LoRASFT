# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Nghiêm Khánh Tiệp, Nguyễn Võ Thái Bảo · Máy: CP1 + smoke train trên CPU (Intel, 16 GB RAM); train đầy đủ trên Colab T4 (fp16); CP3–CP4: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NhomBT-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: [n21-lora.zip](https://drive.google.com/file/d/1zSfib9r3tDbUMdw1Q_JX8iNWDvr8PcfB/view?usp=sharing) · Link GGUF: [n21-Q4_K_M.gguf](https://drive.google.com/file/d/1yJHjQpl20gkqC4eJC9-co_dCAPJuHW-I/view?usp=sharing) · Công cụ AI đã dùng: Claude Code, OpenAI Codex

## 1 · Mask audit
Ở mode `decision` chỉ có khối `<tool_call>…</tool_call><|im_end|>` cuối cùng của mỗi dòng mang loss: 37 / 1194 token (3.1%) ở row mẫu A-0002, và 2.85% trên 32 dòng smoke. System prompt, câu người dùng, các tool-call trước đó và mọi `<tool_response>` đều bị loại. Tool result bị loại vì đó là dữ liệu thế giới trả về chứ không phải lời của model; train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text train (script assert True).

## 2 · Train
Config: contract A (tool), LoRA r=16, α=32, dropout 0.05, all-linear, lr 2e-4 cosine (warmup 10), 1 epoch, effective batch 8, seed 21 · rows: 1040 (pool 1058 → lọc verdict 782 → khử trùng 727 trajectory → tách mỗi quyết định một dòng; task dev bị loại, script assert) · 130 step · 10,092,544 tham số train (1.67%) · supervised 3.08% token · thời gian: 11.2 phút trên Colab T4 (`results/train_meta.json`).
Loss giảm từ 0.6452 (step 5) xuống dưới 0.02 từ step 30 và 0.0039 ở step 130: model đã thuộc gần như hoàn toàn các tool-call trong train. Loss thấp chỉ nói model chép lại tốt các quyết định đã thấy, không nói nó làm đúng task dev chưa thấy (state cuối của database), và loss gần 0 còn có thể là dấu hiệu học thuộc; vì vậy kết luận chỉ dựa vào pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)
Chạy live trên 60 task dev mỗi contract, temperature 0.7. Lệnh: `python steps/3_compare.py --adapter adapters/n21-lora --batch 4`; batch 16 hết VRAM ở few-shot nên chạy lại toàn bộ với batch 4 (HF fp32 trên T4).

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ train) | 0.2667 (≈ 0.27) | 13283 |
| adapted | zero | 0.9667 (≈ 0.97) | 3411 |
| regression SQL (không train) | few: base → adapted | 0.1667 → 0.3333 | |

Adapter thắng base few-shot trên tool, đồng thời giảm tokens/solved từ 13283 xuống 3411, tính cả token của lượt hỏng. SQL cũng tăng nhưng pass^3 chỉ 0.3333 nên chưa đủ tin cậy. Số liệu lấy từ `results/compare.json` và khớp các trial gốc.

## 4 · Export
Chạy `python steps/4_export.py --adapter adapters/n21-lora --limit 30`, k = 3. HF được tính lại từ trial CP3 trên đúng 30 task IDs của GGUF.

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 1.0000 |
| n21-f16.gguf | 1198.2 | 0.9667 |
| n21-Q8_0.gguf | 639.4 | 0.9667 |
| n21-Q4_K_M.gguf | 396.7 | 0.9000 |

Cả ba GGUF có chat template (4168 ký tự), mặc định gửi `enable_thinking=false`. f16 và Q8 giảm 0.0333 so với HF; Q4 giảm 0.1000 và còn 33.1% dung lượng f16. Vì f16 cũng giảm điểm nên chưa thể quy toàn bộ chênh lệch cho lượng tử hóa.

Bonus: thêm `--no-template-kwargs`, pass^3 của f16/Q8/Q4 giảm còn 0.3000/0.3000/0.2333, format còn 0.9155/0.9281/0.8784. Bỏ kwargs bật lại thinking mặc định, khác chế độ non-thinking lúc train; log có 42/44/44 trial không có câu trả lời cuối trong 90 trial mỗi file. Kết quả lưu riêng ở `results/bonus/no-template-kwargs/`; SHA-256 GGUF trước/sau bonus giống nhau (`results/runtime.json`).

## 5 · Điều chúng tôi chưa chắc
CP3 có 60 task mỗi contract, CP4 có 30 task tool, k = 3 và chỉ một seed train 21; chưa chạy nhiều seed hoặc tính khoảng tin cậy. Dữ liệu LogiX là synthetic, chưa đo SQL sau export nên chưa thể suy rộng sang thực tế. HF fp32 và llama.cpp dùng backend/dtype khác nhau; chênh lệch còn có thể đến từ sampling và template.
