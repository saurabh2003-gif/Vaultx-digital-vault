# VaultX - System Design

## Architecture
- Frontend: React / Flutter
- Backend: Node.js / FastAPI
- API Gateway
- AWS Lambda
- Amazon Cognito
- Amazon S3 (Encrypted)
- AWS KMS
- Amazon DynamoDB
- Amazon Bedrock
- Amazon Rekognition
- Amazon Textract
- Amazon SNS

## Security Design
- Zero-trust architecture
- AES-256 encryption
- Multi-factor authentication
- Biometric verification
- Immutable audit logs

## Data Flow
1. User uploads document
2. AI classifies document
3. Document encrypted and stored
4. Life verification runs periodically
5. If inactive → verifier → nominee
6. Nominee verified → limited access

## Scalability
- Serverless architecture
- Auto-scaling services
