### RFC Status: Work-in-Progress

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

ZfcMail would be a module for handling all of the common activities surrounding sending e-mail from applications. This would mainly include email templates and transport adapters. This functionality would be useful for everything from password reset emails for [ZfcUser](https://github.com/ZF-Commons/ZfcUser) to simple notifications, full blown mailing lists, and sending newsletters.

## Proposed Features

<!-- Provide a list of features that you think should be included in the module's initial release. Also explain what parts of the module should be extensible via third-party modules. -->

* Support for pluggable mail transports [SlmMail](https://github.com/juriansluiman/SlmMail) is a good example of this. Should support third-party modules which provide additional transports.
* Support view-based templates, rendered via Zend\View.
* Support database-driven templates (should support Zend\Db and Doctrine).
* Takes into consideration accessibility (HTML and  text-based version of each template, etc).

## Expected Dependencies

### Hard Dependencies

<!-- List any modules that you expect to be a hard dependency of the proposed module. -->

None.

### Soft Dependencies

<!-- List any modules that you expect to be a soft dependency of the proposed module, and what functionality fulfilling the soft dependency would expose. -->

* [ZfcBase](https://github.com/ZF-Commons/ZfcBase) - for the [AbstractDbMapper](https://github.com/ZF-Commons/ZfcBase/blob/master/src/ZfcBase/Mapper/AbstractDbMapper.php) when using Zend\Db for database templates.

## Existing / Similar Modules

<!-- List any existing modules which have similar or related functionality to the proposed module. If possible, talk with the authors of the existing modules and see if you can get them to support unifying efforts under a single ZF-Commons module, should this RFC be accepted. If you have such support from other module authors, explain that here. -->

* [juriansluiman/SlmMail](https://github.com/juriansluiman/SlmMail)
* [Ninjadeer/ThorEmail](https://github.com/Ninjadeer/ThorEmail)

I believe both module authors would be in support of unifying under a single ZF-Commons e-mail module.

## Example(s)

<!-- If possible, provide code samples which illustrate end-user usage of the proposed module. -->

TBD.

## Votes - Voting has not yet begun

* [Rob Allen](https://github.com/akrabat) - No Vote
* [Ryan Mauger](https://github.com/Bittarman) - No Vote
* [Ben Scholzen](https://github.com/DASPRiD) - No Vote
* [Evan Coury](https://github.com/EvanDotPro) - No Vote
* [Kyle Spraggs](https://github.com/SpiffyJr) - No Vote
* [Artur Bodera](https://github.com/Thinkscape) - No Vote

## Comments

_Edit this wiki page to add a comment_

<!-- 

> [EvanDotPro](https://github.com/EvanDotPro) - _July 10th, 2012_<br/>
> Leave comments by editing this page and following the format given here.

>> [EvanDotPro](https://github.com/EvanDotPro) - _July 10th, 2012_<br/>
>> Replies should be nested below the comment you're replying to, with an additional nesting level.

-->

> [EvanDotPro](https://github.com/EvanDotPro) - _July 10th, 2012_<br/>
> It's possible this could be split up into two modules -- one for additional mail adapters and one for an email template system, as both modules would be useful on their own without the other.