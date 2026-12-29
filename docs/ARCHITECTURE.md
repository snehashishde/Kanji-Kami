# Kanji Kami — System & File Plan

Goal: every kanji is one self-contained folder. Adding a kanji means
adding a folder, never editing the engine. The engine knows how to
explore, study, draw, and play a conjure cinematic. A kanji folder
knows what its lesson is, how its animation plays out, and how it
changes the world.

## The one rule

```
Engine  = generic systems (no kanji names in engine code)
Kanji   = data + lesson + animation timeline + world effect
World   = a set of tweenable parameters (dawn, rain, heat, ...)
```

If you ever write `if (kanji === '火')` in engine code, the design
has leaked. That logic belongs in `src/kanji/02-hi-fire/`.

## File system

```
Kanji-Kami/
  README.md                  vision + how to run
  docs/
    VISION.md                Rain-Washed Pilgrimage, core loop
    ANIMATION-GUIDE.md       the 5-phase conjure grammar (below)
    KANJI-TEMPLATE.md        beat sheet to fill before coding a kanji
  public/
    assets/                  shared textures, audio, fonts
  src/
    app/
      main.ts                boot, game state machine
      state.ts               Explore > Scroll > Study > Draw >
                             Conjure > WorldChanged > Explore
      save.ts                learned kanji, world params, position
    engine/
      renderer.ts            Three.js setup, resize, post-processing
      camera-rig.ts          look, walk bob, cinematic camera moves
      player.ts              movement, collision
      input.ts               keyboard / touch / pen
      ink/
        drawing.ts           brush stroke capture, hand rig
        recognition.ts       stroke order + shape scoring
        strokes.ts           stroke data types
      timeline/
        timeline.ts          beat runner: at / tween / parallel
        easing.ts
        fx.ts                shared crazy-animation library:
                             glyphSlam, sealRing, shockwave,
                             particleBurst, inkDissolve, letterbox,
                             flash, speedLines, cameraShake, fovPunch
      particles.ts           instanced particle pools
      audio.ts               tones now, samples later
      ui/
        hud.ts  scroll.ts  book.ts  draw-overlay.ts
    world/
      scene.ts               terrain, path, torii, mountains
      sky.ts                 sky shader (uniforms driven by params)
      lighting.ts
      vegetation.ts          grass, trees (instanced)
      materials.ts           toon ramp + dull/bright tint registry
      params.ts              THE world state, see below
      regions.ts             where each chapter lives on the route
    kanji/
      types.ts               KanjiChapter interface (the contract)
      registry.ts            imports every chapter folder, in order
      01-hi-sun/
        index.ts             exports the chapter manifest
        kanji.json           日, readings, meaning, vocab, mnemonic
        strokes.json         stroke paths for drawing/recognition
        lesson.md            scroll text, story beat
        animation.ts         conjure timeline, beat by beat
        effect.ts            apply / update / revert world change
        environment.ts       scroll pedestal, props, region dressing
        assets/              only this kanji's textures/audio
        README.md            how this kanji plays out (beat sheet)
      02-hi-fire/            same shape
      03-mei-bright/         same shape
      04-ame-rain/           same shape
      _template/             copy this to start a new kanji
```

## The chapter contract

```ts
interface KanjiChapter {
  id: string;              // "01-hi-sun"
  kanji: string;           // "日"
  order: number;           // unlock sequence
  lesson: Lesson;          // meaning, readings, mnemonic, vocab
  strokes: Stroke[];       // drawing + recognition
  scrollPosition: Vector3; // where it is found in the world
  buildEnvironment(ctx): void;   // props for its region
  conjure(ctx): Timeline;        // the cinematic
  applyWorld(ctx, power: number): void;  // permanent change
  update?(ctx, dt: number): void;        // ambient behaviour after
  revert?(ctx): void;      // undo, for combos / resets
}
```

`power` is the drawing score (0-1). A better drawing = a stronger,
longer, crazier animation. That is the reward loop for learning.

## World parameters, not booleans

Your prototype already discovered this: `dawn` 0-1 drives the sky
shader, fog, every material tint, sun position, fireflies vs petals.

