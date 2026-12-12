# ConnectionMode

Filter by connection owner. `subscriber` returns only subscriber-owned connections (only that subscriber's when `subscriberId` is set). `shared` returns only shared (workspace-level) connections. When omitted, returns all connections, or only the subscriber's own when `subscriberId` is set.

## Example Usage

```typescript
import { ConnectionMode } from "@novu/api/models/operations";

let value: ConnectionMode = "shared";
```

## Values

```typescript
"subscriber" | "shared"
```