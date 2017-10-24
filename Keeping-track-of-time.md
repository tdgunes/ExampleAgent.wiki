`AbstractNegotiationParty` class provides a field `TimeLineInfo timeline`, which can be accessed to get timeline information. To do that:

```java
TimeLineInfo timeline = getTimeLine();

// Gets the time, running from t = 0 (start) to t = 1 (deadline).
double time = timeline.getTime(); 

// Amount of time in seconds, or amount of rounds depending on timeline type.
double totalTime = timeline.getTotalTime(); 

// Checking if the negotiation is round based or time based.
Timeline.Type type = timeline.getType();

boolean isRoundBased = type == Timeline.Type.Rounds

// Get amount of seconds passed, or amount of rounds passed depending on the timeline type.
double timeElapsed = timeline.getCurrentTime();
```