## 2.1: The R User Interface 
- **commands**
	- you can type in a command like [1 + 1] and have the answer directly output 
	- ```
	  > 1 + 1 
	  [1] 2
	  ```
	- importantly, the **answer** will show **how many lines it takes up**- in this case, the answer *2* has [1] next to it, since *1 + 1* returns [1] answer
	- the [:] operator returns every integer between two integers 
		- returns as a **vector** 
		- 1:6 -> ## 1 2 3 4 5 6 
	- If you type an **incomplete command** and press Enter, R will display a `+` prompt, which means R is **waiting for you to type the rest of your command**

## 2.2: Objects
- an *object* stores data generated in memory 
	- using the [<-] arrow, the generated *object* stores **whatever follows the arrow** 
- when you ask R whats in an *object*, R **tells you on the next line** 
- syntax:
  ```
  a <- 1 
  a
  ## 1 
  ___
  
  a + 2 
  ## 3 
  ```
  - you can see which *objects* you created in the **environment pane of RStudio** 
  - **Rules For Naming Objects**
	- a name cannot start with a number
	- a name cannot use special symbols 
	  ^, !, $, @, +, -, /, *
	- R is case sensitive; [name] and [Name] are different 
	- R will **overwrite any previous information stored in an object without asking for permission**
		- use [ls()] to see which object names you have already used 

- **Operations With Objects**
	- R uses **element-wise execution**; when you manipulate a set of numbers, that operation will **be applied to each element in the set**
		- i.e. `die - 1` will subtract one from each element of `die` 
		- this also means R doesn't follow the rules of matrix multiplication
	- **Multiple Vectors in an Operation:**
		- R lines up vectors, and multiples each element by their index together 
		- doing `die * die` multiplies `1*1 , 2*2, .. j*j`,  with the **resulting vector being the same length as the first two** 
	- **What if two multiplied vectors have different lengths?** 
		1.  R will check if the **length** of the ***short vector*** **divides evenly into the length of the *long vector*** 
		2. if yes, it will repeatedly multiply the smaller vector into the larger vector
		3. if no, it will return a warning message 
		![[Pasted image 20261217185818.png]]
	- **Matrix Multiplication** 
		- inner multiplication - [% * %]
		- outer multiplication - [% o %]
			![[Pasted image 20261217191301.png|344]]
		- transpose - [t] 
		- determinant - [det] 

## 2.3: Functions 
- the **argument** of a function can either be:
	- raw data
	- an R object
	- results of another R function 
- some useful functions include:
	- [round()]
	- [factorial()]
	- [mean()]
	- [sample()]
		- takes two args: a *vector* [x] and a number *size* - sample returns random *size* elements from the *vector* 
		- sample(x = 1:4, size = 2)
- **you can give a function as many arguments as you like as long as you separate each argument with a comma** 
	- you also should make sure that **each argument in a function has a name** 
		- sample(die, size = 1)
		- sometimes people do not use the name of the **first argument** 
- If you’re not sure which names to use with a function, you can look up the function’s arguments with `args`
	- `args(round)`
		- `function (x, digits = 0)`
		- in this case, *digits* is an **optional** argument as it already **comes with a default value** ; if you don't pass a value to the argument, **it will automatically use digits = 0** 
- *Sample with/without Replacement*
	- means you can only take a given sample from a set **one time** 
		- think of rolling a dice- you can't land on two different faces in one roll, so instead you would have to **sample with replacement** (each die is independent of the other)
		- sample(die, size = 2, replace = TRUE) 
		- this way, you create **independent, random samples** 
- Final **Dice Function**:
	- `dice <- sample(die, size = 2, replace = TRUE)`
	- this way, you can *roll* the dice by just calling [dice] on its own
		note: this will only save the initial values rolled by the sample function; **it will not change each time you submit** [dice] **to R** 

## 2.4: Writing Your Own Functions 
- every *function* in R has **three basic parts:**
	- a name
	- a body of code
	- a set of arguments
- making a function means **replicating all three parts in a single R object** 
- using [function()]:
	- `my_function <- function() {}` 
		- your code will be within the brackets [{}]
- **making the dice roll differently each time:**
	```
	roll <- function() {
	die = 1:6
	dice = sample(die, size = 2, replace = TRUE)
	sum(dice) 
	}
	```
	- use the function by calling [roll()] 
- make sure that your **returning a value from the function**

## 2.5: Arguments 
- if you want to take in objects from **outside the body** of a function:
```
roll2 <- function(bones) {
	dice <- sample(bones, size = 2, replace = TRUE)
	sum(dice)
}
```
- this way, roll2 works when *bones* is supplied:
		roll2(bones = 1:4)
- **what if you don't want to supply a value for the bones argument?**
	  give the *bones* argument a default value!
```
roll2 <- function(bones = 1:6) {
	dice <- sample(bones, size = 2, replace = TRUE)
	sum(dice)
}
```
- now you can supply a new value for bones, or [roll2] will use the default value if not 
![[Pasted image 20261218171951.png]]


## 2.6: Scripts 
- **Editing a previously written function:**
	- instead of deleting and rewriting an entire function, **make a script file to save code in**

## rnorm vs dnorm
- **types of distribution interest functions** - [dxxx()] vs [rxxx()]
	- note- xxx is the name of the *distribution of interest* 
		i.e. norm, binom, multinom 
	- [dnorm()] calculates the normal distribution 
		- can be used to make a graph
	- [rnorm()] generates samples from this distribution 