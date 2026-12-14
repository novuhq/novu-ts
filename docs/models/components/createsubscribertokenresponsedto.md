# CreateSubscriberTokenResponseDto

## Example Usage

```typescript
import { CreateSubscriberTokenResponseDto } from "@novu/api/models/components";

let value: CreateSubscriberTokenResponseDto = {
  token: "<value>",
  expiresAt: new Date("2025-01-01T00:10:00.000Z"),
};
```

## Fields

| Field                                                                                                                                                          | Type                                                                                                                                                           | Required                                                                                                                                                       | Description                                                                                                                                                    | Example                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `token`                                                                                                                                                        | *string*                                                                                                                                                       | :heavy_check_mark:                                                                                                                                             | Novu-signed token for the subscriber. Exchange a login token in the browser for an Inbox session; send a topic grant with the subscribe request for its topic. |                                                                                                                                                                |
| `expiresAt`                                                                                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                  | :heavy_check_mark:                                                                                                                                             | When the token expires, in ISO 8601.                                                                                                                           | 2025-01-01T00:10:00.000Z                                                                                                                                       |