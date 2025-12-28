# ## #  ls -l  #shows detailed information

 Output:
 -rw-r--r--  1 arun dev 2048 Aug 12 10:30 app.js



 ls         # list all files and directories.

 ls -l      # see detailed information about files and directories. 

 ls -lh     # Long listing with human-readable file size(Kb, Mb, Gb).

 ls -lt     # Show latest changed files first.

 ls -ltr    # Show oldest files first.

 ls -lR     # Recursively list all files and directories in long format.

 ls -a      # List all files(including hidden files).

 ls -la     # List ALL files (including hidden files) in long format.

 ls -d */   # Shows directory only.

 ls -ld */  # Only directories with details.

 ls -lR     # To see tree structure.


## **file creation**

 touch u001              # A fill will be created with u001 name inside current directory
 touch file1 file2 ...   # This will create multiple files at one time.
 touch -c file           # Update file timestamp without changing its content

## **Long List Commands**
 l  → list or long details
 p  → path
 h  → easy-to-read size (Kb, Mb, Gb)
 a  → all (including hidden)
 t  → sort by time
 r  → reverse order
 R  → inside folders also
 d → directory
 * → everything