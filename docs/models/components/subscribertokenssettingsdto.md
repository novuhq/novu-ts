# SubscriberTokensSettingsDto

## Example Usage

```typescript
import { SubscriberTokensSettingsDto } from "@novu/api/models/components";

let value: SubscriberTokensSettingsDto = {
  requiredAt: new Date("2025-05-16T14:47:33.179Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `requiredAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the environment started requiring signed subscriber tokens                               |