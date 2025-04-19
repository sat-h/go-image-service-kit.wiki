# Go Image Service Kit – MVP Project Plan

## MVP Features

### 1. AWS Resource Provisioning & Configuration

**Infrastructure as Code**: Use **Terraform** to provision AWS resources:

- **S3 Bucket** for storing uploaded and processed images.
- **DynamoDB Table** for image metadata.
- **IAM Roles/Policies** to securely grant the Go service access to S3 and DynamoDB.
- **ECS Cluster with AWS Fargate** to deploy the backend server.
  - Define ECS Task Definitions using Fargate launch type.
  - Configure a Load Balancer (ALB) for routing traffic to Fargate.
  - (Optional) Set up ECS Service Auto Scaling.
- Maintain all infrastructure code under `infra/terraform/`.

**Terraform commands**:
- `terraform init` — one-time setup
- `terraform plan` — preview infrastructure changes
- `terraform apply` — apply infrastructure changes

---

### 2. Environment Configuration

Use environment variables (via `os.Getenv`) to manage:

- `AWS_REGION`
- `S3_BUCKET_NAME`
- `DYNAMO_TABLE_NAME`
- `LOG_LEVEL` (e.g., debug, info, error)
- `MAX_IMAGE_SIZE`, `SERVER_PORT`
- ECS/Fargate runtime variables for container port, etc.

---

### 3. Developer Task Automation

Use **go-task** to automate developer workflows.

**Common tasks**:
- Build and run the app
- Run tests and format code
- Start local Docker services (e.g., mocks)
- Apply Terraform infrastructure
- **Build and push Docker image to ECR**
- **Deploy new version to ECS (Fargate)**

All task definitions are stored in a `Taskfile.yml`.

---

### 4. Logging and Error Handling

Use **Zap** for structured, production-grade logging.

- Log HTTP requests, uploads, processing steps, and errors.
- Output format:
  - **JSON** in production
  - **Human-readable** in development
- Configurable via `LOG_LEVEL` environment variable

---

### 5. Image Upload

**Endpoint**: `POST /upload`

**Functionality**:
- Accept JPEG, PNG, and other formats
- Upload images to S3
- Return image ID or S3 key
- Log request and result

---

### 6. Basic Image Processing

**Endpoint**: `POST /process`

**Functionality**:
- Resize or convert uploaded images
- Use goroutines for concurrent processing
- Save processed images to S3
- Log each stage

---

### 7. Metadata Storage

Use **DynamoDB** to store image metadata:

- Image ID
- Dimensions
- File type
- Timestamps
- Variants (e.g., thumbnails)

All operations should be logged and error-checked.

---

### 8. CI/CD Pipeline

Use **GitHub Actions** to automate:

- Run tests on push or PR
- Build Go binary
- Run linting and formatting
- **Build and push Docker image to ECR**
- **Deploy backend to Fargate using ECS update-service**

---

### 9. Basic Documentation

Include a `README.md` with:

- Setup instructions
- Environment variable list
- API usage examples
- Terraform setup guide
- go-task usage
- **Fargate deployment walkthrough**

---

## Future Phases (Post-MVP)

- **Caching Layer**: Add Redis for frequently accessed images
- **Monitoring**: Use Prometheus + Grafana for metrics and health
- **Scalability**:
  - Load balancing across Fargate services
  - Queue-based processing (e.g., using SQS)
  - Graceful error handling & retries

---

## Tech Stack

- **Go**: Backend server, image handling
- **Amazon S3**: Object storage
- **DynamoDB**: NoSQL metadata storage
- **IAM**: Secure AWS access
- **ECS + Fargate**: Containerized backend deployment
- **ECR**: Docker image repository
- **Terraform**: Infrastructure provisioning
- **go-task**: Developer workflow automation
- **Zap**: Structured logging
- **GitHub Actions**: CI/CD pipeline
- **Docker**: Local development and builds
