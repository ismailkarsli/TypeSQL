---
"@typesql/effect": major
---

`@typesql/effect` now needs `effect` 4.2.0 or later, and `@effect/sql-pg` 4.2.0 or later on PostgreSQL. Parameters go to the driver as they are: it reads a string array as the type PostgreSQL expects, such as `uuid[]`, and binds an `interval` it read.
