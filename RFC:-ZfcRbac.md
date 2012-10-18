### RFC Status: Voting

<!--
RFC Statuses:
* Work-in-Progress - RFC is still being worked on by the RFC Author
* Open for Comments
* Voting
* Accepted
* Declined
-->

RFC Author(s): [Kyle Spraggs](https://github.com/SpiffyJr)

## Abstract

<!-- In the abstract, explain in a brief paragraph what problem(s) this module solves. Be sure to include a good description of the use-cases where this module would be useful, and what value it offers to those who use it. -->

ZfcRbac is an alternative to ZfcAcl based on using role-based access control.

## Proposed Features

<!-- Provide a list of features that you think should be included in the module's initial release. Also explain what parts of the module should be extensible via third-party modules. -->

* role-based access control
* loading of roles and permissions
* providers for varying types of data - nested set, adjacency list, etc.
* dynamic assertions
* an rbac service with helper methods
* a view helper for checking permission
* a controller plugin for checking permission

## Expected Dependencies

### Hard Dependencies

<!-- List any modules that you expect to be a hard dependency of the proposed module. -->

* Zend\Permissions\Rbac

### Soft Dependencies

<!-- List any modules that you expect to be a soft dependency of the proposed module, and what functionality fulfilling the soft dependency would expose. -->

None.

## Existing / Similar Modules

<!-- List any existing modules which have similar or related functionality to the proposed module. If possible, talk with the authors of the existing modules and see if you can get them to support unifying efforts under a single ZF-Commons module, should this RFC be accepted. If you have such support from other module authors, explain that here. -->

None.

## Example(s)

<!-- If possible, provide code samples which illustrate end-user usage of the proposed module. -->

See [Zend\Permissions\RBAC RFC](http://framework.zend.com/wiki/display/ZFDEV2/RFC+-+Zend_Permission_Rbac)

## Votes - Voting has not yet begun

* [Rob Allen](https://github.com/akrabat) - No Vote
* [Ryan Mauger](https://github.com/Bittarman) - No Vote
* [Ben Scholzen](https://github.com/DASPRiD) - No Vote
* [Evan Coury](https://github.com/EvanDotPro) - No Vote
* [Kyle Spraggs](https://github.com/SpiffyJr) - +1
* [Artur Bodera](https://github.com/Thinkscape) - No Vote
* [Matthew Weier O'Phinney](https://github.com/weierophinney) - No Vote

## Comments

[Click here](https://github.com/ZF-Commons/RFC/issues/8) to view comments and discussion for this RFC.