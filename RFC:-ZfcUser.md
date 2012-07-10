### RFC Status: Accepted

<!--
RFC Statuses:
* Work-in-Progress - RFC is still being worked on by the RFC Author
* Open for Comments
* Voting
* Accepted
* Declined
-->

RFC Author(s): [Evan Coury](https://github.com/EvanDotPro)

## Abstract

<!-- In the abstract, explain in a brief paragraph what problem(s) this module solves. Be sure to include a good description of the use-cases where this module would be useful, and what value it offers to those who use it. -->

The purpose of ZfcUser is to provide a flexible foundation for the common practice of user authentication / identification and registration. Ultimately, a user will authenticate via some authentication adapter, and upon successful authentication will be identified by a populated user model for the given session. The focus of ZfcUser is flexibility and more importantly, extensibility. ZfcUser should be able to successfully serve as a starting point for authentication in a very large percentage of ZF2 web applications with widely varying names.

## Proposed Features

<!-- Provide a list of features that you think should be included in the module's initial release. Also explain what parts of the module should be extensible via third-party modules. -->

* Simple installation. [complete]
* "Just works" out of the box, provide basic user registration and authentication. [complete]
* Implement best practices such as [bcrypt password hashing](http://www.syndicatetheory.com/labs/securely-storing-passwords-in-php), [PRG](http://en.wikipedia.org/wiki/Post/Redirect/Get), etc. [complete]
* Powerful, event-driven Zend\Authentication adapter which allows for attaching multiple adapters which can persist their own state. This allows for nearly unlimited extensibility by authentication adapters and supports work-flows such as two-factor authentication, oauth, and much more. [complete]
* Nearly every aspect of the module should be customizable and/or able to be overridden. [complete]
* Should allow for additional modules to provide persistence adapter (doctrine, mongodb, etc). [complete]

## Expected Dependencies

### Hard Dependencies

<!-- List any modules that you expect to be a hard dependency of the proposed module. -->

* [ZfcBase](https://github.com/ZF-Commons/ZfcBase)

### Soft Dependencies

<!-- List any modules that you expect to be a soft dependency of the proposed module, and what functionality fulfilling the soft dependency would expose. -->

None.

## Existing / Similar Modules

<!-- List any existing modules which have similar or related functionality to the proposed module. If possible, talk with the authors of the existing modules and see if you can get them to support unifying efforts under a single ZF-Commons module, should this RFC be accepted. If you have such support from other module authors, explain that here. -->

* [KapitchiIdentity](https://github.com/kapitchi/KapitchiIdentity)
* [MistUser](https://github.com/mistmodules/MistUser)
* [danielhunt/zf2-Auth-module](https://github.com/danielhunt/zf2-Auth-module)
* [superdweebie/authModule](https://github.com/superdweebie/authModule)

## Example(s)

<!-- If possible, provide code samples which illustrate end-user usage of the proposed module. -->

## Votes

ZfcUser has already been accepted into ZF-Commons.

## Comments

Comments are closed for this RFC. If you have any issues, see the [ZfcUser issue tracker](https://github.com/ZF-Commons/ZfcUser/issues).