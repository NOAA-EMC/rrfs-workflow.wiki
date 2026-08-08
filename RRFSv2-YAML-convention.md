
1. For all filters that "reduce obs space", we need to use "Remove" instead of "Reject" in the comment and the associated "identifier.name".

2. Each filter needs to have an "identifier" section:
```
identifier:
  name: TimeWindowCheck
  logging: false
  diagnostic flag new: false
```
The "logging" and "diagnostic flag new" will default to "false" and we will gradually turn on some of them based on the realtime needs.

