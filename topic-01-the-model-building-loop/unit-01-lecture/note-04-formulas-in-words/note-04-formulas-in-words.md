---
order: 5
---

# Week 1 Formulas, in Words

Every formula from the lecture. Read the top row first, then look straight down.

> **A formula is a sentence in shorthand.** If a symbol looks strange, look at the words above it.

## Part 1. Warm-up: what you already know

**A model** turns what we know into a guess.

|   |   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|
| **In words** | the guess | is | the rule | used on | what we know |  |
| **In maths** | $\hat{y}$ | $=$ | $f$ | $($ | $x$ | $)$ |
| **With numbers** | $1$ | $=$ | $f$ | $($ | $\text{34, technician, mobile}$ | $)$ |

*Say it: "y hat equals f of x."*

**The same line, three times.** You have met it in three spellings. The little letter is always **the dials**.

| Where | How it was written | The dials |
|---|---|---|
| Evolution, Week 3 | price $= a\times\text{size}+b$ | $a$ and $b$ |
| Data Handling, Week 7 | $\hat{y}=f_\theta(x)$ | $\theta$, say "theta" |
| This module | $\hat{y}=f_w(x)$ | $w$, for "weights" |

**Training:** count the mistakes, then make them small. For each row, $m_i$ is 1 if the guess was wrong and 0 if it was right.

|   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|
| **In words** | the average mistake | is | shared over all $n$ rows | add up, row by row | the mistake on row $i$ |
| **In maths** | $L$ | $=$ | $\dfrac{1}{n}$ | $\displaystyle\sum_{i=1}^{n}$ | $m_i$ |
| **With numbers** | $0.25$ | $=$ | $\dfrac{1}{4}$ |  | $(0+0+1+0)$ |

|   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|
| **In words** | the best dials | are | the dials that give the smallest | average mistake |
| **In maths** | $w^{*}$ | $=$ | $\arg\min_{w}$ | $L(w)$ |

*Say it: "w star is the w that gives the smallest L of w."* You met it in Data Handling as $\theta^{*}=\arg\min_\theta L(\theta)$. Picture the hillwalker in fog, walking downhill.

**A chance** says how likely the answer is. It is always between 0 (never) and 1 (certain).

|   |   |   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **In words** | how likely | is | the chance that | the answer is yes | when we know | these features |  |
| **In maths** | $p$ | $=$ | $P($ | $y=1$ | $\mid$ | $x$ | $)$ |

*Say it: "the probability that y is one, given x." If $p=0.73$, then out of 100 people like this one, about 73 would say yes.*

## Part 2. What is new in the toolbox

You used logistic regression in Lab 5. Now we open it up.

**Logistic regression, step 1:** add up the pushes to get a score.

|   |   |   |   |   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **In words** | the score | is | where everyone starts | plus | said yes last time | plus | retired | plus | by mobile |
| **In maths** | $z$ | $=$ | $b$ | $+$ | $w_1x_1$ | $+$ | $w_2x_2$ | $+$ | $w_3x_3$ |
| **With numbers** | $1.0$ | $=$ | $-1.3$ | $+$ | $1.6\times 1$ | $+$ | $0.5\times 1$ | $+$ | $0.2\times 1$ |

Each $x$ is a **switch**: 1 if it is true for this person, 0 if not. Each $w$ (a **weight**) is the size of that push.

**Logistic regression, step 2:** squash the score, so that it becomes a chance.

|   |   |   |   |
|:--|:-:|:-:|:-:|
| **In words** | how likely | is | the score, squashed between 0 and 1 |
| **In maths** | $p$ | $=$ | $\dfrac{1}{1+e^{-z}}$ |
| **With numbers** | $0.73$ | $=$ | $\text{squash}(1.0)$ |

You never work this out by hand. Just remember: a big score gives a chance near 1, a very negative score gives a chance near 0, and a score of zero gives exactly one half.

**Gradient boosting (new):** a team of small trees, where each one fixes part of what is still wrong. Suppose the right answer is 10, and the first guess is 6.

|   |   |   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **In words** | the new guess | is | the old guess | plus | a small step | times | what the next tree fixes |
| **In maths** | $\hat{y}_{\text{new}}$ | $=$ | $\hat{y}_{\text{old}}$ | $+$ | $\eta$ | $\times$ | $h(x)$ |
| **With numbers** | $8$ | $=$ | $6$ | $+$ | $\tfrac{1}{2}$ | $\times$ | $4$ |

Next comes 9, then 9.5: small steps, always towards the right answer. $\eta$ ("eta") is the size of the step: the learning rate you know.

**The three kinds, in three sentences:**

| Kind | In words | In maths |
|---|---|---|
| Classical | The guess is a rule with **dials**, set by your table | $\hat{y}=f_w(x)$ |
| Tabular foundation model | The guess comes from the new row **and your whole table**, read together | $\hat{y}=f(x,\ \text{your table})$ |
| Language model | The next word is guessed from **the words so far** | $P(\text{next word}\mid\text{words so far})$ |

## Part 3. The loop: who does the model miss?

**Recall, inside one group.** Sort the mistakes into groups, and work out recall in each one.

| | | | |
|:--|:-:|:-:|:-:|
| **In words** | recall in a group | is | yes people found in this group, out of all the yes people in this group |
| **In maths** | $\text{recall}_g$ | $=$ | $\dfrac{\text{yes and phoned, in group } g}{\text{all yes, in group } g}$ |
| **People who said yes last time** | $0.94$ | $=$ | $\dfrac{178}{189}$ |
| **People never contacted before** | $0.32$ | $=$ | $\dfrac{199}{626}$ |

