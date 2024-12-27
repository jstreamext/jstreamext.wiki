|           | E | fallback | quiet |
|-----------|---|----------|-------|
| Function  |   |          | null  |
| Predicate |   |          | false |
| Consumer  |   |          | noop  |
| Supplier  |   |          | null  |


|                      | Bi          | Boolean         | Double | Int | Long | Obj | ToDouble | ToInt | ToLong |
|----------------------|-------------|-----------------|--------|-----|------|-----|----------|-------|--------|
| Function             | BiFunction  | ー               | ○      | ○   | ○    | ー   | ○        | ○     | ○      |
| Predicate            | BiPredicate | ー               | ○      | ○   | ○    | ー   | ー        | ー     | ー      |
| Consumer             | BiConsumer  | ー               | ○      | ○   | ○    | ー   | ー        | ー     | ー      |
| Supplier             | ー           | BooleanSupplier | ○      | ○   | ○    | ー   | ー        | ー     | ー      |
| UrnaryOperator       | ー           | ー               | ○      | ○   | ○    | ー   | ー        | ー     | ー      |
| BinaryOperator       | ー           | ー               | ○      | ○   | ○    | ー   | ー        | ー     | ー      |
| XXToDoubleFunc/Cnsmr | ー           | ー               | ー      | F   | F    | C   | ー        | ー     | ー      |
| XXToIntFunc/Cnsmr    | ー           | ー               | F      | ー   | F    | C   | ー        | ー     | ー      |
| XXToLongFunc/Cnsmr   | ー           | ー               | F      | F   | ー    | C   | ー        | ー     | ー      |
| XXBiFunction         | ー           | ー               | ー      | ー   | ー    | ー   | ○        | ○     | ○      |


| Stream methods | param                         |                               |
|----------------|-------------------------------|-------------------------------|
| filter         | Predicate                     |                               |
| allMatch       | Predicate                     |                               |
| anyMatch       | Predicate                     |                               |
| noneMatch      | Predicate                     |                               |
| dropWhile      | Predicate                     |                               |
| takeWhile      | Predicate                     |                               |
| forEach        | Consumer                      |                               |
| forEachOrdered | Consumer                      |                               |
| peek           | Consumer                      |                               |
| reduce         | BinaryOperator                |                               |
| flatMap        | Function                      |                               |
| map            | Function                      |                               |
| generate       | Supplier                      |                               |
| iterate        | Predicate                     | UnaryOperator (Function<T,T>) |
| iterate        | UnaryOperator (Function<T,T>) |                               |