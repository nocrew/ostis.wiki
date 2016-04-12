Sync lock:

    lea $FFFF8209.w,a0
    moveq #32,d0
    wscreen:
    tst.b (a0)
    beq.s wscreen
    sub.b (a0),d0
    lsl d0,d0

http://www.atari-forum.com/viewtopic.php?f=16&t=24855&start=75#p233428

***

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
***
Since neither TNT Crew nor Omega stabilized their scanlines - who did?  Swedish New Year demo 1 (89-01-01) includes the "TV snow" screen by TCB (left/right/top)

    $00dda0 : 43f9 00ff 8260                       lea       $ff8260,a1
    $00ddb8 : 7602                                 moveq     #2,d3
    $00ddba : 7800                                 moveq     #0,d4
    $00de32 : 41f9 00ff 820a                       lea       $ff820a,a0
    ...

    $00de3c : 4e71                                 nop
    $00de3e : 1283                                 move.b    d3,(a1)
    $00de40 : 1284                                 move.b    d4,(a1)
    $00de42 : 720c                                 moveq     #$c,d1
    $00de44 : 4e71                                 nop
    $00de46 : 51c9 fffc                            dbra      d1,$de44
    $00de4a : 4e71                                 nop
    $00de4c : 4bfa 044e                            lea       $e29c(pc),a5
    $00de50 : 7a00                                 moveq     #0,d5
    $00de52 : 1a1c                                 move.b    (a4)+,d5
    $00de54 : e74d                                 lsl.w     #3,d5
    $00de56 : 2c35 5000                            move.l    (a5,d5.w),d6
    $00de5a : 3a35 5004                            move.w    4(a5,d5.w),d5
    $00de5e : 4bf8 8800                            lea       $ffff8800.w,a5
    $00de62 : 0dcd 0000                            movep.l   d6,0(a5)
    $00de66 : 0b8d 0000                            movep.w   d5,0(a5)
    $00de6a : 4e71                                 nop
    $00de6c : 4e71                                 nop
    $00de6e : 4e71                                 nop
    $00de70 : 1084                                 move.b    d4,(a0)
    $00de72 : 1083                                 move.b    d3,(a0)
    $00de74-00de8c                                 39 x nop
    $00de8e : 1283                                 move.b    d3,(a1)
    $00de90 : 4e71                                 nop
    $00de92 : 1284                                 move.b    d4,(a1)
    $00de94-00dea4                                 9 x nop
    $00dea6 : 51c8 ff94                            dbra      d0,$de3c
