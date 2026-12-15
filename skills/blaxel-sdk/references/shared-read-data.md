# Storage for data that many sandboxes read

Use this when a workload builds a large dataset once and many sandboxes only read it: a code search index, a tree of cloned repos, reference data. Pick the storage before writing code. The wrong pick usually ends in a huge image.

Full docs page: https://docs.blaxel.ai/Sandboxes/Shared-read-data

## Decision guide

Pick the storage with 1 to 3, stopping at the first match, then check 4:

1. Agent Drive is enabled for the workspace and the sandboxes run in `us-was-1`, and the data changes often or many sandboxes read it at once, and reads are mostly large files: Agent Drive, mounted `readOnly` in readers. For a hot path of many small-file reads (`rg`, `grep`, an index), test first and consider a volume or the image.
2. Data plus the rest of the image stays under 3 GB and changes rarely: bake it into the image.
3. Each sandbox needs its own writable copy or local-disk reads, and few sandboxes run at once: one volume per sandbox, created from a volume template.
4. Whatever the storage, if sandboxes also need a warm process (index server already loaded): prepare one sandbox and fork it. Keep the data in the image or on a drive, not copied in at runtime.

Never copy a large dataset into the sandbox filesystem at runtime. Runtime writes live in a RAM-backed writable layer (`tmpfs`): 60 GB of data needs more than 60 GB of sandbox memory, in every sandbox and every fork.

## Options

| | Agent Drive | Volume per sandbox | Image | Fork |
|---|---|---|---|---|
| Copies | One, shared | One per sandbox | One per image revision | One per fork, in memory |
| Readers per copy | Many | One | Many | One |
| Reads | Network, 128 MB local cache per mount | Local block storage | Local | Memory |
| Update | Write once, readers see it in about 1 s | New volume and new sandbox | Rebuild, push, new sandboxes | Prepare a new source |
| Status | Private preview, `us-was-1` only | GA | GA | Private preview, Carbon only |

### Agent Drive

- Use when many readers share one copy and the data changes while they run. Mount on a running sandbox: `sandbox.drives.mount({ driveName, mountPath, readOnly: true })`.
- `readOnly` only applies to the mount: by default any workload in the workspace can still write to the drive through its API. To restrict writes to the builder, set drive permissions (`read-write` for the builder's labels, `read` for readers).
- Limits: private preview, `us-was-1` only, drive and sandbox in the same region. Reads go over the network; each mount caches only 128 MB locally. Many small random reads (`rg`, `grep`, `cat` over thousands of files, an index that seeks across a big file) are the worst case. Each mount uses about 180 MB of sandbox memory and is refused without it. Writes are visible to other sandboxes only after `close()` or `fsync()`.
- Read speed: every file open is a network round trip, even when warm, so tools that open thousands of small files (`rg`, `grep`, an index) run noticeably slower than on a volume; large sequential reads are slower too; concurrent readers barely slow each other. Recommend a drive to share data; for a hot small-file read path, have the user test it and consider a volume or the image.
- Cost: one stored copy whatever the number of readers. No fixed size.

### Volume per sandbox from a template

- Use when reads must be local-disk fast, or each sandbox writes next to the data, and the fleet is small.
- Limits: one volume per sandbox and one sandbox per volume. Attaches only at sandbox creation (`volumes: [{ name, mountPath }]`), so a new data version means a new volume and a new sandbox. Size each volume 20 to 30% above the template data. Volume templates do not handle symlinks or hard links.
- Cost: storage for every volume. 60 GB for 200 sandboxes is 12 TB.

### Bake into the image

- Use when the whole image stays under 3 GB and the data changes rarely.
- Limits: every change is a rebuild, push and new sandboxes. Unchanged layers are reused only when `[build].cacheDrive` is set in `blaxel.toml`; otherwise every build starts from scratch. Over 3,000 MiB the build log warns: on Mark 3.0 such an image can fail to start with no guest output, and more memory does not help. Newer generations start it. Larger images boot slower. Anyone who can create sandboxes from the image can read the data, so keep sensitive data in a workspace only the right people can access.
- Cost: build and rollout time on every change; no per-sandbox copy.

### Snapshots and forks

- Use for warm state (a loaded index server) cloned to many workers.
- Limits: private preview, Carbon only. A fork inherits its source's memory size. On Carbon the writable layer can reach 80% of sandbox memory by default (`diskPercent`, 10 to 95). Image files and drive data are outside that layer.
- Cost: memory of every fork. Fork the warm process, not the data.

## Combinations

- Tools and stable data in the image, fast-changing data on a read-only drive.
- Drive as the shared source, copied once per sandbox into a volume when local reads are needed (one large sequential copy suits a network filesystem far better than many small random reads).
- A prepared sandbox that mounts the drive and starts its index server, then forked per worker.

Before recommending one, have the user run their real read commands (for example `rg` across the tree) from a sandbox in the target region against each candidate.
