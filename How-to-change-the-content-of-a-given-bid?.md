To change the content of a bid, use `putValue` method:

```java
     /**
     * Make a new Bid as the current bid but with the value of the issue with
     * the given issueID to the given value.
     *
     * @param issueId
     *            unique ID of an issue.
     * @param pValue
     *            value of the issue.
     */
    public Bid putValue(int issueId, Value pValue)
```
*Please notice that putValue returns **a new bid** with the given value changed. The old bid stays unchanged.*

For example:

```java

```