# RedactionFilteredFieldDto

## Example Usage

```typescript
import { RedactionFilteredFieldDto } from "@novu/api/models/components";

let value: RedactionFilteredFieldDto = {
  path: "payload.otp",
  word: "otp",
};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   | Example                                                       |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `path`                                                        | *string*                                                      | :heavy_check_mark:                                            | Path of the value Filter replaced, from the root of the item. | payload.otp                                                   |
| `word`                                                        | *string*                                                      | :heavy_check_mark:                                            | The sensitive field entry the key matched.                    | otp                                                           |