# Columns for the table

## text Column
### Options
* `array` **attr**: Attributes of the text `<td>`-tag. Example: `attr => array('class' => 'data warning')` for using the classes _data_ and _warning_. Default: `array()`.
* `array` **head_attr**: Attributes of the text `<th>`-tag. Example: `attr => array('class' => 'data_head')` for using the class _data_head_. Default: `array()`.
* `boolean` **sortable**: Should this column be sortable?. Example: `sortable => true` for marking this column as sortable. Default: `false`.
* `string` **label**: Label of the column, written to the `<th>`-tag. Example: `label => 'column A'`. Default: name of the column.
* `string` **empty_value**: Text that will be shown, if the value of the column is empty. Example: `empty_value => 'nothing here'. Default: `null`.
* `boolean` **nl2br**: If `true`, inserts HTML line breaks before all newlines . Example: `nl2br => true`. Default: `false`.
* `int` **maxlength**: If not null, truncates the text after given chars. Example: `maxlength => 100`. Default: `null`.
* `string` **after_maxlength**: Text that will be shown after truncated text. Example: `after_maxlength => 'read more...'`. Default: `...`.

## number Column
### Options
* `array` **attr**: Attributes of the text `<td>`-tag. Example: `attr => array('class' => 'data warning')` for using the classes _data_ and _warning_. Default: `array()`.
* `array` **head_attr**: Attributes of the text `<th>`-tag. Example: `attr => array('class' => 'data_head')` for using the class _data_head_. Default: `array()`.
* `boolean` **sortable**: Should this column be sortable?. Example: `sortable => true` for marking this column as sortable. Default: `false`.
* `string` **label**: Label of the column, written to the `<th>`-tag. Example: `label => 'column A'`. Default: name of the column.
* `string` **empty_value**: Text that will be shown, if the value of the column is empty. Example: `empty_value => 'nothing here'. Default: `null`.
* `int` **decimals**: Number of shown decimals. Example: `decimals => 0` for hiding decimals. Default: `2`.
* `string` **decimal_point**: Decimal point. Example: `decimal_point => ','`. Default: `.`.
* `string` **thousands_sep**: Thousands separator. Example: `thousands_sep => '.'`. Default: `,`.

## boolean Column
### Options

## date Column
### Options

## content Column
### Options

## entity Column
### Options

## array Column
### Options

## url Column
### Options

## counter Column
### Options