# **Is this a section about conditionals?**

To write a conditional, start of with a question mark. Then write the first value and a ~ followed by the chosen comparison operator, followed by a second ~ followed by the second value. So far we're looking like this:


`?1~==~1`


Then write a pair of curly braces, and in those curly braces write the **function** to be executed, and then a | and the parameters. Keep in mind only a function can be executed. User-defined functions coming in hazmat 0.2.


Now we look like this:


`?1~==~1{#println|"Hello World"};`

But what if 1 isnt 1, shouldn't we have an else statement?

`?1~==~1{#println|"Hello World"}else{#println|"awww"};`
