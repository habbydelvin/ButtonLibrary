# UI craft

A modular spec for any agent building or editing an interface. Do not apply the whole file to every screen. Load the modules the surface needs, follow each rule you load, and run only that module's checks.

Numbers here are limits, not targets. Do not invent a duration, an easing, a scale, or a pixel size this file does not give.

## How to use this

1. Name the surface you are changing.
2. Load only the rows that match in the router. Ignore every other module.
3. For each loaded rule, implement **Rule** using **Apply**. Honor **Skip**.
4. If two loaded rules pull apart, **Conflicts** decides. Nowhere else does.
5. Run **Checks** for the modules you loaded. Fix a failed check before you stop.

A rule you did not load does not apply. Loading a module does not mean using every rule in it. **Skip** is mandatory.

## Router

| Surface | Load |
| --- | --- |
| Anything that moves, enters, exits, or reacts | [Motion](#motion), and [Frequency of use](#frequency-of-use) |
| A control someone points at (button, link, tab, icon button, row) | [Targeting](#targeting), [Frequency of use](#frequency-of-use), [Snappy timing](#snappy-timing) |
| A set of choices (menu, nav, toolbar, settings) | [Choices](#choices), [Targeting](#targeting) |
| A form or any free-text input | [Input and response](#input-and-response), [Choices](#choices) |
| Waiting, saving, submitting, or any work that is not instant | [Doherty threshold](#doherty-threshold) |
| A box inside a box (card, dialog, input, chip, button) | [Nested rounded corners](#nested-rounded-corners), [Borders](#borders), [Solid drawing](#solid-drawing) |
| Color, theme, or a gradient | [Palettes](#palettes), [Gradients](#gradients), [Borders](#borders) |
| An icon next to type, or an icon that replaces another | [Icons](#icons), [Icon swaps](#icon-swaps) |
| A carousel or a scrolling row that crops its ends | [Carousels](#carousels), [Staging](#staging), [Arcs](#arcs) |
| Familiar app chrome (search, back, primary action, settings) | [Jakob's law](#jakobs-law) |

## Motion

Read [Frequency of use](#frequency-of-use) before adding motion. If the platform asks for reduced motion, skip to the end pose. Do not play the in-between.

### Squash and stretch

**Rule.** Things squish on impact and stretch in motion, which gives them weight.

**Apply.** On impact, compress along the contact axis. In travel, elongate along the direction of motion. Return to the rest shape when the action settles.

**Skip.** Text, data, and any control [Frequency of use](#frequency-of-use) marks as constant.

### Anticipation

**Rule.** A small pull back before the big move, so people see it coming.

**Apply.** Play a short reverse move, then the main move. The wind-up points the same way the action will go.

**Skip.** When the wind-up would spend the budget in [Snappy timing](#snappy-timing), or the control is high-frequency. Cut the wind-up, keep the move.

### Staging

**Rule.** Direct the eye to one thing at a time.

**Apply.** One subject moves or changes. Everything else stays put, dims, or blurs until that move has landed.

**Skip.** Do not stage by hiding information the person still has to compare.

### Pose to pose

**Rule.** Set the key poses and let the runtime fill the frames between.

**Apply.** Specify the start pose and the end pose (place, opacity, scale, radius). Let interpolation make the frames.

**Skip.** A drag that must track the pointer is not keyed. Follow the pointer.

### Follow through

**Rule.** Parts keep moving after the main body stops, then settle.

**Apply.** A trailing part (underline, badge, shadow, label) arrives after the body and comes to rest. It does not start a second idea.

**Skip.** If the trailing part would still be moving when the next input can happen, drop it. High-frequency controls settle with the body.

### Slow in and slow out

**Rule.** Speed up and slow down. Never move at a constant speed.

**Apply.** Ease out of the start pose and into the end pose.

**Skip.** Constant speed is correct when the thing must track a pointer or represent elapsed progress. Those are not theatrical moves.

### Arcs

**Rule.** Move along curves, not straight lines.

**Apply.** Entries, exits, and relocations travel on a curve.

**Skip.** A control constrained to one axis stays on that axis: a slider, a horizontal indicator, a scroll.

### Secondary action

**Rule.** A small flourish that backs up the main action.

**Apply.** Add at most one supporting motion that agrees with the main action. It loses to [Staging](#staging) if it competes.

**Skip.** If you can name two actions, delete one.

### Snappy timing

**Rule.** Duration sets the feel. Keep UI animations under 300ms.

**Apply.** Finish the motion in under 300ms. High-frequency controls go shorter, not longer. This caps animation. It does not cap waiting; that is [Doherty threshold](#doherty-threshold).

**Skip.** A progress indicator that represents real elapsed work is not this rule.

### Exaggerated feedback

**Rule.** Push it past real so the moment lands.

**Apply.** Overshoot a rare success, squash a landing, or shake an error once, then settle into the true end pose.

**Skip.** High-frequency controls, and any moment where exaggeration reads as lag. See [Conflicts](#conflicts).

### Solid drawing

**Rule.** Give flat things depth and volume.

**Apply.** One light direction for the whole screen. Volume comes from an edge and a cast, not from a new color. Edges follow [Borders](#borders). Concentric corners follow [Nested rounded corners](#nested-rounded-corners).

**Skip.** Do not add a shadow that does not match the same light as the rest of the screen.

### Appeal

**Rule.** The sum of every detail, done with care.

**Apply.** One radius system, one light direction, one easing family, one stroke weight beside a given text weight. Appeal is consistency of those choices, not a decoration pass.

**Skip.** A detail that slows a frequent action loses. Cut the detail.

## Interaction laws

### Targeting

Two rules. Fitts owns size and distance. Hit area owns the difference between what you see and what you can hit.

#### Fitts's law

**Rule.** Bigger, closer targets are faster to hit.

**Apply.** Make frequent targets large and near where the pointer or thumb already is. Do not make a rare or destructive action the biggest, closest target by accident.

**Skip.** Do not grow a target until it crowds the thing next to it. Closer fails if the neighbor becomes easier to hit by mistake.

#### Bigger hit areas

**Rule.** The clickable area can be bigger than it looks.

**Apply.** Extend the hit target with padding past the visible mark. The icon, label, or hairline is not the hit target.

**Skip.** Do not let two extended hit areas overlap. Overlap makes the larger target win by accident, which breaks [Fitts's law](#fittss-law).

### Choices

#### Hick's law

**Rule.** More choices mean slower decisions.

**Apply.** Show the decision this moment needs. Move the rest behind a clear secondary action. One primary action per view.

**Skip.** Do not hide the only safe choice, or a choice the person must compare with the others.

#### Miller's law

**Rule.** We hold about 7 things in mind at once, so chunk information.

**Apply.** Group anything past a short list into chunks of 7 or fewer, each with a label. Nav, form sections, settings, and feature lists all count.

**Skip.** A chunk label that restates every item adds a choice. Cut the label or cut the items.

### Input and response

#### Doherty threshold

**Rule.** Respond within 400ms or it feels slow.

**Apply.** Acknowledge the input within 400ms, even when the work takes longer. Show that it started; do not wait for it to finish. Animation length is capped separately by [Snappy timing](#snappy-timing).

**Skip.** Do not play a 300ms animation and call that the acknowledgement if the system has not yet shown it heard the input.

#### Postel's law

**Rule.** Accept messy input, give back clean output.

**Apply.** Accept extra space, case, punctuation, and partial values when the intent is clear. Store and show a normalized value. Tell the person what you kept.

**Skip.** Do not "fix" input that is ambiguous, destructive, or a credential. Ask instead.

### Jakob's law

**Rule.** People expect your app to work like the apps they already use.

**Apply.** Put search, back, the primary action, and settings where people already look. Use the control pattern they already know (a switch is a switch, a tab keeps a selection).

**Skip.** Break the familiar pattern only when it violates another loaded rule, such as a hit area that is only the size of the glyph.

### Frequency of use

**Rule.** The more often something is used, the less it should animate.

**Apply.** Rank actions by how often they happen. The top of the list gets the least motion, the shortest path, and a large quiet target. Rare, high-signal moments are where [Exaggerated feedback](#exaggerated-feedback) and [Anticipation](#anticipation) belong.

**Skip.** Do not give a rare action a shorter path than a constant one just because it is more fun to animate.

## Surface

### Nested rounded corners

**Rule.** Make the inner radius the outer radius minus the padding.

**Apply.** `inner-radius = outer-radius − padding` on each corner. If that result is less than or equal to 0, the inner corner is square. Padding of 0 means the radii match.

**Skip.** A full-bleed inner surface has no padding to subtract. Do not invent a smaller radius for it.

### Borders

**Rule.** Use alpha colors instead of solid hex, so borders blend into any background.

**Apply.** An edge that separates surfaces uses an alpha color. Canonical dark edge: `rgb(0 0 0 / 0.12)`. On a dark surface, the same rule is a light alpha edge, not a different hex.

**Skip.** Do not use a solid hex for a separator, a hairline, or a focus ring. A solid fill that is meant to be opaque is not a border.

### Palettes

**Rule.** Build palettes in OKLCH instead of HSL, so equal lightness actually looks equal.

**Apply.** Step lightness in OKLCH and keep chroma roughly steady across a ramp. Equal lightness steps are the point. Do not hand-tune HSL and treat those steps as even.

**Skip.** A single brand color does not need a ramp. The moment you derive hover, muted, or border colors from it, switch the derivation to OKLCH.

### Gradients

**Rule.** Interpolate gradients in OKLCH so they do not go grey in the middle.

**Apply.** Put the color space on the gradient, not only on the stops.

```css
linear-gradient(90deg in oklch, blue, orange)
```

**Skip.** A gradient between two stops of the same hue does not need this to avoid grey. Still set the space if other gradients on the screen use it, so the system stays one (see [Appeal](#appeal)).

### Icons

**Rule.** Match the icon's stroke width to the weight of the text next to it.

**Apply.** A regular face gets a regular stroke. A heavier face gets a heavier stroke. Do not pair a hairline icon with bold type, or a heavy icon with light type.

**Skip.** A filled icon has no stroke to match. Match its visual weight instead, or pick a stroked icon from the same set.

### Carousels

**Rule.** Fade the cropped edges so the row reads as continuing.

**Apply.**

```css
mask: linear-gradient(90deg, transparent, black 15% 85%, transparent);
```

**Skip.** Do not fade an edge the person cannot scroll toward. A fade on a dead end looks like missing content.

### Icon swaps

**Rule.** Blur the outgoing icon as it fades out.

**Apply.** As the outgoing icon fades, ramp `filter: blur(4px)` on it. The incoming icon does not wear that blur.

**Skip.** If the swap is on a high-frequency control, cut the blur and swap state with no motion. See [Frequency of use](#frequency-of-use).

## Conflicts

These are the only tradeoffs. Do not re-derive them.

| Pull | Decision |
| --- | --- |
| Snappy timing vs Doherty threshold | Under 300ms caps how long a motion may last. Within 400ms caps how long until the interface shows it heard the input. A motion is not an acknowledgement. |
| Frequency of use vs Exaggerated feedback, Anticipation, Follow through, Icon swaps | Frequency wins. Constant actions stay quiet. Exaggeration, wind-up, trailing parts, and the swap blur are for rare moments. |
| Appeal vs Frequency of use | A careful detail that slows a frequent action is not appeal. Cut it. |
| Jakob's law vs any other loaded rule | Keep the familiar pattern unless it breaks a loaded rule (hit area, choice count, response time, contrast of an edge). Then fix that flaw without inventing a new pattern. |
| Staging vs Secondary action | Staging wins. The flourish is cut if it creates a second focus. |

## Checks

Run only the checks for modules you loaded.

**Motion.** Motion that is not a progress indicator or a pointer-track eases in and out, stays under 300ms, and follows an arc unless it is locked to one axis. One thing moves at a time. Reduced motion jumps to the end pose.

**Targeting.** The frequent action is large and near the pointer or thumb. Its hit area extends past the visible mark and does not overlap a neighbor. A destructive action is not the biggest closest target.

**Choices.** One primary action. Groups of more than 7 are chunked. Compared items stay visible together.

**Input and response.** Messy but unambiguous input is accepted and shown clean. Anything slower than an instant shows a response within 400ms.

**Jakob.** Chrome sits where other apps put it, except where a check above forced a fix.

**Frequency.** The most-used control on the screen has the least motion.

**Surface.** Inner radius equals outer radius minus padding. Separators are alpha colors, not solid hex. Ramps and gradients are in OKLCH, and gradients use `in oklch`. An icon's stroke matches the type beside it. A carousel fades only the edges that scroll. An icon swap blurs only the outgoing icon, at `blur(4px)`, and only if that control is not high-frequency.
