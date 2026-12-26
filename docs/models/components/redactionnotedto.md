# RedactionNoteDto

## Example Usage

```typescript
import { RedactionNoteDto } from "@novu/api/models/components";

let value: RedactionNoteDto = {
  hidden: [
    "subscriber.email",
  ],
  wholeBlocks: [
    "payload",
  ],
  filtered: [],
};
```

## Fields

| Field                                                                                                               | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         | Example                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `hidden`                                                                                                            | *string*[]                                                                                                          | :heavy_check_mark:                                                                                                  | Paths of the single values hidden from your role, which read "••••••". Keys and array indexes are joined with dots. | [<br/>"subscriber.email"<br/>]                                                                                      |
| `wholeBlocks`                                                                                                       | *string*[]                                                                                                          | :heavy_check_mark:                                                                                                  | Paths of the objects hidden from your role whole: every value inside reads "••••••", the keys stay.                 | [<br/>"payload"<br/>]                                                                                               |
| `filtered`                                                                                                          | [components.RedactionFilteredFieldDto](../../models/components/redactionfilteredfielddto.md)[]                      | :heavy_check_mark:                                                                                                  | Values replaced before Novu kept them, because their key matched a sensitive field.                                 |                                                                                                                     |