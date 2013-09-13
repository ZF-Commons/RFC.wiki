### RFC Status: Open for Comments

<!--
RFC Statuses:
* Work-in-Progress - RFC is still being worked on by the RFC Author
* Open for Comments
* Voting
* Accepted
* Declined
-->

RFC Author(s): [Jan Esser](https://github.com/esserj)

## Abstract

The module would add DoctrineORM support to ZfcRbac through the use of a custom Role provider and joins it together with the ZfcUserDoctrineORM module. So that the dev can get started with a user based role system.

<!-- In the abstract, explain in a brief paragraph what problem(s) this module solves. Be sure to include a good description of the use-cases where this module would be useful, and what value it offers to those who use it. -->

## Proposed Features

- Adds Rbac on a user level
- Provides a ZfcRbac ORM Role provider
- Pre-configures the Doctrine entities through XML and a Role Mapper

<!-- Provide a list of features that you think should be included in the module's initial release. Also explain what parts of the module should be extensible via third-party modules. -->

## Expected Dependencies

### Hard Dependencies

- [ZfcRbac](https://github.com/ZF-Commons/ZfcRbac)
- [ZfcUserDoctrineOrm](https://github.com/ZF-Commons/ZfcUserDoctrineORM)

<!-- List any modules that you expect to be a hard dependency of the proposed module. -->

### Soft Dependencies
None
<!-- List any modules that you expect to be a soft dependency of the proposed module, and what functionality fulfilling the soft dependency would expose. -->

## Existing / Similar Modules
None
<!-- List any existing modules which have similar or related functionality to the proposed module. If possible, talk with the authors of the existing modules and see if you can get them to support unifying efforts under a single ZF-Commons module, should this RFC be accepted. If you have such support from other module authors, explain that here. -->

## Example(s)
A first version is available [here](https://github.com/esserj/RbacUserDoctrineOrm)

<!-- If possible, provide code samples which illustrate end-user usage of the proposed module. -->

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

[Click here](https://github.com/ZF-Commons/RFC/issues/#) to view comments and discussion for this RFC.