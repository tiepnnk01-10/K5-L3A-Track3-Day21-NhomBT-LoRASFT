# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Nghiêm Khánh Tiệp, Nguyễn Võ Thái Bảo · Máy: CP1 + smoke train trên CPU (Intel, 16 GB RAM); train đầy đủ trên Colab T4 (fp16); CP3–CP4: [điền máy chạy] · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NhomBT-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: https://drive.google.com/file/d/1zSfib9r3tDbUMdw1Q_JX8iNWDvr8PcfB/view?usp=sharing (`n21-lora.zip`) · Link GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5)

## 1 · Mask audit
Ở mode `decision` chỉ có khối `<tool_call>…</tool_call><|im_end|>` cuối cùng của mỗi dòng mang loss: 37 / 1194 token (3.1%) ở row mẫu A-0002, và 2.85% trên 32 dòng smoke. System prompt, câu người dùng, các tool-call trước đó và mọi `<tool_response>` đều bị loại. Tool result bị loại vì đó là dữ liệu thế giới trả về chứ không phải lời của model; train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text train (script assert True).

## 2 · Train
Config: contract A (tool), LoRA r=16, α=32, dropout 0.05, all-linear, lr 2e-4 cosine (warmup 10), 1 epoch, effective batch 8, seed 21 · rows: 1040 (pool 1058 → lọc verdict 782 → khử trùng 727 trajectory → tách mỗi quyết định một dòng; task dev bị loại, script assert) · 130 step · 10,092,544 tham số train (1.67%) · supervised 3.08% token · thời gian: 11.2 phút trên Colab T4 (`results/train_meta.json`).
Loss giảm từ 0.6452 (step 5) xuống dưới 0.02 từ step 30 và 0.0039 ở step 130: model đã thuộc gần như hoàn toàn các tool-call trong train. Loss thấp chỉ nói model chép lại tốt các quyết định đã thấy, không nói nó làm đúng task dev chưa thấy (state cuối của database), và loss gần 0 còn có thể là dấu hiệu học thuộc; vì vậy kết luận chỉ dựa vào pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
