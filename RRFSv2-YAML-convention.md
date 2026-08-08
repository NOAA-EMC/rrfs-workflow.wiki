1. YAML configuration should use 2 spaces for indentation consistently. Extra or few indentations should NOT be allowed.    
   This is not enforced currently due to historic reasons, but we will turn on strict YAML lint on this in the future.

2. For all filters that "reduce obs space", we need to use "**Remove**" instead of "Reject" in the comment and the associated "identifier.name".

3. Each filter needs to have an "**identifier**" section. It allows each filter has a unique "filter ID" so that we can reference, add/modify/remove them more easily and straightforward. 
```
identifier:
  name: TimeWindowReduce
  logging: false
  diagnostic flag new: false
```
The `identifier.name` follows the **CamelCase** naming convention, similar to the JEDI obs function naming used in many filters.    
If a filter will "reduce obs space", the last word should be `Reduce`, such as `TimeWindowReduce`

The "logging" and "diagnostic flag new" will default to "false" and we will gradually turn on some of them based on the realtime needs.    
For those filters which absolutely don't have the logging or diagnostic flag needs, we may remove the corresponding two lines.

4. The first filter of each obs space should be the `AcceptList` filter for the new outer loops. It **resets** all the QCflags marked in the previous outer loop so that we can do the QC process from a fresh start for the new outer loop.
```
- filter: AcceptList
  apply at iterations: 1
  identifier:
    name: NewLoopReset
```

5. All filters should have "**apply at iterations: 0, 1**" right after `- filter: xxxx`, excluding the `reduce obs space` filters.

6. 
3. Only use "**reduce obs space**" for the following filters and they only apply at outer loop 0.  All "reduce obs space" filters should be put at the beginning, right after the `NewLoopReset` filter.
```
ObsInvalidReduce
ObsTypeReduce       # Remove other types of obs 
TimeWindowReduce
PolygonReduce       # Remove obs outside of the model domain through the Polygon Check
QcMarkerReduce      # QcMarker >3  (does GSI compute OMB for QM > 3) (QcMarkerReduce)
GaussinThinningReduce
# Some other reduce in satellite DA by following GSI QC   
```

Note: ObsErrorBoundsCheck and obsValueBoundCheck uses "reject" instead of "reduce obs space" as we may still want to check their OMBs.
