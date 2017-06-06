# Prepare Sublime Text for C++ programming

We will write a C++ code in `Sublime Text` and try to run this code from Sublime Text. The program output will be shown in Ubuntu's  default `Genome Terminal` . 

Open Sublime Text Editor.
Go to `Tools->Build System->New Build System` . An `untitled.sublime-build` file will open . Now delete everything form this file and past the following code in that file.

```python
{
  "cmd": ["g++", "$file", "-o", "${file_path}/${file_base_name}"],
  "file_regex": "^(..[^:]*):([0-9]+):?([0-9]+)?:? (.*)$",
  "working_dir": "${file_path}",
  "selector": "source.c, source.c++, source.cxx, source.cpp",
  "variants":
  [
      {
          "name": "Run",
          "shell": true,
          "cmd": ["gnome-terminal -e 'bash -c \"${file_path}/${file_base_name};echo;echo;  echo Press ENTER to continue; read line;exit; exec bash\"'"]
      }
  ]    
}
```  
Named this file say `cpp.sublime-build` and save it.

Now go to `Tools->Build System` and select `cpp` from the list. 

Now,  

* To compile program press `Ctrl + Shift + b` and select `cpp` 

* To run program press `Ctrl + Shift + b` and select `cpp Run`

My hello world test

![Sublime Text 3](https://github.com/menon92/Competitive-programming/blob/master/sublime.png)


**Happy Coding :) **
