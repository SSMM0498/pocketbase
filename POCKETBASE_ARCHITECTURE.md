# PocketBase: Complete Architecture & Implementation Guide

## Overview

PocketBase is an **open-source backend-as-a-service (BaaS)** written in Go that provides a complete backend solution in a single executable. It combines an embedded SQLite database, RESTful API, real-time subscriptions, file storage, authentication, and extensibility through JavaScript plugins.

## Core Architecture

### 1. **App Core** (`core/base.go`, `core/app.go`)

The **App Core** is the central orchestrator of the entire PocketBase application.

#### Key Structure:
```go
type BaseApp struct {
    config              *BaseAppConfig
    store               *store.Store[string, any]    // Runtime data store
    cron                *cron.Cron                   // Scheduled tasks
    settings            *Settings                     // Application settings
    subscriptionsBroker *subscriptions.Broker        // Realtime connections
    logger              *slog.Logger

    // Database connections
    concurrentDB        dbx.Builder      // Main DB (read/write)
    nonconcurrentDB     dbx.Builder      // Main DB (transactions)
    auxConcurrentDB     dbx.Builder      // Auxiliary DB (logs)
    auxNonconcurrentDB  dbx.Builder

    // Event Hooks (100+ hooks for lifecycle events)
    onBootstrap         *hook.Hook[*BootstrapEvent]
    onServe             *hook.Hook[*ServeEvent]
    onModelCreate       *hook.Hook[*ModelEvent]
    onRecordCreate      *hook.Hook[*RecordEvent]
    // ... many more hooks
}
```

#### Responsibilities:
- **Database Management**: Manages SQLite connections for `data.db` (collections & records) and `auxiliary.db` (logs)
- **Settings Management**: Loads and persists application configuration
- **Event System**: Provides 100+ event hooks for extensibility
- **Cron Jobs**: Manages scheduled tasks
- **Realtime Broker**: Orchestrates Server-Sent Events (SSE) for live updates
- **Filesystem**: Coordinates local/S3 file storage

#### Bootstrap Process:
```mermaid
sequenceDiagram
    participant CLI
    participant PocketBase
    participant AppCore
    participant Database
    participant Settings

    CLI->>PocketBase: pocketbase serve
    PocketBase->>AppCore: New()
    AppCore->>AppCore: Initialize hooks, store, cron
    AppCore->>AppCore: Bootstrap()
    AppCore->>Database: Open data.db & auxiliary.db
    AppCore->>Settings: ReloadSettings()
    AppCore->>AppCore: Run migrations
    AppCore->>AppCore: Trigger OnBootstrap event
    AppCore->>CLI: Start HTTP server
```

---

### 2. **Collections** (`core/collection_model.go`)

Collections are **blueprints** that define the structure and rules for data storage.

#### Collection Types:
```go
const (
    CollectionTypeBase = "base"  // General-purpose collections
    CollectionTypeAuth = "auth"  // User authentication collections
    CollectionTypeView = "view"  // Read-only SQL views
)
```

#### Structure:
```go
type Collection struct {
    BaseModel          // Id, Created, Updated
    Name       string  // Collection name (e.g., "posts")
    Type       string  // base, auth, or view
    Fields     FieldsList  // List of field definitions

    // Access Rules (nil = deny all)
    ListRule   *string  // Who can list records
    ViewRule   *string  // Who can view a record
    CreateRule *string  // Who can create records
    UpdateRule *string  // Who can update records
    DeleteRule *string  // Who can delete records

    // Type-specific options
    AuthOptions   AuthCollectionOptions   // For auth collections
    ViewOptions   ViewCollectionOptions   // For view collections
}
```

#### How Collections Work:

1. **Storage**: Collection definitions are stored in the `_collections` table in `data.db`
2. **Table Sync**: When a collection is created/updated, `SyncRecordTableSchema()` creates/modifies the corresponding SQL table
3. **Caching**: Collections are cached in memory for fast access via `FindCachedCollectionByNameOrId()`

**Example Flow:**
```mermaid
sequenceDiagram
    participant AdminUI
    participant API
    participant AppCore
    participant Database

    AdminUI->>API: Create collection "posts"
    API->>AppCore: Save(collection)
    AppCore->>Database: INSERT INTO _collections
    AppCore->>Database: CREATE TABLE posts (...)
    AppCore->>AppCore: ReloadCachedCollections()
    AppCore->>AdminUI: Success
```