The model finds nearly everyone who said yes last time, and misses most of the new customers.

## Part 4. Can you trust the score?

**Four habits you already have:**

| Habit | In words | In maths |
|---|---|---|
| Three piles | Homework, mock exam, real exam | $n=n_{\text{train}}+n_{\text{val}}+n_{\text{test}}$ |
| Deal fairly | The same share of yes in every pile | $\bar{y}_{\text{train}}=\bar{y}_{\text{val}}=\bar{y}_{\text{test}}$ |
| Test pile, once | Open it at the very end | |
| Rotate | Five mock exams, and the average | $\bar{s}=\frac{1}{5}(s_1+s_2+s_3+s_4+s_5)$ |

**The share of yes** ($\bar{y}$, say "y bar") is an average of 1s and 0s.

|   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|
| **In words** | the share of yes | is | shared over all $n$ rows | add up | the answers, 1 for yes and 0 for no |
| **In maths** | $\bar{y}$ | $=$ | $\dfrac{1}{n}$ | $\displaystyle\sum_{i=1}^{n}$ | $y_i$ |
| **With numbers** | $0.11$ | $=$ | $\dfrac{1}{9}$ |  | $(0+0+0+0+1+0+0+0+0)$ |

**A time split:** if $t$ is the date of a call and $T$ is today, learn where $t \le T$ and test where $t > T$.

**The "how good" score** (AUC) compares people two at a time: one who said yes, and one who said no.

|   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|
| **In words** | the "how good" score | is | the chance that a yes person's score | beats | a no person's score |
| **In maths** | $\text{AUC}$ | $=$ | $P(\,s_{\text{yes}}$ | $>$ | $s_{\text{no}}\,)$ |
| **With numbers** | $0.75$ | $=$ |  |  | $\tfrac{3}{4}\text{ of the pairs}$ |

*0.5 is a coin toss, and 1 is perfect.*

**The lucky winner (new).** Try a hundred models, keep the best, and part of its score is luck. Here are 100 models that only guess, marked on a small mock exam:

|   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|
| **In words** | the best score | is | real skill | plus | luck, from trying so many |
| **In maths** | $s_{\text{best}}$ | $=$ | $\text{skill}$ | $+$ | $\text{luck}$ |
| **With numbers** | $0.73$ | $=$ | $0.50$ | $+$ | $0.23$ |

On fresh customers the luck is gone, and the winner is back to 0.50. That is why the test pile is opened only once.

## Part 5. Leakage

**One question for every column:** would I know this at the moment of prediction?

|   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|
| **In words** | a column is safe if | the time we know it | is no later than | the time we decide |
| **In maths** | $\text{safe}:$ | $t_{\text{known}}$ | $\le$ | $t_{\text{decide}}$ |

For age this is true. For the length of the call it is not: we only know it *after* the call, so it is a leak.

## Part 6. Better than what?

**Accuracy** is the share of right answers. The square bracket is a little judge: 1 if the guess is right, 0 if not.

|   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|
| **In words** | how often it is right | is | shared over all $n$ people | add up | 1 if the guess is right, 0 if not |
| **In maths** | $\text{accuracy}$ | $=$ | $\dfrac{1}{n}$ | $\displaystyle\sum_{i=1}^{n}$ | $[\,\hat{y}_i=y_i\,]$ |
| **With numbers** | $0.9$ | $=$ | $\dfrac{1}{10}$ |  | $9$ |

A model that always says "no" is right about everyone who said no. So its accuracy is one, minus the share of yes: $1-\bar{y}$. That can be very high, and still find nobody.

**Precision and recall** share the same top. Only the bottom changes. Precision divides by the people you **picked**, recall by the people you **wanted**.

|   |   |   |   |
|:--|:-:|:-:|:-:|
| **In words** | precision: your aim | is | yes people we phoned, out of everyone we phoned |
| **In maths** | $\text{precision}$ | $=$ | $\dfrac{\text{yes and phoned}}{\text{phoned}}$ |
| **With numbers** | $0.75$ | $=$ | $\dfrac{3}{4}$ |

|   |   |   |   |
|:--|:-:|:-:|:-:|
| **In words** | recall: your reach | is | yes people we phoned, out of all the yes people |
| **In maths** | $\text{recall}$ | $=$ | $\dfrac{\text{yes and phoned}}{\text{all yes}}$ |
| **With numbers** | $0.33$ | $=$ | $\dfrac{3}{9}$ |

**Lift** says how many times better we do than phoning people at random.

|   |   |   |   |   |   |
|:--|:-:|:-:|:-:|:-:|:-:|
| **In words** | how many times better | is | yes answers with the model | divided by | yes answers at random |
| **In maths** | $\text{lift}$ | $=$ | $k_{\text{model}}$ | $\div$ | $k_{\text{random}}$ |
| **With numbers** | $5$ | $=$ | $5$ | $\div$ | $1$ |

**Is it really better?** Mark both models on 2,000 slightly different mock exams, and look at the range of the difference. You know this as the **paired bootstrap**.

| Boosting minus logistic regression | Difference | Range | Is zero inside? |
|---|:-:|:-:|---|
| Putting people in order (AUC) | $+0.011$ | $+0.002$ to $+0.020$ | No: a real difference, but a small one |
| Yes answers in ten calls | $+0.19$ | $-0.01$ to $+0.39$ | Yes: it could still be luck |

## Practise

Cover the top row of any table, look at the maths, and say the sentence. Ten minutes of this is the best revision for the quiz.
