From Genius Javadoc: 
> For issues with a continuous range discretization is used. If you want to search the set of generated bids efficiently, consider using SortedOutcomeSpace instead.

```java
BidIterator bidIterator = new BidIterator(this.utilitySpace.getDomain());

while (bidIterator.hasNext()) {
    Bid bid = bidIterator.next();
    // your code here 
}
```