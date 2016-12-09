**This document provides guidelines on how to write templates on patternfly test pages that can be immediately consumed by patternfly-org.**

# Introduction

The [patternfly-org repo](https://github.com/patternfly/patternfly-org) is the source for the patternfly.org website. Every time a component is presented as a "live example" in the website, patternfly-org is consuming a template from the [patternfly repo](https://github.com/patternfly/patternfly), and the component can be seen in [patternfly test pages](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/). The code consumed by patternfly-org can be a full page template, or a component template.

## Full page template

A full page layout is displayed as live example in the pattern page. Example: [Login Page](http://www.patternfly.org/pattern-library/application-framework/login-page/#_).

![Login Page](https://snag.gy/OLcMD8.jpg)

Patternfly-org uses an include to call for the [login.html](https://github.com/patternfly/patternfly/blob/master/tests/pages/_includes/widgets/framework/login.html) template, which is a [full page layout](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/login.html) that can be seen on patternfly test pages. 