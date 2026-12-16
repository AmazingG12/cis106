## grep
* **Usage**
GREP as the search button on your computer. It helps you find specific words or sentences inside files.

* **Formula**
  * `grep+option+search criteria+files`

* **Examples**

`man ls | grep "all"`

`-a`-almost all does not include the .. and single period .

`man ls | grep "comma"`
`-m` ---> comma

  * `man wc | grep "lines"` or "line" will display all the command that display lines

  * ` ls -lA ~  | grep "^-" | wc -l` display the number of line



What it does

*Finds John*
`grep "John" names.txt`


*Finds John regardless of uppercase/lowercase*

`grep -i "john" names.txt*`

*Shows lines that DON'T contain John*

`grep -v "John" names.txt`

![grep](grep.png)

## awk
* **Usage**
  * reads information from a file, organizes it, and finds exactly what you're looking for.

* **Formula**
  `awk+options+{awk command}+file+file to save(optional)`

* **Examples**
![picture](awk.png)

* `awk -F":" '{print $1,$NF}' /etc/passwd` display last field

* `awk -F":" '{print $1}' /etc/passwd` display the first field of the etc file 
* `awk -F":" '{print "The user "$1,"logs in with: "$NF,"and its home dir is: "$6}' /etc/passwd` display the user in one line look for it





## sed
* **Usage**
*SED stands for Stream Editor*
  * Find specific words or text.

  * Replace words with different words.

  * Delete lines from text.

  * Make changes to files automatically.


* **Formula**
`sed+options+sed script+file`

* **Example**
* If you want to go to your home directory you can use:
*Create a file*
`echo "I love cats" > pets.txt`

*Now replace cats with dogs:*

`sed 's/cats/dogs/' pets.txt`

*You'll see*
I love dogs







`ls -Am ~ >> file_report.txt`append the out to file_report.txt
 cat file_report.txt display content

`>>` append the output `insert file name`


*Explain how to use the pipe (|) for redirecting the output of a command to another. Include at least 3 examples*
**Purpose**
*sends that list to the next command*


  * `ls -lA ~ | grep "^-"` it will display all the regular files(entries) that begin with `-` not the directories
  * `ls | wc -l` the sends the list to the counting command which displays the number of entries listed

* `cat store.txt. | sort | uniq`

`awk -F: '{print "The user "$1,"logs in with: "$NF,"and its home dir is: "$6}' /etc/passwd | grep "/bin/bash"`

`awk -F":" '{print $1" = "$NF'} /etc/passwd | grep "/bash/bash"`<---shows only the list of users log into the system who login shell is bash/bash

* Using grep, display a list of users who can log in to the system. That would be any user whose login shell is /bin/bash so you can basically attach to grep
  
* displays the contents of the file
* sorts the name alphabetically
* uniq removes duplicates lie sorting first groups identical lines together 
* the pipe connects two or more commands using multiple pipes


*Explain how to save the output of a command to a file (>). Include at least 3 examples*

**Purpose** 
*Saves command output*
*Overwrite existing contents*
*Creates a new file and no it does not add output at the end*

`command > filename`

*command*: The command you want to execute
*>*: Redirects the commands output to a file
*filename*:the file where the output will be saved

`date > datetime.txt`
*date* displays the current date and time
`>` redirects the output to datetime.txt

`pwd > location.txt`

*pwd* displays the current working directory
`>` saves the output in location.txt


Explain how to append the output of a command to a file. Include at least 3 examples

**Purpose**
Unlike `>` the `>>` operator does not overwrite the existing contents . Instead it adds the new output to the end of the file

`>>`
* adds commands output
* preserves them
* creates new file
* Adds output at the end
* Risk of losing existing data No , not from the redirection itself
  
1. `command >> filename`

*command*: The command you want to execute
`>>`: Appends the command's output to a file
*filename*: the file where the output will be added

*If the file already exists, its existing content are preserved.If the file does not exist it will be created*

2. `pwd >> location.txt`
*The current directory path is added to the end of the file*

3. `date>> datetime.txt`
*the new date and time are added to the file preserving previously saved dates and time*

`man 5 passwd` manpage for the etc tell you how many count 