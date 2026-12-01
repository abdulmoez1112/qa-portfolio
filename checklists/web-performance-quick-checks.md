# Web performance quick checks for QA

Reference notes on fast, manual performance checks a QA can run without a
dedicated performance environment. This is a reference document, not a
record of a test run.

## What "fast enough" means

Common budgets worth checking against (from Google's Web Vitals guidance):

- LCP (largest content paint): good under 2.5 s, poor over 4 s.
- INP (response to input): good under 200 ms, poor over 500 ms.
- CLS (layout shift): good under 0.1.
- A simple end-to-end rule of thumb: a primary page or action that takes
  more than ~3 s feels broken to most users.

## Manual checks anyone can run

1. **Cold load vs warm load.** Open the page in a fresh private window
   (cold), then reload (warm). A warm load that is still slow points at
   heavy rendering or slow APIs, not caching.
2. **Stopwatch the critical path.** Time login, search, add to cart, and
   checkout submit. Anything over ~3 s deserves a ticket with the number
   attached.
3. **Compare users or roles.** If one account type is consistently slower
   (like saucedemo's performance_glitch_user), that is a finding: measure
   both sides back to back on the same machine and network.
4. **Throttle the network.** Dev tools lets you simulate Slow 3G. A page
   that is fine on office Wi-Fi but unusable on Slow 3G is a real finding
   for mobile users.
5. **Count requests and weight.** Dev tools Network tab shows request count
   and total transferred. Hundreds of requests or multi-MB pages for a
   simple screen are worth reporting.
6. **Watch for layout shift.** While the page loads, do buttons or images
   jump as late content arrives? Note anything that moves under the cursor.
7. **Check spinners and skeletons.** A slow action with no loading
   indicator feels broken even at 2 s. Note missing feedback separately
   from the timing itself.

## Making the report useful

- Always attach numbers: action, measured time, device, network, user role,
  and how many runs. "Feels slow" tickets get ignored; "checkout submit
  7.2 s average of 3 runs on 4G throttle" gets fixed.
- Say what budget was missed, not just the number.
- Separate functional failure from slowness. If it eventually works, say so.
- One slow page is a page problem; every page slow points at shared
  infrastructure. Say which pattern you saw.

## What QA should not do alone

- Deep profiling (flame charts, server traces, database query plans) belongs
  with developers or a performance engineer. QA's job is to detect,
  measure, and isolate (which page, which user, which network), then hand
  over reproducible numbers.
- Never run load tests (many parallel requests) against a site you do not
  own or without written permission; that is an attack, not a test.
