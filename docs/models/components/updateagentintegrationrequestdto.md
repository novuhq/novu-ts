# UpdateAgentIntegrationRequestDto

## Example Usage

```typescript
import { UpdateAgentIntegrationRequestDto } from "@novu/api/models/components";

let value: UpdateAgentIntegrationRequestDto = {
  platformEvents: {
    forward: [
      "link_shared",
    ],
  },
};
```

## Fields

| Field                                                                                                                             | Type                                                                                                                              | Required                                                                                                                          | Description                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `integrationIdentifier`                                                                                                           | *string*                                                                                                                          | :heavy_minus_sign:                                                                                                                | The integration identifier this link should point to (not the internal document _id).                                             |
| `platformEvents`                                                                                                                  | [components.AgentIntegrationPlatformEventsDto](../../models/components/agentintegrationplatformeventsdto.md)                      | :heavy_minus_sign:                                                                                                                | Platform events Novu does not handle that are forwarded to the agent bridge. Available for agents connected through your own app. |