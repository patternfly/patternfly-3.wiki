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

## 2. Adjust the id / javascript to support multiple use in one page

The javascript of our examples should be authored in a sufficiently robust manner that they won’t fail in the presence of un-anticipated HTML markup, nor conflict with other scripts.  These conflicts can occur with site code/markup, from other examples, or even from multiple inclusions of the example itself.

In practice this means that selectors you need to write the code in a way that the include works when added at least twice in the same page. Special attention needs to be taken with ids and javascript, since the repetition of an id or a javascript can make the component malfunction.  Similarly jQuery selectors need to be sufficiently specific to be isolated to the example at hand (eg. not selecting all checkboxes on a page, but rather those from a particular container).

### 2.1 id example

In the [Utilization Trend Card page](https://www.patternfly.org/pattern-library/cards/utilization-trend-card/#/api), the donut and sparkline charts are included more than once in the page. Note that the three tabs (Overview, Design and Code) are the same page. These components depends on an exclusive id to work. If ids are repeated, they don't render in the page.

![Utilization Trend Card page](https://snag.gy/tgVLhu.jpg)

To solve this problem, the components used in the page need to have the ids declared as parameters in patternfly:

![Code snippet](https://snag.gy/kA8lrb.jpg)  
[View code in GitHub](https://github.com/patternfly/patternfly/blob/master/tests/pages/_includes/widgets/cards/utilization-trend-single-metric.html#L13-L14)

This way, it is possible to declare a different id each time the template is included in the page in patternfly-org, which guarantee that they will render.

![Code snippet](https://snag.gy/bOp50I.jpg)
![Code snippet](https://snag.gy/ZowNTv.jpg)  
[View code in GitHub](https://github.com/patternfly/patternfly-org/blob/master/source/pattern-library/cards/utilization-trend-card/index.md)

The same thing happens with other components that depend on the id to work, such as:
* Modals (About Modal and Wizard pages)
* Charts
* Date-picker
* Field Level Help
* Time Picker

### 2.2 Javascript example
Originally, the component toolbar.html had a [<script>](https://github.com/patternfly/patternfly/blob/master/tests/pages/_includes/widgets/layouts/toolbar.html) code in it to show / hide the find dialog.

![Toolbar](https://snag.gy/oJrH21.jpg)

This was working fine in the patternfly [test page](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/toolbar.html), but when I included it in the [Toolbar page in patternfly.org](https://www.patternfly.org/pattern-library/forms-and-controls/toolbar/#_), the find dialog was no longer opening.

Since the include toolbar.html was imported twice in the page, the javascript was also being imported twice, and this was the problem. The adopted solution was to remove the javascript from the include and add it to the test page in patternfly, and to the page itself in patternfly-org. Another possibility would be to use ids in the javascript and keep it in the template.

![Code snippet](https://snag.gy/AVbRto.jpg)  
Toolbar.html page in patternfly. [View code in GitHub](https://github.com/patternfly/patternfly/blob/master/tests/pages/toolbar.html)

### How to test

A very simple way to test if your code will work on patternfly-org is to call the same include more than one time in the page. If it works, it will probably work on patternfly-org. If not, you probably need to adjust some id or javascript issue.