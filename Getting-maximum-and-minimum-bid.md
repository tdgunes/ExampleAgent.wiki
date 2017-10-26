You can simply get the maximum bid by:

```java
try {
    Bid minBid = this.utilitySpace.getMinUtilityBid();
    Bid maxBid = this.utilitySpace.getMaxUtilityBid();
} catch (Exception e) {             
    e.printStackTrace();            
}
```