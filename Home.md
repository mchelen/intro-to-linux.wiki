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
```
cat
```
Shows the content of a file on screen
```
cat filename
```

```
grep
```
Search some content
```
grep filename
```

