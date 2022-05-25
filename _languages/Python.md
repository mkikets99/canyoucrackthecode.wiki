# Understanding Python the code
Here is a explanation for every section in Python code
## Pre-Initialization

```python  
from itertools import product
from collections import Counter
from re import search
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L1-L3)

This segment importing modules:

* `itertools.product`   - Function used to generate all posible combinations
* `collections.Counter` - Simple class to count characters
* `re.search`           - Function for RegExp search

```python
def replacer(str_to_change,ind,symb):
    return str_to_change[:ind]+symb+str_to_change[ind+1:]
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L5-L6)

This function simplify replacing symbol inside of string.

```python
def check_pos(item,rule,is_right):
    rm=not is_right
    for i in range(len(item)):
        if is_right and rule[i]==item[i]:
            rm=True
        if not is_right and rule[i]==item[i]:
            return False
    return rm
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L8-L15)

This function checks if inputs of key can be in that position.

- `item` - combination that must be checked
- `rule` - rule that must be applied to combination
- `is_right` - `Do i need to check if items is in right positions or not?`

When `is_right` is false then it will immediately return `False` when at least one number have same position as rule

```python
def check_count(item,rule,count,Pos=False):
    j=0
    for i in range(len(item)):
        j+=int((item[i] in rule) if not Pos else (item[i]==rule[i]))
    return j==count
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L17-L21)

This function checks if inputs of key have the same count of right positions as in rule.

- `item` - combination that must be checked
- `rule` - rule that must be applied to combination
- `count` - specifies how much items must be checked
- `Pos` - specify if check positions count or not (default: `False`)

```python
def check_and_exit(li,check="None"):
    if len(li)==1 :
        print("Result is:",li[0])
        exit(0)
    if len(li)==0 :
        print("Something wrong",check)
        exit(1)
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L24-L30)

Here we just checking if we found answer or it is already empty. If so: output info and exit application.

```python
key_length = int(input("Key length: "))
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L32)

Ask what is the length of the key.

```python
non_right = input("Code with no right: ")
if len(non_right) is not key_length :
    print("Wrong key lenght")
    exit(1)
elif search("[^0-9]",non_right) :
    print("Wrong key: key must be only with numbers")
    exit(1)
elif len(Counter(non_right).keys()) is not key_length :
    print("Wrong key: no repeating allowed")
    exit(1)
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L34-L43)

Ask for rule-code and check if coded is right.
This part repeats for every rule:

- `Code with no right number`
- `Code with ({key length}-2) right numbers and positions`
- `Code with ({key length}-2) right numbers but wrong positions` - 2 times
- `Code with ({key length}-1) right numbers but wrong positions`

Every code is checked for next rules:

1. Every code must be a same length as was provided earlier
2. Every code must be numerical. No alphabetic allowed
3. Every code must have unique numbers. No number repeats in one code allowed.

All of them saved in corresponding variable names:

- `non_right`
- `orpr`
- `orwp1` and `orwp2`
- `trwp`
  
```python
rep_sym='*'
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L90)

This defines replace symbol that will be used to configure rules to be more effective.

```python
for a in range(key_length):
    if orpr[a] in non_right:
        orpr=replacer(orpr,a,rep_sym)
    if orwp1[a] in non_right:
        orwp1=replacer(orwp1,a,rep_sym)
    if orwp2[a] in non_right:
        orwp2=replacer(orwp2,a,rep_sym)
    if trwp[a] in non_right:
        trwp=replacer(trwp,a,rep_sym)
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L91-L99)

Here we replacing all `nonright` numbers with `rep_sym` character to optimize rule check.

```python
if Counter(orpr)[rep_sym] > 2 :
    print("Wrong key: Rule is cracked")
    exit(1)
if Counter(orwp1)[rep_sym] > 2 :
    print("Wrong key: Rule is cracked")
    exit(1)
if Counter(orwp2)[rep_sym] > 2 :
    print("Wrong key: Rule is cracked")
    exit(1)
