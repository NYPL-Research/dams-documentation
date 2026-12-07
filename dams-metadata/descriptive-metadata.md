---
layout: page
title: Descriptive Metadata
permalink: /metadata/descriptive/
parent: DAMS › Metadata
nav_order: 2
has_toc: true
last_modified_date: 2026-12-07 # manually updated date
---

# Descriptive Metadata
{: .no_toc }

{: .highlight-title }
> 🚧 Under Construction
>
> This page is still being developed. While further documentation is being developed, a full list of descriptive metadata fields can be found in the [NYPL DAMS API Field Names](https://docs.google.com/spreadsheets/d/1pegPFDVhbP48-PigalJYagihSUi2AbisgOe1eQwMBM8/edit?gid=1663842622#gid=1663842622&fvid=2100932749) spreadsheet.

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

This page details metadata that identifies and describes digital assets to support search, browsing, and discovery

## Descriptive Metadata Basics

* The descriptive metadata schema in the DAMS is aligned with a simplified version of the [Metadata Object Description Schema (MODS)](https://nypl-research.github.io/metadata-documentation/resources/glossary/#metadata-object-description-schema) in its structure and metadata elements  
  * These elements have been configured in the underlying DAMS software (Orange Logic) by the Library, so the exact data structure and level of complexity will vary from the official MODS standard  
  * Some complex metadata elements (**Additional Title Info**, **Origin Info**, **Subject Info**) are configured as nodes, with structured subfields stored in a nested record  
    * These elements may open in a separate record view when selected to view or edit  
  * Local content standards for MODS-aligned elements can be found for the time being in the [MMS › Metadata › By Element](https://nypl-research.github.io/metadata-documentation/metadata/element/) section of the [Metadata Services' documentation site](https://nypl-research.github.io/metadata-documentation/)

## Where Descriptive Metadata Appears

* Descriptive metadata is largely configured at the folder level in the DAMS ([**Collection**](/dams-documentation/basics/navigation/#collections), [**Subcollection**](/dams-documentation/basics/navigation/#subcollections), [**Item**](/dams-documentation/basics/navigation/#items))  
* A single descriptive metadata field (`Asset Language and Script`) is configured at the file level in the DAMS
