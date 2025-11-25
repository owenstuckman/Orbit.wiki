#gamified 

# Core
---

- most difficult problem in the system
- multiple options and approaches, idea is to promote a harsh quality system which allows failing fast
- quality system data is used to automatically pass/fail requests 
- functions similarly to letting PRs through, could allow peers to do QC in some instances 

# The Problems
---

- can't make it really easy to reject, as would just reject and get a pay out every time
- can't make it really easy to pass, as will pass everyone
- need to keep as convenient as possible, as if it is a PITA then no one will want to complete 
- in other words, need to find a rate to balance the two , and need automated ways people are checking each other's quality and disagreeing
	- then needs to be escalated to a higher quality figure 

# The Solution
---

- each task is randomly checked by the quality control person
- this quality control can be done by team mates, just in the system will be a 'peer-review' instead of an 'independent review '
- basically this just demarks a person who is solely focused on quality in the system versus purely peer review, and ultimately the entire system could be used by one or another, just different weights are used
- this marked data is then used to train an ai model
- idea is the model could also then be applied to task completion, as similar concept of designating if task is of quality vs not of

fairly straightforward in concept, just leads to the below feedback loop from an operations standpoint. 
```mermaid 
flowchart TD

A(Task completed) --> B(Random Quality Review)
B --> C(Success)
B --> D(Failed)
D --> |Task is resent and redone|A
```

Now, with an automated system in place, it gets a little more complicated:

```mermaid 
flowchart TD 

A(Task completed) --> |Always sent to| B(AI Review)
A --> |Random selection| E(Human Review)

B --> C(Success)
B --> D(Failed)
D --> |Task is resent and redone|A

D --> |AI review fails it| E

E --> C
E --> D

C --> F(Payout to all involved parties )
```


# Applying a Model
---
See claude chat: https://claude.ai/chat/cc63f34e-2275-497c-9c53-f3b5f0f2e475

This is a problem to be honest, main thing is picking a model and finding what works. 

I am thinking something like BERT as I will be tying the contents of the task completion with the task itself, def could do like a random forest real quick though for testing. 

- [ ] pick a model and get it working
- [ ] in other words, f it we ball and show results 

The concept is still there, the issue to focus on for now is getting proper and high quality data to train something on.

What is necessary beyond the classifier (0/1) is the confidence interval, which can be applied in shapely values.  

# Working the Data Itself For Quality
---

Concept is to apply a weighting to different QCs. Peer has weight 1, where external has weight 2. 

Overall pretty simple and straightforward, and just will influence some of the stats, and in theory when training the model will have an effect.  

Something to consider is effective sample size:
$$ ESS = (\sum w_j)^2 / \sum (w_j)^2$$


# The Approach to Payouts
---

Oh boy oh boy.

Lot of thoughts here and pretty complicated, but at the base level the simplest solution is just a flat rate.

## Approaches
- the flat payout ie. just 10% or a fixed rate goes to QC every time for reviewing
- shapley value approach 
- colby's interval approach 

#### Flat Payout
- Fairly straightforward, ratios are determined. 
- Then a window is determined for how much time QC has to review something before their payout is nulled.
- Then things naturally occur, if QC does not get to a task, the user gets a pay out. 
- Could also have the option to decay the QC value over time, would be a large decay though -> this concept could be granularized to an by the organization concept. 

#### Shapley Value

here go folks. if you are reading this (including myself)... ***buckle up***

So the concept is to apply shapely values, and determine a 'first-pass value' by using historical data. So for example say I usually complete tasks that are of high quality (ie the model also predicts it will pass quality), I (task completer) receive a higher value for the first pass. Hence, if the task does not appear to be of quality, more value is attributed to quality control, which then to an extent **flags** the task for a quality control person to complete the task. 

Other players could also be involved in this system, but that's for another day... Just seems to complicate things for now.
- [ ] add in other players to this system

In simpler terms:
- first pass is determined from the model which demarcates if it will pass quality or not
- the model provides a confidence score, which determines initial pay out amounts (99% confidence, 90%, etc.)
	- This is done so if the model is extremely confident what someone has done is of quality, the QC system does not check it. If it is low, then the QC system checks it. 
	- Only consideration is at some points high confidence tasks do need to be verified, but the application of the model makes it easier for someone to look at it. 
- This encourages behavior where QC will check 'higher risk' -> lower confidence instances more often, and also with this shapely value application rewards them for finding issues with high confidence problems, attacking both ends. 
- Then the model will loop (depending on manual QC pass, and calculate new values)

[[Shapley Value Approach Document]]



#### Interval Approach

Original Concept:

![[Pasted image 20251121011224.png]]

The main concept here is to have some type of window where the employee earns over an interval or vice versa. 
- would just be set, but I think colby had more ideas.
- Basically just could apply an exponential distribution to what QC got for payout per review 