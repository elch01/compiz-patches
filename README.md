# compiz-patches
some small patches for compiz-core (0.8)

#### 1. `src/screen.c`  `glFinish` → `glFlush` (minor)

`finishScreenDrawing()` was called at the top of every frame loop iteration to ensure the GPU
had finished the previous frame's work. `glFinish` blocks the CPU until the GPU is completely
idle  a full round-trip stall. On modern Mesa + DRI3 this is unnecessary: the kernel manages
buffer synchronisation via fences, and the driver won't hand a buffer back to the compositor
until the GPU is done with it. The explicit `glFinish` just adds CPU stall time on top of work
the driver already handles. Replacing it with `glFlush` (submit commands, don't wait) eliminates
the stall while remaining correct.

#### 2. `src/display.c`  paint starvation under continuous input (root cause)

The main event loop in `eventLoop()` has this structure:

```c
// 1. drain all pending X events
while (XPending(d->display)) { ... }

// 2. decide whether to paint
time = timeToNextRedraw;   // ms until next frame is due
if (time)
    time = doPoll(time);   // sleep up to that long, wake early if events arrive
else
    doPoll(0);

if (time == 0) {           // only paint if poll TIMED OUT
    paintScreen();
    glXSwapBuffers();
}
```

`doPoll` returns the raw `poll()` return value: **0 = timeout elapsed, >0 = event arrived
early**. So `if (time == 0)` means "only paint if nothing happened during the sleep."

At 60Hz the frame budget is 16ms. A 1000Hz mouse generates a MotionNotify every 1ms, but
between paints there are ~16 events queued, `while (XPending)` drains them all at once, then
`doPoll` has nothing left to wake it early → times out → `time == 0` → paints. Works by
accident.

At 240Hz the frame budget is 4ms with events arriving every 1ms. `doPoll` wakes up after 1ms
every single time  `time` is never 0  **compiz never paints during a drag**. It only paints
when the mouse briefly stops and `doPoll` finally times out. That is the stutter.

**Fix:** after `doPoll` returns early, check wall-clock elapsed time. If the frame interval has
passed, paint anyway regardless of why `doPoll` woke up:

```c
if (time != 0)
{
    struct timeval nowv;
    gettimeofday (&nowv, 0);
    for each screen with damage:
        if (TIMEVALDIFF(&nowv, &s->lastRedraw) >= s->redrawTime)
            time = 0;  // interval elapsed → paint
}
```

This decouples the paint decision from the event arrival decision. Events arriving is a reason
to process input, not a reason to skip rendering.

This is a genuine bug affecting any high-polling-rate input device (gaming mice, tablets, touch)
at any refresh rate above ~60Hz. **Upstream candidate:**
`https://github.com/compiz-reloaded/compiz`  `compiz-core/src/display.c`.

#### 3. 9-tap 3×3 grid  `getDstBlurFragmentFunction`

Replaced the 5-tap quincunx with a 9-tap grid: center + 4 diagonals + 4 axis-aligned samples,
all at ±half-miptexel UV offsets, uniform weight 1/9. Diagonal samples hit texel corners
(4-way bilinear blend); axis samples hit edge midpoints (2-way bilinear blend). Together they
give even coverage at all 8 boundary positions. `str` buffer bumped 1024 → 2048 to fit.

`param+2` carries `(offset_x, offset_y, 0, 0)`; `.w = 0` so every `ADD`/`SUB`/`MAD`
preserves `fCoord.w` (the LOD bias). The 4 axis samples reuse `param+2` with swizzle
constants `{1,0,0,0}` / `{-1,0,0,0}` / `{0,1,0,0}` / `{0,-1,0,0}`  no extra parameters.

```diff
-        snprintf (str, 1024,
-                  "MUL fCoord, fragment.position, program.env[%d].xyzz;"
-                  "MOV fCoord.w, program.env[%d].w;"
-                  "TXB sum, fCoord, texture[%d], %s;"
-                  "MUL sum, sum, 0.2;"
-                  "ADD t0, fCoord, program.env[%d];"
-                  "TXB s0, t0, texture[%d], %s;"
-                  "MAD sum, s0, 0.2, sum;"
-                  "SUB t0, fCoord, program.env[%d];"
-                  "TXB s0, t0, texture[%d], %s;"
-                  "MAD sum, s0, 0.2, sum;"
-                  "MAD t0, program.env[%d], {-1.0, 1.0, 0.0, 0.0}, fCoord;"
-                  "TXB s0, t0, texture[%d], %s;"
-                  "MAD sum, s0, 0.2, sum;"
-                  "MAD t0, program.env[%d], {1.0, -1.0, 0.0, 0.0}, fCoord;"
-                  "TXB s0, t0, texture[%d], %s;"
-                  "MAD sum, s0, 0.2, sum;"
-                  "MUL_SAT mask, output.a, program.env[%d];",
-                  param, param,
-                  unit, targetString,
-                  param + 2, unit, targetString,
-                  param + 2, unit, targetString,
-                  param + 2, unit, targetString,
-                  param + 2, unit, targetString,
-                  param + 1);
+        snprintf (str, 2048,
+                  /* center */
+                  "MUL fCoord, fragment.position, program.env[%d].xyzz;"
+                  "MOV fCoord.w, program.env[%d].w;"
+                  "TXB sum, fCoord, texture[%d], %s;"
+                  "MUL sum, sum, 0.111111;"
+                  /* NE diagonal */
+                  "ADD t0, fCoord, program.env[%d];"
+                  "TXB s0, t0, texture[%d], %s;"
+                  "MAD sum, s0, 0.111111, sum;"
+                  /* SW diagonal */
+                  "SUB t0, fCoord, program.env[%d];"
+                  "TXB s0, t0, texture[%d], %s;"
+                  "MAD sum, s0, 0.111111, sum;"
+                  /* NW diagonal */
+                  "MAD t0, program.env[%d], {-1.0, 1.0, 0.0, 0.0}, fCoord;"
+                  "TXB s0, t0, texture[%d], %s;"
+                  "MAD sum, s0, 0.111111, sum;"
+                  /* SE diagonal */
+                  "MAD t0, program.env[%d], {1.0, -1.0, 0.0, 0.0}, fCoord;"
+                  "TXB s0, t0, texture[%d], %s;"
+                  "MAD sum, s0, 0.111111, sum;"
+                  /* right (+x) */
+                  "MAD t0, program.env[%d], {1.0, 0.0, 0.0, 0.0}, fCoord;"
+                  "TXB s0, t0, texture[%d], %s;"
+                  "MAD sum, s0, 0.111111, sum;"
+                  /* left (-x) */
+                  "MAD t0, program.env[%d], {-1.0, 0.0, 0.0, 0.0}, fCoord;"
+                  "TXB s0, t0, texture[%d], %s;"
+                  "MAD sum, s0, 0.111111, sum;"
+                  /* up (+y) */
+                  "MAD t0, program.env[%d], {0.0, 1.0, 0.0, 0.0}, fCoord;"
+                  "TXB s0, t0, texture[%d], %s;"
+                  "MAD sum, s0, 0.111111, sum;"
+                  /* down (-y) */
+                  "MAD t0, program.env[%d], {0.0, -1.0, 0.0, 0.0}, fCoord;"
+                  "TXB s0, t0, texture[%d], %s;"
+                  "MAD sum, s0, 0.111111, sum;"
+                  "MUL_SAT mask, output.a, program.env[%d];",
+                  param, param,
+                  unit, targetString,
+                  param + 2, unit, targetString,
+                  param + 2, unit, targetString,
+                  param + 2, unit, targetString,
+                  param + 2, unit, targetString,
+                  param + 2, unit, targetString,
+                  param + 2, unit, targetString,
+                  param + 2, unit, targetString,
+                  param + 2, unit, targetString,
+                  param + 1);
```

#### 3.1. Pre-blur radius wired to CCSM Gaussian Radius slider  `blurUpdateFilterRadius`

The mipmap case now reads `BLUR_SCREEN_OPTION_GAUSSIAN_RADIUS` (the same slider used by
Gaussian mode) instead of computing a radius from LOD. This exposes live control from CCSM
without new UI. Recommended setting: **2** (numTexop=1, minimal FBO cost).

The option change handler for `BLUR_SCREEN_OPTION_GAUSSIAN_RADIUS` was also fixed  it only
called `blurReset` when `filter == BLUR_FILTER_GAUSSIAN`, so changing the slider in mipmap
mode had no effect. Added `|| filter == BLUR_FILTER_MIPMAP` to the guard.

```diff
     case BLUR_FILTER_MIPMAP: {
         float lod        = bs->opt[BLUR_SCREEN_OPTION_MIPMAP_LOD].value.f;
-        bs->filterRadius = powf (2.0f, ceilf (lod));
-        blurCreateGaussianLinearKernel (2, 0.0f, bs->amp, bs->pos, &bs->numTexop);
+        int   gaussRadius = bs->opt[BLUR_SCREEN_OPTION_GAUSSIAN_RADIUS].value.i;
+        bs->filterRadius  = powf (2.0f, ceilf (lod));
+        blurCreateGaussianLinearKernel (gaussRadius, 0.0f, bs->amp, bs->pos, &bs->numTexop);
     } break;
```

```diff
     case BLUR_SCREEN_OPTION_GAUSSIAN_RADIUS:
         if (compSetIntOption (o, value))
         {
             filter = bs->opt[BLUR_SCREEN_OPTION_FILTER].value.i;
-            if (filter == BLUR_FILTER_GAUSSIAN)
+            if (filter == BLUR_FILTER_GAUSSIAN || filter == BLUR_FILTER_MIPMAP)
             {
                 blurReset (screen);
                 damageScreen (screen);
             }
```

#### 3.2. Separable Gaussian pre-blur before `glGenerateMipmap`

`blurUpdateDstTexture` mipmap case runs horizontal then vertical FBO passes on `texture[0]`
before `generateMipmap`, so each mipmap level is downsampled from a pre-filtered source.

```diff
     case BLUR_FILTER_MIPMAP:
         if (s->generateMipmap)
-            (*s->generateMipmap) (bs->target);
+        {
+            if (bs->fbo && bs->target == GL_TEXTURE_2D)
+            {
+                BoxRec fullBox = { 0, 0, bs->width, bs->height };
+                if (fboUpdate (s, &fullBox, 1))
+                    fboVerticalUpdate (s, &fullBox, 1);
+                glBindTexture (bs->target, bs->texture[0]);
+            }
+            (*s->generateMipmap) (bs->target);
+        }
         break;
```

Supporting infrastructure added:
- `BlurScreen.programV`  compiled vertical-pass ARB fragment program
- `loadVerticalFilterProgram()`  mirror of `loadFilterProgram` with `bs->ty` Y-axis offsets
- `fboVerticalUpdate()`  reads `texture[1]`, renders to `texture[0]` via FBO; restores
  `texture[1]` attachment before `fboEpilogue` so Gaussian mode is unaffected
- Mipmap mode now allocates both textures and the FBO (was Gaussian-only)
- Incremental update path does a full-screen `glCopyTexSubImage2D` for mipmap mode  a
  partial copy on top of a pre-blurred `texture[0]` would progressively double-blur
  non-damaged regions across frames
