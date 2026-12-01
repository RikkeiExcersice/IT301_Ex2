PHAN_TICH.md
Phân tích và thiết kế: kiểm tra mã vận đơn trùng
1. Phân tích Input / Output
Hàm	Đầu vào	Đầu ra khi hợp lệ	Trường hợp đặc biệt
has_duplicate_v1(codes)	codes: list các chuỗi mã vận đơn (list[str])	True nếu có ít nhất hai mã trùng sau chuẩn hóa; ngược lại False	List rỗng hoặc có một mã trả về False. Không thay đổi list đầu vào.
has_duplicate_v2(codes)	codes: list các chuỗi mã vận đơn (list[str])	True nếu có ít nhất hai mã trùng sau chuẩn hóa; ngược lại False	List rỗng hoặc có một mã trả về False. Không thay đổi list đầu vào.
print_check_message(codes)	codes: list các chuỗi mã vận đơn (list[str])	Trả về thông báo tương ứng với kết quả kiểm tra	List rỗng trả về "Chưa có vận đơn để in."; có mã trùng trả về "Phát hiện mã vận đơn trùng, dừng in."; không trùng trả về thông báo có số lượng vận đơn.


Quy tắc chuẩn hóa
Sử dụng hàm có sẵn normalize_code(code) để bỏ khoảng trắng ở hai đầu và chuyển chữ thường thành chữ hoa.

Ví dụ:
- " spx0002" được chuẩn hóa thành "SPX0002".
- "SPX0002 " được chuẩn hóa thành "SPX0002".
Vì vậy, hai mã trên được xem là trùng nhau.

Các hàm kiểm tra không được sửa list codes, vì list gốc còn được sử dụng để in nhãn theo đúng thứ tự ban đầu.
2. Đề xuất các giải pháp
2.1. Giải pháp 1: So sánh từng cặp mã
Ý tưởng

Duyệt từng phần tử trong list và so sánh nó với tất cả phần tử đứng sau. Trước khi so sánh, chuẩn hóa hai mã bằng normalize_code(). Nếu tìm thấy một cặp bằng nhau thì trả về True ngay; nếu đã kiểm tra hết mà không có cặp nào trùng thì trả về False.

Minh họa

Với dữ liệu:

["SPX0001", " spx0002", "SPX0003", "SPX0002 "]

Khi so sánh phần tử thứ hai với phần tử thứ tư:
- " spx0002" → "SPX0002".
- "SPX0002 " → "SPX0002".
Hai mã bằng nhau nên hàm trả về True.

Mã giả
FUNCTION has_duplicate_v1(codes):
    FOR i FROM 0 TO length(codes) - 1:
        FOR j FROM i + 1 TO length(codes) - 1:
            code_i = normalize_code(codes[i])
            code_j = normalize_code(codes[j])

            IF code_i == code_j:
                RETURN True

    RETURN False
Độ phức tạp
- Thời gian: O(n²), vì trong trường hợp không có mã trùng phải so sánh tất cả các cặp.
- Bộ nhớ phụ: O(1), vì không tạo list mới và chỉ dùng một số biến tạm.
2.2. Giải pháp 2: Chuẩn hóa, sắp xếp và so sánh phần tử liền kề
Ý tưởng

Tạo một list mới chứa các mã đã chuẩn hóa, sau đó sắp xếp list mới. Sau khi sắp xếp, nếu có hai mã giống nhau thì chúng chắc chắn nằm cạnh nhau. Duyệt các cặp phần tử liền kề để tìm mã trùng.

Minh họa

Với dữ liệu:

["SPX0009", "SPX0001", "SPX0002", "SPX0009"]

Sau khi chuẩn hóa và sắp xếp:

["SPX0001", "SPX0002", "SPX0009", "SPX0009"]

Hai mã "SPX0009" nằm cạnh nhau nên hàm trả về True.

Mã giả
FUNCTION has_duplicate_v2(codes):
    normalized_codes = empty list

    FOR each code IN codes:
        ADD normalize_code(code) TO normalized_codes

    SORT normalized_codes

    FOR i FROM 0 TO length(normalized_codes) - 2:
        IF normalized_codes[i] == normalized_codes[i + 1]:
            RETURN True

    RETURN False
Độ phức tạp
- Thời gian: O(n log n), do bước sắp xếp chiếm chi phí chính; các bước chuẩn hóa và duyệt list là O(n).
- Bộ nhớ phụ: O(n), vì tạo list mới có tối đa n mã đã chuẩn hóa.
3. Chạy tay trên bẫy 2: mã trùng ở hai đầu lô
Dữ liệu đầu vào:

["SPX0009", "SPX0001", "SPX0002", "SPX0009"]
3.1. Giải pháp 1: So sánh từng cặp
Lần	Cặp mã sau chuẩn hóa	Kết quả
1	SPX0009 và SPX0001	Khác nhau
2	SPX0009 và SPX0002	Khác nhau
3	SPX0009 và SPX0009	Trùng nhau


Hàm trả về True ngay ở lần so sánh thứ ba.

Số lần so sánh hai mã: 3.
3.2. Giải pháp 2: Sắp xếp rồi so sánh liền kề
Sau khi chuẩn hóa và sắp xếp, list mới là:

