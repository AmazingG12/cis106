## Final_exam_study_notes

### 1. How to clone a GitHub repository
* **Command:** git clone repositoryurl
![clone](q1.png)


### 2. How to use the git commands
    A.`git pull`: *** Downloads the latest changes***
    b. `git add .`: ***add files***
    C. `git commit -m PUT A DESCRIPTION`: ***commit changes***
    D. `git push `: ***uploads the committed changes***


### 3. How to write a Markdown file that contains images and proper formatting



### 4. How to convert a Markdown file to PDF
**Command:** `touch gilda_Hernandez_practice-test.md`

### 5. How to compress (zip) a directory/folder in Debian


### 6. What are Absolute paths and relative paths? (provide examples with commands. For example,
creating a file using an absolute path.)


### 7. How to work with the manual pages (man command)?


### 8. How to parse (search) for specific words in the manual page


### 9. How to redirect output (>, >>, and |)


### 10. How to append the output of a command to a file


### 11. How and when to redirect the output of a command to another (pipes)


### 12. How to use echo and output redirection to create a new file that contains some text

### 13. How to use wildcards (For copying and moving multiple files at the same time)

### 14. How to use brace expansion (For creating entire directory structures in a single command)


### 15. How to create a simple “hello world” shell script


### 16. How to use variables in a shell script

### 17. For each of the following commands, include a definition, syntax/formula/usage/, and 2 - 5

### a. awk
* **Definition:**
A text processing command used to search extract and manipulate information from file .It is especially useful for working with columns and fields
`$1`=first field
`$2`=second field
`$0`=entire line
`-f`=specifies a field separator
`NR`=Current line number
**Examples**
 * awk `{print $2}` projects.txt=Displays the second field from every line.

* awk `{print $1,3}` projects.tx=displays the first and third fields from each line

* awk -F,`{print $1}` projects.csv=uses commas to separate field and displays the first field

### b. cat
* **Definition:**
Displays file contents, combines files and create files using redirection
**Examples**
* `cat file4.txt file3.txt`=Displays the contents of both files
* `cat file4.txt file3.txt > combined.txt`=Combine both files and saves the results in combined.txt
* `cat > newfile.txt`=allow you to type text into a new file

### c. cp
* **Definition:**
copies files and directories from one location to another
* `-r`=copy directories recursively
* `-v`=display copied files

**Examples**

`cp *.txt Documents/` =copes every .txt file in the current directory into Documents

`cp -r Projects/ Back/`=copies the project directory and its contents into backup

`cp labs.txt Projects/ `= copies notes.txt into project

### d. cut
* **Definition:**
cut extracts specific sections from lines of text. It can select character bytes or fields.Useful containing columns separated by delimiters.
`-c`=select characters
`-d`=specify a delimiter
`-f`=select fields
**Examples**

*Jayjay,20,computer science*
*Santana,20,Networking*
* `cut -d',' -f1 worker.csv`= -d',' tell cut to use a comma as the delimiter.The -f1 option selecrs the first field
* `cut -d',' -f1,3 worker.csv`=displays first and third fields: work names and majors

### e. grep
* **Definition:**
searches files or commands output for line containing a specific word , phrase or pattern.
* `i`=ignore capitalization
* `-n`=display line number
* `-v`=display line that do not match
**Examples**

* grep "linux" pages.txt`=Searching for a word where it will display lines containing Linux

* `grep -n "linux" pages.txt`=Display matching line with their line numbers
* grep -r "linux" Doucments/=searches all files in Documents and its subdirectories

### f. Head
* **Definition:**
head displays the beginning of a file 
**Examples**

* `head -n 15 log.txt=displays`=display the first 15 lines

* `


### g. ls
* **Definition:** list all the files
  * `-l`=long listing format
  * `-a`=show hidden files
  * `-t`= Sort by modification time

### h. man
* **Definition:**Display the manual page which provides syntax options when available
**Examples**
  * `man ls`=search for keyword in the manual
  * `man mkdir`=open the mkdir manual
  * `man cp`=open the cp manual

### i. mkdir
* **Definition:**creates new directories
**Examples**
  * `mkdir GILDA`=creates a directory name Gilda
  * `mkdir -p gilda/santana/martin`= creates nest directory including missing parent directories.
  * `mkdir folder{1..5}`=creates numbered directories folder 1 through5
### j. mv 
* **Definition:**

**Examples**

### k. tac
* **Definition:**
**Examples**
### l. tail
* **Definition:**
**Examples**
### m. touch
* **Definition:**
**Examples**
### n. tr
* **Definition:**
**Examples**
### o. tree
* **Definition:**
**Examples**