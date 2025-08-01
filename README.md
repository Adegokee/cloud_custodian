# Cloud Custodian Docker Deployment

This project runs Cloud Custodian in Docker using Docker Compose, with sample AWS policies for:
- S3 Tag Compliance
- EC2 Unused Instances
- IAM Unused Users
- CloudTrail Encryption
- RDS Snapshot Age

## ✅ Requirements
- Docker
- Docker Compose
- AWS credentials at `~/.aws/credentials`

## 🚀 Usage

Run the policies:

```bash
docker-compose up
```

Logs are stored in the `logs/` directory.

## 📂 Policy Files

Each YAML policy under `./policies/` is automatically executed.
You can add your own `.yml` files to run additional checks.
