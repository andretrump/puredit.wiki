On this page, we will explain the basic concepts of projections independently of any technologies.

**Definitions:**
> A **projection** is a pair of a parametrized syntax tree pattern and 0..n dynamically rendered GUI widgets to display code that matches the synatx tree pattern in a different way.

> A **projectional editor** is an editor that holds a set of projections and scans any opened code file for the patterns of the projections. If a projection's pattern matches, the correspoding code is replaced in the editor by the projection's widgets.

## The Structure of Projections
To flexibly represent complex code structures, patterns, and hence also projections form a hierarchical structure. We therefore distinguish root projections and subprojections. As the name suggests, a root projection forms the root of a complex projection and can utilize multiple subprojections which in turn can utilize other subprojections such that projections can be nested arbitrarily deeply.

## Patterns
To allow the patterns to flexibly match different variants of code that semantically represent the same operation, the patterns defined for projections are parameterized. A pattern is therefore a statement or a part of a statement where some parts of the code are replaced by parameters. We distinguish three types of patterns:
- **Statement Pattern**: A pattern that covers an entire statement and is used in a root projection.
- **Expression Pattern**: A pattern that only covers a part of a statement and is used in a root projection.
- **Subpattern**: A pattern that is used in a subprojection. Since subprojections are used as parts of a root projection or another subprojection they always cover only parts of statements.

We currently provide five types of parameters that can be used to parameterize patterns:

### Argument
An argument denotes a variable AST node that must have one of a list of specified node types. Hence it is defined by the following parameters:
- **name**: Name of the argument
- **types**: A list of AST node types

### Context Variable
A context variable represents a variable that must have been declared in a higher-level scope of the current code block and carries information that is required for a projection in the current block to function properly.
It is defined by a single parameter:
- **name**: Name of the context variable. Must be exactly the same as the corresponding identifier in the code.

### Block
A block acts as a placeholder for an actual block of code to indicate that a code block is expected in its position in the pattern. It is defined by a single parameter:
- **context variables**: A set of context variables that are required inside the block.

### Aggregation
An aggregation represents a sequence with unrestricted length of other patterns within a statement. It is defined by the following parameters:
- **name**: Name of the aggregation
- **type**: The node type to aggregate (e.g. argument_list or list in Python). This should be a node type where we expect the child nodes to follow certain patterns.
- **part patterns**: A list of patterns that we expect the child nodes of the aggregated node to follow. 
- **start pattern (optional)**: For some node types, the first child has a specific function and therefore follows another pattern than its siblings. For example in Python, a slice expression like `my_tensor[0:50:2]` has four child nodes. The first of which is the identifier `my_tensor`, the other ones are `0`, `50`, and `2`. The first child node will always be the expression we apply the slicing to.
- **context variables**: The context variables that might be required in the aggregation parts.

### Chain
A chain represents a chain of function calls or attribute accesses. It is defined by the following parameters:
- **name**: Name of the chain
- **start pattern**: Pattern that represents the first part of the chain.
- **link patterns**: Patterns that represent the function class or attribute accesses.
- **minimum length** (default: 2): Minimum number of chain links.
- **context variables**: The context variables that might be required in the chain start or links.

## Widgets
Besides the pattern, a projection consists of zero, one or more widgets that display the code matched by the projection's pattern. Projections whose pattern only has parameters of type argument, context variable, and block require exactly one widget. If, however, the pattern contains parameters of types chain or aggregation, the projection might require more than one widget, depending on the position of the chain or aggregation. Since chains and aggregations are essentially placeholders for other patterns that we expect at the respective position, these areas in the code are displayed in the projectional editor through the widgets belonging to these other patterns. Consequently, each chain and each aggregation splits the code area covered by a projection.<br/>
**Example:**
```python
weather_data.select("date", avg_temp="Avg. Temp", city="Station.City")
```
Assume we want to model the dataframe we select from as an argument and the columns we select (the arguments of the select function) as an aggregation. The root projection would then have two widgets: One widget covering the code part `weather_data.select(` and one widget covering `)`, while the arguments are covered by corresponding subprojections.

> **NOTE:** Every piece of code that is matched by a pattern **must** also be replaced by some non-empty widget! 

It is technically possible to make parts of the code "disappear" by replacing it with an empty widget. However, the use of empty widgets is **strongly discouraged** since this will lead to confusing and unintuitive behavior of the projectional editor. It does not matter if the replacement resides in the root projection or some subprojection, but there must be some visible replacement for each matched piece of code.

If a chain covers the head of a matched piece of code from the first character or the tail of a matched piece of code up to and including the last matched character, then no additional widget is required in the projection.<br/>
**Example:**
```python
filtered_data = weather_data.select(avg_temp="Avg. Temp", city="Station.City").filter(pl.col("avg_temp") > 20)
```
Assume we want to model the result dataframe as an argument and the following chain of function calls as a chain. Then the root projection would have one widget to replace `filtered_data =` while the remaining parts are covered by the chain start and the chain links.

There are even cases when a projection has no widgets at all, namely when the pattern only consists of a chain. Then the entire code matched by the projection is covered by the widgets of the subprojections of the chain start and the chain link patterns.<br/>
**Example:**
```python
weather_data.select(avg_temp="Avg. Temp", city="Station.City").filter(pl.col("avg_temp") > 20)
```
Assume we want to model the entire statement as a chain. The pattern would only consist of a chain. Since every part of the code is either the chain start or a chain link, the root projection would not have any widgets.