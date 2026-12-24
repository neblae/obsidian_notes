https://www.bayesrulesbook.com/chapter-2

![[Pasted image 20261221153853.png]]
## 2.1 - Building a Bayesian model for events
- *randomness* in variables/features of an event can be represented using *probability models* 
	- for this lesson, the book is trying to build a model for *fake news articles*: 
	- *prior probability model* -> *model for interpreting exclamation point data* -> *posterior probability model* 
- [2.1.1] **Prior probability model** 
	- first, we must formalize our understanding of whether an article is **fake**:
		- determined that 40% of articles are **fake,** 60% are **real**; 
		- 0.4 *prior probability* that its fake; 0.6 *prior probability* that its real
	 Let $B$  denote the event that an article is **fake** and $B^c$ denote the event that its **not fake**: 
		 $P(B)$ = 0.40 and $P$($B^C$) = 0.60 
	 - this would be the simple *prior model*, only based off of data; a *valid probability model must:* 
		 1. account for all possible events 
		 2. assign prior probabilities to each event
		 3. probabilities must **sum to one** 
- [2.1.2] **Conditional probability & likelihood**
	- next, use the data to update our understanding: exclamation points are **more common in fake news** than in real news
	- let $A$ = the title **uses an exclamation point**; whether $A$ happens *depends on* (is ***conditioned*** on) whether the article is fake:
		- $P(A|B) = 0.2667$ → **26.67%** of fake articles use one
		- $P(A|B^c) = 0.0222$ → only **2.22%** of real articles do
	- **Conditional vs unconditional probability**: 
		Let $A$ and $B$ be two events. 
		The *unconditional probability* of $A$ , which is $P(A)$, gives you the probability of observing $A$ happening **without having any knowledge** of $B$. 
		Likewise, the *conditional probability* of $A$ given $B$, which is $P(A|B)$, gives you the probability of $A$ happening once you know that $B$ also happened
		- Note: $P(A|B) != P(B|A)$ 
	- *Independent Events* 
		- Two events $A$ and $B$ are *independent* **if and only if** $B$ occurring doesn't tell you anything about if $A$ occurs too: $P(A|B) = P(A)$ 
		![[Pasted image 20261222112203.png]]
	- *Likelihood function* 
		- Consider event $A$ , where you know that the article title uses an exclamation mark. Thus, you want to find out whether its real, $B$, or fake, $B^c$. In this case, $P(A|B)$  and $P(A|B^c)$ are being compared, but $A$ **stays the same**- you are determining the **likelihood of observing** $A$ **under different scenarios of an uncertain** $B$. 
		- to distinguish from when $A$ is uncertain and $B$ is known, use the likelihood function notation $L(⋅|A)$:
			$L(B|A)=P(A|B)$ and  $L(Bc|A)=P(A|Bc)$ 
	- **Conditional Probability vs likelihood** 
		- When $B$ is known, the *conditional probability function* $P(⋅|B)$ can compare the probabilities of an **unknown event**, $A$ or $A^c$ , occurring with $B$:
			$P(A|B)$ vs $P(A^c|B)$ 
		- When $A$ is known, the *likelihood function* $L(⋅|A)=P(A|⋅)$ shows how likely it is for data $A$ to be **correlated** with *events* $B$ or $B^c$ :
			$L(B|A)$ vs $L(B^c|A)$ 
		![[Pasted image 20261222105338.png|443]]
- [2.1.3]*Normalizing Constants*
	- **Calculating Joint and Conditional probabilities**
		For events $A$ and $B$, the ***joint probability*** of $A∩B$ is calculated by weighting the **conditional probability** of $A$ given $B$, multiplied by the **marginal probability** of $B$:
			 $P(A∩B)=P(A|B)P(B)$         [2.1]
			 $P(A∩B)=P(A|B)P(B)$ = $0.2667⋅0.4$ = $0.1067$ 
		When $A$ and $B$ are **independent**:
			 $P(A∩B)=P(A)P(B)$ 
		If you divide both sides by the **marginal probability** (assuming P(B) != 0), you get the ***conditional probability*** of $A$ given $B$: 
			  $P(A|B)=P(A∩B)/P(B)$      [2.2] 
		Overall, if you want to find the chance of $A$ happening, given the information $B$, you can consider the chance that **they occur together**, $P(A∩B)$, relative to the chance that $B$ **occurs at all**, $P(B)$ 
		- you can also use these values to calculate the **total probability**: $P(A)=P(A∩B)+P(A∩Bc)$ 
	- ***Law of Total Probability (LTP)***
		- if you want to calculate how many articles use exclamation points:
		$P(A)=P(A∩B)+P(A∩Bc)=P(A|B)P(B)+P(A|Bc)P(Bc)$ 
		- in this case,  $P(A)=0.2667⋅0.4+0.0222⋅0.6=0.12$ 
	
		![[Pasted image 20261222111850.png]]
