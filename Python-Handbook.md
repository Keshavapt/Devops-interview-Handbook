# Python Interview Handbook for DevOps Engineers

> **Target Audience:** DevOps Engineers (3–8 Years Experience)
> **Role:** DevOps / Platform Engineer / SRE
> **Interview Weightage:** ⭐⭐⭐⭐⭐

## Table of Contents

- [1. Python for DevOps Overview](#1-python-for-devops-overview)

## 1. Python for DevOps Overview

### Why Python in DevOps?

| Feature | Benefit for DevOps |
| ------- | ------------------ |
| Readable syntax | Easy to write and maintain automation scripts |
| Rich ecosystem | Libraries for cloud (boto3), K8s (client-go), APIs (requests) |

## 2. Python Fundamentals for DevOps

### Core Concepts DevOps Engineers Should Know

| Concept | Description | DevOps Example |
| ------- | ----------- | -------------- |
| Variables | Named storage for values | `region = "us-east-1"` |
| Data Types | str, int, float, bool, list, dict, tuple, set | `tags = {"env": "prod", "team": "devops"}` |
| Loops | Iterate over collections | `for instance in instances:` |
| Conditionals | if/elif/else logic | `if cpu > 80: send_alert()` |
| Functions | Reusable code blocks | `def get_ec2_instances():` |
| Classes & Objects | Object-oriented programming | `class EC2Manager:` |
| Exception Handling | try/except/finally blocks | Handle API failures gracefully |
| File I/O | Read/write files | Parse log files, write reports |
| Environment Variables | `os.environ` | Read AWS credentials, config |
| Modules & Packages | `import`, `from ... import` | `import boto3`, `import requests` |

## 3. Essential Python Libraries for DevOps

### Core Libraries

| Library | Purpose | Common Use Case |
| ------- | ------- | --------------- |
| `os` | Operating system interactions | Environment variables, file paths |
| `sys` | Command-line arguments, exit codes | Parse script arguments, exit with codes |
| `subprocess` | Execute shell commands | Run kubectl, docker, terraform from Python |
| `json` | JSON parsing | Parse API responses, Terraform outputs |
| `yaml` | YAML parsing (PyYAML) | Read K8s manifests, CI/CD configs |
| `requests` | HTTP/REST API calls | Call GitLab, Jenkins, AWS APIs |
| `logging` | Application logging | Structured logs for automation scripts |
| `pathlib` | Object-oriented filesystem paths | File operations, directory traversal |
| `time` / `datetime` | Time operations | Timestamps, scheduling, retry logic |
| `configparser` | INI file parsing | Read configuration files |
| `csv` | CSV file processing | Generate reports, inventory lists |
| `argparse` | Command-line argument parsing | Build CLI tools with arguments |

### Cloud & Infrastructure Libraries

| Library | Purpose | Common Use Case |
| ------- | ------- | --------------- |
| `boto3` | AWS SDK for Python | EC2, S3, IAM, RDS, CloudWatch operations |
| `kubernetes` | Official K8s Python client | Manage pods, deployments, services |
| `docker` | Docker SDK for Python | Build images, manage containers |
| `paramiko` | SSH2 protocol | Remote server management |
| `ansible-runner` | Ansible automation | Run Ansible playbooks from Python |

### Virtual Environments

```bash
python -m venv venv
source venv/bin/activate
pip install boto3 requests pyyaml
pip freeze > requirements.txt

## 4. Automation Patterns & Use Cases

### Pattern 1: Script with Subprocess

```python
import subprocess
import sys

def run_kubectl(command):
    try:
        result = subprocess.run(
            command,
            shell=True,
            capture_output=True,
            text=True,
            check=True
        )
        return result.stdout.strip()
    except subprocess.CalledProcessError as e:
        print(f"Command failed: {e.stderr}", file=sys.stderr)
        sys.exit(1)

# Usage
pods = run_kubectl("kubectl get pods -n production")
print(pods)
```

### Pattern 2: API Call with Retry Logic

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

def create_session_with_retries():
    session = requests.Session()

## 5. AWS Automation with Boto3

### Boto3 Basics

```python
import boto3
from botocore.exceptions import ClientError, NoCredentialsError

ec2_client = boto3.client("ec2", region_name="us-east-1")
ec2_resource = boto3.resource("ec2", region_name="us-east-1")
s3_client = boto3.client("s3")
iam_client = boto3.client("iam")

session = boto3.Session(profile_name="devops", region_name="eu-west-1")
ec2 = session.client("ec2")
```

### EC2 Operations

```python
def list_ec2_instances():
    try:
        response = ec2_client.describe_instances()
        instances = []
        for reservation in response["Reservations"]:
            for instance in reservation["Instances"]:
                instances.append({
                    "InstanceId": instance["InstanceId"],
                    "State": instance["State"]["Name"],
                    "InstanceType": instance["InstanceType"],
                    "LaunchTime": str(instance["LaunchTime"]),
                    "PrivateIp": instance.get("PrivateIpAddress", "N/A"),
                })
        return instances
    except ClientError as e:
        print(f"AWS Error: {e.response['Error']['Message']}")
        return []
```

### S3 Operations

```python
def list_s3_buckets():
    try:
        response = s3_client.list_buckets()
        return [bucket["Name"] for bucket in response["Buckets"]]
    except ClientError as e:
        print(f"Error: {e.response['Error']['Message']}")
        return []

def upload_file_to_s3(file_path, bucket, object_key):
    try:
        s3_client.upload_file(file_path, bucket, object_key)
        print(f"Uploaded {file_path} to s3://{bucket}/{object_key}")
    except FileNotFoundError:
        print(f"File not found: {file_path}")
    except NoCredentialsError:
        print("AWS credentials not available")
    except ClientError as e:
        print(f"Error: {e.response['Error']['Message']}")
```

### IAM Operations

```python
def list_iam_users():
    try:
        paginator = iam_client.get_paginator("list_users")
        users = []
        for page in paginator.paginate():
            for user in page["Users"]:
                users.append({

## 6. Kubernetes Automation with Python

### Using the Official Kubernetes Python Client

```python
from kubernetes import client, config
from kubernetes.client.rest import ApiException

config.load_kube_config()

v1 = client.CoreV1Api()
apps_v1 = client.AppsV1Api()

def list_pods(namespace="default"):
    try:
        pods = v1.list_namespaced_pod(namespace=namespace)
        pod_list = []
        for pod in pods.items:
            pod_list.append({
                "name": pod.metadata.name,
                "status": pod.status.phase,
                "node": pod.spec.node_name,
                "ip": pod.status.pod_ip,
            })
        return pod_list
    except ApiException as e:
        print(f"K8s API Error: {e}")
        return []

def get_pod_logs(pod_name, namespace="default", tail_lines=50):
    try:
        logs = v1.read_namespaced_pod_log(
            name=pod_name,
            namespace=namespace,
            tail_lines=tail_lines
        )
        return logs
    except ApiException as e:
        print(f"Error getting logs: {e}")
        return ""

def scale_deployment(deployment_name, namespace, replicas):
    try:
        deployment = apps_v1.read_namespaced_deployment(
            name=deployment_name,
            namespace=namespace
        )
        deployment.spec.replicas = replicas
        apps_v1.patch_namespaced_deployment(
            name=deployment_name,
            namespace=namespace,
            body=deployment
        )
        print(f"Scaled {deployment_name} to {replicas} replicas")
    except ApiException as e:
        print(f"Error scaling deployment: {e}")
```

---

## 7. REST API Automation

### GitLab API Example

```python
import requests

GITLAB_TOKEN = os.getenv("GITLAB_TOKEN")
GITLAB_URL = os.getenv("GITLAB_URL", "https://gitlab.com")

headers = {
    "Private-Token": GITLAB_TOKEN,

## 8. File Processing & Log Analysis

### Log Analysis Script

```python
import re
from collections import Counter
from pathlib import Path

def analyze_log_file(filepath, error_pattern=r"ERROR|CRITICAL|FATAL"):
    path = Path(filepath)
    if not path.exists():
        raise FileNotFoundError(f"Log file not found: {filepath}")
    
    error_count = 0
    warning_count = 0
    hourly_errors = Counter()
    error_lines = []
    
    with path.open("r", encoding="utf-8", errors="ignore") as f:
        for line_number, line in enumerate(f, 1):
            if re.search(error_pattern, line, re.IGNORECASE):
                error_count += 1
                error_lines.append((line_number, line.strip()))
            
            if "WARN" in line.upper():
                warning_count += 1
            
            match = re.search(r"(\d{4}-\d{2}-\d{2})\s+(\d{2}):", line)
            if match:
                hour = match.group(2)
                if re.search(error_pattern, line, re.IGNORECASE):
                    hourly_errors[hour] += 1
    
    return {
        "file": str(path),
        "total_errors": error_count,
        "total_warnings": warning_count,
        "hourly_errors": dict(hourly_errors),
        "error_lines": error_lines[:10],
    }

def generate_report(analysis, output_file="log_report.txt"):
    report = []
    report.append("=" * 60)
    report.append("LOG ANALYSIS REPORT")
    report.append("=" * 60)
    report.append(f"File: {analysis['file']}")
    report.append(f"Total Errors: {analysis['total_errors']}")
    report.append(f"Total Warnings: {analysis['total_warnings']}")
    report.append("")
    report.append("Errors by Hour:")
    for hour, count in sorted(analysis["hourly_errors"].items()):
        report.append(f"  {hour}:00 - {count} errors")
    report.append("")
    report.append("Recent Error Lines:")
    for line_num, line in analysis["error_lines"]:
        report.append(f"  Line {line_num}: {line[:200]}")
    report.append("=" * 60)
    
    report_text = "\n".join(report)
    
    with open(output_file, "w") as f:
        f.write(report_text)
    
    print(report_text)
    return report_text
```

### CSV Report Generation

```python
import csv


## 10. Error Handling & Best Practices

### Error Handling Patterns

```python
import logging
import sys
from functools import wraps

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    handlers=[
        logging.FileHandler("automation.log"),
        logging.StreamHandler(sys.stdout),
    ],
)
logger = logging.getLogger(__name__)

def handle_errors(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        try:
            return func(*args, **kwargs)
        except FileNotFoundError as e:
            logger.error(f"File not found: {e}")
            sys.exit(1)
        except PermissionError as e:
            logger.error(f"Permission denied: {e}")
            sys.exit(1)
        except ConnectionError as e:
            logger.error(f"Connection error: {e}")
            sys.exit(1)
        except Exception as e:
            logger.exception(f"Unexpected error in {func.__name__}: {e}")
            sys.exit(1)
    return wrapper

@handle_errors
def critical_operation():
    pass
```

### Best Practices Checklist

| Practice | Description |
| -------- | ----------- |
| Use virtual environments | Isolate dependencies per project |
| Pin dependency versions | `requirements.txt` with exact versions |
| Handle exceptions gracefully | Never let scripts crash silently |
| Log important events | Use logging module, not print statements |
| Validate inputs | Check arguments, file existence, API responses |
| Use type hints | Improve code readability and IDE support |
| Write docstrings | Document function purpose and parameters |
| Follow PEP 8 | Python style guide compliance |
| Use context managers | `with` statement for files, connections |
| Avoid hardcoding secrets | Use environment variables or secret managers |
```
def generate_inventory_csv(instances, filename="ec2_inventory.csv"):
    fieldnames = ["InstanceId", "InstanceType", "State", "PrivateIp", "LaunchTime", "Tags"]
    
    with open(filename, "w", newline="") as csvfile:
        writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
        writer.writeheader()
        
        for instance in instances:
            writer.writerow({
                "InstanceId": instance["InstanceId"],

---

## 11. Production Troubleshooting Scenarios

### Scenario 1: Script Fails with ModuleNotFoundError

**Symptom:** `ModuleNotFoundError: No module named 'boto3'`

**Debug Steps:**
1. Check installed packages: `pip list | grep boto3`
2. Verify environment: `which python` and `which pip`
3. Install dependencies: `pip install -r requirements.txt`
4. Activate correct venv: `source venv/bin/activate`

**Fix:** Install missing module and ensure correct virtual environment

**Prevention:** Use requirements.txt and document environment setup

### Scenario 2: AWS Credentials Error

**Symptom:** `botocore.exceptions.NoCredentialsError`

**Debug Steps:**
1. Check AWS config: `aws configure list`
2. Verify env vars: `echo $AWS_ACCESS_KEY_ID`
3. Check credential file: `cat ~/.aws/credentials`
4. Test with AWS CLI: `aws sts get-caller-identity`

**Fix:** Configure AWS credentials via `aws configure` or environment variables

**Prevention:** Use IAM roles for EC2/Lambda, rotate credentials regularly

### Scenario 3: API Rate Limiting

**Symptom:** HTTP 429 Too Many Requests from API

**Debug Steps:**
1. Check API response headers for rate limit info
2. Review script call frequency
3. Implement exponential backoff

**Fix:** Add retry logic with exponential backoff using `urllib3.util.retry.Retry`

**Prevention:** Implement rate limiting and caching in all API clients

### Scenario 4: Script Hangs Indefinitely

**Symptom:** Python script runs forever without completing

**Debug Steps:**
1. Add timeout to all requests: `requests.get(url, timeout=30)`
2. Add logging to identify where script hangs
3. Use `signal.alarm()` for timeout on blocking operations
4. Review loop conditions and exit criteria

**Fix:** Add timeouts and proper loop termination conditions

**Prevention:** Always set timeouts on network operations
```
                "InstanceType": instance["InstanceType"],
                "State": instance["State"],
                "PrivateIp": instance["PrivateIp"],
                "LaunchTime": instance["LaunchTime"],
                "Tags": str(instance.get("Tags", {})),
            })
    
    print(f"Report generated: {filename}")
```


### Scenario 1: Script Fails with ModuleNotFoundError

**Symptom:** `ModuleNotFoundError: No module named 'boto3'`

**Debug Steps:**
1. Check installed packages: `pip list | grep boto3`
2. Verify environment: `which python` and `which pip`
3. Install dependencies: `pip install -r requirements.txt`
4. Activate correct venv: `source venv/bin/activate`

**Fix:** Install missing module and ensure correct virtual environment

**Prevention:** Use requirements.txt and document environment setup

### Scenario 2: AWS Credentials Error

**Symptom:** `botocore.exceptions.NoCredentialsError`

**Debug Steps:**
1. Check AWS config: `aws configure list`
2. Verify env vars: `echo $AWS_ACCESS_KEY_ID`
3. Check credential file: `cat ~/.aws/credentials`
4. Test with AWS CLI: `aws sts get-caller-identity`

**Fix:** Configure AWS credentials via `aws configure` or environment variables

**Prevention:** Use IAM roles for EC2/Lambda, rotate credentials regularly

### Scenario 3: API Rate Limiting

**Symptom:** HTTP 429 Too Many Requests from API

**Debug Steps:**
1. Check API response headers for rate limit info
2. Review script call frequency
3. Implement exponential backoff

**Fix:** Add retry logic with exponential backoff using `urllib3.util.retry.Retry`

**Prevention:** Implement rate limiting and caching in all API clients

### Scenario 4: Script Hangs Indefinitely

**Symptom:** Python script runs forever without completing

**Debug Steps:**
1. Add timeout to all requests: `requests.get(url, timeout=30)`
2. Add logging to identify where script hangs
3. Use `signal.alarm()` for timeout on blocking operations
4. Review loop conditions and exit criteria

**Fix:** Add timeouts and proper loop termination conditions

**Prevention:** Always set timeouts on network operations
```
```
---

## 9. JSON & YAML Handling

---

## 12. Common Interview Questions & Answers

### Q1. Why use Python over Bash for DevOps automation?

**Answer:** Python is preferred when automation requires complex logic, API integrations, cloud SDKs (boto3), JSON/YAML parsing, error handling, or better code maintainability. Bash is ideal for quick Linux administration, service management, and simple command chaining.

---

### Q2. How do you handle AWS credentials in Python scripts?

**Answer:** Never hardcode credentials. Use:
- Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
- AWS CLI configuration (`~/.aws/credentials`)
- IAM roles for EC2 instances and Lambda functions
- AWS Secrets Manager or Parameter Store for sensitive values
- `boto3.Session()` with explicit profile/region

---

### Q3. What is boto3 and how do you use it?

**Answer:** Boto3 is the AWS SDK for Python. It allows Python scripts to interact with AWS services programmatically. You create clients (`boto3.client('ec2')`) or resources (`boto3.resource('ec2')`) and call methods like `describe_instances()`, `run_instances()`, `terminate_instances()`, etc.

---

### Q4. How do you parse JSON in Python?

**Answer:** Use the `json` module: `json.loads()` to parse JSON strings, `json.load()` to parse from file objects, `json.dumps()` to serialize to string, `json.dump()` to serialize to file.

---

### Q5. How do you execute shell commands from Python?

**Answer:** Use the `subprocess` module. `subprocess.run()` is recommended for modern Python (3.5+). It captures stdout/stderr, supports timeouts, and raises exceptions on non-zero exit codes. Avoid `os.system()` due to security risks.

---


---

## 14. 5-Minute Quick Revision Table

| Topic | Key Point |
| ----- | --------- |
| Python for DevOps | Glue language for automation, cloud SDKs, APIs |
| Python vs Bash | Python for complex logic/APIs; Bash for simple Linux tasks |
| Virtual Environments | `python -m venv venv` isolates dependencies |
| Essential Libraries | boto3, requests, json, yaml, subprocess, os, sys, logging |
| Subprocess | `subprocess.run()` to execute shell commands securely |
| JSON Handling | `json.loads()` (string), `json.load()` (file), `json.dumps()` (serialize) |
| YAML Handling | `yaml.safe_load()` (read), `yaml.dump()` (write) |
| Error Handling | try/except blocks, logging module, sys.exit() |
| Environment Variables | `os.getenv()` with defaults, never hardcode secrets |
| API Retry Logic | `urllib3.util.retry.Retry` with exponential backoff |
| Context Managers | `with` statement for automatic resource cleanup |
| Type Hints | Improve code readability and IDE support |
| PEP 8 | Python style guide for readable code |
| AWS Credentials | Use IAM roles, env vars, or AWS CLI config — never hardcode |
| K8s Python Client | `config.load_kube_config()`, `CoreV1Api()`, `AppsV1Api()` |
| File Processing | `pathlib.Path` for object-oriented file operations |
| CSV Generation | `csv.DictWriter` for structured reports |
| Logging | `logging.basicConfig()` with file and stream handlers |
| Production Debugging | Check logs, verify env vars, add debug logging, test dependencies |

---
''')
### Q6. How do you handle API rate limiting in Python?

**Answer:** Implement retry logic with exponential backoff using `urllib3.util.retry.Retry` with `requests.adapters.HTTPAdapter`. Check `Retry-After` header, implement jitter, and cache responses when possible.

---

### Q7. What is the difference between `json.load()` and `json.loads()`?

**Answer:** `json.load()` reads from a file object, `json.loads()` reads from a string. Similarly, `json.dump()` writes to a file, `json.dumps()` returns a string.

---

### Q8. How do you read environment variables in Python?

**Answer:** Use `os.getenv("VAR_NAME", default_value)` or `os.environ["VAR_NAME"]`. `os.getenv()` returns `None` if not found (or the default), while `os.environ[]` raises `KeyError` if not found.

---

### Q9. What are context managers and why use them?

**Answer:** Context managers (`with` statement) ensure resources are properly cleaned up even if exceptions occur. Commonly used for file operations (`with open(...) as f:`), database connections, and locks. They call `__enter__` and `__exit__` methods automatically.

---

### Q9. How would you debug a Python script in production?

**Answer:**
1. Check logs (logging module output)
2. Add debug logging at key points
3. Use `python -m pdb script.py` for interactive debugging
4. Check exit codes and error messages
5. Verify environment variables and dependencies
6. Test with `--dry-run` or equivalent if available
```
```

### JSON Operations

```python
import json

def parse_json_response(response_text):
    try:
        data = json.loads(response_text)
        return data
    except json.JSONDecodeError as e:
        print(f"Invalid JSON: {e}")
        return None

def extract_values(json_data, key_path):
    keys = key_path.split(".")
    value = json_data
    for key in keys:
        if isinstance(value, dict) and key in value:
            value = value[key]
        else:
            return None
    return value

response = '{"status": "success", "data": {"instance_id": "i-1234567890"}}'
data = parse_json_response(response)
instance_id = extract_values(data, "data.instance_id")
print(f"Instance ID: {instance_id}")
```

### YAML Operations

```python
import yaml

def load_k8s_manifest(filepath):
    try:
        with open(filepath, "r") as f:
            return yaml.safe_load(f)
    except FileNotFoundError:
        print(f"File not found: {filepath}")
        return None
    except yaml.YAMLError as e:
        print(f"YAML parse error: {e}")
        return None

def update_k8s_replicas(manifest, deployment_name, replicas):
    if manifest and manifest.get("kind") == "Deployment":
        if manifest["metadata"]["name"] == deployment_name:
            manifest["spec"]["replicas"] = replicas
            return True
    return False

def save_yaml_manifest(manifest, filepath):
    with open(filepath, "w") as f:
        yaml.dump(manifest, f, default_flow_style=False, sort_keys=False)
```
    "Content-Type": "application/json",
}

def get_projects():
    url = f"{GITLAB_URL}/api/v4/projects"
    response = requests.get(url, headers=headers)
    response.raise_for_status()
    return response.json()

def trigger_pipeline(project_id, ref="main"):
    url = f"{GITLAB_URL}/api/v4/projects/{project_id}/pipeline"
    data = {"ref": ref}
    response = requests.post(url, headers=headers, json=data)
    response.raise_for_status()
    return response.json()

def get_pipeline_status(project_id, pipeline_id):
    url = f"{GITLAB_URL}/api/v4/projects/{project_id}/pipelines/{pipeline_id}"
    response = requests.get(url, headers=headers)
    response.raise_for_status()
    return response.json()["status"]
```

### Jenkins API Example

```python
import requests
from requests.auth import HTTPBasicAuth

JENKINS_URL = os.getenv("JENKINS_URL")
JENKINS_USER = os.getenv("JENKINS_USER")
JENKINS_TOKEN = os.getenv("JENKINS_TOKEN")

auth = HTTPBasicAuth(JENKINS_USER, JENKINS_TOKEN)

def trigger_jenkins_job(job_name, parameters=None):
    url = f"{JENKINS_URL}/job/{job_name}/build"
    data = parameters or {}
    response = requests.post(url, auth=auth, data=data)
    return response.status_code == 201

def get_job_status(job_name, build_number):
    url = f"{JENKINS_URL}/job/{job_name}/{build_number}/api/json"
    response = requests.get(url, auth=auth)
    response.raise_for_status()
    return response.json()["result"]
```
                    "UserName": user["UserName"],
                    "UserId": user["UserId"],
                    "CreateDate": str(user["CreateDate"]),
                })
        return users
    except ClientError as e:
        print(f"Error: {e.response['Error']['Message']}")
        return []
