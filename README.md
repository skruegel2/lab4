# lab4

# no-cache
# Files changed:
no-cache/include/dfs_shared.h
no-cache/include/files_shared.h
no-cache/include/os/disk.h
no-cache/include/os/files.h
no-cache/include/os/dfs.h
no-cache/os/files.c
no-cache/os/traps.c
no-cache/os/dfs.c
no-cache/os/ostests.c
no-cache/apps/fdisk/fdisk/fdisk.c
no-cache/apps/filetest/include/filetest.h
no-cache/apps/os-tests/ostests.c

# Build/run instructions from no-cache folder
# All execution from bin folder
# For debug prints, use dlxsim -D b -x os.dlx.obj -a -D b -u appname.dlx.obj 
# where appname is fdisk, filetest, or osttests
# os 
mainframer.sh 'cd os && make clean'
mainframer.sh 'cd os && make'
# fdisk
mainframer.sh 'cd apps/fdisk && make clean'
mainframer.sh 'cd apps/fdisk && make'
dlxsim -x os.dlx.obj -a -u fdisk.dlx.obj
# filetest
mainframer.sh 'cd apps/filetest && make clean'
mainframer.sh 'cd apps/filetest && make'
dlxsim -x os.dlx.obj -a -u filetest.dlx.obj > ./../log.txt
# ostests
mainframer.sh 'cd apps/ostests && make clean'
mainframer.sh 'cd apps/ostests && make'
dlxsim -D b -x os.dlx.obj -a -D b -u ostests.dlx.obj > ./../log.txt

# cache
# Files changed
cache/include/dfs_shared.h
cache/include/files_shared.h
cache/include/os/disk.h
cache/include/os/files.h
cache/include/os/dfs.h
cache/os/files.c
cache/os/traps.c
cache/os/dfs.c
cache/os/ostests.c
cache/os/process.c
cache/apps/fdisk/fdisk/fdisk.c
cache/apps/filetest2/filetest2.c

# Build/run instructions from cache folder
# All execution from cache/bin
# For debug prints, use dlxsim -D b -x os.dlx.obj -a -D b -u appname.dlx.obj 
# where appname is fdisk or filetest2
# os
mainframer.sh 'cd os && make clean'
mainframer.sh 'cd os && make'
# fdisk
mainframer.sh 'cd apps/fdisk && make clean'
mainframer.sh 'cd apps/fdisk && make'
dlxsim -x os.dlx.obj -a -u fdisk.dlx.obj
# filetest2
mainframer.sh 'cd apps/filetest2 && make clean'
mainframer.sh 'cd apps/filetest2 && make'
dlxsim -x os.dlx.obj -a -u filetest2.dlx.obj > ./../log.txt

# pattern1
# Files changed
pattern1/include/dfs_shared.h
pattern1/include/files_shared.h
pattern1/include/os/disk.h
pattern1/include/os/files.h
pattern1/include/os/dfs.h
pattern1/os/files.c
pattern1/os/traps.c
pattern1/os/dfs.c
pattern1/os/ostests.c
pattern1/os/process.c

# Build/run instructions from pattern1 folder
# All execution from pattern1/bin
# For debug prints, use dlxsim -D b -x os.dlx.obj -a -D b -u appname.dlx.obj 
# where appname is fdisk or pattern
# os
mainframer.sh 'cd os && make clean'
mainframer.sh 'cd os && make'
# fdisk
mainframer.sh 'cd apps/fdisk && make clean'
mainframer.sh 'cd apps/fdisk && make'
dlxsim -x os.dlx.obj -a -u fdisk.dlx.obj
# pattern
mainframer.sh 'cd apps/pattern && make clean'
mainframer.sh 'cd apps/pattern && make'
dlxsim -x os.dlx.obj -a -u pattern.dlx.obj > ./../log.txt

# pattern2
# Files changed
pattern2/include/dfs_shared.h
pattern2/include/files_shared.h
pattern2/include/os/disk.h
pattern2/include/os/files.h
pattern2/include/os/dfs.h
pattern2/os/files.c
pattern2/os/traps.c
pattern2/os/dfs.c
pattern2/os/ostests.c
pattern2/os/process.c

# Build/run instructions from pattern2 folder
# All execution from pattern2/bin
# For debug prints, use dlxsim -D b -x os.dlx.obj -a -D b -u appname.dlx.obj 
# where appname is fdisk or pattern
# os
mainframer.sh 'cd os && make clean'
mainframer.sh 'cd os && make'
# fdisk
mainframer.sh 'cd apps/fdisk && make clean'
mainframer.sh 'cd apps/fdisk && make'
dlxsim -x os.dlx.obj -a -u fdisk.dlx.obj
# pattern
mainframer.sh 'cd apps/pattern && make clean'
mainframer.sh 'cd apps/pattern && make'
dlxsim -x os.dlx.obj -a -u pattern.dlx.obj > ./../log.txt

# pattern3
# Files changed
pattern3/include/dfs_shared.h
pattern3/include/files_shared.h
pattern3/include/os/disk.h
pattern3/include/os/files.h
pattern3/include/os/dfs.h
pattern3/os/files.c
pattern3/os/traps.c
pattern3/os/dfs.c
pattern3/os/ostests.c
pattern3/os/process.c

# Build/run instructions from pattern3 folder
# All execution from pattern3/bin
# For debug prints, use dlxsim -D b -x os.dlx.obj -a -D b -u appname.dlx.obj 
# where appname is fdisk or pattern
# os
mainframer.sh 'cd os && make clean'
mainframer.sh 'cd os && make'
# fdisk
mainframer.sh 'cd apps/fdisk && make clean'
mainframer.sh 'cd apps/fdisk && make'
dlxsim -x os.dlx.obj -a -u fdisk.dlx.obj
# pattern
mainframer.sh 'cd apps/pattern && make clean'
mainframer.sh 'cd apps/pattern && make'
dlxsim -x os.dlx.obj -a -u pattern.dlx.obj > ./../log.txt

# dyn-pattern
# Files changed
dyn-pattern/include/dfs_shared.h
dyn-pattern/include/files_shared.h
dyn-pattern/include/os/disk.h
dyn-pattern/include/os/files.h
dyn-pattern/include/os/dfs.h
dyn-pattern/os/files.c
dyn-pattern/os/traps.c
dyn-pattern/os/dfs.c
dyn-pattern/os/ostests.c
dyn-pattern/os/process.c

# Build/run instructions from dyn-pattern folder
# For debug prints, use dlxsim -D b -x os.dlx.obj -a -D b -u appname.dlx.obj 
# where appname is fdisk or pattern
# All execution from dyn-pattern/bin
# os
mainframer.sh 'cd os && make clean'
mainframer.sh 'cd os && make'
# fdisk
mainframer.sh 'cd apps/fdisk && make clean'
mainframer.sh 'cd apps/fdisk && make'
dlxsim -x os.dlx.obj -a -u fdisk.dlx.obj
# pattern
mainframer.sh 'cd apps/pattern && make clean'
mainframer.sh 'cd apps/pattern && make'
dlxsim -x os.dlx.obj -a -u pattern.dlx.obj > ./../log.txt