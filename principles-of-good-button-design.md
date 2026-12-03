# Principles of good button design

A design note for game buttons and tab buttons. It comes from a conversation with the NotebookLM notebook [Game tab button interactions](https://notebook.google.com/notebook/b25722de-5636-437f-844e-c570483c2ea1) (`b25722de-5636-437f-844e-c570483c2ea1`, conversation `2767c66f-bbce-4fe6-ac24-29995efa3c8c`). Every claim below is grounded in that notebook’s sources. Where a source is silent, this note says so.

The local research notes in the notebook score examples. They are a build order for looks and state, and they record that several game videos were opened without a frame-by-frame read. The game lessons further down come from the video and article sources themselves, as NotebookLM cited them.

## Principles

1. **A control tells the player the current state, conveniently, efficiently, and unambiguously.** Golden Owl’s Persona 5 study states that as the foundation of game UI, before style.
2. **A button fires a command. A tab keeps a selection and shows that tab’s content.** Unity’s tabbed-menu manual describes tabbed menus as a way to organize content. The research notes treat selected as a stored index.
3. **Every tab has four looks: unselected, hovered, pressed, and selected.** That is the build order in the research notes.
4. **Hover never replaces the selected tab.** Godot draws `tab_hovered`, the hovered font color, and the hovered icon color so they do not apply to the selected tab. Unity can chain `:checked:hover` so the pointer look and the checked look exist together, and the checked state remains after the pointer leaves.
5. **The press look exists only while the control is pressed.** The research notes say to draw it only while the tab is pressed. Godot’s `button_pressed` is the background while the tab or close button is being pressed. Unity’s `:active` matches while the user interacts, and `:inactive` matches when that interaction stops. Neither engine page says the press look ends on pointer-up in those words.
6. **Selected stays after the pointer leaves, and it looks different from hover and from press.** Unity’s sample uses a darker `:checked` header fill. USS has no `:selected` pseudo-class; the tab tutorial uses `:checked`.
7. **On a gamepad, reuse the hover look as focus, and keep it distinct from the tab that stays selected.** That pairing is the research notes’ input rule. Godot draws `tab_focus` over the base style, and asks for a partly transparent style so the base style stays visible. Replacing focus with an empty style box breaks keyboard and controller navigation.
8. **A disabled tab looks inactive, ignores input, and drops out of “next available” navigation.** Godot’s disabled font defaults to `Color(0.875, 0.875, 0.875, 0.5)`. `select_next_available()` and `select_previous_available()` skip disabled tabs. Unity matches this with `:disabled`.
9. **When the selected index changes, move one shared indicator or animate the page content.** Unity draws `.unity-tab__header-underline`; the sample hides it. A viewer comment on the inventory video describes Pokémon Ruby and Sapphire flipping pockets with a rustling backpack. That is page-change motion, and the research notes do not treat it as a hover or press spec.
10. **Do not invent a duration or an easing for a tab indicator from these sources.** The research notes say no opened game or engine page in that study gives one. A separate button-feedback study suggested a press of about 100–160 ms with an ease-out. The notes mark that number as interface craft, not a measurement of a game tab.
11. **Style is secondary to use.** Golden Owl: “A game’s UI can be as narratively thematic as it wants, but that doesn’t matter at all if the player cannot use it. Above all else, a good UI is all about functionality and usability. Style is secondary.”
12. **Loud, kinetic chrome belongs where the player has time.** The same video says Persona 5 can afford chaotic menus because it is turn-based. Persona 5 Strikers keeps a related style in real-time combat, and the video calls that UI practically unusable because players cannot extract the information in time. It also describes Hades as keeping the bulk of its thematic UI in menus where time pressure is absent, and keeping combat UI to the side so the play space stays open. Guilty Gear Strive uses large callouts and briefly slows the game so the player can read them.
13. **The most common action should be the fastest one.** Design Doc’s inventory video uses that rule for Doom (2016): holding the weapon button opens a quickwheel and slows time; tapping it switches to the last weapon used. The same video uses Ocarina of Time’s Iron Boots as the slow path: pause, open inventory, open the equipment screen, equip the boots, and repeat that through the Water Temple.
14. **A click can carry the world in its sound.** The Hades UI video describes Sekiro’s menu clicks as taiko drum strikes, and page turns as an ink brush on paper, tying the interface to the setting while the navigation stays a single click.
15. **If diegetic form makes a control slow or illegible, use a non-diegetic control.** Anthony Stonehouse, following Fagerholt and Lorentzon, separates diegetic, meta, spatial, and non-diegetic UI. Metro 2033’s watch is diegetic and can frustrate through slow response, and that slowness is part of the mechanic. Non-diegetic elements are the fit when fiction and geometry would break consistency or legibility.

## States

| Look | What it means | What may change | What stays put |
| --- | --- | --- | --- |
| Unselected | Inactive tab at rest | Muted fill and type. Godot’s unselected font defaults to `Color(0.7, 0.7, 0.7, 1)`. Unity’s sample header is `rgb(229, 223, 223)`. | The label and the tab’s minimum width. |
| Hover | Pointer is over this tab, or gamepad focus is using this same third look | Font, icon tint, and a hover style. Godot hover font defaults to `Color(0.95, 0.95, 0.95, 1)`. | The stored selected index. Godot’s hover style does not apply to the selected tab, and it is drawn at least as wide as the unselected tab. |
| Pressed | The pointer or button is down on this control | `button_pressed` in Godot, `:active` in Unity. | Selection. The press look ends when the interaction stops. |
| Selected | This tab’s content is showing | A persistent header style. Unity’s sample checked fill is `rgb(173, 166, 166)`. Godot selected font defaults to `Color(0.95, 0.95, 0.95, 1)`. An underline or a content change can mark the index change. | The look remains after the pointer leaves. Color alone is a weak signal; pair it with an underline, an outline, an icon state, or a style box. |
| Focus | Keyboard or controller focus | A style drawn over the base style. | The base selected or unselected style, so use a partial overlay. |
| Disabled | The tab cannot be used | Dimmed type, disabled style, `:disabled`. | It is skipped by next and previous available selection. |

Godot also keeps a title and a tooltip per tab. If the title is truncated, the title is shown as the tooltip, so the label is still reachable. Icons use a max width, and the height follows the icon’s ratio.

## Motion, sound, and silence

These sources support three concrete numbers, and they are easy to misuse:

- **About 100–160 ms, ease-out, for a press.** Interface-craft reference recorded in the research notes. It is not a measured game-tab indicator.
- **`hover_switch_wait_msec = 500`.** Godot’s wait before a drag hovering another tab switches to it. It is not the duration of a hover highlight or a sliding underline.
- **Godot’s default colors** in the table above.

The notebook’s sources are silent on springs, overshoot, anticipation, squash, and reduced motion for buttons and tabs. The research notes forbid inventing an easing or a duration for a tab indicator from the pages that study opened.

What the sources do describe as motion and sound:

- One shared underline, or the page content itself, moves when the index changes.
- Persona 5’s menus are kinetic and uneven from screen to screen. The video treats that as tolerable in a turn-based game and as a failure under Strikers’ time pressure, because type and stats blend into the art and each menu sends the eye to a new place.
- Doom (2016) slows time while the quickwheel is open, and a tap skips the wheel.
- Sekiro’s menu uses taiko hits on navigation and a brush sound on page turns.

Engine manuals in the notebook do not specify click sounds. Godot’s TabBar does not ship a sliding underline or a panel crossfade; the designer authors that, or uses a TabContainer for the panels. TabBar draws the tabs. Closing a tab is a signal only: “Tabs are not removed automatically; this behavior needs to be coded manually.”

## Failure modes

- **Hover clears the selected look.** A hover rule that replaces the selected style makes the active tab look idle as soon as the pointer is on it. Chain `:checked:hover`, or follow Godot and keep hover styles off the selected tab.
- **Hover changes the tab.** Selection is a stored index. A drag may switch tabs after Godot’s 500 ms hover wait. Ordinary pointer hover does not.
- **The press look sticks, or it never appears.** Press is the down moment. Selected is what remains.
- **Focus is removed.** An empty focus style leaves keyboard and controller players without a current control.
- **Selection is only a hue change.** Add an underline, outline, icon, or distinct style box.
- **Motion or art hides the label.** Persona 5 integrates stats into the background. The video’s point is that players must still be able to read the control. Godot’s minimum hover width exists so the tab does not twitch or shrink under the pointer.
- **A frequent action is buried.** Ocarina of Time’s Iron Boots require a full inventory path for a repeated dungeon action. Doom’s last-weapon tap and Wind Waker HD’s more direct item and sailing controls are the video’s examples of shortening that path.
- **A diegetic control answers late.** Stonehouse cites Metro 2033’s watch: the delay can be a mechanic, and it can also frustrate. Use it on purpose.
- **The same visual language is copied into a faster game.** Persona 5’s menus and Strikers’ combat HUD are the notebook’s pair for that mistake.

## What the engines already expose

**Godot 4.7 TabBar.** `current_tab`, per-tab title, icon, tooltip, disabled, and hidden. Styles for unselected, hovered, selected, disabled, pressed, and focus. Signals include `tab_hovered`, `tab_clicked`, `tab_selected`, `tab_changed`, `tab_button_pressed`, and `tab_close_pressed`. Rearrange-by-drag, clip overflow into scroll buttons, and `scroll_to_selected`. The designer still builds panel content, close behavior, sound, and any indicator motion.

**Unity 6.2 UI Toolkit.** `TabView`, `Tab`, `.unity-tab__header`, `.unity-tab__header-underline`, reorderable tabs. Pseudo-classes used here: `:hover`, `:active`, `:inactive`, `:focus`, `:checked`, `:disabled`. The sample styles an unselected header and a `:checked` header, and hides the underline. The designer still authors hover, press, focus, the visible indicator, and any transition. The manual’s embedded GIF was not frame-inspected in the research notes, and that page does not name a hover look, a press look, or a duration.

## Sources

| Source | What it contributed |
| --- | --- |
| Research notes, “TRR notes: tab hover, press, selected, transition” (`43d93bcc-b448-40b3-b101-385cd5741796`) | Four looks, hover versus selected, gamepad focus, build order, the warning not to invent an easing, and the 100–160 ms press note. |
| [Godot 4.7 TabBar](https://docs.godotengine.org/en/stable/classes/class_tabbar.html) | State styles, the hover exclusion, minimum hover width, disabled color, 500 ms drag-hover switch, focus overlay, signals. |
| [Unity: Create a tabbed menu](https://docs.unity3d.com/6000.2/Documentation/Manual/UIE-create-tabbed-menu-for-runtime.html) | TabView sample, `:checked` fill, header underline hidden in the sample. |
| [Unity pseudo-classes](https://docs.unity3d.com/6000.2/Documentation/Manual/UIE-USS-Selectors-Pseudo-Classes.html) | `:hover`, `:active`, `:inactive`, `:focus`, `:checked`, chaining. |
| [A Study in Scarlet: Persona 5’s UI](https://www.youtube.com/watch?v=uhIZMrO3PdQ) | Usability over style, turn-based time as the condition for kinetic menus, Strikers as the failure, and the Hades and Guilty Gear comparisons. |
| [Why Hades Has One Hell Of A Good UI](https://www.youtube.com/watch?v=0HImdJLd94Y) | Sekiro menu drums and the ink-brush page turn. The research notes say this video’s chapters also cover Hades and Hollow Knight, and that the opened description does not specify tab hover, press, or a sliding indicator. |
| [Inventory UX Design](https://www.youtube.com/watch?v=5_3BUU9ZmNo) | Resident Evil 4’s case, Ocarina of Time’s Iron Boots, Wind Waker HD, Doom (2016)’s quickwheel and last-weapon tap. |
| [User interface design in video games](https://www.gamedeveloper.com/design/user-interface-design-in-video-games) | Diegetic, meta, spatial, and non-diegetic UI. Metro 2033’s slow diegetic watch. |

This file is a local note. The chat was not saved back into the notebook.
