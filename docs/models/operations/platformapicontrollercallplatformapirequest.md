# PlatformApiControllerCallPlatformApiRequest

## Example Usage

```typescript
import { PlatformApiControllerCallPlatformApiRequest } from "@novu/api/models/operations";

let value: PlatformApiControllerCallPlatformApiRequest = {
  identifier: "<value>",
  integrationIdentifier: "<value>",
  platformApiProxyRequestDto: {
    method: "GET",
    path: "/chat.unfurl",
  },
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `identifier`                                                                                   | *string*                                                                                       | :heavy_check_mark:                                                                             | Agent identifier.                                                                              |
| `integrationIdentifier`                                                                        | *string*                                                                                       | :heavy_check_mark:                                                                             | Integration identifier.                                                                        |
| `idempotencyKey`                                                                               | *string*                                                                                       | :heavy_minus_sign:                                                                             | A header for idempotency purposes                                                              |
| `platformApiProxyRequestDto`                                                                   | [components.PlatformApiProxyRequestDto](../../models/components/platformapiproxyrequestdto.md) | :heavy_check_mark:                                                                             | N/A                                                                                            |