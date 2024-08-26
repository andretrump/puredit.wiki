To reduce the development effort projections, we provide a generator with a CLI to generate skeletons of entire projections or single subprojections and also projections with content based on code samples.

## Generating Skeletons
### Generating Projection Packages
To generate a new projection package, cd into the folder `packages/projection-libs`, execute the following command, and answer the questions asked by the generator:

```bash
npx puredit-generator package
```
> **NOTE:** The packages's name is automatically prefixed with the acronym for the language (e.g. `py` for Python).

### Generating Root Projections
To generate a new root projection, cd into the projection package, execute the following command, and answer the questions asked by the generator:

```bash
npx puredit-generator rootProjection
```

The generator will automatically register the projection in the package if the generator is executed in the package's folder.

> **NOTE:** Since the names of the projections must be unique across all packages loaded in one editor, we strongly recommend to structure the names, i.e. composing them of segments separated by colons. The first segment should be the subject of the package (e.g. `Polars` or `PyTorch`).<br />
**Examples:** `Polars:Dataframe:Select`, `Polars:ColumnWithAlias`

### Generating Subprojections
To generate a new subprojection, cd into the root projection where the subprojection should be used, execute the following command, and answer the questions asked by the generator:
```bash
npx puredit-generator subProjection
```
The generator will automatically register the subprojection in the root projection it belongs to if the generator is executed in the root projection's folder.

## Generating Projections with Content
To generate a projection with content, you need to provide pairs of code samples and projection samples in a file. To run the generator, cd into the projection package, execute the root projection generator as described above, and pass the relative path to the sample file with the parameter `-s`.<br/>
**Example:**
```bash
npx puredit-generator rootProjection -s ../../../apps/generator/examples/py-chain-with-aggregation.txt
```

> **LIMITATIONS:** Currently the generation of dedicated subprojections with content is not supported, insted, they must be generated with the root projection as in the examples below.<br/> Furthermore, our detection of context variables detects undeclared variables but it does **not** handle name binding. Consequently, if the same undecled vairable orrcurs twice, both occurences are trated as separate context variables.

### Sample File Structure
Consider the following sample file:

```
students.select(first_name="name", "age")

lectures.select(professor="lecturer", "credits")

---

From students select columns
    name as first_name.
    age.
end columns.

From lectures select columns
    lecturer as professor.
    credits.
end columns.
```

The file consists of two parts separated by `---` surrounded by empty lines:
1. A series of at least two code samples separated by empty lines.
2. A series of the same number of projection samples corresponding to the code samples.

> **NOTE:** The empty lines between the code and projection samples as well as around the separator token `---` are mandatory! Without these newlines the file is invalid.

The code samples must follow a parallel structure and may vary **only** in places where a template argument is desired.

### Projection Sample Syntax
The projection samples must follow a specific syntax to be interpreted correctly by the generator. They define the structure of the projection in terms of widgets and subprojections. The syntax can be summarized in the following rules:
- Widgets are terminated by newlines.
- Subprojection begin with an indent.
- Root projections and subprojections are terminated by a period (`.`).

**Examples:**

A projection without chains or aggregations consists of a flat root projection with a single widget. A possible sample file would then read as follows:
```
table.column("first_name").trim("left")

table.column("last_name").trim("right")

---

trim column first_name on left.

trim column last_name on right.
```

---

The following sample would lead to a root projection with an aggregation and two subprojections. Notice the indentation to mark the beginning of a subprojection. Further, notice that the first line of each projection sample is **not** terminated by a period, since here merely the widget ends but not the root projection. 
```
students.select(first_name="name", "age")

lectures.select(professor="lecturer", "credits")

---

From students select columns
    name as first_name.
    age.
end columns.

From lectures select columns
    lecturer as professor.
    credits.
end columns.
```

---

