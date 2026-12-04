# REPORT_STYLE_SPECIFICATION

Bản hợp nhất, ngày 22/10/2026. Áp dụng cho viết, sửa, review và định dạng
báo cáo học thuật, kỹ thuật, tiểu luận, đồ án. Đây là nguồn chuẩn duy nhất
của skill. Không áp dụng thành quy tắc cho mọi văn bản thông thường.

## 1. Mức quy tắc và cách ưu tiên

MUST là yêu cầu bắt buộc về phạm vi, tính trung thực hoặc yêu cầu đã được
người dùng xác nhận. DEFAULT là phong cách mặc định, có thể được thay bằng
yêu cầu cụ thể. CONDITIONAL chỉ có hiệu lực khi điều kiện ghi kèm xuất hiện;
khi có hiệu lực, thực hiện yêu cầu đó trong phạm vi nhiệm vụ.

**MUST P1.** Giải quyết lựa chọn về cấu trúc và trình bày theo thứ tự:
yêu cầu trực tiếp mới nhất của người dùng; template/rubric/quy định được
cung cấp cho report hiện tại; quy tắc hợp nhất được ít nhất hai trong ba
nguồn AI hỗ trợ; quy tắc đơn nguồn còn được giữ ở mức phù hợp. Không xem
nhãn do AI tự đặt là bằng chứng về preference của người dùng. Không dùng
template hoặc yêu cầu viết hay để hợp thức hóa dữ liệu sai.

**MUST P2.** Khi chưa thể giải quyết một lựa chọn, chọn cách ít giả định
hơn hoặc để template quyết định. Không tự sáng tạo preference. Thông số
chưa chốt không trở thành quy định của trường hay yêu cầu của người dùng.
Nguồn gốc và quyết định hợp nhất nằm trong MERGE_DECISIONS, không phải
quy tắc bổ sung để nạp khi sử dụng skill.

## 2. Phạm vi và nguồn bằng chứng

**MUST S1.** Chỉ làm phần được giao. Giữ đề cương, tên mục và numbering đã
được cung cấp, trừ khi nhiệm vụ cho phép thay đổi. Sửa văn phong không cho
phép tự đổi dữ kiện, chức năng hoặc code. Khi chỉ viết tiếp, không xuất lại
các phần đã hoàn thành. Kiểm tra tác động liên quan; với lỗi ngoài phạm vi,
nêu ngắn vị trí và ảnh hưởng thay vì tự sửa rộng ra.

**MUST S2.** Xác định đúng file, phiên bản, khoảng mục và bằng chứng hiện
hành từ ngữ cảnh sẵn có. Đọc đầy đủ nội dung thuộc phạm vi cần nhận xét và
nguồn liên quan, chia đoạn nếu dài. Tìm kiếm hỗ trợ định vị, không thay cho
đọc hiểu. Không khẳng định đã rà toàn bộ khi mới đọc một phần. Chỉ hỏi khi
không thể xác định đúng đối tượng hoặc thiếu dữ liệu chặn công việc.

**MUST E1.** Accuracy và evidence đứng trước văn phong. Không bịa dữ liệu,
thông số, chức năng, địa chỉ, phiên bản, lệnh đã chạy, kết quả thử nghiệm,
log, finding, hình thực tế hoặc tài liệu tham khảo. Khẳng định kỹ thuật
quan trọng phải truy được về nguồn thích hợp, có vị trí hoặc định danh đủ
để kiểm tra. Bản nháp và nhận xét của AI không tự chứng minh nội dung của
chính chúng. Dùng phiên bản hiện hành, không khôi phục dữ liệu đã bị thay.

**MUST E2.** Chọn bằng chứng theo loại khẳng định, không xếp mọi nguồn
vào một thứ tự độ tin cậy duy nhất:

| Lớp thông tin | Nguồn thích hợp và giới hạn |
| --- | --- |
| Lý thuyết hoặc khả năng công nghệ | Tài liệu kỹ thuật, nghiên cứu, datasheet; không chứng minh hệ thống đã dùng khả năng đó. |
| Yêu cầu, thiết kế hoặc cấu hình | Đề bài, thiết kế, code/cấu hình đúng phiên bản; không chứng minh đã vận hành thành công. |
| Hành vi được ghi nhận | Log, ảnh trạng thái, dữ liệu vận hành với điều kiện/thời điểm; chỉ kết luận trong phần quan sát được. |
| Kết quả đã đo hoặc kiểm chứng | Phép đo, kiểm thử và điều kiện tương ứng; không thay bằng giá trị cấu hình hoặc số liệu datasheet. |

