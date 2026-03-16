## 1️⃣ What is **AWS Lambda?** (Simple Definition)

👉 **AWS Lambda is a serverless compute service that runs your code automatically when an event happens.**
You do **not manage servers**. AWS manages infrastructure.

### 🌳 Quick Recall

```
AWS Lambda
│
├─ Serverless compute service
├─ Runs code automatically
├─ Triggered by events
└─ No server management
```

Example

```
Upload file to S3
      ↓
Lambda runs code
      ↓
Process the file
```

---

# 2️⃣ How **AWS Lambda Works** (Execution Model)

### Step-by-step

```
Event occurs
     │
     ▼
Trigger activates Lambda
     │
     ▼
Lambda runs function code
     │
     ▼
AWS creates execution environment
     │
     ▼
Code executes and returns result
```

### Example

```
User uploads image → S3
          │
          ▼
Lambda triggered
          │
          ▼
Resize image
          │
          ▼
Save resized image
```

### 🌳 Quick Recall

```
Lambda Execution
│
├─ Event occurs
├─ Trigger starts Lambda
├─ Lambda runs code
└─ Returns response
```

---

# 3️⃣ Key Benefits of **AWS Lambda**

### Main Advantages

```
Benefits of Lambda
│
├─ No server management
│
├─ Automatic scaling
│   └─ Handles many requests
│
├─ Pay only when code runs
│
├─ Event-driven execution
│
└─ Fast deployment
```

### Short Recall

```
Lambda Benefits
│
├─ Serverless
├─ Auto scaling
├─ Pay per execution
└─ Event driven
```

---

# 4️⃣ **AWS Lambda vs EC2**

| Feature           | AWS Lambda        | EC2                       |
| ----------------- | ----------------- | ------------------------- |
| Server management | No                | Yes                       |
| Scaling           | Automatic         | Manual / Auto scaling     |
| Billing           | Pay per execution | Pay per running instance  |
| Usage             | Short tasks       | Long-running applications |

### 🌳 Quick Recall

```
Lambda vs EC2
│
├─ Lambda
│   ├─ Serverless
│   ├─ Auto scaling
│   └─ Pay per execution
│
└─ EC2
    ├─ Server based
    ├─ Manage OS
    └─ Pay per instance
```

---

# 5️⃣ Difference Between **AWS Glue and AWS Lambda (ETL)**

| Feature   | AWS Glue       | AWS Lambda             |
| --------- | -------------- | ---------------------- |
| Purpose   | ETL service    | Event processing       |
| Data size | Large datasets | Small data             |
| Engine    | Apache Spark   | Function execution     |
| Usage     | Data pipelines | Small processing tasks |

### Example

**AWS Glue**

```
S3 data
   ↓
Transform data
   ↓
Load to data warehouse
```

**AWS Lambda**

```
File uploaded to S3
      ↓
Lambda triggered
      ↓
Process file
```

### 🌳 Quick Recall

```
Glue vs Lambda
│
├─ Glue
│   ├─ Big data ETL
│   ├─ Uses Spark
│   └─ Data pipelines
│
└─ Lambda
    ├─ Event processing
    ├─ Small workloads
    └─ Serverless functions
```

---

# 6️⃣ When to Use **AWS Lambda** (Common Use Cases)

```
Lambda Use Cases
│
├─ API backend
│   └─ API Gateway + Lambda
│
├─ File processing
│   └─ S3 upload trigger
│
├─ Automation
│   └─ Scheduled tasks
│
├─ Data processing
│   └─ Stream events
│
└─ Notifications
    └─ Email or SMS triggers
```

Example

```
User uploads image
       ↓
Lambda compresses image
       ↓
Store optimized image
```

---

# 7️⃣ What is **Serverless Computing?**

👉 **Serverless computing means running code without managing servers.**

The cloud provider manages:

* Infrastructure
* Scaling
* Availability
* Servers

### How Lambda fits

```
Serverless Computing
│
├─ No server management
├─ Auto scaling
├─ Pay per use
│
└─ AWS Lambda
     ├─ Runs code
     ├─ Event driven
     └─ Fully managed
```

### Short Recall

```
Serverless
│
├─ No servers to manage
├─ Auto scaling
├─ Pay per use
└─ Lambda is serverless compute
```

---

# 🎯 10-Second Interview Summary

```
AWS Lambda
│
├─ Serverless compute service
├─ Runs code when event occurs
├─ No server management
├─ Auto scaling
└─ Pay per execution
```
