# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

- Công cụ: Claude (Claude Opus 5.5), dùng ngày 10/12/2026.
- Cách dùng: sau mỗi phần mình dán số của chính mình và câu lệnh phản biện mẫu trong docs, yêu cầu AI chỉ ra chỗ yếu và đặt câu hỏi, không đưa đáp án, không bịa số. Mình tự quyết sửa hay giữ.
- Dữ liệu đưa cho AI: chỉ số của Đề bài 2 và kết quả trong file `CS9_Workshop.xlsx`. Không dán dữ liệu khách hàng thật hay thông tin cá nhân của ai.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phản biện Phần A | Đọc 11 giao dịch và báo cáo kết quả mình tự lập, chỉ ra hai chỗ dễ nhầm kỳ: 240 triệu ngân hàng X trả trước và 90 triệu dự án Y trả sau; hỏi 2 câu để mình tự soát | Soát lại giao dịch 5 và 6 với ghi chú cột F | Giữ cách ghi 20 triệu/tháng cho ngân hàng X và 90 triệu vào tháng 2 cho Y. G33 báo Đạt (lỗ 3 tháng −174), G52 và G71 Đạt |
| Câu 1 Phần A | Hỏi lại: lợi nhuận tháng 2 có phải là thay đổi tiền mặt tháng 2 không | Tự nháp riêng tiền vào và ra của tháng 2 | Tiền tháng 2 giảm 88 triệu dù lãi 2 triệu; tính lại theo cách gián tiếp (2 + 10 − 90 + 10 − 20) cũng ra −88 |
| Phản biện NV1 · chi phí mỗi việc | Nêu 3 khoản phục vụ có thể bị quên: lưu bài nộp, giáo viên hiệu chỉnh hằng tháng, gọi lại khi lỗi | Đối chiếu từng khoản với bảng Đề 2 | Cả 3 khoản đã có (B13 80 đ, B17 150 đ, B12 5%), không thêm khoản nào. Phần chìm 110,5%, trên mốc 30% |
| Phản biện NV2 · định giá | Đóng vai trung tâm lớn, nêu 2 lý do có thể mặc cả: phí vượt cộng dồn lên 14,35 triệu/tháng; trung tâm có thể đòi gói trọn | Tách lý do nào là suy đoán, lý do nào cần phỏng vấn trung tâm | Giữ phí vượt 5.500 đ vì cao hơn giá sàn 4.858 đ. Phép thử 1: trung tâm lớn trả 57,4% tiền giáo viên chấm, trong vùng 50–70%. Gói trọn thì tiền AI ÷ doanh thu lên 1,04 nên không bán. Ghi rủi ro này vào câu 3 sheet 7 |
| Phản biện NV3 · ba kịch bản | Đóng vai nhà đầu tư, chỉ ra 3 giả định cần bằng chứng nhất: tỷ lệ rời bỏ 4,5%, khách mới tháng đầu 10, CAC 7 triệu | Giữ số của đề (đề giả định), thêm cách đo ở cột nguồn | F9 ghi "sẽ đo bằng số trung tâm huỷ gói mỗi tháng trong đợt thử". Không sửa giả định nào để ô chuyển sang Đạt; B21, B22 Đạt với cú sốc mặc định |
| Phản biện NV4 · quyết định | Đọc 5 câu, nêu 3 chỗ chưa khớp: kế hoạch cắt giảm chưa có số, câu 2 chưa gọi tên đủ 3 phép thử, THÌ trong luật chỉ có một việc | Tự chạy thử trong Excel (đổi giá token còn một nửa, tỷ lệ chia 30%, rồi đóng không lưu) và viết lại câu 1, 2, 4 | Chấm theo lô đẩy tháng hết tiền ở kịch bản xấu từ 17 lên 22; chia 30% thì biên sau chia còn 45,1%, nên đặt trần đàm phán 25%. File nộp vẫn giữ số Đề 2 (NPV cơ sở 3.513,1 triệu) |
| Phản biện 3 slide | Kiểm câu đầu Slide 1 đã có quyết định, giá và lý do; đặt 2 câu hỏi khó: trung tâm lớn bỏ đi thì sao, đối tác đòi 30% thì sao | Chuẩn bị câu trả lời bằng số trong file | Trung tâm lớn bỏ đi: NPV còn −58 triệu (sheet 5, dòng 68). Đối tác 30%: biên 45,1%. `kiem_nop_bai.py`: Slide 2 khớp file 9/9 dòng |
| Bộ slide chiếu chung | Dựng bản nháp 3 slide PowerPoint từ `slide-trinh-bay.md` | Soát từng con số trên slide với file Excel, tập nói bấm giờ | Số trên 3 slide khớp file; sửa tiêu đề slide 1 bị ngắt dòng; tập nói 2 lần, lần sau còn 2 phút 50 giây |

## Câu lệnh đã dùng

Lấy từ phần "Phản biện bằng AI" cuối mỗi file docs, thay phần trong ngoặc vuông bằng số của mình:

- Phần A: [docs/03](../docs/03-phan-a-tai-chinh.md), "Đừng đưa đáp án. Chỉ ra chỗ có thể nhầm ngày thu, chi tiền với kỳ phát sinh; hỏi 2 câu để tôi tự sửa."
- NV1: [docs/04](../docs/04-nhiem-vu-1-chi-phi.md), "Chỉ ra tối đa 3 khoản phục vụ có thể bị quên hoặc ước thấp, kèm cách đo nhanh."
- NV2: [docs/05](../docs/05-nhiem-vu-2-dinh-gia.md), "Bạn đóng vai [khách trả tiền]… Nêu 2 lý do khách có thể từ chối hoặc mặc cả."
- NV3: [docs/06](../docs/06-nhiem-vu-3-kich-ban.md), "Bạn đóng vai nhà đầu tư phản biện… Chỉ ra 3 giả định cần bằng chứng nhất."
- NV4: [docs/07](../docs/07-nhiem-vu-4-quyet-dinh.md), "Nêu tối đa 3 chỗ quyết định chưa khớp số hoặc luật chưa đủ NẾU – TRONG – THÌ – KHÔNG THÌ."
- NV5: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md), "Kiểm tra câu đầu đã có quyết định, giá và lý do chưa. Đặt 2 câu hỏi khó cần trả lời bằng số."

## Những gì mình tự quyết, không để AI quyết

- Chọn Đề 2 · ChấmNhanh cùng nhóm.
- Chọn Thử nghiệm nhỏ (10 trung tâm, 3 tháng), kế hoạch cắt giảm và trần chia đối tác 25%.
- Giữ nguyên số của đề và cú sốc mặc định; không đổi giả định nào chỉ để ô báo Đạt.
- Mọi con số AI nhắc tới, mình đối chiếu lại trong file Excel trước khi đưa vào bài.
