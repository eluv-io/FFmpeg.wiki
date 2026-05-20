## Overview

This repository is a fork of https://github.com/FFmpeg/FFmpeg and has a number of changes in support of 'avpipe'.

## Branching System

The Eluvio changes are applied on stable version of FFmpeg (preferably a release tag)

The convention for branch naming is:

- elv-release-N-pre-patch  - this points to the upstream FFmpeg version used as a base (usually this is a tag like `n8.0.1`)
- elv-release-N - points to the eluvio release, which is used in builds

Also:

- `master` - tracks upstream master and is not used in builds

## Upgrade System

Starting release `elv-release-8.0.1` the Eluvio changes are applied in a few functionally related commits.
New changes are committed separately so the branch history will contain the base patches and possibly new commits.

The process of ugrading to a new FFmpeg release:
- create the base branch `elv-release-N-pre-patch`
- apply each patch (commit) one by one

If the new changes can be grouped in one of the functional areas in the original patches, optionally recreate the patches to included them.
Ideally all changes are applied in well defined functional patches to keep everything clear.

 
## History

### Release 8.0.2

> 2026-05-20

- `elv-release-8.0.2-pre-patch`  - set at FFmpeg upstream `n8.0.2`
- `elv-release-8.0.1`            - created by merging FFmpeg `n8.0.2` into `elv-release-8.0.1`


### Release 8.0.1

- `elv-release-8.0.1-pre-patch`  - set at FFmpeg upstream `n8.0.1`
- `elv-release-8.0.1`            - created by applying clean functional "ELUVIO" patches

Also:

- `elv-release-8.0.1-orig`  - this is the branch with the original commits and fix-as-you-go commits, before the logical grouping of commits

### Release 7.1

> Has never been used

elv-release-7.1-pre-patch
elv-release-7.1

### Release 4.4

elv-release-4.4-pre-patch
elv-release-4.4


Based on upstream tag `n8.0.1`, fork point tagged `elv-release-8.0.1-pre-patch`.

## Changesets / Patches

> Apply in order - changeset 2 must be applied after changeset 1

### 1. CENC and AES-128 Encryption

**Commit message:**
```
Add CENC CBCS pattern encryption and AES-128 DASH segment encryption

- Add AES-CBC pattern encryption (cenc-aes-cbc-pattern) alongside existing AES-CTR
- Implement subsample encryption with clear slice headers for H.264/H.265
- Extend H.264 parser to fully parse slice headers and expose NAL data for CENC
- Add av_aes_set_pattern() for CENC CBCS 1:9 encrypt/skip pattern
- Write senc box separately from saio/saiz per ISO BMFF spec
- Support custom encryption IVs
- Add AES-128 segment-level encryption to DASH muxer with key generation
- Add CENC pass-through options in DASH muxer forwarded to MOV muxer
```

| File | Description |
|------|-------------|
| `libavutil/aes_internal.h` | Add `crypt_byte_block` and `skip_byte_block` fields to `AVAES` for pattern encryption |
| `libavutil/aes.h` | Declare `av_aes_set_pattern()` API |
| `libavutil/aes.c` | Implement pattern encryption: encrypt only N of every N+M blocks (CBCS pattern mode) |
| `libavcodec/h2645_parse.h` | Add `slice_header_len_bits` to `H2645NAL` so CENC knows where the clear slice header ends |
| `libavcodec/internal.h` | Declare `avpriv_h264_extract_nals()` for the muxer to retrieve parsed NALs |
| `libavcodec/h264_parser.c` | Fully parse H.264 slice headers to compute `slice_header_len_bits`; store NALs in parse context and expose via `avpriv_h264_extract_nals()` for CENC subsample encryption; continue parsing all NALs in a packet instead of returning after the first slice (needed so the muxer gets header lengths for every NAL in multi-slice frames) |
| `libavformat/isom.h` | Add `MOVEncryptionScheme` enum with `MOV_ENC_CENC_AES_CTR` and `MOV_ENC_CENC_AES_CBC_PATTERN` |
| `libavformat/movenc.h` | Move `MOVEncryptionScheme` to `isom.h`; add `encryption_iv` field to `MOVMuxContext` |
| `libavformat/movenc.c` | Add `encryption_iv` option; support CBCS scheme; replace `aes_ctr` NULL checks with `encryption_scheme` enum checks; separate `senc` box writing; reset auxiliary info after fragment flush |
| `libavformat/movenccenc.h` | Add `encryption_scheme`, `aes_cbc`, `aes_cbc_iv`, parser fields to `MOVMuxCencContext`; update `ff_mov_cenc_init` signature; declare `ff_mov_cenc_write_senc_tag`, `ff_mov_cenc_auxiliary_info_reset`, `ff_mov_cenc_h2645_write_nal_units` |
| `libavformat/movenccenc.c` | Core CENC rewrite: add AES-CBC pattern encryption alongside AES-CTR; implement subsample encryption with clear slice headers for H.264/H.265 using parser-derived header lengths; write `senc` box separately from `saio`/`saiz`; support custom IVs |
| `libavformat/dashenc.c` | Add AES-128 segment encryption (key generation, IV, per-segment encrypt/write); add CENC pass-through options (`encryption_scheme`, `encryption_key`, `encryption_kid`, `encryption_iv`) forwarded to the MOV muxer |

