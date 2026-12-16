## cat
* **Usage**
Display the content of the file 
Shows what is written inside a file

* **Formula**
  * `cat+option+files to display`

* **Examples**
* Make sure your file works
  * cat access.log 

**cat /etc/passwd**
  ![cat](cat.example.png)

  **Display the content of a file with line numbers**
* cat -n(this is the option) ~/documents/sample_files/code/helloWOrld.py
  
**Shows file with line number and any file that ends with $**
  
 * cat -nE /etc/passwd
  
![cattt](cat.png)

## tac
* **Usage**
Displays in reverse order
starting with the last line
* **Formula**
  * `tac+option+files to display`
  * `tac filename`

* **Examples**
*Display the content of multiple files om reverse order*
  * tac ~/Documents/sample_files/code/helloworld.py ~/Documents/sample_files/code/helloworld.py

## head
* **Usage**
Displays the top N which stands for number of lines of given file. By default it prints the first 10 lines.

* **Formula**
  * `head+option+files`
  

* **Examples**
* head homework.txt
**first user**
  * head -1 homework.log
**first 15 places** simple as that 
  * head -v -n 15 homework.log

![head](head.png)
* 

## tail
* **Usage**
Display the last N number of lines of a given file. By default it prints the last 10 lines . 
Shows the last 10 lines of a file.

* **Formula**
  * `tail+option+file`

* **Examples**
  * Display the last 10 lines of a file*
tail ~/Documents/samples_files/
**lastuser**
tail -l homework.log

![tailss](tails.png)


## cut
* **Usage**
The cut command is used to extract a specific section of each line of a file and display it to the screen.Takes out specific parts of information from a file

* **Formula**
  * `cut+option+files`

* **Examples**
*Display a list of all the users in your system*
  * cut -d":" -f1,7 /etc/passwd
  * -d specifies the delimiter to use
  * ':' is the separator
  * -f1,7 specifies that for every line in /etc/passwd. the first and seventh field should be cut
or 
  * cut extracts information from the file
  * -d' ' uses spaces to separate the fields.
  * -f 5,7 selects the username and endpoint
  * --output-delimiter=' accessed: ' puts the words `accessed:` between the two fields. 
This should display the username followed by the endpoint they accessed.

`cut -d ' ' -f 4 access.log` <--- displays the end users name


`cut -d ' ' -f 3 access.log` <---- displays the start username only 

`cut -d ' ' -f 3,4 access.log` <--- show start and end username at the sane time


**List usernames**
  * cut -d ' ' -f 5 homework.log 
  User and endpoint
  * cut -d ' '-f 5,7 --output-delimiter= ' access.log
  * 
**More example**
![cut](cut.png)


## sort
* **Usage**
  The sort command is used for sorting files.
  Puts lines of text in order, usually alphabetically.

* **Formula**
  * `sort+option+file`

* **Examples**

  Sort a file
  * sort users.lst
  * sort students.txt
  **sort by username**
  * sort -k3,3 homework.log -o sorted_log_by_river.log
 **sort by endpoint**
  * sort -k4,4homework.log -o sorted_log_by_river.log
 **sort by saving file output without using akw commands**
  * sort -k3 access.log -o sorted_access_log_by_uname.log or endpoint.log


sort = sorts the log entries.

-k4 = sorts alphabetically by the fourth field (endpoint).

access.log = original file.

-o = saves the sorted results.

sorted_access_log_by_endpoint.log = new output file.


Uses -k3 to sort by username.(begining name)



![sort](sort.png)



## wc
* **Usage** 
 The command is used for printing the number of lines , character and bytes in a file. It basically counts thing in a file like line words and characters


* **Formula**
  * `wc+option+files`
* **Examples**
  *Display the number of characters in a file*
  * wc -m users.txt
  *Displays how logs the file contains/Count logs* 
  * wc -l users.txt
   *Display the number words in a file*
   * wc -w users.txt
   
