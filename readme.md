# SecureDocAI 🔐📄

**AI-Assisted Secure Document Management System**

SecureDocAI is a secure and intelligent document management system designed to protect sensitive documents through **AI-powered document classification, encryption, role-based access control, and Zero Trust Architecture (ZTA)**.

The system combines **Django**, **Machine Learning**, and modern cryptographic techniques to provide controlled document storage, sharing, and access monitoring.

> **Project:** AI-Assisted Document Management System  
> **Session:** 2022–2026  
> **Department:** Computer Science, University of Engineering and Technology (UET), Lahore

---

## 🚀 Overview

Traditional document management systems often lack automated document classification, strong access controls, comprehensive monitoring, and adequate encryption mechanisms.

SecureDocAI addresses these challenges by combining:

- 🤖 AI-based document classification
- 🔐 AES-256 document encryption
- 🔑 RSA-based key protection
- ✍️ DSA-based document integrity verification
- 🛡️ Zero Trust Architecture
- 👥 Role-Based Access Control (RBAC)
- 🔒 Email OTP-based Multi-Factor Authentication
- 📋 Access and risk logging
- ✅ Approval-based document access
- 🚨 Brute-force and suspicious activity detection

The system is designed as an MVP for organizations that handle sensitive information, including **law firms, healthcare institutions, and financial organizations**.

---

## ✨ Key Features

### 🤖 AI Document Classification

Uploaded documents are automatically classified using a machine learning pipeline consisting of:

- **TF-IDF Vectorization**
- **Logistic Regression**
- **Scikit-learn Pipeline**

The model analyzes document text and categorizes documents into predefined categories such as:

- Wellness
- Politics
- Entertainment
- Travel
- Style & Beauty
- Parenting
- Food & Drink
- World News
- Business
- Sports

The model was trained using a dataset containing approximately **50,000 records** and achieved an average classification accuracy of around **70%**.

---

### 🔐 Multi-Layer Document Encryption

SecureDocAI uses multiple cryptographic mechanisms to protect documents.

#### AES-256

Documents are encrypted using **AES-256** before being stored on the server.

#### RSA Key Protection

Each user is assigned an RSA key pair. The user's RSA public key is used to encrypt the AES key associated with a document.

The corresponding private key is required to recover the AES key and decrypt the document.

#### DSA Integrity Verification

The **Digital Signature Algorithm (DSA)** is used to verify document authenticity and integrity before storage.

This layered approach ensures that obtaining the encrypted document alone is not sufficient to access its contents.

---

## 🛡️ Zero Trust Architecture

SecureDocAI follows the principle:

> **Never Trust, Always Verify**

Users are not automatically trusted simply because they have authenticated successfully.

The system applies:

- Least-privilege access
- Explicit authorization
- Role-based permissions
- OTP-based authentication
- Access monitoring
- Risk detection
- Activity logging
- Approval-based document access

Every document access request is evaluated according to the user's permissions and the system's security policies.

---

## 👥 User Roles

SecureDocAI provides three primary roles.

### 👑 Admin

The administrator is responsible for security and system management.

Capabilities include:

- Monitor user activity
- View access logs
- Monitor suspicious activity
- Detect brute-force attempts
- Handle locked accounts
- View documents
- Approve or deny document access requests

### 📤 Uploader

Uploaders can:

- Upload documents
- Store their documents securely
- Share documents with other users
- Monitor their own access logs

### 👀 Reviewer

Reviewers can:

- Browse available documents
- View document metadata
- Request access to documents
- Check request status
- Access approved documents
- Monitor their activity logs

This role-based design limits users to the resources required for their responsibilities.

---

## 🔑 Authentication & Access Control

The system implements multiple authentication and authorization mechanisms.

### Authentication

- Username/password authentication
- Password hashing through Django
- Email OTP-based MFA
- RSA key pair generation
- Account lockout after repeated failed login attempts

### Authorization

- Role-based access control
- Admin approval for restricted documents
- Least-privilege access
- Explicit access verification
- Access request tracking

---

## 🚨 Risk Control & Threat Detection

SecureDocAI monitors user activity and records potentially dangerous behavior in a dedicated **RiskLog** system.

### Detected Risks

The system can detect and respond to scenarios such as:

| Risk | Response |
|---|---|
| Multiple failed login attempts | Account temporarily locked |
| Continued attempts after lockout | Risk recorded |
| Excessive failed attempts from an IP | IP temporarily blocked |
| Excessive document downloads | Suspicious activity logged |
| Excessive document uploads | Potential abuse recorded |

Risk levels are categorized as:

- **Low**
- **Medium**
- **High**

Administrators can monitor these events through the system.

---

## 📋 Activity & Audit Logging

SecureDocAI maintains detailed activity records to provide traceability and support security auditing.

The system records actions such as:

- Login
- Document upload
- Document viewing
- Document download
- Access requests
- Access approvals
- Suspicious activity

Two important logging components are:

### AccessLog

Tracks regular user activities and document-related actions.

### RiskLog

Tracks suspicious or potentially harmful behavior, including brute-force attempts and abnormal document activity.

---

## 🗄️ Database Structure

SecureDocAI uses **SQLite** with Django's ORM.

Major database entities include:

| Table | Purpose |
|---|---|
| `User` | Credentials, roles, OTPs, RSA keys and security flags |
| `Document` | Encrypted documents, AES keys, metadata and classification |
| `ClassificationResult` | AI classification results, keywords, confidence and model information |
| `AccessLog` | User activity and document access records |
| `ReviewRequest` | Document access requests and approval status |
| `SharedKey` | Encrypted AES keys used for document sharing |
| `RiskLog` | Suspicious activity and security risks |