- [2.1.4] **Posterior probability model via Bayes' Rule**
	- to determine **the probability that the latest article is fake**, you must first calculate the ***poster probability*** given it uses *exclamation marks* , $P(B|A)$ 
		looking at row $A$ (all articles with an *exclamation mark*), and dividing by the total (0.12) you can determine there is a 88.9% ***posterior probability*** that it is *fake!* 
		 $(0.1067 / 0.12 )$ = $88.9$% of articles with ! are fake 
	- ***Bayes Rule***
		For events $A$ and $B$, the ***posterior probability*** of $B$ given $A$ is calculated by combining the **likelihood function** ($L(B/B^c|A)=P(A|B/B^c)$):
		 $P(B|A)$ = $P(A∩B)/P(A)$ = $P(B)L(B|A)/P(A)$ [2.4]
		and the ***LTP***:
		 $P(A)=P(B)L(B|A)+P(Bc)L(Bc|A)$  [2.5]
		for a **final rule**:
			$posterior=prior ⋅ likelihood$ / $normalizing constant$
		[EXAMPLE]
		the posterior probability that the incoming article is fake -  $P(B|A)$ = $( P(B) ) ( L(B|A) ) / P(A)$ = $0.4⋅0.2667 / 0.12$ = $0.889$ 
		 in this case, the 12% marginal probability is the ***normalizing constant*** 


## 2.3: Building a Bayesian model for random variables
- [2.3.1] Prior Probability model 
	- *random variables* - the measure of this variable is **unknown and can vary/fluctuate over time** 
	- *probability mass function* - calculates the prior probability of each possible input value 
	- ***Discrete probability model***: 
		Let $Y$ be a discrete *random variable*. The probability model of $Y$ is specified by a ***probability mass function (pmf)*** $f(y)$. This pmf gives the probability of any given outcome $y$, 
			$f(y)$ = $P(Y = y)$ 
		with the model having the following properties:
		- $0 <= f(y) <= 1$ for all $y$; 
		- $∑all y$ $f(y)=1$ ; i.e., the probabilities of all possible outcomes of $y$ equal 1
- [2.3.2] The Binomial data model 
	 in the context of Kasparov's chess match outcomes vs Deep Blue, the data $Y$ is the number of games won out of 6:
		- $Y$ becomes a *random variable* that can be any value between {0,6}
		- $Y$ also depends on the win probability $π$ ; if $π$ is high, $Y$ is high, and vice versa 
	- a *conditional probability model* can be developed to show $Y$ **depends on / is conditioned upon** the value of $π$ 
	- ***Conditional probability model***: 
		Let $Y$ be a discrete random variable, and $π$ be the input parameter upon which $Y$ **depends**. Then, the conditional probability model of $Y$ given $π$ is specified by the conditional *pmf* $f(y|π)$. As defined, the *pmf* gives the **conditional probability** of observing $y$ given $π$, 
			$f(y|π)=P(Y=y|π)$ 
		and has the following properties:
		- $0≤f(y|π)≤1$ for all $y$; and
		- $∑ally$  $f(y|π)$ $=1$ 
	With the dependence of $Y$ on $π$ understood, you can make one of two assumptions: (1) **the outcome of any one game has no effect on another** (*independent*) or (2) Kasparov has an **equal probability ($π$) of winning any game in the match** (chances do not change as the match goes on)
	- ***The Binomial Model***: 
		Let *random* variable $Y$ be the **number of successes in a fixed number of trials** $n$. Assume that trials are *independent*, meaning the probability of success in each trial is $π$. Then, the **conditional dependence** of $Y$ on $π$ can be modeled by the ***Binomial model*** with **parameters** $n$ and $π$. 
			$Y|π∼Bin(n,π)$ 
		where "~" means "modeled by". Correspondingly, the ***Binomial model*** is specified by *conditional pmf*: 
			$f(y|π)=(ny)πy(1−π)n−y$ for $y∈{0,1,2,…,n}$  [2.7]
			where $(ny)=n! / y!(n−y)!$ 
		as an example, if Kasparov's chances of winning were pi = 0.8, he would have a 26% chance of winning all y = 6 games, and a ~0% chance of losing all y = 0 games ![[Pasted image 20261223185356.png]]
	- [2.3.3] **The Binomial likelihood function** 
		- The *Binomial* makes a theoretical model of the data $Y$ that **might occur (how likely)**  
			- given a **specific outcome**, what are the chances it will happen?
		 **Example**: Kasparov only wins **one game** of the six ($Y = 1$)
			how **likely** is Kapsarov to only win **one game** given his chances to win ($π$) ?
			$L(π|y=1)$ for any win probability $π$ $∈{0.2,0.5,0.8}$
			$L(π|y=1)=f(y=1|π)=(61)π1(1−π)6−1=6π(1−π)5$ 
		- **IMPORTANT:** 
			1. here, the *likelihood* is examining different **win chances** given a **specific outcome**; this is not like how the conditional pmf of $Y$ looks at at the chances of a **specific outcome** given a random **win chance**
			2. the *likelihood* function **doesn't sum to one across pi**; it is **NOT** a probability model ![[Pasted image 20261223190416.png]]- this shows that, since he only had one win, it was likely that he only had a 0.2 win chance to win anyway, since its **most likely** that the true win chance was closest to 0.2 
		- **Probability mass functions vs likelihood functions**
			- When $π$ is known, the *conditional pmf* $f(⋅|π)$ can compare **probabilities** of different possible values of data $Y$ occurring with $π$
				$f(y1|π)$ vs $f(y2|π)$
			- When $Y = y$ is known, the *likelihood function* $L(⋅|y)=f(y|⋅)$ can compare the **relative likelihood** that observing data $y$ occur under different possible values of $π$
				$L(π1|y)$ vs $L(π2|y)$ 
			Thus, $L(⋅|y)$ should be used when you want to see how likely data Y is given different pi values 
- [2.3.4] *Normalizing constant* 
	- **balances prior and likelihood information** for the Bayes' Rules 
	- To find the *normalizing constant*, we must find the **total probability** that Kasparov would win $Y = 1$ game across **all possible win probabilities** (i.e., you know both the outcome and the different win probabilities)