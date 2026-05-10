Giới thiệu
Đây là một dự án sử dụng Python để giải bài toán định tuyến xe với cửa sổ thời gian (Vehicle Routing Problem with Time Windows - VRPTW). Mục tiêu cốt lõi là, trong khi thỏa mãn một loạt các ràng buộc (đặc biệt là mỗi khách hàng yêu cầu được phục vụ trong một khung thời gian cụ thể), lập trình cho một đội xe các lộ trình xuất phát từ kho hàng trung tâm, phục vụ tất cả khách hàng và quay trở về kho sao cho tổng chi phí là thấp nhất.

Dự án này sử dụng thuật toán Tabu Search để tối ưu hóa các lộ trình xe. Tabu Search là một thuật toán metaheuristic mạnh mẽ, hoạt động bằng cách khám phá không gian lời giải một cách có hệ thống để tìm ra lời giải chất lượng cao, đồng thời sử dụng cơ chế "danh sách cấm" để tránh bị mắc kẹt tại các điểm tối ưu cục bộ hoặc bị lặp lại các lời giải đã duyệt.

Chức năng chính và cấu trúc mã nguồn
Thiết lập tham số bài toán: Định nghĩa số lượng khách hàng, tọa độ kho hàng, tốc độ xe, hệ số phạt cho việc đến muộn, cùng các tham số cụ thể cho thuật toán Tabu Search (như độ dài thời hạn cấm, số lần lặp tối đa, ngưỡng của tiêu chuẩn khát vọng).

Sinh dữ liệu: Tạo ngẫu nhiên tọa độ địa lý của khách hàng và các yêu cầu về cửa sổ thời gian phục vụ.

Tính toán ma trận khoảng cách: Sử dụng NumPy để tính toán hiệu quả khoảng cách Euclidean giữa tất cả các điểm (bao gồm kho hàng và khách hàng).

Hàm chi phí: Cài đặt hàm tính tổng chi phí cho một tuyến đường đơn lẻ và cho toàn bộ lời giải. Chi phí được tính dựa trên tổng quãng đường di chuyển của các xe cộng với chi phí phạt do vi phạm cửa sổ thời gian (đến muộn).

Sinh lời giải ban đầu: Sử dụng một chiến lược tham lam dựa trên nguyên tắc láng giềng gần nhất (nearest neighbor) để tạo ra một phương án lộ trình khả thi ban đầu.

Các thành phần cốt lõi của Tabu Search:
Các phép tìm kiếm lân cận được cài đặt bao gồm:

Tái định vị khách hàng (Relocate): Di chuyển một khách hàng từ một tuyến đường này sang một tuyến đường khác (hoặc đến một vị trí khác trong cùng một tuyến).

Hoán đổi 2-opt (2-opt): Cải thiện tuyến đường bằng cách đảo ngược thứ tự của một đoạn trong tuyến, thường được dùng để loại bỏ các đường chéo cắt nhau.

Quản lý danh sách cấm (Tabu List): Ngăn cấm, trong một số lần lặp nhất định, việc thực hiện các bước di chuyển ngược lại hoặc các bước di chuyển liên quan đến bước vừa thực hiện, nhằm hướng dẫn quá trình tìm kiếm khám phá các khu vực mới.

Tiêu chuẩn khát vọng (Aspiration Criteria): Cho phép phá vỡ lệnh cấm (chấp nhận một bước di chuyển đang bị cấm) trong các điều kiện đặc biệt, ví dụ như khi bước di chuyển đó tạo ra một lời giải tốt hơn đáng kể so với lời giải tốt nhất lịch sử.

Trực quan hóa: Sử dụng thư viện Matplotlib để vẽ biểu đồ vị trí địa lý của khách hàng và kho hàng, lộ trình ban đầu được tạo bởi thuật toán tham lam, và lộ trình cuối cùng sau khi được tối ưu hóa bởi Tabu Search.

Cách sử dụng
Đảm bảo rằng bạn đã cài đặt các thư viện Python cần thiết (numpy, matplotlib).

Mở file .ipynb trong môi trường Jupyter Notebook.

Thực thi lần lượt các ô lệnh (code cells). Bạn sẽ thấy quá trình sinh dữ liệu, xây dựng lời giải ban đầu, quá trình tối ưu hóa của Tabu Search (in ra số lần lặp và chi phí mỗi khi tìm được lời giải tốt hơn) và cuối cùng là biểu đồ trực quan hóa kết quả.