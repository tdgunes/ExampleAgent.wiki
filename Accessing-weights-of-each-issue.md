You can access the weights of each issue of your assigned preference profile. 

```java
AbstractUtilitySpace utilitySpace = info.getUtilitySpace();
AdditiveUtilitySpace additiveUtilitySpace = (AdditiveUtilitySpace) utilitySpace;

List<Issue> issues = additiveUtilitySpace.getDomain().getIssues();

for (Issue issue : issues) {
    System.out.println(additiveUtilitySpace.getWeight(issue.getNumber()));
}
```

> Genuis supports other `UtilitySpace` classes as well. The last internation competition (2017) used `AdditiveUtilitySpace` only. The utility of a bid within this space is explained [here](https://github.com/tdgunes/ExampleAgent/wiki/Domains-&-Preference-Profiles).