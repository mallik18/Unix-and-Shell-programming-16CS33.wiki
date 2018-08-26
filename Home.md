Welcome to the Unix-and-Shell-programming-16CS33 wiki!
Command:
NAME                                                                                  
       gzexe - compress executable files in place                                     
                                                                                      
SYNOPSIS                                                                              
       gzexe name ...
                                                                                      
DESCRIPTION                                                                           
       The  gzexe utility allows you to compress executables in place and have them
       automatically uncompress and execute when you run them (at a penalty in per‐   
       formance).  For example if you execute ``gzexe /usr/bin/gdb'' it will create   
       the following two files:                                                       
           -rwxr-xr-x  1 root root 1026675 Jun  7 13:53 /usr/bin/gdb                  
           -rwxr-xr-x  1 root root 2304524 May 30 13:02 /usr/bin/gdb~                 
       /usr/bin/gdb~ is the original file and /usr/bin/gdb is the  self-uncompress‐   
       ing  executable  file.You can remove /usr/bin/gdb~ once you are sure that   
       /usr/bin/gdb works properly.                                                   
                                                                                      
       This utility is most useful on systems with very small disks.                  
                                                                                      
OPTIONS                                                                               
       -d     Decompress the given executables instead of compressing them.

![output](https://github.com/mallik18/Unix-and-Shell-programming-16CS33/blob/master/mallu_assmt.png)
About Output:

1.Created a C-program named hello and saved it as hello.c using gedit editor.

2.Check whether the file hello.c has created a executable file using a.out.

3.Use gzexe a.out command.

4.It shows the percentage of how much the file has been uncompressed.