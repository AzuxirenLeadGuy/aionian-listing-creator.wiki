# Aionian Listing

## Project submodules and organisation

The main repository is composed of the main project, containing the module `alc`. This module consists of all the utilities needed to parse an aionian documnet (with `*.noia` extension), and convert them into other formats.

It also links the following projects added as submodules

- **AionianBible_DataFileStandard**: Contains the official text database files used by Nainoia Inc. for processing the bible database. This project only reads them as source text.

- **aionian-json-listing**: All converted files are stored in this repository.


## Main Utilities

### Parsing `*.noia` files

The utilities to parse a `*.noia` file is contained within the `alc/parse_bible.py` file. It is a custom format and regrettably, it does not seem to follow a well documented structure. A high level overview is provided below

- The files starts with meta data key value pairs, commented with `#`
- Thereafter, the file contains rows of table, with single verse listed in a row, preceeded by their indices, i.e The book ID, book name, chapter ID.
- At the start of each book, an additional comment mentiones the name of the book in its regional script/language

### Convertion to other formats

While this document can be used directly for an application acting as a database, This document can be described in other documents. The `alc` module supports the following 4 documents

#### JSON
JSON stands for Javascript Object Notation, and it a heavily popularised data format. This data format comes included in the standard library of many popular languages, including javascript (of course), python, C# to name a few. The details of the JSON document structure is provided [within the listing repository](https://github.com/AzuxirenLeadGuy/aionian-json-listing/blob/main/README.md).

Each file can be parsed/loaded directly as a bible database. This gives the advantage of making it easy to work with modren programming languages. However, sometimes it is impractical to load the entire JSON document if only a small portion is needed to be read. There does exist libaries that read json documents partially, but it becomes slightly unwielding to achieve.

#### TOML
TOML is another data format that is getting popularised. It is much more human readable and unlike JSON, has no compulsion of opening and closing braces. More details of the TOML document structure is provided [within the listing repository](https://github.com/AzuxirenLeadGuy/aionian-json-listing/blob/main/README.md).

The main advantage of TOML is similar to JSON, with TOML having marginally lesser file size due to its format. TOML also has better support of integer keys, in contrast to JSON where keys may not get universally parsed correctly as integers across different libraries/frameworks. Moreever, partial loading of TOML is slightly easier compared to JSON using plain readlines.

#### SQLite
SQLite is a surprisingly simplistic, lightweight yet mature relational database that has never waned in popularity despite only being around since 2000. It has become so ubiquitous that python has a module dedicated for sqlite in its own standard library. The details of the SQLite schema is provided [within the listing repository](https://github.com/AzuxirenLeadGuy/aionian-json-listing/blob/main/README.md).

While SQLite tables would end up taking slighly larger disk space compared to the original `*.noia` text documents, they more than make up for it as they would offer random access of content and support sophisticated quieries using SQL. Some might consider this as a bit of an overkill for a very simple web server displaying bible, but it is a no-brainer choice for mobile/desktop applications fetching only the data that is required.

#### TSV
This is a custom format created by the developer (a.k.a me). These TSV files are quite similar to the `*.noia` files, with the following exceptions

- It does not contain the metadata.
- The size of the first column is fixed, with the size of string in the second column specified before their occurance. Therefore, there are no strings/fragments in the document with unspecified size as file is read in a stream.
- There are only two types of rows, and it their order is extremely predictable. (In contrast to `*.noia`, where the number of verses before the next book header cannot be known before reading it).

Thus, this document (in my humble opinion) is better to work with to parse as a text document than the `*.noia` counterparts.

### Cross-reference: WIP

This utility aims to parse the [Open Bible Cross-References](https://www.openbible.info/labs/cross-references/). It is a Work In Progress as it remains to be seen if (and how) this information is to be incorporated within the parsed files.

### `__main__` program

The program runs with the following arguments
- input directory
- output directory
- format

Once provided, all the `*.noia` files from the input directory is coverted to the provided format, and stored within the output directory. 