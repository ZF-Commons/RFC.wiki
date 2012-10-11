### RFC Status: Work-in-Progress

<!--
RFC Statuses:
* Work-in-Progress - RFC is still being worked on by the RFC Author
* Open for Comments
* Voting
* Accepted
* Declined
-->

RFC Author(s): [Martin Shwalbe](https://github.com/Hounddog)

## Abstract
ZfcCrud will implement Basic Crud functionalities to be extended by 3rd party modules.

<!-- In the abstract, explain in a brief paragraph what problem(s) this module solves. Be sure to include a good description of the use-cases where this module would be useful, and what value it offers to those who use it. -->

## Proposed Features
This module will Support basic CRUD operations

1. Provide Create/Update Operation 
    - Implement a Validation Layer for values
2. Provide Retrieve Operation with parameters for filtering
3. Provide Delete Operation

###3rd Party modules

1. ZfcCrudDoctrine would provide Doctrine Functionalities
3. ZfcCrudJsonRest would provide a complete basic Json Rest Api   


<!-- Provide a list of features that you think should be included in the module's initial release. Also explain what parts of the module should be extensible via third-party modules. -->

## Expected Dependencies
There are no expected dependencies

## Existing / Similar Modules
At the time of writing this RFC, i was not able to identify any CRUD module.

<!-- List any existing modules which have similar or related functionality to the proposed module. If possible, talk with the authors of the existing modules and see if you can get them to support unifying efforts under a single ZF-Commons module, should this RFC be accepted. If you have such support from other module authors, explain that here. -->

## Example(s)
Examples would contain a module configuration and injection of entities into Mappers/Services.
This has to be worked out and completed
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

[Click here](https://github.com/ZF-Commons/RFC/issues/7) to view comments and discussion for this RFC.