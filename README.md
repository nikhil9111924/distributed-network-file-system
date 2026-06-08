# Distributed Network File System

A multi-component distributed file system built in **C** that supports concurrent multi-user file operations, access control, real-time content streaming, and remote command execution — all coordinated through a centralized Name Server architecture.

> Built as a systems programming project to demonstrate expertise in **socket programming**, **multithreaded concurrency**, **distributed system design**, and **low-level C development**.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Key Features](#key-features)
- [Technical Highlights](#technical-highlights)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Building](#building)
  - [Running the System](#running-the-system)
- [Usage Guide](#usage-guide)
  - [File Operations](#file-operations)
  - [Access Control](#access-control)
  - [Advanced Operations](#advanced-operations)
- [Wire Protocol Design](#wire-protocol-design)
- [Concurrency Model](#concurrency-model)
- [Testing](#testing)

---

## Architecture Overview

The system follows a **three-tier distributed architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Clients                             │
│   ┌──────────┐   ┌──────────┐   ┌──────────┐                   │
│   │ Client 1 │   │ Client 2 │   │ Client N │   (concurrent)    │
│   └────┬─────┘   └────┬─────┘   └────┬─────┘                   │
│        │              │              │                          │
│        └──────────────┼──────────────┘                          │
│                       │                                         │
│              TCP Connections (port 9000)                         │
│                       │                                         │
│              ┌────────▼────────┐                                │
│              │   Name Server   │  ← Central coordinator         │
│              │  (Single inst.) │  ← File location registry      │
│              │                 │  ← ACL enforcement             │
│              │                 │  ← LRU search cache            │
│              └──┬─────────┬───┘                                 │
│                 │         │                                     │
│        TCP      │         │      TCP                            │
│                 │         │                                     │
│        ┌────────▼──┐  ┌───▼────────┐                            │
│        │ Storage   │  │ Storage    │                             │
│        │ Server 1  │  │ Server N   │  (horizontally scalable)   │
│        │           │  │            │                             │
│        │ • Files   │  │ • Files    │                             │
│        │ • Locks   │  │ • Locks    │                             │
│        │ • Undo    │  │ • Undo     │                             │
│        │ • Meta    │  │ • Meta     │                             │
│        └───────────┘  └────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
```

| Component | Role |
|-----------|------|
| **Name Server** | Central coordinator — maintains the global file→storage-server mapping, enforces access control, routes client requests, caches recent lookups, and monitors storage server health via heartbeats. |
| **Storage Server** | Persistent file storage — handles physical read/write, sentence-level locking, undo history, metadata tracking, checkpoints, and direct client streaming. Multiple instances can run simultaneously. |
| **Client** | Interactive CLI — authenticates by username, issues file commands, and communicates with the Name Server (or directly with Storage Servers for data-path operations like read/write/stream). |

---

## Key Features

### Core File Operations
- **CREATE / READ / DELETE** — Full file lifecycle management with owner-based permissions.
- **WRITE** — Word-level editing with sentence-level locking for safe concurrent writes. Supports multi-word updates with automatic sentence delimiter detection (`.`, `!`, `?`).
- **UNDO** — File-scoped undo history maintained per-file on the Storage Server, accessible by any authorized user.
- **STREAM** — Real-time word-by-word content streaming (100ms delay) via direct client↔storage-server TCP connection, with graceful handling of mid-stream server failures.
- **VIEW** — List files with flag support (`-a` all files, `-l` detailed metadata, `-al` combined), rendered as formatted tables.
- **INFO** — Retrieve comprehensive file metadata: size, word/character counts, timestamps, and ownership.

### Access Control & User Management
- **Owner-based ACL** — File creators automatically receive full read/write access.
- **Granular Permissions** — Owners can grant/revoke read-only or read-write access per user (`ADDACCESS`, `REMACCESS`).
- **Access Requests** — Users can request access; owners can approve or deny via `REQUESTACCESS`, `VIEWREQUESTS`, `APPROVEACCESS`, `DENYACCESS`.
- **User Registry** — `LIST` shows all connected users system-wide.

### Advanced Operations
- **EXEC** — Execute file contents as shell commands on the Name Server, with output piped back to the client.
- **Folder Organization** — `CREATEFOLDER`, `MOVE`, `VIEWFOLDER` for hierarchical file management.
- **Checkpoints** — Tag and revert file states with `CHECKPOINT`, `VIEWCHECKPOINT`, `REVERT`, `LISTCHECKPOINTS`.

### System Qualities
- **Data Persistence** — Files and metadata survive Storage Server restarts. ACLs are reconstructed from stored metadata on reconnection.
- **Efficient Search** — HashMap-backed file lookups with LRU caching for O(1) amortized access.
- **Comprehensive Logging** — Timestamped, severity-leveled logs (DEBUG → FATAL) for every request, acknowledgment, and response across all components.
- **Structured Error Handling** — 11 universal error codes (e.g., `ERR_FILE_NOT_FOUND`, `ERR_SENTENCE_LOCKED`, `ERR_ACCESS_DENIED`) with descriptive messages.
- **Health Monitoring** — Periodic heartbeats from Storage Servers; the Name Server marks servers as failed after a 30-second timeout.
- **Graceful Lifecycle** — Signal handlers (SIGINT/SIGTERM) ensure clean shutdown with resource deallocation.

---

## Technical Highlights

| Area | Implementation |
|------|---------------|
| **Language** | C99 with POSIX threads |
| **Networking** | TCP sockets with custom binary wire protocol (header + payload framing) |
| **Concurrency** | `pthread`-based — per-connection handler threads, detached heartbeat/health-monitor threads |
| **Locking** | Sentence-level file locks with 5-minute timeout to prevent deadlocks |
| **Data Structures** | Custom HashMap for O(1) file lookups and LRU search caching |
| **Serialization** | Structured `ClientRequest` / `NameServerResponse` message types with typed opcodes |
| **Persistence** | File-system backed storage with metadata (`.meta`) and undo (`.undo`) sidecar files |
| **Codebase** | ~7,900 lines of C across 13 source/header files |

---

## Project Structure

```
distributed-network-file-system/
├── include/                    # Header files
│   ├── protocol.h              # Wire protocol: message types, opcodes, error codes, structs
│   ├── nameserver.h            # Name Server interface and state definitions
│   ├── storageserver.h         # Storage Server interface and state definitions
│   ├── client.h                # Client interface and command handlers
│   ├── network.h               # TCP socket abstraction layer
│   ├── logging.h               # Leveled logging system (DEBUG → FATAL)
│   └── utils.h                 # String/file utilities, sentence parser, HashMap
│
├── src/
│   ├── nameserver/
│   │   ├── nameserver.c        # Core Name Server logic (2,236 lines)
│   │   └── nameserver_main.c   # Entry point, connection accept loop, health monitor
│   ├── storageserver/
│   │   ├── storageserver.c     # Core Storage Server logic (file I/O, locks, undo)
│   │   └── storageserver_main.c# Entry point, heartbeat thread, NM registration
│   ├── client/
│   │   ├── client.c            # Client-side command implementations
│   │   └── main.c              # Interactive CLI, command parser
│   └── common/
│       ├── network.c           # TCP socket operations (create, send, recv, msg framing)
│       ├── logging.c           # File + console logging with timestamps
│       └── utils.c             # String splitting, file I/O, sentence parsing, HashMap
│
├── tests/
│   ├── comprehensive_stress_test.sh  # Bash-based full functional + stress test suite
│   ├── stress_test.py                # Python socket-level concurrent stress tests
│   ├── test_nameserver.c             # Name Server unit tests
│   ├── test_storageserver.c          # Storage Server unit tests
│   ├── test_network.c                # Network layer unit tests
│   ├── test_phase5.c                 # Integration tests (phase 5)
│   ├── test_phase6.c                 # Integration tests (phase 6)
│   └── README.md                     # Detailed test documentation
│
├── logs/                       # Runtime log output (gitignored)
├── build/                      # Compiled object files (gitignored)
├── Makefile                    # Build system
└── STRUCTURE.md                # Original system specification
```

---

## Getting Started

### Prerequisites

- **GCC** (or any C99-compatible compiler)
- **POSIX-compliant OS** (Linux / macOS)
- **Make**
- **Python 3** (optional — for the Python stress test suite)

### Building

```bash
# Clone the repository
git clone https://github.com/<your-username>/distributed-network-file-system.git
cd distributed-network-file-system

# Build all components
make all

# Build individual components
make nameserver
make storageserver
make client

# Build tests
make test

# Clean build artifacts
make clean
```

### Running the System

Launch each component in a **separate terminal**, in the order shown below.

#### 1. Start the Name Server

```bash
./nameserver
# Listens on 0.0.0.0:9000 by default

# Custom IP/port:
./nameserver -ip 192.168.1.10 -port 8080
```

#### 2. Start one or more Storage Servers

```bash
# Using positional arguments:
./storageserver SS1 127.0.0.1 9000 9100 data/ss1

# Using flags:
./storageserver -id SS1 -nm_ip 127.0.0.1 -nm_port 9000 -client_port 9100 -data_dir data/ss1

# Start additional storage servers on different ports:
./storageserver -id SS2 -nm_ip 127.0.0.1 -nm_port 9000 -client_port 9200 -data_dir data/ss2
```

#### 3. Connect a Client

```bash
./client
# Prompts for username, then enters interactive CLI
```

---

## Usage Guide

### File Operations

```
CREATE report.txt               # Create a new file (you become the owner)
READ   report.txt               # Print file contents
DELETE report.txt               # Delete file (owner only)
INFO   report.txt               # Show metadata (size, words, chars, timestamps, owner)

VIEW                            # List files you have access to
VIEW -a                         # List ALL files on the system
VIEW -l                         # List your files with detailed metadata
VIEW -al                        # List all files with detailed metadata
```

### Writing (Sentence-Level Locking)

```
WRITE report.txt 1              # Lock sentence 1 for editing
  > 0 Hello world.              # Replace word at index 0 with "Hello", index 1 with "world."
  > 2 This is new content.      # Replace words starting at index 2
  > ETIRW                       # Release the sentence lock and commit
```

> Sentence delimiters (`.`, `!`, `?`) in written content automatically split into separate sentences.

### Undo & Streaming

```
UNDO   report.txt               # Revert the last change (file-scoped, any user)
STREAM report.txt               # Stream content word-by-word (100ms delay)
```

### Access Control

```
LIST                            # Show all connected users
ADDACCESS -R report.txt bob     # Grant read access to bob
ADDACCESS -W report.txt bob     # Grant write (+ read) access to bob
REMACCESS report.txt bob        # Revoke all access from bob

REQUESTACCESS report.txt -R     # Request read access from the owner
VIEWREQUESTS                    # View pending access requests (owner)
APPROVEACCESS report.txt bob    # Approve bob's request
DENYACCESS report.txt bob       # Deny bob's request
```

### Advanced Operations

```
EXEC script.txt                 # Execute file as shell commands (runs on Name Server)

CREATEFOLDER docs               # Create a folder
MOVE report.txt docs            # Move file into folder
VIEWFOLDER docs                 # List folder contents

CHECKPOINT report.txt v1.0      # Snapshot current state as "v1.0"
VIEWCHECKPOINT report.txt v1.0  # View snapshot content
LISTCHECKPOINTS report.txt      # List all checkpoints
REVERT report.txt v1.0          # Revert file to snapshot "v1.0"
```

---

## Wire Protocol Design

All inter-component communication uses a custom **binary protocol** over TCP:

```
┌──────────────┬──────────────┐
│  MsgHeader   │   Payload    │
│  (8 bytes)   │  (variable)  │
├──────┬───────┼──────────────┤
│ type │ length│   data ...   │
│ u32  │  u32  │              │
└──────┴───────┴──────────────┘
```

**Message Types:**

| Type | Value | Direction | Purpose |
|------|-------|-----------|---------|
| `MSG_SS_REGISTER` | 1 | SS → NM | Storage Server registration with file manifest |
| `MSG_CLIENT_REQUEST` | 2 | Client → NM | Serialized `ClientRequest` struct |
| `MSG_HEARTBEAT` | 3 | SS → NM | Periodic liveness signal |
| `MSG_ACK` | 4 | NM → SS | Acknowledgment |
| `MSG_FILE_DATA` | 5 | SS → Client | File content transfer |
| `MSG_METADATA` | 6 | SS → NM | File metadata response |

**Response Codes:** `200 Success` · `400 Error` · `401 Unauthorized` · `404 Not Found` · `409 Conflict` · `500 Server Error`

---

## Concurrency Model

```
Name Server                          Storage Server
┌──────────────────────┐             ┌──────────────────────┐
│ Main Thread          │             │ Main Thread          │
│  └─ accept() loop    │             │  └─ sleep loop       │
│                      │             │                      │
│ Handler Threads (N)  │             │ Client Server Thread │
│  └─ per-connection   │             │  └─ accept() loop    │
│     request dispatch │             │     └─ per-client    │
│                      │             │       handler threads│
│ Health Monitor Thread│             │                      │
│  └─ 10s heartbeat    │             │ Heartbeat Thread     │
│     check loop       │             │  └─ 10s NM ping      │
└──────────────────────┘             └──────────────────────┘
```

- **Per-connection threading** — each client/SS connection is handled by a detached `pthread`.
- **Sentence-level locking** — concurrent writes to different sentences proceed in parallel; same-sentence writes are serialized with a 5-minute timeout.
- **Heartbeat protocol** — Storage Servers send heartbeats every 10 seconds; the Name Server marks a server as failed after 30 seconds of silence.

---

## Testing

The project includes a comprehensive test suite covering all functional requirements and system-level properties.

```bash
# Build and run C unit tests
make test-network && ./test_network
make test-ss      && ./test_storageserver
make test-ns      && ./test_nameserver

# Integration tests
make test-phase5  && ./test_phase5
make test-phase6  && ./test_phase6

# Full stress test (requires running system)
cd tests && chmod +x comprehensive_stress_test.sh && ./comprehensive_stress_test.sh

# Python stress test (50+ concurrent clients, performance benchmarks)
cd tests && python3 stress_test.py 127.0.0.1 9000
```

**Test Coverage:**

| Category | Tests | Coverage |
|----------|-------|----------|
| File Operations (VIEW, READ, CREATE, WRITE, DELETE) | 33 | Core CRUD + edge cases |
| Undo & Info | 10 | Undo stack, metadata accuracy |
| Streaming | 5 | Word-by-word delivery, mid-stream failure |
| Access Control | 9 | ACL enforcement, permission escalation |
| Remote Execution | 5 | Shell command execution, output piping |
| Concurrent Access | 4 | Simultaneous reads, sentence lock contention |
| Error Handling | 5 | All 11 error codes |
| Data Persistence | 3 | Survive SS restart |
| Performance | 3 | O(1) lookup, cache hit rate, 1000+ files |
| Stress | 3 | Rapid operations, memory leak detection |

See [`tests/README.md`](tests/README.md) for detailed test documentation, expected results, and debugging tips.

---

## License

Academic project — Distributed File System for the Operating Systems & Networks course.
