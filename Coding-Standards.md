# Welcome to Coding Standards for Open Source Social Network (OSSN)
We don't believe in complex coding standards. There are alot of coding standards such a PSRx, Wordpress, FulePHP, CakePHP etc. We tried looked each of them and taken piece from each to create a simple standard for OSSN.

## 1.0 OSSN PHP CODING STANDARD
1. Use Tabs instead of spaces.
2. Use 1TBS (1 true brace) indentation style for Libraries. Use 2TBS for classes if possible otherwise 1TBS as you wish.
3. First letter of class should be capital.
4. Do not use closing php tags in end of any file.
5. Align array elements on newline
6. No space between control structure and bracket.
7. Space between operators (logic, logical , bitwise, math. etc).
8. Namespaces Usage.
9. No space in start of any PHP file.
10. No Use of $_GET, $_POST global variables.

### 1.2 Use 1TBS (1 true brace) indentation style.
Tabs are more reliable than spaces. Make sure to align the assignments of variables.

    if(true){

    }
    function xyz(){

    }

    //variables assignments
    $abc              = 1;
    $somelongvariable = 3;
    $othervariable    = 4;

### 1.3 First letter of class should be capital 
    class Abc  {

    }
### 1.5 Align array elements on newline
You may use any array deceleration method but array() syntax is preferred to be used.

    $array = array(
       'abc',
       'def',
    );
### 1.6 No space between control structure and bracket.

     if($def){

     }
     switch($x){
          case 1:

          break;
     }
### 1.7 Space between operators (logic, logical , bitwise, math. etc).
     if($abc == 1 || $xyz == 'abc' && $xyz === true){

     }
     $abc = 2 + 10;
### 1.8 Namespaces Usage.
If you have to many classes and you think you would mess up or the others with your code, you may use Namespaces.

### 1.9 No space in start of any PHP file.
Make sure you don't have any special character or space in start of any PHP file. 

### 1.10. No use of $_GET, $_POST global variables.
Don't use these directly when writing components. Use the input() function.
     
      $abc = $_GET['key']; //don't use this
      $abc = input('key'); //use this.