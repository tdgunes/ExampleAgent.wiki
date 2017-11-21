You can access the evaluation of a discrete value by:

```java
AbstractUtilitySpace utilitySpace = info.getUtilitySpace();

AdditiveUtilitySpace additiveUtilitySpace = (AdditiveUtilitySpace) utilitySpace;

List<Issue> issues = additiveUtilitySpace.getDomain().getIssues();

for (Issue issue : issues) {
    int issueNumber = issue.getNumber();
    System.out.println(">> " + issue.getName() + " weight: " + additiveUtilitySpace.getWeight(issueNumber));

    // Assuming that issues are discrete only
    IssueDiscrete issueDiscrete = (IssueDiscrete) issue;
    EvaluatorDiscrete evaluatorDiscrete = (EvaluatorDiscrete) additiveUtilitySpace.getEvaluator(issueNumber);

    for (ValueDiscrete valueDiscrete : issueDiscrete.getValues()) {
        System.out.println(valueDiscrete.getValue());
        System.out.println("Evaluation(getValue): " + evaluatorDiscrete.getValue(valueDiscrete));
        System.out.println("Evaluation(getEvaluation): " + evaluatorDiscrete.getEvaluation(valueDiscrete));
    }

}
``` 

For instance for the preference profile given as an example ([party1_utility.xml](https://github.com/tdgunes/ExampleAgent/blob/master/genius/etc/templates/partydomain/party1_utility.xml)) [here](https://github.com/tdgunes/ExampleAgent/wiki/Domains-&-Preference-Profiles), the output is going to be:

```
>> `Food` weight: 0.19
> Chips and Nuts
Evaluation(getEvaluation): 1.0
Evaluation(getValue): 3
> Finger-Food
Evaluation(getEvaluation): 0.6666666666666666
Evaluation(getValue): 2
> Handmade Food
Evaluation(getEvaluation): 0.6666666666666666
Evaluation(getValue): 2
> Catering
Evaluation(getEvaluation): 0.3333333333333333
Evaluation(getValue): 1
```

A bid for `Food` issue having the `Handmade Food` value, is the best option in terms of the preference profile that the agent received. As the example given the basics:

```
 u(i1, i2, i3, i4) = w1 * u(i1) + w2 * u(i2 ) + w3 · u(i3) + w4 * u(i4)
```

Let's assume that `i1` is `Food`. Then `w1` is `0.19` and `u(i1)` is `0.66`. 




