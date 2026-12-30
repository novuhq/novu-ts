# TopicsControllerCreateTopicSubscriptionsResponse

## Example Usage

```typescript
import { TopicsControllerCreateTopicSubscriptionsResponse } from "@novu/api/models/operations";

let value: TopicsControllerCreateTopicSubscriptionsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [],
  },
  result: {
    data: [
      {
        id: "64f5e95d3d7946d80d0cb679",
        identifier: "tk=product-updates:si=subscriber-123",
        name: "My Subscription",
        topic: {
          id: "64f5e95d3d7946d80d0cb677",
          key: "product-updates",
          name: "Product Updates",
          data: {
            "category": "product",
            "priority": 1,
          },
        },
        subscriber: {
          id: "64da692e9a94fb2e6449ad07",
          subscriberId: "user-123",
          avatar: "https://example.com/avatar.png",
          firstName: "John",
          lastName: "Doe",
          email: "john@example.com",
        },
        preferences: [
          {
            subscriptionId: "64f5e95d3d7946d80d0cb679",
            workflow: {
              id: "64a1b2c3d4e5f6g7h8i9j0k1",
              identifier: "welcome-email",
              name: "Welcome Email Workflow",
              critical: false,
              tags: [
                "user-onboarding",
                "email",
              ],
              data: {
                "category": "onboarding",
                "priority": "high",
              },
              severity: "low",
            },
            enabled: true,
            condition: {
              "and": [
                {
                  "===": [
                    {
                      "var": "payload.tier",
                    },
                    "premium",
                  ],
                },
              ],
            },
          },
        ],
        contextKeys: [
          "tenant:org-a",
          "project:proj-123",
        ],
        createdAt: "2025-04-24T05:40:21Z",
        updatedAt: "2025-04-24T05:40:21Z",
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
    ],
    meta: {
      totalCount: 3,
      successful: 2,
      failed: 1,
    },
    errors: [
      {
        subscriberId: "invalid-subscriber-id",
        code: "SUBSCRIBER_NOT_FOUND",
        message: "Subscriber with ID invalid-subscriber-id could not be found",
      },
    ],
  },
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `headers`                                                                                              | Record<string, *string*[]>                                                                             | :heavy_check_mark:                                                                                     | N/A                                                                                                    |
| `result`                                                                                               | [components.CreateSubscriptionsResponseDto](../../models/components/createsubscriptionsresponsedto.md) | :heavy_check_mark:                                                                                     | N/A                                                                                                    |