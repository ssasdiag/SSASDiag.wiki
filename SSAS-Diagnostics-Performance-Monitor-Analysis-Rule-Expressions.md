# The Rules for Rule Expressions

The Performance Monitor analysis feature in SSASDiag allows creation of arbitrarily defined rules against any performance counters, not just the fixed rule set initially provided in the tool (primarily for cases involving Analysis Services database performance).  This feature allows any user to create new rules and share them so the rule set can grow over time to cover more scenarios.

Each rule consists of three components.  At least one counter or wildcard counter series must be selected as targets for analysis by the rule.  After selection by dragging from the available counters in the log onto the rule counter list, these can be used subsequently in Rule Expressions, defined in the area below.  Counters can be dragged onto expressions to add them directly.

Rule expressions can have differing cardinality.  Scalar expressions simply return a single value, like a constant number, or another scalar expression that resolves to a number.  Single counters without a wildcard also produce scalar expressions when any counter functions are invoked on them, or otherwise.  The special Count counter function resolves to a scalar number even when wildcard counters are selected.  Otherwise, counter functions retain the cardinality of the wildcard counters from which they are taken.

At least one scalar rule expression must be defined as the error threshold value, and another as an optional warning threshold value.

Beyond scalar expressions, rules support counter expressions and wildcard expressions too.  Entire counters and wildcard counters can be combined with others, to create new series that combine each data point for the underlying counters.  These can then be used instead of the underlying counter series from which they were drawn, as the basis of complex comparisons in a rule.  There are a few simple constraints for combining wildcard counters, though:

1) Counters without any wildcards are always combinable with any other counters, wildcard or not.  The result produces a new wildcard counter with the same underlying objects originally represented in the wildcard, but with the singular series combined with each wildcard series the same.

2) Series with wildcards can only be combined with other series having the same root path.  For example, LogicalDisk\*\*, which represents all of the logical disk counters, for all of their instances, cannot be combined with Memory\*, representing all memory counters.  However, one could combine a specific memory counter with LogicalDisk\*\*, to add or subtract its values at each point in time to the values of each underlying disk instance (not that you would do that specifically, but just as one example of a permissible wildcard counter expression).

Below are some examples of valid and invalid expressions.

## Valid examples:

* [PhysicalDisk\% Disk Read Time\*] + [Memory\Available MBytes] <-- wildcard counter with single counter, ok
* [PhysicalDisk\% Disk Read Time\*] + (([Memory\Available MBytes] + [Memory\*].Count) * 1024) <-- wildcard counter, single counter, scalar function, and scalar, ok.
* [PhysicalDisk\% Disk Read Time\*].Avg + [Memory\*].Count <-- wildcard counter function with cardinality, plus scalar Count function, ok.
* [PhysicalDisk\% Disk Read Time\*] + [PhysicalDisk\Avg. Disk Read Queue Length\*]  <-- wildcard counters with same cardinality, ok. (Both resolve to different counter, for the same list of disks, and can be combined then.)

## Invalid examples:

* [PhysicalDisk\% Disk Read Time\*] + [Memory\*], wildcard counters with different cardinality, invalid.
* [PhysicalDisk\% Disk Read Time\*].Avg + [Memory\*].AvgExcludeZero, wildcard counter functions of different cardinality, invalid.

One final caveat is that expressions can refer to other expressions of matching wildcard cardinality, singular series, or scalar types, but can only refer to expressions prior to them in the list.  Expressions are parsed from the top of the list down.

If it all sounds confusing, just try creating a rule or look at existing rules for good examples, and it should quickly become more apparent how they can work.  The user interface will validate the expressions and inform you why they are invalid if any constraints are violated.

With wildcard counters, the threshold check is made against each counter in the series individually, and the rule will warn or fail if any counters within it do, but also highlight the warning/failing instances accordingly, in addition to highlighting the threshold regions, so you can identify specific failure points easily in the output.