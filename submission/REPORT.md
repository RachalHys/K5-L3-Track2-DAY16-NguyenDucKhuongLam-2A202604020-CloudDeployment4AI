# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Đức Khương Lam · 2A202604020 |
| Cloud và cách triển khai | AWS · Terraform |
| Tên lab và Region | `day16-2a202604020-r2` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openai` · `gpt-4.1-mini` |
| Image digest | `sha256:f294ffbee5635ec2e997ff5357a93dab1c3f1614d997030346cf0866e82f5738` |

## Triển khai và kiểm chứng API

```text
Deployed v1 (sha256:f294ffbee5635ec2e997ff5357a93dab1c3f1614d997030346cf0866e82f5738). Run aws/lab.sh endpoint to get the task URL.
```

Sau khi triển khai, dịch vụ trên ECS Fargate đạt trạng thái `ACTIVE` với một task đang chạy và không có task chờ. Đợt triển khai hoàn tất với trạng thái `COMPLETED`. [Bằng chứng triển khai](evidence/r2-cp1-deploy.txt).

Lệnh `./aws/lab.sh verify` hoàn tất với mã thoát 0 và trả về kết quả sau:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "1dadbc8b8e59494eb4b34ad08f85084a", "reply": "Triển khai chatbot trên cloud theo ghi chú Day 16 gồm các bước chính: ECR để lưu trữ image, ECS để lập lịch dịch vụ, Fargate cung cấp tài nguyên tính toán, và CloudWatch nhận logs."}
```

[Kết quả kiểm chứng API](evidence/r2-cp2-verify.txt).

## Đối chiếu log

Log CloudWatch được thu thập bằng lệnh `./aws/lab.sh logs`, trong đó ghi nhận yêu cầu thành công:

```text
2026-12-01T10:54:40.109000+00:00 ecs/chatbot/b31eac752f9b49a5af50c0f321dd7c24 INFO:     chat_ok request_id=1dadbc8b8e59494eb4b34ad08f85084a version=v1 latency_ms=4748 tool_calls=1
```

Giá trị `request_id` và phiên bản `v1` trong log khớp với phản hồi API. Yêu cầu được xử lý trong 4,748 giây và có một lần gọi công cụ (`tool_calls=1`). [Bằng chứng CloudWatch](evidence/r2-cp3-cloudwatch.txt).

## Danh tính, luồng truy cập và secret

Việc triển khai được thực hiện bằng IAM user `day16-cli-demo`, thông qua profile `day16-iam` với quyền `AdministratorAccess`. Khi khởi động task, ECS sử dụng execution role để tải image từ ECR, ghi CloudWatch Logs và đọc secret của lab. Ứng dụng không gọi trực tiếp các dịch vụ AWS nên container không được gán task role riêng.

Yêu cầu từ máy gọi được gửi đến IPv4 công cộng của task qua cổng TCP 8080 và đi qua security group trước khi vào FastAPI. Security group giới hạn truy cập từ một địa chỉ IPv4 `/32`. Task nằm trong subnet công cộng và kết nối đến OpenAI qua Internet Gateway bằng HTTPS.

Khóa OpenAI được lưu trong AWS Secrets Manager bằng lệnh `create-secret`. Task definition tham chiếu ARN của secret để ECS đọc khóa bằng execution role và đưa vào biến môi trường `LLM_API_KEY` khi container khởi động.

## Dọn tài nguyên

Sau khi lưu kết quả kiểm chứng và log, tài nguyên được thu hồi bằng các lệnh sau:

```bash
./aws/lab.sh destroy-tf
aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"
```

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202604020-r2
```

Kết quả xóa secret dưới đây đã được lược bỏ ARN:

```json
{
  "Name": "day16/day16-2a202604020-r2/llm-api-key/openai",
  "DeletionDate": "2026-12-31T17:57:50.388000+07:00"
}
```

Secret đã được lên lịch xóa theo thời điểm `DeletionDate`. Kiểm tra sau khi thu hồi xác nhận Terraform state còn 0 tài nguyên được quản lý và không còn task chạy. [Bằng chứng thu hồi](evidence/r2-cp4-cleanup.txt).

Access key IAM dùng cho lượt `r2` đã được thu hồi sau khi dọn tài nguyên.

## Phần tự chọn hoặc lỗi còn gặp

Lần kiểm chứng API đầu tiên gặp `URLError` do IP của máy gọi ECS không khớp với IP được phép truy cập. Sau khi cập nhật `STUDENT_CIDR` và chạy lại `deploy-tf v1`, Terraform điều chỉnh một quy tắc truy cập và vẫn giữ giới hạn một IP `/32`. Lần kiểm chứng tiếp theo hoàn tất thành công. [Bằng chứng xử lý](evidence/r2-network-fix.txt).

Phần L4 được thực hiện trong lượt riêng `day16-2a202604020-l4` với chuỗi `v1 → v2 → v1`. Cả ba giai đoạn đều có phản hồi API và log `chat_ok` khớp phiên bản, `request_id`. Thử nghiệm giữ nguyên mã ứng dụng và thay đổi `APP_VERSION` theo release; digest sau khi quay lui khớp với `v1` ban đầu. [Bằng chứng L4](evidence/l4-release-rollback.txt).

Sau khi lưu bằng chứng L4, đã thu hồi 18 tài nguyên và lên lịch xóa secret. Kiểm tra độc lập xác nhận không còn task chạy và Terraform state còn 0 tài nguyên được quản lý. [Bằng chứng thu hồi L4](evidence/l4-cleanup.txt). Access key IAM dùng cho L4 đã được xóa sau khi hoàn tất kiểm tra tài nguyên.
