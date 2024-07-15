On this page, we will explain the basic concepts of projections independently from any technologies.

## Parameter Types
A pattern can have 5 types of parameters:

### Argument
An argument denotes a variable AST node that must have one of a list of specified node types. Hence it is defined by the following parameters:
- **name**: Name of the argument
- **types**: A list of AST node types

### Context Variable
A context variable represents a variable that must have been declared in a higher-level scope of the current code block and carries information that is required for a projection in the current block to function properly.
It is defined by a single parameter:
- **name**: Name of the context variable. Must be exactly the same as the corresponding identifier in the code.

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

### Block
A block acts as a placeholder for an actual block of code to indicate that a code block is expected in its position in the pattern. It is defined by a single parameter:
- **context variables**: A set of context variables that are required inside the block.

## The Structure of Projections and Widgets
From the definitions of the parameter types, we have seen that some parameters reference other patterns which results in a nested structure of patterns. These referenced patterns also each belong to a projection that has widgets replace the code matched by the pattern. This implies that patterns that contain chain or aggregations cannot be replaced by a single pattern but require multiple widgets. Each chain or aggregation is a boundary for the widgets of a projection. For example, a pattern like
```typescript
`${dataframe}.select${columnsAggregation}`
```
could match the code snippet
```python
weather_data.select("station", "date")
```
This pattern would then require two widgets: One to replace the part `weather_data.select(` left to the aggregation and one to replace the part `)` right to the aggregation.

This leads to a hierarchical structure of projections where we distinguish between root projections and subprojections. As the name suggests, a root projection's pattern is not directly referenced by any other pattern. All dependent projections, whose patterns are referenced in other patterns, are subprojections.