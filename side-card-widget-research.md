# Side card widgets

Research notes from a three-round search on side-entering card widgets, plus the Piroker side-card behavior and the ButtonLibrary display that was built from it. Web claims below are tied to pages that were opened. The Piroker section is local code. The display section is an implementation decision, not a citation.

The search started from the phrase “side card.” The pages that match are side sheets, left and right drawers, and banners parked on an edge. Anticipation and squash are not named in the opened UI sources.

## Pattern

In the Piroker client this control is already named 侧栏卡板, a side card. The click id is `eMainSideCardClick = 113` in `UIAnimationDefine.cs`. The handler is `Button_SideCardClick`, which calls `PlaySideCardClick`.

The motion is peek, extend, overshoot, retract.

- **Peek.** At rest the card is clipped on the outer edge. Only part of it is on screen.
- **Extend.** Hover runs 悬停推出, a side shift inward until the label is out. The client comment treats the push as about 200 ms. The return of that hover shift should reuse the same clip timing. An 80 ms return reads as a teleport.
- **Overshoot, then retract.** Click runs 确认回位 (`clickSettle`): from the current pose, to a peak further inward, then back to the peeked rest. The peak share default is `SideCardPeakShare = 0.35` (`targetWidth`). Travel to the peak uses OutQuad. The return uses `Ease.OutBack`. With no custom curve, the overshoot strength is `SideCardOvershoot = 1.70158`, stored on the clip’s `targetHeight` when a module is missing. Move fallback is `SideCardMoveSeconds = 0.33`. Scale fallback is `SideCardScaleSeconds = 0.2`. OutBack continues in the travel direction, then settles past the rest pose before it lands. A second overshoot is optional through `targetRotation`, at 10% of the return travel, with `SideCardSecondShare = 0.4`.

Files: `Assets/Game/Scripts/UIAnimation/UIAnimationBaseButton.cs` and `UIAnimationDefine.cs` in the Piroker client. These constants are fallbacks for when a click-settle module is not configured.

## What the opened sources say

### Form

