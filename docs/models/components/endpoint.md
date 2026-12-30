# Endpoint

Endpoint data specific to the channel type. Secret fields (a PagerDuty routing key, an Opsgenie API key, a Grafana OnCall url and auth token, a tool webhook url and header values) are returned in full to a secret key. Dashboard members who can manage integrations get them masked to their first and last characters; other members, OAuth apps and keyless environments get a run of "•" alone. Send a masked value back on update to keep the stored secret; with a new url, send header values and the auth token again in full.


## Supported Types

### `components.SlackChannelEndpointDto`

```typescript
const value: components.SlackChannelEndpointDto = {
  channelId: "C123456789",
};
```

### `components.SlackUserEndpointDto`

```typescript
const value: components.SlackUserEndpointDto = {
  userId: "U123456789",
};
```

### `components.WebhookEndpointDto`

```typescript
const value: components.WebhookEndpointDto = {
  url: "https://example.com/webhook",
};
```

### `components.PhoneEndpointDto`

```typescript
const value: components.PhoneEndpointDto = {
  phoneNumber: "+1234567890",
};
```

### `components.MsTeamsChannelEndpointDto`

```typescript
const value: components.MsTeamsChannelEndpointDto = {
  teamId: "19:abc123...@thread.tacv2",
  channelId: "19:def456...@thread.tacv2",
};
```

### `components.MsTeamsUserEndpointDto`

```typescript
const value: components.MsTeamsUserEndpointDto = {
  userId: "29:1234567890abcdef",
};
```

### `components.TelegramChatEndpointDto`

```typescript
const value: components.TelegramChatEndpointDto = {
  chatId: "123456789",
};
```

### `components.WebexRoomEndpointDto`

```typescript
const value: components.WebexRoomEndpointDto = {
  roomId: "Y2lzY29zcGFyazovL3VzL1JPT00v...",
  parentId: "Y2lzY29zcGFyazovL3VzL01FU1NBR0Uv...",
};
```

### `components.WebexPersonEndpointDto`

```typescript
const value: components.WebexPersonEndpointDto = {
  personId: "Y2lzY29zcGFyazovL3VzL1BFT1BMRS8...",
  personEmail: "user@example.com",
};
```

### `components.LineUserEndpointDto`

```typescript
const value: components.LineUserEndpointDto = {
  userId: "U1234567890abcdef",
};
```

### `components.PagerDutyServiceEndpointDto`

```typescript
const value: components.PagerDutyServiceEndpointDto = {
  routingKey: "R0UTINGK3YEXAMPLE000000000000000",
  region: "us",
};
```

### `components.OpsgenieIntegrationEndpointDto`

```typescript
const value: components.OpsgenieIntegrationEndpointDto = {
  apiKey: "abcdefg-a25a-4652-883c-73703b12345",
  region: "us",
};
```

### `components.GrafanaOnCallIntegrationEndpointDto`

```typescript
const value: components.GrafanaOnCallIntegrationEndpointDto = {
  url:
    "https://acme.grafana.net/integrations/v1/formatted_webhook/m12xmIjOcgwH74UF8CN4dk0Dh/",
  authToken: "glsa_abc123...",
};
```

### `components.ToolWebhookEndpointDto`

```typescript
const value: components.ToolWebhookEndpointDto = {
  url: "https://example.com/tools/incoming",
  headers: {
    "Authorization": "Bearer <token>",
  },
  method: "POST",
};
```

