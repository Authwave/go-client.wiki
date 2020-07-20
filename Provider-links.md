The client can build a link to the provider's administration pages.

## Administration

```go
adminURI, err := auth.GetAdminURI()
if err != nil { return nil, err }
```

The URI points to `/admin/` on the configured provider. Rendering or redirecting is left to the application. Escape attribute values when rendering HTML. The link does not grant administrative access; the provider checks its own authentication and permissions.

---

Next, see [[API reference]].
