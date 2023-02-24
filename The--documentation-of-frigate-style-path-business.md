     Return value: New reference.

    Replace the unicode encode error with ? or U+FFFD.

PyObject* PyCodec_XMLCharRefReplaceErrors(PyObject *exc)
    Return value: New reference.

    Replace the unicode encode error with XML character references.

PyObject* PyCodec_BackslashReplaceErrors(PyObject *exc)
    Return value: New reference.

    Replace the unicode encode error with backslash escapes (\x, \u and \U).

PyObject* PyCodec_NameReplaceErrors(PyObject *exc)
    Return value: New reference.

    Replace the unicode encode error with \N{...} escapes.

    New in version 3.5.

© 2001–2022 Python Software Foundation
Licensed under the PSF License.
https://docs.python.org/3.9/c-api/codec.html 