In this short tutorial, we will help you to implement your first table.
We need a new class, named `CarType`, which will end in a table with all cars, stored in your database. 
The `CarType` has to extend the given `AbstractTableType` and will implement all features of your table:

```
// YourApp/YourBundle/Table/Type/CarType.php

namespace YourApp\YourBundle\Table\Type\CarType;

use JGM\TableBundle\Table\Type\AbstractTableType;
use JGM\TableBundle\Table\TableBuilder;

class CarType extends AbstractTableType
{
    public function buildTable(TableBuilder $builder)
    {
        // build table here..
    }
}