- [Material 3 side sheets](https://m3.material.io/components/side-sheets/guidelines) sit on the trailing edge, usually the right, inset about 16 dp. A standard sheet stays beside the main content. A modal sheet covers it until it is dismissed, and is the usual choice on compact screens. On Android, predictive back detaches the sheet and scales it with the gesture. The older page is [Material 2 side sheets](https://m2.material.io/components/sheets-side).
- [Vaul](https://github.com/emilkowalski/vaul) and the [shadcn Sheet](https://github.com/shadcn-ui/ui/blob/main/apps/v4/registry/new-york-v4/ui/sheet.tsx) slide in from the left or the right with `translate3d`, starting a full panel width off screen. Vaul’s repo is marked unmaintained. The curves below are from the source as it was read.
- [Sonner](https://github.com/emilkowalski/sonner) can dock a toast on the left or right, but the enter animation is vertical. A swipe away can travel sideways.
- [LCNotificationBanner](https://github.com/DevLiuSir/LCNotificationBanner) is a macOS banner with `leftCenter` and `rightCenter`. The readme shows the motion and does not list a duration.
- The [Omarchy agents drawer](https://github.com/caiomsantos95/omarchy-personal-agents-drawer) (updated 26 Nov 2026) slides in from the right. Resting the pointer on that edge for 0.5 s opens it. A click outside closes it. Windows underneath do not move.
- [Apple sheets](https://developer.apple.com/design/human-interface-guidelines/sheets) are card-like. On iPhone they come from the bottom and rest at detents. On macOS they are centered cards over a dimmed window. Same family, different entry edge.

No opened spec describes a playing-card-shaped promo tab that stays peeked on the edge.

### Motion

Split travel from fade and shadow.

**Position can overshoot.** On [Material 3 motion specs](https://m3.material.io/styles/motion/overview/specs), the expressive fast spatial curve, for something that partly covers the screen, is `cubic-bezier(0.42, 1.67, 0.21, 0.90)` over 350 ms. The larger default spatial spring is 500 ms. [How motion works](https://m3.material.io/styles/motion/overview/how-it-works) separates expressive and standard springs: spatial motion may overshoot, and opacity and color do not. Vaul’s entrance in `style.css` is 500 ms at `cubic-bezier(0.32, 0.72, 0, 1)`. [Emil Kowalski, Great Animations](https://emilkowal.ski/ui/great-animations) uses ease-out and usually stays under 300 ms, because a fast start feels like the interface answered immediately.

**Opacity, color, and shadow do not overshoot.** Material’s expressive fast effects curve is `cubic-bezier(0.31, 0.94, 0.34, 1.00)` over 150 ms. Sonner’s `styles.css` moves the card for 400 ms (transform, opacity, and height) and its shadow for 200 ms. The resting shadow cited from that file is `0 4px 12px rgba(0,0,0,0.1)`.

**The plain baseline** is the shadcn Sheet: `ease-in-out`, 500 ms open, 300 ms close, `slide-in-from-right` or `slide-in-from-left`, width `w-3/4` and `sm:max-w-sm`, plus a fading scrim. It does not bounce and it does not follow the finger.

**Drag juice**, from Vaul `helpers.ts` and `constants.ts`:

- Past the open position, distance is dampened with `8 * (log(v + 1) - 2)`.
- A flick faster than 0.4 px/ms, or a drag past about 25% of the panel, closes it.
- While dragged, the page behind scales down. The inset used for that scale is about 26 px, and corners settle near an 8 px radius.
- A nested drawer shifts the one under it by 16 px.

**Stacks.** Sonner scales each buried card by about 0.05, and its icon enters from `scale(0.8)`. `prefers-reduced-motion` removes Sonner’s transitions.

**Performance.** [Josh Wootonn](https://www.joshuawootonn.com/sidebar-animation-performance) keeps a Notion-style sidebar panel on `transform` and animates only an outer wrapper’s width, so the panel contents do not reflow every frame. Timing is 300 ms at `cubic-bezier(0.165, 0.84, 0.44, 1)`. Inner content fades for 150 ms after a 200 ms delay. Emil’s same rule: animate `transform` and `opacity`.

The closest things to anticipation or squash in the opened sources are the overshooting spatial curve, Vaul’s rubber-band drag, and jhey’s overdrag mapped to a `--stretch` variable. Those words themselves do not appear. The two community posts, [jhey](https://x.com/jh3yy/status/1854895417541968218) and [Paul Noble](https://x.com/paul__ux/status/1841437472711938322), were not added to this notebook.

### Quality bar

- [Apple Motion](https://developer.apple.com/design/human-interface-guidelines/motion): keep motion short, match the dismiss direction to the entrance, and let people cancel it. Frequent actions, and anything fired from the keyboard, should stay nearly still. Emil uses Raycast as the example of skipping an entrance on purpose.
- [A List Apart](https://alistapart.com/article/designing-safer-web-animation-for-motion-sensitivity/) treats a slide that crosses a large part of the screen as the motion most likely to bother people with vestibular sensitivity. [WCAG 2.3.3](https://www.w3.org/WAI/WCAG21/Understanding/animation-from-interactions.html) (Level AAA) asks that motion from interaction can be turned off. Emil’s reduced-motion treatment fades, or sets the travel to 0. Sonner removes its transitions.
- [NN/g, Animation for Attention and Comprehension](https://www.nngroup.com/articles/animation-usability/): a slide-in at the edge grabs attention because it looks self-propelled. Use that when the card must be noticed. A helper can fade instead. Cause and effect hold when the motion starts within about 0.1 s of the action. The same animation on every open becomes a roadblock.

## Fit of each source

Columns are the original goals: a side-entering form, motion numbers, juice, a working example, and a quality bar.

| Source | Form | Motion | Juice | Example | Quality |
| --- | --- | --- | --- | --- | --- |
| M3 side sheets | Match | Partial | Partial | Match | Match |
| M3 motion specs | Partial | Match | Match | Partial | Partial |
| Apple Sheets | Partial | Not opened | No | Match | Match |
| Apple Motion | No | Partial | Partial | Partial | Match |
| Great Animations | Partial | Match | Match | Match | Match |
| Sidebar performance | Partial | Match | Partial | Match | Partial |
| Vaul | Match | Match | Match | Match | Partial |
| shadcn Sheet | Match | Partial | No | Match | Partial |
| Sonner | Partial | Match | Match | Match | Match |
| LCNotificationBanner | Match | Partial | Not opened | Match | Not opened |
| Omarchy agents drawer | Match | Partial | No | Match | Partial |
| WCAG 2.3.3 | No | Partial | No | Match | Match |
| A List Apart | Partial | Partial | Partial | Match | Match |
| NN/g | Partial | Partial | Partial | Match | Match |

Still open after that pass: no single demo splits an overshooting move and a non-overshooting shadow on one side card, and no reduced-motion demo was built for this exact card. Linear and GitLab sidebars are described in Wootonn’s article and were not opened themselves.

## Display decisions in ButtonLibrary

These are choices made in `index.html` after the research. They are not claims from the sources above.

The display is one clipped rectangle, not a gallery of banners. Chips change how that same rectangle moves: Spring, Plain, Scrim, Drawer, and From left.

- Rest is the peek. About 42% of the card width stays off the outer edge.
- Hover extends inward and stops while a tail of the card is still past the edge (about 14% of the width, at least 22 px). The card never leaves a gap of empty stage behind it.
- Click, when juice is on and reduced motion is off, kicks to flush with the stage edge (local x = 0) and retracts to the peek. Peak time is 35% of 0.33 s with OutQuad. Return is the remaining 65% with OutBack. Travel is divided by the library speed control.
- If juice is 0, or the user prefers reduced motion, the click skips the kick and goes to the peek.
- Spring, scrim, and drawer travel use the library spring, normalized by the peek distance. The library spring constants are tuned for values near 1, so driving them with raw pixels makes the card explode.
- Plain uses a 200 ms OutQuad hover. Reduced motion uses a short OutQuad tween instead of the spring.
- After a click, the card stays peeked even if the pointer is still on it. Hover runs again only after the pointer leaves and re-enters. A later click from the peek still kicks and retracts.
- Drawer follows the pointer while dragged, clamped so it cannot pass the outer edge. Release either plays the click retract or settles to hover or peek.
- Scrim opacity follows how far the card is extended. It does not take pointer events.
- The furthest pose is flush with the stage. OutBack’s dip past that edge is clamped, so the extra overshoot from the Piroker curve is cut at the frame.
