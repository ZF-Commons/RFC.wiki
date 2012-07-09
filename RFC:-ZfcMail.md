# Abstract

ZfcMail would be a module for handling all of the common activities surrounding sending e-mail from applications. This would mainly include email templates and transport adapters.

# Features

* Support for pluggable mail transports [SlmMail](https://github.com/juriansluiman/SlmMail) is a good example of this. Should support third-party modules which provide additional transports.
* Support view-based templates, rendered via Zend\View.
* Support database-driven templates.
* Takes into consideration accessibility (HTML and  text-based version of each template, etc).

# References / Similar Modules

* [juriansluiman/SlmMail](https://github.com/juriansluiman/SlmMail)
* [Ninjadeer/ThorEmail](https://github.com/Ninjadeer/ThorEmail)