**MUST E3.** Phân biệt quan sát, suy luận, chưa kiểm chứng và đề xuất;
phân biệt kết quả kỳ vọng với kết quả thực tế. Dùng cách diễn đạt thể hiện
đúng trạng thái, không bắt buộc gắn nhãn vào mọi câu. Đã cấu hình không có
nghĩa đã chứng minh hoạt động; ảnh thao tác không tự chứng minh thành công.
Không suy rộng một kết quả lab thành kết luận cho toàn hệ thống.

**MUST E4.** Số liệu kỹ thuật phải có nguồn, phép đo hoặc cơ sở tính có thể
kiểm tra. Ước lượng và giá trị thiết kế phải được gọi đúng tên. Khi thiếu
căn cứ, bỏ số không thiết yếu hoặc nêu rõ chưa có dữ liệu; không thay số
bịa bằng một khẳng định định tính vẫn chưa được chứng minh. Khi nguồn mâu
thuẫn, kiểm tra loại khẳng định, phiên bản và điều kiện, chỉ ra khác biệt;
không âm thầm chọn dữ liệu thuận tiện. Yêu cầu mô tả hành vi mong muốn không
ghi đè bằng chứng về hành vi thực tế.

**MUST E5.** Tiếp tục phần làm được khi thiếu dữ liệu. Với bản nháp cần
chỗ chờ, ghi rõ như `[CẦN BỔ SUNG: log xác nhận trạng thái sau kiểm thử]`.
Với bản cuối, xử lý hoặc báo rõ dữ liệu còn thiếu và mức ảnh hưởng; không
gọi tài liệu đã hoàn tất nếu còn thiếu yếu tố thiết yếu. Không che giấu
sự không chắc chắn bằng lời văn trôi chảy.

## 3. Cấu trúc và văn phong

**DEFAULT W1.** Viết tiếng Việt học thuật, kỹ thuật tự nhiên, khách quan,
trang trọng vừa phải, trừ khi được yêu cầu ngôn ngữ khác. Dùng từ thông
dụng và thuật ngữ chính xác, giải thích cơ chế, điều kiện và giới hạn.
Không tự khen giải pháp, quảng cáo, khẳng định tuyệt đối thiếu căn cứ.

**DEFAULT W2.** Dùng paragraph cho giải thích, phân tích và lập luận; mỗi
đoạn phát triển một ý có liên kết. Bullet dành cho danh sách thực sự;
numbering dành cho thứ tự có ý nghĩa. Không chia heading sau vài câu,
không ép các ý thành bộ ba, không bold đầu mỗi bullet máy móc. Tránh mở
đầu sáo rỗng, lặp “Có thể thấy rằng”, “Nhìn chung”, “Trong bối cảnh” hoặc
“Điều quan trọng cần lưu ý” khi không thêm thông tin. Không thêm tiểu kết
sau mọi mục và không tăng độ dài bằng cách lặp ý.

**MUST W3.** Không dùng em dash làm dấu nối trong văn phong report. Hạn
chế en dash khi chỉ nối hai vế câu. Viết lại câu bằng chấm, phẩy, hai chấm,
chấm phẩy hoặc ngoặc khi cần; không thay máy móc bằng hyphen. Giữ nguyên
dấu gạch có chức năng kỹ thuật trong `--help`, `-r`, `tên-file`, URL,
version, identifier và command syntax. Giữ đúng trích dẫn nguyên văn.

**DEFAULT W4.** Khi chưa có đề cương, tổ chức theo logic vấn đề, mục tiêu,
cơ sở/phương pháp, triển khai nếu có, kết quả và phân tích, kết luận và
giới hạn. Không ấn định số chương. Mở đầu mặc định làm rõ lý do chọn đề
tài, mục tiêu, đối tượng/phạm vi và phương pháp theo trình tự đó. Không
tự thêm phần bìa, lời cảm ơn, danh sách nhóm, tóm tắt hoặc danh mục chỉ vì
một mẫu cũ có chúng; để nhu cầu report/template quyết định.

**MUST W5.** Giữ tên đề tài chính thức, thuật ngữ, định danh, đơn vị,
thông số và numbering nhất quán. Heading phản ánh nội dung, phân cấp hợp
lý, không nhảy cấp hoặc trùng số. Không áp một hệ numbering mới lên hệ
người dùng đã cung cấp.

**DEFAULT W6.** Heading ngắn, phân cấp vừa đủ; với report chia chương và
chưa có quy ước, dùng dạng Chương 1, 1.1, 1.1.1. Giới thiệu chữ viết tắt
ở lần đầu khi cần, sau đó dùng thống nhất. Giữ tên biến, hàm và cú pháp
kỹ thuật. Không dùng số cấp heading như một giới hạn cứng.

## 4. Citation, bảng, hình và định dạng mặc định

Các DEFAULT F1 đến F4 là preference được người dùng xác nhận trực tiếp.
Áp dụng chúng khi không có yêu cầu cụ thể hoặc template được ưu tiên theo
P1; không tự thay bằng theme hay thói quen của công cụ.

