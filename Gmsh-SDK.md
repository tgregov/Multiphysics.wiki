### Elements variables
* `eleTypes`: type of an element, e.g. for a T3 `eleTypes` equals `2`
* `dim`: dimension of an element, e.g. for a T3 `dim` equals `2`
* `tag`: tag of an element; tags are used to distinguish elements that have the same dimension `dim`. `tag` goes from `0`, `1`, ...
* `numNodes`: numbers of nodes of an element, e.g. for a T3, `numNodes` equals `3`

### Useful functions

```C++
gmsh::model::mesh::getElementTypes(eleTypes, dim, tag)
```