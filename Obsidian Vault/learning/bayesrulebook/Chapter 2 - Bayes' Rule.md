https://www.bayesrulesbook.com/chapter-2

![[Pasted image 20261221153853.png]]
## 2.1 - Building a Bayesian model for events
- *randomness* in variables/features of an event can be represented using *probability models* 
	- for this lesson, the book is trying to build a model for *fake news articles*: 
	- *prior probability model* -> *model for interpreting exclamation point data* -> *posterior probability model* 
- [2.1.1] **Prior probability model** 
	- first, we must formalize our prior understanding of whether the new article is **fake**:
		- determined that 40% of articles are **fake,** 60% are **real**; 
		- 0.4 *prior probability* that its fake; 0.6 *prior probability* that its real
	 Let $B$  denote the event that an article is **fake** and $B^c$ denote the event that its **not fake**: 
		 $P(B)$ = 0.40 and $P$($B^C$) = 0.60 
	 - this would be the simple *prior model*, only based off of data; a *valid probability model must:* 
		 1. account for all possible events 
		 2. assign prior probabilities to each event
		 3. probabilities must **sum to one** 
- [2.1.2] **Conditional probability & likelihood**
	- this is where you **summarize insights from the data** collected from new articles - in other words, **formalizing observations** that the [exclamation point data] is more compatible with **fake news** than with real news 
		- if an article is **fake**, there is a 26.67% chance it **uses exclamation points** in the title; if it is real, **then** there's only a 2.22% chance is uses exclamation points
	- in this case, this feature **changes probabilities**; the occurrence of an exclamation point depends on (**or is *conditioned* upon**) whether the article is fake
		you can specify *conditional probabilities* given an articles fake status:
			$P(A|B)$ = 0.2667 and $P(A|B^c)$ = 0.0222