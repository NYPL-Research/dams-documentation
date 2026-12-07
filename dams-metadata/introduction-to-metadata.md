---
layout: page
title: Introduction to Metadata
permalink: /metadata/introduction/
parent: DAMS › Metadata
nav_order: 1
has_toc: true
last_modified_date: 2026-12-07 # manually updated date
---

# Introduction to Metadata
{: .no_toc }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## What is Metadata?

* In the context of digital asset management, metadata is information about digital assets that promotes discovery, structures objects, and supports the administration and preservation of records  
  * Metadata may be embedded or external  
  * It may be applied at a variety of levels of granularity and during different periods in the life cycle of data  
  * It is typically demarcated and standardized, and it often provides context

## Types of Metadata

| Type | Definition | Examples | Folder-Level? | File-Level? | Source |
| ------ | ------------- | ----------- | ----------- | ----------- | ----------- |
| Descriptive metadata | identifies and describes digital assets to support search, browsing, and discovery | title; origin info (date, publisher); subject headings | ✅ | only <b>Language and Script</b> | can be synced with a finding aid, catalog record, or DAMS-only |
| Rights metadata | documents legal, licensing, and privacy terms governing asset access, reuse, and distribution of digital files | copyright status; copyright holder; approved use  | ✅ | ❌ | DAMS-only |
| Administrative metadata | tracks information that supports and documents digital reformatting processes | barcode; digitizer; sequence number |  ❌ | ✅ | JSON sidecars |
| Technical metadata | represents properties of a digital file | file size; aspect ratio; date file was created |  ❌ | ✅ | embedded within file itself, e.g. Exif data |

## Types of Metadata in NYPL DAMS

* Metadata fields are grouped together in metadata editor views by type:  
  * On the **Details** tab of a record, which includes *all* metadata fields  
  * On separate tab titled by their type, which includes only fields of that type  
* Each library-configured metadata field in the DAMS is assigned a [namespace](https://developer.orangelogic.com/reference/query-options#insight-namespace) for their API names based on their metadata type:  
  * `nypl-descriptive`  
  * `nypl-rights`  
    * `nypl-name` is used for fields in the rights-related **Name Record**  
  * `nypl-administrative`  
* Out-of-the-box fields in the DAMS generally have the namespace `CoreField`  
  * Some of these are visible in the **Technical** and **OL Administrative Information** metadata panels, while others may be interacted with programmatically  
  * Many of these fields are read-only and cannot be edited by users  
* Metadata fields that begin with `(Legacy)` are imported from systems that were used for the management of digital assets prior to the DAMS, such as the Metadata Management System (MMS)  
  * Users should not edit or enhance `(Legacy)` metadata fields except to clear them when the information has been moved into non-legacy fields as part of a metadata workflow

## See Also

* [Metadata Fields 🔒](https://link.orangelogic.com/CMS4/Permalinks/2P7YOHD4GOS7) (access via **NYPL DAMS** › **⚙️** › **Help center**) for Orange Logic's documentation on its metadata functionality  
* [Tags 🔒](https://link.orangelogic.com/CMS4/Permalinks/2P7YOHD3LX2A) (access via **NYPL DAMS** › **⚙️** › **Help center**) for Orange Logic's documentation on tags