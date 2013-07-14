# C++ STL sstream
* ios_base
    * basic_ios
        * basic_istream
            * basic_iostream
                * basic_fstream
                * basic_stringstream
            * basic_ifstream
            * basic_istringstream
        * basic_ostream
            * basic_iostream
                * basic_fstream
                * basic_stringstream
            * basic_ofstream
            * basic_ostringstream
    * ios
        * istream
            * iostream
                * fstream
                * stringstream
            * ifstream
            * istringstream
        * ostream
            * iostream
                * fstream
                * stringstream
            * ofstream
            * ostringstream

# Proposed bstream library - Phase I
* **iob _boost/bitstream/iob.hpp_**
    * **ibstream _boost/bitstream/ibstream.hpp_**
        * **ibitstream _boost/bitstream/bstream.hpp_**

# Proposed bstream library - Phase II
* iob _boost/bitstream/iob.hpp_
    * ibstream _boost/bitstream/ibstream.hpp_
        * ibitstream _boost/bitstream/bstream.hpp_
    * **obstream _boost/bitstream/obstream.hpp_**
        * **obitstream _boost/bitstream/bstream.hpp_**

# Proposed bstream library - Phase III
* iob _boost/bitstream/iob.hpp_
    * ibstream _boost/bitstream/ibstream.hpp_
        * **iobstream _boost/bitstream/iobstream.hpp_**
            * **bitstream _boost/bitstream/bstream.hpp_**
        * ibitstream _boost/bitstream/bstream.hpp_
    * obstream _boost/bitstream/obstream.hpp_
        * **iobstream _boost/bitstream/iobstream.hpp_**
            * **bitstream _boost/bitstream/bstream.hpp_**
        * obitstream _boost/bitstream/bstream.hpp_

# Proposed bstream library - Phase IV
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

# Proposed bstream library - Phase V
* iob _boost/bitstream/iob.hpp_
    * ibstream _boost/bitstream/ibstream.hpp_
        * iobstream _boost/bitstream/iobstream.hpp_
            * fbstream _boost/bitstream/fbstream.hpp_
            * bitstream _boost/bitstream/bstream.hpp_
        * ifbstream _boost/bitstream/bstream.hpp_
        * ibitstream _boost/bitstream/bstream.hpp_
    * obstream _boost/bitstream/obstream.hpp_
        * iobstream _boost/bitstream/iobstream.hpp_
            * fbstream _boost/bitstream/fbstream.hpp_
            * bitstream _boost/bitstream/bstream.hpp_
        * ofbstream _boost/bitstream/bstream.hpp_
        * obitstream _boost/bitstream/bstream.hpp_