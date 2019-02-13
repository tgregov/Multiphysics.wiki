### Elements variables
* `eleTypes`: type of an element, e.g. for a T3 `eleTypes` equals `2`
* `name`: name of an element, e.g. for a T3 `name` equals `Triangle 3`
* `dim`: dimension of an element, e.g. for a T3 `dim` equals `2`
* `order`: order of an element, e.g. for a T3 `order` equals `1`
* `tag`: tag of an element; tags are used to distinguish elements that have the same dimension `dim`. `tag` goes from `0`, `1`, ...
* `numNodes`: numbers of nodes of an element, e.g. for a T3, `numNodes` equals `3`
* `paramCoord`: vector that contains the concatenation of the coordinates of the elements in the reference space; for a T3, we get `{0, 0, 1, 0, 0, 1}`, that is, (0, 0), (1, 0) and (0, 1), i.e. the three coordinates of the vertices of the triangle

### Useful functions
* **Element types**
  * Inputs: `dim` and `tag`
  * Output: `eleTypes`, as a `std::vector<int>` variable
  * Exemple: to display all the element types (the inputs are optional):
```C++
std::vector<int> eleTypes;
gmsh::model::mesh::getElementTypes(eleTypes);
for(unsigned int i = 0; i < eleTypes.size(); i++){
   std::cout << "Loop over the elements types\n" << "Element type [" << i << "]: " << eleTypes[i] << "\n";
}
```
* **Element properties**
  * Input: `eleType`
  * Output: `name`, `dim`, `order`, `numNodes`, `paramCoord`
  * Exemple: to get the properties of a T3 element:
```C++
int eleType = 2;
std::string name; int dim, order, numNodes; std::vector<double> paramCoord;
gmsh::model::mesh::getElementProperties(eleType, name, dim, order, numNodes, paramCoord);
```




