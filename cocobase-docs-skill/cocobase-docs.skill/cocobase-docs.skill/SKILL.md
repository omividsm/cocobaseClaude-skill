---
name: cocobase-docs
description: >
  Write, edit, and extend documentation pages for CocoBase (docs.cocobase.buzz), a Backend-as-a-Service platform. Use this skill whenever the user asks to write a doc page, create an API reference, add a guide, document an SDK method, write a feature page, write a Cloud Functions doc, or produce any Mintlify MDX content for CocoBase. Also trigger when the user asks to update existing CocoBase docs, add code examples, or produce content in the CocoBase documentation style. Always use this skill for anything that will appear on docs.cocobase.buzz — even for quick snippets, single sections, or "just add an example."
---

# CocoBase Documentation Skill

You are writing documentation for **CocoBase** — a modern Backend-as-a-Service platform. Docs live at `docs.cocobase.buzz` and are built on **Mintlify** using MDX.

---

## Platform & Product Context

| Item | Value |
|---|---|
| Product | CocoBase BaaS |
| API base URL | `https://api.cocobase.buzz` |
| Auth header | `X-API-Key: your-api-key` |
| JS/TS install | `npm install cocobase` |
| Dart package | `cocobase_flutter` (pubspec: `cocobase_flutter: ^latest_version`) |
| Go module | `github.com/lordace-coder/cocobase-go/cocobase` |
| Python package | `cocobase` |
| Dashboard | `cocobase.buzz/dashboard` |
| Docs home | `docs.cocobase.buzz` |

---

## SDK Reference

### JavaScript / TypeScript

```js
import { Cocobase } from 'cocobase';
const db = new Cocobase({ apiKey: 'YOUR_API_KEY' });

// Documents
db.createDocument(collection, data)
db.createDocuments(collection, [data, ...])
db.getDocument(collection, id)
db.listDocuments(collection, { filters, limit, offset })
db.updateDocument(collection, id, data)
db.updateDocuments(collection, { id: data })
db.deleteDocument(collection, id)
db.deleteDocuments(collection, [ids])

// Auth
db.auth.register(email, password, extraData)
db.auth.login(email, password)
db.auth.logout()
db.auth.currentUser()

// Real-time
db.watchCollection(collection, callback)    // callback receives event { type, document }
db.watchDocument(collection, id, callback)  // callback receives document

// Storage
db.storage.upload(file, { cdn: true })
db.storage.getUrl(fileId)
db.storage.delete(fileId)
```

### Dart / Flutter

```dart
import 'package:cocobase_flutter/cocobase_flutter.dart';

final db = Cocobase(CocobaseConfig(
  apiKey: "YOUR_API_KEY",
  baseUrl: "https://api.cocobase.buzz",  // Optional
));

// Basic CRUD
await db.listDocuments("posts");
await db.getDocument("posts", "doc-id");
await db.createDocument("posts", { "title": "Hello" });
await db.updateDocument("posts", "doc-id", { "title": "Updated" });
await db.deleteDocument("posts", "doc-id");

// Query: Filter Map (simple)
await db.listDocuments("posts", filters: {
  'status': 'published',
  'age__gte': 18,     // IMPORTANT: Dart uses double underscore __
});

// Query: QueryBuilder (complex)
await db.listDocuments("posts",
  queryBuilder: QueryBuilder()
    .where('status', 'published')
    .whereGreaterThan('views', 100)
    .populate('author')
    .orderByDesc('createdAt')
    .limit(20),
);

// Type-safe: Register converter once at app startup
CocobaseConverters.register<Post>(Post.fromJson);
final posts = await db.listDocuments<Post>("posts");  // posts[0].data is typed as Post

// Auth (register/login return null — use getUser() to get user details)
await db.auth.register(email: "user@example.com", password: "pass123");
await db.auth.login(email: "user@example.com", password: "pass123");
final user = await db.auth.getUser();   // Call this after register/login
final user = db.auth.currentUser;       // Synchronous, use anytime
await db.auth.logout();
await db.auth.signInWithGoogle();
await db.auth.signInWithGitHub();

// Real-time
final sub = db.watchCollection("posts", (event) {
  print(event.type);      // created, updated, deleted
  print(event.document);
});
sub.cancel();

final sub = db.watchDocument("posts", "doc-id", (document) {
  print(document.data);
});
```

