
# Systems Understanding

Typical sales system with a commission, same application of an 'r' with the [[Gamified - Employee]].

See the [[Gamified - PM]] to understand how payouts flow in terms of projects. 

Sales here is the same as other companies, the idea is they create projects which then flows down the chain. If a project gets sold not at a good price, project managers will not pick it up, which then reflects poorly on sales.

Basically functions as any other sales org and could be plug and play where wanted/needed.


# In Relation to PMs

This should empower sales to have a better communication down the line, since they aren't going to get paid if a PM doesn't want to pick up the project. 

Basically project payout will increase over time for those involved, see more in [[Gamified - PM]], but here's the short and sweet:

- payout is based off an arbitrary $x$ by the company, so this $x$ can be arbitrarily also affected
- in other words, if they are not going to do the project, they pull more money from the sales person. 

# Payout 

Say a sales person gets a rate of $r$ :
$$ commision = r * project$$
This is a contract based thing, and can also be done in a similar manner to a [[Gamified - Employee]]
$$salary = s * r + \sum_{i=1}^n \gamma_i (1 - r)$$
In this specific instance, things are again scaled and pre-negotiated, which differs from the PMs.

$$ salary = 100,000 * .7 + \sum_{i=1}^n \gamma_i (.3) $$

# So how do PMs get affected?

Project bonus increases, directly corresponding to how long it takes someone to pick it up from a sales person. 

It's as simple as the r on an exponential basis with a cliff. 

$$ pmbonus = (daysleft < 7) -> e^{-r*project*(7-daysleft)}$$
or something similar

basically it just provides a bonus, which prevents negatives from occurring and allows them to overdraft safely. Otherwise overdrafts are extremely detrimental