# Aionian Listing Creator

This is a personal project that parses bible and makes it available in multiple data formats for usage.

## Why does this project exist?

The parsing logic for aionian database is given in `parse_bible.py`, and a documnetation for it is available at [[Docs_parse_bible.md]]. At its core, there are 3 databases within a given `.noia` file

- The set of metadata/tags
- The collection of regional names of books
- The bible content

While it is possible to use the text files, this project attempts to prepare other formats that expresses this data better.

### Full JSON object

JSON dictionary of the entire bible.

### SQLite databases

SQLite database of the entire bible.

### Tar of CSV files

A collection of CSV files compressed as a single tar file.

### Custom txt file

A planitext file that denote the bible text data.
