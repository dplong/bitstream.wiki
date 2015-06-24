# Goals
These are the goals for the proposed bitstream library, in descending importance.

1. _Succinct_ expression of predictive binary encoding and decoding.
1. Platform portability, e.g., endianess
1. Easily extensible by the library authors.
1. Easily extensible by consumers of the library.
1. Performance equal to hand-coded bit, byte, word, etc. manipulation.
1. To increase compatability, require only a C++03 compiler.

# Anti-goals
These are the things to which the library does not aspire, in no particular order.

1. bitstream is not a serialization tool, although one could be written using it. For example, it does not prescribe an encoding, e.g., [ASN.1 PER](http://www.itu.int/ITU-T/studygroups/com17/languages/X.691-0207.pdf) or [Protocol Buffers encoding](https://developers.google.com/protocol-buffers/docs/encoding).
1. bitstream will not derived directly or indirectly from ios_base because they are incompatible. The ios_base class hierarchy processes a sequence of byte-aligned _characters_, whereas the proposed bitstream library processes a sequence of unaligned bits.