["SPX0001", "SPX0002", "SPX0009", "SPX0009"]
Lần	Cặp mã sau sắp xếp	Kết quả
1	SPX0001 và SPX0002	Khác nhau
2	SPX0002 và SPX0009	Khác nhau
3	SPX0009 và SPX0009	Trùng nhau


Hàm trả về True ở lần so sánh thứ ba.

Số lần so sánh hai mã trong bước kiểm tra liền kề: 3. Con số này không tính các phép so sánh nội bộ mà thuật toán sắp xếp thực hiện.

Cả hai giải pháp đều phát hiện được mã trùng dù mã đó nằm ở đầu và cuối list.
4. Đo thời gian bằng timeit
Dùng dữ liệu không có mã trùng để đo trường hợp xấu nhất: thuật toán phải xử lý hết lô mới kết luận không có mã trùng.

Tạo file do_thoi_gian.py cùng thư mục với van_don.py:
import platform
import statistics
import timeit

from van_don import has_duplicate_v1, has_duplicate_v2


print("Python:", platform.python_version())
print("Máy đo:", platform.platform())

for n in [1000, 2000, 4000]:
    codes = [f"SPX{i:06d}" for i in range(n)]

    times_v1 = timeit.repeat(
        lambda: has_duplicate_v1(codes),
        repeat=5,
        number=1
    )

    times_v2 = timeit.repeat(
        lambda: has_duplicate_v2(codes),
        repeat=5,
        number=1
    )

    print(
        f"n={n}: "
        f"V1={statistics.median(times_v1):.6f}s | "
        f"V2={statistics.median(times_v2):.6f}s"
    )
Chạy lệnh:
python do_thoi_gian.py
Bảng kết quả đo
Điền số liệu thực tế được in ra từ máy chạy bài:
Số lượng mã	V1 – So sánh từng cặp	V2 – Sắp xếp
1.000	... giây	... giây
2.000	... giây	... giây
4.000	... giây	... giây


Môi trường đo
- Phiên bản Python: ghi theo dòng Python do chương trình in ra.
- Máy và hệ điều hành: ghi theo dòng Máy đo do chương trình in ra.
- Phương pháp: timeit.repeat(), lặp 5 lần và lấy trung vị để giảm ảnh hưởng của dao động thời gian.
Nên đo bổ sung với 100.000 mã không trùng để kiểm tra trực tiếp yêu cầu phản hồi trong 3 giây. Không thể kết luận chắc chắn đạt yêu cầu 3 giây chỉ từ kết quả ở n = 1.000, 2.000 và 4.000.
5. So sánh các giải pháp
Tiêu chí	V1 – So sánh từng cặp	V2 – Sắp xếp
Thời gian Big-O	O(n²)	O(n log n)
Bộ nhớ phụ Big-O	O(1)	O(n)
Kết quả đo	Điền số đo thực tế	Điền số đo thực tế
Dễ đọc và bảo trì	Cách làm trực tiếp, dễ hiểu; vòng lặp lồng nhau	Có thêm bước tạo list và sắp xếp; vẫn dễ theo dõi
Mức phù hợp với bài toán	Không phù hợp với lô 100.000 mã vì số phép so sánh tăng rất nhanh	Phù hợp hơn với lô lớn; đổi thêm bộ nhớ để giảm thời gian xử lý


6. Lựa chọn giải pháp cho print_check_message
Tôi chọn giải pháp 2 (has_duplicate_v2) cho hàm print_check_message().

Lý do:
1. Hệ thống cần kiểm tra lô có thể lên tới 100.000 vận đơn và phải phản hồi trong 3 giây.
2. Giải pháp 1 có thời gian O(n²). Khi số lượng mã tăng, số phép so sánh tăng rất nhanh.
3. Giải pháp 2 có thời gian O(n log n), phù hợp hơn với dữ liệu lớn.
4. Giải pháp 2 cần bộ nhớ phụ O(n) để tạo list mã đã chuẩn hóa, nhưng không làm thay đổi list gốc.
5. Việc giữ nguyên list đầu vào bảo đảm máy in vẫn nhận được mã theo đúng thứ tự và cách viết ban đầu.
Vì yêu cầu của bài ưu tiên tốc độ kiểm tra lô lớn, tôi chấp nhận sử dụng thêm bộ nhớ để chọn giải pháp 2.
7. Kiểm tra các bẫy dữ liệu
Bẫy	Cách xử lý
Mã khác cách viết nhưng giống sau chuẩn hóa	Cả hai giải pháp đều gọi normalize_code() trước khi so sánh
Mã trùng nằm ở hai đầu list	V1 so sánh mọi cặp; V2 sắp xếp nên mã trùng sẽ nằm cạnh nhau
Không được sửa list đầu vào	V1 chỉ đọc list; V2 sắp xếp list mới normalized_codes
List rỗng hoặc chỉ có một mã	Hai hàm kiểm tra trả về False; hàm thông báo xử lý list rỗng riêng
100.000 mã không trùng	Chọn V2 cho thông báo vì có độ phức tạp O(n log n); cần đo thực tế để xác nhận mốc 3 giây