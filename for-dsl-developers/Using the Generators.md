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