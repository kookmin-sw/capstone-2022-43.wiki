# HScode Guide

## Overview
This documents provide description of HScode python files.

## HScode
### Meaning of HScode
Item classification code that comprehensively classifies foreign trade transaction products according to the international unified product classification system.  
#
### Code configuration
* HScode is implemented as a linked list.
* In HScode, the contents are subdivided for every even number. So, Even-numbered HScode are stored in the linked list.
```
Example

01 - Live animals

0101 - Live horses

010121 - Live horses(Pure-bred breeding)
```
* HScode linked list is composed of **hscode_node**, and attributes of **hscode_node** are as follows.

| Attribute name| Attribute type| Description|
|:---:|:---:|:---:|
|code|variable|HScode|
|data|variable|Meaning of HScode|
|sub|variable|HScode_node of subcategory|
|prev|variable|Previous HScode_node|
|next|variable|Next HScode_node|
|get_code|method|Get HScode|
|get_data|method|Get meaning of HScode|
|get_sub|method|Get HScode_node of subcategory|
|get_prev|method|Get Previous HScode_node|
|get_next|method|Get Next HScode_node|
|set_sub|method|Set HScode_node of subcategory|
|set_prev|method|Set Previous HScode_node|
|set_next|method|Set Next HScode_node|

* HScode linked list has the following attributes.

| Attribute name| Attribute type| Description|
|:---:|:---:|:---:|
|root|variable|Starting point of linked list|
|code_to_data|method|Change the input HScode to meaning of HScode|
|data_to_code(not implemented)|method|Change the input word to HScode|

* Unimplemented functions will be added after word expansion

#
### How to use
1. Install [python](https://www.python.org/downloads/) (Depending on your computer's OS)

2. Clone project
```shell
git clone https://github.com/kookmin-sw/capstone-2022-43
```

3. Enter the cloned project folder and run to the Python file
```shell
cd .../capstone-2022-43/HScode/
python hscode_request.py [parameter]
```
###### Parameter can receive HScode from 1 to 6, and word input will be possible later
#

### Running time
* Under about **0.01** seconds