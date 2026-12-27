## Update to work with ponyc 0.79.0

ponyc 0.79.0 no longer allows `ZipIterator[A, B].next()` in `semver/utils` to return `(A, B)`. It now returns `(A!, B)`, which is the same type unless `A` is an `iso` or a `trn`.

