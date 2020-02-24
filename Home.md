Welcome to the libmirai wiki!

# Details

 - Every format uses little endian.
 - Unless stated otherwise, pointers are absolute.

# Format

 - When `[0x...]` is used within an Offset or Length column, then it refers to the value at the indicated offset.
 - Occasionally math is written within the Offset and/or Length columns. For example, `[0x0] - 0x10` means "subtract `0x10` from the value at `0x0`."

# Terminology

 - **Pointer table**: An array of pointers to data, such as an array of pointers to strings.