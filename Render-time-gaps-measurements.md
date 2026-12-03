## Methodology

These measurements were performed on two phones clients connected to the same private network as the host.

Example:
```
            Host
        192.168.0.2
     ________|________
    |                 |
  Phone 1          Phone 2
192.168.0.3      192.168.0.4
```

## Code

### Client side

`frontend/src/features/game/socket/socket.ts`
`adding globals`
```ts
let lastStateAt: number | undefined;
let sampleStartedAt = performance.now();
let intervalCount = 0;
let intervalTotal = 0;
let intervalMax = 0;
```
`line 13`
```ts
export interface GameState {
  status: string;
  tick:   number; // +
  server_time_ms: number; // +
  p1_y:   number;
  p2_y:   number;
  ball_x: number;
  ball_y: number;
  score1: number;
  score2: number;
}
```
`fit in between lines 77-78`
```ts
let previousClientAt: number | undefined;
let previousServerAt: number | undefined;
let previousTick: number | undefined;
```
`fit between lines 80-81`
```ts
if (message.type === "state") {
  const clientAt = Performance.now();
  const clientGap = previousClientAt === undefined
    ? 0
    : clientAt - previousClientAt;
  const serverGap = previousServerAt === undefined
    ? 0
    : message.server_time_ms - previousServerAt;
  const tickDelta = previousTick === undefined
    ? 0
    : message.tick - previousTick;

  if (clientGap > 50 || serverGap > 50 || tickDelta > 1) {
    console.info("[Time] client", {
      at_ms: clientAt,
      server_at_ms: message.server_time_ms,
      tick: message.tick,
      client_gap_ms: clientGap,
      server_gap_ms: serverGap,
      tick_delta: tickDelta,
    });
  }

  previousClientAt = clientAt;
  previousServerAt = message.server_time_ms;
  previousTick = message.tick;
}
```

`frontend/src/features/game/game/game.ts`
```ts
/** Globals */
let perfLabel: Phaser.GameObjects.Text;
let frameCount = 0;
let sampleStartedAt = 0;
let fps = 0;

/** In create(): line 95*/
perfLabel = this.add.text(8, 8, "FPS: --", {
  fontSize: "16px",
  color: "#ffffff",
  backgroundColor: "#000000",
}).setDepth(1000);

/** At the start of update(): line 285*/
const now = performance.now();
frameCount++;

if (sampleStartedAt === 0) sampleStartedAt = now;

if (now - sampleStartedAt >= 1000) {
  fps = Math.round(frameCount * 1000 / (now - sampleStartedAt));
  frameCount = 0;
  sampleStartedAt = now;
  perfLabel?.setText(`FPS: ${fps}`);
}
```

### Server side

`gamesvc/models/gameModels.go:90`
Adding to Gamestate
```go
type GameState struct {
    Type         string  `json:"type"`
    Status       string  `json:"status"`
    Tick         uint64  `json:"tick"` // +
    ServerTimeMs int64   `json:"server_time_ms"` // +
    Paddle1Y     float64 `json:"p1_y"`
    Paddle2Y     float64 `json:"p2_y"`
    BallX        float64 `json:"ball_x"`
    BallY        float64 `json:"ball_y"`
    Score1       int     `json:"score1"`
    Score2       int     `json:"score2"`
}
```

`gamesvc/engine/gameloop.go:85`
```go
var sampleCount, overBudget int
var totalTick, maxTick, maxLate, maxBroadcast time.Duration
sampleStart := time.Now()
```

