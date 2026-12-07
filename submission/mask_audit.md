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

- Ở dòng này chỉ 37 / 1194 token (3.1%) mang loss: đúng khối `<tool_call>{assign_vehicle …}</tool_call><|im_end|>` của quyết định cuối. System prompt, câu của user, hai lượt tool-call trước (`get_shipment`, `find_vehicles`), khối `<think></think>` rỗng và mọi `<tool_response>` đều là context: model đọc nhưng không bị chấm.
- Tool result không được tính loss vì đó là thứ database trả về, không phải thứ model phải viết. Nếu train lên nó, model học cách tự bịa observation (ví dụ tự viết ra danh sách xe `XL-89`, `XL-87`) thay vì gọi tool rồi đợi kết quả thật.
- Với `--mode everything`, số token supervised là 1194 / 1194 (100%) và kiểm tra "tool results supervised?" thành `True`: model bị train để chép lại system prompt, schema tool, câu user và cả tool_response. Tín hiệu của quyết định thật (37 token) bị pha loãng khoảng 32 lần.
- Khi render cả trajectory một lần thì chỉ 1/4 lượt assistant có prompt inference là prefix của text train (lượt cuối), vì chat template Qwen3 chỉ chèn `<think>\n\n</think>` cho lượt assistant cuối. Vì vậy pipeline tách mỗi quyết định thành một dòng riêng, và ở dòng này prompt lúc inference đúng là prefix của text train (`True`).
