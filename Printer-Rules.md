**Printer Rules** are data-driven rules that can match specific item stacks and apply gameplay values accordingly.

When a player places a stack into a printer, it finds every matching rule (based on an `Ingredient` object) and stores them internally. Every matching rule is used upfront as part of the `addItem` process.

## Creating Rules

Each rule is a JSON file to be placed in the datapack's `printer_rules` directory. They are activated automatically, and no further action is required.

### Item Matching

Each rule **must** have an `input` key which is an `Ingredient` object. This can be an individual entry object, or an array of some. For example:

```json5
{
  // Match only a stick item
  "input": {
    "item": "minecraft:stick"
  },
  // Match planks and salmon
  "input": [
    {
      "tag": "minecraft:planks"
    },
    {
      "item": "minecraft:salmon"
    }
  ]
}
```

### Rule Types

Each rule must have one or more **types**. Rule types are determined automatically by their present keys and control how rules will affect the outcome of the `addItem` operation.

Some rule types are incompatible with others, which will throw an exception upon reload. Additionally, some are exclusive, meaning you probably don't want more than one of them applying to a stack at once, but it will only throw a warning when matching the stack.

#### Override

- **Key**: `override`
- **Type**: Integer
- **Incompatible With**: `modifier`
- **Exclusive**: True

Completely overrides the XP cost of the stack. Must be positive.

#### Modifier

- **Key**: `modifier`
- **Type**: Expression string
- **Incompatible With**: `override`
- **Exclusive**: False

Evaluates the expression string to determine the XP cost of the stack. Two context variables are provided: `value` for the previous XP value and `size` for the stack size. An exception is thrown and the interaction cancelled if the expression is invalid.

These expressions are evaluated sequentially, so the first modifier gets the original `value` and the next gets the result of the first, and so on. The order could be random, so you should only use more than one of these if all the operations are commutative.

Uses [EvalEx](https://github.com/uklimaschewski/EvalEx) for expression evaluation, which includes a whole bunch of included variables and functions for every expression.

#### Size

- **Key**: `size`
- **Type**: Integer
- **Exclusive**: True

Changes the maximum stack size that is allowed to be inserted into printers. This doesn't mean one item gets transformed into many, it just means that players can insert and print the specified amount of the item at a time. Must be positive.

#### Enabled

- **Key**: `enabled`
- **Type**: Boolean
- **Exclusive**: True

Controls whether the stack is allowed to be inserted into the printer at all. Overrides the `enablePrinter` gamerule.

### Examples

Override potatoes to cost 500 XP.

```json
{
  "input": {
    "item": "minecraft:potato"
  },
  "override": 500
}
```

Disable duplicating logs.

```json
{
  "input": {
    "tag": "minecraft:logs"
  },
  "enabled": false
}
```

Allow 16 precious gems to be printed at a time, but scale the cost based on the stack size exponentially.

```json
{
  "input": [
    {
      "item": "minecraft:diamond"
    },
    {
      "item": "minecraft:emerald"
    }
  ],
  "size": 16,
  "modifier": "value * (size ^ 2)"
}
```

## Default Rules

The mod comes with a bunch of pre-built rules in the [default datapack](https://github.com/acikek/the-printer/tree/1.19/src/main/resources/resourcepacks/default), but it's optional and you can de-select it in the 'create world' screen. They're designed for vanilla gameplay; for larger modpacks, it's recommended to have the printer disabled by default, since duplication is prone to exploitation otherwise.
