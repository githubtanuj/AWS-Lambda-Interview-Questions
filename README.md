# **COMPREHENSIVE AWS LAMBDA INTERVIEW QUESTION BANK**

[![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-orange)](https://aws.amazon.com/lambda/)
[![Serverless](https://img.shields.io/badge/Architecture-Serverless-blue)](https://aws.amazon.com/serverless/)
[![Interview Prep](https://img.shields.io/badge/Purpose-Interview%20Prep-green)](/README.md)

Structured AWS Lambda interview questions with simple answers, tree-based recall, and interview-friendly explanations.

This README is designed for:

- quick revision before interviews
- GitHub portfolio presentation
- simple recall of AWS Lambda fundamentals to advanced concepts

## **ABOUT THIS REPOSITORY**

This repository is a structured AWS Lambda interview preparation guide for:

- DevOps Engineers
- Cloud Engineers
- Backend Engineers
- Serverless developers

It covers beginner to advanced questions in a format that is easy to revise quickly before interviews.

---

## **TABLE OF CONTENTS**

- [About This Repository](#about-this-repository)
- [Core Fundamentals & Definition](#core-fundamentals--definition)
- [Technical Specifications & Limits](#technical-specifications--limits)
- [Invocation Models & Event Sources](#invocation-models--event-sources)
- [Performance, Scaling & Concurrency](#performance-scaling--concurrency)
- [Architecture & Integration Patterns](#architecture--integration-patterns)
- [State Management & Data Processing](#state-management--data-processing)
- [Error Handling & Monitoring](#error-handling--monitoring)
- [Security & Compliance](#security--compliance)
- [Optimization & Best Practices](#optimization--best-practices)
- [Deployment & DevOps](#deployment--devops)
- [Scenario-Based Questions](#scenario-based-questions)
- [Advanced Concepts](#advanced-concepts)
- [Behavioral & Architecture Thinking](#behavioral--architecture-thinking)
- [How To Use This README](#how-to-use-this-readme)
- [Final Quick Recall](#final-quick-recall)
- [Question Coverage](#question-coverage)
- [Contributing](#contributing)

---

## **HOW TO USE THIS README**

- start with the **Quick Recall (Tree)** blocks for fast memory revision
- then read the **Short Answer** sections for interview-ready explanation
- use scenario-based questions to practice step-by-step speaking answers
- revise limits, retries, concurrency, and security topics multiple times
- before interviews, review `Final Quick Recall` and `Question Coverage`

## **CORE FUNDAMENTALS & DEFINITION**

### **1️⃣ What is AWS Lambda?**

👉 **AWS Lambda is a serverless compute service that runs your code automatically when an event happens.**

You do not manage servers. AWS manages the infrastructure.

### 🌳 Quick Recall (Tree)

```text
AWS Lambda
│
├─ Serverless compute service
│
├─ Runs code automatically
│   └─ Triggered by events
│
└─ No server management
    └─ AWS handles infrastructure
```

**Example**

```text
S3 file upload
      ↓
Lambda triggered
      ↓
Process the file
```

---

### **2️⃣ How does AWS Lambda work?** (Execution Model)

Lambda works using an event-driven execution model.

### 🌳 Quick Recall (Tree)

```text
Lambda Execution Model
│
├─ Event occurs
│
├─ Trigger activates Lambda
│
├─ AWS creates execution environment
│
├─ Lambda runs function code
│
└─ Response returned
```

**Example**

```text
User uploads image to S3
        ↓
Lambda triggered
        ↓
Resize image
        ↓
Save resized image
```

---

### **3️⃣ What are the key benefits of AWS Lambda?**

### 🌳 Quick Recall (Tree)

```text
Lambda Benefits
│
├─ No server management
│
├─ Automatic scaling
│   └─ Handles large traffic automatically
│
├─ Pay only for execution time
│
├─ Event-driven architecture
│
└─ High availability
```

**Short Answer**

AWS Lambda reduces operational work, scales automatically, and charges only when your code runs.

---

### **4️⃣ How does AWS Lambda differ from EC2?**

### 🌳 Quick Recall (Tree)

```text
Lambda vs EC2
│
├─ AWS Lambda
│   ├─ Serverless
│   ├─ Automatic scaling
│   ├─ Pay per execution
│   └─ Used for short tasks
│
└─ EC2
    ├─ Server-based
    ├─ Manual server management
    ├─ Pay for running instance
    └─ Used for long-running apps
```

| Feature | AWS Lambda | EC2 |
| --- | --- | --- |
| Server management | Not required | Required |
| Scaling | Automatic | Manual / Auto Scaling |
| Billing | Per execution | Per running instance |
| Best for | Event-driven tasks | Long-running applications |

---

### **5️⃣ What is the difference between AWS Glue and AWS Lambda?**

### 🌳 Quick Recall (Tree)

```text
Glue vs Lambda
│
├─ AWS Glue
│   ├─ ETL service
│   ├─ Processes large datasets
│   ├─ Uses Apache Spark
│   └─ Used for data pipelines
│
└─ AWS Lambda
    ├─ Serverless function
    ├─ Processes small workloads
    ├─ Event-driven
    └─ Used for automation
```

| Feature | AWS Glue | AWS Lambda |
| --- | --- | --- |
| Purpose | ETL service | Event processing |
| Data size | Large datasets | Small workloads |
| Engine | Apache Spark | Function execution |
| Best for | Data pipelines | Small event-based tasks |

---

### **6️⃣ Where and when should you use AWS Lambda?**

### 🌳 Quick Recall (Tree)

```text
Lambda Use Cases
│
├─ API backend
│   └─ API Gateway + Lambda
│
├─ File processing
│   └─ S3 upload trigger
│
├─ Automation
│   └─ Scheduled jobs
│
├─ Data processing
│   └─ Stream events
│
└─ Notifications
    └─ Email / SMS triggers
```

**Example**

```text
User uploads image
       ↓
Lambda triggered
       ↓
Resize image
       ↓
Save optimized image
```

---

### **7️⃣ What is Serverless Computing?**

👉 **Serverless computing means running code without managing servers.**

The cloud provider handles servers, scaling, availability, and maintenance.

### 🌳 Quick Recall (Tree)

```text
Serverless Computing
│
├─ No server management
│
├─ Automatic scaling
│
├─ Pay per execution
│
└─ Example
    └─ AWS Lambda
```

---

## **🎯 10-Second Interview Recall**

```text
AWS Lambda
│
├─ Serverless compute service
├─ Runs code when event occurs
├─ No server management
├─ Automatic scaling
└─ Pay per execution
```

---

## **TECHNICAL SPECIFICATIONS & LIMITS**

### **8️⃣ What is the maximum execution time (timeout) for a Lambda function?**

👉 The maximum execution time for a Lambda function is **15 minutes (900 seconds)**.

If the function runs longer than that, AWS stops it automatically.

### 🌳 Quick Recall (Tree)

```text
Lambda Timeout
│
├─ Maximum runtime
│   └─ 15 minutes
│
├─ Measured in seconds
│   └─ 900 seconds
│
└─ If limit is crossed
    └─ Function is terminated
```

---

### **9️⃣ What is the default execution timeout, and how can you change it?**

👉 The default timeout is **3 seconds**.

You can increase it up to **15 minutes** using the AWS Console, AWS CLI, SAM, CloudFormation, or Terraform.

### 🌳 Quick Recall (Tree)

```text
Default Timeout
│
├─ Default
│   └─ 3 seconds
│
├─ Maximum
│   └─ 15 minutes
│
└─ Change using
    ├─ Console
    ├─ CLI
    ├─ SAM
    └─ CloudFormation / Terraform
```

---

### **🔟 What is the maximum amount of memory you can allocate to a Lambda function?**

👉 You can allocate up to **10 GB (10,240 MB)** of memory to a Lambda function.

More memory also gives the function more CPU power.

### 🌳 Quick Recall (Tree)

```text
Lambda Memory
│
├─ Minimum
│   └─ 128 MB
│
├─ Maximum
│   └─ 10 GB
│
└─ More memory
    └─ More CPU power
```

---

### **1️⃣1️⃣ What are the deployment package size limits?**

👉 For `.zip` deployments:

- **50 MB** for direct upload
- **250 MB** unzipped total size
- Use **Amazon S3** for larger zip uploads

### 🌳 Quick Recall (Tree)

```text
Deployment Package Limits
│
├─ Direct zip upload
│   └─ 50 MB
│
├─ Unzipped package
│   └─ 250 MB
│
└─ Larger package
    └─ Upload through S3
```

---

### **1️⃣2️⃣ What is the temporary disk space (/tmp) available to a Lambda function?**

👉 Lambda provides temporary disk space in the **`/tmp`** directory.

The default is **512 MB**, and it can be configured up to **10,240 MB (10 GB)**.

### 🌳 Quick Recall (Tree)

```text
Lambda /tmp Storage
│
├─ Default
│   └─ 512 MB
│
├─ Maximum
│   └─ 10 GB
│
└─ Used for
    ├─ Temp files
    ├─ Caching
    └─ Intermediate processing
```

---

### **1️⃣3️⃣ How many layers can you attach to a Lambda function?**

👉 You can attach a maximum of **5 layers** to one Lambda function.

### 🌳 Quick Recall (Tree)

```text
Lambda Layers
│
├─ Max layers per function
│   └─ 5
│
├─ Used for
│   └─ Shared libraries
│
└─ Benefit
    └─ Reuse common code
```

---

### **1️⃣4️⃣ If you need more than 5 layers or very large dependencies, what are your options?**

👉 If 5 layers are not enough, you can:

- bundle dependencies inside the function package
- use a **container image**
- move heavy processing to another service such as ECS, Fargate, EC2, or Glue

### 🌳 Quick Recall (Tree)

```text
Large Dependency Options
│
├─ Bundle inside function code
│
├─ Use container image
│
└─ Move workload
    ├─ ECS
    ├─ Fargate
    ├─ EC2
    └─ Glue
```

---

### **1️⃣5️⃣ What programming languages does AWS Lambda support natively?**

👉 AWS Lambda managed runtimes commonly support:

- **Node.js**
- **Python**
- **Java**
- **.NET**
- **Ruby**

For other languages like **Go**, **Rust**, or **custom binaries**, you typically use the **provided/custom runtime** or a container image.

### 🌳 Quick Recall (Tree)

```text
Lambda Languages
│
├─ Managed runtimes
│   ├─ Node.js
│   ├─ Python
│   ├─ Java
│   ├─ .NET
│   └─ Ruby
│
└─ Other languages
    └─ Use custom runtime / container image
```

---

### **1️⃣6️⃣ What is the memory range for Lambda functions?**

👉 The memory range is **128 MB to 10,240 MB**.

You can configure it in **1 MB increments**.

### 🌳 Quick Recall (Tree)

```text
Lambda Memory Range
│
├─ Minimum
│   └─ 128 MB
│
├─ Maximum
│   └─ 10,240 MB
│
└─ Configuration
    └─ 1 MB increments
```

---

### **1️⃣7️⃣ What happens when a Lambda function exceeds its memory allocation?**

👉 If a Lambda function uses more memory than allocated, the execution fails.

AWS stops the function and reports an out-of-memory error in logs and metrics.

### 🌳 Quick Recall (Tree)

```text
Exceeding Memory
│
├─ Memory usage crosses limit
│
├─ Lambda execution fails
│
└─ Result
    ├─ Function stops
    └─ Error appears in CloudWatch logs
```

---

### **1️⃣8️⃣ What are the key limitations of AWS Lambda that developers should be aware of?**

👉 AWS Lambda is powerful, but it has practical limits.

### 🌳 Quick Recall (Tree)

```text
Lambda Limitations
│
├─ Max runtime
│   └─ 15 minutes
│
├─ Limited local storage
│   └─ /tmp only
│
├─ Stateless by design
│   └─ State must be external
│
├─ Package and layer limits
│
├─ Cold starts
│   └─ Possible startup delay
│
└─ Not ideal for
    ├─ Long-running apps
    ├─ Heavy compute
    └─ Full OS control
```

**Short Answer**

Lambda is best for short, event-driven workloads. It is not a good fit for very long-running processes, very heavy compute jobs, or workloads that need deep server-level control.

---

## **INVOCATION MODELS & EVENT SOURCES**

### **1️⃣9️⃣ What are the different ways (invocation models) to trigger a Lambda function?**

👉 AWS Lambda is commonly triggered in **three ways**:

- **Synchronous invocation**
- **Asynchronous invocation**
- **Poll-based invocation**

### 🌳 Quick Recall (Tree)

```text
Lambda Invocation Models
│
├─ Synchronous
│   └─ Waits for response
│
├─ Asynchronous
│   └─ Event is queued first
│
└─ Poll-based
    └─ Lambda polls queue/stream
```

---

### **2️⃣0️⃣ Explain synchronous vs asynchronous vs poll-based invocations with examples.**

👉 These three models differ in how Lambda receives the event and returns the result.

### 🌳 Quick Recall (Tree)

```text
Invocation Types
│
├─ Synchronous
│   ├─ Caller waits
│   └─ Example: API Gateway
│
├─ Asynchronous
│   ├─ Caller does not wait
│   └─ Example: S3, SNS
│
└─ Poll-based
    ├─ Lambda reads records
    └─ Example: SQS, Kinesis, DynamoDB Streams
```

**Simple Explanation**

- **Synchronous**: client sends request and waits for response
- **Asynchronous**: event is accepted first, then Lambda runs later
- **Poll-based**: Lambda continuously reads batches from queues or streams

**Example**

```text
API Gateway request
        ↓
Lambda runs
        ↓
Response returned immediately
```

```text
S3 file upload
      ↓
Event sent to Lambda
      ↓
Lambda processes file later
```

```text
SQS queue
   ↓
Lambda polls messages
   ↓
Processes batch of records
```

---

### **2️⃣1️⃣ What are event sources in Lambda, and how do they enable serverless event-driven applications?**

👉 **Event sources** are AWS services or applications that send events to Lambda and trigger execution.

They make Lambda event-driven because the function runs only when an event happens.

### 🌳 Quick Recall (Tree)

```text
Event Sources
│
├─ Services generate events
│
├─ Lambda receives event
│
├─ Function runs automatically
│
└─ Result
    └─ Event-driven architecture
```

**Short Answer**

Instead of running all the time, Lambda waits for events like file uploads, API calls, database changes, or messages.

---

### **2️⃣2️⃣ How would you use Lambda to process files uploaded to an S3 bucket?**

👉 Configure **Amazon S3** as a trigger for the Lambda function.

Whenever a new file is uploaded, S3 sends an event and Lambda processes the file.

### 🌳 Quick Recall (Tree)

```text
S3 File Processing
│
├─ User uploads file
│
├─ S3 creates event
│
├─ Lambda is triggered
│
└─ Lambda processes file
    └─ Save result / metadata
```

**Example**

```text
Image uploaded to S3
        ↓
Lambda triggered
        ↓
Resize image
        ↓
Store output in another bucket
```

---

### **2️⃣3️⃣ How can you trigger a Lambda function on a schedule?**

👉 Use **Amazon EventBridge** scheduled rules.

You can run Lambda on a **rate expression** or a **cron expression**.

### 🌳 Quick Recall (Tree)

```text
Scheduled Lambda
│
├─ Use EventBridge
│
├─ Create schedule rule
│   ├─ rate(...)
│   └─ cron(...)
│
└─ Rule triggers Lambda
```

**Example**

```text
Every day at 9 AM
        ↓
EventBridge rule runs
        ↓
Lambda sends daily report
```

---

### **2️⃣4️⃣ What is a Lambda Function URL, and how is it different from using API Gateway?**

👉 A **Lambda Function URL** is a built-in HTTP(S) endpoint for a Lambda function.

It is simpler than API Gateway, but API Gateway provides more advanced features.

### 🌳 Quick Recall (Tree)

```text
Function URL vs API Gateway
│
├─ Function URL
│   ├─ Simple HTTP endpoint
│   ├─ Fast to set up
│   └─ Fewer features
│
└─ API Gateway
    ├─ Full API management
    ├─ Auth / throttling / validation
    └─ Better for production APIs
```

| Feature | Function URL | API Gateway |
| --- | --- | --- |
| Setup | Simple | More configurable |
| Use case | Quick HTTP access | Full API solution |
| Features | Basic | Auth, throttling, routing, validation |

---

### **2️⃣5️⃣ How do you execute or trigger a Lambda function programmatically?**

👉 You can trigger Lambda programmatically using:

- **AWS SDK**
- **AWS CLI**
- **AWS Management Console**
- **HTTP request** using Function URL or API Gateway

### 🌳 Quick Recall (Tree)

```text
Programmatic Invocation
│
├─ SDK
│   └─ App code invokes Lambda
│
├─ CLI
│   └─ aws lambda invoke
│
├─ Console
│   └─ Manual test event
│
└─ HTTP endpoint
    └─ Function URL / API Gateway
```

---

### **2️⃣6️⃣ Explain how Amazon EventBridge connects event sources to Lambda functions.**

👉 EventBridge acts like an event router.

It receives events from AWS services, matches them using rules, and sends matching events to Lambda.

### 🌳 Quick Recall (Tree)

```text
EventBridge to Lambda
│
├─ Event arrives
│
├─ Rule checks pattern
│
├─ Matching event selected
│
└─ Lambda is triggered
```

**Example**

```text
EC2 state change event
        ↓
EventBridge rule matches
        ↓
Lambda sends notification
```

---

### **2️⃣7️⃣ What services can natively trigger Lambda functions?**

👉 Many AWS services can trigger Lambda directly.

### 🌳 Quick Recall (Tree)

```text
Common Lambda Triggers
│
├─ Amazon S3
├─ API Gateway
├─ EventBridge
├─ SNS
├─ SQS
├─ DynamoDB Streams
├─ Kinesis
├─ CloudWatch Logs
└─ Amazon MSK / Kafka
```

**Short Answer**

The most common integrations are **S3**, **API Gateway**, **EventBridge**, **SNS**, **SQS**, **DynamoDB Streams**, **Kinesis**, and **CloudWatch Logs**.

---

## **PERFORMANCE, SCALING & CONCURRENCY**

### **2️⃣8️⃣ What is the "Cold Start" issue in AWS Lambda?**

👉 A **cold start** happens when Lambda has to create a new execution environment before running your function.

This adds extra startup delay.

### 🌳 Quick Recall (Tree)

```text
Cold Start
│
├─ No ready environment
│
├─ Lambda creates new environment
│
├─ Code and dependencies load
│
└─ Result
    └─ Extra startup delay
```

**Example**

```text
First request after idle time
         ↓
No warm container available
         ↓
Lambda initializes environment
         ↓
Response is slower
```

---

### **2️⃣9️⃣ How can you mitigate the Cold Start issue?**

👉 You can reduce cold starts using multiple strategies.

### 🌳 Quick Recall (Tree)

```text
Cold Start Mitigation
│
├─ Use Provisioned Concurrency
│
├─ Keep package small
│
├─ Reduce init code
│
├─ Choose faster runtime
│
└─ Use SnapStart
    └─ For supported Java runtimes
```

**Short Answer**

- use **Provisioned Concurrency** for predictable low latency
- keep deployment package small
- load only required libraries
- move heavy initialization out or delay it until needed
- for supported Java runtimes, use **Lambda SnapStart**

---

### **3️⃣0️⃣ What is Provisioned Concurrency and when should you use it?**

👉 **Provisioned Concurrency** keeps a set number of Lambda environments pre-initialized and ready to serve requests.

Use it when your application needs **very low latency** and cannot tolerate cold starts.

### 🌳 Quick Recall (Tree)

```text
Provisioned Concurrency
│
├─ Pre-initialized environments
│
├─ Reduces cold starts
│
├─ Better response time
│
└─ Best for
    ├─ APIs
    ├─ User-facing apps
    └─ Predictable traffic
```

---

### **3️⃣1️⃣ How does AWS Lambda handle concurrency and automatically scale?**

👉 Lambda automatically creates more execution environments as request volume increases.

Each running request gets its own execution environment.

### 🌳 Quick Recall (Tree)

```text
Lambda Concurrency
│
├─ One request
│   └─ One execution environment
│
├─ More requests
│   └─ More environments created
│
└─ Scaling continues
    └─ Until concurrency quota is reached
```

**Short Answer**

Lambda scales automatically, but it still works within account and function concurrency limits.

---

### **3️⃣2️⃣ What is the difference between Reserved Concurrency and Provisioned Concurrency?**

👉 They solve different problems.

### 🌳 Quick Recall (Tree)

```text
Reserved vs Provisioned
│
├─ Reserved Concurrency
│   ├─ Reserves capacity
│   ├─ Sets max limit too
│   └─ Does not pre-warm environments
│
└─ Provisioned Concurrency
    ├─ Pre-warms environments
    ├─ Reduces cold starts
    └─ Costs extra
```

| Feature | Reserved Concurrency | Provisioned Concurrency |
| --- | --- | --- |
| Purpose | Reserve and limit concurrency | Pre-initialize environments |
| Cold start reduction | No | Yes |
| Extra cost | No | Yes |
| Main use | Protect capacity / downstream systems | Low-latency workloads |

---

### **3️⃣3️⃣ Why would you set Reserved Concurrency for a Lambda function?**

👉 You set **Reserved Concurrency** to guarantee capacity for a function and to stop it from consuming all account concurrency.

### 🌳 Quick Recall (Tree)

```text
Why Reserved Concurrency
│
├─ Guarantee capacity
│
├─ Protect critical function
│
├─ Prevent account-wide exhaustion
│
└─ Protect downstream systems
    └─ Database / API overload
```

---

### **3️⃣4️⃣ How does AWS Lambda handle unpredictable, spiky traffic patterns?**

👉 Lambda automatically scales up when traffic increases.

But scaling is still controlled by concurrency quotas and scaling rate limits.

### 🌳 Quick Recall (Tree)

```text
Spiky Traffic Handling
│
├─ Traffic spike arrives
│
├─ Lambda creates more environments
│
├─ Handles burst automatically
│
└─ Limited by
    ├─ Account concurrency
    └─ Scaling rate
```

**Short Answer**

Lambda is good for burst traffic, but if traffic grows too fast or exceeds quotas, requests can be throttled.

---

### **3️⃣5️⃣ What happens when Lambda reaches its concurrency limit?**

👉 When Lambda reaches its concurrency limit, additional requests are **throttled**.

What happens next depends on the invocation type.

### 🌳 Quick Recall (Tree)

```text
Concurrency Limit Reached
│
├─ No more capacity available
│
├─ New requests are throttled
│
└─ Outcome depends on
    ├─ Sync invocation
    ├─ Async invocation
    └─ Poll-based source
```

**Short Answer**

- synchronous requests usually get a throttling error
- asynchronous events may stay in the internal queue and retry
- poll-based sources slow down processing until capacity is available

---

### **3️⃣6️⃣ How many times will Lambda retry a failed asynchronous invocation?**

👉 By default, for **function errors**, Lambda retries **2 more times** after the first attempt.

That means **3 total attempts**.

### 🌳 Quick Recall (Tree)

```text
Async Retry Count
│
├─ First attempt
│
├─ Retry 1
│
├─ Retry 2
│
└─ Total
    └─ 3 attempts
```

**Note**

For throttling and some system errors, Lambda can keep retrying for up to **6 hours** by default.

---

### **3️⃣7️⃣ What is Lambda's retry behavior for different invocation types?**

👉 Retry behavior depends on how Lambda is invoked.

### 🌳 Quick Recall (Tree)

```text
Retry Behavior
│
├─ Synchronous
│   └─ No automatic Lambda retry
│
├─ Asynchronous
│   └─ 2 retries for function errors
│
└─ Poll-based
    └─ Depends on source service
```

**Simple Explanation**

- **Synchronous**: Lambda does not retry automatically; the caller handles retry
- **Asynchronous**: Lambda retries failed function executions twice
- **Poll-based**: retry depends on the event source, such as SQS, Kinesis, or DynamoDB Streams

**Example**

```text
API Gateway → Lambda
        ↓
Function fails
        ↓
Client decides retry
```

```text
S3 → Lambda
   ↓
Function fails
   ↓
Lambda retries automatically
```

```text
SQS → Lambda
   ↓
Processing fails
   ↓
Message becomes visible again
```

---

## **ARCHITECTURE & INTEGRATION PATTERNS**

### **3️⃣8️⃣ A Lambda function needs more than 15 minutes to complete. What alternative approach would you consider?**

👉 If a task needs more than **15 minutes**, Lambda is usually not the right tool for doing the whole job in one run.

Use **AWS Step Functions**, break the work into smaller steps, or move the workload to **ECS, Fargate, EC2, or AWS Batch**.

### 🌳 Quick Recall (Tree)

```text
More Than 15 Minutes
│
├─ Lambda timeout limit
│   └─ 15 minutes
│
├─ Break work into steps
│   └─ Step Functions
│
└─ For long-running jobs
    ├─ ECS / Fargate
    ├─ EC2
    └─ AWS Batch
```

---

### **3️⃣9️⃣ What is "Lambda Chaining" and when would you use it?**

👉 **Lambda Chaining** means one Lambda function triggers another as part of a multi-step workflow.

It is useful when you want to split a process into smaller, focused functions.

### 🌳 Quick Recall (Tree)

```text
Lambda Chaining
│
├─ Function 1 runs
│
├─ Triggers Function 2
│
├─ Triggers Function 3
│
└─ Used for
    └─ Multi-step workflows
```

**Example**

```text
Upload file
    ↓
Lambda validates file
    ↓
Lambda transforms file
    ↓
Lambda stores result
```

---

### **4️⃣0️⃣ When would you choose AWS Step Functions over orchestrating multiple Lambdas directly?**

👉 Use **Step Functions** when the workflow is complex and needs retries, branching, parallel steps, state tracking, or human approval.

### 🌳 Quick Recall (Tree)

```text
When to Use Step Functions
│
├─ Multiple steps
│
├─ Error handling and retries
│
├─ Parallel execution
│
├─ Conditional branching
│
└─ State tracking
```

**Short Answer**

If the workflow becomes hard to manage inside code, Step Functions is better than manually connecting many Lambdas.

---

### **4️⃣1️⃣ How would you manage database connections from Lambda to RDS in high-traffic scenarios?**

👉 In high-traffic scenarios, use **Amazon RDS Proxy**.

It manages a pool of database connections so Lambda does not open too many direct connections.

### 🌳 Quick Recall (Tree)

```text
Lambda to RDS
│
├─ Many Lambda invocations
│
├─ Too many DB connections
│
├─ Use RDS Proxy
│
└─ Benefit
    └─ Connection pooling
```

**Short Answer**

RDS Proxy is the recommended production approach for Lambda functions that open many short-lived database connections.

---

### **4️⃣2️⃣ Can AWS Lambda functions access resources inside a VPC? How?**

👉 Yes. Lambda can access private resources inside your VPC by attaching the function to **private subnets** and **security groups**.

### 🌳 Quick Recall (Tree)

```text
Lambda in VPC
│
├─ Attach function to VPC
│
├─ Choose subnets
│
├─ Choose security groups
│
└─ Lambda can access
    └─ Private VPC resources
```

**Example**

```text
Lambda
   ↓
Private subnet
   ↓
RDS database
```

---

### **4️⃣3️⃣ What is a VPC ENI in Lambda context, and why does it impact cold starts?**

👉 When Lambda connects to a VPC, AWS creates a managed **Hyperplane ENI**.

Creating or preparing that network interface can add delay, especially the first time.

### 🌳 Quick Recall (Tree)

```text
VPC ENI
│
├─ Network interface for VPC access
│
├─ Created and managed by Lambda
│
├─ Needed for subnet + security group combo
│
└─ Impact
    └─ Can increase startup time
```

**Short Answer**

VPC-enabled Lambda functions may have extra startup delay because Lambda must prepare networking to reach private resources.

---

### **4️⃣4️⃣ How would you share common code or libraries across multiple Lambda functions?**

👉 The common ways are:

- **Lambda Layers**
- shared internal packages
- container images for larger shared dependencies

### 🌳 Quick Recall (Tree)

```text
Share Common Code
│
├─ Lambda Layers
│
├─ Shared package
│
└─ Container image
    └─ For large dependencies
```

**Short Answer**

Use **Lambda Layers** for reusable libraries, but for very large or tightly versioned dependencies, shared packages or container images can be better.

---

### **4️⃣5️⃣ What is the "Circuit Breaker" pattern with Lambda and Step Functions?**

👉 The **Circuit Breaker** pattern stops repeated calls to a failing service.

With Step Functions, you can track failure state and temporarily stop calling the unhealthy Lambda or downstream system.

### 🌳 Quick Recall (Tree)

```text
Circuit Breaker
│
├─ Repeated failures detected
│
├─ Circuit opens
│
├─ Calls are stopped temporarily
│
└─ Retry later
    └─ Recover when service is healthy
```

**Short Answer**

This pattern prevents endless retries and protects downstream systems during outages or high error rates.

---

### **4️⃣6️⃣ How would you implement Blue/Green or Canary deployments for Lambda functions?**

👉 Use **Lambda versions and aliases**.

For canary releases, route a small percentage of traffic to the new version using a **weighted alias**. For safer automation, use **AWS CodeDeploy**.

### 🌳 Quick Recall (Tree)

```text
Lambda Deployment Strategy
│
├─ Publish new version
│
├─ Create / update alias
│
├─ Shift traffic gradually
│
└─ Use CodeDeploy
    └─ Automated canary / blue-green
```

---

### **4️⃣7️⃣ What is the fan-out pattern with Lambda and SNS?**

👉 In the **fan-out pattern**, one SNS message is delivered to multiple subscribers, and multiple Lambda functions can process the same event independently.

### 🌳 Quick Recall (Tree)

```text
SNS Fan-Out
│
├─ One message published
│
├─ SNS topic receives it
│
├─ Multiple subscribers get copy
│
└─ Multiple Lambdas process event
```

**Example**

```text
Order created event
        ↓
SNS topic
        ↓
Lambda 1 → Send email
Lambda 2 → Update analytics
Lambda 3 → Create invoice
```

---

## **STATE MANAGEMENT & DATA PROCESSING**

### **4️⃣8️⃣ Explain the concept of "statelessness" in AWS Lambda.**

👉 **Stateless** means Lambda does not reliably keep application data between invocations.

Each invocation should work independently.

### 🌳 Quick Recall (Tree)

```text
Lambda Statelessness
│
├─ No guaranteed memory from previous run
│
├─ Each invocation is independent
│
└─ Persistent state
    └─ Must be stored outside Lambda
```

**Short Answer**

Lambda should not depend on local memory or local files for long-term state. Store important state in external services.

---

### **4️⃣9️⃣ How can you manage application state when using stateless Lambda functions?**

👉 Store state outside Lambda in managed services.

### 🌳 Quick Recall (Tree)

```text
Managing State
│
├─ DynamoDB
├─ S3
├─ RDS
├─ ElastiCache
└─ Step Functions
```

**Short Answer**

Use services like **DynamoDB**, **S3**, **RDS**, or **Step Functions** to store workflow state, session data, or processing checkpoints.

---

### **5️⃣0️⃣ What is the /tmp directory useful for in Lambda?**

👉 The **`/tmp`** directory is temporary local storage for the current execution environment.

It is useful for short-term file handling during execution.

### 🌳 Quick Recall (Tree)

```text
/tmp in Lambda
│
├─ Temporary local storage
│
├─ Default
│   └─ 512 MB
│
├─ Can be increased
│   └─ Up to 10 GB
│
└─ Used for
    ├─ File processing
    ├─ Caching
    └─ Intermediate data
```

**Example**

```text
Lambda downloads image
        ↓
Stores it in /tmp
        ↓
Processes image
        ↓
Uploads result to S3
```

---

### **5️⃣1️⃣ How would you process batches of records from SQS or Kinesis with Lambda?**

👉 Configure an **event source mapping** so Lambda reads records in batches and sends them to the function.

Your function then loops through the records and processes each one.

### 🌳 Quick Recall (Tree)

```text
Batch Processing
│
├─ Event source mapping
│
├─ Lambda receives batch
│
├─ Function loops through records
│
└─ Handle failures carefully
    └─ Use partial batch response when possible
```

**Short Answer**

For SQS and Kinesis, Lambda polls the source, collects a batch, and invokes your function with multiple records in one event.

---

### **5️⃣2️⃣ Why might you choose batch processing over single-record processing?**

👉 Batch processing can improve performance and reduce cost.

### 🌳 Quick Recall (Tree)

```text
Why Batch Processing
│
├─ Fewer Lambda invocations
│
├─ Lower cost
│
├─ Better throughput
│
└─ Efficient for queue and stream workloads
```

**Short Answer**

Processing multiple records in one invocation reduces overhead and is more efficient than invoking Lambda once per record.

---

### **5️⃣3️⃣ What happens to failed SQS messages processed by Lambda?**

👉 If the batch fails, the messages are not deleted from the queue.

After the **visibility timeout**, they become available again for retry.

### 🌳 Quick Recall (Tree)

```text
Failed SQS Messages
│
├─ Lambda processing fails
│
├─ Messages stay in queue
│
├─ Visibility timeout ends
│
└─ Messages are retried
    └─ Or moved to DLQ if configured
```

**Important Note**

Without partial batch response, one failed message can cause the whole batch to be retried.

---

### **5️⃣4️⃣ What's the difference between Kinesis Data Streams and SQS as Lambda event sources for scaling?**

👉 They scale differently because the underlying systems are different.

### 🌳 Quick Recall (Tree)

```text
Kinesis vs SQS Scaling
│
├─ SQS
│   ├─ Queue-based
│   ├─ Scales with pollers and concurrency
│   └─ Good for decoupled message workloads
│
└─ Kinesis
    ├─ Stream-based
    ├─ Scaling tied to shards
    └─ Order preserved per shard / partition key
```

**Short Answer**

- **SQS** scaling is based on queue polling and Lambda concurrency
- **Kinesis** scaling is based on the number of shards and shard parallelism

Kinesis is better for ordered streaming data, while SQS is simpler for queue-based workloads.

---

### **5️⃣5️⃣ How can you ensure idempotency when processing messages with Lambda?**

👉 Make sure the same event can be processed more than once without causing duplicate side effects.

### 🌳 Quick Recall (Tree)

```text
Idempotency
│
├─ Use unique event ID
│
├─ Check if already processed
│
├─ Store status in DB
│
└─ Safe retries
    └─ No duplicate side effects
```

**Short Answer**

Common approaches:

- store processed message IDs in **DynamoDB**
- use a unique business key like `orderId` or `paymentId`
- make writes conditional
- use **AWS Lambda Powertools idempotency utility** when appropriate

---

## **ERROR HANDLING & MONITORING**

### **5️⃣6️⃣ How does AWS Lambda handle errors and retries for different invocation types?**

👉 Error handling depends on the invocation type.

### 🌳 Quick Recall (Tree)

```text
Error Handling by Invocation Type
│
├─ Synchronous
│   └─ Caller handles retry
│
├─ Asynchronous
│   └─ Lambda retries automatically
│
└─ Poll-based
    └─ Retry depends on source service
```

**Short Answer**

- **Synchronous**: Lambda returns the error to the caller, and the caller decides whether to retry
- **Asynchronous**: Lambda retries function errors automatically
- **Poll-based**: services like **SQS**, **Kinesis**, and **DynamoDB Streams** retry based on event source behavior

---

### **5️⃣7️⃣ What is a Dead Letter Queue (DLQ) and when would you configure one for Lambda?**

👉 A **Dead Letter Queue (DLQ)** stores events that Lambda could not process successfully after retries are exhausted.

### 🌳 Quick Recall (Tree)

```text
Dead Letter Queue
│
├─ Invocation fails repeatedly
│
├─ Event cannot be processed
│
└─ Send failed event to DLQ
    └─ For later analysis or reprocessing
```

**Short Answer**

Use a DLQ when you do not want failed asynchronous events to be lost. Common DLQ targets are **Amazon SQS** and **Amazon SNS**.

---

### **5️⃣8️⃣ What is a Lambda Destination and how is it different from a DLQ?**

👉 A **Lambda Destination** sends an invocation record after an asynchronous invocation succeeds or fails.

A **DLQ** only stores the original failed event.

### 🌳 Quick Recall (Tree)

```text
Destination vs DLQ
│
├─ Destination
│   ├─ Success or failure
│   ├─ Rich invocation record
│   └─ More target options
│
└─ DLQ
    ├─ Failure only
    ├─ Original event only
    └─ SQS / SNS only
```

| Feature | Lambda Destination | DLQ |
| --- | --- | --- |
| Works on | Async success or failure | Failed async events |
| Payload | Invocation record with details | Original event only |
| Targets | SQS, SNS, S3, Lambda, EventBridge | SQS or SNS |

---

### **5️⃣9️⃣ You have a Lambda processing SQS messages that occasionally fails. How would you handle errors?**

👉 For SQS-triggered Lambda, design for retries and partial failures.

### 🌳 Quick Recall (Tree)

```text
SQS Error Handling
│
├─ Function fails
│
├─ Message becomes visible again
│
├─ Retry happens
│
└─ If repeated failure
    └─ Send to DLQ
```

**Best Practice**

- configure a **DLQ** on the source queue
- set a proper **visibility timeout**
- use **partial batch response** so only failed messages are retried
- make the function **idempotent**
- log the failed message details for troubleshooting

---

### **6️⃣0️⃣ What AWS services can you use to monitor Lambda performance and errors?**

👉 The main AWS monitoring services for Lambda are:

- **Amazon CloudWatch**
- **CloudWatch Logs**
- **CloudWatch Metrics**
- **CloudWatch Alarms**
- **AWS X-Ray**
- **CloudWatch Lambda Insights**

### 🌳 Quick Recall (Tree)

```text
Lambda Monitoring Services
│
├─ CloudWatch Metrics
├─ CloudWatch Logs
├─ CloudWatch Alarms
├─ Lambda Insights
└─ AWS X-Ray
```

---

### **6️⃣1️⃣ What is AWS X-Ray and how does it help with Lambda troubleshooting?**

👉 **AWS X-Ray** is a tracing service that helps you understand the path of a request across services.

It shows where latency and errors happen.

### 🌳 Quick Recall (Tree)

```text
AWS X-Ray
│
├─ Traces requests
│
├─ Shows service path
│
├─ Finds latency bottlenecks
│
└─ Helps debug errors
```

**Short Answer**

X-Ray is useful when Lambda interacts with services like API Gateway, DynamoDB, SQS, or RDS and you need end-to-end visibility.

---

### **6️⃣2️⃣ How can you set up alerts for Lambda function errors or performance issues?**

👉 Use **CloudWatch Alarms** on Lambda metrics.

### 🌳 Quick Recall (Tree)

```text
Lambda Alerts
│
├─ Create CloudWatch Alarm
│
├─ Monitor metrics
│   ├─ Errors
│   ├─ Duration
│   ├─ Throttles
│   └─ ConcurrentExecutions
│
└─ Send notification
    └─ SNS / email / chat / incident tool
```

**Short Answer**

Create alarms on metrics like **Errors**, **Duration**, **Throttles**, and **IteratorAge**. Send notifications through **SNS** to email, Slack integrations, or incident management tools.

---

## **SECURITY & COMPLIANCE**

### **6️⃣3️⃣ How do you ensure data processed by Lambda is secure and meets compliance requirements?**

👉 Secure Lambda data by protecting it **in transit**, **at rest**, and through **strict access control**.

### 🌳 Quick Recall (Tree)

```text
Secure Lambda Data
│
├─ Encrypt in transit
│   └─ HTTPS / TLS
│
├─ Encrypt at rest
│   └─ KMS
│
├─ Least privilege access
│   └─ IAM roles and policies
│
├─ Use secure secret storage
│   └─ Secrets Manager / Parameter Store
│
└─ Audit and monitor
    └─ CloudTrail / CloudWatch
```

**Short Answer**

Use **IAM least privilege**, **KMS encryption**, **Secrets Manager**, **CloudTrail**, and **CloudWatch**. For compliance, also follow data classification, logging, retention, and access review requirements.

---

### **6️⃣4️⃣ What is the difference between an Execution Role and a Resource-Based Policy in Lambda?**

👉 They control different directions of access.

### 🌳 Quick Recall (Tree)

```text
Execution Role vs Resource Policy
│
├─ Execution Role
│   ├─ Permissions Lambda uses
│   └─ Accesses other AWS services
│
└─ Resource-Based Policy
    ├─ Permissions others use
    └─ Invokes Lambda function
```

**Short Answer**

- **Execution Role**: what the Lambda function is allowed to do
- **Resource-Based Policy**: who or what is allowed to invoke the Lambda function

---

### **6️⃣5️⃣ How would you apply the principle of least privilege to Lambda functions?**

👉 Give the function only the permissions it actually needs.

### 🌳 Quick Recall (Tree)

```text
Least Privilege
│
├─ Allow only required actions
│
├─ Limit required resources
│
├─ Avoid wildcard permissions
│
└─ Review and reduce regularly
```

**Short Answer**

Instead of broad permissions like `s3:*` or `dynamodb:*`, allow only specific actions such as `s3:GetObject` on a specific bucket or `dynamodb:PutItem` on a specific table.

---

### **6️⃣6️⃣ How can you encrypt Lambda environment variables?**

👉 Lambda environment variables are encrypted at rest by default.

You can also use your own **AWS KMS customer managed key** for more control.

### 🌳 Quick Recall (Tree)

```text
Environment Variable Encryption
│
├─ Default
│   └─ Encrypted at rest
│
├─ Optional
│   └─ Customer managed KMS key
│
└─ Best practice
    └─ Use Secrets Manager for secrets
```

**Short Answer**

Lambda already encrypts environment variables, but for stronger control and auditing, use a **customer managed KMS key**. For sensitive secrets like passwords or API keys, prefer **AWS Secrets Manager**.

---

### **6️⃣7️⃣ How can you restrict which services can invoke a Lambda function?**

👉 Use a **resource-based policy** on the Lambda function.

You can allow only specific services, accounts, or source ARNs to invoke it.

### 🌳 Quick Recall (Tree)

```text
Restrict Invocation
│
├─ Use resource-based policy
│
├─ Allow specific service
│
├─ Restrict by SourceArn
│
└─ Restrict by account or alias
```

**Short Answer**

For example, you can allow only a specific **S3 bucket**, **SNS topic**, or **API Gateway** ARN to invoke the function.

---

### **6️⃣8️⃣ What security considerations are there for Lambda functions in a VPC?**

👉 A VPC improves private access, but it also adds networking and security design responsibilities.

### 🌳 Quick Recall (Tree)

```text
Lambda in VPC Security
│
├─ Use private subnets when needed
│
├─ Restrict with security groups
│
├─ Control outbound internet access
│
├─ Use least privilege IAM
│
└─ Monitor network activity
    └─ VPC Flow Logs / GuardDuty
```

**Short Answer**

Key points:

- use only the subnets and security groups needed
- avoid unnecessary internet exposure
- control access to private resources like RDS
- monitor network traffic and suspicious activity

---

### **6️⃣9️⃣ How do Lambda Extensions enhance security monitoring?**

👉 Lambda Extensions can send logs, metrics, traces, and security telemetry to monitoring or security tools.

They help improve visibility without changing much application code.

### 🌳 Quick Recall (Tree)

```text
Lambda Extensions for Security
│
├─ Collect telemetry
│
├─ Forward logs and traces
│
├─ Integrate security tools
│
└─ Improve visibility
    └─ Threat detection and auditing
```

**Short Answer**

Extensions are often used with observability and security products to capture near real-time telemetry. They can support tools like **CloudWatch Lambda Insights**, partner security agents, and other compliance monitoring solutions.

---

## **OPTIMIZATION & BEST PRACTICES**

### **7️⃣0️⃣ How would you optimize a Lambda function if cold starts are impacting performance?**

👉 If cold starts are hurting performance, reduce initialization overhead and keep environments ready when needed.

### 🌳 Quick Recall (Tree)

```text
Cold Start Optimization
│
├─ Use Provisioned Concurrency
│
├─ Keep package small
│
├─ Reduce heavy initialization
│
├─ Choose efficient runtime
│
└─ Use SnapStart
    └─ For supported Java runtimes
```

**Short Answer**

Best fixes:

- use **Provisioned Concurrency** for user-facing low-latency workloads
- reduce dependency size
- move expensive setup out of the hot path
- initialize only what is required
- use **SnapStart** for supported Java functions

---

### **7️⃣1️⃣ How can you determine if you've under-provisioned or over-provisioned memory for a Lambda?**

👉 Check Lambda memory usage and execution time in **CloudWatch**.

### 🌳 Quick Recall (Tree)

```text
Memory Right-Sizing
│
├─ Check Max Memory Used
│
├─ Check Duration
│
├─ Compare performance vs cost
│
└─ Tune memory accordingly
```

**Short Answer**

- if **Max Memory Used** is close to the configured limit, memory may be too low
- if memory usage is low and cost is high, memory may be too high
- test different memory sizes and compare duration, cost, and stability

---

### **7️⃣2️⃣ What is AWS Lambda Power Tuning and how does it help with optimization?**

👉 **AWS Lambda Power Tuning** is an AWS-supported open-source tool that tests a function with multiple memory settings.

It helps you find the best balance between **speed** and **cost**.

### 🌳 Quick Recall (Tree)

```text
Lambda Power Tuning
│
├─ Test many memory sizes
│
├─ Measure cost and duration
│
├─ Compare results
│
└─ Choose best setting
```

**Short Answer**

Instead of guessing memory size, Power Tuning shows which memory configuration gives the best performance-cost tradeoff.

---

### **7️⃣3️⃣ What are Lambda Layers and what benefits do they provide?**

👉 **Lambda Layers** let you package shared libraries, dependencies, or common code separately from the function code.

### 🌳 Quick Recall (Tree)

```text
Lambda Layers
│
├─ Share common code
│
├─ Reuse dependencies
│
├─ Reduce duplicate packaging
│
└─ Improve maintainability
```

**Short Answer**

Layers are useful when many Lambda functions use the same libraries or utilities. They improve reuse, but too many or very large layers can increase complexity.

---

### **7️⃣4️⃣ What is the Init phase vs Handler execution in Lambda's lifecycle?**

👉 Lambda execution has separate phases.

### 🌳 Quick Recall (Tree)

```text
Lambda Lifecycle
│
├─ Init phase
│   ├─ Start runtime
│   ├─ Load layers
│   ├─ Run extensions
│   └─ Run code outside handler
│
└─ Handler execution
    └─ Runs on each invocation
```

**Short Answer**

- **Init phase**: setup work happens here, including runtime startup and code outside the handler
- **Handler execution**: the actual request-processing code runs here

Heavy work in `Init` can increase cold start time.

---

### **7️⃣5️⃣ How would you optimize a Lambda function for cost efficiency?**

👉 Optimize both invocation cost and execution duration.

### 🌳 Quick Recall (Tree)

```text
Cost Optimization
│
├─ Right-size memory
│
├─ Reduce execution time
│
├─ Avoid unnecessary invocations
│
├─ Batch records when possible
│
└─ Use efficient architecture
    └─ ARM / Graviton2
```

**Short Answer**

Use the smallest memory that still performs well, reduce runtime duration, batch messages when possible, and avoid unnecessary retries or repeated function calls.

---

### **7️⃣6️⃣ What are the key best practices for Lambda functions across cost, performance, and security?**

👉 Good Lambda design balances performance, cost, reliability, and security.

### 🌳 Quick Recall (Tree)

```text
Lambda Best Practices
│
├─ Keep functions small and focused
├─ Use least privilege IAM
├─ Reuse connections safely
├─ Monitor logs and metrics
├─ Keep packages small
├─ Make functions idempotent
└─ Tune memory and concurrency
```

**Short Answer**

Main best practices:

- write small single-purpose functions
- use **least privilege**
- keep packages lightweight
- monitor with **CloudWatch**
- design for retries and idempotency
- optimize memory, timeout, and concurrency settings

---

### **7️⃣7️⃣ How does using Graviton2 or ARM architecture affect Lambda performance and cost?**

👉 Running Lambda on **ARM64 / Graviton2** can improve price-performance for supported workloads.

### 🌳 Quick Recall (Tree)

```text
Graviton2 / ARM
│
├─ Lower cost
│
├─ Good price-performance
│
├─ Requires compatible dependencies
│
└─ Best when
    └─ App supports ARM64
```

**Short Answer**

ARM64 functions often cost less and can perform very well, but your libraries and binaries must support ARM architecture.

---

### **7️⃣8️⃣ What is the benefit of keeping Lambda deployment packages small?**

👉 Small packages improve deployment speed and can reduce cold start overhead.

### 🌳 Quick Recall (Tree)

```text
Small Deployment Package
│
├─ Faster uploads
│
├─ Faster deployments
│
├─ Less code to load
│
└─ Better cold start performance
```

**Short Answer**

Smaller packages are easier to manage, faster to deploy, and usually start faster because Lambda has less code and fewer dependencies to load.

---

## **DEPLOYMENT & DEVOPS**

### **7️⃣9️⃣ What is a deployment package in AWS Lambda?**

👉 A **deployment package** is the bundle that contains your Lambda function code and its dependencies.

### 🌳 Quick Recall (Tree)

```text
Deployment Package
│
├─ Function code
├─ Dependencies
├─ Config-related files
└─ Uploaded to Lambda
```

**Short Answer**

Lambda supports two main deployment package types:

- **.zip file archive**
- **container image**

---

### **8️⃣0️⃣ What are the different ways to package and deploy a Lambda function?**

👉 You can package and deploy Lambda in multiple ways depending on the project size and workflow.

### 🌳 Quick Recall (Tree)

```text
Lambda Deployment Options
│
├─ Zip package
├─ Container image
├─ AWS Console
├─ AWS CLI / SDK
├─ SAM / CloudFormation
└─ Terraform / CI-CD pipeline
```

**Short Answer**

Common ways:

- upload a **zip package**
- build and push a **container image**
- deploy using **AWS Console**
- deploy using **AWS CLI**
- deploy with **AWS SAM**, **CloudFormation**, or **Terraform**
- automate with **CI/CD pipelines**

---

### **8️⃣1️⃣ What is AWS SAM (Serverless Application Model) and what are its benefits?**

👉 **AWS SAM** is an Infrastructure as Code framework built for serverless applications.

It simplifies defining and deploying resources like Lambda, API Gateway, and DynamoDB.

### 🌳 Quick Recall (Tree)

```text
AWS SAM
│
├─ Serverless IaC framework
├─ Built on CloudFormation
├─ Simple syntax
├─ Local testing support
└─ Easier deployment
```

**Short Answer**

Benefits of SAM:

- simpler templates for serverless apps
- local testing with **SAM CLI**
- easier packaging and deployment
- good fit for Lambda-focused projects

---

### **8️⃣2️⃣ How does SAM differ from plain CloudFormation for Lambda deployments?**

👉 SAM is built on top of CloudFormation, but it is easier for serverless use cases.

### 🌳 Quick Recall (Tree)

```text
SAM vs CloudFormation
│
├─ SAM
│   ├─ Shorter syntax
│   ├─ Serverless-focused
│   └─ Local testing support
│
└─ CloudFormation
    ├─ More general purpose
    ├─ More verbose
    └─ Full AWS resource coverage
```

**Short Answer**

Use **SAM** when your app is mainly serverless and you want faster development. Use plain **CloudFormation** when you need broader infrastructure control and more detailed resource definitions.

---

### **8️⃣3️⃣ What are Lambda Extensions and what are their use cases?**

👉 **Lambda Extensions** are components that run alongside your function to add extra capabilities.

### 🌳 Quick Recall (Tree)

```text
Lambda Extensions
│
├─ Run with the function
├─ Add extra features
├─ Collect logs / metrics / traces
└─ Integrate external tools
```

**Short Answer**

Common use cases:

- observability and monitoring
- security agents
- log forwarding
- configuration or secrets integration

---

### **8️⃣4️⃣ How can you version and alias Lambda functions?**

👉 Publish a **version** of the function, then create an **alias** that points to that version.

### 🌳 Quick Recall (Tree)

```text
Versions and Aliases
│
├─ Publish version
├─ Create alias
├─ Alias points to version
└─ Update alias during deployment
```

**Short Answer**

- **Version** = immutable snapshot of the function
- **Alias** = friendly pointer like `dev`, `test`, or `prod`

Aliases help with safe deployment and traffic shifting.

---

### **8️⃣5️⃣ What is the benefit of using environment variables in Lambda?**

👉 Environment variables let you keep configuration separate from code.

### 🌳 Quick Recall (Tree)

```text
Environment Variables
│
├─ Store configuration
├─ Avoid hardcoding values
├─ Support multiple environments
└─ Easy to update settings
```

**Short Answer**

They are useful for values like database endpoints, feature flags, API URLs, and environment-specific settings.

---

### **8️⃣6️⃣ How can you test Lambda functions locally before deployment?**

👉 You can test Lambda locally using the **AWS SAM CLI**.

### 🌳 Quick Recall (Tree)

```text
Local Testing
│
├─ Use SAM CLI
├─ Invoke function locally
├─ Pass sample event
└─ Debug before deployment
```

**Short Answer**

Common local testing options:

- `sam local invoke`
- `sam local start-api`
- unit tests with mocked AWS services
- local integration testing in CI before deployment

---

## **SCENARIO-BASED QUESTIONS**

### **8️⃣7️⃣ Users report latency for an API Gateway endpoint integrated with Lambda. How would you troubleshoot?**

👉 Start by checking where the delay is happening: API Gateway, Lambda cold start, function code, or downstream services.

### 🌳 Quick Recall (Tree)

```text
API Gateway + Lambda Latency
│
├─ Check CloudWatch metrics
│
├─ Check Lambda duration
│
├─ Check cold starts
│
├─ Trace with X-Ray
│
└─ Check downstream calls
    └─ DB / API / VPC network
```

**Short Answer**

Main steps:

- check **Duration**, **Errors**, and **Throttles**
- check if cold starts are causing delay
- use **X-Ray** to trace API Gateway to Lambda to downstream services
- check VPC networking, database calls, and external APIs
- review memory size, timeout, and package size

---

### **8️⃣8️⃣ Your application experiences unpredictable traffic spikes. How would you ensure Lambda can handle it?**

👉 Design for burst traffic and monitor concurrency.

### 🌳 Quick Recall (Tree)

```text
Traffic Spikes
│
├─ Monitor concurrency
│
├─ Use reserved concurrency if needed
│
├─ Use provisioned concurrency for critical APIs
│
├─ Decouple with SQS
│
└─ Request quota increase if needed
```

**Short Answer**

Use **SQS** or another buffer to absorb spikes, monitor **ConcurrentExecutions**, configure **Reserved Concurrency** for critical functions, and use **Provisioned Concurrency** when low latency is required.

---

### **8️⃣9️⃣ You need to process large files (>1GB) with Lambda. What approach would you take?**

👉 For files larger than 1 GB, avoid doing the entire workload in one Lambda execution.

### 🌳 Quick Recall (Tree)

```text
Large File Processing
│
├─ S3 stores file
│
├─ Lambda triggers workflow
│
├─ Break file into parts
│
└─ Use better compute for heavy work
    ├─ Step Functions
    ├─ ECS / Fargate
    └─ AWS Batch
```

**Short Answer**

Use Lambda mainly as the trigger or coordinator. For heavy processing, use **Step Functions**, **ECS/Fargate**, or **AWS Batch**. If possible, split the file into chunks and process them in parallel.

---

### **9️⃣0️⃣ How would you design a serverless image processing pipeline using Lambda?**

👉 Use **S3** as the upload source and Lambda for image transformation.

### 🌳 Quick Recall (Tree)

```text
Image Processing Pipeline
│
├─ User uploads image to S3
│
├─ S3 triggers Lambda
│
├─ Lambda resizes / compresses image
│
└─ Output saved to another bucket
```

**Example**

```text
Upload image
     ↓
S3 event
     ↓
Lambda resizes image
     ↓
Store processed image
```

---

### **9️⃣1️⃣ You have a Lambda that needs to access both public internet and private VPC resources. How to configure?**

👉 Attach the Lambda function to **private subnets** in your VPC, and provide internet access through a **NAT Gateway**.

### 🌳 Quick Recall (Tree)

```text
VPC + Internet Access
│
├─ Lambda in private subnet
│
├─ Access private resources
│   └─ RDS / internal services
│
└─ Internet access
    └─ Through NAT Gateway
```

**Important Note**

Connecting Lambda to a public subnet does **not** directly give it internet access. For outbound internet from a VPC-attached Lambda, private subnets with a **NAT Gateway** are the common design.

---

### **9️⃣2️⃣ How would you migrate a monolithic application to serverless using Lambda?**

👉 Break the monolith into smaller functions based on business capability.

### 🌳 Quick Recall (Tree)

```text
Monolith to Serverless
│
├─ Identify modules
│
├─ Split into small services
│
├─ Move APIs to API Gateway + Lambda
│
├─ Move async tasks to SQS / EventBridge
│
└─ Externalize state
    └─ DynamoDB / RDS / S3
```

**Short Answer**

Migrate gradually. Start with low-risk modules, separate synchronous and asynchronous parts, move shared state to managed data stores, and avoid rewriting everything at once.

---

### **9️⃣3️⃣ What metrics would you monitor to ensure your Lambda-based application is healthy?**

👉 Focus on performance, reliability, and scaling metrics.

### 🌳 Quick Recall (Tree)

```text
Health Metrics
│
├─ Errors
├─ Duration
├─ Throttles
├─ Invocations
├─ ConcurrentExecutions
└─ IteratorAge
```

**Short Answer**

The main metrics are **Errors**, **Duration**, **Throttles**, **Invocations**, and **ConcurrentExecutions**. For stream sources, also monitor **IteratorAge**. With Lambda Insights, monitor memory, CPU, and cold starts too.

---

### **9️⃣4️⃣ How would you handle secrets (API keys, passwords) in Lambda functions?**

👉 Do not hardcode secrets inside the code or deployment package.

### 🌳 Quick Recall (Tree)

```text
Handling Secrets
│
├─ Store in Secrets Manager
│
├─ Encrypt with KMS
│
├─ Retrieve at runtime
│
└─ Control access with IAM
```

**Short Answer**

Use **AWS Secrets Manager** or **SSM Parameter Store**, encrypt secrets with **KMS**, restrict access through IAM, and rotate secrets when possible.

---

### **9️⃣5️⃣ You need to process real-time streaming data. Would you choose Kinesis + Lambda or another approach?**

👉 It depends on the workload.

### 🌳 Quick Recall (Tree)

```text
Real-Time Streaming Choice
│
├─ Kinesis + Lambda
│   ├─ Good for serverless stream processing
│   ├─ Ordered per shard
│   └─ Good for event-driven pipelines
│
└─ Choose another option when
    ├─ Processing is very heavy
    ├─ Needs long-running compute
    └─ Needs advanced stream analytics
```

**Short Answer**

Choose **Kinesis + Lambda** when you want real-time event processing with serverless scaling and simple operations. Choose something else like **Kinesis Data Analytics**, **Flink**, **ECS**, or **Kafka consumers** when you need more complex stateful processing or heavier compute.

---

## **ADVANCED CONCEPTS**

### **9️⃣6️⃣ What is Lambda@Edge and how does it differ from regular Lambda?**

👉 **Lambda@Edge** runs code closer to users at CloudFront edge locations.

Regular Lambda runs in AWS Regions for general serverless workloads.

### 🌳 Quick Recall (Tree)

```text
Lambda@Edge vs Lambda
│
├─ Lambda@Edge
│   ├─ Runs with CloudFront
│   ├─ Closer to users
│   └─ Used for CDN request/response logic
│
└─ Regular Lambda
    ├─ Runs in AWS Region
    ├─ General-purpose compute
    └─ Used for APIs, events, automation
```

**Short Answer**

Use **Lambda@Edge** for content customization, redirects, header manipulation, and edge logic. Use regular **Lambda** for backend processing and normal event-driven applications.

---

### **9️⃣7️⃣ How does Lambda pricing work?**

👉 Lambda pricing is mainly based on:

- **number of requests**
- **execution duration**
- **memory allocated**

### 🌳 Quick Recall (Tree)

```text
Lambda Pricing
│
├─ Request charge
│
├─ Duration charge
│   └─ Billed in milliseconds
│
├─ Memory affects compute cost
│
└─ Extra charges
    └─ Provisioned Concurrency / streaming / other features
```

**Short Answer**

You pay per request and for the time your function runs. Duration is billed in **1 ms increments**, and more memory means a higher compute cost.

---

### **9️⃣8️⃣ Explain Lambda's pricing calculation with an example.**

👉 Example:

If your Lambda runs **1 million times**, uses **1 GB memory**, and each run takes **200 ms**:

### 🌳 Quick Recall (Tree)

```text
Pricing Example
│
├─ Requests
│   └─ 1 million
│
├─ Duration per request
│   └─ 200 ms
│
├─ Memory
│   └─ 1 GB
│
└─ Cost
    └─ Request charge + GB-seconds charge
```

**Short Answer**

The total cost is:

- request cost for 1 million invocations
- compute cost based on `1 GB × 0.2 seconds × 1,000,000`

That equals **200,000 GB-seconds** of compute, plus request charges. Exact price depends on the AWS Region and architecture.

---

### **9️⃣9️⃣ What are Lambda container images and when would you use them?**

👉 Lambda container images let you package your function as a **Docker-compatible container image** instead of a zip file.

### 🌳 Quick Recall (Tree)

```text
Lambda Container Images
│
├─ Package as container image
│
├─ Store in ECR
│
├─ Good for large dependencies
│
└─ Useful when
    └─ Need custom runtime or tooling
```

**Short Answer**

Use container images when the app has large dependencies, custom binaries, or a build process that fits containers better than zip packaging.

---

### **1️⃣0️⃣0️⃣ How does Lambda integrate with AWS Fargate, and when would you choose one over the other?**

👉 Lambda and Fargate can work together in the same architecture, but they solve different problems.

### 🌳 Quick Recall (Tree)

```text
Lambda vs Fargate
│
├─ Lambda
│   ├─ Event-driven
│   ├─ Short-lived tasks
│   └─ Serverless functions
│
└─ Fargate
    ├─ Container workloads
    ├─ Longer-running tasks
    └─ More control over runtime
```

**Short Answer**

Use **Lambda** for short event-driven functions. Use **Fargate** when you need containers, longer-running processes, or more runtime flexibility. A common pattern is Lambda triggering or coordinating Fargate tasks.

---

### **1️⃣0️⃣1️⃣ What is the maximum number of environment variables and their size limit?**

👉 AWS documents the important hard limit as the **total combined size** of all environment variables.

### 🌳 Quick Recall (Tree)

```text
Environment Variable Limits
│
├─ Total size limit
│   └─ 4 KB combined
│
├─ Key rules
│   ├─ Start with letter
│   └─ Use letters, numbers, underscore
│
└─ Main concern
    └─ Total size, not count
```

**Short Answer**

The key limit is **4 KB total** for all environment variables together. AWS documentation emphasizes total size rather than a separate fixed maximum count.

---

### **1️⃣0️⃣2️⃣ How can you run Lambda functions in a private subnet without NAT Gateway?**

👉 You can run Lambda in private subnets without a NAT Gateway if the function only needs private resources or AWS services reachable through **VPC endpoints**.

### 🌳 Quick Recall (Tree)

```text
Private Subnet Without NAT
│
├─ Works for private resources
│
├─ Use VPC endpoints
│   └─ S3 / DynamoDB / other AWS services
│
└─ No NAT means
    └─ No general internet access
```

**Short Answer**

If Lambda only needs to talk to resources like **RDS**, **ElastiCache**, or AWS services through **interface/gateway endpoints**, NAT is not required. NAT is needed only for general outbound internet access.

---

### **1️⃣0️⃣3️⃣ What are the considerations for using Lambda with Aurora Serverless?**

👉 The main considerations are connection handling, latency, and access pattern.

### 🌳 Quick Recall (Tree)

```text
Lambda with Aurora Serverless
│
├─ Manage DB connections carefully
│
├─ Consider RDS Proxy or Data API
│
├─ Watch cold start / DB startup latency
│
└─ Secure access
    └─ IAM / Secrets Manager / VPC
```

**Short Answer**

For Aurora-based workloads:

- avoid too many direct connections
- consider **RDS Proxy**
- for supported Aurora setups, consider the **Data API**
- store credentials in **Secrets Manager**
- plan for latency during scale-up or resume events

---

### **1️⃣0️⃣4️⃣ How does Lambda handle CPU allocation based on memory configuration?**

👉 Lambda allocates CPU power in proportion to the amount of memory you configure.

### 🌳 Quick Recall (Tree)

```text
CPU and Memory
│
├─ More memory
│   └─ More CPU
│
├─ Better performance
│   └─ For CPU-bound workloads
│
└─ Key reference
    └─ Around 1769 MB ≈ 1 vCPU
```

**Short Answer**

Memory is the main performance lever in Lambda. When you increase memory, Lambda also gives more CPU. AWS notes that around **1,769 MB** gives the equivalent of **1 vCPU**.

---

## **BEHAVIORAL & ARCHITECTURE THINKING**

### **1️⃣0️⃣5️⃣ When would you NOT use Lambda?**

👉 Lambda is not the best choice for every workload.

### 🌳 Quick Recall (Tree)

```text
When Not to Use Lambda
│
├─ Long-running workloads
│   └─ Over 15 minutes
│
├─ Heavy compute jobs
│
├─ Stateful applications
│
├─ Need full OS control
│
└─ Large always-on services
```

**Short Answer**

Avoid Lambda for long-running processes, very heavy CPU or memory workloads, stateful systems, or applications that need full control over the operating system. In those cases, **ECS**, **Fargate**, **EC2**, or **EKS** may be better.

---

### **1️⃣0️⃣6️⃣ How would you explain Lambda to a non-technical stakeholder?**

👉 AWS Lambda is a service that runs business logic only when it is needed, without keeping servers running all the time.

### 🌳 Quick Recall (Tree)

```text
Explain Lambda Simply
│
├─ No server management
├─ Runs when needed
├─ Scales automatically
└─ Pay only when used
```

**Short Answer**

I would say: "Lambda lets us run small pieces of application logic automatically. AWS manages the servers, and we only pay when the code actually runs."

---

### **1️⃣0️⃣7️⃣ What challenges have you faced with Lambda in production, and how did you solve them?**

👉 This is a practical interview question, so answer with real production patterns.

### 🌳 Quick Recall (Tree)

```text
Lambda Production Challenges
│
├─ Cold starts
│   └─ Use Provisioned Concurrency
│
├─ DB connection scaling
│   └─ Use RDS Proxy
│
├─ Duplicate events
│   └─ Use idempotency
│
└─ Concurrency spikes
    └─ Use SQS buffering
```

**Short Answer**

A good interview answer could be:

"Common Lambda production challenges include cold starts, database connection limits, duplicate event processing, and concurrency spikes. I usually solve them with Provisioned Concurrency, RDS Proxy, idempotent design, and queue-based buffering like SQS."

---

### **1️⃣0️⃣8️⃣ How do you stay updated with Lambda's constantly evolving service limits and features?**

👉 Use official AWS sources regularly.

### 🌳 Quick Recall (Tree)

```text
Stay Updated
│
├─ AWS documentation
├─ AWS What's New
├─ AWS blogs
├─ Release notes
└─ Hands-on testing
```

**Short Answer**

I stay updated by following **AWS documentation**, **AWS What's New**, AWS blogs, release notes, and by testing new features in a sandbox environment before using them in production.

---

### **1️⃣0️⃣9️⃣ What factors would you consider when deciding between Lambda and containers?**

👉 Choose based on workload behavior, control needs, and operating model.

### 🌳 Quick Recall (Tree)

```text
Lambda vs Containers Decision
│
├─ Lambda
│   ├─ Event-driven
│   ├─ Short tasks
│   ├─ Fast scaling
│   └─ Less ops work
│
└─ Containers
    ├─ Long-running apps
    ├─ More runtime control
    ├─ Custom environment
    └─ Better for always-on services
```

**Short Answer**

I would compare:

- execution time
- traffic pattern
- scaling behavior
- dependency/runtime control
- cost model
- operational complexity

If the workload is short, event-driven, and bursty, Lambda is often better. If it is long-running or needs more control, containers are usually better.

---

### **1️⃣1️⃣0️⃣ How would you design a cost-effective serverless application with Lambda?**

👉 A cost-effective design uses Lambda only where serverless is the best fit.

### 🌳 Quick Recall (Tree)

```text
Cost-Effective Serverless Design
│
├─ Use event-driven architecture
├─ Right-size memory
├─ Batch where possible
├─ Avoid unnecessary invocations
├─ Use managed services
└─ Monitor and optimize continuously
```

**Short Answer**

I would design it with **event-driven triggers**, **managed services** like S3, SQS, DynamoDB, and EventBridge, and tune Lambda memory, timeout, and concurrency carefully. I would also reduce duplicate invocations, batch records when possible, and monitor cost with CloudWatch and AWS Cost tools.

---

## **FINAL QUICK RECALL**

```text
AWS Lambda
│
├─ Serverless compute service
├─ Runs on events
├─ No server management
├─ Auto scales
├─ Pay per use
├─ Best for short event-driven workloads
└─ Integrates with many AWS services
```

## **INTERVIEW PREPARATION TIPS**

- revise the tree blocks first before reading full answers
- remember limits like timeout, memory, layers, and package size
- practice explaining Lambda in both technical and simple business language
- for scenario questions, answer step by step
- mention trade-offs when comparing Lambda with EC2, Fargate, or containers

---

## **QUESTION COVERAGE**

| Area | Coverage |
| --- | --- |
| Fundamentals | Lambda basics and serverless concepts |
| Limits | Time, memory, package, layers, storage |
| Invocation | Sync, async, poll-based, triggers |
| Scaling | Concurrency, retries, cold starts |
| Architecture | VPC, RDS, Step Functions, SNS fan-out |
| Security | IAM, KMS, secrets, VPC security |
| DevOps | Packaging, SAM, versions, aliases, local testing |
| Scenarios | Troubleshooting and design questions |

**Total Questions Covered:** `110`

---

## **CONTRIBUTING**

Suggestions and improvements are welcome.

You can contribute by:

- improving explanations
- adding new AWS Lambda interview questions
- updating answers when AWS features or limits change
- refining formatting for better readability
