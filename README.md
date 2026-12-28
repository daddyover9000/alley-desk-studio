# Alley Desk Studio — local production research

Experimental, local-first studio workflow and Blood migration. The goal is a single creative request to reviewable scripts, storyboards, sound, animation, lighting, and final media or rigged GLB, with checkpoints and selective shot repair. This is **not a shipping app**; the original application remains private and intact while publishable components are extracted and reviewed.

## Verified progress
- New typed workflow: script approval by an independent reviewer; design, storyboard, animatic, performance, physics, lighting, proof/final shots, edit, master and export. Reject malformed evidence, unsafe RAM or disk budgets, omitted cast and corrupt checkpoints. Reuse only independently reviewed matching shots.
- Node host prototypes passed 5,100 resource admission cases and 448 bounded workflow transitions. Existing launcher/runner compatibility and 21 synthetic TinyLoop rejection cases passed.
- Official Blood v0.0.25 check passed; five VM unit tests passed. Intel macOS LLVM IR emitted successfully. Lint found unwired production exports and API advice; full actual studio generation, native executable linking and UI integration are pending.
- User-facing quality requirements: preserve native image details and correct hands, faces, timing, weight transfer, collision, continuity, lighting and acting; do not fake a rendered result or lower generation quality for speed.

Related projects: [AniWan](https://github.com/daddyover9000/aniwan), [Intel Mac local AI](https://github.com/daddyover9000/intel-mac-local-ai), [Blood Intel Mac](https://github.com/daddyover9000/blood-intel-mac) and [Orbit scanner](https://github.com/daddyover9000/orbit-360-scanner). The user-owned original code in this repository is MIT licensed. Third-party libraries retain their own licenses. No private source footage, prompts, model weights or credentials are included.

## Blood Studio revision 2

The [revision 2 source](blood-02) was built on the actual 2019 Intel iMac using the independently bootstrapped native Blood 0.0.25 compiler. Check and lint returned zero (two advisory copy annotations); all six VM unit tests passed; `alley_studio.main` linked as Mach-O x86_64. Guarded check/lint/test/build took 13.01 seconds, peak working RAM 46.69%, zero new swap-outs. The native CLI is not integrated into the live host: guessed JSON encodings were correctly rejected (`std.json.Bad`), and a valid host wire round trip and end-to-end production render remain to be verified. No model training or native inference speedup is implied by this compiler result.
