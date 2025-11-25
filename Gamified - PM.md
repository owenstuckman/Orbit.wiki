#gamified 


# Payout

concept is profit sharing at a PM level akin to a salesperson.

So the payout is set by the company, say variable x for example.

#### Example:

So if a project is 100k, and they spend 80, they get x * 20
$$ payout = (base - spent)*x$$
where x is the rate they get .

tasks are how the money is spent, and can use an arbitrary 'story points' system, which is then converted into real money. A base of story points comes from the base budget for the project 
### Where does the base come from:

The concept is the PM is the one who sets the budget, rather than the company. So the company simply says, here's 100k, get the job done, and the PM figures it out. 

The way to deal with this is the PM needs flexibility, but not too much flexibility.

#### For example: 

Say a PM does his first job with the 100k:
$$ payout = (base-spent) *X$$
$$ payout = (100,000 - 10,000) *x, x = .5$$
So this incentivizes them to undershoot. Say they use all 10k and the project is up, what do they do?

### Overdraft Consequences:

Say the PM uses up all their 'points' and needs to go over. They can automatically draw more funds, but at a rate higher than they get typically paid out: in other words an arbitrary $X *1.5$

So the equation comes to this:
$$ payout = ((base - spent) * X) - (overdraft * (1.5 * X)) + salesbonus$$
This does result in a 'negative payout', which on payroll just means 0. This simply means it takes away from their paycheck. 

#### A note on overdrafts:

The complication in this system is the negative balance. So why would someone ever keep the project? There needs to be a reward on project completion, no matter what. Additionally, dropping the project should have consequences (marks the account).

So here is how the payout of a full project cycle will work:

Also see [[Gamified - Sales]] to see how bonuses work on the project if the project is not picked up
$$ payout = ((base - spent) * X) - (overdraft * (1.5 * X)) + ((daysleft < 7) -> e^{-r*project*(7-daysleft)})$$


#### A note on sales:
- the salesperson can always adjust to lower their pay to up the project pay 
- basically if the project is not going to get done, the payout should go to full anyways, but if they are concerned about the deadline still they can push more into it to get it picked up
- this allows for very harsh penalties if project is not taken


```mermaid
flowchart TD

A(Project sold) --> B(Waiting period)
B --> C(PM Picks up before bonus)
B --> D(PM picks up after bonus)
B --> E(Project not picked up w/ window)

C --> |Full pay for the salesperson|A
D --> |Partial pay for sales|A

E --> F(Emergency inflation / completion of project)
F --> G(Salesperson review)
F --> A


```