Generalise it. Every effect tweens numbers, never flips switches:

```ts
world.params = {
  dawn: 0,          // 日 sun raises this
  brightness: 1,    // 明 player-controlled after unlock
  rain: 0,          // 雨
  heat: 0,          // 火 fire spread / fog colour
  waterLevel: 0,    // 水 (future)
  riverFlow: 0,     // 川 (future)
  wind: 0.2, bloom: 0.3, saturation: 0.6,
}
```

Why: animations become tweens, effects combine for free
(rain smothering fire already emerges in your prototype),
saving is just saving the numbers, and reverting is tweening back.

## Crazy animations: one grammar, every kanji

Every conjure uses the same 5 phases, so it feels like one game,
but each kanji fills them differently, so it never feels repeated:

1. **Anticipation (0.0-0.8s)** — ink lifts off the air, seal ring
   spins up, sound drops out, letterbox closes, camera pushes in.
2. **Slam (0.8-1.4s)** — giant glyph slams in, flash, speed lines,
   bass hit, FOV punch, small camera shake. (You already have this.)
3. **Release (1.4-2.5s)** — shockwave ring, particle burst in the
   kanji's element, ink dissolves into that element
   (ink -> sparks for 火, ink -> droplets for 雨).
4. **Transformation (2.5-5.5s)** — camera turns to the target,
   world parameter tweens, environment visibly changes,
   materials cross-fade dull -> bright.
5. **Settle (5.5-7s)** — new ambient state fades in (petals, rain
   sound, fire crackle), letterbox opens, control returns.

Timelines are data, built from shared FX:

```ts
// 02-hi-fire/animation.ts
export const conjure = (ctx) => timeline()
  .at(0.0, fx.letterbox.in())
  .at(0.0, fx.sealRing({ color: 0xff5a1a }))
  .at(0.8, fx.glyphSlam('火'))
  .at(1.4, fx.particleBurst('sparks', { count: 800 * ctx.power }))
  .at(1.6, fx.shockwave({ color: 0xff8a30 }))
  .tween(2.5, 5.5, world.params, { heat: 1 }, ease.outExpo)
  .at(3.0, () => igniteNearestTree(ctx))
  .at(5.5, fx.letterbox.out());
```

Performance rules for "crazy" without melting a laptop:
instanced particles only, one particle pool per element, shader
uniforms instead of new materials, cap pixel ratio, and a
reduced-motion setting that skips shake/flash/speed-lines.

## Plan each kanji on one page first

Fill this in `src/kanji/XX-name/README.md` before writing code:

```
Fantasy:      one sentence. "I draw fire and the forest catches."
Learn:        meaning, readings, mnemonic, 1 vocab word, stroke count
Find:         where the scroll is, what the region looks like before
Draw:         difficulty, what a perfect drawing earns (power)
Conjure:      the 5 phases, second by second, camera target
Permanent:    which world param changes, what the place looks like after
Ambient:      sound/particles/movement that stay on afterwards
Combo:        what it does to earlier kanji (rain vs fire)
Assets:       textures, models, sounds this folder needs
```

## Migration from First_Light__1.html

Your single file already contains every system, tangled together.
Do not rewrite from scratch. Extract in this order, keeping it
playable after each step:

1. Vite + TypeScript + Three.js scaffold in Kanji-Kami repo.
2. Move world building (sky, grass, trees, torii) to `src/world/`.
3. Move ink drawing + recognition to `src/engine/ink/`.
4. Turn the `K` array into 4 kanji folders with `kanji.json` +
   `strokes.json`. Delete the array.
5. Replace `if (cur===0/1/2/3)` in `conjure()` with each folder's
   `animation.ts` + `effect.ts`, driven by the timeline runner.
6. Replace globals (`dawn`, `rainT`, `heat`) with `world.params`.
7. Add save, then add kanji #5 (水) using only the template.
   If step 7 needs engine edits, fix the contract, not the kanji.

Stack note: plain Three.js + TypeScript, not React Three Fiber.
Your animation style is imperative timelines and shader uniforms;
R3F would fight that. Keep React out of the game loop.
