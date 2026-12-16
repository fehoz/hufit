# hufit examples

Worked examples for hufit: each one shows a small input with a stash audit problem and the exact report it produces.

## Example 1

```
$ hufit sample1.txt
hufit: ref 1: fix (stash audit)
```

Exit status: 1.

## Example 2

```
$ hufit sample2.txt
hufit: ref 2: warn (stash audit)
```

Exit status: 1.

## Example 3

```
$ hufit sample3.txt
hufit: ref 3: ok (stash audit)
```

Exit status: 0.

