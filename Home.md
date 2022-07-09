***
# masking/unmasking _simple code_


### Table of Contents  
* [Introduction](#intro)  

* [Variables Description](#var)    

* [Packages](#pac)

* [The code](#code)    

***
<a name="intro"/>

### introduction
>data masker/unmasker using python language
> 
>this code will give you an overview of he masking process by converting csv files into masked csv files using simple equation on an ASCII code
***
<a name="var"/>

### variables discerption

variable   | description
-----------|------------------------------
try_again  | variable to keep the loop working until writing the exact csv file name 
csv_file   | csv file input
csv_array  | an array to save the csv file
a1         | first array to save every masked character in the loop
a2         | second array to save the characters as strings from the outer loop  
a3         | third array to save objects
dataframe  | to save the array as data frame
cond       | to keep the while loop working until getting 0 input 
***
<a name="pac"/>

### packages 
* numpy
* csv
* pandas
* os.path
***
<a name="code"/>

### the code 

1. #### masking method
```python

def masking(csv_array):
    a1 = []
    a2 = []
    a3 = []
    for i in csv_array:
        for j in i:
            for char in j:
                masked = chr(ord(char)+1)
                a1.extend(masked)
            a2.extend([''.join(a1)])
            a1 =[]
        a3.append(a2)
        a2 = []
    dataframe = pd.DataFrame(a3) 
    return dataframe.to_csv(r"{}\{}.csv".format((input("What is the path of your new file? : ")),(input("what is the name of the file? : "))))


```
2. #### unmasking method
```python
def un_masking(csv_array):
    a1 = []
    a2 = []
    a4 = []
    for i in csv_array:
        for j in i:
            for char in j:
                un_masked = chr(ord(char)-1)
                a1.extend(un_masked)
            a2.extend([''.join(a1)])
            a1 =[]
        a4.append(a2)
        a2 = []
    dataframe = pd.DataFrame(a4) 
    return dataframe.to_csv(r"{}\{}.csv".format((input("What is the path of your new file? : ")),(input("what is the name of the file? : "))))
```


