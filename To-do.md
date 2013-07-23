# To do
This is a list of to-do items for the proposed bitstream library. Tentative items are italicised.

1. Packaging
    1. Validate code via Visual Studio 2012 Express on Windows and gcc on Ubuntu
    1. Rearrange directories according to Paul's email.
1. Code
    1. Output (already supports input)
        1. Implement
            1. obitstream (analogous to [ostringstream](http://www.cplusplus.com/reference/sstream/ostringstream/))
            1. bitstream (output _and_ input; analogous to [stringstream](http://www.cplusplus.com/reference/sstream/stringstream/))
        1. Augment
            1. bitbuf to support output
    1. _C bitfield_
        1. Support it similar to how C++ bitset is already supported (Unless someone knows a trick, it appears that the number of bits in a bitfield is not accessible, so bitstream cannot support it.)
    1. Endianess
        1. [Little endian](http://article.gmane.org/gmane.comp.lib.boost.devel/242593) (already supports big)
        1. [Switch endianess via stream manipulators, e.g., big and little](http://article.gmane.org/gmane.comp.lib.boost.devel/242593)
        1. [_Non-C++ formats like 16-bit half precision or 128-bit quad precision float_](http://article.gmane.org/gmane.comp.lib.boost.devel/242593) (should probably be defined by consumer)
    1. Optimize
        1. Platform-independent optimizations
        1. Platform-specific optimizations
    1. Miscellaneous
        1. Figure out why Paul gets compilation error for != bitfield.
        1. Provide operator>> overloads for other container objects, e.g., std::list. (Can this be done for all of them via template?)
        1. Only use BOOST_ASSERT for checking internal coherence, not for external error handling
        1. Refactor bitbuf to mirror stringbuf, streambuf, etc.
        1. [_typedef bitfield to uintmax_t_](http://article.gmane.org/gmane.comp.lib.boost.devel/242626)
        1. [_Move away from the std member names towards more intuitive names_](http://article.gmane.org/gmane.comp.lib.boost.devel/242626)
    1. _File I/O, such as fbstream, ifbstream, and ofbstream classes_
    1. Boost.Test test suite
1. Documentation
    1. Examples
        1. HTTP 2.0 codec?
    1. Tutorial
    1. Reference

# Questions
1. Okay to call it the more general "bitstream" library rather than, e.g., the "ibitstream" library?
1. Okay to call the namespace boost::bitstream rather than boost::bstream?
1. There are several lower-level header files, e.g., iob.hpp, iobmanip.hpp, and ibitstream.hhp. Should they be in the top-level boost directory or tucked away in boost/bitstream? Currently, the only top-level header file is boost/bstream.hpp--analog to sstream--which just includes boost/bitstream/bstream.hpp. If someone wants to use the stream manipulators, he or she has to #include "boost/bitstream/iobmanip.hpp"
1. Copy stream or pass pointer?