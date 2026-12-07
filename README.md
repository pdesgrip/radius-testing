# How Radius Flights is tested

*Paul Desgrippes — December 2026*

Radius Flights is a consumer flight-search web app (FastAPI + vanilla JavaScript, hosted on Render), currently in private beta. Its search-and-ranking approach is confidential until launch and the source repository is private, so this note is about how the product is tested rather than what it does. It is about 5,500 lines of application code and 8,000 lines of tests: 383 backend tests and 140 browser tests, run locally before every change and on GitHub Actions on every push to main, on Python 3.13 and 3.14, with a separate job that proves the production install boots from a clean environment.

The count matters less than what the tests are for. Six examples, each with the reason it exists.

## 1. Time under test control: the supplier's rate limit

The flight-data supplier allowed ten search requests a minute for the whole app, and one user search fans out into several. The quota logic — a queue, burst slots, refusals with a countdown, a cooldown on HTTP 429 — had to be right, and tests that wait real seconds would be slow and flaky. So the quota takes its clock as a dependency, and the tests inject a fake one:

```python
class FakeClock:
    """Monotonic time under test control; ``sleep`` advances it and yields
    once so other tasks interleave like they would under a real loop."""
    def __init__(self, t=1000.0):
        self.t = t
    def now(self):
        return self.t
    async def sleep(self, s):
        self.t += s
        await asyncio.sleep(0)


def test_dispatch_past_the_deadline_refuses_without_waiting_or_reserving():
    """The token would arrive in 60 s; the deadline is 20 s away: the caller
    learns "60 s" immediately, nothing was waited for, and no slot was
    reserved — a later caller with time to spare still gets the next token."""
    q, clock = quota(limit=1)
    async def run():
        assert await take(q, ) is None
        t0 = clock.t
        assert await take(q, deadline=clock.t + 20) == QuotaExceeded(reset_at=t0 + 60.0)
        assert clock.t == t0                                     # no waiting
        assert await take(q, deadline=clock.t + 100) is None   # the slot was not burnt
        assert clock.t == t0 + 60.0
    asyncio.run(run())
```

A second clock variant only advances when the test says so, which lets a test hold a waiter in the queue while it cancels it or shrinks the window. The whole quota suite runs in well under a second.

## 2. The client that walks away

A browser aborts its request when the user starts a new search. If the server kept working on the abandoned one, it would spend a scarce quota token on an answer nobody wanted. The test drives the real application through the ASGI interface — middleware included — with a scripted disconnect, and asserts the consequence that matters: the provider was never called and the token is still there.

```python
def test_browser_abort_cancels_the_search_and_spends_no_token(monkeypatch):
    """The browser aborts the request while the search is waiting for a
    quota token. The disconnect must reach the search task: the fan-out is
    cancelled, nobody is left waiting on the key, the provider is never
    called, and the token the window gets at the reset is still there."""
    ...
    async def run():
        request = _asyncio.create_task(_asgi_post("/api/search", ONE_AIRPORT, disconnect))
        await _asyncio.sleep(0.1)                               # the search is waiting for its token
        assert _waiters.get(KEY, 0) == 1 and fp.calls == []
        disconnect.set()                                        # the browser went away
        await _asyncio.sleep(0.1)
        assert _waiters.get(KEY, 0) == 0, "the disconnect never reached the search"
        ...
    assert fp.calls == []                                       # never sent
    assert fp.search_quota.remaining == 1                       # the reset's token is untouched
```

A companion test checks the opposite case: when two identical searches share one in-flight request and one caller leaves, the other still gets its answer.

## 3. A real response as the acceptance test

Every fare used to be for one adult. Before building party pricing, I captured one real two-adult quote from the supplier and traced it through the existing code. It showed a latent pricing error: the bag-cost algorithm priced two travellers' bags at €80 where the supplier's own services said €160, because it never looked at which traveller a service belonged to. That captured quote became the acceptance test — it had to fail on the old code and pass on the new — alongside five hand-written fixtures for the cases the real quote didn't exercise (unequal allowances, a service spanning two passengers, missing ids, incomplete coverage, a problem too large to solve).

