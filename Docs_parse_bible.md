# Parse Bible

[Aionian-listing-creator Index](./README.md#aionian-listing-creator-index) / Parse Bible

> Auto-generated documentation for [parse_bible](../parse_bible.py) module.

- [Parse Bible](#parse-bible)
  - [BookBeginLine](#bookbeginline)
  - [Context](#context)
	- [Context().finish_book](#context()finish_book)
	- [Context().finish_chapter](#context()finish_chapter)
	- [Context().handle_bookbegin_line](#context()handle_bookbegin_line)
	- [Context().handle_comment_line](#context()handle_comment_line)
	- [Context().handle_eof](#context()handle_eof)
	- [Context().handle_verse_line](#context()handle_verse_line)
  - [Noia_Line_Type](#noia_line_type)
  - [VerseLine](#verseline)
  - [parse_line](#parse_line)
  - [parse_noia_bible](#parse_noia_bible)

## BookBeginLine

[Show source in parse_bible.py:24](../parse_bible.py#L24)

The data representing a BookBegin section line

#### Signature

```python
class BookBeginLine:
	def __init__(self, book_id: int, short_name: str, eng_name: str, reg_name: str): ...
```



## Context

[Show source in parse_bible.py:156](../parse_bible.py#L156)

Private class for parsing noia file.

#### Signature

```python
class Context: ...
```

### Context().finish_book

[Show source in parse_bible.py:193](../parse_bible.py#L193)

#### Signature

```python
def finish_book(self): ...
```

### Context().finish_chapter

[Show source in parse_bible.py:182](../parse_bible.py#L182)

Update and complete the dictionaries for the current chapter

#### Arguments

- `self` *_Context* - The Context object

#### Signature

```python
def finish_chapter(self): ...
```

### Context().handle_bookbegin_line

[Show source in parse_bible.py:212](../parse_bible.py#L212)

Input a single line containing the header before a new bible book

#### Arguments

- `line` *VerseLine* - The header line parsed from the current line

#### Signature

```python
def handle_bookbegin_line(self, line: BookBeginLine): ...
```

#### See also

- [BookBeginLine](#bookbeginline)

### Context().handle_comment_line

[Show source in parse_bible.py:224](../parse_bible.py#L224)

Handle single line of comment

#### Arguments

- `self` *_Context* - The Context object
- `value` *str* - The comment line being read

#### Signature

```python
def handle_comment_line(self, value: str): ...
```

### Context().handle_eof

[Show source in parse_bible.py:239](../parse_bible.py#L239)

Close all content as EOF(End of File) reached

#### Arguments

- `self` *_Context* - The Context object

#### Signature

```python
def handle_eof(self): ...
```

### Context().handle_verse_line

[Show source in parse_bible.py:199](../parse_bible.py#L199)

Input a single line containing bible verse

#### Arguments

- `line` *VerseLine* - The verse parsed from the current line

#### Signature

```python
def handle_verse_line(self, line: VerseLine): ...
```

#### See also

- [VerseLine](#verseline)



## Noia_Line_Type

[Show source in parse_bible.py:5](../parse_bible.py#L5)

Any given line in the `.noia` file can be any of these types

#### Signature

```python
class Noia_Line_Type(Enum): ...
```



## VerseLine

[Show source in parse_bible.py:46](../parse_bible.py#L46)

Data related to a verse line from the `.noia` file

#### Signature

```python
class VerseLine:
	def __init__(
		self,
		book_id: int,
		book_short_name: str,
		chapter_id: int,
		verse_id: int,
		verse: str,
	): ...
```



## parse_line

[Show source in parse_bible.py:79](../parse_bible.py#L79)

Parse a single line of a `.noia` bible

#### Arguments

- `line` *str* - The line from the `.noia` file to parse

#### Returns

tuple[Noia_Line_Type, any]:
	returns a tuple of the Noia_Line_Type Enum and the parsed object

#### Signature

```python
def parse_line(line: str) -> tuple[Noia_Line_Type, any]: ...
```

#### See also

- [Noia_Line_Type](#noia_line_type)



## parse_noia_bible

[Show source in parse_bible.py:249](../parse_bible.py#L249)

Parses a single *.noia bible file

#### Arguments

- `path` *str* - The path of the noia file to read and parse

#### Returns

tuple[dict, dict, dict]: A tuple of dictionaries,
namely `metadata`, `listing`, `content`.
`metadata` details the summary details given as comments.
`listing` details the list of books in this bible and IDs.
`content` contains the content for each book in the file.

#### Signature

```python
def parse_noia_bible(path: str) -> tuple[dict, dict, dict]: ...
```