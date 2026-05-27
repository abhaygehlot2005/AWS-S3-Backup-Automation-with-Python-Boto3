# ☁️ AWS S3 Backup Automation with Python & Boto3

Automated backup uploads to Amazon S3 using Python and Boto3 — built as part of my **Python for DevOps** learning journey.

---

## 🚀 Features

- ✅ Create S3 Bucket programmatically
- ✅ List all existing S3 Buckets
- ✅ Upload backup files to S3
- ✅ Error handling with try/except
- ✅ Cloud automation using Boto3

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Scripting & automation |
| Boto3 | AWS SDK for Python |
| Amazon S3 | Cloud storage |

---

## 📁 Project Structure

```
s3-backup-automation/
│
├── s3_backup.py      # Main automation script
└── README.md
```

---

## ⚙️ Setup & Usage

### 1. Clone the repository

```bash
git clone https://github.com/your-username/s3-backup-automation.git
cd s3-backup-automation
```

### 2. Install dependencies

```bash
pip install boto3
```

### 3. Configure AWS credentials

```bash
aws configure
```

Enter your:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., `us-east-2`)
- Output format (e.g., `json`)

### 4. Update the script

Edit `s3_backup.py` and update these variables:

```python
bucket_name = "your-bucket-name"
region = "your-region"
file_name = "/path/to/your/backup/file.tar.gz"
```

### 5. Run the script

```bash
python3 s3_backup.py
```

---

## 📸 Output

```
Bucket 'python-for-devops-abhay-2026' created successfully
Available Buckets:
python-for-devops-abhay-2026
Backup uploaded successfully
```

---

## 📌 Notes

- Make sure your IAM user has `s3:CreateBucket`, `s3:ListAllMyBuckets`, and `s3:PutObject` permissions.
- The `CreateBucketConfiguration` with `LocationConstraint` is required for all regions **except** `us-east-1`.

---

## 🧑‍💻 Author

**Abhay** — CSE Student | Python & DevOps Learner  
[LinkedIn](https://linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
