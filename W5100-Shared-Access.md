### Motivation

The TCP/IP stack of the [W5100](http://www.wiznet.co.kr/product-item/w5100/) makes it feasible to integrate network functionality into 8-bit operating systems. The obvious use case is a redirector allowing to access network drives. But doing so brings up the question what happens if a program is run which uses the W5100 for own purposes. One option would be to define a software API to be used by the program instead of accessing the W5100 directly. However such an approach would require way too much memory resources and make the program dependent on the API

Therefore it is much more reasonable to let both the (operating) system and the program access the W5100 directly. Such a shared access is in general no problem as the W5100 comes with 4 individual 'sockets'. One socket is used by the system leaving 3 sockets for use by the program. It's only necessary that the system and the program agree on certain aspects.

### Considerations

Only socket 0 may be opened in MAC-Raw mode. Most currently existing programs use MAC-Raw mode but the system for sure doesn't use MAC-Raw mode so it's obvious that socket 0 is left to the program.

Given that 8-bit systems operate synchronously the system is supposed to use some stop-and-wait protocol with messages not much larger than its native block size. From that perspective the system doesn't benefit from reserving more than 1kB of W5100 TX/RX memory for its socket. This leads to the following setup:

* Socket 0: 4kB TX/RX memory, program usage
* Socket 1: 2kB TX/RX memory, program usage
* Socket 3: 1kB TX/RX memory, program usage
* Socket 4: 1kB TX/RX memory, system usage

### Conventions

Directly after [[hardware detection | W5100 Hardware Detection]] the program detects if the W5100 is already in use by the  system. It does so by checking if RX Memory Size Register at 0x001A contains the value 0x06.

<to be continued>