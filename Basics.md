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