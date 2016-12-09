**This document provides guidelines on how to write templates on patternfly test pages that can be immediately consumed by patternfly-org.**

# Introduction

The [patternfly-org repo](https://github.com/patternfly/patternfly-org) is the source for the patternfly.org website. Every time a component is presented as a "live example" in the website, patternfly-org is consuming a template from the [patternfly repo](https://github.com/patternfly/patternfly), and the component can be seen in [patternfly test pages](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/). The code consumed by patternfly-org can be a full page template, or a component template.

## Full page template

A full page layout is displayed as live example in the pattern page. Example: [Login Page](http://www.patternfly.org/pattern-library/application-framework/login-page/#_).

![Login Page](https://snag.gy/OLcMD8.jpg)

Patternfly-org uses an include to call for the [login.html](https://github.com/patternfly/patternfly/blob/master/tests/pages/_includes/widgets/framework/login.html) template, which is a [full page layout](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/login.html) that can be seen on patternfly test pages.

![Code snippet](https://snag.gy/Dkom1T.jpg)

The template file is located in the patternfly repo: [patternfly/tests/pages/_includes/widgets/framework/](https://github.com/patternfly/patternfly/blob/master/tests/pages/_includes/widgets/framework/login.html)

## Component include

A component is displayed as live example in the pattern page. Example: Left Description and Right Label component in the [Utilization Bar Card page](https://www.patternfly.org/pattern-library/cards/utilization-bar-card/#/example-overview-2).

![Component include](https://snag.gy/LroPAd.jpg)

Patternfly-org uses an include to call for the [utilization-bar-side-labels.html](https://github.com/patternfly/patternfly/blob/master/tests/pages/_includes/widgets/cards/utilization-bar-side-labels.html) template, which is a component available inside the [cards page in patternfly test pages](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/cards.html).

![Code snippet](https://snag.gy/I4Uoyw.jpg)

The template file is located in the patternfly repo: [patternfly/tests/pages/_includes/widgets/cards/](https://github.com/patternfly/patternfly/blob/master/tests/pages/_includes/widgets/cards/utilization-bar-side-labels.html)

# How to write templates in patternfly that works for patternfly-org

Whenever you write a new test page in patternfly, keep in mind that pieces of the code might be needed by patternfly-org. If that is the case, follow these steps:

## 1. In your test page, use includes to consume templates

The components that will also be displayed in patternfly.org need to be writen as templates to be consumed as includes. This way we avoid replicated code, and the same template is called both by the test page in patternfly and by the pattern page in patternfly-org via include.

The template is a html file stored inside the [widgets folder in the patternfly repo](https://github.com/patternfly/patternfly/tree/master/tests/pages/_includes/widgets). 

For example, the [Inline Notifications page](https://www.patternfly.org/pattern-library/communication/inline-notifications/#/api) presents 6 different components (alerts) as live examples.

![Inline Notifications page](https://snag.gy/mQx2Ng.jpg)

They were written as templates. In patternfly-org, they are consumed via includes:

![Code snippet](https://snag.gy/pU5J4L.jpg)  
[View code in GitHub](https://github.com/patternfly/patternfly-org/blob/master/source/pattern-library/communication/inline-notifications/index.md)

The same templates are consumed in the patternfly [Alerts test page](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/alerts.html) via includes.

![Code snippet](https://snag.gy/XSprfe.jpg)  
[View code in GitHub](https://github.com/patternfly/patternfly/blob/master/tests/pages/alerts.html)

Note that some elements that are exclusively presented in this test page are coded in the page itself. Unless they are use somewhere else, they don't need to be written in a separate file as a template and called via include.
