
#gamified

# Core Ideas

- payment is a function of output and base salary
- basically employees select how much they want their pay to be on output and vice versa
- rewards higher risk -> higher ouput
- employees have a level (internal) and a training level (allowed tasks)
- employees have roles, so only have access to certain tasks / permissions 

# Payment / Salary

The concept is an employee when hired will have a base salary, and part of their salary is based on output (task completion)

In concept too, don't necessarily need to come up with a salary, and just can do payouts based off of a ratio (gamma) which determines their rate  

So a given salary calculation would be :
$$salary = s * r + \sum_{i=1}^n \gamma_i (1 - r)$$
where s is total comp (goal), and r is the given rate 
gamma is each task completion (full value of task), given n tasks 

#### Practical Sample

Ex: 
A goal salary is 100k. The employee picks a 70/30 mix. So:
$$ salary = 100,000 * .7 + \sum_{i=1}^n \gamma_i (.3) $$
$$ = 70,000 + completed tasks $$

Hence a slider mix could be easily generated, as the rate will just fluctuate so the average amount of task completions/value provided would equal the base. 

If one went above and beyond, then payment scales up, and a higher rate just means the employee is trading off consistent pay for potential gains. 

#### Edge Cases

A company may want to limit 'risk' by setting bounds or variable bounds, the concept goes beyond this. More or less the company itself could set an arbitrary r, or disregard this system entirely by setting r to 1. 

Other edge cases include just not wanting to allow salaries to be entirely one or the other, or conversely setting r to be 0 or 1, effectively just removing the ability to provide payouts. 

In this edge case (r=1):
$$ salary = external + \sum_{i=1}^n \gamma_i$$
Edge case of bounded r:
$$r=.8 \pm.1$$
Could also apply something like an exponential distribution to r as a function of time
$$
f(t; r(t)) = r(t) \, e^{-r(t) \cdot t}, 
\quad r(t) \in \big[\,1 - t \cdot x,\; 1 + t \cdot x\,\big]
$$
So r can variate by $\pm x$ every year.



# Career Advancement

Career advancement should be as simple as increasing the base, for example a trad salary would just be:
$$ salary = 100,000$$
They may also apply a standard raise, like 3% to account for tax/inflation.
$$ salary = 100,000 * (t*.03) $$ The concept here is to not have any roles / responsibilities necessarily per job (ideally). This depends entirely on implementation. With the new salary model provided above [Payment/Salary](#Payment / Salary). All that changes is the value for s still. 
$$ s = base * (t* .03) $$
Base is just what is negotiated on the sign on. 

An additional 'raise' could also be applied, but in this type of model it would not necessarily matter as output will increase over time, thus increasing pay. Also increasing access to tasks / doing more difficult tasks increases pay.
$$ s = base + raise $$


# Completion / Quality Balance 

The challenging part of this equation is balancing task completion and the quality of the task completed. Since this maximized for output, quality will decrease. Hence random quality reviews need to have relatively high impact. Basically quality needs to be heavily rewarded for finding issues, which will drive out quality problems and drive up quality pay. 

Below describes how this pay balance is attributed. Basically a portion of the task payment will go to the QC.
[[Gamified - QC]]


# Timeline on Completion


1 week is arbitrary, basically need a timeline in which a human can get to it / adjustments on a per week basis can be applied to the task itself. 

So they pay is still automatically a week after expiring, just in case other tasks failed / adjustments to payout need to be done. 

```mermaid 
flowchart TD

A(Task Completed) --> B(PM Approves)
B --> C(Automated QC Review)

C --> |Failed auto review|A
C --> |1 week window wait|D(Payout)
C --> |QC gets to in window|E(Manual QC review)
E --> F(Pass)
F --> G(Failed)
G --> |No payout, process resets| A

```


# Task Acceptance Flow

```mermaid 
flowchart TD
A(Task Accepted) --> |Contract Generated - Exact Value Assigned to Task |B(Task Owned by Employee)
B --> |Metadata generated|C(Task Completed)
C --> |Accepted by project manager / automated QC review|D(Payout)

B --> |Penalty Applied|E(Task failed / reneged)
B --> |Task flagged, and employee flagged|F(Task reassigned)
F --> B
E --> A

D --> G(Random QC Review - human/manual)

G --> |Fail added to emp metadata|H(Failed - payout reduction )
G --> |Pass Added to emp metadata|I(Passed)

H --> E
```

