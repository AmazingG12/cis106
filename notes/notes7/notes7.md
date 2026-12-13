## How to use each of the wildcards. Include 2 - 3 examples. You can use any command.
**Wildcard** *
* ls wildcardpractice/*random*-->words that contain the word random will appear in front of you 

* ls *.html ---> will show me on the files that end with html
 or 
*  ls post[123].html

*  mv *.{svg,jpg,png,raw} assets/images/ -->move a bunch of files to the directory
*  mv *.conf* config/ -->moving configuration files

**Wildcard** ?
 * mv post?.html pages/ -->That is the way you move all of them such as post1.html post2.html

* ls ./.??*-->list all the hidden files in the current working directory
 
 **Wildcard** []
* start with an uppercase character and have a number in the name  
  ls wildcardpractice/[A-Z]*[0-9]*

* Start with a vowel uppercae or lowercase 
* ls wildcardpractice/[[:punct:]]*
  

### How to use Brace Expansion to create entire directory structures. Include at least 2 examples

**Create a single directory level one**
mkdir -p music/{jazz,rap,rock}/{mp3files,videos,oggfiles}/new
![braceee](brace.1.png)

*tree -a ---> to see all the the hidden files as well*

**Another example of making a directory for the files**
*Level1*: mkdir -p {app,assets/{css,images},components,config,deploy,data,pages}
![move](movingfiles1.png)

![tree](tree.png)

