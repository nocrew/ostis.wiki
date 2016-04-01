These are all by @troed.

***

While researching for my optimized fullscreen scanline the big
difference between the naïve version;

    0: HI
    8: 50Hz
    16: LO
    376: 60Hz

... and the version that is (with wakestate-dependent modification) in Closure:

    0: HI
    8: MED
    16: LO
    24: 50Hz
    376: 60Hz

... is that the naïve version (while GLUE statemachine compliant) displays "bands" (every other 16 pixels black) in some wakestates or "sub-wakestates"

***
Here's the full scanline as ripped from the Omega demo, from a clean part of the screen where the only code run changes background raster color:

    $080176 : 41f9 00ff 820a                       lea       $ff820a,a0
    $08017c : 43f9 00ff 8260                       lea       $ff8260,a1
    $0801ac : 7000                                 moveq     #0,d0
    $0801ae : 123c 00fe                            move.b    #$fe,d1
    ...

    $08041c : 343c 001b                            move.w    #$1b,d2
    $080420 : 1080                                 move.b    d0,(a0)
    $080422 : 1081                                 move.b    d1,(a0)
    $080424 : 4e71                                 nop
    $080426 : 4e71                                 nop
    $080428 : 4e71                                 nop
    $08042a : 4e71                                 nop
    $08042c : 4e71                                 nop
    $08042e : 4e71                                 nop
    $080430 : 4e71                                 nop
    $080432 : 4e71                                 nop
    $080434 : 4e71                                 nop
    $080436 : 4e71                                 nop
    $080438 : 4e71                                 nop
    $08043a : 4e71                                 nop
    $08043c : 4e71                                 nop
    $08043e : 4e71                                 nop
    $080440 : 4e71                                 nop
    $080442 : 4e71                                 nop
    $080444 : 4e71                                 nop
    $080446 : 4e71                                 nop
    $080448 : 4e71                                 nop
    $08044a : 4e71                                 nop
    $08044c : 4e71                                 nop
    $08044e : 4e71                                 nop
    $080450 : 4e71                                 nop
    $080452 : 4e71                                 nop
    $080454 : 4e71                                 nop
    $080456 : 23dc 00ff 8240                       move.l    (a4)+,$ff8240
    $08045c : 1281                                 move.b    d1,(a1)
    $08045e : 4e71                                 nop
    $080460 : 1280                                 move.b    d0,(a1)
    $080462 : 4e71                                 nop
    $080464 : 4e71                                 nop
    $080466 : 4e71                                 nop
    $080468 : 4e71                                 nop
    $08046a : 4e71                                 nop
    $08046c : 4e71                                 nop
    $08046e : 4e71                                 nop
    $080470 : 4e71                                 nop
    $080472 : 4e71                                 nop
    $080474 : 4e71                                 nop
    $080476 : 4e71                                 nop
    $080478 : 4e71                                 nop
    $08047a : 4e71                                 nop
    $08047c : 4e71                                 nop
    $08047e : 4e71                                 nop
    $080480 : 4e71                                 nop
    $080482 : 4e71                                 nop
    $080484 : 4e71                                 nop
    $080486 : 4e71                                 nop
    $080488 : 4e71                                 nop
    $08048a : 4e71                                 nop
    $08048c : 4e71                                 nop
    $08048e : 4e71                                 nop
    $080490 : 4e71                                 nop
    $080492 : 4e71                                 nop
    $080494 : 4e71                                 nop
    $080496 : 4e71                                 nop
    $080498 : 4e71                                 nop
    $08049a : 4e71                                 nop
    $08049c : 4e71                                 nop
    $08049e : 4e71                                 nop
    $0804a0 : 4e71                                 nop
    $0804a2 : 4e71                                 nop
    $0804a4 : 4e71                                 nop
    $0804a6 : 4e71                                 nop
    $0804a8 : 4e71                                 nop
    $0804aa : 4e71                                 nop
    $0804ac : 4e71                                 nop
    $0804ae : 4e71                                 nop
    $0804b0 : 4e71                                 nop
    $0804b2 : 4e71                                 nop
    $0804b4 : 4e71                                 nop
    $0804b6 : 4e71                                 nop
    $0804b8 : 4e71                                 nop
    $0804ba : 4e71                                 nop
    $0804bc : 4e71                                 nop
    $0804be : 4e71                                 nop
    $0804c0 : 4e71                                 nop
    $0804c2 : 4e71                                 nop
    $0804c4 : 4e71                                 nop
    $0804c6 : 4e71                                 nop
    $0804c8 : 4e71                                 nop
    $0804ca : 4e71                                 nop
    $0804cc : 4e71                                 nop
    $0804ce : 4e71                                 nop
    $0804d0 : 4e71                                 nop
    $0804d2 : 4e71                                 nop
    $0804d4 : 4e71                                 nop
    $0804d6 : 4e71                                 nop
    $0804d8 : 4e71                                 nop
    $0804da : 4e71                                 nop
    $0804dc : 4e71                                 nop
    $0804de : 4e71                                 nop
    $0804e0 : 4e71                                 nop
    $0804e2 : 4e71                                 nop
    $0804e4 : 4e71                                 nop
    $0804e6 : 4e71                                 nop
    $0804e8 : 4e71                                 nop
    $0804ea : 4e71                                 nop
    $0804ec : 4e71                                 nop
    $0804ee : 4e71                                 nop
    $0804f0 : 4e71                                 nop
    $0804f2 : 4e71                                 nop
    $0804f4 : 4e71                                 nop
    $0804f6 : 4e71                                 nop
    $0804f8 : 4e71                                 nop
    $0804fa : 4e71                                 nop
    $0804fc : 4e71                                 nop
    $0804fe : 4e71                                 nop
    $080500 : 4e71                                 nop
    $080502 : 4e71                                 nop
    $080504 : 4e71                                 nop
    $080506 : 4e71                                 nop
    $080508 : 4e71                                 nop
    $08050a : 51ca ff14                            dbra      d2,$80420
