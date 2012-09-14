### RFC Status: Voting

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

Several developers attempting to use [ZfcAcl](https://github.com/ZF-Commons/ZfcAcl) have voiced concerns about the design of the module, and subsequently have ended up creating more and more of their own ACL modules. Some of the concerns I've heard are:

* Does not match the patterns or practices in modules like ZfcUser.
* Does not work with ZfcUser out of the box.
* Difficult to extend and customize.
* No adherence to coding standards.
* Depends on `Zend\Acl` which has a design that favors small containers (sub 1000 objects) - for larger ACL the performance will be unacceptable for a web app.

Please note that these are not my (Evan) words or observations. I have not had a chance to dig very deep into the ZfcAcl code committed by [matuszemi](https://github.com/matuszemi) yet.

## Proposal

<!-- Provide a list of features that you think should be included in the module's initial release. Also explain what parts of the module should be extensible via third-party modules. -->

I am proposing we do an audit of the current ACL modules (see below), including ZfcAcl and evaluate what we should do with ZfcAcl to help make it a more successful module (refactor, replace with another existing module, etc).

Speaking for myself (Evan), I can say that [BjyAuthorize](https://github.com/bjyoungblood/BjyAuthorize) is the closest to what I had originally envisioned for an ACL module. In full disclosure, [bjyounblood](https://github.com/bjyoungblood/BjyAuthorize) works for me, and thus had feedback from myself while he was creating his BjyAuthorize module.

Here's what I think we should aim for with ZfcAcl:

* Out of the box integration with ZfcUser -- There's no reason a ZfcAcl module should not "just work" with ZfcUser. However, we should design ZfcAcl such that it is still useful to those who are not using ZfcUser. This means that ZfcUser should be a soft dependency of ZfcAcl.
* Follow the existing patterns established in ZfcUser. We should strive for consistency in our practices across the ZF-Commons modules.
* Consistent with the ZF2 coding standard.
* Should be a simple wrapper around Zend\Acl -- any "guards" provided are simply for convenience, as the basic isAllowed() functionality should be able to be used in any part of the application (controllers, views, service layer, etc).
* Focus should be on making it highly extensible from third-party modules rather than supporting every type of "guard" or ACL-related feature possible. Perhaps just a base controller/action guard ships with the module, and additional guards are left up to third party module developers. We could maintain a list with links to these additional guard provider modules in the readme or wiki.

## Expected Dependencies

### Hard Dependencies

<!-- List any modules that you expect to be a hard dependency of the proposed module. -->

* [ZfcBase](https://github.com/ZF-Commons/ZfcBase)

### Soft Dependencies

<!-- List any modules that you expect to be a soft dependency of the proposed module, and what functionality fulfilling the soft dependency would expose. -->

* [ZfcUser](https://github.com/ZF-Commons/ZfcUser)

## Existing / Similar Modules

<!-- List any existing modules which have similar or related functionality to the proposed module. If possible, talk with the authors of the existing modules and see if you can get them to support unifying efforts under a single ZF-Commons module, should this RFC be accepted. If you have such support from other module authors, explain that here. -->

* [ZfcAcl](https://github.com/ZF-Commons/ZfcAcl)
* [SpiffySecurity](https://github.com/SpiffyJr/SpiffySecurity)
* [BjyAuthorize](https://github.com/bjyoungblood/BjyAuthorize)
* [SwAcl](https://github.com/smitherz82/SwAcl)
* [SdsAccessControlModule](https://github.com/superdweebie/SdsAccessControlModule)

## Example(s)

<!-- If possible, provide code samples which illustrate end-user usage of the proposed module. -->

TBD.

## Votes - Voting in progress

Should we replace the current ZfcAcl implementation with BjyAuthorize?

* [Rob Allen](https://github.com/akrabat) - No Vote
* [Ryan Mauger](https://github.com/Bittarman) - No Vote
* [Ben Scholzen](https://github.com/DASPRiD) - No Vote
* [Evan Coury](https://github.com/EvanDotPro) - +1
* [Kyle Spraggs](https://github.com/SpiffyJr) - 0, awaiting further discussion. Artur brings up a good point but I'm curious to see understand exactly what his implementation would entail.
* [Artur Bodera](https://github.com/Thinkscape) - -1. _If someone wants BjyAuthorize, one can easily grab it. Zfc should focus energy on drafting a better security component which would include containers (such as acl), resolvers (such as acl, rbac, hierarchical, flat, dynamic, db-based, backend-based, annotation-based etc.), adapters for everything, interfaces for easily using with (attaching to) any and all 3rd party components_.
    * _Evan: I'm not sure how we could encompass a single module and API that encompasses acl, rbac, etc... I don't see why we couldn't go with BjyAuthorize now, as ZfcAcl is broken and abandoned, get it to 1.0, then we can look at a larger feature-set and more flexibility for a v2.0. We can always add new stuff in non-bc-breaking ways for 1.x, as well. **Edit** I am, indeed, interested to see what Artur's implementation would look like and entail, but I think we could look at something more in depth like that for a 2.0._
* [Matthew Weier O'Phinney](https://github.com/weierophinney) - No Vote

## Comments

[Click here](https://github.com/ZF-Commons/RFC/issues/1) to view comments and discussion for this RFC.

See also: [zf-contributors mailing list thread on Zend\Acl](http://zend-framework-community.634137.n4.nabble.com/Remove-Zend-Acl-from-2-0-update-and-then-add-to-2-1-td4655868.html)