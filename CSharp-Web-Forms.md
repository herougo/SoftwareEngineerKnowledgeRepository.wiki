## Caching

### Feature Comparison

| Feature            | HttpRuntime.Cache / System.Web.Cache | MemoryCache       |
| ------------------ | ------------------------------------ | ----------------- |
| Thread-safe        | ✅                                    | ✅                 |
| Works outside web  | ❌                                    | ✅                 |
| File dependencies  | ✅                                    | ⚠️ (via monitors) |
| API modernity      | ❌                                    | ✅                 |
| Testability        | ❌                                    | ✅                 |
| Future-proof       | ❌                                    | ✅                 |

## Page Flow

*(Verified with testing)*

For every request:

1) Page constructor
2) Page_Load
3) Aspx code

If `Response.Redirect` or `Response.End` are called in Page_Load, an exception is thrown and the aspx code is skipped.

Further reading (doesn't seem necessary)

- https://learn.microsoft.com/en-us/previous-versions/aspnet/ms178472(v=vs.100)

### Follow-up Questions

1) [ ] What about ajax calls?
2) [ ] What if no `Response.End` is called for an ajax call?