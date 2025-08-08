# Serverless Applications: Building a Modern REST API

[![Serverless](https://img.shields.io/badge/Pattern-Serverless-blue.svg)](https://serverless.com/)
[![AWS](https://img.shields.io/badge/Cloud-AWS-orange.svg)](https://aws.amazon.com/)
[![API](https://img.shields.io/badge/API-REST-green.svg)](https://restfulapi.net/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Serverless Applications: Building a Modern REST API** is a practical and theoretical guide for designing, implementing, and automating RESTful APIs using serverless architecture on AWS.

## 📋 About the Project

This project provides examples, case studies, and best practices for building scalable, resilient, and cost-effective REST APIs using AWS Lambda, API Gateway, DynamoDB, and other cloud-native services. The content includes:

- Introduction to serverless architecture and REST APIs
- Design principles for scalable and maintainable APIs
- Integration examples with AWS Lambda, API Gateway, DynamoDB, S3
- Automation, monitoring, and security best practices
- Infrastructure as Code (IaC) with Terraform or AWS SAM
- Automated testing and validation

> **Note:** This material is intended exclusively for study and reference purposes. It is not recommended for direct use in production environments without proper adaptation and validation.

## 🏗️ Project Architecture

The project follows event-driven and serverless principles:

```
┌─────────────────────────────┐
│         API Gateway         │
└─────────────────────────────┘
            │
┌─────────────────────────────┐
│         Lambda Functions    │
└─────────────────────────────┘
            │
┌─────────────────────────────┐
│         DynamoDB / S3       │
└─────────────────────────────┘
```

## 📁 Directory Structure

```
aplicacoes-serverless-construindo-api-rest-final/
├── src/                # Source code (Lambda handlers, models, utils)
├── infra/              # Infrastructure as code (Terraform, AWS SAM)
├── tests/              # Automated tests
├── scripts/            # Automation scripts
├── docs/               # Documentation and diagrams
└── README.md           # Project documentation
```

## 🛠️ Technologies and Services

- **AWS Lambda**
- **Amazon API Gateway**
- **Amazon DynamoDB / S3**
- **Terraform / AWS SAM**
- **Docker**
- **Node.js / Python**

## 🚀 Installation and Setup

### Prerequisites

- AWS account
- Node.js 18+ or Python 3.10+
- Terraform or AWS SAM
- Docker

### 1. Clone the repository

```zsh
git clone https://github.com/seu-usuario/aplicacoes-serverless-construindo-api-rest-final.git
cd aplicacoes-serverless-construindo-api-rest-final
```

### 2. Install dependencies

Node.js:
```zsh
cd src
npm install
```

Python:
```zsh
pip install -r requirements.txt
```

### 3. Configure infrastructure

Terraform:
```zsh
cd infra
terraform init
terraform apply
```

AWS SAM:
```zsh
cd infra
sam build
sam deploy --guided
```

### 4. Run the API locally (optional)

Node.js:
```zsh
npm run local
```

Python:
```zsh
python src/app.py
```

## 📚 Example Endpoints

### List Users
```http
GET /v1/users
```

### Create User
```http
POST /v1/users
```
**Body:**
```json
{
  "name": "João Silva",
  "email": "joao@exemplo.com"
}
```

### Get User by ID
```http
GET /v1/users/{id}
```

### Update User
```http
PUT /v1/users/{id}
```
**Body:**
```json
{
  "name": "João Silva Atualizado"
}
```

### Delete User
```http
DELETE /v1/users/{id}
```

## 🧪 Tests

### Run Node.js tests
```zsh
npm test
```

### Run Python tests
```zsh
pytest tests/
```

## 📋 Standards and Conventions

- **Serverless**: Small, focused, and decoupled functions
- **RESTful**: Resource-oriented API design
- **Infrastructure as Code**: Terraform or AWS SAM for provisioning
- **Automated Testing**: Minimum recommended coverage

### Commit Structure
```
feat: add user creation endpoint
fix: correct error handling in Lambda
docs: update API documentation
test: add tests for user endpoints
refactor: improve DynamoDB integration
```

## 🤝 How to Contribute

1. Fork the project
2. Create a branch for your feature
```zsh
git checkout -b feature/new-feature
```
3. Develop your feature following the standards
4. Run the tests
5. Commit and push
6. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Contact

- **Author**: Diego Rondão
- **LinkedIn**: [Diego Rondão](https://www.linkedin.com/in/diego-rondao/)
- **GitHub**: [@diegorondao](https://github.com/diegorondao)

## 🙏 Acknowledgements

- AWS Community Builders
- Serverless Community
- REST API Community
---

**Serverless Applications: Building a Modern REST API** - Practical guide and reference for modern cloud-native APIs 🚀
