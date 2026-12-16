# vajaw examples

Worked examples for vajaw: each one shows a small input with a list indent problem and the exact report it produces.

## Example 1

```
$ vajaw sample1.txt
vajaw: file 1: warn (list indent)
```

Exit status: 1.

## Example 2

```
$ vajaw sample2.txt
vajaw: file 2: ok (list indent)
```

Exit status: 0.

## Example 3

```
$ vajaw sample3.txt
vajaw: file 3: fix (list indent)
```

Exit status: 1.

