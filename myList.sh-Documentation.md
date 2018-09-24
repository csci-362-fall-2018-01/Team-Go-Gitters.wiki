This page will show the progression of the myList.sh team project

Initially we looked at how to iterate through a directory with this bash script
```
#!/bin/bash
cd ..
for dir in linux/*; do
       echo $dir;
       done
```
this only prints out the files to console

So then we decided to use the pipe command to pipe the results of the `ls` command to a `.html` file
```
ls > myList.html
```

[Back to wiki home](https://github.com/csci-362-fall-2018-01/Team-Go-Gitters/wiki)