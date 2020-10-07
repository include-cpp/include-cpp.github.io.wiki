<!-- toc -->
## Contents

  * [Introduction](#introduction)
  * [Testing redirects](#testing-redirects)
  * [Maintaining redirects](#maintaining-redirects)
  * [More complicated cases](#more-complicated-cases)<!-- endToc -->

## Introduction

As the site evolves, pages sometimes move to new locations.

## Testing redirects

Check that all the links in this page work, i.e. go to relevant information and do not give 404.

* http://127.0.0.1:4000/internal/check_redirects/
* https://www.includecpp.org/internal/check_redirects/

## Maintaining redirects

In the destination page, add a `redirect_from:` line in the front-matter at the top, giving the URL of the old page.

```
---
layout: home
toc: true
title: Recruitment
redirect_from: "/resources/recruitment/"
---
```

It is also possible to give multiple values, see [this example](https://raw.githubusercontent.com/claremacrae/claremacrae.github.io/5ed3c35c56c74c48d09fd74c9a111bc06e0ca1dd/_posts/2014-02-08-sonic-pi-workshop-at-cambridge-raspberry-jam.md) from Clare's website.

## More complicated cases

If there isn't a 1:1 mapping between old page and new, then an intermediate page can be created - so the old page redirects to the intermediate, which contains links to the new locations.

https://www.includecpp.org/resources/new_layout/ is an example of that.