`gamesvc/engine/gameloop.go:`
```go
// before line 67
var tick uint64
var previousTickStart time.Time

// from line 85
case tickAt := <-ticker.C:
    started := time.Now()
    tick++

    if !previousTickStart.IsZero() {
        gap := started.Sub(previousTickStart)
        if gap > 50*time.Millisecond {
            fmt.Printf("[Time] server match=%s tick=%d at_ms=%d tick_gap_ms=%d\n",
            match.MatchID, tick, started.UnixMilli(), gap.Milliseconds())
        }
    }
    previousTickStart = started
    late := started.Sub(tickAt)

    for _, action := range match.ConsumeLatestActions() {
        match.ApplyPlayerAction(action)
    }

    match.Scene.Update(deltaTime)

    broadcastStarted := time.Now()
    match.BroadcastGameState(tick)
    broadcastTime := time.Since(broadcastStarted)

    tickTime := time.Since(started)
    sampleCount++
    totalTick += tickTime
    if tickTime > 16*time.Millisecond {
        overBudget++
    }
    if tickTime > maxTick {
        maxTick = tickTime
    }
    if late > maxLate {
        maxLate = late
    }
    if broadcastTime > maxBroadcast {
        maxBroadcast = broadcastTime
    }

    if time.Since(sampleStart) >= 5*time.Second {
        avgTick := totalTick / time.Duration(sampleCount)
        fmt.Printf(
            "[Perf] match=%s ticks=%d over16ms=%d avgTick=%s maxTick=%s maxLate=%s maxBroadcast=%s\n",
            match.MatchID, sampleCount, overBudget, avgTick, maxTick, maxLate, maxBroadcast,
        )
        sampleCount, overBudget = 0, 0
        totalTick, maxTick, maxLate, maxBroadcast = 0, 0, 0, 0
        sampleStart = time.Now()
    }

    if checkGameOver(match) {
        return
    }

    // line 104 and beyond kept untouched


```

`gamesvc/models/gameModels-utils.go`
`line 11` `func (m *Match) BroadcastGameState(tick uint64) {`

`lines 15-19`
```go
    state := GameState{
        Type:         "state",
        Status:       m.MatchStatus,
        Tick:         tick,
        ServerTimeMs: time.Now().UnixMilli(),
        // next values kept untouched
```

`enclose line 27`
```go
started := time.Now()
err := websocket.JSON.Send(m.Player1.Conn, state)
sendTime := time.Since(started)
if sendTime > 5*time.Millisecond {
    fmt.Printf("[Perf] match=%s player1 state send=%s\n", m.MatchID, sendTime)
}
```
`enclose line 34`
```go
started := time.Now()
err := websocket.JSON.Send(m.Player2.Conn, state)
sendTime := time.Since(started)
if sendTime > 5*time.Millisecond {
    fmt.Printf("[Perf] match=%s player2 state send=%s\n", m.MatchID, sendTime)
}
```

## Browser console.log()

Both phones where connected to the host's firefox browser `about:debugging` console via `adb` and `wireless debugging`.
The following logs are the raw logs received from phones.

### Phone 1
```console
[Time] client
Object { at_ms: 18312, server_at_ms: 1796157464927, tick: 12, client_gap_ms: 61, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 301, averageMs: 16.66777408637874, maxMs: 61 }
index-LuFvgvN4.js:3181:9329
[Perf] game state arrival
Object { samples: 301, averageMs: 16.654485049833887, maxMs: 46 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 28357, server_at_ms: 1796157474977, tick: 615, client_gap_ms: 56, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 32440, server_at_ms: 1796157479095, tick: 683, client_gap_ms: 3011, server_gap_ms: 3001, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 122, averageMs: 41.0655737704918, maxMs: 3011 }
index-LuFvgvN4.js:3181:9329
[Perf] game state arrival
Object { samples: 300, averageMs: 16.706666666666667, maxMs: 48 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 41734, server_at_ms: 1796157488397, tick: 1062, client_gap_ms: 3005, server_gap_ms: 3003, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 42910, server_at_ms: 1796157489527, tick: 1130, client_gap_ms: 51, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 122, averageMs: 41.040983606557376, maxMs: 3005 }
index-LuFvgvN4.js:3181:9329
[Perf] game state arrival
Object { samples: 300, averageMs: 16.67, maxMs: 41 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 49975, server_at_ms: 1796157496594, tick: 1554, client_gap_ms: 55, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 50128, server_at_ms: 1796157496611, tick: 1555, client_gap_ms: 153, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 53056, server_at_ms: 1796157499630, tick: 1557, client_gap_ms: 2927, server_gap_ms: 3002, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 121, averageMs: 41.396694214876035, maxMs: 2927 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 55770, server_at_ms: 1796157502377, tick: 1722, client_gap_ms: 69, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 301, averageMs: 16.654485049833887, maxMs: 69 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 59012, server_at_ms: 1796157505611, tick: 1916, client_gap_ms: 81, server_gap_ms: 18, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 62758, server_at_ms: 1796157509378, tick: 2142, client_gap_ms: 58, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 301, averageMs: 16.654485049833887, maxMs: 81 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 64328, server_at_ms: 1796157510944, tick: 2236, client_gap_ms: 67, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 150, averageMs: 36.626666666666665, maxMs: 3004 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 68676, server_at_ms: 1796157515331, tick: 2320, client_gap_ms: 3004, server_gap_ms: 3003, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 70144, server_at_ms: 1796157516744, tick: 2405, client_gap_ms: 75, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 72648, server_at_ms: 1796157519261, tick: 2556, client_gap_ms: 68, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 301, averageMs: 16.627906976744185, maxMs: 75 }
index-LuFvgvN4.js:3181:9329
WebSocket closed. Reconnecting...
Object { code: 1000, reason: "" }
index-LuFvgvN4.js:3181:8992
```

