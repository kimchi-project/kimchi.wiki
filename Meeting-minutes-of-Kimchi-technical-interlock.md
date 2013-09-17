KIMCHI WEEKLY

Meeting Date:      Tuesday, September 10th,2013 at 02:00 AM
Meeting Room:      Room 31355 Ring Building
Member attend:     Ming Shu, Xin Ding, Shaohe Feng, Wenruo Lv, Hongliang Wang,Meina Zhou
Recorder:          Meina Zhou                  
   

Meeting minutes

1 The design of the authentication UI. (which is good design, and which is unreasonable)
2 The new feature design of the storage. (mainly: create , delete storage pool)

Conclusion
1 Log into kimchi there is a error message “List guest failed” , this issue should be fixed.(need fix by:hongliang mingshu)
2 Log into kimchi after authentication. Redirect to 404 error page.(need fix by: hongliang, shuming)
3 Kimchi should keep the original page when session time out. User should do the action again to complete it.(need fix by: hongliang)
4 List volumes and refresh the storage need to merges together (Wenruo will take this.)

Questions remains:
1 The guest page will refresh every 5s, so it will not time out. The other page will time out, 
so it will be difference between the tab page. 
Advise1: Drop the session out. (Need to investigate how important the session time to users.)
Advise2: Make each page refresh itself.
Advise3: Make the session time out a very big number. (Need more investigation).

2 The storage pool will list all the files in the directory, that is because kimchi don't know the file type in the directory, how to we avoid this issue. (Draft a RFD in the mail list by Meina Zhou).


3 What is the user purpose of delete a storage pool?  (Draft a RFD in the mail list by Meina Zhou )
(1)Delete the directory and files in it. (Which is called delete by libvirt.)
(2)Delete the directory in config files. (which is called undefined by libvirt.)
Advise1: Delete the storage pool in config files when the storage pool do not contain the volumes create by kimchi.
Advise2: When the storage pool is real empty, it can be delete from the disk.
4 If we keep the original method of delete storage pool, do we need to change the name from
“delete” to “remove”, because it is more reasonable.