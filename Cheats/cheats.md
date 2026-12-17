# Cheat sheet

## My Repository Configuration
git config --global user.name "l33honcho"
git config --global user.email "lmaldonado53101@students.pccc.edu"

ssh-keygen -t ed25519 -C "lmaldonado53101.students.pccc.edu:
cat ~/.ssh/id_ed25519.pub

cd
git clone git@github.com:L33honcho/cis106

### Markdown cheat
* ![markdown_cheat](markdown_cheat.png)
* <hr> (creates a line break preview to view)

### Scripting notes

  * ***Steps to Scripting***
    1. Open the genome editor.
    2. save the file script.sh
    3. The first line has to be the interpreter. In this case of bash its: #!/bin/bash
    4. The rest of the script includes the commands you want the shell to execute when the file is run. 
    5. To run the script, the command is bash /path/to/script/script_name.sh

* ***Example***
  #!/usr/bin/env bash
numb_tasks=10
dob="01/01/2001"
email="test@test.com"
echo "Good morning, Today is DAY. You have $numb_tasks "tasks to complete."
echo "Your username is: $USER. You were born on dob."
echo "Your email address is: $email"

<hr>

### Navigating filesystem

***ls**
* **Definition**
  * List directory content

**pwd**
 * **Definition**
   * Print name of current/working directory

 **cd**
  * **Definition**
    * Changes the current working directory. In other words, moves around you
![ls_command_cheat](ls_command_cheat.png)

<hr>

### Bash shortcuts/Commands
* whoami- shows username
* uptime- shows how log system is running
* hostname- shows the systems hostname
* top- show an interactive display of running process/application
* free- display the amount ram/memory used and free
* date- displays current date and time
* df- display the amount of disk space availabel/used on entire file
* du- displays the amount of space used by speicific files or directories
* uname- shows teh basic information about the system 
![uname_commands](uname_commands.png)
![bash_shortcuts1](bash_shortcuts1.png)
![bash_shortcuts2](bash_shortcuts2.png)
![bash_shortcuts3](bash_shortcuts3.png)

<hr>

### Managing files

* mkdir
### Definition
* Is used for creating a single directory or multiple 

* touch
### Definition
* used for creating files

* rm 
### Definition
* removes files

cp
### Definition
* copies files/directories from a source to a destination

mv
### Definition
* moves and renames directories 

![managing_files](managing_files.png)

<hr>

### Wildcards

![WILDCARD](WILDCARD.png)
* (*) wildcard
  * ls Downloads/*
    * list all the files in a given directory

  * ls Downloads/*.txt
    * list all the text files in a given directory
  
  * ls Downloads/f*.txt
    * list all the text files in a given directory that start with f

  * ls *file*
    * list all the files that contain the word file in the name
![example_*](example_*.png)

* ? wildcard
  * ls ./.?? 
    * list all hidden files in current working directory
  * ls ../.??*
    * list all the hidden files in the parent directory
  * ls b??k*
    * list all the files that have 2 characters in the file name between b and k
  * ls f?l*
    * list all the files that have single character between letters f and l
  * ls *.?? 
    * list all the files with a 2 letter file extension

* [] wildcard
  * ls f[aeiou]*
    * match all files that have vowel after letter f
  * ls f[!aeiou]
    * match all files that do no have a vowel after the letter f
  * ls f[a-z]*
    * match all files that have a range of letters after f
![brace_exp](brace_exp.png)
![brace_exp2](brace_exp2.png)
![brace_exp3](brace_exp3.png)

<hr>

### Handling Text files

* **cat**
* **Definition**
  * Used for displaying the content of a file
* **Usage**
  * cat + option + file(s) to display

**tac**
* **Definition**
  * Is used for displaying the content of a file in reverse order.
**Usage**
  * tac + option +file(s) to display

**head**
* **Definition**
  * Displays the top N numbers of lines of a given file, default it prints the first 10 lines.
* **Usage**
  * head + option + file(s)

**tail**
* **Definition**
  * Displays the last N number of lines of a given file, default it prints the last 10 lines.
* **Usage**
  * tail + option + files(s)

**cut**
* **Definition**
  * Is used to extract a specific section of each line of a file and display it to the screen.
* **Usage**
  * cut + option + file(s)
![cut_example](cut_example.png)
### **paste**
* **Definition**
  * Used for joining files horizontally in columns
* **Usage** 
  * paste + option + files

**sort**
* **Definition**
  * Sorts files, supports sorting alphabetically, in reverse order, by number, and by month
* **Usage**
  * sort + option + file

**wc**
* **Definition**
  * Used for printing the number of lines, characters and bytes in a file
* **Usage**
  * wc + option + file

**grep**
* **Definition**
    * Used to search text in a given file.
* **Usage**
  * grep + option + search criteria + file(s)
![grep_options](grep_options.png)
![grep_complex](grep_complex.png)

 **awk**
* **Definition**
    * Is a scripting language used for processing and displaying text.
* **Usage**
    * awk + options + {awk command} + file + file to save (optional)
![awk_variables](awk_variables.png)
![examples_awk](examples_awk.png)
![examples_awk2](examples_awk2.png)
**sed**
* **Definition** 
    * A stream editor that performs operations on files and standard output
* **Usage**
    * sed + options + sed script + file
![examples_sed](examples_sed.png)
![examples_sed2](examples_sed2.png)
![examples_sed3](examples_sed3.png)