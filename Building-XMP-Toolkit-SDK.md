# Get the source and unpack

See here:

    http://www.adobe.com/devnet/xmp/sdk/eula-cc201412.html

then:

    wget http://download.macromedia.com/pub/developer/xmp/sdk/XMP-Toolkit-SDK-CC201412.zip
    dtrx XMP-Toolkit-SDK-CC201412.zip
    cd XMP-Toolkit-SDK-CC201412

and follow the instructions in `./third-party`.

Patch:

    emacs XMPFiles/source/FormatSupport/WAVE/WAVEReconcile.cpp
    // For memcmp and memcpy
    # include <string.h>   

    emacs ../XMPFiles/source/NativeMetadataSupport/ValueObject.h
    // For memcmp and memcpy
    # include <string.h>

# Build

    cd build
    cmake .
    make

# Building examples

    g++ -D XMP_UNIXBuild -D UNIX_ENV -I ../../ -I ../../public/include -ldl -oDumpMainXMP DumpMainXMP.cpp \       
        ../../public/libraries/i80386linux_x64/debug/staticXMPCore.ar \        
        ../../public/libraries/i80386linux_x64/debug/staticXMPFiles.ar

Note the `.ar` files are linked last.
