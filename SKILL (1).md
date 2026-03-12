---
name: cocobase-docs
description: >
  Write, edit, and extend documentation pages for CocoBase (docs.cocobase.buzz), a Backend-as-a-Service platform. Use this skill whenever the user asks to write a doc page, create an API reference, add a guide, document an SDK method, write a feature page, write a cloud function doc or example, or produce any Mintlify MDX content for CocoBase. Also trigger when the user asks to update existing CocoBase docs, add code examples, or produce content in the CocoBase documentation style. Always use this skill for anything that will appear on docs.cocobase.buzz — even if the request sounds like "just write a quick example" or "add a section."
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
| SDK install | `npm install cocobase` |
| Dart package | `coco_base_flutter` |
| Go module | `github.com/lordace-coder/cocobase-go/cocobase` |
| Python package | `cocobase` |
| Dashboard | `cocobase.buzz/dashboard` |
| Docs home | `docs.cocobase.buzz` |

---

## Tone & Voice

- **Developer-first**: Write for developers who want to move fast. No fluff.
- **Confident and concise**: Short sentences. Active voice.
- **Friendly but precise**: Warm, not corporate. Use "you" naturally.
- **Action-oriented headings**: "Create Documents", "Handle Errors" — not "Document Creation"
- **Positive framing**: Lead with what works. Callouts for caveats.

**Good examples of CocoBase tone:**
- "This is literally all you need to start"
- "Master the four fundamental database operations"
- "Works beautifully with all modern frameworks"

**Avoid:** "In order to...", passive voice, over-explaining obvious things.

---

## Doc Site Navigation Structure

```
Getting Started
├── Welcome To Cocobase       /
├── Quickstart                /quickstart
└── Getting Started           /guides/getting-started

Core Concepts
├── Authentication            /core-concepts/authentication
├── Collections & Documents   /core-concepts/collections
└── Data Types                /core-concepts/data-types

Features
├── CRUD Operations           /features/crud-operations
├── Query & Filtering         /features/querying
├── Real-time Updates         /features/realtime
├── Relationships             /features/relationships
├── File Storage              /features/file-storage
├── Cloud Functions           /features/cloud-functions
└── Advanced Features         /features/advanced

Cloud Functions
├── Introduction              /cloud-functions/introduction
├── Execution Environment     /cloud-functions/environment
├── Quick Reference           /cloud-functions/quick-reference
└── Examples                  /cloud-functions/examples

SDK Reference
└── Flutter SDK               /sdk-reference/flutter

Guides
├── Best Practices            /guides/best-practices
├── Database Migrations       /guides/migrations
├── Role-Based Access Control /guides/role-based-access
├── Email Integration         /guides/email-integration
└── Troubleshooting           /guides/troubleshooting
```

---

## Page Structure (Standard Template)

```mdx
---
title: Page Title
description: One-sentence description shown in search and meta tags.
---

# Page Title

Short intro tagline (one line, action-oriented)

# Section Title

Brief intro. Use a callout for key concepts.

<Note>
Key concept or important caveat here.
</Note>

## Sub-section

<CodeGroup>
  <CodeBlock title="JavaScript">
  ```js
  // code here
  ```
  </CodeBlock>
  <CodeBlock title="Dart">
  ```dart
  // code here
  ```
  </CodeBlock>
  <CodeBlock title="Go">
  ```go
  // code here
  ```
  </CodeBlock>
  <CodeBlock title="Python">
  ```python
  # code here
  ```
  </CodeBlock>
  <CodeBlock title="HTTP">
  ```bash
  # curl here
  ```
  </CodeBlock>
</CodeGroup>

---

## Best Practices

**1. Title**
Brief explanation + code example.

---

## Next Steps

<CardGroup cols={2}>
  <Card title="Related Page" href="/features/related-page">
    One line description.
  </Card>
</CardGroup>
```

---

## SDK Code Patterns

### Always include all 5 language tabs unless a language genuinely doesn't apply

