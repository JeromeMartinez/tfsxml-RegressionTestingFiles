JSON test files of tfsjson (tfsxml repository)
==============================================

All the files in this directory were written for this test suite (synthetic
content, values are invented), they contain no third-party content.
They are dedicated to the public domain (CC0 1.0).

Each NAME.json file has its expected trace in NAME.json.txt.
Simdjson.txt has one line per file, with a hash of all the results of the
simdjson compatibility layer.
Files must not be modified by tools changing line endings (see .gitattributes).

Directories:
- Basic: objects, arrays, strings, numbers, literals, root values
- Depth: many levels
- Escape: escape sequences in names and values
- Formats: synthetic files similar to real formats
- Malformed: truncated or incorrect content
- Prolog: BOM, content before and after the root value
- Stream: content for testing data provided in chunks
- Unicode: non ASCII names and values
- Whitespace: whitespaces at various places

See Source/Doc/RegressionTest.md of tfsxml for the trace format and the protocol.