---

### 3. **Fields** (`core/field.go`, `core/field_*.go`)

Fields define the **individual data attributes** within a collection.

#### Field Interface:
```go
type Field interface {
    GetId() string
    GetName() string
    Type() string                    // "text", "number", "email", etc.
    ColumnType(app App) string       // SQL column type
    PrepareValue(record *Record, raw any) (any, error)
    ValidateValue(ctx context.Context, app App, record *Record) error
    ValidateSettings(ctx context.Context, app App, collection *Collection) error
}
```

#### Built-in Field Types:
| Type | File | Description |
|------|------|-------------|
| `text` | `field_text.go` | Short/long text with min/max/pattern validation |
| `number` | `field_number.go` | Integers or floats with min/max constraints |
| `bool` | `field_bool.go` | True/false values |
| `date` | `field_date.go` | Date/time values |
| `email` | `field_email.go` | Email with validation |
| `password` | `field_password.go` | Hashed passwords (bcrypt) |
| `file` | `field_file.go` | File uploads with thumbnails |
| `relation` | `field_relation.go` | Links to other records |
| `select` | `field_select.go` | Single/multiple choice from options |
| `editor` | `field_editor.go` | Rich text (HTML) |
| `json` | `field_json.go` | Arbitrary JSON data |
| `geopoint` | `field_geo_point.go` | Latitude/longitude coordinates |
| `autodate` | `field_autodate.go` | Auto-set created/updated timestamps |

#### Example Field Implementation (TextField):
```go
type TextField struct {
    Id       string
    Name     string
    System   bool
    Hidden   bool
    Required bool
    Min      int     // Minimum length
    Max      int     // Maximum length
    Pattern  string  // Regex pattern
}

func (f *TextField) ColumnType(app App) string {
    return "TEXT DEFAULT '' NOT NULL"
}

func (f *TextField) ValidateValue(ctx context.Context, app App, record *Record) error {
    val := record.GetString(f.Name)

    if f.Required && val == "" {
        return errors.New("field is required")
    }

    if len(val) < f.Min || (f.Max > 0 && len(val) > f.Max) {
        return errors.New("invalid length")
    }

    return nil
}
```

---

### 4. **Records** (`core/record_model.go`)

Records are the **actual data entries** stored in collections.

#### Structure:
```go
type Record struct {
    collection   *Collection
    data         *store.Store[string, any]  // Field values
    originalData map[string]any              // For change tracking
    expand       *store.Store[string, any]  // Expanded relations

    BaseModel    // Id, Created, Updated (system fields)
}
```

#### CRUD Operations:

**Create:**
```go
collection := app.FindCollectionByNameOrId("posts")
record := core.NewRecord(collection)
record.Set("title", "Hello World")
record.Set("content", "My first post")
app.Save(record)  // Triggers OnRecordCreate hooks
```

**Read:**
```go
record, err := app.FindRecordById("posts", "abc123")
title := record.GetString("title")
```

**Update:**
```go
record.Set("title", "Updated Title")
app.Save(record)  // Triggers OnRecordUpdate hooks
```

**Delete:**
```go
app.Delete(record)  // Triggers OnRecordDelete hooks
```

#### Auth Records:
Auth collections have special methods:
```go
record.Email()              // Get email
record.SetPassword("pass")  // Hash and set password
record.ValidatePassword("pass")  // Verify password
record.NewAuthToken()       // Generate JWT token
```

---

### 5. **API Endpoints & Routing** (`apis/base.go`, `apis/record_crud.go`)

PocketBase automatically generates REST APIs for all collections.

#### Router Setup:
```go
func NewRouter(app core.App) (*router.Router[*core.RequestEvent], error) {
    pbRouter := router.NewRouter(...)

    // Global middlewares
    pbRouter.Bind(activityLogger())
    pbRouter.Bind(panicRecover())
    pbRouter.Bind(loadAuthToken())     // Extract user from JWT
    pbRouter.Bind(securityHeaders())

    apiGroup := pbRouter.Group("/api")
    bindRecordCrudApi(app, apiGroup)   // Auto-generated CRUD
    bindRecordAuthApi(app, apiGroup)   // Auth endpoints
    bindRealtimeApi(app, apiGroup)     // SSE endpoints
    // ... more API groups

    return pbRouter, nil
}
```

