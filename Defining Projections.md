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

## Example: A short chain with an aggregation
 We illustrate the two ways to create projections in a simple example: We create projections required to match code like the following:
```python
result = weather_data.select(
    "station",
    "date",
    wind_speed="windStrength"
).drop_nulls()
```
We model the expression on the right side of the assignment as a chain with two link patterns: One for the `select` function and one for the `drop_nulls` function. The pattern for the select function contains an aggregation (the argument list) with two part patterns: One for the plain column and one for the column with an alias.

## YAML- or JSON-based Projections
When we define projections in YAML or JSON, each projection corresponds to one object. Each object has a `type` field that indicates what kind of entity the object represents (e.g. root projection, subprojection or a certain type of parameter). Each projection object additionally has the field `name` and `description` and well as the fields `template`, where the pattern is specified, and the field `segmentWidgets`, where the widgets are specified as an array. All parameters used in the patterns are defined in the field `parameters` which contains an array of objects defining the parameters. In both the `template` and the `segmentWidgets`, the parameters are referenced by their names enclosed in `<% %>`.

All JSON- and YAML-based projection definitions obey to the JSON schema defined [here](https://github.com/andretrump/puredit/blob/main/vscode-extension/extension/src/declarativeProjectionSchema.json). The following code samples show the projection definitions for our example above.

```yaml
- type: packageExtension
  package: py-polars
  rootProjections:
  - type: rootProjection
    name: Polars:Dataframe:Chain
    description: Transform a dataframe.
    template: "<%result%> = <%dataframeChain%>"
    segmentWidgets: [ "Define <%result%> as transformation of" ]
    parameters:
    - type: argument
      name: result
      nodeTypes:
        - identifier

    - type: chain
      name: dataframeChain
      minimumLength: 1
      startSubProjection:
        type: chainStart
        name: Polars:Dataframe:BaseDataframe
        description: Dataframe to transform.
        template: "<%sourceDataFrame%>"
        segmentWidgets:
        - "Dataframe <%sourceDataFrame%> transformed by"
        parameters:
        - type: argument
          name: sourceDataFrame
          nodeTypes:
          - identifier

      linkSubProjections:
      - type: chainLink
        name: Polars:Dataframe:SelectColumns
        description: Drop all nulls in dataframe.
        template: select<%columns%>
        segmentWidgets:
        - "selecting column(s)"
        - "end columns"
        parameters:
        - type: aggregation
          name: columns
          nodeType: argument_list
          partSubProjections:
          - type: aggregationPart
            name: Polars:Column
            description: Column to select from a dataframe.
            template: "<%columnName%>"
            segmentWidgets:
            - "<%columnName%>"
            parameters:
            - type: argument
              name: columnName
              nodeTypes:
              - string

          - type: aggregationPart
            name: Polars:ColumnWithAlias
            description: Column with alias to select from a dataframe.
            template: "<%columnAlias%>=<%columnName%>"
            segmentWidgets:
            - "<%columnName%> as <%columnAlias%>"
            parameters:
            - type: argument
              name: columnName
              nodeTypes:
              - string
            - type: argument
              name: columnAlias
              nodeTypes:
              - identifier

      - type: chainLink
        name: Polars:Dataframe:DropAllNulls
        description: Drop all nulls in dataframe.
        template: drop_nulls()
        segmentWidgets:
        - removing nulls in all columns
        parameters: []
```

The JSON definition equivalent to the YAML definition above reads as follows:
```json
[
  {
    "type": "packageExtension",
    "package": "py-polars",
    "rootProjections": [
      {
        "type": "rootProjection",
        "name": "Polars:Dataframe:Chain",
        "description": "Transform a dataframe.",
        "template": "<%result%> = <%dataframeChain%>",
        "segmentWidgets": [],
        "parameters": [
          {
            "type": "chain",
            "name": "dataframeChain",
            "minimumLength": 1,
            "startSubProjection": {
              "type": "chainStart",
              "name": "Polars:Dataframe:BaseDataframe",
              "description": "Dataframe to transform.",
              "template": "<%sourceDataFrame%>",
              "segmentWidgets": [
                "Define <%result%> as transformation of"
              ],
              "parameters": [
                {
                  "type": "argument",
                  "name": "sourceDataFrame",
                  "nodeTypes": [
                    "identifier"
                  ]
                }
              ]
            },
            "linkSubProjections": [
              {
                "type": "chainLink",
                "name": "Polars:Dataframe:SelectColumns",
                "description": "Drop all nulls in dataframe.",
                "template": "select<%columns%>",
                "segmentWidgets": [
                  "selecting column(s)",
                  "end columns"
                ],
                "parameters": [
                  {
                    "type": "aggregation",
                    "name": "columns",
                    "nodeType": "argument_list",
                    "partSubProjections": [
                      {
                        "type": "aggregationPart",
                        "name": "Polars:Column",
                        "description": "Column to select from a dataframe.",
                        "template": "<%columnName%>",
                        "segmentWidgets": [
                          "<%columnName%>"
                        ],
                        "parameters": [
                          {
                            "type": "argument",
                            "name": "columnName",
                            "nodeTypes": [
                              "string"
                            ]
                          }
                        ]
                      },
                      {
                        "type": "aggregationPart",
                        "name": "Polars:ColumnWithAlias",
                        "description": "Column with alias to select from a dataframe.",
                        "template": "<%columnAlias%>=<%columnName%>",
                        "segmentWidgets": [
                          "<%columnName%> as <%columnAlias%>"
                        ],
                        "parameters": [
                          {
                            "type": "argument",
                            "name": "columnName",
                            "nodeTypes": [
                              "string"
                            ]
                          },
                          {
                            "type": "argument",
                            "name": "columnAlias",
                            "nodeTypes": [
                              "identifier"
                            ]
                          }
                        ]
                      }
                    ]
                  }
                ]
              },
              {
                "type": "chainLink",
                "name": "Polars:Dataframe:DropAllNulls",
                "description": "Drop all nulls in dataframe.",
                "template": "drop_nulls()",
                "segmentWidgets": [
                  "removing nulls in all columns"
                ],
                "parameters": []
              }
            ]
          }
        ]
      }
    ]
  }
]
```

## TypeScript-based Projections
The projections we defined in JSON and YAML above can also be defined in TypeScript. We begin by defining the root projection: To this end, we first define the required parameters using the helper functions imported from `@puredit/parser`. Notice how the chain parameter references the templates from the subprojections below. We then define the pattern as a tagged template string which is passed to the parser through the method `expressionPattern`.

Nest, the widget is defined. Since the sample projection is rather simple and only consists of text, we use the function `simpleProjection` from `@puredit/projections` to define the widget. The function yields a Svelte component which will be rendered in the projectional editor.

The pattern and the widget as well as all subprojections used by the projection or its subprojections are then put together in the root projection object.

```typescript
// main.ts
import { arg, chain } from "@puredit/parser";
import type { simpleProjection, RootProjection } from "@puredit/projections";
import { parser } from "../parser";
import { baseDataframeSubProjection } from "./baseDataframe";
import { selectSubProjection } from "./select";
import { columnSubProjection } from "./column";
import { columnWithAliasSubProjection } from "./columnWithAlias";
import { dropAllNullsSubProjection } from "./dropAllNulls";

const resultDataframe = arg("resultDataframe", ["identifier"])
const dataframeChain = chain(
  "dataframeChain",
  selectStartSubProjection.template,
  [
    selectSubProjection.template,
    dropAllNullsSubProjection.template,
  ],
  1
);
const pattern = parser.statementPattern("Polars:Dataframe:Chain")`${resultDataframe} = ${dataframeChain}`;
const widget = simpleProjection(["Define", resultDataframe, "as transformation of"]);

export const dataFrameChainProjection: RootProjection = {
  pattern,
  description: "Transform a dataframe.",
  requiredContextVariables: [],
  segmentWidgets: [widget],
  subProjections: [
    chainStartSubProjection,
    selectSubProjection,
    columnSubProjection,
    columnWithAliasSubProjection,
    dropAllNullsSubProjection,
  ],
};
```

Next, we define the required subprojections: Code follows a similar structure as for the root projection: We first define the parameters and then use these to construct the pattern. The pattern is then passed to the method `subPattern` of the parser. The widgets are defined as in the root projection and then put together with the pattern in the subprojection object.
```typescript
// baseDataframe.ts
import { arg } from "@puredit/parser";
import { simpleProjection, SubProjection } from "@puredit/projections";
import { parser } from "../parser";

const sourceDataFrame = arg("sourceDataFrame", ["identifier"]);
export const template = parser.subPattern("Polars:Dataframe:ChainStart")`${sourceDataFrame}`;
const widget = simpleProjection(["Dataframe", sourceDataFrame, "transformed by"]);

export const baseDataframeSubProjection: SubProjection = {
  template,
  description: "Dataframe to transform.",
  requiredContextVariables: [],
  segmentWidgets: [widget],
};
```

```typescript
// select.ts
import { simpleProjection, SubProjection } from "@puredit/projections";
import { parser } from "../parser";
import { agg } from "@puredit/parser";
import { columnSubProjection } from "./column";
import { columnWithAliasSubProjection } from "./columnWithAlias";

const columns = agg("columns", "argument_list", [
  columnSubProjection.template,
  columnWithAliasSubProjection.template,
]);
const template = parser.subPattern("Polars:Dataframe:SelectColumns")`select${columns}`;
const beginWidget = simpleProjection(["reading column(s)"]);
const endWidget = simpleProjection(["end columns"]);

export const selectSubProjection: SubProjection = {
  template,
  description: "Select columns from a dataframe.",
  requiredContextVariables: [],
  segmentWidgets: [beginWidget, endWidget],
};
```

```typescript
// column.ts
import { arg } from "@puredit/parser";
import { simpleProjection, SubProjection } from "@puredit/projections";
import { parser } from "../parser";

const columnName = arg("columnName", ["string"]);
const template = parser.subPattern("Polars:Column")`${columnName}`;
const widget = simpleProjection([columnName]);

export const columnSubProjection: SubProjection = {
  template,
  description: "Column to select from a dataframe.",
  requiredContextVariables: [],
  segmentWidgets: [widget],
};
```

```typescript
// columnWithAlias.ts
import { arg } from "@puredit/parser";
import { simpleProjection, SubProjection } from "@puredit/projections";
import { parser } from "../parser";

const columnName = arg("columnName", ["string"]);
const columnAlias = arg("columnAlias", ["identifier"]);
const template = parser.subPattern("Polars:ColumnWithAlias")`${columnAlias}=${columnName}`;
const widget = simpleProjection([columnName, "as", columnAlias]);

export const columnWithAliasSubProjection: SubProjection = {
  template,
  description: "Column with alias to select from a dataframe.",
  requiredContextVariables: [],
  segmentWidgets: [widget],
};
```

```typescript
// dropAllNulls.ts
import { simpleProjection, SubProjection } from "@puredit/projections";
import { parser } from "../parser";

const template = parser.subPattern("Polars:Dataframe:DropAllNulls")`drop_nulls()`;
const widget = simpleProjection(["removing nulls in all columns"]);

export const dropAllNullsSubProjection: SubProjection = {
  template,
  description: "Drop all nulls in dataframe.",
  requiredContextVariables: [],
  segmentWidgets: [widget],
};
```

> Note that aggregations as in the pattern `select<%columns%>` always cover the begin and end token of the aggregated node type, in this case, the parentheses of the function call. Hence they may **never** appear in the pattern explicitly.

> Also, the separator token of function calls, in Python the dot may not appear in the chain link patterns.