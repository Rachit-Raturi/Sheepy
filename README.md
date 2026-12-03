# Sheepy

A Python tool that translates simple POSIX shell (`dash`) scripts into equivalent Python 3 programs.

Built as a university project at UNSW to practise scripting in Python and shell, and working with regular expressions.

## Usage

```sh
python3 sheepy.py script.sh > script.py
python3 script.py
```

Sheepy reads the shell script named on the command line and prints the generated Python to standard output. It requires Python 3 and has no other dependencies.

## Example

Shell script (`example.sh`):

```sh
#!/bin/dash

# Greet the user and react to their answer
echo Hello $1
read answer

if test $answer = yes
then
    echo Great
else
    echo Unclear
fi

for fruit in apple banana cherry
do
    echo I like $fruit
done
```

Generated Python:

```python
#!/usr/bin/python3 -u

import subprocess
import sys

# Greet the user and react to their answer
print(f"Hello {sys.argv[1]}")
answer = input()

if answer == 'yes':
    print(f"Great")
else:
    print(f"Unclear")

for fruit in ["apple", "banana", "cherry"]:
    print(f"I like {fruit}")
```

Running the shell script and the generated Python with the argument `Rachit` and `yes` as input produces the same output:

```
Hello Rachit
Great
I like apple
I like banana
I like cherry
```

## Supported shell features

- `echo`, with `$variable` and positional arguments (`$0` to `$9`, translated to `sys.argv`)
- Variable assignment, including from positional arguments and backtick command substitution
- Comments
- `read`, translated to `input()`
- `cd`, translated to `os.chdir()`
- `exit`, translated to `sys.exit()`
- `if` / `elif` / `else` and `while`, using `test` conditions: string comparison (`=`, `!=`) and file tests such as `-f`, `-d` and `-e`
- `for` loops over a list of words
- External commands, translated to `subprocess.run()`
- Required imports (`sys`, `os`, `subprocess`, `glob`) are detected and added automatically

## How it works

Sheepy scans the script once to decide which imports the generated program needs. It then translates the script line by line. A dispatch function identifies each statement type from its leading keyword or a regular expression and hands it to a translator for that statement. Compound statements (`if`, `for`, `while`) read ahead to their closing `fi` or `done` and translate the body recursively, raising the indentation level as they go.

## Limitations

Sheepy is a line-by-line translator built on regular expressions rather than a full shell parser, so it covers a subset of the language. Not yet supported:

- The `[ ... ]` form of conditions (only `test` is handled)
- Numeric test operators (`-eq`, `-gt`, `-lt` and so on)
- `$(...)` command substitution and `$((...))` arithmetic (backticks are supported)
- Pipes, redirection, `&&` / `||`, functions and `case` statements
- Glob expansion in `for` lists
- Printing the output of external commands (it is captured rather than shown)
