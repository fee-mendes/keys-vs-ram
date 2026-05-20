# ScyllaDB vs Aerospike — Memory Footprint Visualizer

An interactive single-page site that compares the RAM and storage costs of
ScyllaDB and Aerospike as you scale the number of records.

## Files

- `index.html` — the whole site (HTML, CSS, JS all inline).
- `.nojekyll` — tells GitHub Pages to serve files as-is, without Jekyll.

## Deploy to GitHub Pages

1. Push these files to the root of a repository (any branch you want to publish from).
2. In **Settings → Pages**, set the source to the branch (e.g. `main`) and folder `/ (root)`.
3. Wait a minute, then open `https://<your-user>.github.io/<your-repo>/`.

That's it — no build step, no dependencies.

## The math behind the visualization

For `N` records of size `S` bytes with replication factor `RF`:

- **Aerospike RAM** (primary index, in memory):
  `N × 64 B × RF`
- **ScyllaDB RAM** (~100 GB of data per 1 GB of RAM):
  `(N × S × RF) / 100`
- **Total storage** (on disk, replicated):
  `N × S × RF`

Anchor points that match the source article (RF = 1):

| Records | Size  | Aerospike RAM | ScyllaDB RAM | Ratio |
|--------:|------:|--------------:|-------------:|------:|
| 1 B     | —     | 64 GB         | —            |  —    |
| 3 B     | 1 KiB | 192 GB        | 30.7 GB      | 6.25× |
| 6 B     | 512 B | 384 GB        | 30.7 GB      | 12.5× |
| 12 B    | 256 B | 768 GB        | 30.7 GB      |  25×  |
| 24 B    | 128 B | 1.54 TB       | 30.7 GB      |  50×  |

Units are base-10 (1 GB = 10⁹ B) to match the article's figures.
