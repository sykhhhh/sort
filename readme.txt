Readme (sort)
=========================
This package contains all source codes for 
1. LST-Sort the integers in ascending order

Usage Step
==========
a. Compilation
	gcc -o run main.c

b. Execution
	./run

c. Input Files (Format of those files can be found in Appendix)
   1. By default, we have file "conf.txt" for configuration
   2. Data file containing the integers to be sorted (filename is specified in "config.txt")
d. Output Files (Format of those files can be found in Appendix)
   1. "output.txt" which stores the sorted integers
   2. "stat.txt" which captures the swapping times of the program
   3. "time.txt" which captures the time statistics of the program


Appendix A. Format of Configure file (By Default, the configure file is named as "conf.txt")
------------------------------------

1. data file name
2. number of integers in the data file
3. parameter2
4. parameter3
5. parameter4


Appendix B. Format of data file
------------------------------------------
The data file contains a sequence of integers.
The integers can be separated by spaces or line breaks.

Example:
   10 8 5 2 3 7 6 2 4 1

Appendix C. Format of "output.txt"
------------------------------------------
The file contains the sorted integers in ascending order.
All integers are printed in one line, separated by spaces.

Example:
   1 2 2 3 4 5 6 7 8 10 


Appendix D. Format of "stat.txt"
------------------------------------------
This file contains the statistics of the sorting process.

1. noOfSwapping (the total number of swaps performed during sorting)


Appendix E. Format of "time.txt"
------------------------------------------
Each line corresponds to a user time and system time.

1. time for reading configuration and data file
2. time for sorting
3. time for writing output files
4. time for all parts
