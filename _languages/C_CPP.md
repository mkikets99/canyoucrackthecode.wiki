# Understanding C/C++ the code
Here is a explanation for every section in cpp code
## Pre-Initialization

```cpp  
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
#include <iterator>
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L1-L5)

This segment importing libraries:

* `iostream`  - Standard output library
* `vector`    - Simple library to have a dynamic array
* `string`    - Standard string library
* `algorithm` - `Algorithms are in here`
* `iterator`  - Library with iterators functions

```cpp
int lenght = 0;
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L7)

Predefine a key length.

```cpp
template <typename T>
std::ostream& operator<<(std::ostream& output, const std::vector<T>& v)
{
    output << "[ ";
    std::copy(v.begin(), v.end(), std::ostream_iterator<T>(output, ", "));   
    output << " ]";
    return output;
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L9-L16)

Extending the functionality of `iostream`-library to work with `vector`s 
```cpp
std::vector<std::string> all_posible_comb(std::string all_inputs){
    std::vector<std::string> out;
    do{
        std::string work = all_inputs.substr(0,lenght);
        do{
            if(!std::count(out.begin(),out.end(),work)){
                out.push_back(work);
            }
        }while(std::next_permutation(work.begin(),work.end()));
    }while(std::next_permutation(all_inputs.begin(),all_inputs.end()));
    return out;
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L18-L29)

This function generating all possible combinations of key.
[`std::next_permutation`](https://en.cppreference.com/w/cpp/algorithm/next_permutation) works with sorted input only!

```cpp
bool check_pos(std::string item,std::string rule,bool is_right){
    bool rm = !is_right;
    for(int i=0;i<lenght;i++){
        if(is_right) rm = rm || rule[i]==item[i];
        else if (rule[i]==item[i]) return false;
    }
    return rm;
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L30-L37)

This function checks if inputs of key can be in that position.

- `item` - combination that must be checked
- `rule` - rule that must be applied to combination
- `is_right` - `Do i need to check if items is in right positions or not?`

When `is_right` is false then it will immediately return `False` when at least one number have same position as rule

```cpp
bool check_count(std::string item,std::string rule,int count,bool Pos=false){
    int j=0;
    for(int i=0;i<lenght;i++){
        if(Pos){
            if(rule[i]==item[i]) j++;
        }else{
            for(int k=0;k<lenght;k++){
                if(rule[k]==item[i]) {
                    j++;
                    break;
                }
            }
        }
    }
    return j==count;
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L38-L53)

This function checks if inputs of key have the same count of right positions as in rule.

- `item` - combination that must be checked
- `rule` - rule that must be applied to combination
- `count` - specifies how much items must be checked
- `Pos` - specify if check positions count or not (default: `False`)

```cpp
int check_and_exit(std::vector<std::string> prop,std::string where){
    if(prop.size() == 1){
        std::cout<<"Result: "<<prop.at(0)<<std::endl;
        return 0;
    }else if(prop.size() == 0){
        std::cout<<"Something wrong: "<<where<<std::endl;
        return 1;
    }
    return -1;
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L54-L63)

Here we just checking if we found answer or it is already empty. If so: output info and return an exit code.

## Main function
### Init and Preparation
```cpp
std::cout<<"Key lenght: ";
std::cin>>lenght;
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L66-L67)

Ask for key lenght

```cpp
std::string nrgh, orpr, orwp1, orwp2, trwp;
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L68)

Initialize a rule variables

```cpp
std::cout<<"Code with no right: ";
std::cin>>nrgh;
if(nrgh.size()!=lenght){
    std::cout<<"Wrong key length"<<std::endl;
    return 1;
}else {
    //Check if only numbers and unique
    for(std::string::iterator sym = nrgh.begin();sym!=nrgh.end();sym++){
        if(*sym<'0'||*sym>'9'){
            std::cout<<"Wrong key: key can be only with numbers"<<std::endl;
            return 1;
        }
        if(std::count(nrgh.begin(),nrgh.end(),*sym)>=2){
            std::cout<<"Wrong key: key numbers must be unique"<<std::endl;
            return 1;
        }
    }
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L70-L87)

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

- `nrgh`
- `orpr`
- `orwp1` and `orwp2`
- `trwp`
  
```cpp
std::string rep_sym = "*";
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L164)

This defines replace symbol that will be used to configure rules to be more effective.

```cpp
for(int i=0;i<lenght;i++){
    for(int j=0;j<lenght;j++){
        if(orpr.at(j)==nrgh.at(i)){
            orpr.replace(j,1,rep_sym);
        }
        if(orwp1.at(j)==nrgh.at(i)){
            orwp1.replace(j,1,rep_sym);
        }
        if(orwp2.at(j)==nrgh.at(i)){
            orwp2.replace(j,1,rep_sym);
        }
        if(trwp.at(j)==nrgh.at(i)){
            trwp.replace(j,1,rep_sym);
        }
    }   
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L166-L181)

Here we replacing all `nrgh` numbers with `rep_sym` character to optimize rule check.

```cpp
//Not ready yet
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L183)

This part checks if rules are not broken before going further.

### Next step preparation
Now the magic begins, because now we need to apply one rule to optimize rules more.

```cpp
for(int i=0;i<lenght;i++){
    if(orwp1.at(i)==orpr.at(i)||orwp2.at(i)==orpr.at(i)||trwp.at(i)==orpr.at(i)){
        if(orwp1.find(orpr.at(i))!=std::string::npos) orwp1.replace(orwp1.find(orpr.at(i)),1,rep_sym);
        if(orwp2.find(orpr.at(i))!=std::string::npos) orwp2.replace(orwp2.find(orpr.at(i)),1,rep_sym);
        if(trwp.find(orpr.at(i))!=std::string::npos) trwp.replace(trwp.find(orpr.at(i)),1,rep_sym);
        orpr.replace(i,1,rep_sym);
    }
}
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L186-L193)