### Phone 2
```console
[Time] client
Object { at_ms: 44562, server_at_ms: 1796157491094, tick: 1224, client_gap_ms: 95, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 44770, server_at_ms: 1796157491294, tick: 1236, client_gap_ms: 108, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 44939, server_at_ms: 1796157491511, tick: 1249, client_gap_ms: 64, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 45246, server_at_ms: 1796157491811, tick: 1267, client_gap_ms: 72, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 45379, server_at_ms: 1796157491961, tick: 1276, client_gap_ms: 54, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 45553, server_at_ms: 1796157492127, tick: 1286, client_gap_ms: 62, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 45859, server_at_ms: 1796157492428, tick: 1304, client_gap_ms: 69, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 45999, server_at_ms: 1796157492577, tick: 1313, client_gap_ms: 58, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 46167, server_at_ms: 1796157492728, tick: 1322, client_gap_ms: 75, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 46301, server_at_ms: 1796157492877, tick: 1331, client_gap_ms: 60, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 46474, server_at_ms: 1796157493044, tick: 1341, client_gap_ms: 67, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 46828, server_at_ms: 1796157493328, tick: 1358, client_gap_ms: 137, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 47057, server_at_ms: 1796157493561, tick: 1372, client_gap_ms: 123, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 47276, server_at_ms: 1796157493777, tick: 1385, client_gap_ms: 133, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 47496, server_at_ms: 1796157493994, tick: 1398, client_gap_ms: 135, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 47857, server_at_ms: 1796157494344, tick: 1419, client_gap_ms: 148, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 48079, server_at_ms: 1796157494578, tick: 1433, client_gap_ms: 135, server_gap_ms: 18, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 297, averageMs: 17.084175084175083, maxMs: 148 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 48300, server_at_ms: 1796157494794, tick: 1446, client_gap_ms: 144, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 48522, server_at_ms: 1796157495027, tick: 1460, client_gap_ms: 131, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 48738, server_at_ms: 1796157495243, tick: 1473, client_gap_ms: 130, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 48959, server_at_ms: 1796157495461, tick: 1486, client_gap_ms: 135, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 49181, server_at_ms: 1796157495677, tick: 1499, client_gap_ms: 140, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 49411, server_at_ms: 1796157495910, tick: 1513, client_gap_ms: 130, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 49632, server_at_ms: 1796157496127, tick: 1526, client_gap_ms: 142, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 49851, server_at_ms: 1796157496361, tick: 1540, client_gap_ms: 125, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 50078, server_at_ms: 1796157496577, tick: 1553, client_gap_ms: 137, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 53081, server_at_ms: 1796157499630, tick: 1557, client_gap_ms: 3001, server_gap_ms: 3002, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 129, averageMs: 38.86046511627907, maxMs: 3001 }
index-LuFvgvN4.js:3181:9329
[Perf] game state arrival
Object { samples: 300, averageMs: 16.773333333333333, maxMs: 52 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 58345, server_at_ms: 1796157504927, tick: 1875, client_gap_ms: 52, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 61052, server_at_ms: 1796157507577, tick: 2034, client_gap_ms: 108, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 61253, server_at_ms: 1796157507794, tick: 2047, client_gap_ms: 89, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 61463, server_at_ms: 1796157507994, tick: 2059, client_gap_ms: 99, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 61664, server_at_ms: 1796157508211, tick: 2072, client_gap_ms: 83, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 61885, server_at_ms: 1796157508410, tick: 2084, client_gap_ms: 108, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 62072, server_at_ms: 1796157508610, tick: 2096, client_gap_ms: 93, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 62283, server_at_ms: 1796157508811, tick: 2108, client_gap_ms: 108, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 62483, server_at_ms: 1796157509010, tick: 2120, client_gap_ms: 106, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 62688, server_at_ms: 1796157509227, tick: 2133, client_gap_ms: 94, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 62894, server_at_ms: 1796157509427, tick: 2145, client_gap_ms: 95, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 63066, server_at_ms: 1796157509627, tick: 2157, client_gap_ms: 72, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 63199, server_at_ms: 1796157509777, tick: 2166, client_gap_ms: 52, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 301, averageMs: 16.691029900332225, maxMs: 108 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 63369, server_at_ms: 1796157509944, tick: 2176, client_gap_ms: 60, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 63680, server_at_ms: 1796157510244, tick: 2194, client_gap_ms: 71, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 63817, server_at_ms: 1796157510394, tick: 2203, client_gap_ms: 52, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 63987, server_at_ms: 1796157510561, tick: 2213, client_gap_ms: 61, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 64299, server_at_ms: 1796157510860, tick: 2231, client_gap_ms: 73, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 64428, server_at_ms: 1796157511010, tick: 2240, client_gap_ms: 52, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 64604, server_at_ms: 1796157511161, tick: 2249, client_gap_ms: 79, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 64735, server_at_ms: 1796157511310, tick: 2258, client_gap_ms: 60, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 64958, server_at_ms: 1796157511461, tick: 2267, client_gap_ms: 133, server_gap_ms: 18, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 65192, server_at_ms: 1796157511677, tick: 2280, client_gap_ms: 148, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 65403, server_at_ms: 1796157511911, tick: 2294, client_gap_ms: 128, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 65625, server_at_ms: 1796157512127, tick: 2307, client_gap_ms: 130, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 144, averageMs: 37.298611111111114, maxMs: 3023 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 68740, server_at_ms: 1796157515331, tick: 2320, client_gap_ms: 3023, server_gap_ms: 3003, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 70169, server_at_ms: 1796157516694, tick: 2402, client_gap_ms: 104, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 70369, server_at_ms: 1796157516911, tick: 2415, client_gap_ms: 87, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 70572, server_at_ms: 1796157517110, tick: 2427, client_gap_ms: 95, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 70780, server_at_ms: 1796157517311, tick: 2439, client_gap_ms: 100, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 70982, server_at_ms: 1796157517510, tick: 2451, client_gap_ms: 103, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 71186, server_at_ms: 1796157517727, tick: 2464, client_gap_ms: 89, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 71397, server_at_ms: 1796157517927, tick: 2476, client_gap_ms: 102, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 71601, server_at_ms: 1796157518144, tick: 2489, client_gap_ms: 94, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 71806, server_at_ms: 1796157518327, tick: 2500, client_gap_ms: 111, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 72006, server_at_ms: 1796157518544, tick: 2513, client_gap_ms: 96, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 72179, server_at_ms: 1796157518744, tick: 2525, client_gap_ms: 72, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 72315, server_at_ms: 1796157518894, tick: 2534, client_gap_ms: 58, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 72484, server_at_ms: 1796157519061, tick: 2544, client_gap_ms: 56, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 72792, server_at_ms: 1796157519360, tick: 2562, client_gap_ms: 66, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 72932, server_at_ms: 1796157519511, tick: 2571, client_gap_ms: 57, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 73101, server_at_ms: 1796157519660, tick: 2580, client_gap_ms: 73, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 73234, server_at_ms: 1796157519811, tick: 2589, client_gap_ms: 58, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 73408, server_at_ms: 1796157519978, tick: 2599, client_gap_ms: 62, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 73715, server_at_ms: 1796157520294, tick: 2618, client_gap_ms: 58, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Perf] game state arrival
Object { samples: 302, averageMs: 16.579470198675498, maxMs: 111 }
index-LuFvgvN4.js:3181:9329
[Time] client
Object { at_ms: 74071, server_at_ms: 1796157520561, tick: 2634, client_gap_ms: 145, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 74295, server_at_ms: 1796157520794, tick: 2648, client_gap_ms: 127, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 74517, server_at_ms: 1796157521011, tick: 2661, client_gap_ms: 142, server_gap_ms: 17, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 74736, server_at_ms: 1796157521227, tick: 2674, client_gap_ms: 138, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
[Time] client
Object { at_ms: 75096, server_at_ms: 1796157521594, tick: 2696, client_gap_ms: 133, server_gap_ms: 16, tick_delta: 1 }
index-LuFvgvN4.js:3181:9535
```
 ### Server
