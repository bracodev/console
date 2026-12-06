# EPP Routing Card

## Purpose
Provides a visualization of the routing topology between gateway, EPP (Endpoint Picker Protocol), and prefill/decode endpoints in an LLM-d inference stack. Shows per-node load and RPS metrics with two view modes (default flow and horseshoe) and a particles toggle.

## Data Sources
- **Primary Hook**: `useEPPRoutingData` (`web/src/components/cards/llmd/epp-routing/useEPPRoutingData.ts`)
- **Support Hooks**:
  - `usePrometheusMetrics`: Fetches Prometheus metrics for load and RPS data
  - `useOptionalStack`: Stack selector for multi-stack environments
  - `useCardDemoState`: Demo mode state management
  - `useReportCardDataState`: Card-state reporting for debugging
  - `useStackDiscovery` (`LLMdStack`): Provides stack discovery data
  - `useCardExpanded`: Expanded mode state
- **Provider Priority**: Backend REST → Local Agent Proxy → Demo Data
- **Card Registration**: Card type `epp_routing` registered in `web/src/components/cards/cardRegistry.aiml.ts` with title "EPP Routing" in `cardTitles.ts`

## Props / Configuration
| Prop | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `config` | `object` | `undefined` | Optional scoping (`{ cluster: string, namespace: string }`). |

## UI States
- **Loading**: CardSkeleton with custom shimmer pattern
- **Empty**: Standard `CardEmptyState` with description "No EPP routing data available"
- **Expanded Mode**: Toggle via `useCardExpanded` hook - shows detailed topology view
- **Demo Mode**: `isDemoMode` renders mock data for testing
- **Error**: `LimitedAccessWarning` or inline error toast for permission issues

## Logic & Patterns
- **Filtering**: Local search across node names and types
- **Sorting**: Alphabetical by node name, descending by load/RPS
- **Data Transformation**: 
  - Calculates percentage of total load per node from raw metrics
  - Maps Prometheus metric values to FlowNode/FlowLink structures
  - Supports two view modes: 'default' (flow topology) and 'horseshoe' (circular layout)
- **Metrics Tracked**:
  - `load`: Node load percentage (0-100)
  - `rps`: Requests per second throughput
  - `totalRps`, `prefillRps`: Aggregated routing metrics
- **Visual Features**:
  - Color-coded nodes: source (blue), router/EPP (orange), prefill (purple), decode (green)
  - Link types: prefill, decode, kv-transfer
  - Particles toggle for animated visualization
  - Sparkline charts for historical metrics
- **AI Integration**: `CardAIActions` for diagnosing routing issues

## Notes
- **Performance**: Uses memoization via `useMemo` for expensive graph calculations; considers Web Workers for large cluster topologies
- **Edge Cases**: Handles "unknown" provider status, missing Prometheus metrics, and empty stack configuration
- **Related Files**:
  - `EPPRoutingMetrics.tsx`: Main metrics visualization
  - `EPPRoutingMetrics.nodes.tsx`: Node-level metrics with sparklines
  - `EPPRoutingContent.tsx`: Main card content component
  - `EPPRoutingConfig.tsx`: Configuration panel
  - `web/src/components/cards/card-registry-manifest.json`: Card manifest entry