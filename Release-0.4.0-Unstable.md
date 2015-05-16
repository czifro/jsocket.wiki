#RELEASE 0.4.0 UNSTABLE RELEASE#

This release made many improvements and additions to the package. This is an unstable release, so there might be bugs.
Release Jan. 24, 2015.

-  Restructured packages
  -  Made jsock root package. Structure as follows
    - jsock.crypto: Contains Cryptographic classes: AES
    - jsock.enums: Contains enum and static class to be utilized internally: StringCleanType, TransferType
    - jsock.net: Contains main classes: JSocket, MessageSocket, ObjectSocket
    - jsock.net.ftp: Contains class to handle file transferring: FileTransferSocket
    - jsock.util: Utility classes, mostly used internally: ByteChecker, StringCleaner
-  JSocket can be set to be an encrypted connection, affects all subclasses
-  FileTransferSocket will checksum bytes to ensure success
-  Refactored code