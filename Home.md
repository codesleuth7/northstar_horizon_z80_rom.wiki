Welcome to the northstar_horizon_z80_rom wiki!

Here is a usage example:

```
F000
)>?
Boot Map Test Edit Fill Go Disp Loop Intel-hex

)>m
MMMMMMMM MMMMMMMM MMMMMMMM MMMMMMMM MMMMMMMM MMMMMMMM MMMMMMMM MM?-**MM


)>f
Start@0000
End@e7ff
Val:00

)>d
Start@1000
End@10ff

1000 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
1010 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
1020 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
1030 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
1040 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
1050 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
1060 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
1070 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
1080 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
1090 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
10A0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
10B0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
10C0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
10D0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
10E0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
10F0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
)>e
Start@1000
1000:00>a0
1001:00>b1
1002:00>c2
1003:00>d3
1004:00>e4
1005:00>f5
1006:00>
)>d
Start@1000
End@100f

1000 A0 B1 C2 D3 E4 F5 00 00 00 00 00 00 00 00 00 00
)>t
Start@1000
End@e7ff
PASS:01
PASS:02
PASS:03
PASS:04

)>
```
---------------------------------------------------------------
Comments:

Each command is a single letter, no enter needed, and no option for correction like backspace. Input is not case sensitive.

The Map and Test functions use a very simple write/read pattern test, this is not intended to be exhaustive.

The Test command will continue until aborted from any input from the console.

Any prompt for an address or value is expecting HEX input and will abort with any invalid character.

The Loop command is designed to write/read to a single address repeatedly to capture the event on a scope, exit by typing any char.

The display command will abort on any input from the console.

The Intel-HEX command waits for valid Intel-HEX lines input on the console. Each line includes the destination address and a checksum.

The HEX values are echoed without CR/LF, and any checksum error will print an ERR. This works best with some delay after each line. You can exit Intel-HEX using Ctrl-C.

Some early versions of the Intel 8251 serial IC had bugs that would glitch on volumes of rapid data. Adding delay between characters or replacing the 8251 chip with a newer version will fix this issue. I was seeing this when the Display memory command was used with a large block, and sometimes the carriage return was lost corrupting the output formatting.
