Due to floating point precision issues, the replay time can sometimes be 0.01s smaller than what it should be, depending on the renderer.

<img width="392" height="352" alt="image" src="https://github.com/user-attachments/assets/466aac7b-cca7-4ec6-86e9-4df5dd14e937" />

# Findings

1. The correct time is recorded in the replay file header, and is visible [Dat Info](https://domsleee.github.io/SS-Dat-Info/) under "Time" (for explanation, see [timing data explanation](https://github.com/domsleee/SS-Dat-Info/wiki/Dat%E2%80%90Info-design-notes#timing-data-explanation-fm-5435).
2. The DirectX time is either correct or 0.01s smaller than the correct time.
3. The OpenGL time is either correct or 0.01s smaller than the correct time.
4. The OpenGL time is always less than or equal to the DirectX time.
5. Changing the data in the replay header will impact the final time shown in game.
   * E.g. for Dom 1.22.91, editing 0x24 to `1111` will make it stop at 39.15:
[AM Dom 1.22.91 39.15.zip](https://github.com/user-attachments/files/22363360/AM.Dom.1.22.91.39.15.zip)

## Examples

| Replay                     | Correct time in dat file | DirectX6 / DirectX7 | OpenGL / Software2 |
| -------------------------- | ------------------------ | ------------------- | ------------------ |
| [VE 1.21.58 Dom][ve-dom]   | 1:21.59                  | 1:21.**58**         | 1:21.**58**        |
| [AM 1.22.91 Dom][am-dom]   | 1:22.91                  | 1:22.91             | 1:22.**90**        |
| [VM 1.08.00 Jupp][vm-jupp] | 1:08.00                  | 1:08.00             | 1:08.00            |

[ve-dom]: https://github.com/user-attachments/files/22362057/VE.1.21.58.Dom.zip
[am-dom]: https://github.com/user-attachments/files/22362074/AM.1.22.91.Dom.zip
[vm-jupp]: https://github.com/user-attachments/files/22362196/VM.1.08.00.Jupp.zip

# Explanation

## The FPU precision is different for DirectX versus OpenGL

* FPU control word is `0x007F` used by DirectX6 and DirectX7
* FPU control word is `0x027F` used by and OpenGL and Software2


The control word can be retrieved like this:
```cpp
unsigned short control_word;
__asm {
	fnstcw control_word
}
```

Looking at 8.1.4.2. in [x87.pdf](http://www.infophysics.net/x87.pdf), bits 8-9 are different in OpenGL, and mean that OpenGL uses double precision, whereas DirectX uses single precision for the FPU:

<img width="525" height="289" alt="image" src="https://github.com/user-attachments/assets/4abd6bd2-bc0f-4c66-8ef3-c2bf2e862bba" />

<img width="518" height="125" alt="image" src="https://github.com/user-attachments/assets/9afb9309-dc18-4168-bacf-d4849d4d2c0a" />

```
DX6: 0x007F
0000 0000 0111 1111

OGL: 0x027F
0000 0010 0111 1111
       ^^
```

## What does this impact?
My findings:
* Object locations are slightly different
* The replay timer at the end is different, although it is a bug
* Physics is maybe different, haven't fully checked

For example, holding <kbd>&uarr;</kbd><kbd>&rarr;</kbd> at the start of Village Medium has a different outcome in OpenGL and DirectX, because the location of the fence is slightly different, and possibly the location of the player start is different.

In terms of replay time, it only causes a 0.01s discrepancy sometimes due to errors in the implementation.

## Minimal reproduction

This is what the game is doing:
```assembly
fld orig_value            ; load number ticks into FPU. E.g. 1:22.91 is 82.91 (as a 4-bit float EB D1 A5 42)
fmul mult                 ; mul FPU by mul, which is 100.00 (this step is impacted by the precision control!)
call _ftol                ; FTOL truncates the value in the FPU and stores it in EAX (note: not impacted by precision control)
mov result_53bit_ogl, eax ; Value is in EAX
```

I have made a program that can be used to find the differences: [replayOneMS.zip](https://github.com/user-attachments/files/22362899/replayOneMS.zip):

```
Enter ticks (whole number): 8159
Original float value: 81.589996337890625, hex: 0x42A32E14
Original ticks        : 8159
24-bit precision (DX6): 8158
53-bit precision (OGL): 8158

Enter ticks (whole number): 8291
Original float value: 82.909996032714844, hex: 0x42A5D1EB
Original ticks        : 8291
24-bit precision (DX6): 8291
53-bit precision (OGL): 8290

Enter ticks (whole number): 6800
Original float value: 68.000000000000000, hex: 0x42880000
Original ticks        : 6800
24-bit precision (DX6): 6800
53-bit precision (OGL): 6800
```

Looking at all possible times between 0.00 and 3:00.00:
```
All correct          : 4586 / 18000 (25.48%)
DX correct, OGL wrong: 9230 / 18000 (51.27%)
DX wrong, OGL wrong  : 4185 / 18000 (23.25%)
```