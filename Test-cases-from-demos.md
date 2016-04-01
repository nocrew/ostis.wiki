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
    $080424-08045                                  25 x nop
    $080456 : 23dc 00ff 8240                       move.l    (a4)+,$ff8240
    $08045c : 1281                                 move.b    d1,(a1)
    $08045e : 4e71                                 nop
    $080460 : 1280                                 move.b    d0,(a1)
    $080462-080508                                 84 x nop
    $08050a : 51ca ff14                            dbra      d2,$80420
