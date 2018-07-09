# The Rules for Rule Expressions

The Performance Monitor analysis feature in SSASDiag allows the creation of arbitrarily defined rules against any performance counters, not just a fixed rule set initially provided in the tool, so it can be expanded over time and any user can create new rules.

Each rule consists of three components.  At least one counter or wildcard counter series are selected as targets for analysis by the rule.  After selection by dragging from the available counters in the log onto the rule counter list, these can be used subsequently in Rule Expressions, defined below.  

Rule expressions can have differing cardinality.  Scalar expressions simply return a single value, like a constant number, or another scalar expression that resolves to a number.  Single series without a wildcard also produce scalar expressions when any counter functions are invoked on them.  The special Count counter function resolves to a scalar number even when wildcard counters are selected.  Otherwise, counter functions keep the same cardinality as the wildcard series from which they are taken.

At least one scalar rule expression must be defined as the error threshold value, and an optional warning threshold value.

Series can be combined with other series, to create new series, within expressions also.  These can then be used instead of the underlying counter series from which they were drawn, for the basis of complex comparisons in a rule.  There are simple rules for combining series, though:

1) Series without any wildcards are always combinable with any other series, wildcard or not.  The result produces a new wildcard series with the same counters originally in the wildcard, but the singular series combined with each wildcard series.

2) Series with wildcards can only be combined with other series with the same root path.  For example, LogicalDisk\*\*, which represents all of the logical disk counters, for all of their instances, cannot be combined with Memory\*, representing all memory counters.  However, you could combine a specific memory counter with LogicalDisk\*\*, to add or subtract its values at each point in time to the values of each disk counter (not that you would do that specifically, but just one example of a permissible expression):

## Valid examples:

* [PhysicalDisk\% Disk Read Time\*] + [Memory\Available MBytes] <-- wildcard counter with single counter, ok
* [PhysicalDisk\% Disk Read Time\*] + (([Memory\Available MBytes] + [Memory\*].Count) * 1024) <-- wildcard counter, single counter, scalar function, and scalar, ok.
* [PhysicalDisk\% Disk Read Time\*].Avg + [Memory\*].Count <-- wildcard counter function with cardinality, plus scalar Count function, ok.
* [PhysicalDisk\% Disk Read Time\*] + [PhysicalDisk\Avg. Disk Read Queue Length\*]  <-- wildcard counters with same cardinality, ok. (Both resolve to different counter, for the same list of disks, and can be combined then.)

## Invalid examples:

* [PhysicalDisk\% Disk Read Time\*] + [Memory\*], wildcard counters with different cardinality, invalid.
* [PhysicalDisk\% Disk Read Time\*].Avg + [Memory\*].AvgExcludeZero, wildcard counter functions of different cardinality, invalid.
