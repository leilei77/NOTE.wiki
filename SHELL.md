# Split
awk 'NR%2' file  
awk '!(NR%2)' file  
awk 'NR%3==1' file  
awk 'NR%3==2' file  
awk 'NR%3==0' file  

# Get into Mobile HD 
cd ../ 
cd ../ 
cd volumes 
ls then you can see Mobile HD files 

# scp
1. Download  
File: 
scp usr@server:/path/filename /path/local_destination 
Directory: 
scp -r usr@server:/path/filename /path/local_destination
2. Upload  
File: 
scp /path/local_filename usr@server:/path 
File: 
scp -r /path/local_filename usr@server:/path