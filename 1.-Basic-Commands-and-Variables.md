## Date Command ##


open manual page
```
man date
```

```
date %F
```
> date: invalid date ‘%F’
(doesn't work)

```
date +%F
```
format needs `+` prefix according to manual


mkdir date +%F




## Variables and Command Substituion ##
```
hacdc=100
echo $hacdc
```
> 100

```
hacdc=$(date)
echo $hacdc
```
> Wed Nov  2 20:17:40 EDT 2016


```
dateFormatted=$(date +%F)
echo $dateFormatted
```
> 2016-11-02

```
mkdir $dateFormatted
ls
```
> 2016-11-02

```
rmdir 2016-11-02
```
```
mkdir $(date +%F)
ls
```
> 2016-11-02

read more:
 - http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_03_04.html (command substitution)
 - http://www.tldp.org/LDP/abs/html/commandsub.html


### Common Commands ###
#### `echo`
Prints to screen
```
echo "hello world"
```
> hello world

#### `>`
Redirects output to file
```
echo "hello world" > testfile
```

#### `cat`
Displays content of a file
```
cat testfile
```
> hello world

#### `grep`

Search some content
```
grep "blah" testfile
```
(no output, search is blank)
```
grep "hello" testfile
```
> **hello** world


### Piping

The `|` is a pipe to redirect the output from one command into another

```
cat /etc/passwd
```
Displays file

```
cat /etc/passwd | cut -d":" -f1
```
Pipes `cat` to `cut` then separates the text by `:` and shows only first chunk

```
cat /etc/passwd | cut -d":" -f1-3
```
Shows first 3 chunks

```
cat /etc/passwd | cut -d":" -f1 | sort
```

