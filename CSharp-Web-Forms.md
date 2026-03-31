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