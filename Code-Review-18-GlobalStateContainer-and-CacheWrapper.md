## Code

```csharp
internal class GlobalStateContainer : IGlobalStateContainer
{
    public ICountryGlobalState Country { get; }

    public GlobalStateContainer(ICacheWrapper cacheWrapper)
    {
        Country = new CountryGlobalState(cacheWrapper);
    }
}

internal static class CountryGlobalStateKeys
{
    public const string CountryCodes = "country_codes";
}

internal class CountryGlobalState : ICountryGlobalState
{
    private readonly ICacheWrapper _cache;

    public CountryGlobalState(ICacheWrapper cache)
    {
        _cache = cache;
    }

    public List<string>? GetCountryCodes()
    {
        return (List<string>?)_cache.Get(CountryGlobalStateKeys.CountryCodes);
    }

    public void SetCountryCodes(List<string> countryCodes)
    {
        _cache.Set(CountryGlobalStateKeys.CountryCodes, countryCodes);
    }
}

internal class CacheWrapper : ICacheWrapper
{
    // Add IMemoryCache with the following: builder.Services.AddMemoryCache();

    private readonly IMemoryCache _cache;

    public CacheWrapper(IMemoryCache cache)
    {
        _cache = cache;
    }

    public object? Get(string key)
    {
        // returns null if not present
        return _cache.Get(key);
    }

    public void Set(string key, object value)
    {
        var cacheEntryOptions = new MemoryCacheEntryOptions()
            .SetPriority(CacheItemPriority.NeverRemove); // Prevents eviction during memory pressure

        _cache.Set(key, value, cacheEntryOptions);
    }
}
```

## Summarized Review (By ChatGPT)

Improvements

1) CacheWrapper: Replace type casting with generic `T? Get<T>(string key);`
2) CountryGlobalState: save `ImmutableList<string>` over the mutable kind.
3) (Ignored) NeverRemove is almost always a smell
4) (Ignored) Missing cache population strategy
5) Rename cache key `"country_codes"` -> `"nameof(CountryGlobalState) + ":" + nameof(CountryCodes)`
6) (Ignored) Small improvement to be more DI-compliant `GlobalStateContainer(ICountryGlobalState country)`.

Later Prompt

- This may be overengineered. Try a singleton with locks first.

## Personal Thoughts

- You may want to rethink the container class here. You should limit the amount of global state a service has access to.

## Review (By ChatGPT)

This is a solid start—clean, readable, and clearly moving legacy “global state” into something DI-friendly. That said, there are a few important design and safety concerns worth addressing.

---

### 👍 What’s good

##### 1. Encapsulation of global state

You’ve wrapped cache access behind `ICountryGlobalState`, which is a big improvement over raw statics.

##### 2. DI-friendly design

`GlobalStateContainer` + `ICacheWrapper` makes this testable and replaceable.

##### 3. Separation of concerns

* `CountryGlobalState` → domain-specific
* `CacheWrapper` → infrastructure

That aligns nicely with clean architecture principles.

---

### ⚠️ Key Issues & Improvements

#### 1. ❗ Type safety problem (biggest issue)

```csharp
return (List<string>?)_cache.Get(...);
```

This is **unsafe**:

* Runtime cast → possible `InvalidCastException`
* No compile-time guarantees

##### ✅ Fix: make cache generic

```csharp
public interface ICacheWrapper
{
    T? Get<T>(string key);
    void Set<T>(string key, T value);
}
```

```csharp
public T? Get<T>(string key)
{
    return _cache.Get<T>(key);
}

public void Set<T>(string key, T value)
{
    var options = new MemoryCacheEntryOptions()
        .SetPriority(CacheItemPriority.NeverRemove);

    _cache.Set(key, value, options);
}
```

Then:

```csharp
public List<string>? GetCountryCodes()
{
    return _cache.Get<List<string>>(CountryGlobalStateKeys.CountryCodes);
}
```

👉 This removes all casting risk.

---

#### 2. ❗ Mutable shared state (subtle but dangerous)

You're storing:

```csharp
List<string>
```

This means:

* Any caller can mutate the cached list
* Changes affect *all* consumers globally

##### Example bug:

