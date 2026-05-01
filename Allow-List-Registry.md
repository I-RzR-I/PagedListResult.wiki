# Allow List Registry

The allow-list system tells the binders which properties may be sorted, filtered or searched by an external client. It is opt-in: when you do not register metadata for a given entity type, the binders accept any property name.

## Why an allow-list

Letting clients pass arbitrary property names is convenient but dangerous:

- A typo on the client becomes a 500 from EF Core's expression compiler, not a clean 400.
- Sensitive columns (e.g. `PasswordHash`) become filterable / sortable, which can leak information through timing attacks or error messages.
- New columns on the server become implicitly part of the public contract of the API.

The allow-list lets you publish exactly the property names you want clients to use.

## `IPageableMetadataRegistry`

```csharp
public interface IPageableMetadataRegistry
{
    void Register(PageableMetadata metadata);
    PageableMetadata? Get(Type entityType);
    IReadOnlyCollection<PageableMetadata> All { get; }
}
```

The default implementation, `PageableMetadataRegistry`, is `internal sealed` and backed by a `ConcurrentDictionary<Type, PageableMetadata>`. It is registered as a singleton by `AddPagedListResultWeb` only if the consumer did not register a custom one.

You can substitute your own implementation (for example to load the metadata from a database or a configuration store) by adding it before `AddPagedListResultWeb`:

```csharp
services.AddSingleton<IPageableMetadataRegistry, MyRemoteRegistry>();
services.AddPagedListResultWeb();
```

## `PageableMetadata`

The immutable record describing one entity's allow-list:

| Member | Type | Description |
|--------|------|-------------|
| `Type` | `Type` | The entity type. |
| `AllowedSort` | `IReadOnlyCollection<string>` | Property names allowed in `order=`. |
| `AllowedFilter` | `IReadOnlyCollection<string>` | Property names allowed in `filter=`. |
| `AllowedSearch` | `IReadOnlyCollection<string>` | Property names allowed in `searchFields=`. |
| `IsSortAllowed(string)` | `bool` | Case-insensitive lookup helper. |
| `IsFilterAllowed(string)` | `bool` | Same. |
| `IsSearchAllowed(string)` | `bool` | Same. |

All three sets are case-insensitive. A property may appear in any combination of the three sets.

## `PageableMetadataBuilder<T>`

The fluent builder used by `ConfigurePageable<T>`:

```csharp
builder.Services
    .AddPagedListResultWeb()
    .ConfigurePageable<Product>(p =>
    {
        p.AllowSort("Id", "Name", "Price", "CreatedOn");
        p.AllowFilter("Status", "Price", "CreatedOn", "Tags");
        p.AllowSearch("Name", "Description");
    });
```

The three methods take a `params string[]` so you can pass a single name or an array. Each call appends to the current set; calling the same method twice for overlapping names is a no-op.

When `Build()` is called internally, it produces a `new PageableMetadata(typeof(T), _sort, _filter, _search)` and the builder hands it to the registry.

## Runtime behavior

The binders honor the allow-list as follows:

| Input | Behavior when allow-list registered | Behavior when not registered |
|-------|-------------------------------------|------------------------------|
| `order=name:asc` with `name` not in `AllowedSort` | Error written under key `order`; ModelState invalid. | Accepted. |
| `filter=foo:Equals:bar` with `foo` not in `AllowedFilter` | Error written under key `filter[i]`. | Accepted (subject to per-condition validation). |
| `searchFields=name,foo` where `foo` not in `AllowedSearch` | `foo` is dropped silently; `name` is kept. | All entries kept. |

The error format integrates with the standard ASP.NET Core ProblemDetails pipeline; you do not need any extra plumbing.

## When to skip the allow-list

- Internal endpoints that only your own UI calls and that you fully control.
- Scratch endpoints during prototyping.
- Endpoints whose response shape is itself constrained (e.g. you project to a 3-property DTO before calling `GetPagedAsync`, so there is nothing to expose).

In all those cases, declare `[FromPagedQuery]` without an entity type or use `PagedQuery<T>` without registering metadata for `T`. The binder will accept anything the client sends.

## Combining the allow-list with `Fields`

The allow-list governs `order`, `filter` and `searchFields`. The projection list `fields=` is **not** filtered by the allow-list — it is up to your projection layer to validate the requested field names against the DTO it actually returns. If you want to constrain projection, do it explicitly inside your action.

## Inspecting the registered metadata

The `All` property is useful for diagnostics endpoints, integration tests, and OpenAPI extensions that want to publish the allow-list publicly:

```csharp
[HttpGet("/_diag/pageable-metadata")]
public IActionResult Inspect([FromServices] IPageableMetadataRegistry registry)
    => Ok(registry.All.Select(m => new
    {
        Type = m.Type.FullName,
        Sort = m.AllowedSort,
        Filter = m.AllowedFilter,
        Search = m.AllowedSearch,
    }));
```