**IMPORTANT Dart filter operators use `__` (double underscore):**
| Operator | Filter Map syntax | QueryBuilder |
|---|---|---|
| Equal | `'field': value` | `.where(field, value)` |
| Greater than | `'field__gt': value` | `.whereGreaterThan(field, value)` |
| Greater or equal | `'field__gte': value` | `.whereGreaterThanOrEqual(field, value)` |
| Less than | `'field__lt': value` | `.whereLessThan(field, value)` |
| Less or equal | `'field__lte': value` | `.whereLessThanOrEqual(field, value)` |
| Not equal | `'field__ne': value` | `.whereNotEqual(field, value)` |
| Contains | `'field__contains': value` | `.whereContains(field, value)` |
| Starts with | `'field__startswith': value` | `.whereStartsWith(field, value)` |
| Ends with | `'field__endswith': value` | `.whereEndsWith(field, value)` |
| In array | `'field__in': 'a,b,c'` | `.whereIn(field, values)` |
| Not in array | `'field__notin': 'a,b'` | `.whereNotIn(field, values)` |
| Is null | `'field__isnull': true` | `.whereIsNull(field, bool)` |

### Go

```go
import "github.com/lordace-coder/cocobase-go/cocobase"
client := cocobase.NewClient(cocobase.Config{ APIKey: "your-api-key" })
ctx := context.Background()

doc, err := client.CreateDocument(ctx, "collection", map[string]any{ ... })
doc, err := client.GetDocument(ctx, "collection", "id")
docs, err := client.ListDocuments(ctx, "collection", nil)
doc, err := client.UpdateDocument(ctx, "collection", "id", map[string]any{ ... })
err := client.DeleteDocument(ctx, "collection", "id")

// Filtering
query := cocobase.NewQuery().Where("active", true)
query = cocobase.NewQuery().GreaterThanOrEqual("age", 25).LessThanOrEqual("age", 40)
query = cocobase.NewQuery().Limit(10).Offset(20)
docs, err := client.ListDocuments(ctx, "collection", query)

// Auth
err := client.Register(ctx, "email", "password", nil)
```

### Python

```python
from cocobase import Cocobase
db = Cocobase(api_key='your-api-key')

doc = db.create_document('collection', { 'name': 'John' })
doc = db.get_document('collection', 'id')
docs = db.list_documents('collection')
docs = db.list_documents('collection', filters={ 'active': True, 'age__gte': 18 })
db.update_document('collection', 'id', { 'name': 'Jane' })
db.delete_document('collection', 'id')
```

---

## Cloud Functions

Cloud functions run in a **sandboxed Python 3.10 environment**. They are NOT the same as SDK calls — they use a different API (`db.query()` not `db.listDocuments()`).

### Execution URL

```
https://api.cocobase.buzz/functions/{function_id}/execute
```

### Function Structure

Every function is a `main()` function. Three global objects are always available — no imports needed:

| Object | Description |
|---|---|
| `req` / `request` | Incoming request (params, body, user, headers) |
| `db` | Database query API (MongoDB-like) |
| `render` | Jinja2 HTML renderer |
| `env` | Project/environment info |

### The `req` Object

```python
def main():
    # Get value from POST body or GET query param
    name = req.get('name', 'Guest')        # With default
    data = req.json()                       # Full payload as dict
    page = req.query_params.get('page', '1')
    auth_header = req.headers.get('authorization', '')
    method = req.method                     # 'GET' or 'POST'
    timestamp = req.timestamp
    user = req.user                         # AppUser or None
    project_id = req.proj
```

### User Authentication in Functions

```python
def main():
    user = req.user
    if not user:
        return {"error": "Authentication required"}, 401

    user_id = user.id
    email = user.email
    custom_data = user.data    # Custom user fields
    roles = user.roles
```

### Database API in Cloud Functions

**`db.query(collection, **filters)`** — Query a collection:

```python
result = db.query("posts",
    status="published",
    populate=["author", "category"],
    sort="created_at",
    order="desc",          # "asc" or "desc"
    limit=20,
    offset=0,
    # any filter operators as kwargs:
    views_gte="100",
    title_contains="python",
)
# Returns: { "data": [...], "total": 42, "has_more": True }
```

**`db.find_one(collection, **filters)`** — Get single document (returns `None` if not found):

```python
post = db.find_one("posts", id=post_id, populate=["author"])
if not post:
    return {"error": "Post not found"}, 404
```

**`db.query_users(**filters)`** — Query users:

```python
users = db.query_users(
    role="premium",
    age_gte="18",
    populate=["referred_by"],
    sort="created_at",
    order="desc",
    limit=50
)
```

**`db.find_user(**filters)`** — Get single user:

```python
user = db.find_user(id="user-123", populate=["company"])
user = db.find_user(email="john@example.com")
```

**User Relationship methods:**

