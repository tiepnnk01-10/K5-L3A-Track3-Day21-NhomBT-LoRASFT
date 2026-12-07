# LAB 21 · Nhóm

Tên nhóm: NhomBT · Lớp: L3A · Repo: K5-L3A-Track3-Day21-NhomBT-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Nguyễn Nghiêm Khánh Tiệp (trưởng nhóm) | 2A202603863 | CP1 mask audit, CP2 train LoRA + upload adapter, REPORT §1 §2 | [có / chưa] |
| 2 | Nguyễn Võ Thái Bảo | 2A202603638 | CP3 so sánh + regression, CP4 export GGUF + round-trip, REPORT §3 §4 §5, verify + nộp | [có / chưa] |

# Cá nhân

## NguyenNghiemKhanhTiep-2A202603863

- Checkpoint đã làm: CP1, CP2
- Đã làm gì: Chạy mask audit ở mode decision và everything, viết nhận xét trong `submission/mask_audit.md`. Chạy smoke train trên CPU để kiểm tra pipeline, rồi train LoRA đầy đủ (1040 dòng, 11.2 phút) trên Colab T4 bằng `notebooks/CP2_train_colab.ipynb`, upload adapter lên Drive. Viết REPORT §1, §2 và bàn giao adapter cho Bảo làm CP3–CP4.
- Đóng góp: 50%

## NguyenVoThaiBao-2A202603638

- Checkpoint đã làm: CP3, CP4
- Đã làm gì: Chạy CP3 live trên Colab T4, so sánh base zero/few với adapter trên cùng 60 task dev và kiểm tra regression SQL; đối chiếu pass^k với trial gốc. Merge adapter, export GGUF f16/Q8_0/Q4_K_M, chạy round-trip trên cùng 30 task và thử thêm `--no-template-kwargs`; viết REPORT §3–§5.
- Đóng góp: 50%
