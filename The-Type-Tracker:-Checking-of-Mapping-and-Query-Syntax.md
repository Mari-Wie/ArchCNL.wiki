One problem making the use of ArchCNL harder to learn is the lack of syntax checks for mappings and queries. If a non-existent connection is used in a query, the user is not presented with an error message. Instead, he only receives an empty result table. Figuring out that this return value is incorrect requires a lot of intuition that especially beginners are struggling with. In the case of mappings, this problem is even bigger as the result of a mapping definition can only be checked in the resulting database.

That's why there is a need for support tools. One such tool is the type-tracker located in the VariableManager class. It determines the dynamic types of all variables used in an AndTriplets. This way contradictory usage of variables can be detected and reported to the user. The type tracker is used both in the mapping and query editor.

The idea behind the algorithm is as follows:
1. At the beginning of a check all variables can have all possible dynamic types (possible dynamic types are all sub-classes of ActualObjectType). There are no type conflicts.
2. For each Triplet in the AndTriplets the set of possible types of a variable is set to the intersection of all previously possible dynamic types of that Variable and all possible types allowed by the predicate (the Relation) of that Triplet. For this purpose each Relation stores a set of all allowable dynamic types for both the subject and the object positions. This information is taken from the ontologies (e.g. main, famix and conformance).
3. If the set of possible dynamic types of a variable is empty a contradictory usage is detected and reported.

The feature has the possibility to greatly decrease the effort required to learn ArchCNL.