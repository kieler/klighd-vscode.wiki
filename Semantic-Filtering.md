## Semantic Filtering Tags
`SemanticFilterTag`s can be added to a graph element with the property `de.cau.cs.kieler.klighd.semanticFilter.tags`. They contain a string that serves to convey semantic information. A tag also acts as an atomic `SemanticFilterRule` that evaluates to true for an element if that element contains a tag with the same string.

## Semantic Filtering Rules
A graph element can contain a list of `SemanticFilterRule`s. Depending on the intended use case it may make sense to attach different rules to different graph elements, but in the use cases we consider here, rules would apply to the entire graph. Therefore, rules are only attached to the root node. It is up to the client feature (e.g. proxy-view) to look for and apply rules on a graph.

## Expression language for creating filter rules
Each expression is evaluated either to a boolean or numeric value. An atomic expression is either a constant (`true`, `false` or a string that can be parsed as double) or a tag variable. A tag variable consists of a string identifier (without whitespaces) and is preceded by `#` to denote a boolean value i.e. the tag is present or not or by a `$` to denote a numeric value. Whitespaces are used as separators between operators and expressions. The table below gives an overview over the available operators. Brackets (`(`,`)`) may additionally be used to override precedence.

| Operator |  Syntax  |  Input  | Output | Precedence |
|---|---|---|---|---|
| And | \<expr\> && \<expr\> | boolean | boolean | 4 |
| Or | \<expr\> \|\| \<expr\> | boolean | boolean | 3 |
| Not | ! \<expr\> | boolean | boolean | 6 |
| Addition | \<expr\> + \<expr\> | numeric | numeric | 9 |
| Subtraction | \<expr\> - \<expr\> | numeric | numeric | 9 |
| Multiplication | \<expr\> * \<expr\> | numeric | numeric | 10 |
| Division | \<expr\> / \<expr\> | numeric | numeric | 10 |
| GreaterEquals | \<expr\> >= \<expr\> | numeric | boolean | 8 |
| GreaterThan | \<expr\> > \<expr\> | numeric | boolean | 8 |
| LessEquals | \<expr\> <= \<expr\> | numeric | boolean | 8 |
| LessThan | \<expr\> < \<expr\> | numeric | boolean | 8 |
| Equals | \<expr\> = \<expr\> | numeric/boolean | boolean | 7 |
| NotEqual | \<expr\> != \<expr\> | numeric/boolean | boolean | 7 |

### Positional quantifiers
Each filter rule is normally applied to the graph element being filtered.
Using positional quantifiers it is possible to traverse the graph structure and to apply the filters relative to the node being filtered.

The general syntax is `~quantifier[<any filter>]`.
#### Available quantifiers
- `~`: the graph element itself (the self quantifier is the default case and can therefore be omitted)
- `~parent` or `~p`: the parent of the graph element
- `~child` or `~c`: any child of the graph element
- `~children` or `~cs`: all children of the graph element
- `~sibling` or `~s` any sibling of the graph element (they share a parent)
- `~siblings` or `~ss` all siblings of the graph element (they share a parent)
- `~adjacent` or `~a`: any element connected to the current element by an edge (only applicable to nodes)
- `~adjacents` or `~as`: any element connected to the current element by an edge (only applicable to nodes)


### Valid example expressions
- `#initial || $regions >= 3` - keeps all elements that have the tag `initial` or have the tag `regions` with a value of 3 or higher.
- `$children + $importance > $weight` - keeps all elements where the sum of the `children` and `importance` tags is higher than the value of the `weight` tag
- `~p[#red]` - all elements whose parent has the tag #red
- `~s[$importance] > ~cs[$importance]` - all elements who have a sibling with a tag value $importance greater than all of their children: 

### Reserved tags
Some tags have a pre-defined semantic for certain non-semantic graph-structural information such as the type of graph element, the number of children etc.
These tags may be overridden, but if there is no custom tag defined then the following table gives an overview of the behaviour of the reserved tags.
| tag | # | $ |
|--------|--------|--------|
| children | true if element has children | number of children |
| isNode | true if element is node | *not reserved* |
| isEdge | true if element is edge | *not reserved* |
| isPort | true if element is port | *not reserved* |
| isLabel | true if element is label | *not reserved* | 
| edgeDegree | true if element is node and has incident edges | number of incident edges | 
| inDegree | true if element is node and has incoming edges | number of incoming edges | 
| outDegree | true if element is node and has outgoing edges | number of outgoing edges | 

## Code Examples
### Parsing rules on the client
```ts
import { createSemanticFilter } from '../../src/filtering/util'

const ruleString =
    '(#active && !#disabled) || (($load + 2 * $scale - 1) / 3 >= 4 && $version != 0 && $version = 2)'
const filter = createSemanticFilter(ruleString)
...
... filter(element)
```

### Evaluating rules on the client
How exactly a feature on the client uses these tags and rules is flexible. In general the rules should be retrieved from the graph and some decision must be made on how to choose a rule based on its name. Then rules can be applied on graph elements, which allows filtering of elements.

**LEGACY API for server-side rules**
Getting filters from the root
```ts
import { Filter, getFilters } from "../../filtering/semantic-filtering-util";
...
filters: Filter[] = getFilters(rootNode)
```
Filter interface
```ts
export interface Filter {
    name?: string
    defaultValue?: boolean
    filterFun(el: SKGraphElement): boolean
}
```
Now using a list of graph elements we can use the ```filterFun``` function to apply this ```Filter``` to all graph elements and get a filtered list of graph elements.