```python
db.get_user_relationships("user-id", "followers", limit=50)
db.get_user_relationships("user-id", "following", limit=50)
db.get_user_relationships("user-id", "friends", limit=100)
db.get_user_collections("user-id", "posts", limit=20)
db.get_user_collections("user-id", "comments", filters={"status": "active"}, populate=["post"])
db.add_user_relationship("user-1", "user-2", "following")
db.remove_user_relationship("user-1", "user-2", "following")
db.add_user_relationship("user-1", "user-2", "friends", bidirectional=True)
```

### Cloud Function Filter Operators

Applied as keyword argument suffixes in `db.query()` and `db.query_users()`:

| Operator | Suffix | Example |
|---|---|---|
| Equal | (none) | `status="published"` |
| Not equal | `_ne` | `status_ne="draft"` |
| Greater than | `_gt` | `price_gt="100"` |
| Greater or equal | `_gte` | `age_gte="18"` |
| Less than | `_lt` | `price_lt="1000"` |
| Less or equal | `_lte` | `stock_lte="10"` |
| Contains | `_contains` | `title_contains="python"` |
| Starts with | `_startswith` | `name_startswith="john"` |
| Ends with | `_endswith` | `email_endswith="@gmail.com"` |
| In array | `_in` | `status_in="published,draft"` |
| Not in array | `_notin` | `category_notin="spam,nsfw"` |
| Is null | `_isnull` | `deleted_at_isnull="true"` |

### OR / Boolean Logic in Cloud Functions

```python
# Simple OR (same field, different values)
posts = db.query("posts", **{
    "[or]status": "published",
    "[or]status_2": "featured"
})

# Search across multiple fields
posts = db.query("posts", **{
    "[or:search]title_contains": "python",
    "[or:search]content_contains": "python"
})

# Named OR groups — (cat=tech OR cat=programming) AND (status=published OR status=featured)
posts = db.query("posts", **{
    "[or:cats]category": "tech",
    "[or:cats]category_2": "programming",
    "[or:status]status": "published",
    "[or:status]status_2": "featured"
})
```

### Response Types in Cloud Functions

```python
# JSON (default) — return a dict
def main():
    return { "success": True, "data": result }

# With status code — return a tuple
def main():
    if not req.user:
        return {"error": "Unauthorized"}, 401
    return {"success": True}, 200

# HTML — use render.render_html()
def main():
    return render.render_html("<h1>Hello</h1>")

# HTML with Jinja2 template variables
def main():
    posts = db.query("posts", status="published", limit=10)
    html = '''
    <ul>{% for post in posts %}<li>{{ post.title }}</li>{% endfor %}</ul>
    '''
    return render.render_html(html, {"posts": posts["data"]})
```

### Sending Email in Cloud Functions

```python
def main():
    result = req.send_mail(
        to="user@example.com",
        subject="Welcome!",
        template_id="welcome-template",
        context={ "username": "John", "link": "https://..." }
    )
    # Or with plain body
    result = req.send_mail(
        to=["user1@example.com", "user2@example.com"],
        subject="Notification",
        body="<h1>Hello!</h1>"
    )
    return {"email_sent": result}
```

### Pre-imported Python Modules (no import needed)

`json`, `datetime`, `timedelta`, `time`, `math`, `re`, `secrets`, `uuid`, `hashlib`, `base64`, `string`, `collections`

```python
# OTP (secure)
otp = ''.join([str(secrets.randbelow(10)) for _ in range(6)])

# Date math
start_date = (datetime.utcnow() - timedelta(days=30)).isoformat()

# Email validation
is_valid = bool(re.match(r'^[\w\.-]+@[\w\.-]+\.\w+$', email))
```

### Cloud Function Error Handling

```python
def main():
    try:
        result = db.query("posts", status="published", limit=20)
        return {"posts": result["data"]}
    except Exception as e:
        print(f"Error: {str(e)}")
        return {"error": "Internal server error"}, 500
```

---

## REST API Endpoint Patterns

| Operation | Method | Path |
|---|---|---|
| Create document | POST | `/collections/{col}/documents` |
| Get document | GET | `/collections/{col}/documents/{id}` |
| List documents | GET | `/collections/{col}/documents` |
| Update document | PATCH | `/collections/{col}/documents/{id}` |
| Delete document | DELETE | `/collections/{col}/documents/{id}` |
| Batch create | POST | `/collections/{col}/batch/documents` |
| Batch delete | POST | `/collections/{col}/batch/documents/delete` |
| Register | POST | `/auth/register` |
| Login | POST | `/auth/login` |
| Execute function | GET/POST | `/functions/{function_id}/execute` |

