# PlatformApiControllerCallPlatformApiResponse

## Example Usage

```typescript
import { PlatformApiControllerCallPlatformApiResponse } from "@novu/api/models/operations";

let value: PlatformApiControllerCallPlatformApiResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
    ],
  },
  result: {
    status: 6337.73,
    headers: {
      "key": "<value>",
      "key1": "<value>",
    },
    body: {},
  },
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `headers`                                                                                        | Record<string, *string*[]>                                                                       | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `result`                                                                                         | [components.PlatformApiProxyResponseDto](../../models/components/platformapiproxyresponsedto.md) | :heavy_check_mark:                                                                               | N/A                                                                                              |