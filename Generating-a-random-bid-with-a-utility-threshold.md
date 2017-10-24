**Beware that if `utilityThreshold` is really high (e.g. 0.9), there might not be a possible offer in given preference profile.**  
*To be safe, compare your `utilityThreshold` with `this.utilitySpace.getMaxUtilityBid()`.*
```java
public Bid generateRandomBidWithUtility(double utilityThreshold) {
      Bid randomBid;
      double utility;
      do {
          randomBid = generateRandomBid();
          try {
              utility = utilitySpace.getUtility(randomBid);
          } catch (Exception e)
          {
              utility = 0.0;
          }
      }
      while (utility < utilityThreshold);
      return randomBid;
  }


```