#### Auto-Generated Endpoints:

**Collection: `posts`**
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/collections/posts/records` | List all records |
| `GET` | `/api/collections/posts/records/:id` | Get single record |
| `POST` | `/api/collections/posts/records` | Create record |
| `PATCH` | `/api/collections/posts/records/:id` | Update record |
| `DELETE` | `/api/collections/posts/records/:id` | Delete record |

#### Request Flow:
```mermaid
sequenceDiagram
    participant Client
    participant Middleware
    participant Handler
    participant AppCore
    participant Database

    Client->>Middleware: POST /api/collections/posts/records
    Middleware->>Middleware: loadAuthToken() - extract user
    Middleware->>Middleware: rateLimit() - check limits
    Middleware->>Handler: recordCreate()
    Handler->>AppCore: Validate access rules
    Handler->>AppCore: Trigger OnRecordCreate hooks
    AppCore->>Database: INSERT INTO posts
    AppCore->>Handler: Trigger OnRecordAfterCreate hooks
    Handler->>Client: Return created record (JSON)
```

#### Custom Routes (via JSVM or Go):
```go
app.OnServe().BindFunc(func(e *core.ServeEvent) error {
    e.Router.GET("/custom", func(re *core.RequestEvent) error {
        return re.JSON(200, map[string]string{"message": "Hello"})
    })
    return e.Next()
})
```

---

### 6. **Authentication Providers** (`tools/auth/`, `apis/record_auth_with_oauth2.go`)

PocketBase supports OAuth2 for external authentication (Google, GitHub, etc.).

#### OAuth2 Flow:
```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant PocketBase
    participant GoogleOAuth
    participant Database

    User->>Frontend: Click "Login with Google"
    Frontend->>PocketBase: GET /api/collections/users/auth-methods
    PocketBase->>Frontend: authUrl for Google
    Frontend->>User: Redirect to Google
    User->>GoogleOAuth: Login & authorize
    GoogleOAuth->>PocketBase: Redirect with code
    PocketBase->>GoogleOAuth: Exchange code for token
    GoogleOAuth->>PocketBase: Access token + user info
    PocketBase->>Database: Find/Create user record
    PocketBase->>Database: Link to ExternalAuth
    PocketBase->>Frontend: JWT auth token
    Frontend->>User: Logged in
```

#### Provider Implementation:
```go
// tools/auth/auth.go
type Provider interface {
    BuildAuthURL(state string) string
    FetchToken(code string) (*oauth2.Token, error)
    FetchAuthUser(token *oauth2.Token) (*AuthUser, error)
}

// Standardized user data
type AuthUser struct {
    Id           string
    Email        string
    Name         string
    AvatarURL    string
    AccessToken  string
    RefreshToken string
}
```

---

### 7. **Realtime Subscriptions** (`apis/realtime.go`, `tools/subscriptions/`)

PocketBase uses **Server-Sent Events (SSE)** for real-time updates.

#### Architecture:
```go
// Broker manages all connected clients
type Broker struct {
    store *store.Store[string, Client]
}

// Each client has subscriptions
type Client interface {
    Id() string
    Channel() chan Message
    Subscribe(topics ...string)
    Send(msg Message)
}
```

#### Subscription Flow:
```mermaid
sequenceDiagram
    participant Frontend
    participant SSE
    participant Broker
    participant Database
    participant AdminUI

    Frontend->>SSE: GET /api/realtime (establish connection)
    SSE->>Broker: Register client
    Broker->>Frontend: PB_CONNECT {clientId}

    Frontend->>SSE: POST /api/realtime {subscriptions: ["posts"]}
    SSE->>Broker: Client.Subscribe("posts")

    AdminUI->>Database: CREATE post record
    Database->>Broker: Trigger OnRecordAfterCreate
    Broker->>Broker: Check clients subscribed to "posts"
    Broker->>Broker: Verify client has view access
    Broker->>Frontend: SSE message {action: "create", record: {...}}
    Frontend->>User: Update UI instantly
```

#### Client-Side (JavaScript):
```javascript
const pb = new PocketBase('http://localhost:8090');

