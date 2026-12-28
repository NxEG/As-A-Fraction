# As-A-Fraction (old location)

This repository used to publish the site at **nxeg.github.io/As-A-Fraction/**, pointing at the
custom domain `asafractions.com` through a `CNAME` file.

On 28 December 2026:

* the `CNAME` file was removed, because `asafractions.com` no longer resolves and every URL on this
  repository was answering `301` to a dead domain;
* every page here was replaced by a redirect stub that forwards to the matching page on the live site,
  <https://nxeg.github.io/asafractions/>, and shows a visible link for anyone without JavaScript.

The `CNAME` file contained exactly one line:

    asafractions.com

The old page content is still in this repository's git history, in the commits before this one.
The live site is built and maintained in the separate repository `NxEG/asafractions`.
