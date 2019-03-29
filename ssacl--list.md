The --list command will display the current ACL settings on the files specified.

Example:

./ssacl --list testfile  
File: /data/acl/testfile  
#owner:root  
#group:root  
user::rw-c  
group::r---  
other::r---  
mask::rw--  
group:ckerner:r-x-  #effective: r--- 