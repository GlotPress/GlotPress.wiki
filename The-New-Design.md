[Current Design](#current-design) | [Design by other Tools/Platforms](#design-by-other-toolsplatforms)

This document aims to list all UI elements and functions contained in the current GUI of GlotPress. This will help in assessing work needed for any IA restructuring in the new GlotPress design.

----

# Current Design

## Hierarchy

* Profile (?)
* [Locale](#locale)
* [Projects](#projects)
    * [Project](#project)
    * [Sub-project](#project)
        * [Translations](#translations) ("language", "locale", string list)
            * [Individual string](#string)

Gallery: https://cloudup.com/cnfG9qZlskz

## Profile (Settings)

![](https://cldup.com/QLNe4PXe1m.png)

(Not sure what goes in a profile, will update this section.)

## Profile (User)

![](https://cldup.com/iJa1g_0ory.png)

## Locale

An overview of all locales and languages for the entire GlotPress install.

**Features**
* Breadcrumbs
* Page title
* Filter
    * Filter label
    * Search box (text)
    * Submit (by pressing Enter)
* Locale/language table
    * Header
        * Name (in English) (label)
        * Native name (label)
        * Language code (label)
    * Item row
        * Language name in English (anchor)
        * Native language name (anchor)
        * Language code
* (no main row action)

![](https://cldup.com/psRIXhuuZK.png)

### Language overview

An overview of all GlotPress projects' progress in a given language. I won't go into detail on this one as it's most likely going to be changed completely.

**Features**
* Breadcrumbs
* Page title with language name

**Project section**
* Project name
    * (project table)
        * Number of strings
        * Translation completion percentage
        * Set/sub-project name (links directly to [Translations](#translations)) (anchor)
        * Number of translated strings
        * Number of fuzzy strings
        * Number of untranslated strings
        * Number of waiting strings

(can't add screenshot here currently, help?)

## Projects

An overview of all current projects within the GlotPress install.

**Features**
* Breadcrumbs
* List projects
    * Go to project ([Project](#project))
    * Edit project shortcut ([Project Edit Form](#project-edit))
* Create new project ([Project Edit Form](#project-edit))

![](https://cldup.com/2zrvd-ugyg.png)

## Project

The overview of an individual project or sub-project, showing sub-projects and existing languages.

**Features**
* Breadcrumbs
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

**Project with Sub-Project**
![](https://cldup.com/1ZpLTVuNzQ.png)

**Project with Sub-Project and Project Actions**
![](https://cldup.com/uhKePsGm9s.png)

**Project without Sub-Projects**
![](https://cldup.com/fMeYyxNGst.png)

## Project Edit

The form used to edit a project or sub-project.

**Features**
* Breadcrumbs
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
* Breadcrumbs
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
* Legend (show color legend for string table)
    * Current (green)
    * Waiting (yellow)
    * Fuzzy (orange)
    * Old (pink)
    * With warnings (red left-hand line)

![](https://cldup.com/GZ3GEOHNyG.png)

**Translations Filter Form**
![](https://cldup.com/mh--lPVScc.png)

**Translations Sort Form**
![](https://cldup.com/8170bB_92i.png)

## String

Translation submit form and editing capabilities.

**Features**

*Collapsed*
* Row color coding for translation status
    * No translation (alternating grey/white)
    * Current (green)
    * Waiting (yellow)
    * Fuzzy (orange)
    * Old (pink)
    * Rejected (red)
* Warning (if string in any status has warnings) (red left border)
* Select string (check)
* Priority indicator (arrows, blank)
* Original string (string)
    * Context label
* Translation
    * Singular view (string, blank)
        * Translation
    * Plural view
        * Singular translation (string, blank)
        * Plural translation (string, blank)
* Details (link to expand string)
* Main row action: expand string with double-click

*Expanded*
* String(s)
    * Singular view
        * Original string
            * Inline glossary highlights
        * Current translation (if it exists)
        * Translation (textarea, with current translation if it exists)
        * Copy from original string (copies original string into translation textarea) (anchor)
    * Plural view
        * Singular
            * Singular label
            * Original string
                * Inline glossary highlights
            * Current translation (if it exists)
            * Translation (textarea, with current translation if it exists)
            * Copy from original string (copies original string into translation textarea) (anchor)
        * Plural
            * Plural label
            * Original string
                * Inline glossary highlights
            * Current translation (if it exists)
            * Translation (textarea, with current translation if it exists)
            * Copy from original string (copies original string into translation textarea) (anchor)
* Meta information
    * Status
        * Untranslated (if there's a no current translation)
            * Untranslated (label)
        * Current (if a translation exists and there's no new translation or fuzzy/warning status)
            * Current (label)
            * "- Reject" (reject translation) (button)
        * Waiting (if there's a new translation suggested)
            * Waiting (label)
            * "+ Approve" (approve translation) (button)
            * "- Reject" (reject translation) (button)
        * Fuzzy (if the translation has generated a warning due to an updated string)
            * Fuzzy (label)
            * "+ Approve" (approve translation) (button)
            * "- Reject" (reject translation) (button)
        * Warning (if the translation has generated a warning due to an updated string that breaks code)
            * Waiting (label)
            * "+ Approve" (approve translation) (button)
            * "- Reject" (reject translation) (button)
        * Old (if the translation is obsoleted)
            * Old (label)
            * "+ Approve" (approve translation) (button)
            * "- Reject" (reject translation) (button)
        * Rejected (if suggested translation was rejected by a project editor)
            * Rejected (label)
            * "+ Approve" (approve translation) (button)
    * Context
        * Label (full string context)
    * Comment
        * Label (full string comment)
    * Date added
        * Date
        * Time
        * Time zone
    * Translated by
        * User display name, username (links to profile) (anchor)
    * References
        * (list of files and line numbers linking to files) (anchor)
    * Priority of the original
        * Normal/High priority/Low priority (label)
    * More links
        * Permalink to this translation (anchor)
        * All translations of this original (list all old and current translations of string (anchor)
* Warning description box
    * Warning text (expected this, got this)
    * Discard (anchor, submit)
* Add translation OR Suggest new translation (submit)
* Cancel (anchor)

![](https://cldup.com/jcVffmL_q8.png)

## Glossary

The glossary for any translation set.

**Features**
* Breadcrumbs
* Page title including project name and locale
* Edit glossary (links to [Edit Glossary](#create-glossary), anchor)
* Glossary description (can include HTML)
* Tools
    * Import (import glossary, anchor)
    * Export as CSV (export glossary, anchor)
* Create entry (see [Edit Glossary Entry](#edit-glossary-entry))

### Create Glossary

The add/edit screen for a translation set glossary.

**Features**
* Breadcrumbs
* Page title
* Form
    * Description (optional (label)
        * Description
    * Description textarea (textarea)
    * Create (submit)
    * Cancel (anchor)

### Glossary Table

The table of glossary entries.

**Features**
* Header
    * Item
    * Part of speech
    * Translation
    * Comments
    * "–" (View Details) (anchor)
* Entry row
    * Original term (plain text)
    * Part of speech (grammatical class) (plain text)
    * Translation specification (plain text)
    * Translation specification (plain text)
    * Details (open [Edit Glossary Entry](#edit-glossary-entry)) (anchor)
    * Main action: View Details (double-click row)

### Edit Glossary Entry

The form to edit an existing glossary or add a new one. The two are the same, except the add entry form doesn't have the Meta section, the color coding is different, it has an "Create an entry" label, and the add entry form is always open.

**Features**
* Label ("Create an entry") (only for create entry form)
* Color coding (only for edit entry form) (green)
* Original term
    * Original term (label)
    * Term textfield (text)
* Part of speech
    * Part of speech (label)
    * Part of speech (select)
        * (list grammatical classes)
* Comments
    * Comments (label)
    * Comments textarea (textarea)
* Translation
    * Translation (label)
    * Translation textfield (text)
* Meta
    * Meta (label)
    * Last modified
        * Last modified (label)
        * Date
        * Timestamp
        * (no Time zone)
    * By...
        * (no label)
        * Name/Username (no link)
    * Actions
        * Actions (label)
        * Delete (button)
* Save OR Create (submit)
* Cancel (only for Edit form) (anchor)

**Glossary overview and create form**
![](https://cldup.com/2c8huqGW2b.png)

**Glossary entry edit form**
![](https://cldup.com/WekEUX8s2C.png)

## Design by other Tools/Platforms

### Pontoon

Gallery: https://cloudup.com/cAu_36T-Kx9

#### Locale
![](https://cldup.com/n1Wjx1q3wj.png)

#### Translations + Add Form
![](https://cldup.com/4jbcBXhuJw.png)

### translate.wordpress.org


### Crowdin

Gallery: https://cloudup.com/cEptYovz0C5

#### Editor

![](https://cldup.com/8jeIrvYH3a.png)

### translate.wordpress.org

Gallery: https://cloudup.com/cKAAndForhQ  
Explanations: https://cloudup.com/czo31-aTsTE

#### Locales
![](https://cldup.com/6auRJofLCg.png)

#### Locale
![](https://cldup.com/hF0aoSmjgG.png)

#### Locale Project
![](https://cldup.com/-G0D_D9jc3.png)