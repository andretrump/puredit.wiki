In this section, we describe the two ways to define projections. A projection is essentially a pair of a parametrized pattern and a set of dynamically rendered widgets to display the parts of the code matched by the pattern.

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
- **type**: The node type to aggregate (e.g. argument_list or list in Python). Ths should be a node type where we expect the child nodes to follow certain patterns.
- **part patterns**: A list of patterns that we expect the child nodes of the aggregated node to follow. 
- **start pattern (optional)**: For some node types, the first child has a specific function and therefore follows another pattern than its siblings. For example in Python, a slice expression like `my_tensor[0:50:2]` has four child nodes. The first of which is the identifier `my_tensor`, the other ones are `0`, `50`, and `2`. the first child node will always be the expression we apply the slicing to.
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

## Example: A short chain with an aggregation
 We illustrate the two ways to create projections in a simple example: We create projections required to match the following code.
```python
result = weather_data.select(
    "station",
    "date",
    wind_speed="windStrength"
).drop_nulls()
```

## JSON- or YAML-based Projections

## TypeScript-based Projections
