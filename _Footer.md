Markdown: Tanzu Preflight System, or preflight (pF) 
================

*   [Overview](#overview)
    *   [What is preflight (pF)?](#preflight)
    *   [Goals](#goals)
    *   [Roadmap](#roadmap)
    *   [Past Drumbeats](#drumbeats)
    *   [Past Demos](#demos)
    *   [View the Docs (Locally)](#local)
*   [Want to Contribute?](#contributors)
    *   [Create new issues](#issues)
    *   [Developers/Engineers](#devs)
    *   [Product Managers](#pms)

**Note:** This document is itself written using Markdown; you
can [see the source for it by adding '.text' to the URL][src].

  [src]: /projects/markdown/syntax.text

* * *

<h2 id="overview">Overview</h2>

<h3 id="preflight">What is preflight (pF)?</h3>

Tanzu Preflight System, or preflight (pF) is the easiest way to confirm an environment is ready to install Tanzu software, such as:

* Tanzu Kubernetes Grid Service (for vSphere),
* Multicloud Tanzu Kubernetes Grid,
* Tanzu Service Mesh,
* and more!

Go [Here](https://cuddly-doodle-c59a62ee.pages.github.io/docs/getting-started/) to get started!


<h3 id="goals">Goals</h3>

* To allow anyone to make Tanzu better by defining what its dependencies are, through code.
* To drastically speed up installations by fixing environmental issues before any installation occurs.
* To give users new to Tanzu software more information into its dependencies and requirements.


<h3 id="roadmap">Roadmap</h3>

#### v0.3.0-beta

- [ ] Preflight checks for TKGm on AWS
- [ ] Preflight checks for TKGS
- [ ] Allow strict host key checking with `--enable-strict-host-key-checking`

#### v0.2.0-alpha

- [X] Tanzu Preflight System Git Book
- [X] Run product preflight checks individually
- [X] Labels
- [X] Multiple SSH credentials
- [X] Automated preflight check tests
- [ ] Support for versions
- [ ] Bundling preflight checks into `preflight` binary
- [X] Actually working CI

#### v0.1.0-alpha

- [X] Configuration file schema for Tanzu Preflight System
- [X] `preflight version`
- [X] `preflight list products` shows a list of products with preflights
- [X] `prefight list checks [PRODUCT]` shows list of preflights in a table
- [X] Preflights support custom flags
- [X] The preflight check runner (via reusable SSH connections through the SSH
  Control Master)
- [X] `preflight execute [PRODUCT] --test` executes tests of preflights
- [X] `preflight execute [PRODUCT]` executes the preflights in `preflight list`
      on a remote machine in parallel

<h3 id="drumbeats">Past Drumbeats</h3>

Insert link here

<h3 id="demos">Past Demos</h3>

Insert link here

<h3 id="local">View the Docs (Locally)</h3>

Clone this repository and fetch submodule by `git submodule update --init --recursive` then run `make docs` and visit `http://localhost:8080` to view the docs for this project!

* * *


<h2 id="contributors">Want to Contribute?</h2>

This project needs your help to succeed in making Tanzu amazing! 

We need help with:
* Documentation
* Writing initial preflight checks, and
* Creating a secure runtime for preflight!

<h3 id="issues">Create new issues</h3>

[Create new issues](https://github.com/vmware-tanzu-labs/tanzu-preflight-system/issues/new)

DM a maintainer in the code owners file or request an invite to become a Contributor!

<h3 id="devs">Developers/Engineers</h3>

If you're a developer/engineer new to pF, please start here (<-- insert link)

<h3 id="pms">Product Managers</h3>

If you're a Product Manager new to pF, please start here (<-- insert link)

