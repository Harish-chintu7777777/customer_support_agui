# System Workflow Analysis: AG-UI Customer Support Agent

This document details the exact flow of data from the User's click to the Agent's response, mapping every step to specific files and lines of code.

---

## 🔄 High-Level Workflow

1.  **USER** types a message and clicks "Send".
2.  **FRONTEND** creates a `RunAgentInput` object and POSTs it to the backend.
3.  **BACKEND SERVER** receives the request and initializes an Agent Session.
4.  **AGENT** thinks, executes tools (e.g., check balance), and generates text.
5.  **SERVER** emits **AG-UI Protocol Events** via Server-Sent Events (SSE).
6.  **FRONTEND** listens to these events and updates the UI in real-time.

---

## 🔍 Step-by-Step Code Walkthrough

### 1. User Interaction (Frontend)
**Action:** User types "What is my balance?" and hits Enter.

*   **File:** `frontend/src/App.tsx`
*   **Function:** `handleSend`
*   **Line 113:** The app prevents default behavior and prepares the request.
    ```typescript
    const handleSend = async () => { ... }
    ```
*   **Line 124:** Adds the user's message to the local state (`messages`).
*   **Line 127:** Calls `runAgent` with the new message history.

### 2. Sending the Request (Frontend Client)
**Action:** The frontend sends a standardized AG-UI payload to the server.

*   **File:** `frontend/src/App.tsx`
*   **Function:** `runAgent`
*   **Line 42:** Initiates a POST request to `http://localhost:8766/run`.
    ```typescript
    const response = await fetch(`${BACKEND_URL}/run`, {
      method: 'POST',
      body: JSON.stringify({
        threadId,
        messages, // contains: [{role: 'user', content: 'What is my balance?'}]
        state: { userId: 'user_001' }
      })
    });
    ```

### 3. Receiving the Request (Backend Server)
**Action:** The Python FastAPI server receives the POST request.

*   **File:** `backend/agui_server/server.py`
*   **Endpoint:** `@app.post("/run")`
*   **Line 281:** The endpoint accepts the `RunAgentInput` model.
    ```python
    @app.post("/run")
    async def run_agent(input_data: RunAgentInput):
    ```
*   **Line 289:** It returns a `StreamingResponse` which keeps the connection open.
*   **Line 287:** It calls `agui_server.run_agent_stream(input_data)` to start generating events.

### 4. Agent Execution Loop (Backend Logic)
**Action:** The server runs the LangChain/Claude agent logic.

*   **File:** `backend/agui_server/server.py`
*   **Method:** `AGUIServer.run_agent_stream`
*   **Line 111:** Starts the streaming method.
*   **Line 139:** Emits the first event: `RUN_STARTED`.
    ```python
    yield emitter.emit(EventType.RUN_STARTED, ...)
    ```
*   **Line 153:** Calls the actual AI Agent (`self.sessions[thread_id].run(...)`).

### 5. Tool Execution (Backend)
**Action:** The Agent decides it needs to check the balance.

*   **File:** `backend/mcp_server/tool.py` (or similar tool definitions)
*   **Logic:** The agent identifies the tool `get_account_balance`.
*   **File:** `backend/agui_server/server.py`
*   **Line 175:** The server detects a tool call and emits `TOOL_CALL_START`.
*   **Line 90:** `execute_tool_async` is called to run the Python tool function.
    ```python
    result = await execute_tool(tool_name, arguments)
    ```
*   **Line 183:** The result (e.g., "$5,000") is captured and emitted as `TOOL_CALL_END`.

### 6. Streaming the Response (Backend -> Frontend)
**Action:** The Agent generates a text response: "Your balance is $5,000."

*   **File:** `backend/agui_server/server.py`
*   **Line 160:** Text tokens are streamed character-by-character.
*   **Line 164:** `TEXT_MESSAGE_CONTENT` events are emitted for each chunk.
    ```python
    yield emitter.emit(EventType.TEXT_MESSAGE_CONTENT, {"delta": chunk})
    ```
*   **Line 202:** Finally, `RUN_FINISHED` is emitted when the turn is complete.

### 7. Displaying Events (Frontend)
**Action:** The Frontend receives the stream and updates the UI.

*   **File:** `frontend/src/App.tsx`
*   **Line 61:** The `reader` reads the SSE stream.
*   **Line 73:** Parses the JSON event: `const event = JSON.parse(...)`.
*   **Line 129:** The `handleSend` callback processes the event.
    ```typescript
    await runAgent(..., (event) => {
        addLog(event.type, event); // Logs raw event to right panel
        if (event.type === 'TEXT_MESSAGE_CONTENT') {
             setStreamingText(...) // Updates the UI bubble
        }
    })
    ```

---

## 📊 Data Flow Summary

| Step | Component | Data / Event | Description |
| :--- | :--- | :--- | :--- |
| 1 | **Frontend** | `RunAgentInput` | JSON payload with Chat History |
| 2 | **Backend** | `RUN_STARTED` | Acknowledges receipt & starts run |
| 3 | **Backend** | `TOOL_CALL_*` | (Optional) Signals tool usage |
| 4 | **Backend** | `TEXT_MESSAGE_*`| Streams the final answer text |
| 5 | **Backend** | `RUN_FINISHED` | Signals completion of the turn |

This architecture decouples the Agent's "Thinking" from the UI's "Rendering", allowing for a highly responsive and transparent user experience.
