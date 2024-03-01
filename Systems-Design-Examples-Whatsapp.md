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
- chosen: WebSocket - HTTP connection upgraded to websocket which gives bi-directional communication

Overall Architecture

- stateless
- stateful
- third-party integration (push notifications, for when app is not running)

![High Level Design](https://bytebytego.com/_next/image?url=%2Fimages%2Fcourses%2Fsystem-design-interview%2Fdesign-a-chat-system%2Ffigure-12-8-3R5ORNVB.png&w=1920&q=75)

- chat servers facilitate message sending/receiving
- prescence servers manage online/offline status
- API servers handle login, signup, change profile, etc
- Notification servers send push notifications

For chat history, choose KV stores

- easy to horizontally scale
- low latency to access data
- relational databases do not handle long tail of data well
- KV stores are adopted by other proven reliable chat applications (e.g. Discord uses Cassandra)

Stuff

- (message table for 1-on-1 messages and group messages)
- 1-on-1 flow
- message sync across multiple devices
- small group chat flow
- online prescence