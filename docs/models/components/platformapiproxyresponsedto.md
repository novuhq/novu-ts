# PlatformApiProxyResponseDto

## Example Usage

```typescript
import { PlatformApiProxyResponseDto } from "@novu/api/models/components";

let value: PlatformApiProxyResponseDto = {
  status: 1022.92,
  headers: {
    "key": "<value>",
  },
  body: {},
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `status`                                                                                                 | *number*                                                                                                 | :heavy_check_mark:                                                                                       | The platform's HTTP status.                                                                              |
| `headers`                                                                                                | Record<string, *any*>                                                                                    | :heavy_check_mark:                                                                                       | `content-type`, `retry-after` and rate-limit headers from the platform (string values).                  |
| `body`                                                                                                   | [components.PlatformApiProxyResponseDtoBody](../../models/components/platformapiproxyresponsedtobody.md) | :heavy_check_mark:                                                                                       | The platform's response body, unchanged (parsed when it is JSON).                                        |