**JavaScript/TypeScript:**
```js
import { Cocobase } from 'cocobase';
const db = new Cocobase({ apiKey: 'your-api-key' });
const result = await db.someMethod('collection', data);
```

**Dart:**
```dart
import 'package:coco_base_flutter/coco_base_flutter.dart';
final db = Cocobase(CocobaseConfig(apiKey: 'your-api-key'));
final result = await db.someMethod('collection', { 'key': 'value' });
```

**Go:**
```go
import "github.com/lordace-coder/cocobase-go/cocobase"
client := cocobase.NewClient(cocobase.Config{ APIKey: "your-api-key" })
ctx := context.Background()
result, err := client.SomeMethod(ctx, "collection", data)
if err != nil { log.Fatal(err) }
```

**Python:**
```python
from cocobase import Cocobase
db = Cocobase(api_key='your-api-key')
result = db.some_method('collection', {'key': 'value'})
```

**HTTP:**
```bash
curl -X POST https://api.cocobase.buzz/collections/{collection}/documents \
  -H "X-API-Key: your-api-key" \
  -H "Content-Type: application/json" \
  -d '{ "key": "value" }'
```

### SDK Method Reference

```js
// Documents
db.createDocument(collection, data)
db.createDocuments(collection, [data])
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
db.watchCollection(collection, callback)
db.watchDocument(collection, id, callback)

// Storage
db.storage.upload(file, { cdn: true })
db.storage.getUrl(fileId)
db.storage.delete(fileId)
```

### REST API Endpoint Patterns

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
| Execute function | POST/GET | `/functions/{function_id}/execute` |

---

## Cloud Functions — Complete Reference

Cloud functions run in a **sandboxed Python 3.10 environment**. They are written in **Python only** — do NOT add multi-language tabs for cloud function bodies.

### Execution URL
```
https://api.cocobase.buzz/functions/{function_id}/execute
```
Call with GET (query params) or POST (JSON body).

### Global Objects Available (no import needed)

| Object | Purpose |
|---|---|
| `db` | Database API — query and manage data |
| `req` / `request` | Incoming request data |
| `render` | Render HTML with Jinja2 |
| `env` | Project and environment info (`env.project_id`, `env.runtime`) |

Plus these Python stdlib modules are pre-imported (no import statement needed):
`json`, `datetime`, `timedelta`, `time`, `math`, `re`, `secrets`, `uuid`, `hashlib`, `base64`, `string`, `collections`

### The `req` Object

```python
def main():
    name = req.get('name', 'Guest')       # from POST body or GET query param
    data = req.json()                      # entire payload as dict
    page = req.query_params.get('page', '1')
    token = req.headers.get('authorization', '')
    method = req.method                    # 'GET' or 'POST'
    user = req.user                        # AppUser or None
    # user.id, user.email, user.data, user.roles
    project_id = req.proj
```

### Sending Email

```python
req.send_mail(
    to="user@example.com",
    subject="Welcome!",
    template_id="welcome-template",        # optional
    context={"username": "John"},          # for template variables
    body="<h1>Hello!</h1>"                 # or plain body
)
```

### Response Types

```python
# JSON — return a dict
def main():
    return {"success": True, "data": {...}}

# With status code — return a tuple
def main():
    if not req.user:
        return {"error": "Unauthorized"}, 401
    return {"success": True}, 200

# HTML
def main():
    return render.render_html("<h1>Hello!</h1>")

# HTML with Jinja2
def main():
    posts = db.query("posts", status="published", limit=10)
    html = '''{% for post in posts %}<h2>{{ post.title }}</h2>{% endfor %}'''
    return render.render_html(html, {'posts': posts['data']})
```

### Database API (`db`) in Cloud Functions

This is a MongoDB-style query API — different from the client SDK.

**`db.query(collection, **filters)`**
```python
result = db.query("posts",
    status="published",
    populate=["author", "category"],
    sort="created_at",
    order="desc",        # "asc" or "desc"
    limit=20,
    offset=0
)
# Returns: { "data": [...], "total": 42, "has_more": True }
```

