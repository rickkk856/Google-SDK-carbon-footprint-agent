# Carbon Footprint Agent - Google ADK

AI agent specialized in carbon footprint analysis of architectural projects with streaming responses.

## Setup

1. Create Virtual Environment: `python -m venv .venv`
2. Activate Virtual Environment: `.venv\Scripts\Activate`
3. Install requirements: `pip install -r requirements.txt`
4. Create `.env` file with API keys (see `.env_example`)
   - [Generate Gemini API Keys Here](https://aistudio.google.com/app/api-keys)

## Usage

### Web Interface (Recommended for development)
```bash
adk web --session_service_uri="sqlite:///./agent_database.db"
```
Then open `localhost:8000` for the chat interface.

### Command Line (Locally interact with custom UI)
```bash
adk api_server --session_service_uri="sqlite:///./agent_database.db" --allow_origins="*"
```
Then open `index.html` for the chat interface.

### ADK Additional commands

#### `adk help`

```bash
Usage: adk [OPTIONS] COMMAND [ARGS]...

  Agent Development Kit CLI tools.

Options:
  --version  Show the version and exit.
  --help     Show this message and exit.

Commands:
  api_server   Starts a FastAPI server for agents.
  conformance  Conformance testing tools for ADK.
  create       Creates a new app in the current folder with prepopulated agent template.
  deploy       Deploys agent to hosted environments.
  eval         Evaluates an agent given the eval sets.
  run          Runs an interactive CLI for a certain agent.
  web          Starts a FastAPI server with Web UI for agents.
```


#### `adk run --help`
```bash
Usage: adk run [OPTIONS] AGENT

  Runs an interactive CLI for a certain agent.

  AGENT: The path to the agent source code folder.

  Example:

    adk run path/to/my_agent

Options:
  --save_session     Optional. Whether to save the session to a json file on exit.
  --session_id TEXT  Optional. The session ID to save the session to on exit when --save_session is set to true. User will be prompted to enter a session   
                     ID if not set.
  --replay FILE      The json file that contains the initial state of the session and user queries. A new session will be created using this state. And     
                     user queries are run against the newly created session. Users cannot continue to interact with the agent.
  --resume FILE      The json file that contains a previously saved session (by--save_session option). The previous session will be re-displayed. And user  
                     can continue to interact with the agent.
  --help             Show this message and exit.
```

#### `adk api_server --help`

```bash
Usage: adk api_server [OPTIONS] [AGENTS_DIR]

  Starts a FastAPI server for agents.

  AGENTS_DIR: The directory of agents, where each sub-directory is a single agent, containing at least `__init__.py` and      
  `agent.py` files.

  Example:

    adk api_server --session_service_uri=[uri] --port=[port] path/to/agents_dir

Options:
  --host TEXT                     Optional. The binding host of the server  [default: 127.0.0.1]
  --port INTEGER                  Optional. The port of the server
  --allow_origins TEXT            Optional. Any additional origins to allow for CORS.
  -v, --verbose                   Enable verbose (DEBUG) logging. Shortcut for --log_level DEBUG.
  --log_level [debug|info|warning|error|critical]
                                  Optional. Set the logging level
  --trace_to_cloud                Optional. Whether to enable cloud trace for telemetry.
  --otel_to_cloud                 EXPERIMENTAL Optional. Whether to write OTel data to Google Cloud Observability services -  
                                  Cloud Trace and Cloud Logging.
  --reload / --no-reload          Optional. Whether to enable auto reload for server. Not supported for Cloud Run.
  --a2a                           Optional. Whether to enable A2A endpoint.
  --reload_agents                 Optional. Whether to enable live reload for agents changes.
  --eval_storage_uri TEXT         Optional. The evals storage URI to store agent evals, supported URIs: gs://<bucket name>.   
  --extra_plugins TEXT            Optional. Comma-separated list of extra plugin classes or instances to enable (e.g.,        
                                  my.module.MyPluginClass or my.module.my_plugin_instance).
  --session_service_uri TEXT      Optional. The URI of the session service. - Use 'agentengine://<agent_engine>' to connect   
                                  to Agent Engine   sessions. <agent_engine> can either be the full qualified resource        
                                  name 'projects/abc/locations/us-central1/reasoningEngines/123' or   the resource id '123'.  
                                  - Use 'sqlite://<path_to_sqlite_file>' to connect to a SQLite DB. - See
                                  https://docs.sqlalchemy.org/en/20/core/engines.html#backend-specific-urls for more details  
                                  on supported database URIs.
  --artifact_service_uri TEXT     Optional. The URI of the artifact service, supported URIs: gs://<bucket name> for GCS       
                                  artifact service.
  --memory_service_uri TEXT       Optional. The URI of the memory service. - Use 'rag://<rag_corpus_id>' to connect to        
                                  Vertex AI Rag Memory Service. - Use 'agentengine://<agent_engine>' to connect to Agent      
                                  Engine   sessions. <agent_engine> can either be the full qualified resource   name
                                  'projects/abc/locations/us-central1/reasoningEngines/123' or   the resource id '123'.       
  --session_db_url TEXT           Deprecated. Use --session_service_uri instead.
  --artifact_storage_uri TEXT     Deprecated. Use --artifact_service_uri instead.
  --help                          Show this message and exit.
```

### API Documentation
Open `localhost:8000/docs` for complete API documentation.

## Agent Details
- **Agent Name**: `carbon_footprint_agent`
- **Model**: `gemini-2.0-flash`
- **Features**: Streaming responses, session management, architectural carbon analysis 
