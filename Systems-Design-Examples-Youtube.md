Source: https://bytebytego.com/courses/system-design-interview/design-youtube

SAUDIRU (scope, assumptions, use cases, (how much) data, input/output, request/s, who are the users)

Scope (features)

- upload and watch a video

Assumptions

- Supporting mobile apps, browsers, and smart TV
- 5M daily active users
- average daily watch time spent = 30min
- must support international users
- 1 GB = maximum video size
- must support multiple resolutions per video

Calculations

- storage
  - assume 10% of DAU upload 1 video per day -> 500k videos per day
  - average video size is 300 MB -> 150 TB per day



