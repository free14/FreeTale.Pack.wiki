# Type

## INode
contain `SubNode` `Name` `Value` use for create **tree** for code
```
Node["subnode"]["moreSubnode"]
```
indexer
`string` will find first subnode `Name` match string
`int` will get subnode by index

## IDocument
implement INode
contains `Comment` `Version` for some format require document

## ILink
contains `From` `To` for some format require

## IAttribute
contains `Name` `Value` for name-value attribute

## Writeable
contains primative value that can read/write into/from string format



## Packer
Human readable string writer
`IndentString` to set string use for indent default is tab
`IgnoreWhitespace` Ignore Whitespace generate by packer

## Unpacker
Human readable string reader
if exception throw
see
`LineCount` `CollumCount` for current position in your string
# Note
Default value is `null` use carefully