**`db.find_one(collection, **filters)`** → single doc dict or `None`

**`db.query_users(**filters)`** → same as `db.query` but for users

**`db.find_user(**filters)`** → single user dict or `None`

**User relationship methods:**
```python
db.get_user_relationships(user_id, "followers"|"following"|"friends", limit=50)
db.get_user_collections(user_id, "posts", limit=20)
db.add_user_relationship(user_id, target_id, "following")
db.remove_user_relationship(user_id, target_id, "following")
db.add_user_relationship(user_id, target_id, "friends", bidirectional=True)
```

### Filter Operators

All filter values are strings.

| Operator | Suffix | Example |
|---|---|---|
| Equal | (none) | `status="published"` |
| Not equal | `_ne` | `status_ne="draft"` |
| Greater than | `_gt` | `views_gt="100"` |
| Greater or equal | `_gte` | `age_gte="18"` |
| Less than | `_lt` | `price_lt="1000"` |
| Less or equal | `_lte` | `stock_lte="10"` |
| Contains | `_contains` | `title_contains="python"` |
| Starts with | `_startswith` | `name_startswith="john"` |
| Ends with | `_endswith` | `email_endswith="@gmail.com"` |
| In array | `_in` | `status_in="published,featured"` |
| Not in array | `_notin` | `category_notin="spam,nsfw"` |
| Is null | `_isnull` | `deleted_at_isnull="true"` |

### Boolean Logic (OR Queries)

```python
# OR on same field
db.query("posts", **{"[or]status": "published", "[or]status_2": "featured"})

# OR across fields (search)
db.query("posts", **{
    "[or:search]title_contains": "python",
    "[or:search]content_contains": "python"
})

# Named OR groups — (cats OR programming) AND (published OR featured)
db.query("posts", **{
    "[or:cats]category": "tech",
    "[or:cats]category_2": "programming",
    "[or:status]status": "published",
    "[or:status]status_2": "featured"
})
```

### Relationship Population

```python
db.query("posts", populate=["author"])
db.query("posts", populate=["author", "category", "tags"])
db.query("posts", populate=["author.company.location"])       # deep/nested
db.query("posts", **{"author.role": "admin"}, populate=["author"])  # filter by related
db.query("posts", populate=["author"], select=["id", "title", "author"])  # select fields
```

**Field naming convention:**
```python
# Single reference (belongs_to) — _id suffix
{ "author_id": "user-123", "category_id": "cat-1" }

# Multiple references (has_many) — _ids suffix
{ "tag_ids": ["tag-1", "tag-2"] }

# Populate using field name without _id suffix
populate=["author", "category", "tags"]
```

### Common Cloud Function Patterns

**Pagination:**
```python
def main():
    page = int(req.get("page", "1"))
    per_page = 20
    result = db.query("posts", status="published",
        sort="created_at", order="desc",
        limit=per_page, offset=(page - 1) * per_page)
    return {"data": result["data"], "total": result["total"], "has_more": result["has_more"]}
```

**Full-text search:**
```python
def main():
    keyword = req.get("keyword", "")
    posts = db.query("posts", **{
        "[or:search]title_contains": keyword,
        "[or:search]content_contains": keyword,
        "status": "published"
    }, limit=20)
    return {"posts": posts["data"]}
```

**Auth guard:**
```python
def main():
    user = req.user
    if not user:
        return {"error": "Authentication required"}, 401
```

**OTP generation:**
```python
def main():
    otp = ''.join([str(secrets.randbelow(10)) for _ in range(6)])
    req.send_mail(to=req.get('email'), subject="Your OTP", body=f"Your OTP is: {otp}")
    return {"otp_sent": True}
```

