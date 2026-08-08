

1. For all filters that "reduce obs space", we need to use "**Remove**" instead of "Reject" in the comment and the associated "identifier.name".

2. Each filter needs to have an "**identifier**" section. It allows each filter has a unique "filter ID" so that we can reference, add/modify/remove them more easily and straightforward.
```
identifier:
  name: TimeWindowCheck
  logging: false
  diagnostic flag new: false
```
The "logging" and "diagnostic flag new" will default to "false" and we will gradually turn on some of them based on the realtime needs.    
For those filters which absolutely don't have the logging or diagnostic flag needs, we may remove the corresponding two lines.

3. The first filter of each obs space should be the `AcceptList` filter for the new outer loops. It **resets** all the QCflags marked in the previous outer loop so that we can do the QC process from a fresh start for the new outer loop.
```
- filter: AcceptList
  apply at iterations: 1
  identifier:
    name: NewLoopReset
```