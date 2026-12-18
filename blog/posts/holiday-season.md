---
title: 'Happy Holiday Season'
author: 'Pete Hampton'
author_link: 'https://github.com/pjhampton'
date: '2026-Dec-18'
show_post_footer: true
excerpt: >
  
---

Holiday season is here. Santa has a query 🎅

Run in your ClickHouse client for Christmas joy.

```sql
:) WITH
    number AS n,
    n % 5 + 2 * intDiv(n, 5) AS r,
    ['\x1b[91m', '\x1b[93m', '\x1b[96m', '\x1b[95m', '\x1b[94m'] AS colours
SELECT concat(
    repeat(' ', if(n >= 20, 9, 10 - r)),
    multiIf(
        n = 0,   '\x1b[93m★',
        n >= 20, '\x1b[33m|||',
        concat('\x1b[92m', arrayStringConcat(arrayMap(
            i -> if((i + 2 * n) % 5 = 0,
                concat(colours[1 + (n + intDiv(i, 5)) % 5], 'o\x1b[92m'),
                '*'
            ),
            range(2 * r + 1)
        )))
    ),
    '\x1b[0m'
)
FROM numbers(22)
ORDER BY n
FORMAT TSVRaw
```