The database maintains relationships between users, documents, classifications, access requests and security logs.

---

## 🧠 Machine Learning Pipeline

The document classification pipeline follows this process:

```text
Document Text
     │
     ▼
Text Preprocessing
     │
     ▼
TF-IDF Vectorization
     │
     ▼
Feature Selection
(Up to 10,000 features)
     │
     ▼
Logistic Regression
     │
     ▼
Predicted Category
```

### Training Dataset

The model was trained using a Kaggle news categorization dataset containing approximately **50,000 records**.

The relevant fields used for training were:

- `short description`
- `category`

The dataset was split into:

- **80% Training**
- **20% Testing**

The `TfidfVectorizer` was configured to remove common English stop words and use up to 10,000 relevant features.

The Logistic Regression classifier was configured with a maximum of 200 iterations.

### Model Performance

The reported average accuracy was approximately **70%**.

Some categories achieved higher performance, including:

- Sports — approximately **75%**
- Style & Beauty — approximately **75%**

Entertainment achieved approximately **56%** accuracy.

---

## 🔒 Secure Document Sharing

SecureDocAI also provides a protected document-sharing mechanism.

When a document is shared:

1. The document's AES key is protected using the uploader's cryptographic setup.
2. The AES key is re-encrypted using the reviewer's RSA public key.
3. The protected key is stored in the `SharedKey` table.
4. The reviewer's private key is required to recover the AES key.
5. The uploader's private key is never exposed to the reviewer.

This allows documents to be shared without directly exposing private cryptographic keys.

---

## 🏗️ System Architecture

The application follows a modular client-server architecture.

```text
                    ┌─────────────────────┐
                    │       Users         │
                    │ Admin / Uploader /  │
                    │      Reviewer       │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Django Frontend   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    Django Backend   │
                    │ Authentication      │
                    │ Authorization       │
                    │ Document Management │
                    │ Risk Management     │
                    └──────┬───────┬──────┘
                           │       │
              ┌────────────┘       └────────────┐
              ▼                                 ▼
     ┌─────────────────┐              ┌─────────────────┐
     │ AI Classification│              │ Encryption Layer │
     │ TF-IDF + LR      │              │ AES-256 / RSA   │
     └─────────────────┘              │ DSA             │
                                      └────────┬────────┘
                                               │
                                               ▼
                                    ┌────────────────────┐
                                    │      SQLite DB     │
                                    │ Documents          │
                                    │ Users              │
                                    │ Logs               │
                                    │ Requests           │
                                    └────────────────────┘
```

---

## 🛠️ Technology Stack

### Backend

- **Python**
- **Django**
- **Django ORM**

### Database

- **SQLite**

### Machine Learning

- **Scikit-learn**
- **TF-IDF**
- **Logistic Regression**

### Security & Cryptography

- **AES-256**
- **RSA**
- **DSA**
- **Email OTP / MFA**
- **Zero Trust Architecture**
- **Role-Based Access Control**

### Security Features

- Password hashing
- CSRF protection
- Account lockout
- IP blocking
- Access logging
- Risk logging
- Approval-based access

---

## 🧪 Testing & Evaluation

The system was evaluated through multiple testing phases:

### Unit Testing

Individual components such as:

- Authentication
- Document upload
- Classification
- Encryption

were tested independently.

### Integration Testing

The communication between frontend, backend, AI components and secure data handling mechanisms was tested.

### User Acceptance Testing

Role-based functionality and system usability were evaluated for the defined user roles.

### Security Testing

Security testing included simulated scenarios such as:

- Unauthorized access
- Brute-force attacks
- Forbidden access attempts

The overall evaluation reported positive results regarding usability, security and performance.

---

## ⚠️ Current Limitations

The current MVP has several limitations:

- No biometric authentication
- AI classification is performed on the backend
- Email existence is only verified through OTP delivery
- Large-scale storage requires external cloud infrastructure
- Current classification model supports English-language documents
- Classification accuracy can be improved with more advanced models and datasets

These limitations are documented as areas for future improvement.

---

## 🔮 Future Improvements

Potential improvements for a production-ready version include:

- ☁️ AWS/Azure cloud integration
- 🧠 Neural-network-based document classification
- 🌍 Multilingual document classification
- 🖼️ Image-aware document analysis
- 🔗 Blockchain-based tamper-proof audit trails
- 🧬 Biometric authentication
- 📱 Mobile application
- 📊 Advanced AI security analytics
- 🗃️ Scalable cloud storage
- 🌐 Data residency and compliance controls

These enhancements would make the system more scalable, secure and suitable for real-world deployment.

---

## 📌 Project Objectives

SecureDocAI was developed with the following primary objectives:

- Develop secure role-based authentication
- Automatically classify documents using AI
- Protect documents using AES-256 encryption
- Implement approval-based document access
- Track document access and user activity
- Detect and control suspicious behavior
- Apply Zero Trust security principles



---

## 🎯 Project Outcome

SecureDocAI demonstrates the feasibility of combining **AI-assisted document management with security-first architecture**.

The project integrates:

```text
AI Classification
       +
Encryption
       +
Zero Trust Architecture
       +
Role-Based Access Control
       +
MFA
       +
Risk Detection
       +
Audit Logging
       =
Secure Document Management
```

The resulting MVP provides a foundation for securely managing sensitive documents while maintaining controlled access, traceability and automated classification.

---

## 👨‍💻 Contributors

### Muhammad Ali

Department of Computer Science  
University of Engineering and Technology (UET), Lahore, Pakistan

---
