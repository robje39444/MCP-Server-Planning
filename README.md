# MCP-Server-Planning
MCP Server Planning for Healthcare.gov API

 Building on my Module 4 API Planning document utilizing cognitive processing with the Human/AI Ensemble model learned in Dr Ron Fulbright's (USC UPSTATE) Applied AI course paired with the principles learned in Dr Grover Walters' (USC UPSTATE) Interoperability course focusing mainly on the Technical Layer & how data foundationally connects systems from an architecual standpoint. As AI continues to reshape this era, the Model Context Protocol Server is becoming more essential to interoperability and security!




Planning an MCP Server for the Healthcare.gov Content API
Model Context Protocol server design, using the public Healthcare.gov API

A. UNDERLYING API SELECTION
Chosen API
The public API selected is the HealthCare.gov Content API (Health category), documented at healthcare.gov/developers. It exposes the educational content of the Health Insurance Marketplace (articles, glossary terms, blog posts, questions, state pages and topics) as machine-readable JSON. It requires no API key and is read-only: every endpoint is an HTTP GET. Its published endpoint types are content objects (any page URL with .json in place of the trailing slash), content collections (/api/articles.json, /api/glossary.json, /api/blog.json, /api/questions.json, /api/states.json, /api/topics.json) and a site-wide content index (/api/index.json). Note: the API serves content only. It does not return plan or pricing data.
Purpose and suitability for an AI model
The purpose of the API is to let innovators, entrepreneurs and partners reuse official Marketplace content in new products and services. For this project, the MCP server will let an AI assistant (for example one linked from MyChart) answer patient questions about their coverage options, such as what a deductible is or what to do if they are uninsured, using authoritative, up-to-date government content instead of the model's memory. It suits exposure to an AI model for these reasons:
•	Read-only and keyless, so there are no credentials to leak and no risk of the model changing data.
•	Authoritative, plain-language content that is bilingual (English and Spanish), which reduces hallucination on a high-stakes topic.
•	Predictable JSON with small, well-defined fields (title, url, content, categories, tags, topics, lang), which maps cleanly onto MCP tool schemas.
•	Content updates on HealthCare.gov flow through automatically, so the server needs no data pipeline.
REST principles the MCP server will rely on
Resource identification: every piece of content is a uniquely identified resource addressed by a URI (for example /glossary/deductible/ becomes /glossary/deductible.json, and collections are addressed by content type at /api/{content-type}.json). The MCP server mirrors this by deriving its own resource URIs from the same path segments, so one upstream identifier maps to exactly one MCP identifier.
Statelessness: each request to the API is self-contained. No session, cookie or login is needed, and the server holds no client context between calls. The MCP server therefore carries every needed value (content type, slug, language, limit) in the parameters of each call, which keeps every tool execution independent and safe to retry.

