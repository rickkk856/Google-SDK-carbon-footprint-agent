# Carbon Footprint Agent API Documentation

## Overview

This API allows you to interact with the Carbon Footprint Agent to analyze architectural projects and estimate their carbon footprint. The API uses a session-based approach with Server-Sent Events (SSE) for streaming responses.

## Base URL

```
http://localhost:8000
```

## Quick Start

### 1. Create a Session

First, create a session to store the conversation context:

```bash
curl -X POST \
  'http://localhost:8000/apps/carbon_footprint_agent/users/user_001/sessions/session_001' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

### 2. Send a Message

Then, send your message to the agent:

```bash
curl -X POST \
  'http://localhost:8000/run_sse' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "appName": "carbon_footprint_agent",
  "userId": "user_001",
  "sessionId": "session_001",
  "newMessage": {
    "parts": [
      {
        "text": "What can you do?"
      }
    ],
    "role": "user"
  }
}'
```

## API Endpoints

### 1. Create Session

Creates a new conversation session.

**Endpoint:** `POST /apps/{app_name}/users/{user_id}/sessions/{session_id}`

**Path Parameters:**

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| app_name | string | Yes | The agent application name | `carbon_footprint_agent` |
| user_id | string | Yes | Unique identifier for the user | `user_001` |
| session_id | string | Yes | Unique identifier for the session | `session_001` |

**Request Body:**

```json
{}
```

Or with optional state initialization:

```json
{
  "additionalProp1": {}
}
```

**Response (200 OK):**

```json
{
  "id": "session_001",
  "appName": "carbon_footprint_agent",
  "userId": "user_001",
  "state": {},
  "events": [],
  "lastUpdateTime": 1760880671.5416763
}
```

**Example:**

```bash
curl -X POST \
  'http://localhost:8000/apps/carbon_footprint_agent/users/user_001/sessions/session_001' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

---

### 2. Get Session

Retrieves an existing session's details.

**Endpoint:** `GET /apps/{app_name}/users/{user_id}/sessions/{session_id}`

**Path Parameters:**

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| app_name | string | Yes | The agent application name | `carbon_footprint_agent` |
| user_id | string | Yes | User identifier | `user_001` |
| session_id | string | Yes | Session identifier | `session_001` |

**Response (200 OK):**

```json
{
  "id": "session_001",
  "appName": "carbon_footprint_agent",
  "userId": "user_001",
  "state": {},
  "events": [...],
  "lastUpdateTime": 1760880671.5416763
}
```

**Example:**

```bash
curl -X GET \
  'http://localhost:8000/apps/carbon_footprint_agent/users/user_001/sessions/session_001' \
  -H 'accept: application/json'
```

---

### 3. Run Agent (SSE)

Sends a message to the agent and receives a streaming response.

**Endpoint:** `POST /run_sse`

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| appName | string | Yes | The agent application name |
| userId | string | Yes | User identifier (must match session) |
| sessionId | string | Yes | Session identifier (must exist) |
| newMessage | object | Yes | The message to send |
| newMessage.parts | array | Yes | Message content parts |
| newMessage.parts[].text | string | Yes | The text content of the message |
| newMessage.role | string | Yes | Message role (typically "user") |
| streaming | boolean | No | Enable streaming mode (default: false) |
| stateDelta | object | No | State updates |
| invocationId | string | No | **Do not include for new messages** |

**Minimal Request Example:**

```json
{
  "appName": "carbon_footprint_agent",
  "userId": "user_001",
  "sessionId": "session_001",
  "newMessage": {
    "parts": [
      {
        "text": "Analyze the carbon footprint of this project: https://example.com/project"
      }
    ],
    "role": "user"
  }
}
```

**Response Format:**

The response is returned as Server-Sent Events (SSE). Each event contains a JSON object:

```json
[
  {
    "content": {
      "parts": [
        {
          "text": "Response text from the agent..."
        }
      ],
      "role": "model"
    },
    "finishReason": "STOP",
    "usageMetadata": {
      "candidatesTokenCount": 76,
      "promptTokenCount": 521,
      "totalTokenCount": 597
    },
    "invocationId": "e-25ae392c-ebee-4bd5-a15a-75fbc980f0dd",
    "author": "carbon_footprint_agent",
    "id": "08e73da6-fe53-425d-9b56-0146cb988650",
    "timestamp": 1760881579.054344
  }
]
```

