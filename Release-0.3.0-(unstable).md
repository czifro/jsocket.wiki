#RELEASE 0.3.0 (unstable)#

This version included adding a GNU GPL License to be officially Open Source. Bugs were fixed and optimizations were made. New untested feature was added.

- Added GNU General Public License
- Added FileTransferSocket to package, untested
- Changed JSocket.recv_all(size) to receive bytes in chunks
- Added send_all(byte[], int) to JSocket to send a large array in chunks
- Added send_large_msg(String) to utilize JSocket.send_all(byte[],int)