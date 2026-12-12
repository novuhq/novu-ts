# ActivityControllerGetRequestTracesResponse

## Example Usage

```typescript
import { ActivityControllerGetRequestTracesResponse } from "@novu/api/models/operations";

let value: ActivityControllerGetRequestTracesResponse = {
  headers: {},
  result: {
    request: {
      id: "<id>",
      createdAt: "1727425969311",
      url: "https://irresponsible-allegation.info",
      urlPattern: "<value>",
      method: "<value>",
      statusCode: 4873.16,
      path: "/usr/ports",
      hostname: "only-swanling.net",
      apiKeyLast4: "<value>",
      ip: "bdbf:5e0b:b39d:c875:ccad:de44:5cae:c091",
      userAgent: "<value>",
      requestBody: "<value>",
      responseBody: "<value>",
      userId: "<id>",
      organizationId: "<id>",
      environmentId: "<id>",
      authType: "<value>",
      durationMs: 8500.25,
      source: "http",
    },
    traces: [],
  },
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `headers`                                                                            | Record<string, *string*[]>                                                           | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `result`                                                                             | [components.GetRequestResponseDto](../../models/components/getrequestresponsedto.md) | :heavy_check_mark:                                                                   | N/A                                                                                  |