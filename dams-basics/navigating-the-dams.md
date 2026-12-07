---
layout: page
title: Navigating the DAMS
permalink: /basics/navigation/
parent: DAMS › Basics
nav_order: 4
has_toc: true
last_modified_date: 2026-11-17 # manually updated date
---

# Navigating the DAMS
{: .no_toc }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Folder Hierarchy

* Everything within the DAMS is structured in a folder hierarchy  
  * The **Browser** side panel displays the hierarchy of the folders you have access to in the DAMS
    * See [Browser side panel 🔒](https://link.orangelogic.com/CMS4/Permalinks/2P7YOHKBO24R) (access via **NYPL DAMS** › **⚙️** › **Help center**)
  * The **See-thru** toggle allows you to control the assets that display in the search results  
    * If **See-thru** is toggled on, assets within the opened folder and its subfolders will display  
    * If **See-thru** is toggled off, only assets within the opened folder will display  
  * Any time you open an asset within the DAMS, you will see file path (also known as a breadcrumb) that indicates where in the folder hierarchy the asset you are viewing is located  
* Digitized research library collection material is structured in the DAMS within a hierarchical folder structure based on the division that holds the item:

   ```
   | -- NYPL DAMS
      | -- Research Library Collections
         | – [Research Library Code]
            | – [Division Code]
   ```

* Within each division folder (named with its [`[Division Code]`](/dams-documentation/basics/navigation/#research-library-and-division-codes)), you will find:  
  * A folder for ingested assets (`_[Division Code] Ingest Area`) that have not yet been matched to source description that determines their target location in the DAMS  
  * A folder for items without collections (`_[Division Code] Items Without Collections`) that contains items not part of a collection  
  * [Collection folders](/dams-documentation/basics/navigation/#collections)

## Research Library and Division Codes

* **HSSRL**: Humanities and Social Sciences Research Library at the Stephen A. Schwarzman Building
  * **ARN**: George Arents Collection
  * **ART**: Wallach Division: Art & Architecture Collection
  * **BRG**: Berg Collection
  * **CPS**: Pforzheimer Collection
  * **GRD**: General Research Division
  * **JWS**: Dorot Jewish Division
  * **LHG**: Milstein Division
  * **MAP**: Map Division
  * **MMPC**: Wallach Division: Picture Collection
  * **MSS**: Manuscripts and Archives Division
  * **NYPLA**: NYPL Archives
  * **PHG**: Wallach Division: Photography Collection
  * **PRN**: Wallach Division: Print Collection
  * **RBK**: Rare Book Division
  * **SPN**: Wallach Division: Spencer Collection
* **LPA**: New York Public Library for the Performing Arts
  * **DAN**: Jerome Robbins Dance Division
  * **MUS**: Music Division
  * **RHA**: Rodgers and Hammerstein Archives of Recorded Sound
  * **THE**: Billy Rose Theatre Division
  * **TOFT**: Theatre on Film and Tape Archive
* **SCH**: Schomburg Center for Research in Black Culture
  * **SCF**: Schomburg Art and Artifacts Division
  * **SCG**: Schomburg Photographs and Prints Division
  * **SCL**: Schomburg Moving Image and Recorded Sound Division
  * **SCM**: Schomburg Manuscripts, Archives and Rare Books Division
  * **SCR**: Schomburg Jean Blackwell Hutson Research and Reference Division

## Asset Types

Within the **Research Library Collections** hierarchy, you will encounter three categories of assets, each of which function as records with their own [metadata](/dams-documentation/metadata/introduction/)

### Folders

There are three types of folders within the **Research Library Collections** hierarchy: collections, subcollections, and items

#### Collections

* Collections are the highest record in the hierarchy that can have [descriptive](/dams-documentation/metadata/descriptive/) and [rights](/dams-documentation/metadata/rights/) metadata  
* Collections in the DAMS often correspond to formal collections such as those described in finding aids, but they can also represent informal collections, such as those identified by a shared call number or some other physical organization or conceptual grouping  
* Collections can contain subcollections and/or items  
* Collection records typically correspond to a finding aid or catalog record  
  * Collection records can also exist only in the DAMS, but this is less common

#### Subcollections

* Subcollections are intermediary records within collections that can have [descriptive](/dams-documentation/metadata/descriptive/) and [rights](/dams-documentation/metadata/rights/) metadata and provide structure to items  
  * If you are familiar with the Metadata Management System (MMS), subcollections correspond with MMS's container record  
* Subcollections must be structured within a collection  
  * A collection can have zero or an unlimited number of subcollections  
* Subcollections can contain other subcollections and/or items

#### Items

* Items represent the most granular unit that can have [descriptive](/dams-documentation/metadata/descriptive/) and [rights](/dams-documentation/metadata/rights/) metadata available in the DAMS  
* What constitutes an item can vary by context and level of description  
  * Items in the DAMS often correspond to a single physical or intellectual object but can also represent a complex object with many subparts or files  
* Items must be structured either within a collection or within the division's folder for items without collections (`_[Division Code] Items Without Collections`)  
* Items can contain zero or an unlimited number of files

### Files

* Every file is automatically assigned a type by the DAMS based on what type of digital file it is, e.g.  
  * Audio  
  * Image  
  * Video  
* Files can only be structured within a folder that represents an item  
* Files have [administrative](/dams-documentation/metadata/administrative/) and [technical](/dams-documentation/metadata/technical/) metadata  
  * Files lack their own [descriptive](/dams-documentation/metadata/descriptive/) and [rights](/dams-documentation/metadata/rights/) metadata as those metadata types are managed on the parent item record  
* If you are familiar with the Metadata Management System (MMS), files correspond with MMS's capture record

### Supporting Assets

* Supporting assets are metadata-only records that serve specific functions in the DAMS to support descriptive and rights metadata functionality, e.g.
  * Name Record
  * Additional Title Info
  * Origin Info
  * Subject Info