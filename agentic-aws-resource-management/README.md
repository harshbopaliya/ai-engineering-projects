# Agentic AWS Resource Management

A chat application where you manage AWS resources in plain English. A Streamlit chat page sends your message to a FastAPI backend. The backend gives it to a Claude model with two tools, one for AWS Cloud Control API operations and one for CloudWatch Logs queries. Claude picks the tool, the backend runs it against your AWS account, and Claude writes a short summary of the result.

This is a learning project for practising tool use with an LLM. It is not a production system, and it runs real AWS calls against the account in your `.env` file.

---

## Overview

Cloud consoles and CLIs need you to know service names, resource type names and parameter formats. This project lets a language model translate a request such as "list my S3 buckets" into the right API call, and then explain the result. The part to study is the agent loop: the model chooses a tool, the code executes it, and the result goes back to the model for an answer.

---

## Features

- **Natural language requests** through a Streamlit chat page.
- **Tool selection by Claude**: the model chooses between `aws_cloud_control` and `cloudwatch_logs` using the schemas in `backend/tools/tools.json`.
- **Cloud Control API operations**: `create`, `list` and `read` for any resource type that Cloud Control supports. `update` and `delete` are defined in the schema but not implemented yet.
- **CloudWatch error logs**: finds `ERROR` lines in `/aws/lambda/<function name>` log groups over a time window.
- **Summaries**: a second Claude call turns each tool result into a short explanation.
- **Multi-turn chat**: the full chat history is sent with each request. The history lives in the Streamlit session only.
- **Connection check**: each agent verifies the AWS credentials with STS when it is created (see Limitations).

---

## How It Works

```mermaid
flowchart LR
  UI["frontend/chat.py<br/>Streamlit chat"] -->|POST /chat| API["backend/api/main.py<br/>FastAPI"]
  API --> P["backend/core/processor.py"]
  P --> AG["backend/core/aws_agent.py<br/>Claude tool use"]
  AG -->|aws_cloud_control| CC["AWS Cloud Control API"]
  AG -->|cloudwatch_logs| CW["CloudWatch Logs"]
  AG -->|summary call| CL["Claude API"]
```

For each message:

1. `chat.py` posts the message and the chat history to `/chat`.
2. `main.py` passes them to `processor.py`, which calls `AWSAgenticAgent.process_request()`.
3. The first Claude call receives the system prompt and the two tool schemas.
4. If Claude asks for a tool, the agent runs it: `_execute_aws_operation()` for Cloud Control, or `_query_cloudwatch_logs()` for CloudWatch.
5. A second Claude call, `_generate_summary()`, turns the tool result into a summary.
6. The backend returns the reply and the updated history. Streamlit shows the reply.

---

## Tech Stack

- Python
- Anthropic Python SDK, model `claude-haiku-4-5`, for tool selection and summaries
- boto3 for AWS: Cloud Control API (`cloudcontrol`), CloudWatch Logs (`logs`) and STS (`sts`)
- FastAPI and Uvicorn for the backend
- Streamlit for the frontend
- python-dotenv and requests (listed in `requirements.txt`)

---

## Getting Started

### Prerequisites