We must check if rules with wrong position (`orwp1`,`orwp2` and `trwp`) doesn't have a number with same position as in `orpr`.  
If it is, then this number can not be in result code and must be removed from every rule.

```cpp
std::string left = "";
for(int i=0;i<lenght;i++){
    if(orpr.at(i)!=rep_sym.at(0)&&!std::count(left.begin(),left.end(),orpr.at(i))) left+=orpr.at(i);
    if(orwp1.at(i)!=rep_sym.at(0)&&!std::count(left.begin(),left.end(),orwp1.at(i))) left+=orwp1.at(i);
    if(orwp2.at(i)!=rep_sym.at(0)&&!std::count(left.begin(),left.end(),orwp2.at(i))) left+=orwp2.at(i);
    if(trwp.at(i)!=rep_sym.at(0)&&!std::count(left.begin(),left.end(),trwp.at(i))) left+=trwp.at(i);
}
std::sort(left.begin(),left.end());
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L195-L202)

When every rule is optimized, wee can generate a list with all numbers that can be used inside a code. Left must be in alphabetical order to properly generate.

```cpp
std::vector<std::string> all_pos = all_posible_comb(left);
std::vector<std::string> all_pos_temp;
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L204-L205)

Here will be generated all possible combinations. In c/c++ there is no such option as filter. To solve this, temp variable is used.
```cpp
int ext = -1;
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L206)

Preparing an exit code;

### Process

```cpp
std::copy_if(all_pos.begin(),all_pos.end(),std::back_inserter(all_pos_temp), [&](std::string s){return check_pos(s,orpr,true);});
all_pos.clear();
all_pos.assign(all_pos_temp.begin(),all_pos_temp.end());
all_pos_temp.clear();
if((ext=check_and_exit(all_pos,"orpr"))>-1) return ext;

std::copy_if(all_pos.begin(),all_pos.end(),std::back_inserter(all_pos_temp), [&](std::string s){return check_count(s,trwp,lenght-1);});
all_pos.clear();
all_pos.assign(all_pos_temp.begin(),all_pos_temp.end());
all_pos_temp.clear();
if((ext=check_and_exit(all_pos,"trwp(2)"))>-1) return ext;

std::copy_if(all_pos.begin(),all_pos.end(),std::back_inserter(all_pos_temp), [&](std::string s){return check_count(s,orwp1,lenght-2);});
all_pos.clear();
all_pos.assign(all_pos_temp.begin(),all_pos_temp.end());
all_pos_temp.clear();
if((ext=check_and_exit(all_pos,"orwp1(2)"))>-1) return ext;

std::copy_if(all_pos.begin(),all_pos.end(),std::back_inserter(all_pos_temp), [&](std::string s){return check_count(s,orwp2,lenght-2);});
all_pos.clear();
all_pos.assign(all_pos_temp.begin(),all_pos_temp.end());
all_pos_temp.clear();
if((ext=check_and_exit(all_pos,"orwp2(2)"))>-1) return ext;

std::copy_if(all_pos.begin(),all_pos.end(),std::back_inserter(all_pos_temp), [&](std::string s){return check_count(s,orpr,lenght-2,true);});
all_pos.clear();
all_pos.assign(all_pos_temp.begin(),all_pos_temp.end());
all_pos_temp.clear();
if((ext=check_and_exit(all_pos,"orpr(2)"))>-1) return ext;

std::copy_if(all_pos.begin(),all_pos.end(),std::back_inserter(all_pos_temp), [&](std::string s){return check_pos(s,trwp,false);});
all_pos.clear();
all_pos.assign(all_pos_temp.begin(),all_pos_temp.end());
all_pos_temp.clear();
if((ext=check_and_exit(all_pos,"trwp"))>-1) return ext;

std::copy_if(all_pos.begin(),all_pos.end(),std::back_inserter(all_pos_temp), [&](std::string s){return check_pos(s,orwp1,false);});
all_pos.clear();
all_pos.assign(all_pos_temp.begin(),all_pos_temp.end());
all_pos_temp.clear();
if((ext=check_and_exit(all_pos,"orwp1"))>-1) return ext;

std::copy_if(all_pos.begin(),all_pos.end(),std::back_inserter(all_pos_temp), [&](std::string s){return check_pos(s,orwp2,false);});
all_pos.clear();
all_pos.assign(all_pos_temp.begin(),all_pos_temp.end());
all_pos_temp.clear();
if((ext=check_and_exit(all_pos,"orwp2"))>-1) return ext;

//Output if something left

std::cout<<all_pos.size()<<" "<<all_pos;
```
[view in code](https://github.com/mkikets99/canyoucrackthecode/blob/master/cpp/canyoucrackthecode.cpp#L208-L258)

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

For more understanding what's going on in each section:

1. We are copying all codes that can be good for `rule`-step into temp variable
2. We clearing main variable
3. We `assign`-ing values form temp variable into the main one
4. Clearing the temp variable
5. Checking if we can exit

After each operation there is a call for `check_and_exit` function to end work earlier if result is founded.

If after all work there is no exit, applications print out amount of combinations left and those combinations.
