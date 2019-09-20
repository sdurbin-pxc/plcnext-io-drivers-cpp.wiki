```
                                          +---------------+
                       main class:        |               |
                       initialize,        |               |
                       scan modules, <----+    AXC2152    |
                       read diagnostics   |               |
                                          |               |
                                          +---------------+
                                                  ^1
                                                  |
                                                  | N
                                          +-------+-------+
                                          |               |
                                          |               |
                                          |   AXLModule   +---->generic module
                                          |               |     functionality
                                          |               |
                                          +---inherited---+
                                                  |
                               +-------------------------------------+
                               |                  |                  |
                               |                  |                  |
                       +-------+-------+  +-------+-------+  +-------+-------+
                       |               |  |               |  |               |      module specific
                       |               |  |               |  |               |  <-+ functionality
                       |   AXLF_AI8    |  |   AXLF_DI16   |  |   AXLF_...    |      and enumeration
                       |               |  |               |  |               |
                       |               |  |               |  |               |
                       +---------------+  +---------------+  +---------------+
                               |1                 |1                 |1
                               |                  |                  |
                               v 8                v 16               v N
                       +-------+-------+  +-------+-------+  +-------+-------+
                       |               |  |               |  |               |
channel specific       |               |  |               |  |               |
functionality and +--> |  AI8_Channel  |  |  DI16_Channel |  |  DI16_Channel |
enumeration            |               |  |               |  |               |
                       |               |  |               |  |               |
                       +---------------+  +---------------+  +---------------+
```
