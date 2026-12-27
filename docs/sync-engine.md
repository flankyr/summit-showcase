# How Summit's sync engine works

The sync engine moves health records from the phone to the cloud. It has to cope with lost connections, repeated runs and very large first imports.

## One sync, step by step

```mermaid
sequenceDiagram
    participant H as Health source
    participant E as Sync engine
    participant L as On-device store
    participant C as Cloud
    E->>C: Where did we stop last time?
    C-->>E: Bookmark
    E->>H: What changed since then?
    H-->>E: New and changed records
    E->>L: Save locally
    E->>C: Upload in batches
    alt Every batch succeeds
        E->>C: Move the bookmark forward
        E->>L: Mark records as synced
    else A batch still fails after retries
        E->>E: Stop. The bookmark doesn't move
    end
```

## The design decisions

**The bookmark moves last.** The bookmark, called a cursor, records how far the sync has got. Moving it before the upload would risk skipping records. Moving it afterwards means the worst case is repeating some work.

**Repeating work is harmless.** Each record is identified by its user, its source and its ID in that source. Uploading it again updates the same row. This is called an idempotent operation.

**Retries slow down.** A failed request is retried up to four more times. The wait roughly doubles each time, with a cap, so the app doesn't hammer a struggling server. A little randomness stops many phones from retrying at the same moment. Only network errors are retried, because a permission error won't fix itself.

**An expired bookmark has a fallback.** Health sources can expire old bookmarks. When that happens, the engine re-reads the history and starts a new one.

**Dependencies are passed in.** The engine doesn't know about real phones or servers. Tests give it fake ones, which makes it easy to simulate a failed upload.

## What the tests check

- A normal sync saves, uploads, moves the bookmark and marks records as synced
- A failed upload leaves the bookmark where it was
- Large uploads are split into batches
- A first sync with no bookmark still saves one
- An expired bookmark triggers a full re-read
