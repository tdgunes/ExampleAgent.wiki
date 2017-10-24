```java
/**
     * Gets a random value for the given issue.
     *
     * @param currentIssue
     *            The issue to generate a random value for
     * @return The random value generated for the issue
     * @throws Exception
     *             if the issues type is not Discrete, Real or Integer.
     */
    protected Value getRandomValue(Issue currentIssue) throws Exception {

        Value currentValue;
        int index;

        switch (currentIssue.getType()) {
        case DISCRETE:
            IssueDiscrete discreteIssue = (IssueDiscrete) currentIssue;
            index = (rand.nextInt(discreteIssue.getNumberOfValues()));
            currentValue = discreteIssue.getValue(index);
            break;
        case REAL:
            IssueReal realIss = (IssueReal) currentIssue;
            index = rand.nextInt(realIss.getNumberOfDiscretizationSteps()); // check
                                                                            // this!
            currentValue = new ValueReal(
                    realIss.getLowerBound() + (((realIss.getUpperBound() - realIss.getLowerBound()))
                            / (realIss.getNumberOfDiscretizationSteps())) * index);
            break;
        case INTEGER:
            IssueInteger integerIssue = (IssueInteger) currentIssue;
            index = rand.nextInt(integerIssue.getUpperBound() - integerIssue.getLowerBound() + 1);
            currentValue = new ValueInteger(integerIssue.getLowerBound() + index);
            break;
        default:
            throw new Exception("issue type " + currentIssue.getType() + " not supported");
        }

        return currentValue;
    }


    /**
     * Generates a random bid which will be generated using this.utilitySpace.
     *
     * @return A random bid
     */
    protected Bid generateRandomBid() {
        try {
            // Pairs <issue number, chosen value string>
            HashMap<Integer, Value> values = new HashMap<Integer, Value>();

            // For each issue, put a random value
            for (Issue currentIssue : utilitySpace.getDomain().getIssues()) {
                values.put(currentIssue.getNumber(), getRandomValue(currentIssue));
            }

            // return the generated bid
            return new Bid(utilitySpace.getDomain(), values);

        } catch (Exception e) {

            // return empty bid if an error occurred
            return new Bid(utilitySpace.getDomain());
        }
    }
```