# Understanding Javascript the code
Here is a explanation for every section in Javascript code
## Pre-Initialization

```javascript  
const _ = require("lodash");
const rls = require("readline-sync");
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L2-L3)

This segment importing modules:

* `lodash`        - Library for working with arrays
* `readline-sync` - Simple library to read input from user

```javascript
function allPossibleCombinations(input, length, curstr) {
  if (curstr.length == length) return [curstr];
  var ret = [];
  for (var i = 0; i < input.length; i++) {
    ret.push.apply(
      ret,
      allPossibleCombinations(input, length, curstr + input[i])
    );
  }
  return ret;
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L5-L15)

This function generating all posible conbinations of given lenght and symbols by using recursion.

```javascript
function checkAndExit(prop,where) {
  if (prop.length == 1) {
    console.log("Result:", prop[0]);
    process.exit(0);
  }else if (prop.length == 0){
    console.log("Something wrong",where)
    process.exit(1);
  }
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L16-L24)

Here we just checking if we found answer or it is already empty. If so: output info and exit application.

```javascript
function check_pos(item,rule,is_right) {
  let rm = !is_right
  for(let i=0;i<item.length;i++){
    if (is_right) rm = rm || is_right&&rule[i]==item[i]
    else if (rule[i]==item[i]) return false
  }
  return rm
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L25-L32)

This function checks if inputs of key can be in that position.

- `item` - combination that must be checked
- `rule` - rule that must be applied to combination
- `is_right` - `Do i need to check if items is in right positions or not?`

When `is_right` is false then it will immediately return `false` when at least one number have same position as rule

```javascript
function check_count(item,rule,count,Pos=false){
  let j=0
  for(let i=0;i<item.length;i++){
    j+=((!Pos)?_.includes(rule,item[i]):item[i]==rule[i])?1:0
  }
  return j==count
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L33-L39)

This function checks if inputs of key have the same count of right positions as in rule.

- `item` - combination that must be checked
- `rule` - rule that must be applied to combination
- `count` - specifies how much items must be checked
- `Pos` - specify if check positions count or not (default: `false`)

```javascript
let amount = rls.questionInt("Key length: ");
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L41)

Ask what is the length of the key.

```javascript
let nonright = rls.question("Code with no right: ").split("");

if (nonright.length != amount) {
  console.error("Wrong key length");
  process.exit(1);
} else if (_.some(nonright, (el) => /[^0-9]/.test(el))) {
  console.error("Wrong key: key can be only numbers");
  process.exit(1);
} else if (_.uniq(nonright).length != amount) {
  console.error("Wrong key: key numbers must be unique");
  process.exit(1);
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L42-L53)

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
  
```javascript
let rep_sym = "*";
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L117)

This defines replace symbol that will be used to configure rules to be more effective.

```javascript
orpr = _.join(orpr, "")
  .replace(new RegExp("" + _.join(nonright, "|"), "g"), rep_sym)
  .split("");
orwp1 = _.join(orwp1, "")
  .replace(new RegExp("" + _.join(nonright, "|"), "g"), rep_sym)
  .split("");
orwp2 = _.join(orwp2, "")
  .replace(new RegExp("" + _.join(nonright, "|"), "g"), rep_sym)
  .split("");
trwp = _.join(trwp, "")
  .replace(new RegExp("" + _.join(nonright, "|"), "g"), rep_sym)
  .split("");
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L121-L132)

Here we replacing all `nonright` numbers with `rep_sym` character to optimize rule check.

```javascript
if (_.filter(orpr, (el) => el != rep_sym).length < amount - 2) {
  console.error('Wrong key: Rule "One right, position right" is wrong');
  process.exit(1);
}
if (_.filter(orwp1, (el) => el != rep_sym).length < amount - 2) {
  console.error('Wrong key: Rule "One right, position wrong" is wrong');
  process.exit(1);
}
if (_.filter(orwp2, (el) => el != rep_sym).length < amount - 2) {
  console.error('Wrong key: Rule "One right, position wrong" is wrong');
  process.exit(1);
}
if (_.filter(trwp, (el) => el != rep_sym).length < amount - 1) {
  console.error('Wrong key: Rule "Two right, position wrong" is wrong');
  process.exit(1);
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L134-L150)

This part checks if rules are not broken before going further.

## Work time
### Preparation
Now the magic begins, because now we need to apply one rule to optimize rules more.

```javascript
orpr = _.map(orpr, (el, k) => {
  if (el != rep_sym) {
    if (el == orwp1[k] || el == orwp2[k] || el == trwp[k]) {
      _.indexOf(orwp1, el) != -1 && (orwp1[_.indexOf(orwp1, el)] = rep_sym);
      _.indexOf(orwp2, el) != -1 && (orwp2[_.indexOf(orwp2, el)] = rep_sym);
      _.indexOf(trwp, el) != -1 && (trwp[_.indexOf(trwp, el)] = rep_sym);
      return "*";
    }
  }
  return el;
});
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L152-L162)

We must check if rules with wrong position (`orwp1`,`orwp2` and `trwp`) doesn't have a number with same position as in `orpr`.  
If it is, then this number can not be in result code and must be removed from every rule.

```javascript
let left = _.filter(
  _.uniq([...orpr, ...orwp1, ...orwp2, ...trwp]),
  (el) => el != rep_sym
).sort();
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L164-L167)

When every rule is optimized, wee can generate a list with all numbers that can be used inside a code. there is also a filter to remove `rep_sym` from that list.

```javascript
let all_posible = _.filter(
  allPossibleCombinations(left, amount, ""),
  (el) => _.uniq(el.split("")).length == amount
);
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L169-L172)

Here will be generated all possible combinations. Because of this generator also generate combinations with repeating, there is a filter to eliminate all codes that cannot be as a result code.

### Process

```javascript
all_posible = _.filter(all_posible, (el) => check_pos(el,orpr,true));
checkAndExit(all_posible,"orpr");
all_posible = _.filter(all_posible, (el) => check_count(el,trwp,amount-1));
checkAndExit(all_posible,"trwp(2)");
all_posible = _.filter(all_posible, (el) => check_count(el,orwp1,amount-2));
checkAndExit(all_posible,"orwp1(2)");
all_posible = _.filter(all_posible, (el) => check_count(el,orwp2,amount-2));
checkAndExit(all_posible,"orwp2(2)");
all_posible = _.filter(all_posible, (el) => check_count(el,orpr,amount-2,true));
checkAndExit(all_posible,"orpr(2)");
all_posible = _.filter(all_posible, (el) => check_pos(el,trwp,false));
checkAndExit(all_posible,"trwp");
all_posible = _.filter(all_posible, (el) => check_pos(el,orwp1,false));
checkAndExit(all_posible,"orwp1");
all_posible = _.filter(all_posible, (el) => check_pos(el,orwp2,false));
checkAndExit(all_posible,"orwp2");
console.log(all_posible.length,all_posible)
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/javascript/index.js#L173-L189)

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

After each operation there is a call for `checkAndExit` function to end work earlier if result is founded.

If after all work there is no exit, applications print out amount of combinations left and those combinations.