if Counter(trwp)[rep_sym] > 1 :
    print("Wrong key: Rule is cracked")
    exit(1)
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L101-L112)

This part checks if rules are not broken before going further.

## Work time
### Preparation
Now the magic begins, because now we need to apply one rule to optimize rules more.

```python
for a in range(key_length):
    if orpr[a] == orwp1[a] or orpr[a] == orwp2[a] or orpr[a] == trwp[a]:
        s=orpr[a]
        orpr=replacer(orpr,a,rep_sym)
        if s in orwp1 :
            orwp1=replacer(orwp1,orwp1.index(s),rep_sym)
        if s in orwp2 : 
            orwp2=replacer(orwp2,orwp2.index(s),rep_sym) 
        if s in trwp :
            trwp=replacer(trwp,trwp.index(s),rep_sym)
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L114-L123)

We must check if rules with wrong position (`orwp1`,`orwp2` and `trwp`) doesn't have a number with same position as in `orpr`.  
If it is, then this number can not be in result code and must be removed from every rule.

```python
left = ''.join([str(a) for a in range(10) if str(a) in orpr+orwp1+orwp2+trwp])
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L125)

When every rule is optimized, wee can generate a list with all numbers that can be used inside a code.

```python
all_codes = [a for a in map(''.join,product(left,repeat=key_length))]
all_codes = [a for a in all_codes if len(Counter(a).keys())==key_length]
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L127-L128)

Here will be generated all possible combinations. Because of this generator also generate combinations with repeating, there is a filter to eliminate all codes that cannot be as a result code.

### Process

```python
all_codes = [a for a in all_codes if check_pos(a,orpr,True) ]
check_and_exit(all_codes,"orpr")
all_codes = [a for a in all_codes if check_count(a,trwp,key_length-1) ]
check_and_exit(all_codes,"trwp(2)")
all_codes = [a for a in all_codes if check_count(a,orwp1,key_length-2) ]
check_and_exit(all_codes,"orwp1(2)")
all_codes = [a for a in all_codes if check_count(a,orwp2,key_length-2) ]
check_and_exit(all_codes,"orwp2(2)")
all_codes = [a for a in all_codes if check_count(a,orpr,key_length-2,True) ]
check_and_exit(all_codes,"orpr(2)")
all_codes = [a for a in all_codes if check_pos(a,trwp,False) ]
check_and_exit(all_codes,"trwp")
all_codes = [a for a in all_codes if check_pos(a,orwp1,False) ]
check_and_exit(all_codes,"orwp1")
all_codes = [a for a in all_codes if check_pos(a,orwp2,False) ]
check_and_exit(all_codes,"orwp2")


print(len(all_codes),(all_codes))
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/python/canyoucrackthecode.py#L130-L148)

The process is quite simple:

1. We need to eliminate all codes that doesn't have at least 1 `orpr` rule confirmation  
(`At least one number must be at right position`)
2. We are checking if count of numbers in code from rule `trwp` are equal to rule count  
(`If lenght is three, then there is 2 right numbers`)
3. We are checking if count of numbers in code from rule `orwp1` are equal to rule count  
(`If lenght is three, then there is 1 right numbers`)
4. We are checking if count of numbers in code from rule `orwp2` are equal to rule count  
(`If lenght is three, then there is 1 right numbers`)
5. We are checking if count of numbers in code from rule `orpr` are equal to rule count  
(`If lenght is three, then there is 1 right numbers with right position`)
6. We are eliminating all codes where at least one granted number is in `trwp` position  
(`If granted number is in position where it cannot be that this is wrong combination`)
7. We are eliminating all codes where at least one granted number is in `orwp1` position  
(`If granted number is in position where it cannot be that this is wrong combination`)
8. We are eliminating all codes where at least one granted number is in `orwp2` position  
(`If granted number is in position where it cannot be that this is wrong combination`)

After each operation there is a call for `check_and_exit` function to end work earlier if result is founded.

If after all work there is no exit, applications print out amount of combinations left and those combinations.
