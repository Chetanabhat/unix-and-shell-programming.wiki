UNIX AND SHELL PROGRAMMING

NAME
dir - list directory contents
SYNOPSIS
dir [OPTION]... [FILE]...
DESCRIPTION
List information about the FILEs (the current directory by default). Sort entries alphabetically if none of -cftuvSUX nor --sort.

--hide=PATTERN
 	do not list implied entries matching shell PATTERN (overridden by -a or -A)

-i, --inode
 	with -l, print the index number of each file

-I, --ignore=PATTERN
 	do not list implied entries matching shell PATTERN

-k	like --block-size=1K

-l	use a long listing format