# SubscribeToThreadRequestDto

## Example Usage

```typescript
import { SubscribeToThreadRequestDto } from "@novu/api/models/components";

let value: SubscribeToThreadRequestDto = {
  channelId: "C0123456789",
  messageId: "1735290000.000100",
};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `channelId`                                                                                        | *string*                                                                                           | :heavy_check_mark:                                                                                 | The channel the message is in (Slack `channel`).                                                   | C0123456789                                                                                        |
| `messageId`                                                                                        | *string*                                                                                           | :heavy_check_mark:                                                                                 | The message to answer (Slack `ts`).                                                                | 1735290000.000100                                                                                  |
| `threadId`                                                                                         | *string*                                                                                           | :heavy_minus_sign:                                                                                 | The thread the message is in (Slack `thread_ts`). Leave it out when the message starts the thread. |                                                                                                    |
| `workspaceId`                                                                                      | *string*                                                                                           | :heavy_minus_sign:                                                                                 | The workspace the message is in (Slack `team_id`). Needed when the app is installed in several.    |                                                                                                    |