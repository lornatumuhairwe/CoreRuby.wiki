In Ruby, everything is an object. 

1. To see the current object you are working with, type 

         print self
2.  Inorder to acess the methods associated with your current object, use

         self.methods

3. When accessing documentation via `ri`, you can type `ri Integer.odd?` from the command line. Or, you can type `ri`, then inside the `ri terminal`, type the methods you need to see eg `odd?`. However, the ri documentation may not be substantial since it is generated from comments in the ruby source code so not method is documented sufficiently.

    To exit the `ri documentation`, type **q**, to exit `ri terminal` itself and return to your terminal, press **ctrl + d**

4. To get the type of a Ruby object, use the `self.class` method. You can even use `self.class.subclass` to find the classes it was derived from. 

5. To concatenate in place (without creating a new string), use the shovel operator `<<`. For example: If a = "Hello"

   You can use `a << "Lorna"` to concatenate instead of `a += "Lorna"`

   Check out [this link](https://stackoverflow.com/questions/4684446/why-is-the-shovel-operator-preferred-over-plus-equals-when-building-a) for further explanation. 

6. To check if something is equal to 0, you don't always need to use `number == 0`; You can use `number.zero?` instead.

7. To check if an array contains a particular element, you can use the `.includes?` method. For example:

   `[2, 3].includes?(2)`

   It returns true if it exists, and false otherwise

8. The difference between the three dot(1...5) and the two dot(1..5) syntax of creating ruby arrays. The three dot syntax does not includes the last digit specified, but the two dot syntax includes it. To explain further: 
   
   `(1...5).include?(5)` -> would `return false`

    But:

    `(1..5).include?(5)` -> would `return true`

9. The `.none?` method passes each element of a collection into a given block and returns true if none of the elements return true. 

       %w{ant bear cat}.none? { |word| word.length == 5 } #=> true

       %w{ant bear cat}.none? { |word| word.length == 4 } #=> false

10. Global variable are defined starting with the dollar sign `$` e.g. `$hash`