pb.realtime.subscribe('posts', (e) => {
    console.log(e.action);  // "create", "update", or "delete"
    console.log(e.record);  // The changed record
});
```

#### Topic Patterns:
- `posts` - All changes in "posts" collection
- `posts/RECORD_ID` - Changes to specific record
- `users` - All user changes

#### Access Control:
Realtime messages respect collection access rules:
```go
func realtimeBroadcastRecord(app core.App, action string, record *core.Record) error {
    for _, client := range broker.Clients() {
        // Check if client is subscribed to this topic
        if !client.HasSubscription(record.Collection().Name) {
            continue
        }

        // Verify client can view this record
        if !app.CanAccessRecord(record, client.RequestInfo, collection.ViewRule) {
            continue  // Don't send if no access
        }

        client.Send(Message{
            Name: record.Collection().Name,
            Data: record,
        })
    }
}
```

---

### 8. **Filesystem Management** (`tools/filesystem/`, `core/field_file.go`)

PocketBase handles file uploads, storage, and thumbnail generation.

#### Storage Options:
```go
// Local filesystem
fs, _ := filesystem.NewLocal("./pb_data/storage")

// S3-compatible storage
fs, _ := filesystem.NewS3(
    bucketName, region, endpoint,
    accessKey, secretKey, forcePathStyle,
)
```

#### File Field:
```go
type FileField struct {
    Name      string
    MaxSelect int       // Max files allowed
    MaxSize   int64     // Max file size (bytes)
    MimeTypes []string  // Allowed MIME types
    Thumbs    []string  // Thumbnail sizes (e.g., "100x100", "800x600f")
    Protected bool      // Require auth to download
}
```

#### Thumbnail Generation:
```go
// Accessing files
// Original: /api/files/posts/RECORD_ID/image.jpg
// Thumb:    /api/files/posts/RECORD_ID/image.jpg?thumb=100x100

func (api *fileApi) download(e *core.RequestEvent) error {
    thumbSize := e.Request.URL.Query().Get("thumb")

    if thumbSize != "" {
        thumbPath := fmt.Sprintf("thumbs_%s_%s", thumbSize, filename)

        if !fsys.Exists(thumbPath) {
            // Generate thumbnail on-demand
            fsys.CreateThumb(originalPath, thumbPath, thumbSize)
        }

        return fsys.Serve(e.Response, e.Request, thumbPath, filename)
    }

    return fsys.Serve(e.Response, e.Request, originalPath, filename)
}
```

#### Upload Flow:
```mermaid
sequenceDiagram
    participant Client
    participant API
    participant FileField
    participant Filesystem
    participant S3

    Client->>API: POST /api/collections/posts/records (multipart/form-data)
    API->>FileField: Intercept() with file data
    FileField->>FileField: Validate MIME type, size
    FileField->>FileField: Generate unique filename
    FileField->>Filesystem: UploadFile()
    Filesystem->>S3: Upload original file
    API->>API: Save record with filename
    API->>Client: Return record with file metadata
```

---

### 9. **Settings** (`core/settings_model.go`, `apis/settings.go`)

Settings provide persistent application configuration.

#### Structure:
```go
type Settings struct {
    Meta         MetaConfig         // App name, URL, sender email
    SMTP         SMTPConfig         // Email server settings
    S3           S3Config           // Cloud storage credentials
    Backups      BackupsConfig      // Backup schedule
    RateLimits   RateLimitsConfig   // API rate limiting
    TrustedProxy TrustedProxyConfig // Reverse proxy config
    Batch        BatchConfig        // Batch API settings
    Logs         LogsConfig         // Log retention
}

type MetaConfig struct {
    AppName       string
    AppURL        string
    SenderName    string
    SenderAddress string
    HideControls  bool
}
```

#### Persistence:
- Settings are stored as JSON in the `_params` table in `data.db`
- Can be encrypted using `ENCRYPTION_KEY` environment variable
- Loaded during `Bootstrap()` and cached in memory

#### Access:
```go
// In code
app.Settings().Meta.AppName = "My App"
app.Save(app.Settings())

