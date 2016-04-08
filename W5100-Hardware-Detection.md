The [W5100](http://www.wiznet.co.kr/product-item/w5100/) doesn't come with any signature bytes and/or version info. And the device utilising the W5100 doesn't necessarily have a ROM or other means to detect its presence. Therefore it is necessary to read some configuration parameter from the W5100 and compare it to a well known value.

I have chosen to use the Retry Time-value Register at 0x0017 for that purpose. The reasons are that I don't see any reason to ever change the default value and that the default value of 0x07D0 is specific enough to not be read from some other hardware heppening to be accessed by trying to read from the W5100.

### Sample Code

```
lda base+0
ora #$03
sta base+0

lda #$00
sta base+1
lda #$17
sta base+2

lda #$07^$D0
eor base+3
eor base+3
beq found
```