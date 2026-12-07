# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Trần Thị Lý · 2A202603404 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh`, CloudFormation + ECR + ECS Fargate + CloudWatch + Secrets Manager) |
| Tên lab và Region | `day16-2a202603404` · `ap-southeast-2` (Sydney) |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:7986fadd51f3515ebd7ce8bc05683e6adbaeb9c6a48e7892ab343bc3e907f5dd` |

## Deploy và kiểm chứng API

Lệnh: `./aws/lab.sh deploy v1`

```text
Successfully created/updated stack - day16-2a202603404
Deployed v1 (sha256:7986fadd51f3515ebd7ce8bc05683e6adbaeb9c6a48e7892ab343bc3e907f5dd). Run aws/lab.sh endpoint to get the task URL.
```

Endpoint: `http://16.179.121.219:8080` (public IP của task Fargate, chỉ mở cho IP của em).

Lệnh: `./aws/lab.sh verify`

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "8c089cd9df764e0badd35416f59849ab", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên AWS bao gồm:\n\n1.  **ECR (Elastic Container Registry):** Lưu trữ Docker image của chatbot.\n2.  **ECS (Elastic Container Service):** Cấu hình và điều phối service cho chatbot.\n3.  **Fargate:** Cung cấp hạ tầng tính toán (serverless compute) để chạy container.\n4.  **CloudWatch:** Thu thập và giám sát logs từ chatbot."}
```

- Health (`/healthz`): `status: ok`
- Release / provider / model từ `/version`: `v1` / `gemini` / `gemini-3.1-flash-lite`
- `/chat` trả lời thật từ model, `request_id = 8c089cd9df764e0badd35416f59849ab`

## Đối chiếu log

Lệnh: `./aws/lab.sh logs` (CloudWatch log group `/ecs/day16-2a202603404`)

```text
2026-11-30T16:14:46.175000+00:00 ecs/chatbot/7100b78621fb48ca973decbff9d2c430 INFO:     59.153.224.68:16375 - "GET /healthz HTTP/1.1" 200 OK
2026-11-30T16:14:46.653000+00:00 ecs/chatbot/7100b78621fb48ca973decbff9d2c430 INFO:     59.153.224.68:9545 - "GET /version HTTP/1.1" 200 OK
2026-11-30T16:14:50.964000+00:00 ecs/chatbot/7100b78621fb48ca973decbff9d2c430 INFO:     chat_ok request_id=8c089cd9df764e0badd35416f59849ab version=v1 latency_ms=3747 tool_calls=1
2026-11-30T16:14:50.964000+00:00 ecs/chatbot/7100b78621fb48ca973decbff9d2c430 INFO:     59.153.224.68:2805 - "POST /chat HTTP/1.1" 200 OK
```

- `request_id` trong log **khớp** với `DAY16_SMOKE`: `8c089cd9df764e0badd35416f59849ab`
- Release: `v1` · `tool_calls=1` · `latency_ms=3747`

## Danh tính, đường request và secret

- **Ai deploy:** IAM user `day16-admin` (profile CLI `day16`) chạy `./aws/lab.sh`. Script dùng CloudFormation tạo VPC, security group, ECR, ECS cluster, log group, IAM role, rồi build image trên máy em, push lên ECR và cập nhật stack với image digest.
- **Danh tính lúc chạy (runtime):** ECS task execution role do stack tạo. Role này chỉ được kéo image từ ECR, ghi log vào đúng log group `/ecs/day16-2a202603404` và `secretsmanager:GetSecretValue` trên **đúng ARN** secret của lab. Task definition không gắn task role, nên code trong container không có quyền gọi AWS API.
- **Đường request:** máy em (IP public `59.153.224.68`) → Internet → Internet Gateway của VPC lab → public IP của task Fargate (`AssignPublicIp: ENABLED`), cổng 8080. Security group chỉ cho phép TCP 8080 từ `STUDENT_CIDR = <IP của em>/32`, các IP khác bị chặn. Không có load balancer.
- **Key LLM:** lưu trong AWS Secrets Manager, tên `day16/day16-2a202603404/llm-api-key/gemini` (cùng account và Region). Khi task khởi động, ECS dùng execution role đọc secret theo ARN và inject vào biến môi trường `LLM_API_KEY` qua trường `Secrets` của task definition. Key không nằm trong image, trong repo hay trong log.

## Dọn tài nguyên

Lệnh: `./aws/lab.sh destroy` (lab `day16-2a202603404`, Region `ap-southeast-2`)

```text
cleanup_ok lab=day16-2a202603404
```

Xóa secret đã tự tạo: `aws secretsmanager delete-secret --region ap-southeast-2 --secret-id "$AWS_LLM_SECRET_ARN"`

```text
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:************:secret:day16/day16-2a202603404/llm-api-key/gemini-nJUMX6",
    "Name": "day16/day16-2a202603404/llm-api-key/gemini",
    "DeletionDate": "2026-12-31T00:42:04.069000+07:00"
}
```

Stack CloudFormation (ECS, ECR images, log group, VPC, IAM role) đã xóa; secret đã lên lịch xóa.

## Phần tự chọn hoặc lỗi còn gặp

**Bước bị chặn: Region `us-east-1`.**
- Lỗi khi chạy `./aws/lab.sh create-secret` với `AWS_REGION=us-east-1`:
  `AccessDeniedException ... not authorized to perform: secretsmanager:CreateSecret ... with an explicit deny in a service control policy`
- Thử `ssm:PutParameter` ở `us-east-1` cũng bị explicit deny bởi cùng SCP.
- Đã xác minh bằng cách thử ghi một tham số test ở 5 Region: `us-east-1`, `us-west-2`, `ap-southeast-1`, `eu-west-1` bị từ chối; chỉ `ap-southeast-2` được phép. Tài khoản đăng ký theo hình thức mới của AWS (project) bị SCP giới hạn Region.
- Cách xử lý: chạy toàn bộ lab ở `ap-southeast-2`, giữ nguyên Region từ deploy đến destroy. Không sửa code hay script của lab.

**IP thay đổi giữa chừng:** lần `verify` đầu báo `URLError` (timeout) vì IP public của em đổi so với `STUDENT_CIDR` ban đầu. Em cập nhật `STUDENT_CIDR` theo IP mới và chạy lại `./aws/lab.sh deploy v1` (chỉ cập nhật security group, image digest giữ nguyên), sau đó `verify` thành công.
