The Amiga Disk File format (ADF): 

### Useful Links

- The [The Amiga Disk File FAQ](http://lclevy.free.fr/adflib/adf_info.html) by Laurent Clevy
- The [ADFlib Page](http://lclevy.free.fr/adflib/api.html) by Laurent Clevy
- The [ADFlib](https://github.com/lclevy/ADFlib) at Github


Important notes about the disk controller: 

0x4489 = 0100010010001001 is the SYNC sequence.

"After the controller has found this word, it knows that data starts here and reads it without error. It does not matter if these are sync words or legal data. A renewed synchronization is possible only after the completion of the read process."
