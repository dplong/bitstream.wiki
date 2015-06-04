The due date is <FONT style="BACKGROUND-COLOR: yellow">next </FONT>week.
# C++ STL sstream
* ios_base _bits/ios_base_
    * basic_ios _basic_ios_
        * basic_istream _istream_
            * basic_iostream _istream_
                * basic_fstream _fstream_
                * basic_stringstream _sstream_
            * basic_ifstream _fstream_
            * basic_istringstream _sstream_
        * basic_ostream _ostream_
            * basic_iostream _istream_
                * basic_fstream _fstream_
                * basic_stringstream _sstream_
            * basic_ofstream _fstream_
            * basic_ostringstream _sstream_
    * ios _ios_
        * istream _istream_
            * iostream _iostream_
                * fstream _fstream_
                * stringstream _sstream_
            * ifstream _sstream_
            * istringstream _sstream_
        * ostream _ostream_
            * iostream _iostream_
                * fstream _fstream_
                * stringstream _sstream_
            * ofstream _sstream_
            * ostringstream _sstream_

* basic_streambuf
    * basic_stringbuf
        * stringbuf
    * basic_filebuf
        * filebuf

# Proposed bstream library
This is the hierarchy for the proposed bit-stream library, presented in chronological implementation phases.

## Phase I
* **iob _boost/bitstream/iob.hpp_**
    * **ibstream _boost/bitstream/ibstream.hpp_**
        * **ibitstream _boost/bitstream/bstream.hpp_**

## Phase II
* iob _boost/bitstream/iob.hpp_
    * ibstream _boost/bitstream/ibstream.hpp_
        * ibitstream _boost/bitstream/bstream.hpp_
    * **obstream _boost/bitstream/obstream.hpp_**
        * **obitstream _boost/bitstream/bstream.hpp_**

## Phase III
* iob _boost/bitstream/iob.hpp_
    * ibstream _boost/bitstream/ibstream.hpp_
        * **iobstream _boost/bitstream/iobstream.hpp_**
            * **bitstream _boost/bitstream/bstream.hpp_**
        * ibitstream _boost/bitstream/bstream.hpp_
    * obstream _boost/bitstream/obstream.hpp_
        * **iobstream _boost/bitstream/iobstream.hpp_**
            * **bitstream _boost/bitstream/bstream.hpp_**
        * obitstream _boost/bitstream/bstream.hpp_

## Phase IV
* iob _boost/bitstream/iob.hpp_
    * ibstream _boost/bitstream/ibstream.hpp_
        * iobstream _boost/bitstream/iobstream.hpp_
            * **fbstream _boost/bitstream/fbstream.hpp_**
            * bitstream _boost/bitstream/bstream.hpp_
        * **ifbstream _boost/bitstream/bstream.hpp_**
        * ibitstream _boost/bitstream/bstream.hpp_
    * obstream _boost/bitstream/obstream.hpp_
        * iobstream _boost/bitstream/iobstream.hpp_
            * **fbstream _boost/bitstream/fbstream.hpp_**
            * bitstream _boost/bitstream/bstream.hpp_
        * **ofbstream _boost/bitstream/bstream.hpp_**
        * obitstream _boost/bitstream/bstream.hpp_

# Borrowing from std::
Uses the following types and values from std::ios_base::
* iostate
    * goodbit
    * badbit
    * eofbit
    * failbit
* openmode
    * in
    * out
    * app
    * ate
    * trunk
* seekdir
    * cur
    * beg
    * end

...and these types from std::
* streamsize
* streampos
* streamoff