### 2. Avpipe Integration and PTS-Based Segment Cutting

**Commit message:**
```
Add PTS-based segment cutting and avpipe integration for dash/segment muxers

- Add avpipe_opaque to AVFormatContext for external I/O handler context
- Add frame duration tracking fields for adaptive segment boundary detection
- Widen av_get_frame_filename2 number param from int to int64_t for PTS filenames
- Add segment_duration_ts option for PTS-based cutting in segment muxer
- Propagate avpipe_opaque and strict_std_compliance to sub-muxers
- Add seg_duration_ts, start_segment, start_fragment_index options to DASH muxer
- Replace av_compare_ts with tolerant PTS comparison using frame_duration_variation
- Force use_rename=0 for non-file protocols, guard SIGFPE on total_duration==0
- Add frag_discont movflag when start_segment > 1
- Add io_open fallback in MOV muxer for non-file output protocols
```

| File | Description |
|------|-------------|
| `libavformat/avformat.h` | Add `avpipe_opaque` pointer to `AVFormatContext` for custom I/O callback context; add frame duration tracking fields (`prev_pts`, `min_frame_duration`, `max_frame_duration`) for ABR segment cutting; change `av_get_frame_filename2` number param from `int` to `int64_t` |
| `libavformat/utils.c` | Change `av_get_frame_filename2` number param from `int` to `int64_t` (implementation, matching header) |
| `libavformat/segment.c` | Add PTS-based segment cutting via `duration_ts`; propagate `avpipe_opaque` and `strict_std_compliance` to sub-muxer; track `segment_start_index` for correct PTS boundary calculations |
| `libavformat/dashenc.c` | Add `start_segment`, `seg_duration_ts`, `start_fragment_index`, `frame_duration_ts` options; compute `frame_duration_variation` for tolerant segment boundary detection; replace `av_compare_ts` with direct PTS comparison; force `use_rename = 0` for non-file protocols; guard SIGFPE on `total_duration == 0`; set `frag_discont` movflag when `start_segment > 1` |
| `libavformat/movenc.c` | Add `io_open` fallback callback when `s->pb` is NULL for non-file output protocols |

### 3. libx265 HDR and B-frame Options

**Commit message:**
```
Add max-cll, master-display, and bframes options to libx265 encoder

- Add direct string options for x265 max-cll and master-display parameters
- Add bframes option for controlling max consecutive B-frames
- NOTE: upstream n8.0.1 already handles these via side data and avctx->max_b_frames;
  these options may be redundant and candidates for removal
```

| File | Description |
|------|-------------|
| `libavcodec/libx265.c` | Add `max-cll`, `master-display`, and `bframes` options to the libx265 encoder wrapper for HDR metadata and B-frame control |

### 4. NVENC Log Level

**Commit message:**
```
Change NVENC version log from VERBOSE to INFO for visibility
```

| File | Description |
|------|-------------|
| `libavcodec/nvenc.c` | Change NVENC version log level from `AV_LOG_VERBOSE` to `AV_LOG_INFO` |

### 5. RTP Listen Timeout

**Commit message:**
```
Add listen_timeout option to RTP protocol

- Separate timeout for waiting for the initial RTP packet
- Reverts to normal rw_timeout after first packet is received
- Allows longer initial wait without affecting ongoing stream timeout
```

| File | Description |
|------|-------------|
| `libavformat/rtpproto.c` | Add `listen_timeout` option: a separate timeout for waiting for the initial RTP packet, disabled after first packet is received |

### 6. Configure Debug Script

**Commit message:**
```
Add configure.debug for toolchain build debugging
```

| File | Description |
|------|-------------|
| `configure.debug` | Copy of the `configure` script for toolchain debugging |
