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

# Note
Default value is `null` use carefully