B. MCP CAPABILITY MAPPING
Instead of mapping HTTP endpoints one-to-one, the server exposes three MCP capability categories. Because the upstream API is read-only, no capability performs a state-changing operation.
Tools (@mcp.tool): functions the model can execute
Tool	Input schema	Return type	Upstream call
search_content	query: str (required, 2–100 chars); content_type: enum (articles, glossary, blog, questions, states, topics; optional); language: "en" | "es" (default "en"); limit: int 1–25 (default 10)	Text list of matches: title, URL path and short summary	GET /api/index.json, filtered server-side
get_content_item	path: str (required, such as "/glossary/deductible/")	Text with title, language, categories and cleaned body	GET {path}.json
define_term	term: str (required); language: "en" | "es" (default "en")	Plain-language definition of the glossary term, or a list of close matches	GET /api/glossary.json
list_collection	content_type: enum (required); limit: int 1–50 (default 20); offset: int ≥ 0 (default 0)	Paged list of titles and URL paths	GET /api/{content_type}.json
Resources (@mcp.resource): read-only data the model can read
Resource URI	Content	Maps to GET request
healthcare://index	Abridged index of all site content	/api/index.json
healthcare://glossary	Full insurance glossary	/api/glossary.json
healthcare://glossary/{slug}	One glossary term	/glossary/{slug}.json
healthcare://articles/{slug}	One article	/{slug}.json
healthcare://topics	Content organized by topic	/api/topics.json
Static or slowly changing resources (the index and glossary) are cached in memory with a time-to-live (for example one hour). The index is large, so fetching it once and caching it is the recommended approach, and caching also keeps the server polite to a public service with no published rate limit.
Prompts (@mcp.prompt): user-facing templates
Prompt	Arguments	How it guides the model
explain-insurance-term	term, language	Instructs the model to call define_term first, explain the result at an eighth grade reading level, and not to guess a definition the tool did not return.
coverage-options-check-in	insurance_status (uninsured, job-based, Medicaid/CHIP, other), state, language	Asks the patient for the missing details one at a time, then tells the model which tools and resources to use to find relevant guidance.
find-marketplace-guidance	topic, content_type (optional)	Tells the model to run search_content, choose the best result, and read it with get_content_item before answering.
Each prompt states the expected input format and the required tool order before any tool is invoked, so the model knows what context it needs and what the tool will return.
MCP protocol principles
•	JSON-RPC 2.0 transport standard: all MCP traffic is JSON-RPC messages. The client calls tools/list, tools/call, resources/list, resources/read, resources/templates/list, prompts/list and prompts/get. The decorators generate the method handlers and the JSON Schema that tools/list returns, so the model discovers each tool's name, description and input schema at runtime.
•	Resource URI structure: URIs follow healthcare://{collection}/{slug}. Fixed URIs (healthcare://glossary) return whole collections, and URI templates (healthcare://glossary/{slug}) let the model request a single fragment without downloading the full set. Collections and slugs match the upstream paths, which makes the URIs predictable and discoverable.
•	Transport: the server will be developed and tested with standard input/output (the host launches the server as a local subprocess and exchanges JSON-RPC over stdin and stdout; no network port or authentication is needed). For a shared deployment, such as a service reachable from a MyChart-linked assistant, it will run on streamable-http (a single /mcp HTTP endpoint, with optional streamed responses), configured as stateless to match the stateless design. SSE is not used, because it is the older HTTP transport that streamable-http supersedes.

C. INTERACTION DATA FLOW
Sequence of communication
1.	Initialize: the MCP Host (the AI application) starts its MCP Client, which connects to the server and exchanges an initialize request and capability list.
2.	Discover: the client calls tools/list, resources/list and prompts/list. The host places the tool descriptions and schemas in the model's context.
3.	Decide: the user asks a question (for example, "What is a premium tax credit?"). The model chooses a tool and emits arguments.
4.	Call: the client sends a JSON-RPC tools/call request to the server.
5.	Validate and fetch: the server validates the arguments, then makes an asynchronous HTTPS GET to the Healthcare.gov API.
6.	Respond: the server converts the JSON into MCP content and returns the JSON-RPC result. The client passes it to the model, which writes the final answer for the user.
Asynchronous HTTP and statelessness
Tool functions are declared async def and use httpx.AsyncClient with an explicit timeout, so a slow upstream response never blocks other requests. A single shared client (created at server start) is reused for connection pooling, but it holds no user data. Every tool execution is independent: it uses only the arguments it receives plus read-only cached public content, and it writes nothing. Any call can be repeated or run concurrently with identical results, which matches the stateless REST design and the stateless streamable-http setting.

Validation flow
1.	The JSON-RPC message is parsed. A malformed message is rejected with a protocol-level error.
2.	The arguments are validated against the JSON Schema generated from the function signature (types, enums, ranges). Failing arguments never reach the REST call.
3.	Additional rules that the schema cannot express (for example, a path must start with "/" and must not contain "..", and the host is fixed to www.healthcare.gov) are checked inside the function body.
4.	Only validated values are used to build the downstream URL.
Decorator implementation (pseudocode)
The tool description comes from the docstring, and the parameter schema comes from the type hints and Field metadata. The model reads both through tools/list.
 
Mapping REST JSON to MCP responses
The upstream response fields (title, url, content, categories, tags, topics, lang, es-title, bite) are not passed through raw. The server keeps only what the model needs, converts the HTML body to plain text, truncates very long bodies (with a note that the full page is at its URL), and returns a short, labeled text block as the MCP Text Content result: title, language, category, summary, source URL. Lists are numbered so the model can refer to an item by number. Spanish fields (es-title, es-bite) are used when language is "es", with a null check that falls back to English when no translation exists.

Error propagation
Upstream failures are caught inside the tool and returned as readable text with the tool result marked as an error, rather than letting the exception become an opaque protocol failure. This gives the model something it can act on.
Upstream condition	Message returned to the model
HTTP 500 or 503	"HealthCare.gov is temporarily unavailable (error 500). No data was retrieved. Tell the user the service is having problems and suggest trying again later. Do not invent an answer."
HTTP 404	"No content was found at that path. Use search_content to find a valid path, then call get_content_item again."
Timeout or network error	"The request to HealthCare.gov timed out. One retry is reasonable."
Unexpected JSON shape	"HealthCare.gov returned data in an unexpected format. Report that the lookup failed."
Server-side logs record the status code and request path but never include user-provided personal information.

