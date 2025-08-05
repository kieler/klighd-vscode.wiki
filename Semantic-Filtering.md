## Semantic Filtering Tags
`SemanticFilterTag`s can be added to a graph element with the property `de.cau.cs.kieler.klighd.semanticFilter.tags`. They contain a string that conveys semantic information. A tag also acts as an atomic `SemanticFilterRule` that evaluates to true for an element if that element contains a tag with the same string.

## Semantic Filtering Rules
A graph element can contain a list of `SemanticFilterRule`s. Depending on the intended use case it may make sense to attach different rules to different graph elements, but in the use cases we consider here, rules would apply to the entire graph. Therefore, rules are only attached to the root node. It is up to the client feature (e.g. proxy-view) to look for and apply rules on a graph.

## Expression Language

The expression language used to define semantic filtering rules supports
- boolean and numeric evaluation
- First-order logic-style quantifiers
- List comprehensions
- Scoped variables

This provides much greater expressive power.

### Atomic expressions

- `true`, `false`: boolean constants  
- Numeric literals: `3.14`, `42`
- Boolean tag: `#tagName` – true if the tag is present
- Numeric tag: `$tagName` – evaluates to the numeric value of the tag

### Operators

| Operator      | Syntax               | Input            | Output  | Precedence |
|---------------|----------------------|------------------|---------|------------|
| And           | `<expr> && <expr>`   | boolean          | boolean | 4          |
| Or            | `<expr> \|\| <expr>` | boolean          | boolean | 3          |
| Not           | `!<expr>`            | boolean          | boolean | 6          |
| Addition      | `<expr> + <expr>`    | numeric          | numeric | 9          |
| Subtraction   | `<expr> - <expr>`    | numeric          | numeric | 9          |
| Multiplication| `<expr> * <expr>`    | numeric          | numeric | 10         |
| Division      | `<expr> / <expr>`    | numeric          | numeric | 10         |
| GreaterEquals | `<expr> >= <expr>`   | numeric          | boolean | 8          |
| GreaterThan   | `<expr> > <expr>`    | numeric          | boolean | 8          |
| LessEquals    | `<expr> <= <expr>`   | numeric          | boolean | 8          |
| LessThan      | `<expr> < <expr>`    | numeric          | boolean | 8          |
| Equals        | `<expr> = <expr>`    | boolean/numeric  | boolean | 7          |
| NotEqual      | `<expr> != <expr>`   | boolean/numeric  | boolean | 7          |

## Quantifiers and List Comprehensions

### Syntax

```
exists[x:list | <condition on x>]
forall[x:list | <condition on x>]
$[x:list | <condition on x>]   // count
#[x:list | <condition on x>]   // true if list contains at least one element (same as exists)
```

The variable `this` is always available and refers to the outermost scope, i.e., the element the filter is being applied to. 

### Available scopes

| Scope      | Meaning                                |
|------------|----------------------------------------|
| `self`     | The current element (implicit)         |
| `parent`   | Parent of the current element          |
| `children` | Direct children of the current element |
| `adjacents`| Elements connected via edges           |
| `siblings` | Elements sharing the same parent       |


You may nest comprehensions and use outer variables in inner scopes.

### Valid Example Expressions

- `#initial || $regions >= 3`  
  → Keeps elements that have the `initial` tag or a `regions` value ≥ 3

- `$children + $importance > $weight`  
  → Keeps elements where the sum of `children` and `importance` exceeds `weight`

- `exists[x:children | #important]`  
  → At least one child has the `important` tag

- `forall[x:children | $priority >= 3]`  
  → All children have a `priority` tag with value ≥ 3

- `$[x:adjacents | x = this] > 0`  
  → Element has at least one self-loop

- `exists[x:adjacents | x = this]`  
  → Same as above; a self-loop exists

## Reserved Tags

Some tags are automatically computed from graph structure. If not overridden by a user-defined tag, the behavior is:

| Tag        | `#tag` (boolean)                    | `$tag` (numeric)              |
|------------|-------------------------------------|-------------------------------|
| isNode     | true if element is a node           | –                             |
| isEdge     | true if element is an edge          | –                             |
| isPort     | true if element is a port           | –                             |
| isLabel    | true if element is a label          | –                             |
| edgeDegree | true if node has any edges          | number of incident edges      |
| inDegree   | true if node has incoming edges     | number of incoming edges      |
| outDegree  | true if node has outgoing edges     | number of outgoing edges      |

## Code Examples

### Parsing rules on the client

```ts
import { createSemanticFilter } from '../../src/filtering/util'

const ruleString = 'exists[x:children | #active] && $load > 5'
const filter = createSemanticFilter(ruleString)
...
... filter(element)
```

### Evaluating rules on the client

A client feature (like a visualization) can retrieve and apply rules to graph elements.

**LEGACY API for server-side rules:**

```ts
import { Filter, getFilters } from "../../filtering/semantic-filtering-util";

const filters: Filter[] = getFilters(rootNode)
```

Filter interface:

```ts
export interface Filter {
    name?: string
    defaultValue?: boolean
    filterFun(el: SKGraphElement): boolean
}
```

You can apply `filterFun` to a list of elements to determine visibility or filtering behavior.
