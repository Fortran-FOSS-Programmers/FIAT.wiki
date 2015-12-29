The following constitute some initial guidelines for contributed code.

##General Principles
Always state `implicit none` at the start of a module/program. It is unnecessary to state it
within any internal procedures. `Use` statements should be accompanies with `only` clauses, although
renaming module contents on imports is to be discouraged. Module contents should be `private` by
default, with as few entities as possible declared public. Ideally, only a derived type, its
constructor, and any useful parameters would be public. Furthermore, all components of a derived
type should be private and should only be made available through getter and setter type-bound procedures.

As a rule of thumb, there should only be one derived type per module. An example of where an exception
could be made can be seen in the 
[container_mod.f90](https://github.com/cmacmackin/PolyCon/blob/master/src/container_mod.f90) file of
the [PolyCon](https://github.com/cmacmackin/PolyCon/) library. However, it is unlikely that any such case
will occur in FIAT.

All source code (with the obvious exception of strings and comments) should be lower case. Lines should be
no more than 100 characters in length. Any continued line should be indented, although the exact level of
indentation will be left up to the coder's discretion. Semi-colons (allowing two statements to be placed on
the same line of the source file) should not be used.

##Indenting
Files should start with no indentation. Every time you enter a new one of the following,
an extra level of indentation should be added:

- module
- program
- procedure
- interface
- loop
- if/else-if/else block
- foreach block
- select case (with a further indentation for the code to be executed for each individual case)
- select type (with a further indentation for the code to be executed for each individual case)
- type
- etc.

Each indentation should be 2 spaces. A `contains` statement should have the same level of indentation
as the module/program/procedure/type declaration that contains it. For example:
```fortran
type example
  private
  integer :: i, j
contains
  procedure :: set_ints
end type example
```

##Commenting
Comment extensively. Indent comments (including the exclamation mark) to the same level as the 
code which they are commenting. If a comment is placed at the end of a line of code, ensure that there
is one space between the last character of code and the exclamation mark. In all comments, place a
space between the exclamation mark and the start of the comment text.

A license notice, like the one below, should be placed at the top of all source files.
```fortran
!
!  Copyright (c) 2014-2015, Chris MacMackin
!  This file is part of the FIAT project
!
!  <filename>
!
!  This program is free software; you can redistribute it and/or modify
!  it under the terms of the GNU General Public License as published by
!  the Free Software Foundation; either version 3 of the License, or
!  (at your option) any later version.
!  
!  This program is distributed in the hope that it will be useful,
!  but WITHOUT ANY WARRANTY; without even the implied warranty of
!  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
!  GNU General Public License for more details.
!  
!  You should have received a copy of the GNU General Public License
!  along with this program; if not, write to the Free Software
!  Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston,
!  MA 02110-1301, USA.
!  

```

Please add inline documentation to the code that can be parsed by [FORD](https://github.com/cmacmackin/ford).
The default characters for documentation comments should be used. Please place comments
_after_ the start of whatever is being documented, using the 
[alternative docmark](https://github.com/cmacmackin/ford/wiki/Project-File-Options#docmark_alt).
For modules, procedures, generic interfaces to module procedures, types, and programs, please
specify [metadata](https://github.com/cmacmackin/ford/wiki/Documentation-Meta-Data) for the author
and date originally written. For modules and programs please also add metadata specifying that the
license is GPLv3.

Documentation _must_ be provided for all of the following: modules, types, procedures, dummy arguments,
programs, and generic interfaces. In most cases documentation should also be provided for variables
(including components of a derived type), although it need only be a few words. For type-bound procedures,
documentation must be provided within the procedure itself, but does not necessarily have to be at the
binding withing the type declaration. Abstract interfaces generally need not be documented, while interfaces
which are non-generic and non-abstract should not be used.

##Naming Conventions
Names should be descriptive, especially for publicly visible entities. Underscores should be used to
separate words if a name is more than two words long. If a name is only two words long then an
underscore may be used at your discretion. Sometimes they make the name more readable, sometimes
they just make it longer. As with anything else in the code, use lower cases characters only.

###Files
Files should have the same base name as the module or program which they contain. In the case of
modules, the file-name should not contain the `_mod` suffix (see below). The `.f90` extension should
be used (or `.F90` if the preprocessor is required).

###Modules
Modules names should be appended by `_mod` and should express whatever derived type is implemented therein.
For example, `node_mod`, `linked_list_mod`, etc.

###Derived Types
Type names which would otherwise be a single word in length should be appended by `_type`. Otherwise, the
suffix is unnecessary.