```csharp
var codes = globalState.GetCountryCodes();
codes.Add("BAD"); // modifies cache unintentionally
```

#####  ✅ Safer options

###### Option A: return immutable

```csharp
IReadOnlyList<string>
```

###### Option B (stronger):

```csharp
ImmutableList<string>
```

###### Option C (simple defensive copy):

```csharp
return _cache.Get<List<string>>(...)?.ToList();
```

---

#### 3. ❗ No expiration policy

```csharp
.SetPriority(CacheItemPriority.NeverRemove);
```

This is risky:

* Memory can grow unbounded
* Data may become stale forever

##### ⚠️ “NeverRemove” is almost always a smell

##### ✅ Better:

```csharp
var options = new MemoryCacheEntryOptions()
    .SetSlidingExpiration(TimeSpan.FromHours(1));
```

Or if truly static:

```csharp
.SetAbsoluteExpiration(TimeSpan.FromDays(1));
```

👉 Only use `NeverRemove` if you’re 100% sure the data is tiny and critical.

---

#### 4. ❗ Missing cache population strategy

Right now:

```csharp
GetCountryCodes() → null if not present
```

This pushes responsibility to every caller.

##### ✅ Better pattern: Get-or-create

```csharp
public List<string> GetCountryCodes()
{
    return _cache.GetOrCreate(
        CountryGlobalStateKeys.CountryCodes,
        entry =>
        {
            entry.SetSlidingExpiration(TimeSpan.FromHours(1));
            return LoadCountryCodes(); // e.g. DB/API
        });
}
```

👉 This centralizes logic and avoids null checks everywhere.

---

#### 5. ❗ String keys are fragile

```csharp
public const string CountryCodes = "country_codes";
```

Problems:

* No namespacing
* Easy collisions in larger systems

##### ✅ Improve key structure

```csharp
public static class CacheKeys
{
    public const string CountryCodes = "GlobalState:Country:Codes";
}
```

Or even:

```csharp
_cache.Get<List<string>>(nameof(CountryGlobalState) + ":CountryCodes");
```

---

#### 6. 🤏 GlobalStateContainer design

```csharp
Country = new CountryGlobalState(cacheWrapper);
```

This is fine, but slightly inconsistent with DI principles.

##### Optional improvement:

Let DI construct dependencies:

```csharp
public GlobalStateContainer(ICountryGlobalState country)
{
    Country = country;
}
```

👉 This keeps the container from knowing implementation details.

---

#### 7. 🤏 Thread-safety considerations

`IMemoryCache` is thread-safe, but your *objects* may not be.

Because you're storing mutable lists:

* concurrent reads/writes can cause subtle bugs

👉 Another reason to prefer immutability.

---

### ✅ Suggested improved version (simplified)

```csharp
public interface ICacheWrapper
{
    T? Get<T>(string key);
    void Set<T>(string key, T value, MemoryCacheEntryOptions? options = null);
}

internal class CacheWrapper : ICacheWrapper
{
    private readonly IMemoryCache _cache;

    public CacheWrapper(IMemoryCache cache)
    {
        _cache = cache;
    }

    public T? Get<T>(string key)
    {
        return _cache.Get<T>(key);
    }

    public void Set<T>(string key, T value, MemoryCacheEntryOptions? options = null)
    {
        options ??= new MemoryCacheEntryOptions()
            .SetSlidingExpiration(TimeSpan.FromHours(1));

        _cache.Set(key, value, options);
    }
}
```

```csharp
internal class CountryGlobalState : ICountryGlobalState
{
    private readonly ICacheWrapper _cache;

    public CountryGlobalState(ICacheWrapper cache)
    {
        _cache = cache;
    }

    public IReadOnlyList<string>? GetCountryCodes()
    {
        return _cache.Get<List<string>>(CacheKeys.CountryCodes);
    }

    public void SetCountryCodes(IEnumerable<string> codes)
    {
        _cache.Set(CacheKeys.CountryCodes, codes.ToList());
    }
}
```

---

### 🧠 Architectural takeaway

You're essentially building a **typed cache-backed global state**, which is a good modernization of static variables.

But to make it production-safe:

* Enforce **type safety**
* Avoid **mutable shared state**
* Define **expiration strategy**
* Prefer **get-or-create patterns**

