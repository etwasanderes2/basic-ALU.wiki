Welcome to the basic-ALU wiki!

A few things about the assembly parser:

* Syntax: _opcode_ _targetAddr_ [_Op0Addr_] [_Op1Addr_]
  - Opcodes are all caps words, they must be equal to the names defined in Opcodes.java
    (migth want to add numerical representation of opcodes later.)
  - Adresses are decimal numerals, as understood by `Integer.valueOf(_String_)`.
    (migth want to add other bases in the future.)
  - Not specified Adresses will be defaultet to 0.
* Trailing / leading whitespace is ignored_
* Lines starting with # or // are ignored.
  - '#' shall be used for comments.
  - '//' migth me used for parser-instructions some time in the future.
* Any amount of any whitespace between opcode and/or adress(es) is valid.
* Multi-line comments do not exist. (Planning to change that, maybe)
* Any non-ignored line starting with a non-opcode will cause an error.
