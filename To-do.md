This is a list of to-do items for the proposed bitstream library. Tentative items are italicised.

1. Code
    1. For Paul Bristow
        1. Be able to compile library and run test and tutorial code
        1. Send test code
    1. Packaging
        1. Validate code via Visual Studio 2012 Express on Windows and gcc on Ubuntu
        1. Consolidate code within a single, bstream.hpp file
        1. Should probably have multiple header files to mirror std::stringstream
    1. Output (already supports input)
        1. Implement
            1. obitstream (analogous to [ostringstream](http://www.cplusplus.com/reference/sstream/ostringstream/))
            1. bitstream (output _and_ input; analogous to [stringstream](http://www.cplusplus.com/reference/sstream/stringstream/))
        1. Augment
            1. bitbuf to support output
    1. C bitfield
        1. Support it similar to how C++ bitset is already supported
            1. Unless someone knows a trick, it appears that the number of bits in a bitfield is not accessible, so bitstream cannot support it.
    1. Endianess
        1. [Little endian](http://article.gmane.org/gmane.comp.lib.boost.devel/242593) (already supports big)
        1. [Switch endianess via stream manipulators, e.g., big and little](http://article.gmane.org/gmane.comp.lib.boost.devel/242593)
        1. [_Non-C++ formats like 16-bit half precision or 128-bit quad precision float_](http://article.gmane.org/gmane.comp.lib.boost.devel/242593) (should probably be defined by consumer)
    1. Optimize
        1. Platform-independent optimizations
        1. Platform-specific optimizations
    1. Miscellaneous
        1. [_typedef bitfield to uintmax_t_](http://article.gmane.org/gmane.comp.lib.boost.devel/242626)
        1. [_Move away from the std member names towards more intuitive names_](http://article.gmane.org/gmane.comp.lib.boost.devel/242626)
        1. Provide an [operator bool overload for ibitstream](http://article.gmane.org/gmane.comp.lib.boost.devel/242626)
        1. [Mimick the std::stringstream class hierarchy more closely, including an ios_base analog](http://article.gmane.org/gmane.comp.lib.boost.devel/242626) ([can combine ios_base with basic_ios](http://article.gmane.org/gmane.comp.lib.boost.devel/242635))
    1. _File I/O, such as fbstream, ifbstream, and ofbstream classes_
    1. Boost.Test test suite
    1. Documentation
        1. Examples
            1. HTTP 2.0 codec?
        1. Tutorial
        1. Reference