```bash
[Time] server match=match_random_2_3 tick=261 at_ms=1796156507033 tick_gap_ms=3002  
[Time] server match=match_random_2_3 tick=356 at_ms=1796156511598 tick_gap_ms=3001  
[Time] server match=match_random_2_3 tick=784 at_ms=1796156548564 tick_gap_ms=3003  
[Time] server match=match_random_2_3 tick=1027 at_ms=1796156555595 tick_gap_ms=3001  
[Time] server match=match_random_2_3 tick=1346 at_ms=1796156563896 tick_gap_ms=3002  
[Time] server match=match_random_2_3 tick=2033 at_ms=1796156578330 tick_gap_ms=3002  
[Time] server match=match_random_2_3 tick=96 at_ms=1796157144215 tick_gap_ms=3001  
[Time] server match=match_random_2_3 tick=339 at_ms=1796157151250 tick_gap_ms=3002  
[Time] server match=match_random_2_3 tick=434 at_ms=1796157155817 tick_gap_ms=3003  
[Time] server match=match_random_2_3 tick=683 at_ms=1796157479095 tick_gap_ms=3001  
[Time] server match=match_random_2_3 tick=1062 at_ms=1796157488397 tick_gap_ms=3002  
[Time] server match=match_random_2_3 tick=1557 at_ms=1796157499630 tick_gap_ms=3001  
[Time] server match=match_random_2_3 tick=2320 at_ms=1796157515331 tick_gap_ms=3003  
```

