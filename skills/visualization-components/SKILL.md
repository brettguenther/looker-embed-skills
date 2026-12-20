---
name: visualization-components
description: This skill enables agents to assist users in building custom, high-performance data experiences using Looker's React-based visualization components.
---

# Looker Visualization Components

This skill enables agents to assist users in building custom, high-performance data experiences using Looker's React-based visualization components.

## Overview
Looker Visualization Components offer a suite of React primitives to render Looker charts client-side. Unlike iframe-based embedding, these components offer:
- **Performance**: No iframe overhead; faster rendering and interactions.
- **Customization**: Deep control over chart configuration and the ability to swap default charts with custom React components.
- **Seamless Integration**: Fully integrates with Looker's design system (`@looker/components`).

## 1. Installation
Install the core library along with its peer dependencies.

```bash
npm install @looker/visualizations @looker/components-data @looker/components @looker/sdk styled-components react react-dom
```

## 2. Core Architecture
The system relies on a data-loading layer and a rendering layer.

- **`DataProvider`**: Context provider that supplies an authenticated Looker SDK instance.
- **`Query`**: Handles data fetching. Supports fetching by `query` (ID or slug) or `dashboard` ID.
- **`Visualization`**: Renders the chart using metadata returned by the query.

## 3. Basic Usage
Wrap your application in `DataProvider` and use `Query` to fetch data.

```tsx
import { Looker40SDK } from '@looker/sdk'
import { DataProvider } from '@looker/components-data'
import { Query, Visualization } from '@looker/visualizations'

const sdk = new Looker40SDK(authSession)

export const AnalyticsDashboard = () => (
  <DataProvider sdk={sdk}>
    {/* Fetch by Query Slug */}
    <Query query="evomfl66xHx1jZk2Hzvv1R">
      <Visualization />
    </Query>

    {/* Fetch by Dashboard ID (fetches the first query on the dashboard) */}
    <Query dashboard="123">
      <Visualization config={{ type: 'area' }} />
    </Query>
  </DataProvider>
)
```

## 4. Internationalization (i18n)
Localization must be initialized once at the application root.

```tsx
import { i18nInit, frFR } from '@looker/visualizations'

// Initialize with a specific locale
i18nInit(frFR)
```

## 5. Customization & Overrides

### Chart Type Overrides
Force a specific chart type regardless of the Looker-saved configuration.
```tsx
<Visualization config={{ type: 'sparkline', series: [{ color: '#2196f3' }] }} />
```

### Custom Component Mapping
Replace a standard chart type with your own implementation using `chartTypeMap`.
```tsx
const CustomTable = ({ data, fields }) => {
  return <table>...</table>
}

<Visualization chartTypeMap={{ table: CustomTable }} />
```

### Supported Types
- `line`, `area`, `scatter`, `sparkline`
- `bar`, `column`
- `pie`
- `table` (Standard and Pivot support)
- `single_value`

## 6. Advanced Patterns
- **Data Transformations**: The `Query` component automatically applies transformations like `sortByDateTime`, `nullValueZero`, and `xAxisReversed`.
- **Manual Data Handling**: For full control, you can use hooks from `@looker/components-data` (e.g., `useQueryData`, `useVisConfig`) directly instead of the `Query` component.
- **Extension Framework**: When used inside a Looker Extension, the SDK is typically provided via `ExtensionContext`.

## 7. Troubleshooting
- **Theme Errors**: Visualization components require a `ThemeProvider`. If not provided by the app, they will automatically wrap themselves in a `ComponentsProvider` (Looker's default theme).
- **Date Measures**: Measures of type `date` are currently not supported in standard visualization components.
- **Missing Peer Deps**: Ensure `styled-components` version is `^5.3.1` or higher to avoid context mismatches.

## 8. React 19 Compatibility & Headless Live-Query Canvas Pattern

- **React 17/18 Peer Dependency Constraint**: `@looker/visualizations` and `@looker/components` declare peer dependencies on React 17/18 and `styled-components@^5`.
- **Headless Query Execution for React 19+ Applications**: In React 19+ applications (or lightweight AI-generated reporting canvases), bypass `@looker/components` and execute governed semantic queries directly via `@looker/sdk` (`sdk.run_inline_query({ result_format: 'json', body: writeQuery })`), binding the returned JSON rows and field metadata to modern chart libraries (Recharts, Vega-Lite, Highcharts, or Tailwind KPI grids).
- **Sandboxed `postMessage` Query Bridge for Dynamic Canvases**: When rendering untrusted or LLM-generated HTML/React report views inside a sandboxed iframe, keep the Looker SDK session strictly in the parent host shell and expose a narrow `window.addEventListener('message')` bridge (`LOOKER_RUN_QUERY` -> `sdk.run_inline_query` -> `LOOKER_QUERY_RESULT`) so child frames never access raw Looker tokens.

## 9. Parallel Semantic Widgets & In-Memory TTL Cache Pattern

In custom analytics dashboards and embedded portals where multiple scorecards, metric cards, and charts render simultaneously:
- **Parallel `run_inline_query` Execution**: Execute aggregate semantic queries concurrently via `@looker/sdk` (`sdk.run_inline_query({ result_format: 'json', body: query_def })`) backed by a lightweight per-user TTL cache (e.g., 180 seconds in memory or React state) to provide fast screen transitions without overloading the Looker API.
- **User-Scoped vs. Shared Query Context**: When per-viewer row-level security (`access_filter`), user attributes, or model grants are required, execute semantic queries using the embed user's access token (`login_user(looker_user_id)` or cookieless session token); shared service account credentials can be used when all viewers share a uniform access tier.
- **Zero-Cost Pre-Flight / CI Query Validation (`limit: "0"` on BigQuery)**: To regression-test saved `run_inline_query` payloads in CI or pre-flight checks against BigQuery-backed models without scanning data, send `POST /api/4.0/queries/run/json` (or `/sql`) with `limit: "0"` and `cache: false`—Looker compiles the LookML and BigQuery validates column/table schemas with **0 bytes billed**. Strip `pivots`, `total`, and `row_total` (and avoid unbuilt PDTs) during dry-run checks, as sub-queries can still scan bytes. Note that starting in Looker `26.24.36+` / `26.18.36+`, `result_format: "sql"` (`/queries/run/sql`) enforces the `see_sql` permission—use `/queries/run/json` for roles with only `access_data`.
