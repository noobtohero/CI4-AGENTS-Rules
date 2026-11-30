# Security

- Use `esc()` for all user-controlled output rendered in Views, unless the content is explicitly trusted.
- Enable CSRF protection for all forms.
- Validate and authorize all requests server-side. Never trust client-side validation alone.
- Protect routes with Shield filters. Do not check permissions inside Views.
- Public-facing identifiers must not expose predictable or sensitive internal IDs when enumeration could create security or privacy risks. Use UUIDs or opaque identifiers when appropriate.
- Secrets live in `.env`. Never hardcode or commit them.