```
    retry_strategy = Retry(
        total=3,
        backoff_factor=1,
        status_forcelist=[429, 500, 502, 503, 504],
    )
    adapter = HTTPAdapter(max_retries=retry_strategy)
    session.mount("https://", adapter)
    session.mount("http://", adapter)
    return session

def call_api(url, headers=None):
    session = create_session_with_retries()
    try:
        response = session.get(url, headers=headers, timeout=30)
        response.raise_for_status()
        return response.json()
    except requests.exceptions.RequestException as e:
        print(f"API call failed: {e}")
        return None
```

### Pattern 3: File Processing with Context Manager

```python
from pathlib import Path

def process_log_file(filepath, pattern="ERROR"):
    count = 0
    path = Path(filepath)
    if not path.exists():
        print(f"File not found: {filepath}")
        return 0
    with path.open("r", encoding="utf-8") as f:
        for line in f:
            if pattern in line:
                count += 1
    return count

# Usage
error_count = process_log_file("/var/log/app.log", "ERROR")
print(f"ERROR count: {error_count}")
```

### Pattern 4: Configuration from Environment Variables

```python
import os
from dotenv import load_dotenv

load_dotenv()

AWS_REGION = os.getenv("AWS_REGION", "us-east-1")
CLUSTER_NAME = os.getenv("CLUSTER_NAME", "production")
LOG_LEVEL = os.getenv("LOG_LEVEL", "INFO")

if not os.getenv("AWS_ACCESS_KEY_ID"):
    raise ValueError("AWS_ACCESS_KEY_ID environment variable is required")
```
```
| Cross-platform | Runs on Linux, macOS, Windows |
| Glue language | Connects disparate tools and services |
| Rapid prototyping | Quick scripts for one-off tasks |

### When to Use Python vs Bash

| Use Python | Use Bash |
| ---------- | -------- |
| Complex logic and conditionals | Simple command chaining |
| API integrations (REST, GraphQL) | Service management (systemctl) |
| Cloud SDK operations (boto3) | File operations (cp, mv, rm) |
| JSON/YAML parsing | Log rotation |
| Data processing and reporting | Cron jobs |
| Error handling with exceptions | Quick administrative tasks |
| Long-running automation | Deployment scripts |
- [2. Python Fundamentals for DevOps](#2-python-fundamentals-for-devops)
- [3. Essential Python Libraries for DevOps](#3-essential-python-libraries-for-devops)
- [4. Automation Patterns & Use Cases](#4-automation-patterns--use-cases)
- [5. AWS Automation with Boto3](#5-aws-automation-with-boto3)
- [6. Kubernetes Automation with Python](#6-kubernetes-automation-with-python)
- [7. REST API Automation](#7-rest-api-automation)
- [8. File Processing & Log Analysis](#8-file-processing--log-analysis)
- [9. JSON & YAML Handling](#9-json--yaml-handling)
- [10. Error Handling & Best Practices](#10-error-handling--best-practices)
- [11. Production Troubleshooting Scenarios](#11-production-troubleshooting-scenarios)
- [12. Common Interview Questions & Answers](#12-common-interview-questions--answers)
- [13. Code Examples & Scripts](#13-code-examples--scripts)
- [14. 5-Minute Quick Revision Table](#14-5-minute-quick-revision-table)
