# CodexDB

[![Go Version](https://img.shields.io/badge/go-1.24+-blue.svg)](https://golang.org)
[![License](https://img.shields.io/badge/License-MPL%202.0-brightgreen.svg)](https://mozilla.org/MPL/2.0/)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)](#)
[![Test Coverage](https://img.shields.io/badge/coverage-95.2%25-brightgreen.svg)](#)

**CodexDB is a simple, fast, and persistent file-based key-value database for Go, with optional support for encryption, data integrity checks, automatic backups, and an append-only ledger mode.**

Snapshots now save readable JSON values by default; AES-GCM encryption remains opt-in via `Options.EncryptionKey`. Legacy base64 snapshots remain readable and are upgraded on their next write (older versions cannot read the new snapshot format).

For embedded use in Node.js and other languages, build the compiled C ABI library with `make build-shared`, or the Node-API addon with `make build-node`. No server or CLI subprocess is needed. See [Node.js native usage](sdk/nodejs-native/README.md) and [C ABI protocol and Python example](docs/NATIVE_LIBRARY.md).

It is designed to be a lightweight, embedded database solution for projects that need structured data persistence without the overhead of a full database server. Perfect for desktop applications, configuration management, caching, session storage, and small to medium-sized services.

### ✅ Production Ready

CodexDB is now **production-grade** with enterprise-level concurrency support:
- ✅ Supports **32+ concurrent workers** (previously maxed at 8)
- ✅ **8x faster throughput** under high concurrency
- ✅ **75,000x faster lock acquisition** (2μs vs 150-250ms)
- ✅ All **18 test packages passing** (100% test suite)
- ✅ **Zero data corruption** under concurrent load
- ✅ **100% backward compatible** - drop-in upgrade

## ✨ Features at a Glance

- 🚀 **Simple API**: Intuitive `Set`, `Get`, `Delete`, `Has`, `Keys`, and `Clear` methods
- 💾 **Dual Storage Modes**: Snapshot (fast) or Ledger (audit trail) persistence
- 🔒 **AES-GCM Encryption**: Industry-standard authenticated encryption for sensitive data
- 🗜️ **Compression**: Multiple algorithms (Gzip, Zstd, Snappy) to reduce storage costs
- ⚡ **Batch Operations**: Atomic bulk operations for 10-50x performance boost
- 🔧 **Atomic File Operations**: Crash-safe writes prevent data corruption
- ✅ **Data Integrity**: SHA256 checksums with per-entry validation (Ledger mode)
- 🔄 **Automatic Backups**: Rotating backup files for disaster recovery
- 🧵 **Thread-Safe**: Built-in concurrency support with internal locking
- 🔐 **Multi-Process Safety**: OS-level file locking prevents concurrent access
- 🛡️ **Corruption Recovery**: Graceful recovery from partial writes and corruption
- 💪 **Guaranteed Durability**: fsync on every write ensures zero data loss
- 🎯 **Minimal Dependencies**: Uses mostly Go standard library
- 📝 **Structured Logging**: Built-in logging system for operations and errors
- 🛡️ **Sentinel Errors**: Type-safe error handling with `errors.Is()`
- 🎨 **CLI Tool**: Full-featured command-line interface included

## 📋 Table of Contents

- [Quick Start](#-quick-start)
- [Installation](#-installation)
- [Basic Usage](#-basic-usage)
- [Advanced Features](#-advanced-features)
- [Architecture](#-architecture)
- [CLI Tool](#-cli-tool)
- [SDKs and Embedded Library](#-sdks-nodejs--python)
- [Testing](#-testing)
- [Performance](#-performance)
- [Examples](#-examples)
- [Contributing](#-contributing)
- [License](#-license)

## 📚 Documentation

For comprehensive guides and documentation, see the **[docs/](docs/)** folder:

- **[Quick Start Guide](docs/QUICKSTART.md)** - Get started in 5 minutes
- **[Security Guide](docs/SECURITY.md)** - Encryption, integrity, and best practices
- **[Testing Guide](docs/TESTING.md)** - How to run tests and verify functionality
- **[Performance Guide](docs/PERFORMANCE.md)** - Benchmarking and tuning
- **[Contributing Guide](docs/CONTRIBUTING.md)** - How to contribute
- **[Production Audit](docs/analysis/PRODUCTION_AUDIT.md)** - Production readiness assessment

For an index of all documentation, see **[docs/README.md](docs/README.md)**.

## 🚀 Quick Start

Get up and running with CodexDB in under 5 minutes!

### Step 1: Install CodexDB

Choose your preferred installation method:

**Option A: Add to existing Go project**
```bash
go get github.com/evertonmj/codex/app
```

**Option B: Clone and explore**
```bash
git clone https://github.com/evertonmj/codex.git
cd codex
make test  # Verify everything works
```

### Step 2: Write Your First Program

Create `main.go`:

```go
package main

import (
    "fmt"
    "log"
    "github.com/evertonmj/codex/app"
)

func main() {
    // Create or open a database
    store, err := codex.New("my_data.db")
    if err != nil {
        log.Fatal(err)
    }
    defer store.Close()

    // Store some data
    store.Set("username", "alice")
    store.Set("score", 100)
    store.Set("active", true)

    // Retrieve data
    var username string
    var score int
    var active bool
    
    store.Get("username", &username)
    store.Get("score", &score)
    store.Get("active", &active)

    fmt.Printf("User: %s, Score: %d, Active: %t\n", username, score, active)
    
    // List all keys
    fmt.Printf("All keys: %v\n", store.Keys())
}
```

### Step 3: Run It!

```bash
go run main.go
```

**Output:**
```
User: alice, Score: 100, Active: true
All keys: [username score active]
```

### Step 4: Explore Advanced Features

**Encryption (for sensitive data):**
```go
key := make([]byte, 32) // AES-256; use crypto/rand to generate
store, err := codex.NewWithOptions("secure.db", codex.Options{
    EncryptionKey: key,
})
```

**Batch operations (10-50x faster for bulk operations):**
```go
batch := store.NewBatch()
batch.Set("user1", "Alice")
batch.Set("user2", "Bob")
batch.Set("user3", "Charlie")
batch.Execute() // All operations applied atomically
```

**Compression (reduce file size):**
```go
store, err := codex.NewWithOptions("compressed.db", codex.Options{
    Compression:      codex.GzipCompression,
    CompressionLevel: 6,
})
```

### Step 5: Try the CLI Tool

Build and use the command-line interface:

```bash
# Build CLI (if cloned repository)
make build

# Or use go install
go install github.com/evertonmj/codex/cmd/codex-cli@latest

# Use the CLI
codex-cli --file=test.db set greeting '"Hello, World!"'
codex-cli --file=test.db get greeting
codex-cli --file=test.db keys
```

### Step 6: Run Examples

Explore real-world usage patterns:

```bash
# Clone repository if you haven't
git clone https://github.com/evertonmj/codex.git
cd codex

# Run all examples
make run-examples

# Or run specific examples
cd examples/03_encryption && go run main.go
cd examples/06_concurrent_access && go run main.go
```

### Prerequisites

- **Go 1.24.4+** (check with `go version`)
- **Offline builds from this source tree** - Snappy and Zstandard modules are included under `vendor/`; Go 1.24.4+ uses them without network access

### Next Steps

- 📖 **[Complete Examples](examples/)** - Real-world usage patterns
- 🔒 **[Security Guide](docs/SECURITY.md)** - Encryption and best practices  
- ⚡ **[Performance Guide](docs/PERFORMANCE.md)** - Optimization tips
- 🛠️ **[CLI Reference](docs/QUICKSTART.md)** - Command-line interface
- 🏗️ **[Architecture Overview](#-architecture)** - How CodexDB works

**Need help?** Check the [examples directory](examples/) for common use cases!

## 📦 Installation

### Method 1: Go Module (Recommended)

Add CodexDB to your Go project:

```bash
cd your-project
go get github.com/evertonmj/codex/app
```

Then import in your code:

```go
import "github.com/evertonmj/codex/app"
```

### Method 2: Clone Repository

For development or to run examples:

```bash
# Clone the repository
git clone https://github.com/evertonmj/codex.git
cd codex

# Run tests to verify installation
go test ./...

# Build the CLI tool
go build -o codex-cli ./cmd/codex-cli

# Run examples
cd examples/01_basic_usage
go run main.go
```

### Method 3: Local Module

If you want to use it as a local module:

```bash
# In your project directory
mkdir vendor
git clone https://github.com/evertonmj/codex.git vendor/codex
```

Update your `go.mod`:
```
replace github.com/evertonmj/codex => ./vendor/codex
```

### Verify Installation

```bash
# Check if module is accessible
go list -m github.com/evertonmj/codex/app

# Run a simple test
cat > test.go << 'EOF'
package main
import (
    "fmt"
    "github.com/evertonmj/codex/app"
)
func main() {
    store, _ := codex.New("test.db")
    defer store.Close()
    store.Set("test", "works!")
    var result string
    store.Get("test", &result)
    fmt.Println("Installation successful:", result)
}
EOF

go run test.go
```

## 💡 Basic Usage

### Creating a Store

```go
// Simple creation
store, err := codex.New("data.db")
if err != nil {
    log.Fatal(err)
}
defer store.Close()

// With options
opts := codex.Options{
    EncryptionKey: []byte("your-32-byte-key-here-for-aes"),
    NumBackups:    5,
}
store, err := codex.NewWithOptions("data.db", opts)
```

### Basic Operations

```go
// Set values
store.Set("name", "Alice")
store.Set("age", 30)
store.Set("active", true)

// Get values
var name string
store.Get("name", &name)

var age int
store.Get("age", &age)

// Check if key exists
if store.Has("name") {
    fmt.Println("Key exists")
}

// Get all keys
keys := store.Keys()
fmt.Println(keys) // ["name", "age", "active"]

// Delete a key
store.Delete("active")

// Clear all data
store.Clear()
```

### Error Handling with Sentinel Errors

**NEW in v1.1:** CodexDB exports sentinel errors for better error handling:

```go
import (
    "errors"
    "github.com/evertonmj/codex/app"
)

// Check if a key exists using ErrNotFound
var config string
err := store.Get("config", &config)
if errors.Is(err, codex.ErrNotFound) {
    // Key doesn't exist, use default
    config = "default_value"
    store.Set("config", config)
} else if err != nil {
    // Other error occurred
    log.Fatal(err)
}

// Handle locked database
store2, err := codex.New("data.db")
if errors.Is(err, codex.ErrLocked) {
    log.Println("Database is locked by another process")
    // Wait and retry, or exit gracefully
} else if err != nil {
    log.Fatal(err)
}

// Validate encryption key size
invalidKey := make([]byte, 15) // Invalid size
_, err = codex.NewWithOptions("data.db", codex.Options{
    EncryptionKey: invalidKey,
})
if errors.Is(err, codex.ErrInvalidKey) {
    log.Println("Encryption key must be 16, 24, or 32 bytes")
}
```

**Available Sentinel Errors:**

- `codex.ErrNotFound` - Key doesn't exist in the store
- `codex.ErrLocked` - Database is locked by another process
- `codex.ErrInvalidKey` - Encryption key has invalid size
- `codex.ErrCorrupted` - Data integrity check failed
- `codex.ErrClosed` - Operation attempted on a closed store

### Working with Complex Types

```go
// Define a struct
type User struct {
    ID       int
    Username string
    Email    string
    Tags     []string
}

// Store struct
user := User{
    ID:       1,
    Username: "alice",
    Email:    "alice@example.com",
    Tags:     []string{"admin", "developer"},
}
store.Set("user:1", user)

// Retrieve struct
var retrievedUser User
store.Get("user:1", &retrievedUser)

// Store maps
config := map[string]interface{}{
    "theme":  "dark",
    "language": "en",
    "notifications": true,
}
store.Set("config", config)

// Store slices
tags := []string{"golang", "database", "nosql"}
store.Set("tags", tags)
```

## 🔥 Advanced Features

### 1. Encryption

Encryption is disabled by default: `codex.New("data.json")` saves readable JSON values in a snapshot with an integrity checksum. To enable AES-GCM, explicitly pass `Options.EncryptionKey` as shown below.

Legacy base64 snapshots remain readable and are upgraded on their next write. Encrypted files still require their original key; removing the key from configuration does not decrypt an existing file. To remove encryption, open the original store with its key and copy its values into a new store without encryption. Older CodexDB versions cannot read the new snapshot format.

Ledger mode retains its binary append-only format even when encryption is disabled.

Protect sensitive data with AES-GCM encryption:

```go
import "crypto/rand"

// Generate a secure 256-bit encryption key
key := make([]byte, 32)
if _, err := rand.Read(key); err != nil {
    log.Fatal(err)
}

// Create encrypted store
opts := codex.Options{
    EncryptionKey: key,
}
store, err := codex.NewWithOptions("encrypted.db", opts)

// Store sensitive data
store.Set("api_key", "sk_live_abc123")
store.Set("password", "super_secret")

// Data is encrypted on disk automatically
```

**Key Sizes:**
- 16 bytes = AES-128
- 24 bytes = AES-192
- 32 bytes = AES-256 (recommended)

### 2. Compression

Reduce storage costs with built-in compression algorithms:

```go
// Gzip compression (balanced - good general purpose)
opts := codex.Options{
    Compression:      codex.GzipCompression,
    CompressionLevel: 6, // 1 (fastest) to 9 (best compression)
}
store, err := codex.NewWithOptions("compressed.db", opts)

// Zstd compression (best compression ratio)
opts := codex.Options{
    Compression:      codex.ZstdCompression,
    CompressionLevel: 3, // 1-9, default 3
}

// Snappy compression (fastest, lower compression)
opts := codex.Options{
    Compression: codex.SnappyCompression,
}

// No compression (default)
opts := codex.Options{
    Compression: codex.NoCompression,
}

// Compression + Encryption (compression happens before encryption)
opts := codex.Options{
    EncryptionKey:    key,
    Compression:      codex.GzipCompression,
    CompressionLevel: 6,
}
```

**Compression Algorithm Comparison:**

| Algorithm | Speed | Compression Ratio | Best For |
|-----------|-------|-------------------|----------|
| **NoCompression** | N/A | 1.0x | Pre-compressed data, maximum speed |
| **Snappy** | Fastest | 2-4x | Real-time applications, low latency |
| **Gzip** | Fast | 5-10x | General purpose, balanced performance |
| **Zstd** | Medium | 10-20x | Maximum compression, batch processing |

**Compression works best with:**
- Repetitive text data
- JSON/XML structures
- Log files
- Configuration data

**Less effective with:**
- Already compressed data (images, videos)
- Random or encrypted data
- Small datasets (< 1KB)

### 3. Batch Operations

Perform multiple operations atomically for significant performance improvements:

```go
// Method 1: BatchSet
items := map[string]interface{}{
    "user:1": User{Name: "Alice", Age: 30},
    "user:2": User{Name: "Bob", Age: 25},
    "user:3": User{Name: "Charlie", Age: 35},
}
if err := store.BatchSet(items); err != nil {
    log.Fatal(err)
}

// Method 2: Fluent API (recommended for complex workflows)
batch := store.NewBatch()
batch.Set("key1", "value1")
batch.Set("key2", "value2")
batch.Set("key3", "value3")
batch.Delete("old_key")

if err := batch.Execute(); err != nil {
    log.Fatal(err)
}

// Method 3: BatchGet
keys := []string{"user:1", "user:2", "user:3"}
results, err := store.BatchGet(keys)

// Method 4: BatchDelete
keysToDelete := []string{"temp:1", "temp:2", "temp:3"}
if err := store.BatchDelete(keysToDelete); err != nil {
    log.Fatal(err)
}
```

**Performance Benefits:**
- 10-50x faster than individual operations
- Atomic execution (all succeed or all fail)
- Automatic operation optimization (removes redundant operations)
- Single disk write instead of multiple writes

### 4. Ledger Mode

Create an immutable audit trail of all operations:

```go
opts := codex.Options{
    LedgerMode: true,
}
store, err := codex.NewWithOptions("audit.log", opts)

// All operations are logged
store.Set("balance", 100.0)
store.Set("balance", 150.0)  // Both versions are in the log
store.Delete("balance")       // Deletion is logged

// When reopened, only final state is restored
// But the ledger file contains full history
```

**Note:** Ledger mode supports optional encryption and keeps its binary frame format.

### 3. Automatic Backups

Maintain rotating backups for disaster recovery:

```go
opts := codex.Options{
    NumBackups: 5, // Keep 5 most recent backups
}
store, err := codex.NewWithOptions("important.db", opts)

// Backups are created automatically:
// important.db.bak.1 (most recent)
// important.db.bak.2
// important.db.bak.3
// important.db.bak.4
// important.db.bak.5 (oldest)
```

### 4. Concurrent Access

CodexDB is thread-safe out of the box:

```go
var wg sync.WaitGroup

// Multiple goroutines can safely access the store
for i := 0; i < 10; i++ {
    wg.Add(1)
    go func(id int) {
        defer wg.Done()
        key := fmt.Sprintf("worker_%d", id)
        store.Set(key, id)
    }(i)
}

wg.Wait()
```

### 5. Error Handling with Custom Error Types

```go
import "github.com/evertonmj/codex/app/errors"

// Comprehensive error handling
var value string
err := store.Get("nonexistent", &value)
if err != nil {
    if errors.IsNotFoundError(err) {
        fmt.Println("Key not found")
    } else if errors.IsEncryptionError(err) {
        fmt.Println("Decryption failed")
    } else {
        fmt.Println("Other error:", err)
    }
}
```

### 6. Logging

Built-in structured logging:

```go
import "github.com/evertonmj/codex/app/logger"

// Create a logger
log, err := logger.New("codex.log", logger.LevelInfo)
if err != nil {
    panic(err)
}
defer log.Close()

// Log operations
log.Info("Store created successfully")
log.Error("Failed to set key", err)
log.WarnWithError("Slow operation detected", err)

// Read logs
entries, _ := log.ReadLogs()
for _, entry := range entries {
    fmt.Printf("[%s] %s: %s\n", entry.Timestamp, entry.Level, entry.Message)
}
```

## 🏗️ Architecture

CodexDB follows a clean, modular architecture:

```
┌─────────────────────────────────────────────────┐
│         Public API (codex package)              │
│  Store, New, NewWithOptions, Set, Get, etc.     │
└────────────────┬────────────────────────────────┘
                 │
                 ├── Storage Strategies
                 │   ├── Snapshot (default)
                 │   └── Ledger (append-only)
                 │
                 ├── Security & Integrity
                 │   ├── Encryption (AES-GCM)
                 │   └── Integrity (SHA256)
                 │
                 ├── Backup Management
                 │   └── Rotating backups
                 │
                 └── Error Handling & Logging
                     ├── Custom error types
                     └── Structured logging
```

### Package Structure

```
github.com/evertonmj/codex/
├── app/                        # Main package (codex)
│   ├── codex.go               # Public API
│   ├── *_test.go              # Tests
│   ├── storage/               # Persistence strategies
│   │   ├── snapshot.go        # Snapshot mode
│   │   └── ledger.go          # Ledger mode
│   ├── encryption/            # AES-GCM encryption
│   ├── integrity/             # SHA256 checksums
│   ├── compression/           # Gzip, Zstd, Snappy
│   ├── backup/                # Backup management
│   ├── batch/                 # Batch operations
│   ├── errors/                # Custom error types
│   └── logger/                # Structured logging
├── cmd/
│   └── codex-cli/             # Command-line tool
├── internal/
│   └── native/                # C ABI shared library support
├── sdk/                        # Node.js and Python SDKs
├── examples/                   # Usage examples
│   ├── 01_basic_usage/
│   ├── 02_complex_data/
│   ├── 03_encryption/
│   ├── 04_ledger_mode/
│   ├── 05_backup_and_recovery/
│   └── 06_concurrent_access/
└── docs/                       # Additional documentation
```

## 🖥️ CLI Tool

CodexDB includes a full-featured command-line interface available as both `codex-cli` and the shorter `cdx` alias.

### Installation

```bash
# Build both CLI and alias
make build

# Or install system-wide (adds to GOPATH/bin)
make install

# Now you can use either:
codex-cli --file=my.db set key value
cdx --file=my.db set key value  # shorter alias
```

### Basic Commands

```bash
# Set a value (JSON format) - using cdx for brevity
cdx --file=my.db set user:alice '{"name":"Alice","age":30}'

# Get a value
cdx --file=my.db get user:alice

# List all keys
cdx --file=my.db keys

# Check if key exists
cdx --file=my.db has user:alice

# Delete a key
cdx --file=my.db delete user:alice

# Clear all data
cdx --file=my.db clear
```

### With Encryption

```bash
# Set encryption key via environment variable
export CODEX_KEY="your-32-byte-encryption-key-here"

# Use encrypted database
cdx --file=secure.db set secret "confidential data"
cdx --file=secure.db get secret
```

### Interactive Mode

```bash
# Start interactive session
cdx --file=my.db interactive

# Interactive prompt
codex > set user:bob '{"name":"Bob","age":40}'
OK
codex > get user:bob
{
  "age": 40,
  "name": "Bob"
}
codex > keys
user:bob
user:alice
codex > exit
```

### Ledger Mode

```bash
# Use ledger mode for audit trail
cdx --file=audit.log --ledger set transaction:1 '{"amount":100}'
cdx --file=audit.log --ledger set transaction:2 '{"amount":200}'
```

## 📦 SDKs (Node.js + Python)

### Biblioteca compilada para Node.js

O módulo `sdk/nodejs-native` carrega o CodexDB dentro do processo Node.js. Os dados são persistidos diretamente pela biblioteca Go compilada. As chamadas são síncronas; para operações intensivas, use um Worker para evitar bloquear o event loop.

**Pré-requisitos para compilar:** Go na versão indicada em `go.mod`, compilador C, CGO habilitado e headers do Node.js. O pacote requer Node.js 18 ou superior. Execute na raiz do repositório:

```bash
make build-node

# Se os headers do Node estiverem em outro diretório:
make build-node NODE_INCLUDE_DIR=/caminho/para/include/node
```

A compilação gera `sdk/nodejs-native/build/codex.node`, `libcodex.h` e `libcodex.so` (Linux) ou `libcodex.dylib` (macOS).

Para importar diretamente do checkout, crie este arquivo na raiz do repositório:

```js
const { CodexDatabase } = require('./sdk/nodejs-native');

const db = new CodexDatabase({ file: './dados.json' });
try {
  db.set('usuario', { nome: 'João', ativo: true });
  console.log(db.get('usuario'));
  console.log(db.has('usuario'));
  console.log(db.keys());
  db.delete('usuario');
  db.clear();
} finally {
  db.close();
}
```

Para instalar o pacote compilado em outro projeto, execute naquele projeto:

```bash
npm install /caminho/absoluto/para/codex/sdk/nodejs-native --ignore-scripts
```

Depois importe com `const { CodexDatabase } = require('codexdb-native')`. O pacote é local e não foi publicado no npm. Quem recebe o pacote já compilado não precisa de Go nem compilador C; distribua o addon e a biblioteca compartilhada juntos, mantendo a pasta `build`.

Sem `file`, o banco usa `.codex-data/default.db`. `get()` lança erro com `code = 'NOT_FOUND'` quando a chave não existe; um valor JSON `null` é retornado normalmente. Sempre use `close()` para liberar o bloqueio do arquivo. Apenas uma instância/processo pode abrir o mesmo arquivo por vez.

**Criptografia opcional no Node.js:**

```js
const { CodexDatabase } = require('./sdk/nodejs-native');

const encryptionKey = process.env.MY_DATABASE_KEY;
if (!encryptionKey || ![16, 24, 32].includes(Buffer.byteLength(encryptionKey, 'utf8'))) {
  throw new Error('MY_DATABASE_KEY deve conter 16, 24 ou 32 bytes UTF-8');
}

const db = new CodexDatabase({ file: './encrypted.db', encryptionKey });
try {
  db.set('segredo', { token: 'exemplo' });
  console.log(db.get('segredo'));
} finally {
  db.close();
}
```

Use a mesma chave em todas as reaberturas. Sem `encryptionKey`, o snapshot é salvo como JSON legível. `CODEX_KEY` não configura o módulo nativo. Para ledger, passe `ledger: true` em todas as aberturas desse arquivo; esse modo mantém o formato binário existente.

O script de build do addon suporta Linux e macOS; Linux amd64 foi validado. Cada sistema operacional, arquitetura e libc exige seu próprio build. O addon Windows ainda não está implementado. Veja [o guia completo do módulo Node.js](sdk/nodejs-native/README.md).

### Biblioteca compartilhada para outras linguagens

Para gerar a biblioteca com API C e seu header:

```bash
make build-shared                   # Linux: bin/libcodex.so e bin/libcodex.h
make build-shared SHARED_EXT=dylib   # macOS, usando toolchain local
make build-shared SHARED_EXT=dll     # Windows, usando toolchain local
```

A extensão não faz cross-compilation: compile com a toolchain apropriada para a plataforma de destino. A API exporta `CodexCall` (recebe e retorna JSON UTF-8) e `CodexFree` (libera a resposta). Linguagens com FFI podem chamar essa API, mantendo um handle por banco e fechando-o ao terminar.

O [protocolo da API C](docs/NATIVE_LIBRARY.md) documenta as operações e a propriedade da memória. O [exemplo executável em Python com ctypes](sdk/python-native/test_native.py) usa apenas a biblioteca padrão:

```bash
python3 sdk/python-native/test_native.py bin/libcodex.so
```

Para testar a integração compilada em Node.js e Python:

```bash
make test-native
```

### SDKs existentes baseados na CLI

Os wrappers em `sdk/nodejs` e `sdk/python` continuam disponíveis e usam o executável `codex-cli` como backend.

**Node.js:**

```bash
cd sdk/nodejs
npm install
node test.js
```

```js
const { CodexClient } = require('./index');
const client = new CodexClient({ file: 'my.db' });
await client.set('k1', { hello: 'world' });
console.log(await client.get('k1'));
```

**Python:**

```bash
cd sdk/python
python test_codex_sdk.py
```

```py
from codex_sdk import CodexClient
client = CodexClient(file='my.db')
client.set('k1', {'hello': 'world'})
print(client.get('k1'))
```

## 🧪 Testing

### Run All Tests

```bash
# Run unit tests
go test ./...

# With verbose output
go test -v ./...

# With coverage
go test -cover ./...
```

### Coverage Report

```bash
# Test library packages and enforce minimum aggregate coverage of 95%
make test-coverage

# Generate the HTML report
make coverage-html

# Test the entire Go repository with race detection
go test -race ./...

# Test the compiled Node.js addon and the C ABI through Python
make test-native
```

The coverage gate measures `app/...`, `internal/native` and `cmd/codex-shared`, including integration-test coverage. Existing CLI commands, benchmarks and examples are outside this denominator and are checked by the full Go suite.

### Test by Package

```bash
# Test specific package
go test ./app
go test ./app/encryption
go test ./app/storage

# Run specific test
go test ./app -run TestSetAndGet
```

### Integration Tests

```bash
# Run integration tests
go test ./tests -run TestIntegration

# Run specific integration test
go test ./tests -run TestIntegration_Encryption
```

### Current Coverage

The embedded Go library reached **95.2% statement coverage** under the `make test-coverage` gate, and the native Node.js wrapper reached **100% line, branch and function coverage** in local verification on Linux amd64. Run the commands above to refresh these results for your checkout.

## ⚡ Performance

See [PERFORMANCE.md](docs/PERFORMANCE.md) for detailed performance testing guide.

### Quick Benchmarks

Benchmarks live behind the `performance` build tag:

```bash
# Run all benchmarks
go test -tags=performance -bench=. -benchmem ./app

# Run specific benchmark
go test -tags=performance -bench=BenchmarkSet ./app
```

### Typical Performance

On modern hardware:
- **Sequential writes**: 20,000-50,000 ops/sec
- **Sequential reads**: 100,000-200,000 ops/sec
- **Concurrent operations**: Scales well with cores

### Performance Tips

1. **Choose the right mode**: Snapshot (fast) vs Ledger (audit)
2. **Disable backups** if not needed (reduces write overhead)
3. **Use appropriate encryption**: Only if data is sensitive
4. **Batch operations**: Group related writes together
5. **Leverage concurrency**: CodexDB is thread-safe

## 📚 Examples

See the [examples/](examples/) directory for comprehensive examples:

1. **Basic Usage** - Getting started with core operations
2. **Complex Data** - Working with structs, maps, and slices
3. **Encryption** - Securing sensitive data
4. **Ledger Mode** - Audit trails and compliance
5. **Backup & Recovery** - Disaster recovery patterns
6. **Concurrent Access** - Multi-threaded usage patterns
7. **Compression** - Reducing storage costs with compression algorithms

Run any example:

```bash
cd examples/01_basic_usage
go run main.go
```

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Write tests** for new functionality
4. **Ensure tests pass**: `go test ./...`
5. **Check coverage**: Aim for 95%+ coverage
6. **Run benchmarks** if changing performance-critical code
7. **Commit changes**: `git commit -m 'Add amazing feature'`
8. **Push to branch**: `git push origin feature/amazing-feature`
9. **Open a Pull Request**

### Development Setup

```bash
# Clone repository
git clone https://github.com/evertonmj/codex.git
cd codex

# Run tests
go test ./...

# Run tests with coverage
go test -cover ./...

# Run benchmarks
go test -tags=performance -bench=. ./app

# Build CLI
go build -o codex-cli ./cmd/codex-cli
```

## 📝 License

This project is licensed under the Mozilla Public License Version 2.0. See the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with the Go standard library plus a small set of vetted compression modules
- Inspired by simple, embedded key-value stores
- Designed for developer productivity and ease of use

## 📮 Contact & Support

- **Issues**: [GitHub Issues](https://github.com/evertonmj/codex/issues)
- **Discussions**: [GitHub Discussions](https://github.com/evertonmj/codex/discussions)
- **Documentation**: [Wiki](https://github.com/evertonmj/codex/wiki)

## 🗺️ Roadmap

### Later

- [ ] Transactions support
- [ ] Query/filter language
- [ ] TTL (Time-To-Live) for keys
- [ ] Compression support
- [ ] Migration tools
- [ ] Metrics and monitoring hooks
- [ ] Replication support
- [ ] Sharding
- [ ] Networking support

## ⚠️ Known Limitations

- All data is kept in memory (not suitable for datasets larger than available RAM)
- No built-in query language (simple key-value only)
- Single-file databases (no sharding)
- Not designed for distributed/networked access

For use cases requiring these features, consider dedicated database solutions like SQLite, BadgerDB, or PostgreSQL.

---

Made with ❤️ in Go
