# Final Notes

## Question Submission

1. Answer the following
   1. How to clone a github repository
   * Command: git clone https://github.com/"username"/"repository"
   * **Example** 
   git clone https://github.com/L33honcho/cis106
   
   2. How to use the git commands
    * **Usage** 
    * git + command
    * **Example**
    * git pull
      * pulls repository thats been cloned
    * git add .
      * stages new, modified, or deleted files in your current directory
    * git commit -m "description"
      * saves as a permanent snapshot in your local repository history -m is the message
    * git push
      * pushes the files to repository
    
    3. How to write a markdown file that contains images and proper formatting
    * **Answer/example**
     ![file](file.png)

     4. How to convert a markdown file to PDF
    * While in vscode and with the extension installed and enabled for Markdown PDF by yzane. You can right click anywhere in the .md file and scroll down to markdown pdf. export to pdf.
    * ![markdown_pdf](markdown_pdf.png)

2. How to compress (zip) a directory/folder in Debian
   * **Usage**
     * gzip + file name
   * **Example**
   * gzip File.txt
   * gzip file1.txt file2.txt file3.txt

3. What are absolute paths and relative paths?
   * **Definition relative path**
     *  The location of a file starting from the current working directory or a directory that is located inside the current working directory.
     *  **Example**
        *  Downloads/song.mp3
  * **Definition absolute path**
    * The location of a file starting at the root of the file system
      * **Example**
        * /home/lam/Downloads/song.mp3
        * ![example](example.png)

3. How to work with the manual pages?
   * man is used as an interface to the system reference manuals
   * **Example** 
     * man ls
       * Is the manual for listing directory contents
     * ![man_ls](man_ls.png)

4. How to parse for specific words in the manual page
   * Using the man command with the command you want the manual for then piping it with grep to find specific words.
   *  **Example** 
      *  man date | grep "hour"
         *  looks for word in the man page for date that says hour
      * ![man_date_grep](man_date_grep.png)

5. How to redirect output (>,>>,and|)
   * The redirection of files can only occur if the file exists in the directory it can be overwritten by another file.
   * **Example** 
     * cat part1.txt part2.txt > combined.txt
       * displays the lines in the two text files and combines them together to make a file called combined.txt.
   * Appending the files means to add more to a file instead of overwriting its content. 
     * **Example**
       *  ls -l >> file-history.txt
       *  long list the files and directories and combines them into a new file called file-history.txt
    * The pipe allows you to redirect the standard output of a command to the standard input of another.
      * **Example**
        * cat /var/log/auth.log | grep "failed passwords"

6. How to append the output of a command to a file?
   *  If a file exists then you can append it to a new output without overwriting existing lines, if it doesn't exist the shell creates it for you.
   * **Example** 
      *  ls -Am ~ file_report.txt
         *  list all the files in the home directory and appends it with the new file called file_report.txt
      * ![append](append.png)

7. How and when to redirect the output of a command to another (pipes)?
    * Pipes are used to chain more commands instead of having to use one command and read it into another. 
    * It can be used whenever a command produces more output than you want to read. It allows you to narrow down the output to make it easier to find what your looking for. 
    * **Example** 
      * man date | grep "hour"
        * Uses the manual page for date to only find the word hour.

8. How to use echo and output redirection to create a new file that contains some text?
   * You would type the command in the shell of whatever it is your looking to find or do then save it to an output or append it. 
     * **Example**
     * echo "All the files in my home directory" >> file_report.txt.
       * It prints all the files in my home directory and creates a file called file_report.txt and then you could write a command to take all the files in the home directory and append it into the file. 

9. How to use brace expansion?
    * Brace expansion would be used by creating a directory and then using the brace and commas to create another directory inside the one created and using commas to add on more directories. 
      * **Example** 
        * mkdir example_site/{assets,docs,scripts}
          * creates a directory called example_site and then makes directories inside called assets, docs, scripts

10. How to script a simple "hello world" shell script
    * Inside of a text editor you would save it whatever you want to save it as then type out  #!/bin/bash
    echo "hello world"

11. Write for each of the following commands include a definition,syntax/formula/usage
   #### 1.  **awk**
* **Definition**
    * Is a scripting language used for processing and displaying text.
* **Usage**
    * awk + options + {awk command} + file + file to save (optional)
