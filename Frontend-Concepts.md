## Backend for Frontend (BFF)

Sources:

- https://www.reddit.com/r/node/comments/117phzn/bff_is_a_backend_for_frontend_still_necessary_or/
- https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends
- https://medium.com/@g.m.hislop93/the-pros-and-cons-of-using-a-backend-for-frontend-bff-a67e2edaefab

**BFF**: have 1 "middleman backend" for every frontend interface (e.g. desktop, mobile, TV, etc)

You can use a monolith or a microservices architecture to implement this.

Some Benefits

- **Optimized for devices**: different devices have different needs (e.g. TV needs high-quality thumbnails)
- **Reduced Deployment Conflicts**: different teams can manage different backends and deploy independently

Follow-up Questions

1) BFF vs GraphQL tradeoffs

## Microfrontends

Questions

1) How does it work in code?
2) What is Module Federation?
3) How does a react app get served to the browser?
4) How does jsx and react code get compiled into old javascript