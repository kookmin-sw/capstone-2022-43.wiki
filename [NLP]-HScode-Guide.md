# HScode Guide

## Overview
This documents provide description of HScode python files.

## HScode
### Meaning of HScode
Item classification code that comprehensively classifies foreign trade transaction products according to the international unified product classification system.  
#
### Code configuration
* Implement HScode using linked list
* In HScode, the contents are subdivided for every even number. So, Even-numbered HScode are stored in the linked list.
```
Example

01 - Live animals

0101 - Live horses

010121 - Live horses(Pure-bred breeding)
```
* HScode linked list is composed of **hscode_node**, and attributes of **hscode_node** are as follows.

|Atttibute name|Atttibute type|Explanation|
|---|---|---|
|code|variable|HScode|
|data|variable|Meaning of HScode|
|sub|variable|HScode of subcategory|
|prev|variable|Previous HScode|
|next|variable|Next HScode|

#
### How to use
1. Install [python](https://www.python.org/downloads/)

2. Clone project
```shell
git clone https://github.com/kookmin-sw/capstone-2022-43
```

3. 


### Running time
* Under about **0.01** seconds