# Bug-fix plan: implicit state machines

Planning only. No code has been changed yet. Each task lists the problem, the planned fix, and how to confirm it worked.

Tasks are in dependency order. **Task 1 comes first**, because it causes the symptoms in tasks 2–4. Redo the checks for 2–4 after task 1 lands; some of them may turn out to need no further change.

The repo has no automated tests, so checks are manual in `npm run dev`. Also run `npm run type-check` and `npm run build` after each task.

> Note: `npm run lint` runs `oxlint --fix` and `eslint --fix`, which rewrite files. Run it on purpose, never as a quick check.

---

## Priority 1: root cause

### [x] 1. Cards are recreated on every rotation
- **Where:** `src/components/BodyComp.vue:136-139` (`:key="index"`), with `cycleItems` at `:108-121`
- **Problem:** cards are keyed by array position. After each rotation (every 199,999 ms), every slot except slot 0 holds a different component. Vue throws away the old card and builds the new one from scratch, so every component's startup code runs again: `onBeforeMount`, `fetch`, `useDevicesList`, and so on.
- **Plan:**
  - [x] Give every entry in `items` a stable `id`, such as a slug of the title. The leopard image entry needs one too.
  - [x] Change the key to `:key="item.id"`.
  - [x] Keep `--i: ${index}` driving the position on the circle, so cards still move.
  - [x] Check that the `.fade-move` transition now animates cards moving, instead of each slot fading out and back in. *(Cards started ~2 slots back because TransitionGroup's inline `transform` replaced the positioning `transform`, and the `-3` easing pulled them backward. Fixed by positioning with the CSS `translate` property and a forward-only overshoot easing. Measured: slot 9 → 10.09 → 10.)*
  - [x] Optional: replace the in-place `splice`/`unshift` mutation with a pure rotation, e.g. `items.value = [first, last, ...middle]`, so the rotation logic is readable.
- **Done when:** a `console.log` in `onMounted` of any card fires once on page load and never again across 2+ rotations. To test quickly, temporarily lower `interval`.

---

## Priority 2: problems caused by task 1

### [ ] 2. Visit counter goes up while the tab stays open
- **Where:** `src/components/Visits.vue:23-25`
- **Problem:** `onBeforeMount` adds a timestamp each time the card is created. Because of task 1, that happens once per rotation, about 18 extra "visits" an hour.
- **Plan:**
  - [ ] After task 1, confirm that one page load adds exactly one timestamp.
  - [ ] Decide what counts as a visit:
    - (a) every page load: no further change needed
    - (b) one per browser session: guard with a `sessionStorage` flag
  - [ ] Decide whether to remove the extra timestamps already saved in existing users' `localStorage`. Probably not worth it; record the decision either way.
- **Done when:** the count rises by one per reload and stays the same while the tab sits open.

### [ ] 3. IP lookup runs again on every rotation
- **Where:** `src/components/IPAddress.vue:30-40`
- **Problem:** creating the card again re-runs the `fetch("https://ipinfo.io/json")` call and resets the card to "Loading...".
- **Plan:**
  - [ ] After task 1, confirm the Network tab shows a single ipinfo request per page load.
- **Done when:** one request per page load. The rest of the IP card's problems are in task 5.

### [ ] 4. Devices card resets and may ask for access again
- **Where:** `src/components/Devices.vue:12-42`
- **Problem:** creating the card again resets `hasDeviceSnapshot` and calls `useDevicesList({ requestPermissions: true })` again. That can request media access, and so briefly open the camera or mic, on every rotation.
- **Plan:**
  - [ ] After task 1, confirm the camera/mic indicator does not flash on rotation and the device list doesn't flicker.
  - [ ] Write the four states down in a comment (or as one typed state value instead of two refs plus a timer):
    - not yet known
    - has devices
    - empty, waiting 500 ms to confirm
    - confirmed empty
  - [ ] Document that during the 500 ms wait the previous device list stays on screen on purpose.
- **Done when:** media access is requested at most once per page load, and the debounce is documented.

---

## Priority 3: missing or misread states

### [ ] 5. IP card has no "failed" state
- **Where:** `src/components/IPAddress.vue:22-40, 51, 58-61, 75`
- **Problem:**
  - The current state is stored in the data itself: `status: "Loading..."` means loading, and having `ip`/`postal` means loaded.
  - A network error is only logged, so the card says "Loading..." forever.
  - A rate-limited or error reply is still valid JSON. It replaces the placeholder and the card goes blank.
  - The icon is green whenever there's no `postal`, so loading and failure both look "safe".
  - The details menu lists `status: Loading...` as if it were real data.
- **Plan:**
  - [ ] Add an explicit state value: `'loading' | 'loaded' | 'error'`. Keep it separate from the data object.
  - [ ] Check `response.ok` and whether the reply has an `ip` field; treat anything else as `error`.
  - [ ] Show a clear message for each state, e.g. "Loading…" / the IP / "Couldn't look up IP".
  - [ ] Base the icon colour on the state. Decide what colour loading and error should use (neutral or grey, not green).
  - [ ] Show the details menu only when the state is `loaded`.
- **Done when:** with the network blocked in DevTools the card shows the error message, and with a working network it shows the IP. In both cases the icon colour matches the state.

### [ ] 6. Unsupported permissions show as "granted"
- **Where:** `src/components/Permissions.vue:81-92`, and the count at `:31-39`
- **Problem:**
  - `usePermission` returns `undefined` while the browser is still checking, or when the browser doesn't support that permission name.
  - The final `v-else` shows anything that isn't `prompt` or `denied` with the red **granted** style. Firefox and Safari don't support many of these names, so they show many false "granted" rows.
- **Plan:**
  - [ ] Handle `granted` explicitly, and add a fourth branch for `undefined`, labelled e.g. "unsupported / unknown" and styled neutral.
  - [ ] Count only real `granted` values (the regex already does this, but compare values directly instead of joining them into a string).
  - [ ] Decide whether the "more than a third granted" threshold should be measured against **supported** permissions only, not all 17.
  - [ ] Optional: tidy the colour classes, which are currently blue for prompt, green for denied and red for granted.
- **Done when:** in Firefox, unsupported permissions show as unknown, not granted, and the count matches what the browser actually reports.

---

## Priority 4: small fixes

### [ ] 7. A value of 0 is read as "not tracked yet"
- **Where:** `src/components/MousePosition.vue:18`, `src/components/WindowSize.vue:19`
- **Problem:** `y == 0` / `height == 0` stands in for "no reading yet". The mouse card goes back to green whenever the cursor touches the top edge of the page.
- **Plan:**
  - [ ] MousePosition: use a "has moved" flag. VueUse's `useMouse` exposes `sourceType`, which is `null` until the first event.
  - [ ] WindowSize: the height is never 0 in practice, so either remove the green branch or document it.
  - [ ] Remove the empty `<v-icon color="error" icon="" />` on line 17 of both files.
- **Done when:** the mouse icon turns red on first movement and stays red, even at y = 0.

### [ ] 8. Card number condition doesn't do what it looks like
- **Where:** the `{{ index || 0 > 0 ? ... }}` line in Devices, IPAddress, KeyStrokes, MousePosition, MousePressed, Permissions, UserAgent, Visits, WindowNavigator and WindowSize
- **Problem:** `index || 0 > 0` is evaluated as `index || (0 > 0)`. It happens to work today, but it doesn't say what it means.
- **Plan:**
  - [ ] Replace it with `index ? \`(${index})\` : ""`, or a shared helper.
- **Done when:** the numbers render exactly as before.

### [ ] 9. Visit list hides one entry and the gap marker is in the wrong place
- **Where:** `src/components/Visits.vue:60-66`
- **Problem:** rows show when `index < 4` or among the last 5. The "..." gap row is tied to `index === 5`, so index 4 is never shown, and with 6–9 visits the gap row appears even though nothing is hidden.
- **Plan:**
  - [ ] Show the first N and last M visits, with one gap row only when entries are actually hidden.
- **Done when:** lists of 1, 5, 9 and 30 visits each show every visit or exactly one correct gap row.

### [ ] 10. Key log keeps placeholder values in its data
- **Where:** `src/components/KeyStrokes.vue:12-20, 28`
- **Problem:** the empty starting value `""` and the `"..."` truncation marker are stored in the key buffer itself. "Idle" is detected with `join('') === ''`.
- **Plan:**
  - [ ] Start with an empty array, and track the truncation with a separate `truncated` boolean.
  - [ ] Show `...` from that boolean in the template; base the idle state on `length === 0`.
- **Done when:** the display looks the same as today, and the buffer holds only real keys.

---

## Out of scope (seen, not planned)
- Eye blink timer (`TheAllSeeingEye.vue:6-7`): a simple two-state timer that works correctly.
- Large commented-out blocks in `TheAllSeeingEye.vue` and `WindowNavigator.vue`.
- `deploy.sh`: runs straight through with no state to track.
