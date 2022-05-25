# Understanding Javascript the code
Here is a explanation for every section in Javascript code
## Pre-Initialization

https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L2-L3

This segment importing modules:

* lodash        - Library for working with arrays
* readline-sync - Simple library to read input from user

https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L5-L15

This function generating all posible conbinations of given lenght and symbols by using recursion.

https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L5-L15

Here we just checking if we found answer or it is already empty. If so: output info and exit application.

https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L5-L15

This function checks if inputs of key can be in that position.

- `item` - combination that must be checked
- `rule` - rule that must be applied to combination
- `is_right` - `Do i need to check if items is in right positions or not?`

When `is_right` is false then it will immediately return `false` when at least one number have same position as rule

https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L33-L39

This function checks if inputs of key have the same count of right positions as in rule.

- `item` - combination that must be checked
- `rule` - rule that must be applied to combination
- `count` - specifies how much items must be checked
- `Pos` - specify if check positions count or not (default: `false`)

https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L41

Ask what is the length of the key.

https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L42-L53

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

- `nonright`
- `orpr`
- `orwp1` and `orwp2`
- `trwp`
  
https://github.com/mkikets99/canyoucrackthecode/blob/95ab7deaf974eabb608730342e568843b5e016d5/javascript/index.js#L117

This defines replace symbol that will be used to configure rules to be more effective.

https://github.com/mkikets99/canyoucrackthecode/blob/95ab7deaf974eabb608730342e568843b5e016d5/javascript/index.js#L121-L132

Here we replacing all `nonright` numbers with `rep_sym` character to optimize rule check.

https://github.com/mkikets99/canyoucrackthecode/blob/95ab7deaf974eabb608730342e568843b5e016d5/javascript/index.js#L134-L150

This part checks if rules are not broken before going further.

## Work time
### Preparation
Now the magic begins, because now we need to apply one rule to optimize rules more.

https://github.com/mkikets99/canyoucrackthecode/blob/95ab7deaf974eabb608730342e568843b5e016d5/javascript/index.js#L134-L150

We must check if rules with wrong position (`orwp1`,`orwp2` and `trwp`) doesn't have a number with same position as in `orpr`.  
If it is, then this number can not be in result code and must be removed from every rule.

https://github.com/mkikets99/canyoucrackthecode/blob/95ab7deaf974eabb608730342e568843b5e016d5/javascript/index.js#L164-L167

When every rule is optimized, wee can generate a list with all numbers that can be used inside a code. there is also a filter to remove `rep_sym` from that list.

https://github.com/mkikets99/canyoucrackthecode/blob/95ab7deaf974eabb608730342e568843b5e016d5/javascript/index.js#L169-L172

Here will be generated all possible combinations. Because of this generator also generate combinations with repeating, there is a filter to eliminate all codes that cannot be as a result code.

### Process

https://github.com/mkikets99/canyoucrackthecode/blob/95ab7deaf974eabb608730342e568843b5e016d5/javascript/index.js#L173-L189

The process is quite simple:

1. We need to eliminate all codes that doesn't have at least 1 `orpr` rule confirmation (`At least one number must be at right position`)
2. We are checking if count of numbers in code from rule `trwp` are equal to rule count (`If lenght is three, then there is 2 right numbers`)
3. We are checking if count of numbers in code from rule `orwp1` are equal to rule count (`If lenght is three, then there is 1 right numbers`)
4. We are checking if count of numbers in code from rule `orwp2` are equal to rule count (`If lenght is three, then there is 1 right numbers`)
5. We are checking if count of numbers in code from rule `orpr` are equal to rule count (`If lenght is three, then there is 1 right numbers with right position`)
6. We are eliminating all codes where at least one granted number is in `trwp` position (`If granted number is in position where it cannot be that this is wrong combination`)
7. We are eliminating all codes where at least one granted number is in `orwp1` position (`If granted number is in position where it cannot be that this is wrong combination`)
8. We are eliminating all codes where at least one granted number is in `orwp2` position (`If granted number is in position where it cannot be that this is wrong combination`)

After each operation there is a call for `checkAndExit` function to end work earlier if result is founded.

If after all work there is no exit, applications print out amount of combinations left and those combinations.
