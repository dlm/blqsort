# blqsort

A branchless quicksort for Go, ported from
[blqsort](https://github.com/chkas/blqsort) by Christof Kaser. It is built for
**data whose comparisons are unpredictable**, i.e. random data. On large
random inputs it was about 2.4–2.9x faster than `slices.Sort` on amd64
(Intel) and 2.8–3.7x on arm64 (Apple M1 Pro), measured at v0.1.1; see
[Results](#results). It is ahead from 100 elements up, if the data is
actually fresh; see "Benchmarking small sorts" below.

```go
blqsort.Sort(xs)                                          // cmp.Ordered, like slices.Sort
blqsort.SortByKey(users, func(u User) int64 { return u.ID })
blqsort.SortLess(users, func(a, b User) bool { return a.ID < b.ID })
blqsort.SortFunc(users, cmpFn)                            // only fast with a branch-free cmpFn
```

None of the sorts are stable. They don't allocate. `Sort` orders NaNs first,
like `slices.Sort`, and `SortByKey` orders elements whose key is NaN first.

## Generated sorters for your own types

`SortByKey` and friends call your function for every comparison. For the
best speed on structs, generate a sorter specialized for your type and keys.
Add the generator to your module as a tool (Go 1.24 or later):

```bash
go get -tool github.com/dlm/blqsort/cmd/blqsortgen@v0.1.2
```

Then

```go
//go:generate go run github.com/dlm/blqsort/cmd/blqsortgen -type Person -by=-Age,Name.Last
```

writes a self-contained file (no dependency on this module) with
`func sortPersonByAgeDescLast(data []Person)`, sorting by `Age` descending,
then `Name.Last`. Multi-key comparisons are generated branch-free. Several
generated sorters can share a package. See `go doc
github.com/dlm/blqsort/cmd/blqsortgen` and `cmd/blqsortgen/example`. On
1M random records a generated sorter was about 1.7–4.4x faster than
`slices.SortFunc` with `cmp.Compare` (v0.1.1). The gain shrinks as records
grow, since blqsort moves elements more than pdqsort does: from 32 bytes up,
a pdqsort specialized the same way was faster.

## When to use it

Quicksort partitioning compares each element with a pivot. On random data
the outcome is a coin flip, so a branchy partition (as in `slices.Sort`'s
pdqsort) mispredicts about half the time. blqsort's partition never branches
on the comparison; it pays a fixed cost per element instead.

On data with regular structure (periodic values, interleaved or partly sorted
sequences) `slices.Sort` can be faster, sometimes by a lot: predictable
comparisons can help it, and it has fast paths for some patterns. blqsort
hands inputs made of a few long runs to `slices.Sort`, but not every
structured input is detected. Branching on the data is also why `SortFunc`
with a comparator built from `cmp.Compare` is slow: that comparator itself
branches on the data. Use `SortByKey`, which keeps the comparison branch-free, or `SortLess`
with a simple less function.

## Results

The measurements, the comparisons with other libraries (a radix sort,
sorty) and the raw output live in
[blqsort-experiments](https://github.com/dlm/blqsort-experiments), under
[results/v0.1.1](https://github.com/dlm/blqsort-experiments/tree/main/results/v0.1.1)
for the numbers above: single-threaded, on an Intel Core Ultra X7 358H
pinned to one performance core and an Apple M1 Pro, Go 1.26.

### Benchmarking small sorts

Benchmarks usually sort the same small input over and over. That changes the
gap between the sorters: `slices.Sort` gets much faster on a repeated input
than on fresh ones, while blqsort gains less, so with a repeated input the
two look about even up to around 1,000 elements. With fresh inputs blqsort
was ahead at every size measured. The likely cause is that the CPU's branch
predictor learns the repeated input, hiding the mispredictions blqsort
avoids. Above roughly 10K-30K elements, repeated and fresh inputs give the
same results. Go's own `sort` benchmarks repeat one input, as do most quick
benchmarks, so if you benchmark small sorts, use a fresh input each time.

The C original uses branchy code on arm64 because branchless was slower on
M1 there; in Go, the branchless version is clearly ahead of `slices.Sort` on
M1. A branchy blqsort was not measured.

## Correctness

Tested against `slices.Sort` on many distributions and sizes, value-based
ports of the stdlib's sort tests (Bentley-McIlroy matrix, McIlroy's
adversary, inconsistent comparators), exhaustive checks of the sorting and
median networks, the race detector and fuzzing. The port differs from the C
original where the tests found problems (duplicate handling in small
partitions, lopsided-split detection, pivot sampling); see comments in
`blqsort.go`.

## Layout

- `blqsort.go`: the algorithm implementation; everything named `*_gen.go` is
  generated from it by `go generate` (`go run ./gen`, pure Go).
- `cmd/blqsortgen`: the generator for specialized sorters, with an example
  package that is regenerated and tested along with everything else.
- `internal/codegen`, `gen/`: the code generation shared by the repository
  and `blqsortgen`; `go generate ./...` regenerates everything (pure Go).

The measurements and the comparisons with other libraries live in a
separate repository,
[blqsort-experiments](https://github.com/dlm/blqsort-experiments), which
depends on a released version of this module.

## Credits and license

Ported from [chkas/blqsort](https://github.com/chkas/blqsort) (MIT,
Christof Kaser); the sorting networks are generated from its header
(`gen/third_party/blqsort.h`).

MIT; see [LICENSE](LICENSE).