- Python 3.8 or newer
- An AWS account, and an IAM user with the permissions in [Step 4.2](#step-42--create-an-iam-policy)
- An Anthropic API key

### 1. Go to the project folder

From the repository root:

```bash
cd agentic-aws-resource-management
```

### 2. Create a virtual environment

```bash
python -m venv venv

# On Mac/Linux: source venv/bin/activate
# On Windows:   venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. AWS Account Setup

#### Step 4.1 — Create an IAM User

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/)
2. Navigate to **IAM** → **Users** → **Create user**
3. Enter a username (e.g., `agentic-aws-demo-user`)
4. Leave "Provide user access to the AWS Management Console" **unchecked** (programmatic access only)
5. Click **Next**

#### Step 4.2 — Create an IAM Policy

1. In a new tab, go to **IAM** → **Policies** → **Create policy**
2. Click the **JSON** tab and replace the default content with the following:

```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": [
				"cloudformation:ListResources",
				"cloudformation:DeleteResource",
				"cloudformation:GetResource",
				"logs:DescribeLogGroups",
				"cloudformation:UpdateResource",
				"s3:ListAllMyBuckets",
				"cloudformation:GetResourceRequestStatus",
				"cloudformation:ListResourceRequests",
				"cloudformation:CreateResource",
				"s3:CreateBucket",
				"s3:ListBucket",
				"logs:FilterLogEvents",
				"cloudcontrol:CreateResource",
				"cloudcontrol:GetResource",
				"cloudcontrol:ListResources",
				"cloudcontrol:GetResourceRequestStatus"
			],
			"Resource": "*"
		}
	]
}
```

The `cloudcontrol:*` actions are the ones the code calls: `create_resource`, `get_resource` and `list_resources`. `GetResourceRequestStatus` is used to check an asynchronous request from the command line (see Troubleshooting).

3. Click **Next**, give the policy a name (e.g., `AgenticAWSDemoPolicy`), then click **Create policy**

#### Step 4.3 — Attach the Policy to the User

1. Return to the **IAM → Users** tab and select your new user
2. Click **Add permissions** → **Attach policies directly**
3. Search for `AgenticAWSDemoPolicy`, select it, and click **Next** → **Add permissions**

#### Step 4.4 — Generate Access Keys

1. On the user page, go to the **Security credentials** tab
2. Scroll to **Access keys** → **Create access key**
3. Select **Local code** as the use case and click **Next** → **Create access key**
4. **Copy or download the CSV** — the Secret Access Key is only shown once
5. You will use these values in the `.env` file in the next step

---

### 5. Environment Setup

Create a `.env` file in the project root and add the following variables.

> Never share this `.env` file with anyone, and never commit it to git. It contains your credentials.

Create your Anthropic API key at https://platform.claude.com/settings/keys

```bash
# Anthropic API Key
ANTHROPIC_API_KEY=your_anthropic_api_key_here

# AWS Credentials (for demo purposes)
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_DEFAULT_REGION=us-east-1
```

`AWS_DEFAULT_REGION` is optional and defaults to `us-east-1`. It is used for the identity check and for CloudWatch queries. Cloud Control calls use the `region` the model passes to the tool, which also defaults to `us-east-1`.

To check the credentials before starting the app:

```bash
python -m backend.config.aws_config
```

It prints the AWS account ID if the connection works.

### 6. Run the Application

Start the backend (FastAPI), from the project root:

```bash
python3 -m uvicorn backend.api.main:app --reload --port 8000
```

In a second terminal, start the frontend (Streamlit):

```bash
streamlit run frontend/chat.py --server.port 8501
```

### 7. Access the Application

Open your browser and go to: `http://localhost:8501`

The frontend calls the backend at `http://localhost:8000`, so both processes must be running.

---

## Usage Examples

The conversations below are illustrative. The wording and results will vary.

### Resource Creation

```
User: "Create an S3 bucket for my photos"
AI: I'll create an S3 bucket for your photos. What would you like to name it?

User: "my-photo-bucket-2024"
AI: [Creates bucket] Successfully created S3 bucket 'my-photo-bucket-2024'
```

### Resource Listing

```
User: "Show me all my S3 buckets"
AI: [Lists resources] You have 5 S3 buckets:
- my-photo-bucket-2024
- data-backup-bucket
- static-website-assets
- ...
```

The `list` operation returns at most five resources in the result it gives to Claude.

### Monitoring & Debugging

```
User: "Check for errors in my lambda function 'user-authentication'"
AI: [Queries CloudWatch Logs] Found 3 errors in the last hour:
- Authentication failed for user 'john@example.com'
- Invalid token format detected
- Database connection timeout
```

---

## Available Tools

Tools are defined in `backend/tools/tools.json`.

### 1. `aws_cloud_control`

Calls the Cloud Control API with a resource type such as `AWS::S3::Bucket`.

| Operation | Status | Notes |
|---|---|---|
| `create` | Implemented | Needs `properties` (sent as the desired state). Returns a request token, because Cloud Control runs the change asynchronously. |
| `list` | Implemented | Returns at most five resources. |
| `read` | Implemented | Needs an `identifier`. |
| `update` | Not implemented | The code returns a "not fully implemented in demo" error. |
| `delete` | Not implemented | The code returns a "not fully implemented in demo" error. |

The system prompt tells Claude to ask for any missing details (for example an S3 bucket name) before it creates a resource.

