# ThreadSubscriptionsControllerSubscribeToThreadRequest

## Example Usage

```typescript
import { ThreadSubscriptionsControllerSubscribeToThreadRequest } from "@novu/api/models/operations";

let value: ThreadSubscriptionsControllerSubscribeToThreadRequest = {
  identifier: "<value>",
  integrationIdentifier: "<value>",
  subscribeToThreadRequestDto: {
    channelId: "C0123456789",
    messageId: "1735290000.000100",
  },
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `identifier`                                                                                     | *string*                                                                                         | :heavy_check_mark:                                                                               | Agent identifier.                                                                                |
| `integrationIdentifier`                                                                          | *string*                                                                                         | :heavy_check_mark:                                                                               | Integration identifier.                                                                          |
| `idempotencyKey`                                                                                 | *string*                                                                                         | :heavy_minus_sign:                                                                               | A header for idempotency purposes                                                                |
| `subscribeToThreadRequestDto`                                                                    | [components.SubscribeToThreadRequestDto](../../models/components/subscribetothreadrequestdto.md) | :heavy_check_mark:                                                                               | N/A                                                                                              |