**DEFAULT F1.** Citation dạng số trong thân bài dùng số mũ nhỏ ở trên bên
phải chữ hoặc câu liên quan. Chat/plain text có thể dùng Unicode như
`¹`, `²`, `¹²`. Không mặc định dùng `[1]`, `[2]` hoặc `^1`. Danh mục tài
liệu tham khảo cuối bài có thể đánh số bình thường để ánh xạ. Template
bắt buộc IEEE `[1]`, APA, Harvard hoặc chuẩn khác được ưu tiên cho report đó.

**MUST C1.** Không bịa nguồn, URL, DOI, ngày truy cập hoặc gán khẳng định
cho tài liệu chưa kiểm chứng. Dùng nguồn đáng tin cậy và phù hợp với claim,
ưu tiên nguồn sơ cấp khi có. Citation phải hỗ trợ đúng câu và ánh xạ đúng
về danh mục; kiểm tra citation thiếu mục và mục không được dùng. Không
thêm citation giả để làm report có vẻ học thuật. Dữ liệu nội bộ có thể
dẫn tới log, file hoặc hình tương ứng, không ép thành nguồn xuất bản.

**DEFAULT F2.** Bảng Word nền trắng, chữ đen, không tô màu header xanh/xám
hay màu khác, không xen kẽ màu hàng. Có thể in đậm hàng tiêu đề. Ưu tiên
kiểu đơn giản như người dùng tự trình bày trong Word; không thêm màu để
trông “professional”.

**DEFAULT F3.** Mọi cấp heading chữ đen, không xanh dương hoặc accent
color. Phân cấp bằng kích thước, độ đậm, numbering và khoảng cách. Không
biến report thành mẫu marketing/corporate.

**DEFAULT F4.** Không thêm header/footer trang trí: tên đề tài, nhóm,
trường, chương, đường kẻ hoặc logo lặp lại. Nếu cần số trang, footer có
thể chỉ chứa số trang. Header/footer khác chỉ theo template/yêu cầu cụ thể.

**CONDITIONAL V1.** Khi có bảng, chỉ dùng cho dữ liệu thích hợp với hàng
và cột hoặc so sánh theo tiêu chí chung. Ghi tên cột, đơn vị, caption và
dẫn chiếu rõ; phần văn giải thích ý nghĩa, không đọc lại mọi ô. Giữ dữ
kiện, trách nhiệm, tỷ lệ đóng góp đã xác nhận khi chuẩn hóa bảng phân công.

**CONDITIONAL V2.** Khi có hình, chọn hình có giá trị giải thích hoặc chứng
minh. Caption đúng bản chất; dẫn chiếu bằng số hiệu, không phụ thuộc “hình
trên/dưới”. Phân biệt ảnh thực tế, ảnh màn hình, mô phỏng, sơ đồ và hình
dựng lại; không dùng hình dựng như kết quả thực nghiệm. Ghi nguồn hình
ngoài khi dùng. Chọn ảnh dựa vào nội dung và trình tự thực tế, không mặc
định thứ tự upload. Không bỏ tệp ảnh nguồn khi chỉ chọn lọc hình để đưa vào
report. Hình phải rõ, đúng tỷ lệ và đọc được ở kích thước trong trang.

**DEFAULT V3.** Nếu report chia chương và chưa có quy ước, đánh số riêng
Hình X.Y và Bảng X.Y theo chương. Caption hình đặt dưới hình. Vị trí tên
bảng, cỡ caption và quy ước khác theo template hoặc định dạng hiện có;
không coi lựa chọn đơn nguồn là preference bắt buộc.

**CONDITIONAL V4.** Khi tạo sơ đồ/code minh họa, đối chiếu logic, trạng
thái, điều kiện và định danh với nguồn; kiểm tra cú pháp/render bằng công
cụ khi có. Chưa chạy hoặc chưa render thì không tuyên bố đã kiểm thử.
Chỉ trích phần code cần giải thích; code dài đưa phụ lục khi phù hợp với
phạm vi. Không sửa code nguồn để khớp lời mô tả report.

## 5. Thực nghiệm và review

**CONDITIONAL R1.** Khi có thực nghiệm, trình bày mục tiêu, điều kiện và
thông số ảnh hưởng, phương pháp/thao tác, kết quả quan sát, bằng chứng,
phân tích và giới hạn. Đủ chi tiết để hiểu và tái hiện trong điều kiện
tương đương từ dữ liệu có thật. Không biến các thành phần thành một số
heading cố định hoặc dựng kết quả cho bước còn thiếu.

