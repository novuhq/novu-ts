# AuthMethod

Twilio: `apiKey` authenticates with `apiKey` (API Key SID) and `secretKey` (API Key Secret) on behalf of `accountSid`. When omitted, `token` (Auth Token) is used. Amazon SES: `smtp` sends through SES SMTP with `user` and `password` (SMTP credentials) at `host`, or at the region's SES SMTP endpoint. When omitted, `apiKey` and `secretKey` (IAM access key) are used.

## Example Usage

```typescript
import { AuthMethod } from "@novu/api/models/components";

let value: AuthMethod = "smtp";
```

## Values

```typescript
"apiKey" | "smtp"
```