// Via API (admin only)
PATCH /api/settings
{
  "meta": {
    "appName": "My App"
  }
}
```

---

### 10. **JSVM Plugin** (`plugins/jsvm/`)

The JavaScript Virtual Machine plugin allows extending PocketBase with JavaScript.

#### How It Works:
```mermaid
sequenceDiagram
    participant PB_Hooks
    participant JSVM_Plugin
    participant Goja_Runtime
    participant AppCore

    PB_Hooks->>JSVM_Plugin: Load *.pb.js files
    JSVM_Plugin->>Goja_Runtime: Create JS VM
    JSVM_Plugin->>Goja_Runtime: Bind $app, routerAdd, cronAdd
    Goja_Runtime->>PB_Hooks: Execute script
    PB_Hooks->>AppCore: Register Go handlers (wrapped)

    Note over AppCore: When event occurs...
    AppCore->>JSVM_Plugin: Trigger Go handler
    JSVM_Plugin->>Goja_Runtime: Execute JS callback
    Goja_Runtime->>AppCore: Return result
```

#### JavaScript API:
```javascript
// pb_hooks/main.pb.js

// Custom API route
routerAdd("GET", "/api/hello", (e) => {
    return e.json(200, { message: "Hello from JS!" });
});

// Event hook
$app.onRecordAfterCreate((e) => {
    if (e.record.collection().name === "posts") {
        console.log("New post:", e.record.get("title"));
    }
});

// Cron job
cronAdd("cleanup", "0 2 * * *", () => {
    // Runs every day at 2 AM
    const old = $app.findRecordsByFilter("posts", "created < @now.subtract(30d)");
    old.forEach(r => $app.delete(r));
});

// Database access
const posts = $app.findRecordsByFilter("posts", "status = 'published'");
```

#### Bindings:
The plugin exposes Go APIs to JavaScript:
```go
func hooksBinds(app core.App, loader *goja.Runtime, executors *vmsPool) {
    // Make $app available
    loader.Set("$app", app)

    // Wrap Go event hooks
    loader.Set("OnRecordAfterCreate", func(callback string, tags ...string) {
        app.OnRecordAfterCreate().BindFunc(func(e *core.RecordEvent) error {
            // Execute JavaScript callback in Goja
            return executors.run(func(vm *goja.Runtime) error {
                vm.Set("e", e)
                _, err := vm.RunString(callback + "(e)")
                return err
            })
        })
    })
}
```

---

## Data Flow Examples

### Creating a Record via API

```mermaid
sequenceDiagram
    participant Client
    participant Router
    participant Middleware
    participant recordCreate
    participant Hooks
    participant DB

    Client->>Router: POST /api/collections/posts/records
    Router->>Middleware: loadAuthToken()
    Middleware->>Middleware: Extract JWT, load user
    Middleware->>recordCreate: Handler

    recordCreate->>Hooks: OnRecordCreate
    Hooks->>recordCreate: Validation passed

    recordCreate->>DB: INSERT INTO posts

    recordCreate->>Hooks: OnRecordAfterCreateSuccess
    Hooks->>Hooks: Realtime broadcast
    Hooks->>Hooks: File upload (if file field)
    Hooks->>recordCreate: Success

    recordCreate->>Client: 200 OK + JSON record
```

### Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Collection
    participant Record
    participant JWT

    Client->>API: POST /api/collections/users/auth-with-password
    API->>Collection: FindCollectionByNameOrId("users")
    API->>Record: FindByIdentityField(email)
    API->>Record: ValidatePassword(password)
    Record->>Record: bcrypt.Compare(hash, password)
    Record->>JWT: NewAuthToken()
    JWT->>API: Generate JWT with record ID
    API->>Client: {token, record, meta}
```

---

## File Structure

