# MCP-SERVER-PLANNING

## A. Underlying API Selection
The selected public API is the Art Institute of Chicago API. The API provides access to artwork records, artists, collections, images, exhibitions, departments, and related museum data. The API is suitable for MCP integration because it provides consistent JSON responses, publicly documented endpoints, searchable resources, and unique identifiers.

The original RESTful application allowed users to search for artworks, retrieve details for specific artwork records, and view returned metadata. The MCP server builds upon that design by exposing those capabilities to an AI system through MCP tools, resources, and prompts.

Resource identification is achieved through unique artwork identifiers. Statelessness is maintained because each request contains all information needed for processing and does not rely on previous requests.
REST API CRUD Extension
The original design primarily used GET operations. To satisfy full CRUD requirements, a planned favorites service will be added. Endpoints include GET /artworks, GET /artworks/{id}, POST /favorites, PUT /favorites/{id}, and DELETE /favorites/{id}. The favorites resource represents user-saved artwork records maintained by the application backend.

## B. MCP Capability Mapping
The MCP server will expose functionality from the Art Institute of Chicago API through MCP Tools, Resources, and Prompts, allowing an AI model to interact with artwork data using standardized MCP concepts rather than calling REST endpoints directly. This approach creates a semantic layer between the AI model and the underlying API while maintaining the RESTful principles defined in the original application design. 
 
TOOLS (@tool) 
search_artworks(keyword, result_limit): Searches artwork collections and returns artwork records. 
get_artwork(artwork_id): Retrieves detailed artwork metadata. 
create_favorite(artwork_id, notes): Creates a favorite artwork record. 
update_favorite(favorite_id, notes): Updates an existing favorite artwork record. 
delete_favorite(favorite_id): Removes a favorite artwork record. 
 
RESOURCES (@resource) 
artwork://collection 
artwork://featured 
artwork://{id} 
These resource URIs provide a structured and discoverable mechanism for the model to request specific data fragments. Internally, the MCP server maps these resources to Art Institute of Chicago API GET requests and transforms the resulting JSON responses into MCP-compatible formats. 
 
PROMPTS (@prompt) 
artwork-search 
artwork-details 
favorite-artwork 
These prompts function as conversational forms that collect and structure user input before tool execution occurs. 
 
MCP Protocol Principles 
This design follows Model Context Protocol principles by separating prompts, tools, and resources into distinct responsibilities. Communication between the MCP Client and MCP Server uses JSON-RPC 2.0. Rather than issuing traditional REST requests directly, the AI model sends a structured JSON-RPC request identifying the tool to execute and the required parameters. 
 
Transport Method 
The MCP implementation will use Streamable HTTP transport. Streamable HTTP supports communication between MCP clients and servers using standard web technologies while maintaining compatibility with JSON-RPC messaging. The MCP client sends a JSON-RPC request over Streamable HTTP, the MCP server processes the request, executes the selected tool or resource request, and returns the response through the same transport channel. This approach provides reliable interoperability between AI systems and external REST services. 

## C. Interaction Data Flow
Step 1: User submits a request to an AI host.
Step 2: MCP client forwards a JSON-RPC request.
Step 3: MCP server validates schema requirements.
Step 4: Appropriate MCP tool is selected.
Step 5: Tool executes asynchronous HTTP requests using httpx.
Step 6: Art Institute API returns JSON.
Step 7: MCP server transforms responses into model-friendly output.
Step 8: Results are returned to the AI and user.

Example JSON-RPC Request:
{
 "jsonrpc":"2.0",
 "method":"tools/call",
 "params":{"name":"search_artworks","arguments":{"keyword":"Monet"}}
}

Every request remains stateless and independently executable.
Decorator Implementation Details
Example pseudocode:
@tool(description="Search artworks")
async def search_artworks(keyword:str,result_limit:int=10):
    response = await httpx.get(API_URL, params={"q":keyword})
    return response.json()

