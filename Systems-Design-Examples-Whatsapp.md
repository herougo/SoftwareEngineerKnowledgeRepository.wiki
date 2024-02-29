Source: https://bytebytego.com/courses/system-design-interview/design-a-chat-system

Scope (features)

- upload and watch a video

Assumptions

- Support 1-on-1 or group-based
- Supporting mobile apps and browsers
- 50M daily active users
- group size maximum of 100
- message size limit

Options for displaying new messages

- polling
- long polling
- chosen: WebSocket