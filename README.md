# Byte Golf: reverse every line in Node 22

[![make.fun competition](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9.svg)](https://make.fun/c/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9/clealove4396/makefun-byte-golf-reverse/rank.svg)](https://make.fun/c/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9/clealove4396/makefun-byte-golf-reverse/reward.svg)](https://make.fun/c/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9)

Competition: https://make.fun/c/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9

`main.ts` is 116 bytes. It reads all of stdin as UTF-8, reverses each
line by Unicode code point (spread iteration, so astral characters stay
intact), and writes the lines joined by `\n`. A single trailing `\n`
does not start a new empty line and is not reproduced; a final partial
line is still reversed and written. Empty input produces empty output.

Run with Node 22:

```sh
node main.ts < input.txt
```

Standard library only, no network.
