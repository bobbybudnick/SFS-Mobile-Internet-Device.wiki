This will be needed if you want to upload your own modified images to github.

This specific command is able to compress the 8GB images down to less than 2GB to fit within the github binary file limit.  Within KDE itself, 7zip was the closest and fast also.  
xz -9ezkvv nameofimage  
Filter: --lzma2=dict=64MiB,lc=3,lp=0,pb=2,mode=normal,nice=273,mf=bt4,depth=512