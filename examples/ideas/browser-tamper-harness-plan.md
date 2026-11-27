# Browser Tamper Harness: Goal and Plan

Status: Draft
Owner: Sri
Signal matrix: [Browser Tamper Matrix – Collector Signals](https://claude.ai/artifact/LfMPs3HNuzQcMU5AadXHyx)

---

## 1. Goal

Build an internal tool that acts like a fraudster's browser. The tool changes browser APIs before the collector reads them. The collector then runs as usual and sends a real payload.

The tool answers 3 questions:

1. Which signals can a fraudster change without detection?
2. Which tamper methods do the anti-tamper checks find?
3. How does the risk score change for each tamper?

## 2. Principles

- **Change the browser, not the payload.** The tool must not write values into the payload. The collector must read every value from a real browser API.
- **Use plausible values only.** Every value must be one that a real device can produce. Example: `hardwareConcurrency` gets 4, 8 or 16, never `abc`.
- **Record ground truth.** Tag each session with the tampers that the tool applied, the tamper level and the profile.
- **Test consistency.** Fraudsters seldom fail on one value. They fail when related values do not agree. The tool must make both coherent profiles and incoherent profiles on purpose.
- **Use the same collector build as production.** Use the same features.js, the same bundle and the same payload hand-off.

## 3. Scope

### In scope

- Browser JS collector (web pages on desktop and mobile browsers).
- All signals in `features.js` with `collect: true`.
- The anti-tamper detectors in the `malware` and `navigator` groups.
- The payload hand-off through `payloadCallback`.
- Server-side scoring response for each test session.

### Out of scope (for now)

- Native iOS and Android SDK hooking (Frida, jailbreak, root). That is a separate test track.
- Signals with `collect: false` (for example, `webRTC`, `extendedFonts`, `cookie`). The matrix records these as gaps only.

## 4. Tamper levels

| Level | Method | Traces it leaves |
|---|---|---|
| L1 | JS override in the page (`defineProperty`, `Proxy`, prototype patch) | Wrong property descriptors, `toString` lies, getters on the instance |
| L2 | Browser extension at `document_start`, MAIN world | Same as L1, but earlier. Can miss iframes and Workers |
| L3 | CDP emulation (Puppeteer, Playwright) | Fewer JS traces. HTTP headers and JS values can disagree |
| L4 | Antidetect browser (patched Chromium) | Almost no JS traces. Only consistency checks find it |
| L5 | OS, VM, proxy or real device farm | Real values. Only behavior and graph signals find it |

## 5. Components

1. **Tamper engine.** A library of tamper modules. One module changes one surface (for example, timezone, WebGL renderer, navigator shape). Each module has a value domain that comes from real devices.
2. **Injection layers.** The same module can run at L1 (page script), L2 (extension) or L3 (CDP). This shows which level each detector finds.
3. **Profiles and personas.**
   - Coherent profile: all related values change together (UA, Client Hints, platform, fonts, WebGL).
   - Incoherent profile: one value changes, and the related values stay real.
   - Personas: "naive script", "extension user", "automation bot", "antidetect user", "fraud ring".
4. **Value corpus.** Real values from clean devices: UA strings, WebGL renderers and limits, font sets, screen sizes, audio values. The tamper engine takes values from this corpus only.
5. **Test runner.** Loads a test page with the production collector, applies a profile, runs the collection, and captures the payload and the risk response.
6. **Ground-truth store.** Saves each session: profile, modules, level, payload, detector outputs and risk score.
7. **Report.** For each matrix row, shows Detected (Yes, Partial, No), the detector that fired and the score change. The results update the "Detected?" column in the matrix.

## 6. Priority test cases

These come from the review of `features.js`.

| # | Test | What to find out |
|---|---|---|
| 1 | Call the collector entry method with the mobile flag on a normal web page | Does the web bundle contain the mobile path? Does the server reject a mobile-labelled payload from a web client integration? |
| 2 | Rewrite the `wdi1` keys in storage | `storageTamperingDetection` ignores the `wdi1` prefix. Does `wdi1Inconsistency` catch the change? |
| 3 | Timezone: fixed offset (L1) compared with full emulation (L3, L5) | A fixed offset should fail the summer and winter offset checks. Can only `eventIP` and language catch full emulation? |
| 4 | Navigator spoof by 3 methods: Proxy, instance `defineProperty`, `Navigator.prototype` patch | Which methods do `navObjectOrder`, `ownPropertiesOfNavigator` and `webdriverPropertyDescriptor` find? |
| 5 | Change, drop or replay the payload in `payloadCallback` | What does `signature` cover? Does the server check it? Is replay blocked? |
| 6 | Proxy user with a WebRTC leak | `webRTC` is off, so the real IP is not recorded. Measure the impact. |
| 7 | `apiIntegrity` and `scriptInjectionDetection` against an L2 extension | Does early injection pass? Does `suspectExtensions` find the tamper extension? |
| 8 | Feature timeouts | Delay APIs past their timeouts (geolocation 500 ms, permissions 500 ms, extensions 500 ms, enumerateDevices 1000 ms). Is a missing value a risk signal? |

## 7. Plan

### Phase 0: Baseline (1 week)

- Set up an isolated test environment with a test client ID and the production collector build.
- Collect clean payloads from 10 to 20 real devices and browsers.
- Build the first value corpus from these payloads.
- Record baseline risk scores.

**Output:** Baseline payload set, value corpus v1, test page.

### Phase 1: L1 and L2 MVP (2 to 3 weeks)

- Build the tamper engine and modules for the High rows in the matrix.
- Build an extension that runs modules at L1 (page) and L2 (`document_start`).
- Run priority tests 2, 4, 5 and 7.
- Save ground truth for each session.

**Output:** Tamper extension, first detection report, updated "Detected?" column.

### Phase 2: L3 and consistency (2 weeks)

- Add a CDP runner (Playwright) with timezone, locale, geolocation, UA and device-metrics overrides.
- Add coherent and incoherent profiles.
- Run priority tests 1, 3, 6 and 8.

**Output:** Profile library, consistency test results.

### Phase 3: L4 and L5 (2 to 3 weeks)

- Test with 1 or 2 antidetect browsers.
- Add residential proxies in other countries and OS clock changes.
- Make fraud-ring traffic: many sessions with one stable spoofed device, and one device with many spoofed identities.

**Output:** Results for advanced attacks, synthetic fraud-ring dataset.

### Phase 4: Regression in CI (1 to 2 weeks)

- Run a fixed tamper suite on each collector release.
- Fail the build when a detector that passed before stops working.
- Add a fuzz mode that changes surfaces at random to find blind spots.

**Output:** CI job, release gate.

## 8. Success measures

- Each High row in the matrix has a test result.
- Detection rate for each tamper level (L1 to L5).
- A list of signals that a fraudster can change without detection, ranked by risk.
- Score change for each tamper, compared with the baseline.
- No regression in detectors between releases.

## 9. Guardrails

- Use only internal test environments and test client IDs.
- Tag all test sessions so that they do not go into production training data or fraud-ring graphs.
- Keep the tamper extension and modules in a private repository. Do not publish them.

## 10. Open questions

1. Is the mobile entry path in the web bundle, or is it removed at build time?
2. What does `signature` cover, and where does the server check it?
3. Does the server compare `eventIP` geo with `timezone` and language today?
4. Which test client ID and environment can we use?
5. Do we want to turn on `webRTC` collection after the test results?
