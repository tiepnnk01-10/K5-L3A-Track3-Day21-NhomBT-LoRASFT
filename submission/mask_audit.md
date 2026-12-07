# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mode `decision`, chỉ 37 / 1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của dòng (gọi `assign_vehicle` cho LX-0260 với xe XL-89). Toàn bộ phần còn lại bị loại khỏi loss: system prompt với 5 luật và schema 6 tool, câu của người dùng, các lượt `get_shipment` / `find_vehicles` đã gọi trước đó, và hai khối `<tool_response>`. Tool result không được tính loss vì đó là dữ liệu do thế giới (database) trả về, không phải thứ model sinh ra; nếu train lên nó, model sẽ học cách tự bịa observation (ví dụ tự viết ra danh sách xe rảnh) thay vì gọi tool rồi đọc kết quả thật. Với `--mode everything`, 1194 / 1194 token (100%) mang loss, kể cả tool result và system prompt, nên gradient bị chi phối bởi việc chép lại prompt và observation thay vì học quyết định tool-call. Script cũng kiểm tra prompt lúc inference là prefix của text lúc train (True); nếu render cả trajectory thành một chuỗi thì chỉ 1/4 lượt còn đúng prefix (template của Qwen3 xử lý khối `<think>` ở các lượt cũ khác với lượt cuối), nên tách mỗi quyết định thành một dòng là cần thiết.