```python
def test_real_two_adult_offer_prices_a_bag_for_each_traveller():
    """THE acceptance case. Tickets 427.74 for two; nothing included; each
    traveller needs two directional €40 services -> 160.00 (the old cover
    said 80.00: one traveller's worth next to a ticket for two)."""
    f = offer_to_flight(data(TWO_ADULTS), "AMS", "ARN")
    assert f.price_eur == 427.74
    assert f.bag_included is False
    assert f.bag_fee_eur == 160.0
    assert f.passengers == 2
```

The three existing one-adult fixtures are required to produce exactly the values they produced before — the regression guard for the path that was already right.

## 4. The outbound contract, as literal strings

No test ever calls a live API; third-party responses are recorded, sanitised fixtures. That creates a blind spot: a typo in a URL constant would pass every test and fail only in production. So one test captures every outbound call the app makes to the map service and asserts the method and the exact destination as literal strings — deliberately not imported from the code under test — and, while it is there, that the API key travels in a header and never in a URL (where an HTTP client's error text would log it).

```python
    assert [(method, url) for method, url, _, _ in calls] == [
        ("GET", "https://api.heigit.org/pelias/v1/search"),                          # forward geocoding
        ("GET", "https://api.heigit.org/pelias/v1/reverse"),                         # reverse geocoding
        ("POST", "https://api.heigit.org/openrouteservice/v2/matrix/driving-car"),   # drive times (Matrix V2)
    ]
```

This test is the one that changed when the map provider moved to a new host — which is the point of it.

## 5. Races in the browser, made deterministic

The page can have several things in flight at once: a search, a slower earlier search, a "use my location" lookup, a debounced slider. The browser suite (Playwright, against the app in mock mode) holds requests at the network layer and releases them by hand, so a race that would be luck on a real network is reproduced every time:

```python
def hold_searches(page):
    """Hold every /api/search request; the test releases them by hand."""
    held = []
    page.route("**/api/search", lambda route: held.append(route))
    return held


def test_an_older_one_adult_response_never_overwrites_two_adult_results(app_page):
    """Ownership: a one-adult search is still on its way when a two-adult
    search starts and finishes. The old answer arriving afterwards changes
    nothing — cards, averages, footer and status stay two-adult."""
    held = hold_searches(app_page)
    app_page.click("#fParking")                                      # search A: one adult, held
    app_page.click("#adultsPlus"); app_page.click("#adultsApply")    # search B: two adults
    release(held[1])
    ...snapshot of the rendered page...
    release_late(held[0])                                            # the one-adult answer, late
    assert page_now == snapshot
```

The same harness covers a GPS answer arriving after the user pressed Forget, a destination lookup arriving after a reset, touch-target overlap on three phone widths, and a first visit that must send no request at all. When a test like this is added, I remove the fix on purpose to check that the test fails without it.

## 6. A secret can never reach a fixture

Fixtures are captured from live APIs by small scripts that read the key from a local `.env`, send at most two or three requests, and write only an allowlist of fields. The scripts refuse to write any body that contains the token, and the tests prove that refusal — including the case where the token appears inside a nested value:

```python
def test_the_script_refuses_to_write_a_body_carrying_the_token(capture):
    with pytest.raises(RuntimeError):
        capture.assert_no_token('{"data": {"note": "duffel_live_abc"}}', "duffel_live_abc")
    capture.assert_no_token('{"data": {}}', "duffel_live_abc")             # no raise
```

Opaque per-search identifiers are blanked at write time, and the test for that checks that nothing else in the fixture changed.

## How it runs

Both suites run from a git worktree outside the repository before every delivery, so the real `.env` cannot be reached; the conftests force mock mode and blank the provider keys. On every push to main, GitHub Actions runs the API suite and the browser suite on Python 3.13 and 3.14, and a third job builds a clean virtual environment from the production requirements alone, boots the app in production mode with dummy keys and checks `/healthz`. Each change ships with a `CHANGES.md` entry that records what was tested, on which Python, and what was deliberately not verified.

What this suite is not: it is not a count to be proud of. It is the set of things that have gone wrong, or that a reviewer argued could go wrong, each pinned so it cannot go wrong again unnoticed.
