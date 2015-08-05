#RELEASE 0.4.2 (stable)#

This build contains refactoring of features, as well as flexibility to the developer. Release August 4, 2015.

-  Removed GPL 3.0 License and switched to MIT License
-  Removed functionality of FileTransferSocket until bugs can be worked out.
-  Deprecated StringTool class and replaced it with FunctionTool class
  -  This is backwards compatible with previous iterations
  -  Lambda expressions can now be used with MessageSocket class to create custom filtering functions
    -  A predefined function for removing null bits is currently available
-  Refactored JSON parser to separate class (JsonTool)
  -  Developer can serialize and deserialize outside of ObjectSocket

