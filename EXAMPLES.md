# qadas examples

Worked examples for qadas: each one shows a small input with a trailing delim problem and the exact report it produces.

## Example 1

```
$ qadas sample1.txt
qadas: row 1: ok (trailing delim)
```

Exit status: 0.

## Example 2

```
$ qadas sample2.txt
qadas: row 2: fix (trailing delim)
```

Exit status: 1.

## Example 3

```
$ qadas sample3.txt
qadas: row 3: warn (trailing delim)
```

Exit status: 1.

