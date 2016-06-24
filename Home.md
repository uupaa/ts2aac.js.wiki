## Usage

```sh
$ node ts2aac.js [--help] [--verbose] input output
```


## Examples

```sh
$ node ts2aac.js --help
```

```sh
$ node ts2aac.js ts2aac.js/test/assets/a0001.ts ts2aac.js/test/assets/a0001.aac
```

```sh
$ node ts2aac.js --verbose ts2aac.js/test/assets/a0001.ts ts2aac.js/test/assets/x0001.aac

> ADDR    0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
> ------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- ---- ASCII ----- --- RULE ----
> 000000 00 00 01 c0 02 4c 84 80 05 21 03 55 9e 21 ff f1 .....L...!.U.!..
> 000010 50 40 18 3f fc 01 24 34 28 6c 5b 0c c9 88 88 10 P@.?..$4(l[.....
> 000020 af ac 2b 7e f3 cf 4f d0 fa c7 5c aa ee e2 5d 25 ..+~..O...\...]%
> 000030 25 1d 8e d7 96 2b 80 d7 2a e7 f7 c9 ee 74 24 ff %....+..*....t$.
> 000040 39 3d 7c d4 8a 8b 90 bf 3d ff a9 81 20 13 c2 86 9=|.....=... ...
> 000050 a7 e9 b6 04 63 66 3f 6d e1 99 80 2e 58 fe 07 cb ....cf?m....X...
> 000060 cb 54 14 82 6b 2f 70 f2 d2 89 b5 54 61 0c fd 7b .T..k/p....Ta..{
> 000070 25 c4 b4 2e 64 8c a0 6e f5 21 c5 28 42 86 6a 09 %...d..n.!.(B.j.
> 000080 b8 a4 13 40 05 26 09 68 13 80 52 07 85 75 54 61 ...@.&.h..R..uTa
> 000090 22 11 47 eb 25 58 28 8d 56 bf b9 ad 74 28 b9 37 ".G.%X(.V...t(.7
> 0000a0 a2 64 e8 8b 77 c4 c0 2a c5 d2 31 d7 bd 6a 76 c5 .d..w..*..1..jv.
> 0000b0 2b 8f 46 1c 19 34 62 e3 6a 6a 74 66 85 86 3d cb +.F..4b.jjtf..=.
> 0000c0 0b 18 47 75 57 a3 ee 06 13 cb 16 82 65 58 0e ff ..GuW.......eX..
> 0000d0 f1 50 40 17 bf fc 01 1a 34 28 68 4b 14 c5 46 8a .P@.....4(hK..F.
> 0000e0 00 a6 07 8e 67 d5 f7 ef 1f 18 eb c2 5b 89 21 02 ....g.......[.!.
> 0000f0 90 66 5d 34 6f 72 4e a5 14 05 78 f3 3f 37 cd 43 .f]4orN...x.?7.C
> 000100 2b 4e 17 91 52 63 5e e9 ff 07 12 41 48 74 b9 b6 +N..Rc^....AHt..
> 000110 fe 18 06 38 4d 6e f4 4c 80 01 2d 4f eb 3c 14 b5 ...8Mn.L..-O.<..
> 000120 00 02 bd 13 68 45 db 0b 63 d5 f4 c6 2e af 6d 11 ....hE..c.....m.
> 000130 51 3d fe ef f1 2e ac 44 89 ca 7d f8 c6 f0 2e 2c Q=.....D..}....,
> 000140 65 fc 28 b1 7c 33 ae 2a b8 42 4d fc 99 73 17 e1 e.(.|3.*.BM..s..
> 000150 c4 e9 f0 de dc 25 1e a8 3e 2a a1 a6 b4 ad 81 74 .....%..>*.....t
> 000160 32 98 3c 12 f8 8d 17 60 75 6c 8b 98 29 7c 28 07 2.<....`ul..)|(.
> 000170 40 e4 6c 32 a1 01 09 fc 96 2b 94 ff 53 93 d4 63 @.l2.....+..S..c
> 000180 70 3b b0 02 a3 38 64 12 ed f2 cb e0 ff f1 50 40 p;...8d.......P@
> 000190 18 df fc 01 1c 34 28 72 ab 0c bd 14 21 35 b4 7d .....4(r....!5.}
> 0001a0 a9 ed e5 fd 4f bd 4e 39 9b 9a bb 48 00 e4 79 ae ....O.N9...H..y.
> 0001b0 6b 54 35 90 a5 c3 0c 19 ee 2f e0 7f 84 d0 24 67 kT5....../....$g
> 0001c0 57 a6 00 c5 ca 6b c0 2c 9e 8b 07 17 f4 0a 85 24 W....k.,.......$
> 0001d0 c1 9e 7a 7f a7 f5 a6 6a 41 0b 4b 77 f1 5e 02 19 ..z....jA.Kw.^..
> 0001e0 c0 24 9c e2 bd bb ac 8b 98 8a c1 39 53 bd e9 0b .$.........9S...
> 0001f0 65 33 70 43 0b ad 0e b7 1c ef 64 5c d3 2c e2 39 e3pC......d\.,.9
> 000200 66 36 9d 4d 7b 54 60 c0 d9 e2 d8 db e5 e6 26 b7 f6.M{T`.......&.
> 000210 cb df 65 ee 29 04 5b 52 ce 2b d3 10 6e 20 aa 57 ..e.).[R.+..n .W
> 000220 45 a8 e1 36 4b a0 a0 5c 24 25 38 07 e7 8c 49 78 E..6K..\$%8...Ix
> 000230 0f 31 a1 19 18 e4 c5 f8 d7 3a 0a 1c 5d ad 49 ab .1.......:..].I.
> 000240 b1 19 84 7b 18 f6 50 d1 c2 33 a5 2e 9f b5 99 60 ...{..P..3.....`
> 000250 03 07                                           ..
> AudioStream payload: 580 bytes
```

