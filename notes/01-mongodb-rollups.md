# From 208 MB to 24 KB: rolling up ICU sensor data inside MongoDB

Each bedside cart in our ICU study records the room's light and sound about once a second. The clinician dashboard shows those readings as a chart. The first backend fetched every reading in the window and averaged them in Python. For the full 114-day span, that meant a **208 MB** response to draw a few hundred points.

The [data service](https://github.com/subhashnerella/i2cu-data-service) now returns the same chart in **24 KB**. The numbers are identical: the same sample counts, means and peaks. This note explains how.

## Let the database do the averaging

MongoDB 5 added `$dateTrunc`, which rounds a timestamp down to a bin of any width. With it, the whole roll-up is one aggregation, and only the binned results cross the network:

```python
pipeline = [
    {"$match": {"timestamp": {"$type": "date", "$gte": start, "$lte": end}}},
    {"$group": {
        "_id": {
            "cart": "$icu_cart_id",
            "bin": {"$dateTrunc": {"date": "$timestamp", "unit": "minute", "binSize": bin_minutes}},
        },
        "samples": {"$sum": 1},
        "light_lux": {"$avg": "$light_lux"},
        "noise_db": {"$avg": "$noise_db"},
        "light_lux_max": {"$max": "$light_lux"},
        "noise_db_max": {"$max": "$noise_db"},
    }},
    {"$sort": {"_id.bin": 1, "_id.cart": 1}},
]
```

On 357,505 readings this takes about **457 ms** on the hospital server.

## Pick the bin width from the window

A chart can usefully draw a couple of thousand points; sending more costs bandwidth and shows nothing extra. So the bin width is chosen per request, not fixed. It is the finest width from a fixed ladder that keeps the response under a point budget:

```python
BIN_LADDER = (1, 5, 15, 30, 60, 120, 240, 360, 720, 1440)  # minutes

def choose_bin_minutes(window, *, max_points, series=1, ladder=BIN_LADDER):
    minutes = max(window.total_seconds() / 60.0, 1.0)
    budget = max_points / series          # carts share the budget
    for width in ladder:
        if minutes / width <= budget:
            return width
    return ladder[-1]                      # too coarse beats too large
```

Every width in the ladder divides an hour or is a whole number of hours, so bin edges line up with the clock and the x-axis reads naturally. A day of data comes back in 1-minute bins; the whole study comes back in 4-hour bins. The function is pure and is tested without a database.

## Measure "the last 24 hours" from the newest reading

These are archived recordings. If "last 24 hours" meant the 24 hours before now, a cart that stopped recording last week would show an empty chart, which looks like a broken dashboard rather than old data. So the window is measured back from the newest reading in the collection.

## When to precompute instead

Pain is different. Pain scores come from roughly a million video frames, each with 18 facial action-unit probabilities. That is too much to aggregate on every page load, so a background worker builds 4-hour pain bins incrementally and the endpoint only reads them. To make that safe, bins older than 48 hours are **sealed**: the worker may add a missing sealed bin but never changes an existing one. Raw frames can therefore be purged once their bins are sealed, without changing history. Tests pin this rule, because a regression there would silently destroy pain history.

The rule I ended up with: **aggregate per request until it is measurably too slow, then precompute, and make precomputed results immutable**. Precomputing the environmental data would have added a worker, a collection and a staleness window, all to save half a second.
