# MVP Features for Go Image Service Kit

## 1. AWS Resource Provisioning & Config

- **Infrastructure as Code**: Use **Terraform** to provision AWS resources:
  - **S3 Bucket** for storing uploaded and processed images.
  - **DynamoDB Table** for image metadata.
  - **IAM Roles/Policies** to securely grant the Go service access to S3 and DynamoDB.
- Maintain all infrastructure in a version-controlled `infra/terraform/` directory.
- Terraform commands:
  - `terraform init` — one-time setup
  - `terraform plan` — preview infrastructure changes
  - `terraform apply` — apply infrastructure changes

## 2. Environment Configuration

- Use **environment variables** (via `os.Getenv`) to manage:
  - `AWS_REGION`
  - `S3_BUCKET_NAME`
  - `DYNAMO_TABLE_NAME`
  - `LOG_LEVEL` (e.g., `debug`, `info`, `error`)
  - Any other config (e.g., max image size, server port)

## 3. Developer Task Automation

- **Tooling**: Use **go-task** for dev workflow automation.
- Common tasks:
  - Build and run the app
  - Run tests and code formatting
  - Start Docker services (e.g., local dev, mocks)
  - Apply Terraform infrastructure
- All task definitions are stored in a `Taskfile.yml`.

## 4. Logging and Error Handling

- **Logging Framework**: Use **Zap** for fast, structured, production-grade logging.
  - Log HTTP requests, uploads, processing steps, and errors.
  - Use JSON output in production, console-friendly in development.
  - Log level configurable via `LOG_LEVEL` environment variable.

## 5. Image Upload

- **Endpoint**: `POST /upload`
- **Functionality**:
  - Accept JPEG, PNG, and other formats.
  - Upload images to **Amazon S3**.
  - Return image ID or S3 key to the client.
  - Log upload request and result.

## 6. Basic Image Processing

- **Endpoint**: `POST /process`
- **Functionality**:
  - Resize or convert uploaded images.
  - Use **goroutines** for concurrent processing.
  - Save processed versions to S3.
  - Log processing stages and output.

## 7. Metadata Storage

- **DynamoDB**:
  - Store metadata for each image:
    - Image ID
    - Dimensions
    - File type
    - Timestamps
    - Variants (e.g., thumbnails)
  - Ensure all operations are logged and error-checked.

## 8. CI/CD Pipeline

- Use **GitHub Actions** to automate:
  - Running tests on push or PR
  - Building the Go binary
  - Linting and formatting checks
  - Optional: Docker-based test deployment

## 9. Basic Documentation

- Include a `README.md` with:
  - Setup instructions
  - Environment variable list
  - API usage examples
  - Terraform setup guide
  - `go-task` usage

---

## Future Phases

### Phase 2 (Post-MVP)

- **Caching Layer**: Add **Redis** to cache frequently accessed or processed images.
- **Monitoring**: Use **Prometheus** (and optionally Grafana) for request metrics and health checks.
- **Scalability**:
  - Add horizontal scaling via load balancing
  - Use queues (e.g., SQS) for distributed processing
  - Add graceful error handling and retries

---

## Tech Stack

- **Go**: Backend server, image handling
- **Amazon S3**: Object storage
- **DynamoDB**: NoSQL metadata storage
- **IAM**: Secure AWS access
- **Terraform**: AWS infrastructure provisioning
- **go-task**: Developer task automation (`Taskfile.yml`)
- **Zap**: Structured logging
- **GitHub Actions**: CI/CD
- **Docker**: Local dev and deployment

---

This document will evolve alongside the project as new features and infrastructure are added.