**Social feed:**
```python
def main():
    user_id = req.get("user_id")
    following = db.get_user_relationships(user_id, "following")
    following_ids = [u["id"] for u in following["data"]]
    following_ids.append(user_id)
    filters = {"status": "published"}
    for idx, uid in enumerate(following_ids[:50]):
        filters[f"[or:authors]author_id_{idx}"] = uid
    feed = db.query("posts", **filters,
        populate=["author", "attachments"],
        sort="created_at", order="desc", limit=20)
    return {"feed": feed["data"]}
```

**Error handling (always wrap):**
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

## Mintlify Components

```mdx
<Note>Info tip.</Note>
<Warning>Could break things.</Warning>
<Tip>Best practice or shortcut.</Tip>
<Info>Background context.</Info>

<CodeGroup>
  <CodeBlock title="JavaScript">```js ... ```</CodeBlock>
  <CodeBlock title="Python">```python ... ```</CodeBlock>
</CodeGroup>

<CardGroup cols={2}>
  <Card title="Title" href="/path">One line description.</Card>
</CardGroup>

<Steps>
  <Step title="Step Title">Explanation.</Step>
</Steps>
```

Use callouts sparingly — one per major section at most.

---

## Cloud Functions — Complete Reference

Cloud Functions are **Python 3.10** serverless functions. They run server-side with their own API. Always write Cloud Function code in **Python only** — no JS/Dart/Go tabs.

### Execution URL
```
https://api.cocobase.buzz/functions/{function_id}/execute
```
Call with GET (query params) or POST (JSON body).

### Global objects — available in every function, no import needed

| Object | Purpose |
|---|---|
| `req` / `request` | Incoming request data |
| `db` | Database query API |
| `render` | Jinja2 HTML renderer |
| `env` | Project & runtime info |

### Standard library modules — available without import
`json`, `datetime`, `timedelta`, `time`, `math`, `re`, `secrets`, `uuid`, `hashlib`, `base64`, `string`, `collections`

---

### The `req` object

```python
def main():
    name = req.get('name', 'default')       # From POST body OR GET query param
    data = req.json()                        # Full POST payload as dict
    page = req.query_params.get('page', '1') # GET params only
    token = req.headers.get('authorization', '')
    method = req.method                      # 'GET' or 'POST'
    user = req.user                          # Authenticated AppUser or None
    # user.id, user.email, user.data, user.roles
    project_id = req.proj
```

**Send email:**
```python
req.send_mail(
    to="user@example.com",
    subject="Welcome!",
    template_id="welcome-template",   # optional
    context={"username": "John"},     # for templates
    body="<h1>Hello!</h1>"            # or plain HTML body
)
```

---

### `db` — Database API

```python
# Query a collection
db.query("posts",
    populate=["author", "category"],  # expand relationships
    select=["id", "title"],           # fields to return (default: all)
    sort="created_at", order="desc",
    limit=10, offset=0,
    **filters                         # dynamic filter kwargs
)
# Returns: { "data": [...], "total": 42, "has_more": True }

# Get single document
db.find_one("posts", id="post-123", populate=["author"])  # returns dict or None

# Users
db.query_users(role="premium", age_gte="18", limit=50)
db.find_user(id="user-123", populate=["company"])
db.find_user(email="john@example.com")

# User relationships
db.get_user_relationships("user-123", "followers", limit=50)
db.get_user_relationships("user-123", "following", limit=50)
db.get_user_relationships("user-123", "friends", limit=100)
db.add_user_relationship("user-1", "user-2", "following")
db.remove_user_relationship("user-1", "user-2", "following")
db.add_user_relationship("user-1", "user-2", "friends", bidirectional=True)

# User's documents
db.get_user_collections("user-123", "posts", limit=20)
db.get_user_collections("user-123", "comments", filters={"status": "active"})
```

---

### Filter Operators (suffix on field name)

