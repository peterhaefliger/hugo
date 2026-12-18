---
title: "Season's Greetings - in Python"
date: 2026-12-10
draft: false
tags: ["programming"]
---

I love teaching. It came to me naturally: As I was a good student as a kid, my secondary school classmates would come to me for help when they were struggling with their homework. Later in high school, I had paid tutoring assignments both for maths/geometry and for latin. And later when I was a student at the [Swiss Federal Institute of Technology](https://ethz.ch), I had an assignment as a teaching assistant for a lecture on [Information Processing for Robotics](https://vvzapi.ch/unit/34593) taught by [Nadine Tschichold](https://www.linkedin.com/in/nadine-tschichold-65044611/).

I love abstraction, and I love linking abstract concepts to concrete everyday examples. 

In the last three years, I have been doing knowledge transfer as a speaker at devops meetups and devopsdays (see earlier posts [here](blog/wholesome-talk/) and [here](blog/linguistic-silos/)).

And now in the last two months, I have served a first term as a trainer for [PyGirls](https://www.pygirls.io/), a volunteering engagement sponsored by my employer Avaloq.

PyGirls offers free programming courses for girls aged 13-19, organized in terms of 8 weeks with 1 hour training per week, structured in different levels from beginner to advanced (yellow, orange, red, green and blue, like the belts in some martial arts). In my first term, I was assigned to a group of absolute beginners (yellow level).

The course material is well-designed in a series of [Jupyter](https://jupyter.org/) notebooks, like an interactive textbook with explanations and illustrations and embedded code cells where the students can directly type in and run their code. It offers lots of practical examples and exercises. The material is suitable for self-study and encourages exploration, discovery and learning by trial and error. No teacher is needed; trainers are not supposed to teach but to support and motivate. 

The pace is rather leisurely, but looking back, it is amazing what we have learnt in just 8 weeks! To celebrate our achievements and to motivate my students to sign up again for the next term, I have decided to spend some minutes of our last session tonight to recap some of the material covered in this first (yellow) level and to provide a quick outlook on a new concept which will be introduced at the beginning of the second (orange) level. As we are already one third into December, I have created examples with Christmas Greetings.

And for everyone who

- either needs some motivation to finally learn some programming themself (or who wants to motivate their kids to do so)
- or is an experienced programmer and can't even remember the joy and pride we felt when we were just starting out,

I have decided to also share my examples here.

## Output

We started out simply by asking the computer to print a line of text:

```py
print("Merry Christmas and a Happy New Year!")
```

Which is what running the code will do:

```bash
Merry Christmas and a Happy New Year!
```

## Variables

Then we learnt about variables:

```py
year = 2027
print("Merry Christmas and a prosperous " + str(year) + "!")
```

Which will produce the following output:

```bash
Merry Christmas and a prosperous 2027!
```

Variables, as their name implies, allow us to make parts of our program *variable*, in this case a part of the output text. If we want to re-use this code next year, we only need to adapt the value of the variable but not the actual order given to the computer (the line with the `print()` statement).

## Input

Next we learnt how to ask the user for input:

```py
name = input("Please enter your name:")
print("Merry Christmas, " + name + "!")
```

When we run this program, the computer enters into a dialog with the user, asking for input before producing output:

```bash
Please enter your name: Peter
Merry Christmas, Peter!
```

The output will be different when different input is provided:

```bash
Please enter your name: Maria
Merry Christmas, Maria!
```

This program is thus even more variable than the previous one: It can be run by different users and will produce different results without any change to the program text at all.

## Functions

We had been using *predefined* functions like `print()`, `input()` or `str()` since day one, but now we learnt how to define our own functions. Functions allow us to give a name to a part of our code which we need repeatedly and then call it from the main program whenever we need it, for example the function `combine()` below which glues together a greeting and a name with a comma and adds an exclamation mark at the end:

```py
# a function
def combine(greeting, name):
    return greeting + ", " + name + "!"

# main program
name = input("Please enter your name:")
print(combine("Merry Christmas", name))
print(combine("Happy New Year", name))
```

Which will produce the following output:

```bash
Please enter your name: Peter
Merry Christmas, Peter!
Happy New Year, Peter!
```

The program prints two personalized greetings, but we only had to write the code which combines my name with a greeting once.

## Conditional Execution

So far all our programs had been run (or *executed*) sequentially, one line after the other. But then we discovered a first *control structure* for conditional execution: `if` - `elif` - `else`. This allows us to write programs which do different things depending on certain *conditions*, for example on the input given by the user:

```py
def combine(greeting, name):
    return greeting + ", " + name + "!"

name = input("Please enter your name:")

if name == "Maria":
    text = combine("Feliz Navidad", name)
elif name == "Peter":
    text = combine("Frohe Weihnacht", name)
else:
    text = combine("Merry Christmas", name)

print(text)
```

When I run this program, it will greet me in German:

```bash
Please enter your name: Peter
Frohe Weihnacht, Peter!
```

When my colleague Maria runs it, she will be greeted in Spanish:

```bash
Please enter your name: Maria
Feliz Navidad, Maria!
```

Everybody else will be greeted in English:

```bash
Please enter your name: John
Merry Christmas, John!
```

Some students might find a visualization of the program flow helpful (diagram created with [Mermaid Live Editor](https://mermaid.js.org/)):

![conditional execution diagram](/images/blog/python-intro-xmas/conditional_execution.png)

This type of diagram is called a *flow chart* because it shows the flow through the program which is no longer linear. Consecutive lines in the program text may not be executed consecutively any longer.

That's it for the first (yellow) level, and I already find it quite impressive! We have come from absolutely zero to writing real programs in just 8 weeks!

## Loops

At the beginning of the next (orange) level, another *control structure* will be introduced: the loop (more concretely, the `while loop`).

To illustrate loops, let's think of a children's counting song like [Ten Elves in the Bed](https://www.youtube.com/watch?v=0_d-c75_RVA). The text is naturally very repetitive:

> 10 elves in the bed   
> And the little one said,   
> "Roll over! Roll over!"   
> So they all rolled over   
> And one fell out ...   
>
> 9 elves in the bed   
> And the little one said,   
> "Roll over! Roll over!"   
> So they all rolled over   
> And one fell out ...   
> 
> ...   
> 
> 2 elves in the bed   
> And the little one said,   
> "Roll over! Roll over!"   
> So they all rolled over   
> And one fell out ...   
> 
> 1 elf in the bed   
> And he said,   
> "There's Santa!"   

The first 9 of the 10 verses are almost the same; they only differ in the number of elves involved. This would be quite cumbersome to type by hand!

The loop comes to the rescue: It allows us to count down from 10 to 2, on each count printing basically the same verse, the only variable part being the number:

```py
# n is the number of elves. Initially, it is 10.
n = 10

# while n is larger than one (that is, while
# there is still more than one elf in the bed),
# we'll print the standard verse for n elves

while n > 1:

    print(str(n) + " elves in the bed")
    print("And the little one said,")
    print("\"Roll over! Roll over!\"")
    print("So they all rolled over")
    print("And one fell out ...")
    print("")

    # One elf fell out of the bed, so
    # the number of elves still in the bed 
    # is one less than before.
    n = n - 1

# print the shorter verse for the last elf
print(str(n) + " elf in the bed")
print("And he said,")
print("\"There's Santa!\"")
```

Again, a flow chart might make it easier to understand what is going on when the program is executed (again created with [Mermaid Live Editor](https://mermaid.js.org/)):

![while loop diagram](/images/blog/python-intro-xmas/while_loop.png)

And running the program will produce the expected output:

```bash
10 elves in the bed
And the little one said,
"Roll over! Roll over!"
So they all rolled over
And one fell out ...

9 elves in the bed
And the little one said,
"Roll over! Roll over!"
So they all rolled over
And one fell out ...

8 elves in the bed
And the little one said,
"Roll over! Roll over!"
So they all rolled over
And one fell out ...

7 elves in the bed
And the little one said,
"Roll over! Roll over!"
So they all rolled over
And one fell out ...

6 elves in the bed
And the little one said,
"Roll over! Roll over!"
So they all rolled over
And one fell out ...

5 elves in the bed
And the little one said,
"Roll over! Roll over!"
So they all rolled over
And one fell out ...

4 elves in the bed
And the little one said,
"Roll over! Roll over!"
So they all rolled over
And one fell out ...

3 elves in the bed
And the little one said,
"Roll over! Roll over!"
So they all rolled over
And one fell out ...

2 elves in the bed
And the little one said,
"Roll over! Roll over!"
So they all rolled over
And one fell out ...

1 elf in the bed
And he said,
"There's Santa!"
```
