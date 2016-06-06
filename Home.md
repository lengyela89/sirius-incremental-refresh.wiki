###### Welcome to the sirius-incremental-refresh wiki!

## Overview
The aim of this tool is to modify the _Sirius_ tool to be able to refresh representation incrementally.
The simplified architecture of the tool is depicted below.
![Overview](https://github.com/lengyela89/sirius-incremental-refresh/blob/master/docs/images/overview.png)

As on the picture above can be seen, to incrementally maintain the opened representation (e.g. diagram), we have to incrementally maintain the _sirius notation model_. This model can be derived through model transformations from the semantic model and viewpoint specification model. As incremental transformation engine I used [this](https://github.com/viatra/iq-sirius-integration) one, which is built upon the [_VIATRA framework_](http://www.eclipse.org/viatra/).

## Limitation
The tool currently only supports
 - Node mapping
 - Container mapping
 - Bordered node mapping
 - Element-based edge mapping
 - Relation-based edge mapping.

In these cases for the _Semantic Candidates Expression / Source Finder Expression / Target Finder Expression_ you have to use the _VIATRA Query Language_ (for language details [see here](http://wiki.eclipse.org/VIATRA/Query/UserDocumentation/QueryLanguage), for working example see CPS example's viewpoint specification model). As only the above-mentioned expressions are used currently by the incremental refresh, for the rest of the expression properties (label, size, etc.) the built-in languages (AQL, OCL, etc.) can be used.

In contrast with the _Sirius'_ currently used solution, the modification of the diagram definition (_viewpoint specification model_) won't cause the refreshing of the opened representations, because it's not yet supported.