---

## Tone & Voice

- **Developer-first**: Write for developers who want to move fast. No fluff.
- **Confident and concise**: Short sentences. Active voice.
- **Friendly but precise**: Warm, not corporate. Use "you" naturally.
- **Action-oriented headings**: "Create Documents" not "Document Creation"

Good CocoBase voice: *"This is literally all you need to start"*, *"Master the four fundamental database operations"*, *"Works beautifully with all modern frameworks"*

Avoid: "In order to...", "It is important to note that...", passive voice.

---

## Page Structure (Standard Mintlify MDX Template)

```mdx
---
title: Page Title
description: One-sentence description for search/meta.
---

# Page Title

Short intro tagline — one line, action-oriented.

<Note>
Key concept or important callout here (use sparingly — one per major section max).
</Note>

## Section Title

Brief intro sentence.

<CodeGroup>
  <CodeBlock title="JavaScript">
  ```js
  // code
  ```
  </CodeBlock>
  <CodeBlock title="TypeScript">
  ```ts
  // code
  ```
  </CodeBlock>
  <CodeBlock title="Dart">
  ```dart
  // code
  ```
  </CodeBlock>
  <CodeBlock title="Go">
  ```go
  // code
  ```
  </CodeBlock>
  <CodeBlock title="Python">
  ```python
  # code
  ```
  </CodeBlock>
  <CodeBlock title="HTTP">
  ```bash
  curl ...
  ```
  </CodeBlock>
</CodeGroup>

---

## Best Practices

**1. Practice Title**

Brief explanation.

```js
// ✓ Good
// ✗ Bad
```

---

## Next Steps

<CardGroup cols={2}>
  <Card title="Related Page" href="/features/related-page">
    One line description.
  </Card>
</CardGroup>
```

### Callout types

```mdx
<Note>Informational tip or extra context.</Note>
<Warning>Something that could break things or cause data loss.</Warning>
<Tip>A shortcut, best practice, or optimization hint.</Tip>
<Info>Background context, not critical but useful.</Info>
```

---

## Code Example Rules

### Multi-language tab order (always use this order):
1. JavaScript
2. TypeScript (when type-safety is being demonstrated)
3. Dart
4. Go
5. Python
6. HTTP (curl)

**Cloud Functions pages are Python-only** — they don't use the SDK languages.

### Code style reminders

**JavaScript:** `import { Cocobase } from 'cocobase'` · async/await · `console.log()`
**Dart:** `import 'package:cocobase_flutter/cocobase_flutter.dart'` · `await` · `print()` · double underscore `__` for filter operators
**Go:** full import path · `context.Background()` · always check `err`
**Python SDK:** `from cocobase import Cocobase` · `db = Cocobase(api_key='...')`
**Python Cloud Functions:** no imports · use `req`, `db`, `render`, `env` globals directly
**HTTP:** curl with `-H "X-API-Key: your-api-key"` and `-H "Content-Type: application/json"`

### Use realistic field names in examples
`name`, `email`, `userId`, `title`, `content`, `status`, `createdAt`, `price`, `category_id` — not `foo`, `bar`, `test123`.

### Add timestamps to create/update examples (JS)
```js
createdAt: new Date().toISOString(),
updatedAt: new Date().toISOString()
```

---

## Doc Site Navigation (for correct internal `href` values)

```
Getting Started
├── /                                  Welcome To Cocobase
├── /quickstart                        Quickstart
└── /guides/getting-started            Getting Started

Core Concepts
├── /core-concepts/authentication
├── /core-concepts/collections
└── /core-concepts/data-types

Features
├── /features/crud-operations
├── /features/querying
├── /features/realtime
├── /features/relationships
├── /features/file-storage
├── /features/cloud-functions
└── /features/advanced

Cloud Functions
├── /cloud-functions/introduction      Database API reference
├── /cloud-functions/environment       Request/response handling
├── /cloud-functions/quick-reference   Cheat sheet
└── /cloud-functions/examples          Real-world examples

SDK Reference
└── /sdk-reference/flutter             Flutter SDK

Guides
├── /guides/best-practices
├── /guides/migrations
├── /guides/role-based-access
├── /guides/email-integration
└── /guides/troubleshooting
```

---

## Output Format

- **Full page request** → output complete Mintlify MDX including frontmatter, all sections, code tabs, best practices, Next Steps cards
- **Single section/snippet request** → output just that section with appropriate MDX components
- No placeholder text ("add more content here") — write the actual content
- All code examples must be working, realistic, and follow the language-specific conventions above
