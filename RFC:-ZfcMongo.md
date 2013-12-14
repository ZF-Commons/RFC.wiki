### RFC Status: Open for Comments

<!--
RFC Statuses:
* Work-in-Progress - RFC is still being worked on by the RFC Author
* Open for Comments
* Voting
* Accepted
* Declined
-->

RFC Author(s): [Chuck "MANCHUCK" Reeves](https://github.com/manchuck)

## Abstract

ZfcMongo will have many helpful features for working with Mongo.  This module will contain hydrator strategies, validators and factories, and paginiator adapters.  The module will add some native Mongo functionality to ZF2.

## Proposed Features

* Factories for creating collections and gridfs through the service locator 
* Hydrator Strategies for all the Mongo types: MongoId, MongoDate etc 
* A Validator for duplicate entires
* Paginator adapter 

## Expected Dependencies

None

### Hard Dependencies

None
<!-- List any modules that you expect to be a hard dependency of the proposed module. -->

### Soft Dependencies

None
<!-- List any modules that you expect to be a soft dependency of the proposed module, and what functionality fulfilling the soft dependency would expose. -->

## Existing / Similar Modules

[PhlyMongo](https://github.com/phly/PhlyMongo)

<!-- List any existing modules which have similar or related functionality to the proposed module. If possible, talk with the authors of the existing modules and see if you can get them to support unifying efforts under a single ZF-Commons module, should this RFC be accepted. If you have such support from other module authors, explain that here. -->

## Example(s)

Use case #1 -- Id Hydrator strategy
```php
Namespace ZfcMongo;

use Zend\Stdlib\Hydrator\Strategy\StrategyInterface;

class MongoIdStrategy implements StrategyInterface
{
    protected $extractAsString = true;

    public function __construct($extractAsString = true)
    {
        $this->extractAsString = $extractAsString;
    }

    public function hydrate($value)
    {
        return new \MongoId($value);
    }

    public function extract($value)
    {
        return $this->extractAsString ? (string) $value : $value;
    }
}
```

Use case #2 -- No Record Exists
```php
$userId = new \MongoId();
$validator = new ZfcMongo\Validator\NoRecordExists(
    array(
        'collection' => 'users',
        'field' => 'email',
        'exclude' => array(
            'field' => '_id',
            'value' => $userId
        )
    )
);
```
## Votes

* [Rob Allen](https://github.com/akrabat) - No Vote
* [Ryan Mauger](https://github.com/Bittarman) - No Vote
* [Ben Scholzen](https://github.com/DASPRiD) - No Vote
* [Evan Coury](https://github.com/EvanDotPro) - No Vote
* [Kyle Spraggs](https://github.com/SpiffyJr) - No Vote
* [Artur Bodera](https://github.com/Thinkscape) - No Vote
* [Matthew Weier O'Phinney](https://github.com/weierophinney) - No Vote

## Comments

<!-- 
1. Create an issue for this RFC: https://github.com/ZF-Commons/RFC/issues/new - The title of the issue should match the title of the RFC.
2. Fill in the issue number in the link below (replace the # with the issue number)
-->

[Click here](https://github.com/ZF-Commons/RFC/issues/10) to view comments and discussion for this RFC.