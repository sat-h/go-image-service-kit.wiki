# 🛠️ Development Plan for Go Image Service Kit

## 📦 Phase 1: Project & Infra Setup

> _Goal: Lay the foundation for both local development and AWS infrastructure_

### ✅ Tasks
- [ ] Scaffold Go project (`main.go`, basic folder structure: `handlers/`, `utils/`, `services/`)
- [ ] Initialize Terraform project in `infra/terraform`
  - [ ] Define S3 bucket
  - [ ] Define DynamoDB table
  - [ ] Define IAM roles and policies
- [ ] Create `Taskfile.yml` with:
  - [ ] `build`, `run`, `test`, `fmt`, and `terraform:init|plan|apply` tasks
- [ ] Set up `.env` file and use `os.Getenv` to load config
- [ ] Set up `Zap` logger with environment-based config
- [ ] Create a simple health check endpoint (`GET /health`)

---

## 📤 Phase 2: Upload API & Storage

> _Goal: Accept and store images in S3, log all events, and handle basic validations_

### ✅ Tasks
- [ ] Implement `POST /upload` endpoint
- [ ] Validate file types (JPEG, PNG)
- [ ] Upload to S3 (from memory or temp file)
- [ ] Return image ID (S3 key or UUID)
- [ ] Log all actions with Zap
- [ ] Add upload integration test

---

## 🧩 Phase 3: Image Processing

> _Goal: Resize or convert uploaded images, store processed versions_

### ✅ Tasks
- [ ] Implement `POST /process` endpoint
- [ ] Use goroutines for concurrent processing
- [ ] Handle basic transformations (resize, format)
- [ ] Save processed images to S3
- [ ] Log processing steps and errors

---

## 🗃️ Phase 4: Metadata Storage

> _Goal: Store metadata in DynamoDB for both original and processed images_

### ✅ Tasks
- [ ] Create a metadata model (ImageID, Size, Type, etc.)
- [ ] Save metadata to DynamoDB after upload/process
- [ ] Add error handling and retry logic if needed
- [ ] Add metadata read endpoint (optional: `GET /images/{id}`)

---

## 🔁 Phase 5: CI/CD and Documentation

> _Goal: Automate builds/tests and document project for collaboration_

### ✅ Tasks
- [ ] Add GitHub Actions workflow:
  - [ ] Go build, test, lint
  - [ ] (Optional) Terraform validate
- [ ] Finalize and polish `README.md`:
  - [ ] API usage
  - [ ] Env vars
  - [ ] Setup instructions
- [ ] Update `Taskfile.yml` with all automation steps

---

## 🚀 Optional: Phase 6 (Post-MVP)

> _Goal: Lay the groundwork for scaling and production-readiness_

### ✅ Tasks
- [ ] Add Redis caching for processed images
- [ ] Integrate Prometheus for monitoring request/processing metrics
- [ ] Refactor for horizontal scaling (e.g., use SQS for async processing)
- [ ] Add rate limiting and retries

---

# 🧱 Project Structure
- /cmd/server → main app entrypoint
- /internal/handlers → upload, process, health routes
- /internal/services → s3, dynamodb, image processing
- /internal/utils → logger, config
- /infra/terraform → main.tf, variables.tf, outputs.tf
- /Taskfile.yml → go-task automation
- /README.md → project docs

---