**Complete Example:**

```bash
curl -X POST \
  'http://localhost:8000/run_sse' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "appName": "carbon_footprint_agent",
  "userId": "user_001",
  "sessionId": "session_001",
  "newMessage": {
    "parts": [
      {
        "text": "What can you do?"
      }
    ],
    "role": "user"
  }
}'
```

## Common Errors & Solutions

### Error: "invocation_id: string is provided but the app is not resumable"

**Cause:** The `invocationId` field is included in the request with a placeholder value like `"string"`, but the app is not configured for resumable invocations.

**Solution:** Remove the `invocationId` field entirely from your request for new messages:

```json
{
  "appName": "carbon_footprint_agent",
  "userId": "user_001",
  "sessionId": "session_001",
  "newMessage": {
    "parts": [
      {
        "text": "Your message here"
      }
    ],
    "role": "user"
  }
}
```

**Note:** The `invocationId` is only used when resuming an interrupted conversation and should be omitted for regular message sending.

### Session Not Found

**Cause:** Trying to use `/run_sse` with a session that doesn't exist.

**Solution:** Create the session first using the Create Session endpoint before sending messages.

## Complete Workflow Example

Here's a complete example workflow:

```bash
# Step 1: Create a session
curl -X POST \
  'http://localhost:8000/apps/carbon_footprint_agent/users/user_123/sessions/session_abc' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{}'

# Step 2: Send a message
curl -X POST \
  'http://localhost:8000/run_sse' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "appName": "carbon_footprint_agent",
  "userId": "user_123",
  "sessionId": "session_abc",
  "newMessage": {
    "parts": [
      {
        "text": "Analyze this project: https://example.com/building-plans"
      }
    ],
    "role": "user"
  }
}'

# Step 3: Send follow-up message (uses same session)
curl -X POST \
  'http://localhost:8000/run_sse' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "appName": "carbon_footprint_agent",
  "userId": "user_123",
  "sessionId": "session_abc",
  "newMessage": {
    "parts": [
      {
        "text": "What are the main carbon emission drivers?"
      }
    ],
    "role": "user"
  }
}'

# Step 4: (Optional) Check session details
curl -X GET \
  'http://localhost:8000/apps/carbon_footprint_agent/users/user_123/sessions/session_abc' \
  -H 'accept: application/json'
```

## Advanced Features

### State Management

You can pass state updates using the `stateDelta` field:

```json
{
  "appName": "carbon_footprint_agent",
  "userId": "user_001",
  "sessionId": "session_001",
  "newMessage": {
    "parts": [{"text": "Your message"}],
    "role": "user"
  },
  "stateDelta": {
    "projectId": "12345",
    "analysisType": "detailed"
  }
}
```

### Streaming Mode

Enable streaming for real-time response updates:

```json
{
  "appName": "carbon_footprint_agent",
  "userId": "user_001",
  "sessionId": "session_001",
  "newMessage": {
    "parts": [{"text": "Your message"}],
    "role": "user"
  },
  "streaming": true
}
```

## Response Fields Explained

| Field | Description |
|-------|-------------|
| content.parts[].text | The agent's response text |
| content.role | The sender role (typically "model" for agent responses) |
| finishReason | Why the response ended ("STOP", "MAX_TOKENS", etc.) |
| usageMetadata | Token usage information for the interaction |
| invocationId | Unique ID for this invocation (can be used for resumption) |
| author | The agent that generated the response |
| id | Unique event ID |
| timestamp | Unix timestamp of the response |

## Tips

1. **Session IDs**: Use meaningful session IDs that help you track conversations (e.g., `session_2025-10-19_001`).

2. **User IDs**: Maintain consistent user IDs across sessions for the same user.

3. **Error Handling**: Always check for error responses in the SSE stream.

4. **Session Reuse**: You can send multiple messages to the same session to maintain conversation context.

5. **Clean Requests**: Only include the minimal required fields. Don't include placeholder values from API documentation examples.
