# proto-repo

Shared Protocol Buffer definitions used across multiple projects. Each client project (Android, iOS, React, etc.) clones this repo and compiles the `.proto` files into their platform's native classes.

## Repository Structure

```
proto-repo/
├── buf.yaml              # Buf CLI configuration (lint + breaking change rules)
├── proto/
│   └── user/
│       └── v1/
│           └── user.proto   # User message definition
├── .gitignore
└── README.md
```

Proto files live under `proto/` and follow the `<domain>/<version>/` convention (e.g. `user/v1/`) so packages can evolve without breaking existing consumers.

## Prerequisites

| Tool | Install | Purpose |
|------|---------|---------|
| [buf](https://buf.build/docs/installation) | `brew install bufbuild/buf/buf` | Lint, build, and generate code from protos |
| [protoc](https://grpc.io/docs/protoc-installation/) | `brew install protobuf` | (Optional) Direct protoc compilation |

## Quick Start

```bash
# Clone the repo
git clone <your-repo-url> proto-repo

# Verify everything compiles
cd proto-repo
buf lint
buf build
```

## Using in Client Projects

The general workflow is:

1. Clone (or add as a git submodule) this repo into your project.
2. Use `buf generate` or `protoc` to compile the `.proto` files into your language.
3. Import the generated classes in your code.

---

### Android (Kotlin / Java)

**Option A -- buf generate**

Create a `buf.gen.yaml` in your Android project:

```yaml
version: v2
plugins:
  - remote: buf.build/protocolbuffers/java
    out: app/src/main/java
```

Then run:

```bash
buf generate --template buf.gen.yaml proto-repo/proto
```

**Option B -- protoc**

```bash
protoc \
  --java_out=app/src/main/java \
  --proto_path=proto-repo/proto \
  proto-repo/proto/user/v1/user.proto
```

Add the protobuf runtime dependency to your `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.google.protobuf:protobuf-java:4.29.3")
    // or for lite (recommended for Android):
    implementation("com.google.protobuf:protobuf-javalite:4.29.3")
}
```

---

### iOS (Swift)

**Option A -- buf generate**

Create a `buf.gen.yaml` in your iOS project:

```yaml
version: v2
plugins:
  - remote: buf.build/apple/swift
    out: Sources/Generated
```

Then run:

```bash
buf generate --template buf.gen.yaml proto-repo/proto
```

**Option B -- protoc + swift plugin**

```bash
# Install the Swift protobuf plugin
brew install swift-protobuf

protoc \
  --swift_out=Sources/Generated \
  --proto_path=proto-repo/proto \
  proto-repo/proto/user/v1/user.proto
```

Add the SwiftProtobuf dependency in your `Package.swift` or via Xcode SPM:

```swift
dependencies: [
    .package(url: "https://github.com/apple/swift-protobuf.git", from: "1.28.0"),
]
```

---

### React / TypeScript

**Option A -- buf generate**

Create a `buf.gen.yaml` in your React project:

```yaml
version: v2
plugins:
  - remote: buf.build/protocolbuffers/js
    out: src/generated
  - remote: buf.build/bufbuild/es
    out: src/generated
```

Then run:

```bash
buf generate --template buf.gen.yaml proto-repo/proto
```

**Option B -- protoc-gen-ts**

```bash
npm install -D @bufbuild/protobuf @bufbuild/protoc-gen-es

npx buf generate --template buf.gen.yaml proto-repo/proto
```

Import the generated code:

```typescript
import { User } from "./generated/user/v1/user_pb";

const user = new User({
  id: "abc-123",
  email: "jane@example.com",
  firstName: "Jane",
  lastName: "Doe",
  displayName: "Jane Doe",
  isActive: true,
});
```

---

## Git Submodule Approach

If you prefer keeping proto-repo pinned inside each client project:

```bash
# In your client project root
git submodule add <your-repo-url> proto-repo
git submodule update --init --recursive
```

Then point your `buf generate` or `protoc` commands at the `proto-repo/proto` directory.

## Linting and Breaking Change Detection

```bash
# Lint all protos
buf lint

# Check for breaking changes against the main branch
buf breaking --against '.git#branch=main'
```

## Adding New Protos

1. Create a new directory under `proto/` following the `<domain>/<version>/` pattern.
2. Define your `.proto` file with a matching `package` declaration.
3. Run `buf lint` and `buf build` to verify.
4. Commit and push.
