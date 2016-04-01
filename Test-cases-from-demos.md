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
***
here's the scanline from TNT Crew's "Death of the left border". Interestingly enough, while being seen as much more stable (although I got a bitplane shift when running it in Hatari just now!?), it doesn't stabilize the right border either.

    $0006da : 43f9 00ff 8260                       lea       $ff8260,a1
    $0006f2 : 41f9 00ff 820a                       lea       $ff820a,a0
    ...

    $000718 : 46fc 2700                            move      #$2700,sr
    $00071c : 7203                                 moveq     #3,d1
    $00071e : 4e71                                 nop
    $000720 : 51c9 fffc                            dbra      d1,$71e
    $000724 : 349b                                 move.w    (a3)+,(a2)
    $000726 : 12bc 0002                            move.b    #2,(a1)
    $00072a : 4e71                                 nop
    $00072c : 12bc 0000                            move.b    #0,(a1)
    $000730-00077e                                 40 x nop
    $000780 : 7c00                                 moveq     #0,d6
    $000782 : 1c1d                                 move.b    (a5)+,d6
    $000784 : e74e                                 lsl.w     #3,d6
    $000786 : 49fb 685a                            lea       $7e2(pc,d6.l),a4
    $00078a : 281c                                 move.l    (a4)+,d4
    $00078c : 3a14                                 move.w    (a4),d5
    $00078e : 09ce 0000                            movep.l   d4,0(a6)
    $000792 : 0b8e 0000                            movep.w   d5,0(a6)
    $000796 : 7201                                 moveq     #1,d1
    $000798 : 4e71                                 nop
    $00079a : 51c9 fffc                            dbra      d1,$798
    $00079e-0007b0                                 10 x nop
    $0007b2 : 10bc 0000                            move.b    #0,(a0)
    $0007b6 : 10bc 0002                            move.b    #2,(a0)
    $0007ba : 51c8 ff5c                            dbra      d0,$718
