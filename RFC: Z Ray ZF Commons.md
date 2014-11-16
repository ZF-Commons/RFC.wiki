### RFC Status: Open for Comments

<!--
RFC Statuses:
* Work-in-Progress - RFC is still being worked on by the RFC Author
* Open for Comments
* Voting
* Accepted
* Declined
-->

RFC Author(s): [Leandro Silva](https://github.com/LansoWeb)

## Abstract

With the new Z-Ray from Zend Server, we can add our's own tabs. It has a better presentation than ZDT, can be used on production servers without showing itself to final user and without the ZDT module in the project.

This Z-Ray extension is not a ZF2 module, but adds some Zf-Commons tabs to it with some useful information.

## Proposed Features

* Add [ZfcUser](https://github.com/ZF-Commons/ZfcUser) identity, if any
* Add [ZfcRbac](https://github.com/ZF-Commons/zfc-rbac) settings, guards and permissions
* Support for other ZF-Commons modules

## Expected Dependencies

### Hard Dependencies

### Soft Dependencies

* [ZfcUser](https://github.com/ZF-Commons/ZfcUser)
* [ZfcRbac](https://github.com/ZF-Commons/zfc-rbac)
* [ZendDeveloperTools](https://github.com/zendframework/ZendDeveloperTools) - For the [ZfcRbac](https://github.com/ZF-Commons/zfc-rbac) collector work, this module is required. Since i tried to make this extension works without any zfc modules changes, i still depends on ZDT but i think it should be refactored (Collector Interface) to remove this dependency. Although this module is a soft dependency, it does not need to be active, just loaded.

## Existing / Similar Modules

None.

## Example(s)

[Z-Ray-ZF-Commons](https://github.com/Lansoweb/Z-Ray-ZF-Commons) - Here you can find the proposed code and samples.

## Votes

* [Rob Allen](https://github.com/akrabat) - No Vote
* [Ryan Mauger](https://github.com/Bittarman) - No Vote
* [Ben Scholzen](https://github.com/DASPRiD) - No Vote
* [Evan Coury](https://github.com/EvanDotPro) - No Vote
* [Kyle Spraggs](https://github.com/SpiffyJr) - No Vote
* [Artur Bodera](https://github.com/Thinkscape) - No Vote
* [Matthew Weier O'Phinney](https://github.com/weierophinney) - No Vote

## Comments

[Click here](https://github.com/ZF-Commons/RFC/issues/11) to view comments and discussion for this RFC.