D. PROMPT CONTEXT & PARAMETER EXTRACTION
Form handling equivalent for an AI interface
In a web app, a form collects and validates input. Here, the @prompt templates play that role: they structure the conversation, so the model (and user) supply the required parameters before a tool runs.
•	Explicit required fields: coverage-options-check-in lists what is needed (insurance status, state, preferred language) and instructs the model to ask for any missing item, one question at a time, instead of guessing.
•	Allowed values: prompts name the valid options (for example en or es, or the six content types) so the model produces values that pass the tool schema.
•	Extraction guidance: prompts tell the model how to turn a free-text request into parameters (for example, "my deductible question" becomes term="deductible"). The same pattern would apply to quantities, timing and sources if the server were extended to a production-line scenario.
•	Ordering: prompts state the sequence (search, then read, then answer) so the model has the context it needs before calling a tool.
•	Privacy: prompts tell the model not to request names, member IDs or other personal health information, since none is needed for public content.

Validation logic in tools and user-friendly errors
Schema validation (types, enums, length and range limits) catches most malformed input automatically. Further checks in the function body cover rule the schema cannot express. If the model supplies bad data, the tool returns a corrective message rather than a stack trace.
Each message names the problem, the allowed values and the next step, so the model can correct itself without asking the user to troubleshoot.
Resource safety: separation of concerns
•	Prompts only request information. A prompt returns instruction text and never calls the API, so it has no side effects. Its job is to elicit the parameters and describe which tool to use.
•	Tools perform operations. Only tools contact the upstream API. In this design every tool is a read (GET), since the Healthcare.gov Content API offers no write endpoints. The server exposes no POST or PUT tools. If a future API needed state-changing operations, they would live in separate, clearly named tools with explicit confirmation by the user and the host, never inside a prompt or resource.
•	Resources are read-only. Resources only return data and are mapped exclusively to GET requests.
•	Fixed upstream host and read-only access: the server builds URLs only on www.healthcare.gov, which prevents the model from steering requests to other sites. No credentials are stored.

E. TECHNOLOGY STACK
Layer	Technology	Role
Language	Python 3.11 or later	Server implementation
MCP library	MCP Python SDK (mcp package) with its FastMCP interface; fastmcp is a compatible alternative	@tool, @resource and @prompt decorators, JSON-RPC handling, schema generation
Server runtime	The SDK's built-in runner (standard input/output for development, streamable-http for deployment, served by Uvicorn)	Runs the server; FastAPI is not required because MCP supplies the single endpoint
REST calls	httpx (async)	Asynchronous GET requests to Healthcare.gov
Validation	Pydantic (used by the SDK)	Input schemas and range checks
HTML cleaning	beautifulsoup4 or the standard-library HTML parser	Converts the HTML content field to plain text
Caching	In-memory TTL cache (for example cache tools)	Caches the index and glossary
Testing	pytest, pytest-asyncio, respx; MCP Inspector and the SDK client	Unit tests with mocked HTTP and integration tests as an MCP client

F. IMPLEMENTATION STEPS
1.	Project setup and environment configuration: create the repository and a virtual environment, install mcp, httpx, pydantic and test packages, and define configuration values (base URL, timeout, cache TTL, transport). Confirm the live endpoints respond.
2.	Implement the @tool decorators: build search_content, get_content_item, define_term and list_collection, with schemas, docstrings, HTML-to-text conversion and the error-to-message mapping.
3.	Define the @resource decorators: add the healthcare:// URIs and templates, backed by the cache for the index and glossary.
4.	Create the @prompt templates: write explain-insurance-term, coverage-options-check-in and find-marketplace-guidance, including the required-field lists and tool ordering.
5.	Integration testing with an MCP test client: run the server over standard input/output, connect with the MCP Inspector and the SDK client, and exercise tools/list, tools/call, resources/read and prompts/get. Test the error paths (404, simulated 500, timeout, invalid arguments), and repeat the checks over streamable http.
6.	Final review and documentation of the server contract: document every tool, resource and prompt (name, description, schema, return format, errors), the transport and run commands, the caching and rate-limit behavior, and the limitation that no plan or pricing data is available. Review with stakeholders at governance meeting before connecting it to the MyChart App. Set up a command center to monitor issues once the system is live.

