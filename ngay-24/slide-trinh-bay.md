# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Mình đề xuất thử nghiệm nhỏ ChấmNhanh với 10 trung tâm trong 3 tháng, giá 3.900.000 đồng/tháng cho 600 bài (quá thì 5.500 đ/bài), vì kịch bản cơ sở lãi NPV 3.513 triệu nhưng kịch bản xấu thì tháng 17 hết tiền.

- Trung tâm lớn trả 14,35 triệu/tháng, chỉ bằng 57,4% tiền thuê giáo viên chấm (25 triệu), nên vẫn có lợi cho họ.
- Sau 3 tháng, mở rộng nếu doanh thu bình quân còn từ 5 triệu/trung tâm và mỗi tháng mất không quá 4,5% khách.
- Chia 20% cho đối tác còn biên 55,1%; chia 30% tụt xuống 45,1%. Trần đàm phán của mình là 25%.
- Nếu đi vào kịch bản xấu: chuyển sang chấm theo lô (giá token giảm một nửa) thì hết tiền lùi từ tháng 17 tới tháng 22; bớt thêm 1 vị trí từ tháng 7 là qua được tháng 24.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đ/bài (gọi AI 769 đ, giáo viên kiểm tra 600 đ) | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 | Sheet 4, D12 |
| NPV 24 tháng | 3.513,1 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.233,8 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 17 | Sheet 5, D47 |

## Slide 3 · Rủi ro

Rủi ro lớn nhất là doanh thu bình quân mỗi trung tâm. Giảm 20% thôi là NPV mất 2.906 triệu, gần gấp đôi biến đứng thứ hai (khách mới tháng đầu, −1.483 triệu). Nó dễ trượt vì 55,1% doanh thu nằm ở 25% trung tâm lớn: nhóm này bỏ đi, thay bằng trung tâm nhỏ, là NPV còn −58 triệu.

Luật xử lý: NẾU doanh thu bình quân sau chia đối tác dưới 3.950.400 đ/trung tâm/tháng, TRONG 2 tháng liền trên ít nhất 10 trung tâm, THÌ ngừng ký trung tâm mới, chuyển sang chấm theo lô và làm gói riêng cho trung tâm trên 2.000 bài. KHÔNG THÌ không hạ phí vượt dưới giá sàn 4.858 đ/bài, không chia đối tác quá 25%.

Mỗi tuần mình theo dõi 4 mức: doanh thu bình quân 3.950.400 đ, biên gộp 44,7%, CAC 16,45 triệu, chia đối tác 39,3%. Chạm mức là nguy, còn cách dưới 10% là đáng lo. Tín hiệu sớm nhất: trung tâm lớn nào giảm số bài 2 tuần liền thì gọi hỏi ngay.

## Link slide của nhóm (nếu có)

[slide-nhom-ChamNhanh.pptx](slide-nhom-ChamNhanh.pptx) (3 slide chiếu chung của nhóm, lời nói ở phần ghi chú từng slide)
