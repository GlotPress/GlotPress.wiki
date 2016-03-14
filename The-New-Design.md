[Current Design](#current-design) | [Design by other Tools/Platforms](#design-by-other-toolsplatforms)

This document aims to list all UI elements and functions contained in the current GUI of GlotPress. This will help in assessing work needed for any IA restructuring in the new GlotPress design.

----

# Current Design

## Hierarchy

* Profile (?)
* [Locales](#locales)
* [Projects](#projects)
    * [Project](#project)
        * [Sub-project](#project)
            * [Translations](#translations) ("language", "locale", string list)
                * [Individual string](#string)

Gallery: https://cloudup.com/cnfG9qZlskz

## Projects

An overview of all current projects within the GlotPress install.

**Features**
* List projects
    * Go to project ([Project](#project))
    * Edit project shortcut ([Project Edit Form](#project-edit))
* Create new project ([Project Edit Form](#project-edit))

![](https://cldup.com/2zrvd-ugyg.png)

## Project

The overview of an individual project or sub-project, showing sub-projects and existing languages.

**Features**
* Project/sub-project title
* "Active" indication
* Edit project ([Project Edit Form](#project-edit))
* Project Actions (tools)
    * Import Originals
    * Permissions
    * New sub-project
    * New translation set (locale)
    * Mass-create translation sets
    * Branch project
    * Delete project
    * Personal project options
* List sub-projects
    * Edit sub-project ([Project Edit Form](#project-edit))
* List translations table (Languages list)
    * Link to locale
    * Percentage completed
    * Number of translated strings
    * Number of remaining strings
    * Number of fuzzy strings
    * Number of waiting strings

Project with Sub-Project
![](https://cldup.com/1ZpLTVuNzQ.png)

Project with Sub-Project and Project Actions
![](https://cldup.com/uhKePsGm9s.png)

Project without Sub-Projects
![](https://cldup.com/fMeYyxNGst.png)

## Project Edit

The form used to edit a project or sub-project.

**Features**
* Title including current name
* Name (text)
* Slug (text)
    * Description
* Description (can include HTML) (textarea)
* Source file URL (text)
    * Description
* Parent project (select)
    * No parent
    * (list projects)
* Active (check)
* Save (submit)
* Cancel (anchor)

![](https://cldup.com/HRSkvCFpQW.png)

## Translations

The translation overview for a given project/sub-project + language (locale).

**Features**
* Title including translation name
* Edit translation set
* Glossary OR create glossary link

### String table

The main table containing individual strings.

**Features**
* Tools
    * Import translations ([Import form](#import-form))
    * Export
        * Range (select)
            * all current
            * only matching the filter
        * Format (select)
            * (list available formats)
        * Export (anchor, submit)
* Bulk actions
    * Bulk Actions (select)
        * Approve
        * Reject
    * Apply (submit)
* Table header
    * Select/deselect all strings (check, selects all strings on current page)
    * Prio (strings marked as priority or that are deprioritized)
    * Original string
    * Translation
    * "–" (View Details)
* Filter
    * By Term (freeform search) (text)
    * By User (freeform search) (text)
    * By Status
        * Current/waiting/fuzzy + untranslated (all) **(default)** (radio)
        * Current only (radio)
        * Approved but obsoleted by another string (radio)
        * Awaiting approval (radio)
        * Rejected (radio)
        * Without current translation (radio)
        * Any
    * With comment (check)
    * With context (check)
    * Case sensitive search (check)
    * Filter (submit)
* Sort
    * Sort by...
        * Date added (original) (radio)
        * Date added (translation) (radio)
        * Original string (radio)
        * Translation (radio)
        * Priority **(default)** (radio)
        * Filename in source (radio)
        * Random (radio)
    * Order
        * Ascending (radio)
        * Descending (radio)
    * Sort (submit)
* "Quick filter options"
    * All (reset all settings, view all strings)
    * Untranslated (filter to only show untranslated strings)
    * Untranslated Random (filter to only show untranslated strings and sort randomly)
    * Waiting (filter to only show waiting strings)
    * Fuzzy (filter to only show fuzzy strings)
    * Warnings (filter to only show strings with warnings)
* Pagination module
    * Next page
    * Previous page
    * Show current page
    * List nearby pages
    * Show link to last page
* Legend (show color legend for string table
    * Current (green)
    * Waiting (yellow)
    * Fuzzy (orange)
    * Old (purple)
    * With warnings (red left-hand line)

![](https://cldup.com/GZ3GEOHNyG.png)

**Translations Filter Form**
![](https://cldup.com/mh--lPVScc.png)

**Translations Sort Form**
![](https://cldup.com/8170bB_92i.png)

### Translation Submit Form
![](https://cldup.com/jcVffmL_q8.png)

### Glossary for a Language
![](https://cldup.com/2c8huqGW2b.png)

### Glossary Entry Create Form
![](https://cldup.com/WekEUX8s2C.png)

### Locales
![](https://cldup.com/psRIXhuuZK.png)


## Design by other Tools/Platforms

### Pontoon

Gallery: https://cloudup.com/cAu_36T-Kx9

#### Locale
![](https://cldup.com/n1Wjx1q3wj.png)

#### Translations + Add Form
![](https://cldup.com/4jbcBXhuJw.png)

### translate.wordpress.org

Gallery: https://cloudup.com/cKAAndForhQ  
Explanations: https://cloudup.com/czo31-aTsTE

#### Locales
![](https://cldup.com/6auRJofLCg.png)

#### Locale
![](https://cldup.com/hF0aoSmjgG.png)

#### Locale Project
![](https://cldup.com/-G0D_D9jc3.png)