# Notes 9

## Question 1 

### **grep**
* **Definition**
    * Used to search text in a given file.
* **Usage**
  * grep + option + search criteria + file(s)
* **Example**
  * Display a list of users with the /bin/bash login shell
    * grep -i "/bin/bash" /etc/passwd
  * Search for a given strings inside files in a given directory.
    * grep -iR 'conf' /etc/
  * Search for all lines that contain a character repeated 3 times
    * grep -E "A{3}" file.txt

### **awk**
* **Definition**
    * Is a scripting language used for processing and displaying text.
* **Usage**
    * awk + options + {awk command} + file + file to save (optional)
* **Example**
   * Print the first and last field of the /etc/passwd
 * awk -F '{print $1," = ",$NF}' /etc/passwd
    * Print the first and 3 field with line number
    * awk -F: '{print NR,$1,$3}' /etc/passwd 
    * Prints the length of a line  (record)
    * awk '{print length($0)}' /etc/passwd

### **sed**
* **Definition** 
    * A stream editor that performs operations on files and standard output
* **Usage**
    * sed + options + sed script + file
* **Example**
    * Replacing only the fourth occurrence per line in a file
  * sed 's/false/true/4' joke.json
    * to delete a particular line (line 5)
  * sed '3d' ~/Documents/sample_files?Code/helloworld.py
    * to delete pattern matching line in a file
  * sed '/fav/d' ~/Documents/sample_files/Code/helloworld.py
  
### Explaining the pipe (|)
* **Explanation**
  * The pipe is used to be able to chain commands or run multiple commands at a time. 
* **Examples**
  * ls | grep .txt
    * list all files in the home directory that are txt files.
  * cat access.log | grep Touka
    * prints the access log but only keeping the file containing the word Touka.
  * history | tail -10
    * prints the history of every command typed and keeps 
  
### Explaining the standard output 
* **Explanation** 
  * Overwrites the file, if file exits then it overwrites the file.
* **Examples**
  * cat part1.txt part2.txt > combined.txt
  * ls *.csv > csv-files.txt
  * head -n 15 access.log > first15.txt

### Explaining how to append output of a command to a file.
* cut -d ' ' -f3 access.log >> users.txt
* ls -l >> file-history.txt
* cat extra-users.txt >> users.txt