The following example is quite complex. We aim for a projection to match chains of calls of the functions `select` and `filter`. As in similar examples, in this case, the root projection does not contain any widgets since the entire code is covered by either the chain start or the chain links. Consequently, we begin with an indented line to mark the beginning of a subprojection.

Also, we observe, that subprojections can be nested: The second subprojection contains an aggregation, which in turn requires further subprojections. These are marked by a further indentation.

During the generation, the generator has to map the subprojections to constructs in the code that indicate either an aggregation or a chain. In the two previous examples, there was only one possibility to do so. The generator can therefore generate the projections without further input. For the current example, this is not possible. The generator will therefore ask the user during the generation to assign parts of the code to the correct parts of the projection sample.

If a series of subprojections is assigned to a chain, the first subprojection is used as the chain start, all further subprojections are used as chain links.

If it is assigned to an aggregation of a node type that does not require a start pattern, all subprojections are used as aggregation parts. If the node type requires a start pattern, the first subprojection is used for the start pattern and all following subprojections are used as aggregation parts.
```
students.select(first_name="name", "semester").filter(age=24)

lectures.select(professor="lecturer", "credits").filter(credits=8)

---

    Transform dataframe students by.
    selecting columns
        name as first_name.
        semester.
    end columns.
    then filtering rows where age is 24.

    Transform dataframe lectures by.
    selecting columns
        lecturer as professor.
        credits.
    end columns.
    then filtering rows where credits is 8.
```

## End-to-End Sample for Generating a Projection with Content
**Prerequisite:** You have cloned the repository and installed the dependencies using `npm install`.

First, we generate a new projection package:
- cd into the folder `packages/projection-libs`
- Run the package generator with `npx puredit-generator package` and answer the questions as follows:
    - For which language will your package be? - Python
    - What shall be the name for your package? - test-package
    - What shall be the name for your package? - Package to test the generator.

Then, we generate the projection:
-  cd into the newly generated folder `py-test-package`
- Run the projection generator with `npx puredit-generator rootProjection -s ../../../apps/generator/examples/py-chain-with-aggregation.txt` and answer the questions as follows:
    - For which language will your package be? - `Python`
    - What shall be the display name for your projection? - `TestPackage:MyProjection`
    - Give a description for your projection. - `A projection with chain and aggregation.`

    - Select the code samples for the following projection samples:<br/>
        Transform dataframe students by.<br/>
        selecting columns [...] end columns.<br/>
        then filtering rows where age is 24.<br/>
      Choose option `0: students | filter(age=24) | select(first_name="name", "semester")`
    - Select the code samples for the following projection samples:<br/>
        name as first_name.<br/>
        semester.<br/>
      Choose option `1: first_name="name" | "semester"`

    - Generating subprojection for chain start with code samples<br/>
        students<br/>
        lectures<br/>
      What shall be the display name for your subprojection? - `TestPackage:ChainStart`
    - Give a description for your subprojection. - `Chain start.`

    - Generating subprojection for chain link with code samples<br/>
        select(first_name="name", "semester")<br/>
        select(professor="lecturer", "credits")<br/>
      What shall be the display name for your subprojection? - `TestPackage:Select`
    - Give a description for your subprojection. - `Select columns.`

    - Generating subprojection for aggregation part with code samples<br/>
        first_name="name"<br/>
        professor="lecturer"<br/>
      What shall be the display name for your subprojection? - `TestPackage:ColumnWithAlias`
    - Give a description for your subprojection. - `Column with alias.`

    - Generating subprojection for aggregation part with code samples<br/>
        "semester"<br/>
        "credits"<br/>
      What shall be the display name for your subprojection? - `TestPackage:Column`
    - Give a description for your subprojection. - `Column.`

    - Generating subprojection for chain link with code samples<br/>
        filter(age=24)<br/>
        filter(credits=8)<br/>
      What shall be the display name for your subprojection? - `TestPackage:Filter`
    - Give a description for your subprojection. - `Filter.`
