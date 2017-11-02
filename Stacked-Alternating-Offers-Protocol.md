## How does Stacked Alternating Offers Protocol for Multilateral Negotiation work?

According to this protocol [1], all of the participants around the table get a turn per round; turns are taken clock-wise around the table. The first party starts the negotiation with an offer that is observed by all others immediately. Whenever an offer is made the next party in line can take the following actions:

1. **Make a counter offer** (_thus rejecting and overriding the previous offer_)
2. **Accept the offer**
3. **Walk away** (e.g. _ending the negotiation without any agreement_)

This process is repeated in a turn taking clock-wise fashion until reaching an agreement or reaching the deadline. To reach an agreement, all parties should accept the offer. If at the deadline no agreement has been reached, the negotiation fails.

### Example Illustration: 

Assume that there are three parties negotiating. _The first party_ makes an offer (`Offer A`).   

![](https://raw.githubusercontent.com/tdgunes/ExampleAgent/master/wiki/1.png)

_The second party_ can accept this offer or make a counter offer or walk way. Let assume that she decides to make a counter offer (`Offer B`).

![](https://raw.githubusercontent.com/tdgunes/ExampleAgent/master/wiki/2.png)

Assume that _third party_ and _the first party_ accept the current offer on the negotiation table. Since they all agree on this offer (i.e. `Offer B` made by the second party), the negotiation ends with this offer.

![](https://raw.githubusercontent.com/tdgunes/ExampleAgent/master/wiki/3.png)

## Which offer does the agent evaluate ?

The agent always evaluate the last offer made during the negotiation and the first party always start with an offer. An example is given below:

**Round: 1**
1. _Party 1_ makes an offer; lets say `c1`.
2. _Party 2_ can accept this offer or make a counter offer. Lets make a counter offer `c2`.
3. _Party 3_ can accept `c2` or makes a counter offer. Lets say it accepts this offer.

**Round 2:**
1. _Party 1_ can accept the `c2` or make a counter offer. Lets say accept then the negotiation ends with `c2`.

## Related Questions

* [How does a round finish, according to SAOP?](https://github.com/tdgunes/ExampleAgent/issues/6)

## References

[1]: [Aydoğan R., Festen D., Hindriks K.V., Jonker C.M. (2017) Alternating Offers Protocols for Multilateral Negotiation. In: Fujita K. et al. (eds) Modern Approaches to Agent-based Complex Automated Negotiation. Studies in Computational Intelligence, vol 674. Springer, Cham](https://link.springer.com/chapter/10.1007/978-3-319-51563-2_10#citeas)