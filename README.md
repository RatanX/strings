# strings
<h1>🔹 Basic Level</h1>

----------------------------------------------------------------------------------------------
<h2> 1. What is a string in JavaScript?</h2>
Ans: string is sets of characters used to create text ,
text are wrap between sinle tick ' ' , double tick " ", and back tick.
ex.    "apple" is string

==================================================================================================
<h2>2. How can you create a string in JavaScript?</h2>
Ans: we can create string using single tick, double tick and templete literal(back tick)

ex  let fruit = 'Apple'                   
ex  let juice  = "Apple juice"
ex  let quantity = `5 liter`     

Note: everything inside tick is string, and each charater is called substring.

====================================================================================================
<h2>3. What are string primitives vs String objects?</h2>
Ans: String primitive are basic string created by using quotes - ' '
     String object are created by using - new String()

  ex. let primitiveString = 'im primitive type string' ;     --- mostly use
  ex let objtring = new String('in object type string')      ----rarely use

====================================================================================================
<h2>4. How do you check the length of a string?</h2>
Ans:  By using .length property .

         let fruit ='apple'
         console.log(fruit.length)
         
====================================================================================================
<h2>5. How to access individual characters in a string? </h2>
Ans:   can access by using index number.

        let myString = 'Hello'            //HELLO = 012345  INDEX
        console.log(myString[0])   //output:  H
        console.log(myString[1])   //output:  e
        console.log(myString[2])   //output:  l
        console.log(myString[3])   //output:  l
        console.log(myString[4])   //output:  o

        myString.charAt(0)      // THIS method also work
        console.log(myString.charAt(0))   //output:  H

====================================================================================================
<h2>6. How do you compare two strings in JavaScript? </h2>
Ans:  Can be compare by using different operator like ==,===, < , > etc

    let str1 = 'Hello';
    let str2 = 'Hello'
  
    console.log(str1==str2)  //o/p = true

    let str3 = 5;  //num
    let str4= '5'  //string

      console.log(str3==str4)  //o/p = true   normal check without data type
      console.log(str3==str4)  //o/p = false  strick check data type

        let str5 = 'a';
        let str6 = 'b';
       console.log(str5 > str6)  //o/p = false  bcoz a come first


        //this ia also work
        console.log(str1.localeCompare(str2))  // 0 if true. -1 if false. 1 not strict check

====================================================================================================
<h2>7. How to reverse a string in JavaScript? </h2>
Ans: ex HELLO - OLLEH

      let string = 'hello'
     // we can you array reverse() method but first we have to convert 
      //string to array by split() method of string. and then join() them 

      console.log(string.split('').reverse().join('))


      // here is step by step

      
      console.log(string.split());
        console.log(string.split(''));
       console.log(string.split('').reverse())
        console.log(string.split('').reverse().join(''))

====================================================================================================
<h2>7. How to reverse a string in JavaScript? </h2>
Ans:





    
