# GetRequestResponseDto

## Example Usage

```typescript
import { GetRequestResponseDto } from "@novu/api/models/components";

let value: GetRequestResponseDto = {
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
    redaction: {
      hidden: [
        "subscriber.email",
      ],
      wholeBlocks: [
        "payload",
      ],
      filtered: [],
    },
  },
  traces: [
    {
      id: "<id>",
      createdAt: "1721690974925",
      eventType: "<value>",
      title: "<value>",
      status: "<value>",
      entityType: "<value>",
      entityId: "<id>",
      organizationId: "<id>",
      environmentId: "<id>",
    },
  ],
  redaction: {
    hidden: [
      "subscriber.email",
    ],
    wholeBlocks: [
      "payload",
    ],
    filtered: [],
  },
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `request`                                                                            | [components.RequestLogResponseDto](../../models/components/requestlogresponsedto.md) | :heavy_check_mark:                                                                   | Request details                                                                      |
| `traces`                                                                             | [components.TraceResponseDto](../../models/components/traceresponsedto.md)[]         | :heavy_check_mark:                                                                   | Associated traces                                                                    |
| `redaction`                                                                          | [components.RedactionNoteDto](../../models/components/redactionnotedto.md)           | :heavy_minus_sign:                                                                   | Present when values were hidden or filtered.                                         |