```
pocketbase/
├── cmd/                      # CLI commands (serve, superuser)
├── core/                     # Core application logic
│   ├── app.go               # App interface definition
│   ├── base.go              # BaseApp implementation
│   ├── collection_*.go      # Collection models & queries
│   ├── record_*.go          # Record models & queries
│   ├── field*.go            # Field types
│   ├── settings_*.go        # Settings management
│   └── db*.go               # Database utilities
├── apis/                     # HTTP API handlers
│   ├── base.go              # Router initialization
│   ├── record_crud.go       # CRUD endpoints
│   ├── record_auth_*.go     # Auth endpoints
│   ├── realtime.go          # SSE endpoints
│   ├── file.go              # File serving
│   └── middlewares.go       # HTTP middlewares
├── tools/                    # Utility packages
│   ├── auth/                # OAuth2 providers
│   ├── subscriptions/       # Realtime client management
│   ├── filesystem/          # File storage abstraction
│   ├── router/              # HTTP router
│   ├── hook/                # Event hook system
│   ├── cron/                # Scheduled tasks
│   └── security/            # Crypto, JWT, tokens
├── plugins/                  # Official plugins
│   ├── jsvm/                # JavaScript VM
│   ├── migratecmd/          # Migration CLI
│   └── ghupdate/            # Auto-updater
├── forms/                    # Request validation
├── mails/                    # Email templates
├── migrations/               # System migrations
├── ui/                       # Admin UI (Svelte)
└── pocketbase.go            # Main entry point
```

---

## Key Concepts Summary

| Concept | Description | File Location |
|---------|-------------|---------------|
| **App Core** | Central orchestrator, manages all services | `core/base.go` |
| **Collections** | Data blueprints (like database tables) | `core/collection_model.go` |
| **Fields** | Individual data attributes in collections | `core/field*.go` |
| **Records** | Actual data entries | `core/record_model.go` |
| **API Router** | HTTP request routing & middlewares | `apis/base.go` |
| **Event Hooks** | Lifecycle callbacks for extensibility | `tools/hook/` |
| **Realtime** | SSE-based live updates | `apis/realtime.go` |
| **Auth** | JWT tokens, OAuth2, password hashing | `tools/auth/`, `core/record_model_auth.go` |
| **Files** | Upload, storage, thumbnails | `tools/filesystem/`, `core/field_file.go` |
| **Settings** | Persistent app configuration | `core/settings_model.go` |
| **JSVM** | JavaScript extensibility | `plugins/jsvm/` |

---

## Database Schema

### System Tables (in `data.db`):
- `_collections` - Collection definitions
- `_params` - Settings & internal parameters
- `_superusers` - Admin users
- `{collection_name}` - One table per collection

### Auxiliary Tables (in `auxiliary.db`):
- `_logs` - Request logs
- `_externalAuths` - OAuth2 linkages
- `_authOrigins` - Auth request tracking
- `_mfas` - Multi-factor auth data
- `_otps` - One-time passwords

---

## Extension Points

### 1. **Event Hooks (Go)**
```go
app.OnRecordBeforeCreate().BindFunc(func(e *core.RecordEvent) error {
    // Custom validation
    if e.Record.GetString("status") == "" {
        e.Record.Set("status", "draft")
    }
    return e.Next()
})
```

### 2. **JavaScript Hooks**
```javascript
$app.onRecordAfterCreate((e) => {
    // Send notification
    $http.send({
        url: "https://hooks.slack.com/...",
        body: JSON.stringify({
            text: `New ${e.record.collection().name} created!`
        })
    });
});
```

### 3. **Custom Middlewares**
```go
app.OnServe().BindFunc(func(e *core.ServeEvent) error {
    e.Router.Use(func(re *core.RequestEvent) error {
        // Custom logic before all requests
        re.Set("startTime", time.Now())
        return re.Next()
    })
    return e.Next()
})
```

---

## Performance Considerations

1. **Caching**: Collections and settings are cached in memory
2. **Connection Pooling**: Configurable DB connection pools
3. **Thumbnails**: Generated on-demand and cached
4. **Realtime**: SSE is more efficient than WebSockets for one-way updates
5. **SQLite**: Single-file database, no network overhead

---

## Security Features

1. **Access Rules**: Collection-level permissions using filter syntax
2. **JWT Tokens**: Short-lived auth tokens, refresh tokens
3. **Password Hashing**: bcrypt for password fields
4. **CORS**: Configurable cross-origin policies
5. **Rate Limiting**: Prevent abuse with configurable limits
6. **Protected Files**: Token-based file access
7. **SQL Injection Protection**: Parameterized queries via dbx

---

This architecture allows PocketBase to be:
- **Portable**: Single binary with embedded database
- **Extensible**: Event hooks + JavaScript VM
- **Scalable**: Can use S3, run behind load balancers
- **Developer-Friendly**: Auto-generated APIs, admin UI, SDK clients