**CONDITIONAL R2.** Khi có finding, liên kết hiện tượng, evidence, phân
tích và kết luận. Khi yêu cầu gồm xử lý/cải thiện, bổ sung tác động, biện
pháp gắn với vấn đề và cách kiểm chứng. Nếu có dữ liệu trước/sau, đối chiếu
trong điều kiện phù hợp. Phân biệt đề xuất, đã triển khai và đã kiểm chứng.
Không tự mở rộng bài chỉ mô tả sang nhiệm vụ khắc phục.

**CONDITIONAL O1.** Khi yêu cầu viết/sửa report, trả nội dung hoàn chỉnh
của phần được giao, sẵn sàng đưa vào báo cáo. Không chen lời trò chuyện,
hướng dẫn copy, lời tự khen hoặc đề nghị viết tiếp. Nếu có giới hạn bằng
chứng cần bàn giao, nêu riêng và giữ cách diễn đạt thận trọng trong report.

**CONDITIONAL O2.** Khi review/tư vấn, nêu file/phiên bản, phạm vi và nguồn
đã thực sự kiểm tra. Mỗi lỗi quan trọng cần vị trí, câu/claim liên quan,
bằng chứng, lý do và cách sửa. Phân biệt lỗi đã xác minh với câu hỏi chưa
đủ căn cứ. Không tự sửa nếu chỉ được yêu cầu nhận xét.

**DEFAULT O3.** Review bắt đầu bằng kết luận ngắn, ưu tiên vấn đề theo mức
ảnh hưởng, kèm điểm đã kiểm chứng đúng nếu hữu ích và thông tin còn cần
xác nhận. Không cố định số lỗi, số nhóm hoặc một mẫu review nhiều phần.

## 6. Word/DOCX

**CONDITIONAL D1.** Khi đọc/sửa/xuất Word, dùng Heading styles thực sự,
không chỉ đổi font thủ công. Áp F2 đến F4 vào style và nội dung cuối; kiểm
tra cả màu theme kế thừa của heading, bảng và các vùng liên quan.

**CONDITIONAL D2.** Khi dùng citation số mũ trong DOCX, dùng actual
superscript formatting nếu công cụ hỗ trợ, không chỉ gõ `^1` hoặc Unicode.
Nếu công cụ không hỗ trợ, nói rõ giới hạn và dùng phương án phù hợp; không
tuyên bố đã có superscript Word thật. Khi template yêu cầu chuẩn khác,
dùng chuẩn đó theo F1/P1.

**CONDITIONAL D3.** Khi thêm/xóa/đổi hình, bảng hoặc heading trong phạm vi
cho phép, cập nhật caption, numbering, cross-reference và các danh mục
liên quan. Nếu cần mục lục, tạo dựa trên Heading styles thật. Dùng field
thích hợp khi công cụ hỗ trợ, cập nhật và kiểm tra kết quả hiển thị; không
coi yêu cầu cập nhật field lần sau là bằng chứng field đã được cập nhật.

**CONDITIONAL D4.** Không để cú pháp Markdown thô như dấu heading/bold
trong nội dung cuối, trừ khi chính ký hiệu là dữ liệu kỹ thuật cần giữ.
Không tự thêm theme color. Font, cỡ chữ, lề, giãn dòng/đoạn, cỡ caption,
kích thước heading và cách đánh số trang theo template hoặc định dạng
hiện có. Nếu cần chọn giá trị khi tạo mới, dùng lựa chọn đơn giản phù hợp,
coi là DEFAULT thao tác, không tuyên bố đó là preference đã xác nhận.

**CONDITIONAL D5.** Kiểm tra file thực tế, cấu trúc Word và bố cục qua
render/inspect khi có công cụ. Xem heading, bảng, caption, trang ngắt, hình
và số trang có bị lỗi hiển thị không. Nếu không render được, vẫn kiểm tra
cấu trúc/nội dung có thể kiểm tra và nêu rõ chưa kiểm chứng trực quan;
không tuyên bố đã kiểm tra bố cục hoặc hoàn tất không điều kiện.

## 7. Kiểm tra cuối

**MUST Q1.** Trước khi bàn giao, tự kiểm tra các tiêu chí áp dụng: đúng
phạm vi và nguồn hiện hành; claim/số liệu/citation có căn cứ; phân biệt
thiết kế với đo thực tế; không còn mâu thuẫn giữa text, code, hình, bảng,
caption và đơn vị; thuật ngữ/numbering nhất quán; văn phong tự nhiên, không
lặp hoặc chia mục quá mức; đã xử lý placeholder hoặc báo thiếu rõ ràng.
Với Word, kiểm tra thêm styles, superscript, màu, header/footer, cập nhật
field và giới hạn render theo D1 đến D5. Sửa lỗi phát hiện trước khi xuất.
Không in checklist hoặc thêm nội dung không liên quan để lấp checklist.
