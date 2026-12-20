---
name: conversational-analytics-api
description: Use this skill when you need to build AI-powered chat interfaces (data agents) that query Looker data using natural language via the Gemini Data Analytics API.
---

# Gemini Data Analytics API (Conversational Analytics) with Looker

This skill enables agents to assist users in building AI-powered chat interfaces (data agents) that query Looker data using natural language via the Gemini Data Analytics API (formerly Conversational Analytics API).

## Overview
The Gemini Data Analytics API (`geminidataanalytics.googleapis.com`) allows developers to build "data agents" that can answer natural language questions about structured data in Looker Explores. It leverages Gemini to translate user questions into Looker queries.

## 1. Prerequisites & Setup
### Enable APIs
- [cloudaicompanion API](https://console.cloud.google.com/apis/library/cloudaicompanion.googleapis.com)
- [Gemini Data Analytics API](https://console.cloud.google.com/apis/library/geminidataanalytics.googleapis.com)
- [Vertex AI API](https://console.cloud.google.com/apis/library/aiplatform.googleapis.com)

### Required IAM Roles
- **Gemini Data Analytics Data Agent Creator** (`roles/geminidataanalytics.dataAgentCreator`): To create and manage agents.
- **Gemini for Google Cloud User** (`roles/cloudaicompanion.user`): To interact with agents.
- **Looker Instance User** (`roles/looker.instanceUser`): For Google Cloud Core instances.
- **Looker Role**: The user must have a Looker role with the `gemini_in_looker` permission for the relevant models.

## 2. Connecting to Looker Data Source
A data agent needs a connection to one or more Looker Explores.

### Authentication Methods
1.  **OAuth Client Credentials**: Recommended for service-to-service communication.
2.  **Access Token**: Useful for short-lived sessions or specific user contexts.

### Client Initialization
```python
from google.cloud import geminidataanalytics_v1beta as geminidataanalytics

data_agent_client = geminidataanalytics.DataAgentServiceClient()
data_chat_client = geminidataanalytics.DataChatServiceClient()
```

### Data Source Configuration (Python SDK Example)
```python
# Define Looker Explore Reference
looker_explore = geminidataanalytics.LookerExploreReference()
looker_explore.looker_instance_uri = "https://your_company.looker.com"
looker_explore.lookml_model = "sales_model"
looker_explore.explore = "orders"

# Configure Credentials
credentials = geminidataanalytics.Credentials()
credentials.oauth.secret.client_id = "YOUR_CLIENT_ID"
credentials.oauth.secret.client_secret = "YOUR_CLIENT_SECRET"

# Set Datasource References
datasource_references = geminidataanalytics.DatasourceReferences()
datasource_references.looker.explore_references = [looker_explore]
```

## 3. Creating a Data Agent
A data agent combines the data source with instructions and context.

### Key Components
- **System Instructions**: Define business logic, response formatting, and persona (see section 5).
- **Golden Queries (Authored Context)**: Provide examples of natural language questions paired with their correct Looker queries to improve accuracy.

### Looker Golden Query Example
```python
looker_golden_queries = [
    geminidataanalytics.LookerGoldenQuery(
        natural_language_questions=[
            "What are the major airport codes and cities in CA?",
            "Can you list the cities and airport codes of airports in CA?",
        ],
        looker_query=geminidataanalytics.LookerQuery(
            model="airports",
            explore="airports",
            fields=["airports.city", "airports.code"],
            filters=[
                geminidataanalytics.LookerQuery.Filter(field="airports.major", value="Y"),
                geminidataanalytics.LookerQuery.Filter(field="airports.state", value="CA"),
            ],
        ),
    )
]
```

### Published Context & Creation
```python
published_context = geminidataanalytics.Context(
    system_instruction="Think like an Analyst",
    datasource_references=datasource_references,
    looker_golden_queries=looker_golden_queries, # Optional
)

data_agent = geminidataanalytics.DataAgent(
    data_analytics_agent=geminidataanalytics.DataAnalyticsAgent(
        published_context=published_context
    ),
)

request = geminidataanalytics.CreateDataAgentRequest(
    parent="projects/PROJECT_ID/locations/LOCATION",
    data_agent_id="my-looker-agent",
    data_agent=data_agent,
)
operation = data_agent_client.create_data_agent(request=request)
```

## 4. Interaction (Chat)
Users interact with the agent via the `Chat` method.

### [Stateful] Chat with Conversation Reference
Maintains history and uses a pre-created conversation.
```python
conversation_reference = geminidataanalytics.ConversationReference(
    conversation=data_chat_client.conversation_path(PROJECT_ID, LOCATION, CONVERSATION_ID),
    data_agent_context=geminidataanalytics.DataAgentContext(
        data_agent=data_chat_client.data_agent_path(PROJECT_ID, LOCATION, AGENT_ID),
        credentials=credentials, # Required for Looker
    ),
)

request = geminidataanalytics.ChatRequest(
    parent=f"projects/{PROJECT_ID}/locations/{LOCATION}",
    messages=[geminidataanalytics.Message(user_message=geminidataanalytics.UserMessage(text="Sales in CA?"))],
    conversation_reference=conversation_reference,
)
stream = data_chat_client.chat(request=request)
```

### [Stateless] Chat with Inline Context
Useful for testing or one-off queries without a persistent agent.
```python
request = geminidataanalytics.ChatRequest(
    inline_context=published_context,
    parent=f"projects/{PROJECT_ID}/locations/{LOCATION}",
    messages=[geminidataanalytics.Message(user_message=geminidataanalytics.UserMessage(text="Total orders?"))],
)
# Note: For Looker with Inline Context, pass credentials inside datasource_references
request.inline_context.datasource_references.looker.credentials = credentials
```

## 5. System Instructions (Analyst Persona)
Using a YAML template for `system_instruction` is highly recommended to guide the agent.

```yaml
- system_instruction: >-
    You are an expert sales analyst for an e-commerce store.
- tables:
    - table:
        - name: sales_model.orders
        - description: orders data.
        - fields:
            - field:
                - name: status
                - description: order status (complete, shipped, etc.)
        - measures:
            - measure:
                - name: profit
                - description: raw profit
                - exp: cost - earnings
```

## 6. Best Practices & Optimization
- **Robust LookML**: Ensure Explores have clear `description`, `label`, and `view_label` tags.
- **Use Golden Queries (Keep `system_instruction` Focused)**: Provide 5-10 live-verified queries in `looker_golden_queries` rather than embedding raw JSON query dumps inside `system_instruction`. Reserve `system_instruction` for business definitions, metric disambiguation, default timeframes, visualization preferences, and response style.
- **Controlling Visualizations via `system_instruction` vs. Client-Side Vega-Lite Theming**:
  - **What `system_instruction` can control**: Whether to emit a chart (e.g., suppress charts on single-value KPI questions), preferred chart types (`column`, `bar`, `line`, `area`, `scatter`, `pie`, `donut`, `heatmap`), grouping/stacking (`grouped`, `stacked`, `normalize`), dual-axis vs. small-multiple faceting, sort order, top-N limits / "Other" tail collapsing (up to 60 categories), and requesting reference/target threshold lines or conditional benchmark coloring (which triggers Python/Altair layered chart generation).
  - **What `system_instruction` cannot customize**: Custom brand color palettes, custom fonts, and CSS layout on standard Looker CA charts (standard chart templates do not expose color or font parameters, Looker UI containers enforce fixed padding and axis sizing, and chart payloads are capped at 1,000 rows). For strict brand theming in custom applications, apply client-side overrides to `systemMessage.chart.vegaConfig` (see Section 8).
- **Keep `datasource_references` / `agent.sources` Aligned with Golden Queries**: Every Explore referenced by `looker_golden_queries` must be explicitly included in `datasource_references.looker.explore_references` (or Looker `agent.sources`). Golden queries targeting an Explore absent from the agent's configured sources are ignored.
- **Analysis Options**: Enable `python` in `AnalysisOptions` for advanced data processing (e.g., forecasting).
- **IAM Management**: Use `data_agent_client.set_iam_policy` to share agents with specific users or groups.

## 7. Troubleshooting
- **Permission Denied**: Check Google Cloud IAM roles and Looker `gemini_in_looker` permissions.
- **Low Accuracy**: Refine `system_instruction` or add more `looker_golden_queries`.
- **Connection Errors**: Verify `looker_instance_uri` and ensure network connectivity (e.g., PSC/VPC-SC).
- **GCP Security Controls Boundary (Cloud Audit Logging, CMEK, VPC-SC)**: Cloud Audit Logging, CMEK, and VPC Service Controls configured for `geminidataanalytics.googleapis.com` govern only the GCP Conversational Analytics API plane (`DataAgent` context/instructions and `Conversation` history stored in GCP). When targeting **Looker (original)**, the Looker instance itself sits outside GCP VPC-SC and does not emit GCP Cloud Audit Logs or use customer GCP CMEK. VPC-SC perimeter enforcement across the Looker instance requires **Looker (Google Cloud core)** (`looker.googleapis.com`), and private-IP Looker Core connections (`privateLookerInstanceInfo`) have documented CMEK/VPC-SC restrictions.

## 8. Processing the API Response

The Gemini Data Analytics API streams responses as structured messages. The response object contains a `systemMessage` field, which can hold different types of content as the conversation progresses.

### API Response Structure

The `systemMessage` typically contains one of the following:

#### 1. Text Messages (`systemMessage.text`)
Used for thoughts, progress updates, and the final response.
- `parts`: An array of strings containing the message content.
- `textType`: An enum indicating the type of text:
    - `THOUGHT`: The agent's reasoning process.
    - `PROGRESS`: Background steps being taken (e.g., "Fetching data").
    - `FINAL_RESPONSE`: The final answer to the user's question.

> [!TIP]
> To improve UI readability, it is recommended to group sequential `THOUGHT` and `PROGRESS` messages in the UI to avoid clutter.

#### 2. Data Messages (`systemMessage.data`)
Used to return query definitions and data results.

##### A. Query Reference
When the agent determines a query to run, it emits a `query` object:
```json
{
  "query": {
    "name": "top_selling_products",
    "looker": {
      "model": "basic_ecomm",
      "explore": "basic_order_items",
      "fields": ["basic_products.name", "basic_order_items.count"],
      "sorts": ["basic_order_items.count desc"],
      "limit": "10",
      "filters": [
        {
          "field": "basic_users.state",
          "value": "California"
        }
      ]
    }
  }
}
```
> [!IMPORTANT]
> Note that `filters` is an **Array of objects** (with `field` or `name` and `value` properties). When generating Looker Explore URLs from this data, ensure you iterate over the array and construct the URL parameters as `&f[field_name]=value`.

##### B. Data Results
When the query completes, the agent emits the result data:
```json
{
  "result": {
    "data": [
      {
        "basic_products.name": "Product A",
        "basic_order_items.count": 5.0
      }
    ],
    "name": "top_selling_products",
    "schema": {
      "fields": [
        {
          "name": "basic_products.name",
          "type": "string",
          "displayName": "Name"
        },
        {
          "name": "basic_order_items.count",
          "type": "count",
          "displayName": "# of Order Items",
          "value_format": "$#,##0.00"
        }
      ]
    }
  }
}
```

#### 3. Chart Messages (`systemMessage.chart`)
Contains visualization configurations.
- `vegaConfig`: A JSON object (`Struct`) containing the Vega-Lite v5 specification for rendering the chart (capped at 1,000 data rows). Because `system_instruction` cannot apply custom brand color palettes or fonts to standard CA chart templates, custom web and embed applications requiring strict visual branding should intercept `vegaConfig` and deep-merge a custom Vega-Lite `config` / `theme` object (e.g., `config.range.category`, `config.font`, `config.axis`) before passing the spec to `vega-embed`.
- `image`: May contain a generated PNG image of the chart.

### Data Processing Best Practices
- **Schema-aware Formatting**: The `schema.fields` array in the data result may contain `value_format` strings (e.g., for currency or percentages). Production applications should use these format strings to render table values correctly.
- **Heuristic Fallback**: If `value_format` is missing, fall back to checking the field name for keywords like `"price"`, `"revenue"`, or `"cost"` to apply currency formatting.

## 9. Regional Endpoint Control & Direct Gemini Enterprise A2A Registration

### Explicit Multi-Regional Endpoint Routing (`geminidataanalytics.{us,eu}.rep.googleapis.com`)
When a Looker (Google Cloud core) instance is hosted in a region where Looker's internal Conversational Analytics proxy is not locally enabled (for example, `australia-southeast1`), connect directly to the **US or EU Multi-Regional Endpoint** using `google.api_core.client_options.ClientOptions`:
- Always use `.us.rep.googleapis.com` (`locations/us`) or `.eu.rep.googleapis.com` (`locations/eu`)—not `us-geminidataanalytics.googleapis.com` or unlaunched single-region endpoints outside US/EU.
- **Data Residency Scope**: Per the Conversational Analytics API data-residency specification, **Looker** data sources on regional/multi-regional endpoints provide **Data-at-Rest** residency (whereas **BigQuery** sources cover both At-Rest and In-Use jurisdictional ML processing).

```python
from google.api_core.client_options import ClientOptions
from google.cloud import geminidataanalytics_v1beta as geminidataanalytics

# Route explicitly to the US multi-regional endpoint
client_options = ClientOptions(api_endpoint="geminidataanalytics.us.rep.googleapis.com")
data_agent_client = geminidataanalytics.DataAgentServiceClient(client_options=client_options)
data_chat_client = geminidataanalytics.DataChatServiceClient(client_options=client_options)

# Use locations/us (or locations/eu with geminidataanalytics.eu.rep.googleapis.com)
PARENT = f"projects/{PROJECT_ID}/locations/us"
```

### A2A Registration Patterns for Gemini Enterprise (Service-Account vs. User OAuth)
Curated Looker agents can be mirrored into the Gemini Data Analytics API as stateful `DataAgent` resources (`projects/<PROJECT_ID>/locations/us/dataAgents/<AGENT_ID>`), which expose an A2A card (`GET https://geminidataanalytics.us.rep.googleapis.com/v1beta/projects/<PROJECT_ID>/locations/us/dataAgents/<AGENT_ID>/v1/card`) and streaming A2A endpoint:
- **Service-Account / IAM-Only Data Agents (Direct `a2aAgentDefinition`)**: When all viewers share a uniform service-account or OAuth client credential stored in the `DataAgent` / Looker connection and **per-user Looker OAuth is not required**, you can register the GDA A2A card directly in **Gemini Enterprise (Discovery Engine)** via `a2aAgentDefinition.jsonAgentCard` using `service-<PROJECT_NUM>@gcp-sa-discoveryengine.iam.gserviceaccount.com` (`roles/geminidataanalytics.dataAgentUser`).
- **Per-User Looker OAuth in Gemini Enterprise (Requires Looker Publish or ADK Bridge)**: Direct `a2aAgentDefinition` registration against GDA A2A endpoints **cannot** carry both Google Cloud IAM bearer auth (required on `*.googleapis.com` HTTP `Authorization` headers) and a user's Looker OAuth token (required inside A2A request metadata under `https://www.googleapis.com/gemini-enterprise/a2a/extensions/authorizations/v1` -> `looker_auth.access_token`). Setting Custom OAuth on a direct `a2aAgentDefinition` sends the Looker token on the outer HTTP header and fails with `401`. For per-user Looker OAuth in Gemini Enterprise, use either:
  1. **Looker's Built-In "Publish to Gemini Enterprise" Workflow (Preview)**: Supported for Public IP Looker instances (not yet supported for Looker Core private or hybrid IP network connections).
  2. **Native ADK Bridge (`--registration-type adk` on Vertex AI Agent Engine)**: Deploy a lightweight ADK wrapper (see the `ca-adk-streaming` skill) that receives the user's Looker OAuth token from ADK session state and forwards it to GDA with Google IAM transport credentials.

## 10. Embed Architecture, Credential Scoping & Explore Isolation

In custom web applications and embedded portals where users interact with Looker Conversational Analytics:
- **User-Scoped vs. Service Account Credentials**: When per-viewer row-level security (`access_filter`), column masking, or model permissions must be enforced, pass a **user-scoped Bearer token** (obtained via `login_user(looker_user_id)` for embed users or cookieless session token exchange) when routing chat requests to Looker (`POST /api/4.0/conversational_analytics/chat`) or the Gemini Data Analytics API. Shared service account or OAuth client credentials remain suitable when all viewers share a uniform data access tier.
- **Enforcing Row-Level Security & Field Permissions**: Passing an embed user's Bearer token ensures Looker evaluates that viewer's `access_filter` rules, user attributes, and model grants when translating and executing queries.
- **Required Embed Permissions**: When authenticating as an embed user, the assigned Looker role must include:
  - `gemini_in_looker`
  - `chat_with_agent`
  - `chat_with_explore` (only if ad-hoc Explore-level conversational querying is desired; omit to lock users to curated agents)
- **Agent Group Sharing**: When using user-scoped embed tokens, grant the Embed User Group `view` access to the Conversational Analytics agent (via the Looker UI or `create_content_metadata_access` on the agent's `content_metadata_id`).

### Scoping Curated Explores & Models for Embedded Users
- **Dual-Role Model Set Split**: All Conversational Analytics permissions (`gemini_in_looker`, `chat_with_agent`, `chat_with_explore`) are model-specific. Assign embed users two separate Roles—a **Dashboard Role** (`access_data` + `see_lookml_dashboards` / `see_user_dashboards`, omitting `gemini_in_looker`) bound to legacy dashboard models, and an **AI Role** (`access_data` + `gemini_in_looker` + `chat_with_agent`) bound strictly to curated `ai_*.model.lkml` models—so embedded dashboards keep working while CA only sees approved models.
- **Curated-Agent-Only RBAC (`chat_with_agent` Without `chat_with_explore` or `explore`)**: Granting `chat_with_agent` while withholding `chat_with_explore` and `explore` blocks ad-hoc Explore chat and agentless `POST /api/4.0/conversations` calls, restricting embedded users strictly to curated Data Agents (1–5 Explores, instructions, and Golden/Verified Queries). For embedded dashboards backed by wide legacy Explores, disable Dashboard Agents (`enabled_dashboard_agent: false` in LookML or `?ca_chat=false` on the **target dashboard URL**—e.g., `/embed/dashboards/<id>?ca_chat=false`, not on the outer `/login/embed/` signed query string) so viewers with `chat_with_agent` cannot run exploratory follow-ups on uncurated dashboard Explores.
- **Binding `hidden: yes` + `fields:` Curated Explores via `POST /api/4.0/agents`**: Setting `hidden: yes` on an Explore removes it from human UI menus and the browser Agent Explore picker, yet `POST /api/4.0/agents` (`create_agent`) and LookML `agent:` definitions accept `hidden: yes` Explores and query them at runtime. Pair this with Explore-level `fields: [curated_set*]` (which strips unapproved fields at LookML compile time) and `required_access_grants` for deterministic schema isolation.
- **Next-Gen Explore UI Entry Point**: Looker's Next-Gen Explore UI does not render the classic Explore "Start a conversation" handoff link; embedded portals using Next-Gen Explore should surface a dedicated button or route to their curated Data Agent chat view.
- **Dashboard Agent `"You don't have access to the data used by this dashboard."` & Disabled `Manage agent`**: For non-admin users (including embedded dashboard editors with `save_agents`), Looker validates `access_data` (or `develop` in Dev Mode) against **every** LookML model referenced across all dashboard tabs—including errored tiles, merged query components, and dashboard filters. If even one tile or filter points to an ungranted, renamed, or deleted model, **Manage agent** is disabled and chat is locked (whereas Looker Admins bypass this check). Inspect all tiles, merged queries, and dashboard filters against the user's Model Set to resolve.
