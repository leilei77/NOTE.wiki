# Split
awk 'NR%2' file  
awk '!(NR%2)' file  
awk 'NR%3==1' file  
awk 'NR%3==2' file  
awk 'NR%3==0' file  