| Operator | Suffix | Example |
|---|---|---|
| Equal | (none) | `status="published"` |
| Not equal | `_ne` | `status_ne="draft"` |
| Greater than | `_gt` | `views_gt="100"` |
| Greater or equal | `_gte` | `age_gte="18"` |
| Less than | `_lt` | `price_lt="1000"` |
| Less or equal | `_lte` | `stock_lte="10"` |
| Contains (case-insensitive) | `_contains` | `title_contains="python"` |
| Starts with | `_startswith` | `name_startswith="john"` |
| Ends with | `_endswith` | `email_endswith="@gmail.com"` |
| In array | `_in` | `status_in="published,featured"` |
| Not in array | `_notin` | `category_notin="spam,nsfw"` |
| Is null | `_isnull` | `deleted_at_isnull="true"` |

> **Important:** All filter values are strings, even numbers: `price_gte="50"` not `price_gte=50`.

---

### Boolean / OR Logic

```python
# Simple OR — same field, different values
db.query("posts", **{"[or]status": "published", "[or]status_2": "featured"})

# OR across fields — search pattern
db.query("posts", **{"[or]title_contains": "python", "[or]content_contains": "python"})

# Named OR groups — (category=tech OR programming) AND (status=published OR featured)
db.query("posts", **{
    "[or:cats]category": "tech",
    "[or:cats]category_2": "programming",
    "[or:status]status": "published",
    "[or:status]status_2": "featured"
})
```

---

### Response Types

```python
# JSON (default)
def main():
    return {"success": True, "data": {...}}

# With status code
def main():
    if not req.user:
        return {"error": "Unauthorized"}, 401
    return {"success": True}, 200

# HTML with Jinja2 templates
def main():
    posts = db.query("posts", status="published", limit=10)
    html = '''<html><body>
      {% for post in posts %}<h2>{{ post.title }}</h2>{% endfor %}
    </body></html>'''
    return render.render_html(html, {"posts": posts["data"]})
```

---

### Common Patterns (copy-paste ready)

**Auth guard:**
```python
user = req.user
if not user:
    return {"error": "Authentication required"}, 401
```

**Pagination:**
```python
page = int(req.get("page", "1"))
per_page = 20
result = db.query("posts", status="published",
    limit=per_page, offset=(page - 1) * per_page,
    sort="created_at", order="desc")
return {"data": result["data"], "page": page, "total": result["total"], "has_more": result["has_more"]}
```

**Full-text search:**
```python
keyword = req.get("keyword", "")
posts = db.query("posts", **{
    "[or]title_contains": keyword,
    "[or]content_contains": keyword,
    "status": "published"
}, limit=20)
```

**OTP generation:**
```python
otp = ''.join([str(secrets.randbelow(10)) for _ in range(6)])
```

**Error handling:**
```python
def main():
    try:
        result = db.query("posts", status="published")
        return {"posts": result["data"]}
    except Exception as e:
        print(f"Error: {str(e)}")
        return {"error": "Internal server error"}, 500
```

---

### Cloud Function Doc Page Template (MDX)

Cloud function pages use Python-only code blocks — no multi-language tabs:

```mdx
---
title: Function Name
description: What this function does.
---

# Function Name

One-line tagline.

## Overview

Brief description and use case.

## Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `param` | string | Yes | What it does |

## Example

```python
def main():
    # code here
    return {"result": ...}
```

## Response

```json
{ "result": "..." }
```

## Error Handling

```python
def main():
    try:
        result = some_operation()
        return {"result": result}
    except Exception as e:
        return {"error": str(e)}, 500
```

## Next Steps

<CardGroup cols={2}>
  <Card title="Quick Reference" href="/cloud-functions/quick-reference">Common patterns cheat sheet.</Card>
  <Card title="Examples" href="/cloud-functions/examples">Real-world code examples.</Card>
</CardGroup>
```

---

## Output Rules

- Full doc page → complete Mintlify MDX with frontmatter, all components, all language tabs — ready to paste.
- Single section or snippet → just that section with correct MDX components.
- Cloud function code → **Python only**, no multi-language tabs.
- Use realistic field names: `name`, `email`, `userId`, `title`, `createdAt`. Not `foo`, `bar`, `test123`.
- Add timestamps to create/update SDK examples: `createdAt: new Date().toISOString()`.
- No placeholder text — write the actual content.
