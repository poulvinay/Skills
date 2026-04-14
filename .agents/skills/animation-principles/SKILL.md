---
name: animation-principles
description: Principles for designing, building and reviewing UI motion - when to animate and when not to, easing and spring choice, spatial consistency, interruptibility, perceived speed and motion tone. Use this whenever the task involves transitions, animations, easing curves, springs, hover or tooltip delays, drawers, modals, menus, launchers, gestures, page or tab switches, launch screens or loading feedback, even if the user never says "animation" - for example "this dropdown feels sluggish", "make this modal feel nicer" or "review this component's interaction".
---

# Animation Principles

Motion has two jobs: show **where things live** (spatial map) and **confirm what
happened** (feedback). Motion that does neither costs the user time.

Work through the steps in order. The first one often ends the task.

## 1. Decide whether to animate

| Situation | Motion |
|---|---|
| Triggered by a keyboard shortcut | No enter animation. The user already expects the result. |
| Opened hundreds of times a day (command menu, launcher) | No enter animation. Even 400ms becomes a tax. |
| Context menu | Appear instantly. A brief exit fade or blink confirms the selection. |
| Tab switch, folder navigation, file drop, showing fetched data | Instant. |
| Drawer, sidebar, panel | Animate, so the user knows where it came from and where it went. |
| Tooltip | Delay the first one. While one is open, neighbouring targets show theirs instantly. |

When the user turns cosmetic animation off, keep a short impact cue (a selection
blink, a brief shake) if it is the only sign that something happened.

Honour `prefers-reduced-motion` (or the platform equivalent): replace movement,
scaling and bouncing with a fade or an instant change, and keep the feedback.
Large motion can make some people physically ill.

## 2. Anchor it in space

- Grow an element out of its origin: the icon, button, cutout or screen edge that
  opened it. Close it back to the same place.
- Where software meets hardware, start from the hardware: a volume slider comes
  out beside the physical volume buttons.
- Borrow physics people already know: things slide out, fall and carry momentum.
  Use squash and stretch only where the element should feel soft.
- On foldable or dual-screen devices, drive tilt, blur and vignette from the
  hinge sensor, not from a timer.

## 3. Choose the curve

How velocity changes matters more to perceived speed than total duration.

| Case | Curve |
|---|---|
| Entering or exiting | **Ease-out**: fast start, so it feels responsive. |
| Already on screen, moving elsewhere | **Ease-in-out**. |
| UI reveal | Never **ease-in**: the slow start reads as lag. |
| Gesture-driven, or may be redirected | **Spring** (stiffness and damping), not a fixed duration. |

**Every animation must be interruptible and retargetable.** A second click or a
reversed swipe continues from the current position and velocity. It does not
wait for the first animation to finish, and it does not jump.

## 4. Set the tone

Pick one per product and apply it everywhere.

| Tone | Motion |
|---|---|
| Productivity | Instant, or short ease-out. No overshoot. |
| Playful | Stiff, bouncy spring with a small overshoot. |
| Premium | Longer ease-in-out with smooth acceleration and deceleration. |

High-frequency actions stay instant in every tone. Save the personality for rare
moments such as a streak or a completed goal.

## 5. Manage perceived performance

- **Launch:** if the real UI cannot render within about 400ms, show a launch
  screen that matches its first frame.
- **Gestures:** keep the element under the finger. Use the platform's touch
  prediction where it exists instead of writing your own.
- **Trust:** if users doubt that an instant, high-stakes action happened (a money
  transfer), a short confirmation animation helps. Show it only after the action
  has really succeeded, and tell the person you are building for that it adds a
  deliberate delay.
- **Custom physics:** replace native scrolling only when the product is built
  around one gesture, such as a short-video feed. Native physics is otherwise
  what users expect.

## Starting values for the web

These are common defaults, not rules. An existing design system wins.

```css
:root {
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
}
```

- Button press: 100-160ms. Tooltip or dropdown: 125-250ms. Modal or drawer:
  200-500ms.
- Animate `transform` and `opacity` where possible; animating layout properties
  drops frames.
- Set `transform-origin` to the trigger for popovers and dropdowns. Centred
  modals stay centred.
- CSS transitions retarget mid-flight; `@keyframes` restart from the beginning.

## Reviewing existing motion

Report one row per problem, most noticeable first:

| Where | Now | Change to | Why |
|---|---|---|---|

If an animation should not exist, say "remove it" rather than tuning it.
