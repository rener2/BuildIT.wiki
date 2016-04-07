### Use these guidelines, if you are in trouble accessing /root folder on Raspberry pi or using other super user privileges with WinSCP.
1)Open winSCP  
2)Under "user name", click the "Edit" button.  
3)Click "Advanced..."  
4)Click "SFTP" under "Environment"  
5)Select "sudo su -c /bin/sftp-server  
6)Click "OK" and login normally. You should now be able to use super user privileges.