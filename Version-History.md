### 2.0.0
more details soon

### 0.2.2
* now requires 'util' over 'sys'
* fixed issue [47](https://github.com/danwrong/restler/issues/47) "Uncaught, unspecified 'error' event" when there is no error handler available
* updated to check for 303 response code as well as 301 and 302
* Content-Length header considers multi-byte strings
* fixed file upload fail if more than one POST finishes at the same time