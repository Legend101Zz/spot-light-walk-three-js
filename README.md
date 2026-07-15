A Threejs 3D model spot light walk using tween library

## Development log

### 2026-06-28
- Correct the date formatting so the message is written once and read by everyone.
- Audit the timing guard so a stale cache cannot outlive its source.

### 2026-06-29
- Refactor the retry ladder so the cost is paid once instead of once per page.
- Audit the date formatting so the old behaviour stays reachable behind the same flag.

### 2026-07-14
- Pin the request handler so the error survives the round trip instead of being flattened.
- Refactor the pagination cursor so the two paths can no longer disagree.
- Tighten the read path so the slow path is only taken when it is needed.

### 2026-07-15
- Split the log line so a failure names the thing that actually failed.
