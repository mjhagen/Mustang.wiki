## hide
`boolean`

Hides this component from the main navigation.

## defaultSort
`string`

Sets the default SQL instruction for sorting this entity in list views (also in selects).

Example:

```coldfusion
component defaultSort="MyFirstField DESC"
{
  property name="MyFirstField";
}
```

## hideDelete
`boolean`

Hides the `delete` button on the detail view.

## list
`string`

Sets the list type. Can be `table` or `tree`, default is `table`.

## classColumn
`string`

Lets a record define which css class to use. For example, when a record has a status field you could have a status called "important" which would then be used to add a custom css class to that row in the list view.

Example:

```coldfusion
component classColumn="status"
{
  property name="status";
}
```

## where
`string`

Used to provide a default `WHERE` statement.

Example:

```coldfusion
component where="foo='bar'"
{
  proerty name="foo"
}
```