### 2. `cloudwatch_logs`

Finds `ERROR` lines in the log group `/aws/lambda/<function_name>`.

- Parameters: `function_name` (required) and `hours_back` (default 1).
- Returns up to 10 of the most recent matching events, with timestamps, messages and log stream names.

---

## Configuration

### Tool Definitions

Tools are defined in `backend/tools/tools.json`:
- `aws_cloud_control`: Infrastructure management operations
- `cloudwatch_logs`: Log querying and monitoring

### System Prompts

AI behavior is controlled by prompts in `backend/config/prompt.py`:
- `SYSTEM_PROMPT`: parameter validation rules, error handling instructions and the rule to ask before creating anything
- `SUMMARY_PROMPT`: the template for the summary call

---

## Testing

The repository has no automated tests. Use `python -m backend.config.aws_config` to check the AWS connection, and the Usage Examples above to check the chat flow.

---

## Project Structure

```
agentic-aws-resource-management/
├── frontend/
│   └── chat.py               # Streamlit chat interface
├── backend/
│   ├── api/
│   │   └── main.py           # FastAPI server: GET / and POST /chat
│   ├── config/
│   │   ├── aws_config.py     # AWS credentials and boto3 session setup
│   │   └── prompt.py         # AI system prompts and summary prompts
│   ├── core/
│   │   ├── aws_agent.py      # AI agent logic — Claude API calls and AWS execution
│   │   └── processor.py      # Bridge between API layer and agent
│   └── tools/
│       └── tools.json        # Tool definitions exposed to Claude
├── Agent.md                  # Quick-reference notes on the code (some details there are out of date)
├── documentation.md          # Step-by-step explanation of the whole project
├── requirements.txt          # Python dependencies
├── .env.example              # Environment variable template
├── .env                      # Your environment variables (never commit this)
└── README.md                 # This file
```

---

## Troubleshooting

### 1. Anthropic API Overloaded (Error 529)
```
Error: Overloaded
```
**Solution**: Restart the app. Context Window size might have exceeded (Need to be managed for production).

### 2. AWS Connection Failed
```
Error: AWS connection failed
```
**Solutions**:
- Check your AWS credentials in `.env`
- Verify AWS permissions
- Ensure AWS region is correct

### 3. Resource Not Created
```
Status: success, but no resource in AWS
```
**Cause**: Cloud Control API is asynchronous
**Solution**: Check resource status and the error details using the request token that was returned by the AWS API.
```bash
aws cloudcontrol get-resource-request-status --request-token YOUR_TOKEN
```

### Debug Mode

The backend prints to the console:
- AWS API calls and responses
- The tool Claude selected, and its input
- Error details and stack traces

---

## Security Considerations

### Current Setup (Demo)
- Uses long-lived AWS access keys from `.env`
- The backend has no authentication, and CORS allows all origins (`allow_origins=["*"]`)
- The Streamlit app has no login

### Production Recommendations
1. **Use IAM Roles** instead of access keys
2. **Implement AWS SSO** for user authentication
3. **Use least privilege** permissions
4. **Enable CloudTrail** for audit logging
5. **Implement proper error handling** and logging
6. **Restrict CORS** and add authentication to the API

### Role-Based Access Example
This is an illustration of role assumption. The code in this repository does not use it.
```python
# Instead of access keys, use role assumption
sts_client = boto3.client('sts')
assumed_role = sts_client.assume_role(
    RoleArn='arn:aws:iam::ACCOUNT:role/DemoRole',
    RoleSessionName='AgenticAIDemo'
)
```

---

## Limitations

- `update` and `delete` are not implemented.
- Credentials are static access keys. IAM roles and SSO are not supported.
- Responses arrive all at once. There is no streaming.
- The full chat history is sent to Claude on every request, so long conversations get more expensive and can exceed the context window.
- `processor.py` creates a new agent for each request, and each agent checks the AWS connection with STS when it is created.
- Cloud Control API calls use the region the model passes in, which may differ from `AWS_DEFAULT_REGION`.

---

## Future Enhancements

- **Additional AWS services** (RDS, ECS, etc.)
- **Cost management** tools
- **Infrastructure templates**
- **Multi-account support**
- **Enhanced security** features
- **Real-time monitoring** dashboard
