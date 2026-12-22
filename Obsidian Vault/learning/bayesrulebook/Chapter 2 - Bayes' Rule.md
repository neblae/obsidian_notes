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
		- $P(A|B) != P(B|A)$ 
	- *Independent Events* 
		- Two events $A$ and $B$ are *independent* **if and only if** $B$ occurring doesn't tell you anything about if $A$ occurs too: $P(A|B) = P(A)$ 