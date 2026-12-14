# AgentIntegrationResponsePlatformEventsDto

## Example Usage

```typescript
import { AgentIntegrationResponsePlatformEventsDto } from "@novu/api/models/components";

let value: AgentIntegrationResponsePlatformEventsDto = {
  forward: [
    "<value 1>",
    "<value 2>",
  ],
};
```

## Fields

| Field                                                     | Type                                                      | Required                                                  | Description                                               |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `forward`                                                 | *string*[]                                                | :heavy_check_mark:                                        | Event types forwarded to the bridge as `onPlatformEvent`. |