*  **Example**
   *  awk -F '{print $1," = ",$NF}' /etc/passwd
      *  prints first and last field of the passwd
   *  awk -F: '{print NR,$1,$3}' /etc/passwd 
      *   Print the first and 3 field with line number
  #### 2. **cat**
* **Definition**
  * Used for displaying the content of a file
* **Usage**
  * cat + option + file(s) to display
* **Examples**
  * cat ~/Documents/sample_files/Code/helloWorld.py
    * Display the content of a file located in ~Documents/sample_files/
  * cat -5 ~/Documents/sample_files/Code/helloWorld.py
    * Display the content of a file with 5 lines 
   #### 3. **cp**
* **Definition**
  * copies files/directories from a source to a destination
* **Usage**
  * cp + file to copy 
* **Examples**
* cp Downloads/wallpapers.zip Pictures/
    * copies a file
* cp Downloads/wallpapers/* ~/Pictures/
    * to cpy the content of a directory to another directory
  #### 4. **cut**
* **Definition**
  * Is used to extract a specific section of each line of a file and display it to the screen.
* **Usage**
  * cut + option + file(s)
* **Examples**
  * cut -b 1-5 usernames.txt
    * Cut a range of bytes per line
  * cut -d ':' -f1,7 /etc/passwd
    * Display a list of all the users in your system with their login shell
   #### 5. **grep**
**Definition**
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
   #### 6. **head**
**Definition**
  * Displays the top N numbers of lines of a given file, default it prints the first 10 lines.
* **Usage**
  * head + option + file(s)
* **Example**
  * head ~/Documents/Book/dracula.txt
    * Display the first 10 lines of a file
  * head -v -n 7 Json/joke.json
    * Display the name of the file in the output
   #### 7. **ls**
**Definition**
  * List directory content
* **Usage**
  * Used for listing the content og a given directory or file/directory itself.
**Examples**
  * List everything in long listing format
    * ls -la
  * list all the files in a given directory sorted by last modified
    * ls -t ~/Documents
   #### 8. **man**
* **Definition**
    * Shows/displays the manual page for a given command.
* **Usage**
    * 'man' + 'option'
* **Example**
    * man -a intro
      * displays all available intro manual pages contained within the manual.
    * man echo 
      * open the man page for the echo command
    #### 9. **mkdir**
* **Definition**
    * Is used for creating a single directory or multiple
* **Usage**
    * A directory is created by typing mkdir + the name of the directory.
* **Examples**
    * mkdir cis106/NOTES
        * A directory made inside of the cis106 directory called NOTES
    * mkdir leo/classes/assignments
      * Theres a directory called assignments thats created inside the directory classes
    #### 10. **mv**
* **Definition**
  * moves and renames directories 
* **Usage**
* type the name of the file/directory to move and the name of the file or directory to be moved to.
* **Formula**
* mv + source + destination
* **Examples**
* mv Downloads/homework.pdf Documents/
    * to move a file from a directory to another using relative path
* mv games/ wallpapers/ rockmusic/ /media/student/flashdrive/
    * move multiple directories/files to a different directory
    #### 11. **tac**
 * Is used for displaying the content of a file in reverse order.
* **Usage**
  * tac + option +file(s) to display
* **Examples**
  * tac ~/Documents/sample_files/Code/helloWorld.py
    * Display the content of a file located in Documents/sample_files/ in reverse order
  * tac ~/Documents/sample_files/Code/helloWorld.py ~/Documents/sample_files/Code/helloWorld.sh
    * Display the content of multiple files in reverse order
    #### 12. **tail**
**Definition**
  * Displays the last N number of lines of a given file, default it prints the last 10 lines.
* **Usage**
  * tail + option + files(s)
* **Example**
  * tail -n 5 Txt/{dracula,war-and-peace}.txt
    * display the first 5 lines of multiple files
  * tail -l ~/cis106/ | tail -n 2
    * Display a given number of lines of the output of a given command
    #### 13. **touch**
* **Definition**
* used for creating files
* **Usage**
* A file is created by typing touch + the name of the file to be created.
* **Formula**
* touch + name of file
* **Examples**
* touch list 
    * create a file called list
* touch list_of_cars.txt script.py names.csv
    * created a few files
* touch Downloads/games2.txt
    * creating a file using relative path assuming 