## Conclusion

During active play, both phones are receiving consecutive server ticks, and the server is producing them at roughly 60 Hz. The framerate on both test phones were showing a stable 60 FPS count, even during jittering. The matching ~3-second gaps are the intentional between-point countdown. There are no unexplained multi-second stalls in this capture.
Phone 2 does show occasional 50–150 ms gaps between callbacks, while the corresponding server snapshots are only ~16–17 ms apart.

That suggests some short-term jitter after the server timestamps the state—network delivery, buffering, or browser message scheduling—but it doesn’t identify which. The overall arrival average is still about 16.7 ms, so the delayed intervals are compensated by shorter ones; no server ticks appear to be skipped.

That can still make movement feel rough because the client snaps sprites to each received position. Client-side interpolation is now a well-supported next step: keep server-authoritative physics, but render from a short buffer of snapshots rather than snapping directly.

```
interpolation delay ≈ one server tick + excess P95 gap
                   ≈ 16.7 ms + (143.5 ms − 16.7 ms)
                   ≈ 143.5 ms
```
Which is the justification behind:
`frontend/src/features/game/game/game.ts:80`
```ts
const INTERPOLATION_DELAY_MS: number = 144; //Documented in Wiki
```
However, 144ms of rendering delay adds a significant gaps between the client and the server. The ball disappears long before reaching the wall in case of a goal.

After more testing:
```ts
const INTERPOLATION_DELAY_MS: number = 144/4; // approx. 36ms or 2 server ticks
```
Felt less frustrating, smooths the game in the case of light lags and the ball at least passes the paddle if a goal is scored. In memory of the work done, the `144/4` notation stayed in the code.