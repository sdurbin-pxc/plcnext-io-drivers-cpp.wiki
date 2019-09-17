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
                           |N
                   +---------------+
                   |               |
                   |               |
                   |   AXLModule   +---->generic module
                   |               |     functionality
                   |               |
                   +-------+-------+
                           |
        +-------------------------------------+
        |                  |                  |
        |                  |                  |
+-------+-------+  +-------+-------+  +-------+-------+
|               |  |               |  |               |
|               |  |               |  |               |
|   AXLF_AI8    |  |   AXLF_DI16   |  |   AXLF_...    |
|               |  |               |  |               |
|               |  |               |  |               |
+-------+-------+  +-------+-------+  +-------+-------+
        |                  |                  |
        |                  |                  |
        v                  v                  v
 module specific    module specific    module specific
 functionality      functionality      functionality
 and enumeration    and enumeration    and enumeration```