Each tool includes parameter schemas, required fields, validation logic, documentation, asynchronous communication, and structured return types.
Statelessness Handling: The MCP server will maintain stateless processing by requiring all necessary information to be provided in each tool request. For example, the get_artwork() tool receives the artwork identifier as a parameter and does not rely on data stored from previous conversations or requests. Similarly, the search_artworks() tool uses only the keyword and result limit supplied in the current JSON-RPC request. This ensures that every tool execution remains independent, reproducible, and scalable.
Data Validation Flow: When a JSON-RPC request arrives, the MCP server first validates the request structure against the tool schema. Required parameters are checked for presence, data types are verified, and acceptable value ranges are confirmed. For example, the artwork_id parameter must be numeric, and result_limit must be a positive integer within an allowed range. If validation fails, the MCP server returns a user-friendly error message and does not call the downstream REST API. Only requests that pass validation proceed to the asynchronous httpx request that retrieves data from the Art Institute of Chicago API.
Asynchronous Processing: After validation succeeds, the selected MCP tool executes an asynchronous HTTP request using httpx. The server awaits the response, converts the returned JSON into an MCP-compatible format, and sends structured output back to the MCP client and AI host.

## D. Prompt Context and Parameter Extraction
Prompt templates gather keywords, artwork identifiers, notes, and result limits through conversation.

Example Prompt Template:
Artwork Search Prompt
Please provide an artist name, artwork title, or search keyword. Optionally provide a maximum result limit.

Extracted Parameters:
keyword
result_limit
artwork_id
notes

If parameters are missing, the model requests clarification before tool execution.
Validation Logic and User-Friendly Errors
Validation confirms required parameters exist and meet format requirements. Empty keywords are rejected. Non-numeric artwork identifiers are rejected. Invalid ranges trigger correction messages.

Example responses:
Please provide a valid artwork ID.
Please provide a positive result limit.
A search keyword is required before continuing.
MCP Protocol Principles
The server uses JSON-RPC 2.0 as the communication standard. Requests are exchanged through Streamable HTTP transport. Resources are exposed through URI structures such as artwork://featured and artwork://12345. The design allows models to discover and retrieve specific information fragments while keeping tool execution independent from prompts.
Dynamic Context and Error Handling
JSON responses from the REST API are mapped into MCP-compatible results. HTTP 404 responses return resource-not-found messages. HTTP 500 responses are converted into readable error messages such as: The artwork service is temporarily unavailable. Please try again later. Validation errors produce correction guidance rather than raw exception messages.
Resource Safety and Separation of Concerns
Prompts collect information only. Prompts never modify application state. Tools perform retrieval and state-changing operations including GET, POST, PUT, and DELETE requests. Resources provide read-only information. This separation aligns with MCP architectural best practices.

## E. Technology Stack
Programming Language: Python 3
MCP Framework: FastMCP
Server Framework: FastAPI
REST Communication: httpx
Transport: Streamable HTTP
Data Format: JSON
Protocol: JSON-RPC 2.0
Testing Tools: MCP Test Client
Version Control: Git and GitHub
External Data Source: Art Institute of Chicago API

## F. Implementation Steps
The MCP server will be developed using a structured, chronological implementation process. 
 
Step 1: Project Setup and Environment Configuration 
Create the GitHub repository named mcp-server-planning. Configure a Python virtual environment and install required dependencies including FastMCP, FastAPI, and httpx. Establish the project directory structure and configure version control using Git. 
 
Step 2: Implement @tool Decorators 
Develop the primary MCP tools including search_artworks(), get_artwork(), create_favorite(), update_favorite(), and delete_favorite(). Define parameter schemas, return types, validation logic, and asynchronous HTTP communication with the Art Institute of Chicago API. 
 
Step 3: Define @resource Decorators 
Create MCP resources including artwork://collection, artwork://featured, and artwork://{id}. Configure the resources to provide discoverable, read-only access to artwork data and support retrieval of static or frequently requested information from the underlying REST API. 
 
Step 4: Create @prompt Templates 
Develop prompt templates that guide user interactions and collect required parameters before tool execution. Prompts will include artwork-search, artwork-details, and favorite-artwork workflows. 
 
Step 5: Integrate REST API Communication 
Connect MCP tools and resources to the Art Institute of Chicago API using asynchronous httpx requests. Configure response transformation logic to convert returned JSON into MCP-compatible results. 
 
Step 6: Develop Validation and Error Handling 
Implement schema validation, parameter validation, user-friendly error messages, logging, and exception handling. Ensure invalid requests are rejected before downstream API calls occur. 
 
Step 7: Integration Testing Using an MCP Test Client 
Perform end-to-end testing using an MCP test client. Verify tool execution, resource retrieval, prompt behavior, JSON-RPC messaging, parameter validation, and error handling workflows. 
 
Step 8: Final Review and Documentation of the Server Contract 
Review all tools, resources, prompts, schemas, and communication workflows. Document expected inputs, outputs, validation requirements, resource URIs, transport configuration, and JSON-RPC interactions. Finalize repository documentation and deployment 
