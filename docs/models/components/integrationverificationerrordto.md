# IntegrationVerificationErrorDto

## Example Usage

```typescript
import { IntegrationVerificationErrorDto } from "@novu/api/models/components";

let value: IntegrationVerificationErrorDto = {
  message: "<value>",
  checkedAt: "<value>",
};
```

## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `message`                                                      | *string*                                                       | :heavy_check_mark:                                             | What the provider said when it rejected the saved credentials. |
| `checkedAt`                                                    | *string*                                                       | :heavy_check_mark:                                             | When the check ran, as an ISO 8601 date.                       |