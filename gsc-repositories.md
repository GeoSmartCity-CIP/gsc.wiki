# Working with gsc-repositories

This document describes the `Git` repositories conventions within the GSC project. All repositories must provide the following pieces of information:

* Purpose of the repository.
* Source code
* Development requirements and how to contribute.
* Releases information.
* Install or usage instructions.
* How to evaluate the operation of the developed component.

Two types of repositories are distinguised:

* New. Started from scratch repositories.
* Forks. From existing projects.

All repositories will be catalogued in [the readme file included in the main GSC repository](https://github.com/GeoSmartCity-CIP/gsc/). For `New` repositories the catalog will point to the
Readme file of the repositories. In the case of `Forks`, it will point to a specific documenting file
which will be stored within the `/docs` folder.

## Documenting new repositories

Minimal required folder structure:

* **/readme.md**: purpose of the repository, description, and links to the remaining docs:
* **/.gitignore**
* **license.txt**
* **/docs/releases.md**: [info about each release](#release-conventions). 
* **/docs/contributing.md**: how to develop and contribute. 
* **/docs/install.md**: how to deploy, install or use.
* **/src** or **/name_of_repository**: source code.
* **/tests** (or */src/tests*)

Typical items:

* **/.travis.yml**
* **/docs/usage.md**
* **/tools**
* **lint** config
* **project** config

## Java-specific conventions

### Naming conventions
We use standard conventions 

**Packages:** 
The prefix of a unique package name is always written in all-lowercase ASCII letters and should be one of the top-level domain names, currently com, edu, gov, mil, net, org, or one of the English two-letter codes identifying countries as specified in ISO Standard 3166, 1981.
Subsequent components of the package name vary according to an organization's own internal naming conventions. Such conventions might specify that certain directory name components be division, department, project, machine, or login names. Ex: com.sun.eng

**Classes:**
Class names should be nouns, in mixed case with the first letter of each internal word capitalized. Try to keep your class names simple and descriptive. Use whole words-avoid acronyms and abbreviations (unless the abbreviation is much more widely used than the long form, such as URL or HTML). Ex: class Raster; 

**Interfaces:**
Interface names should be capitalized like class names. Ex: interface RasterDelegate; 

**Methods:**
Methods should be verbs, in mixed case with the first letter lowercase, with the first letter of each internal word capitalized. Ex: runFast(); 

**Variables:**
Except for variables, all instance, class, and class constants are in mixed case with a lowercase first letter. Internal words start with capital letters. Variable names should not start with underscore _ or dollar sign $ characters, even though both are allowed.
Variable names should be short yet meaningful. The choice of a variable name should be mnemonic- that is, designed to indicate to the casual observer the intent of its use. One-character variable names should be avoided except for temporary "throwaway" variables. Common names for temporary variables are i, j, k, m, and n for integers; c, d, and e for characters. Ex: int i; char c;

**Constants:**
The names of variables declared class constants and of ANSI constants should be all uppercase with words separated by underscores ("_"). (ANSI constants should be avoided, for ease of debugging.). Ex: static final int MIN_WIDTH = 4;

## Javascript-specific conventions

### JavaScript Coding Conventions 
We use W3schools code conventions:

Coding conventions are style guidelines for programming. They typically cover:

* Naming and declaration rules for variables and functions.
* Rules for the use of white space, indentation, and comments.
* Programming practices and principles

Coding conventions secure quality:

* Improves code readability
* Make code maintenance easier

**Variable Names:**
* We use camelCase for identifier names (variables and functions).
* All names start with a letter.

For example:

`firstName = "John";`

`lastName = "Doe";`

`price = 19.90;`

`tax = 0.20;`

`fullPrice = price + (price * tax);`

**Spaces Around Operators:**

Always put spaces around operators ( = + - * / ), and after commas. For Example:

`var x = y + z;`

`var values = ["Volvo", "Saab", "Fiat"];`

**Code Indentation:**

Always use 4 spaces for indentation of code blocks. 

**Statement Rules:**

Always end a simple statement with a semicolon. For example:

`var values = ["Volvo", "Saab", "Fiat"];`

**General rules for complex (compound) statements:**

* Put the opening bracket at the end of the first line.
* Use one space before the opening bracket.
* Put the closing bracket on a new line, without leading spaces.
* Do not end a complex statement with a semicolon.

**Line Length < 80**

For readability, avoid lines longer than 80 characters.


If a JavaScript statement does not fit on one line, the best place to break it, is after an operator or a comma.

## Documenting forks

Forks will use existing conventions of master project.

In order to have specific in porject information, a `name-of-forked-project.md` file will be added to [main GSC repository](https://github.com/GeoSmartCity-CIP/gsc/), below `/docs` folder.

This file will include the following sections, conveying the same information than new repositories:

* **General description and purpose**: it will describe extensions to parent project.
* **Contributing**: other than master project considerations.
* **Releases**: [internal to gsc releases](#release-conventions).
* **Install**: other than master project considerations.

## Release conventions

The tagging of releases will adhere to [Semantic Versioning conventions](http://semver.org/). Versions will be tagged in one of the following two forms:

1. **MAJOR.MINOR.PATCH-TAG.TAGNUM**

2. **MAJOR.MINOR.PATCH**

Changes in:
* **MAJOR**: means backwards incompatible.
* **MINOR**: means new features backwards compatible.
* **PATCH**: means corrections to current features.

**TAG** will be one of:

* **alpha**: Prototype. Only some features implemented. Not deployable.
* **beta**: Most features implemented. Deployable in custom infrastructure. Testable by devs.
* **rc**: All features implemented. Deployable in GSC infrastructure. Testable by users.
* **none**: production versions.

Samples:

* **1.2.0** Features have been added to a component that users are happily using in production.
* **1.0.0-rc.2**: Integrating in the hub. Users are testing the features.
* **0.6.0-beta.1**: a lot of features have been implemented that are being tested.
* **0.5.0-alpha.4**: in development. Prototype may be shown.