## 1.x.x→2.x.x migration

In 2.x.x, tests are run in parallel by default. If your tests don't care what order they're run in, you don't need to do anything.

If you want your tests to continue to run in series, run `txm` with `--series`.