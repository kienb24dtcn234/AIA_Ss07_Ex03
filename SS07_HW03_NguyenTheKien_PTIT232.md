# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## Phân tích các lỗi vi phạm Clean Code

1. **Đặt tên biến vô nghĩa:** `f`, `out`, `r`, `l`, `t`, `p`, `amt`, `w` — không ai biết biến nào làm gì.
2. **Vi phạm SRP:** Hàm `gen()` làm 3 việc cùng lúc: đọc file, tính toán, ghi file.
3. **Hardcode:** Ngưỡng `amt > 100` và status `"COMPLETED"` gắn cứng trong code.
4. **Không xử lý ngoại lệ:** Nếu dòng CSV bị lỗi format → `Double.parseDouble()` ném NumberFormatException sập cả luồng.
5. **Resource leak:** `r.close()` và `w.close()` không nằm trong finally/try-with-resources → nếu exception xảy ra giữa chừng, file không được đóng.
6. **Dùng System.out.println:** Không có logging chuyên nghiệp.

## Vòng 1: Prompt Robustness

```
[Vai trò] Đóng vai Java Senior Developer chuyên refactor legacy code.

[Mục tiêu] Refactor class ReportGenerator dưới đây để bổ sung xử lý 
ngoại lệ an toàn.

[Ràng buộc]
- Kiểm tra tham số đầu vào null/rỗng.
- Dùng try-with-resources để đóng BufferedReader và PrintWriter an toàn.
- Bắt IOException và NumberFormatException — bỏ qua dòng CSV lỗi mà 
  không làm sập toàn bộ luồng xử lý.

[Dán code gốc ReportGenerator]
```

## Vòng 2: Prompt Clean Code & SRP

```
Đoạn code vừa refactor đã xử lý ngoại lệ tốt. Bây giờ hãy nâng cấp tiếp:

1. Tách class ReportGenerator thành 3 phương thức private riêng biệt 
   theo SRP: readOrders() đọc file, filterAndCalculate() xử lý logic, 
   writeReport() ghi file.
2. Đổi tên tất cả biến theo quy ước CamelCase rõ nghĩa: f → inputFilePath, 
   out → outputFilePath, r → reader, l → line, t → totalAmount, 
   p → columns, amt → orderAmount, list → validOrderIds.
3. Giữ nguyên chữ ký hàm public gen() để tương thích ngược — bên trong 
   gọi 3 phương thức private mới.
```

## Vòng 3: Prompt Logging & Context Tuning

```
Code đã đạt chuẩn Clean Code. Hãy hoàn thiện:

1. Thêm @Slf4j (Lombok) thay thế toàn bộ System.out.println().
   Dùng log.info() khi bắt đầu/kết thúc, log.warn() khi bỏ qua dòng lỗi, 
   log.error() khi có exception.
2. Trích xuất ngưỡng hardcode (amount > 100, status "COMPLETED") thành 
   các hằng số private static final hoặc tham số truyền vào.
3. Đổi tên hàm gen() thành generateReport() cho rõ nghĩa.
```

## Mã nguồn Java hoàn chỉnh sau 3 vòng tối ưu

```java
import lombok.extern.slf4j.Slf4j;

import java.io.*;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private static final String COMPLETED_STATUS = "COMPLETED";
    private static final double MINIMUM_AMOUNT = 100.0;

    // Giữ hàm cũ để tương thích ngược
    public void gen(String inputFilePath, String outputFilePath) throws IOException {
        generateReport(inputFilePath, outputFilePath);
    }

    // Hàm chính — điều phối 3 bước theo SRP
    public void generateReport(String inputFilePath, String outputFilePath) throws IOException {
        if (inputFilePath == null || inputFilePath.isBlank()) {
            throw new IllegalArgumentException("Đường dẫn file đầu vào không được rỗng.");
        }
        if (outputFilePath == null || outputFilePath.isBlank()) {
            throw new IllegalArgumentException("Đường dẫn file đầu ra không được rỗng.");
        }

        log.info("Bắt đầu xử lý báo cáo từ file: {}", inputFilePath);

        List<String[]> rawLines = readOrders(inputFilePath);
        ReportData reportData = filterAndCalculate(rawLines);
        writeReport(outputFilePath, reportData);

        log.info("Hoàn thành báo cáo. Tổng: {}, Số đơn hợp lệ: {}",
                reportData.totalAmount, reportData.validOrderIds.size());
    }

    // Bước 1: Đọc file CSV — đơn nhiệm
    private List<String[]> readOrders(String filePath) throws IOException {
        List<String[]> lines = new ArrayList<>();
        try (BufferedReader reader = new BufferedReader(new FileReader(filePath))) {
            String line;
            while ((line = reader.readLine()) != null) {
                String[] columns = line.split(",");
                if (columns.length >= 3) {
                    lines.add(columns);
                } else {
                    log.warn("Bỏ qua dòng thiếu cột: {}", line);
                }
            }
        }
        return lines;
    }

    // Bước 2: Lọc và tính toán — đơn nhiệm
    private ReportData filterAndCalculate(List<String[]> rawLines) {
        double totalAmount = 0;
        List<String> validOrderIds = new ArrayList<>();

        for (String[] columns : rawLines) {
            String orderId = columns[0].trim();
            String amountStr = columns[1].trim();
            String status = columns[2].trim();

            if (!COMPLETED_STATUS.equals(status)) {
                continue;
            }

            try {
                double orderAmount = Double.parseDouble(amountStr);
                if (orderAmount > MINIMUM_AMOUNT) {
                    totalAmount += orderAmount;
                    validOrderIds.add(orderId);
                }
            } catch (NumberFormatException e) {
                log.warn("Bỏ qua dòng có số tiền không hợp lệ: {}", amountStr);
            }
        }

        return new ReportData(totalAmount, validOrderIds);
    }

    // Bước 3: Ghi file báo cáo — đơn nhiệm
    private void writeReport(String filePath, ReportData data) throws IOException {
        try (PrintWriter writer = new PrintWriter(new FileWriter(filePath))) {
            writer.println("Total: " + data.totalAmount);
            for (String orderId : data.validOrderIds) {
                writer.println("Order ID: " + orderId);
            }
        }
    }

    // DTO nội bộ chứa kết quả tính toán
    private record ReportData(double totalAmount, List<String> validOrderIds) {}
}
```
