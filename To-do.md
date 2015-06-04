# To do
This is a list of to-do items for the proposed bitstream library. Tentative items are italicised.

1. Packaging
    1. Validate code via Visual Studio 2015 Community on Windows and gcc on Ubuntu
1. Code
    1. Output (already supports input)
        1. Augment
            1. bitbuf to support output
        1. Implement
            1. obitstream (analogous to [ostringstream](http://www.cplusplus.com/reference/sstream/ostringstream/))
            1. bitstream (output _and_ input; analogous to [stringstream](http://www.cplusplus.com/reference/sstream/stringstream/))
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
        1. Provide operator>> overloads for other container objects, e.g., std::list. (Can this be done for all of them via template?)
        1. Only use BOOST_ASSERT for checking internal coherence, not for external error handling
        1. _Refactor bitbuf to mirror stringbuf, streambuf, etc._
        1. [_typedef bitfield to uintmax_t_](http://article.gmane.org/gmane.comp.lib.boost.devel/242626)
        1. [_Move away from the std member names towards more intuitive names_](http://article.gmane.org/gmane.comp.lib.boost.devel/242626)
        1. Assure that internal pointers are all coherently reset to reflect use of the bitbuf.data() setter.
        1. Once ostream is implemented, implement istream::putback() and ostream.putback(), which bridges input and output.
        1. Is istream::gvalue() an analogue of a std::istream function? For use solely within class?
        1. Support the other istream::get() overloads.
        1. Should istream::get() return value as int rather than bitfield?
        1. istream::operator>>() uses vector<>::size() rather than m_repeat.
        1. Re ibitstream:: and obitstream::data(), need to return size somehow, but what if begin bit position is not 0, e.g., for iobitstream/bitstream class? Need (bit) size() and begin bit position accessors?
        1. iob::operator void *() might conflict with the operator bool() definition.
        1. Consider implementing the tie functionality after ostream is implemented. Stubs are currently commented out.
        1. Need an ostream::setrepeat class.
        1. How does one "unset" a setrepeat? Maybe it's a one-shot setting that automatically "unsets" after being used?
        1. In addition to extractor/inserter operators for bitset<> container, also support same for vector<bool>?
        1. Is the static_cast<bitfield>() cast necessary for the T, bool, and bitset<N>, extractors?
    1. _File I/O, such as fbstream, ifbstream, and ofbstream classes_
    1. Boost.Test test suite
1. Documentation
    1. Examples
        1. HTTP 2.0 codec?
    1. Tutorial
    1. Reference

# Questions
1. Copy stream or pass pointer?