The mGraphDB string store is a lightweight, append-only subsystem optimized for fast deduplicated UTF-8 strings such as URLs, property names, or short text values.
It provides compact 64-bit references for internal use and 128-bit content hashes for global stability and integrity.

## Targets
* Minimal footprint, embeddable like SQLite
* Append-only: never rewrite or delete data
* Built-in deduplication
* Optional block compression and Bloom filters
* Stable across compaction
* Simple KISS layout and API


```
[SegmentFile 1]
[SegmentHeader]
[ Block 0   | (payload compressed) (EntryOffsets trailer, uncompressed) ] (~64 KiB each)
[ Block 1   | ... ]
...
[ Block N-1 | ... ]
[BlockDirectory]          // RAM at open -> offsets/sizes for all blocks
[optional BloomBits]      // RAM at open if present -> bit array (~1 MiB per 1 M strings @ 1% FPR)
[SegmentFooter]           // has offsets to BD/Bloom, counts, CRCs

[SegmentFile 2]
```

Each entry inside a block:
```
[hash128][varint len][UTF-8 bytes][crc32]
```

* hash128 – BLAKE3-128 or xxh3-128 for dedup & integrity
* varint len – LEB128 length of the string
* crc32 – quick corruption check


##  Rust API Sketch

```
   type StrId = u64;
   #[derive(Clone, Copy, Eq, PartialEq, Hash)]
   pub struct StrHash(pub [u8; 16]);
   
   impl StringStore {
       pub fn intern(&mut self, s: &str) -> (StrHash, StrId);
       pub fn resolve_id(&self, id: StrId) -> Option<&str>;
       pub fn resolve_hash(&self, h: StrHash) -> Option<&str>;
       pub fn id_of(&self, h: StrHash) -> Option<StrId>;
       pub fn hash_of(&self, id: StrId) -> Option<StrHash>;
   }
```

## Optional Bloom Filter
* Per-segment bit array of all stored hash128 values
* Rejects “definitely not present” lookups without I/O
* Built in RAM and appended at segment close
* Can be disabled or added later (footer flag bloom_flags=0x01)