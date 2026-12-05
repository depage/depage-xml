# depage-xml

**A DOM document with the things `DOMDocument` cannot do.**

depage-xml extends `DOMDocument` with the serialisation, conversion and
attribute helpers that every project ends up writing itself. It is the XML
layer of [depage-cms](https://www.depagecms.net) and of
[depage-xmldb](https://github.com/depage/depage-xmldb), and it has no
dependency beyond the `dom` extension.

## Features

- **Serializable.** A `DOMDocument` cannot be serialised, cached or put into a
  session, because its internals are not public. `Document` implements
  `__serialize()` and `__unserialize()` over the XML string, so a document can
  be cached like any other object.
- **From a plain `DOMDocument`.** `fromDomDocument()` converts a document that
  was created elsewhere, without copying the tree by hand.
- **Attribute renaming.** `replaceAttributeNames()` renames an attribute of a
  node and of everything below it, which `DOMDocument` has no method for. It
  handles namespaced attributes as well.
- **Document and node in one call.** `getDocAndNode()` returns the document a
  node belongs to together with the node itself, which saves a walk up the
  tree.
- **Defaults.** A new document is `1.0` encoded in `UTF-8`, and knows its own
  content type and charset.

## Requirements

- **PHP >= 8.0** with the `dom` extension

## Installation

```sh
composer require depage/xml
```

## Usage

A document is a `DOMDocument`, so everything that works with one works with
this:

```php
use Depage\Xml\Document;

$doc = new Document();
$doc->loadXML('<pages><page name="home"/></pages>');

echo $doc->saveXML();
```

Because it serialises, it can be cached:

```php
$cache = ...;
$cache->set('page', $doc);

// and read back as a Document, not as a string
$doc = $cache->get('page');
```

Converting a document that came from somewhere else:

```php
$dom = new \DOMDocument();
$dom->loadXML($xmlFromAnywhere);

$doc = Document::fromDomDocument($dom);
```

Renaming an attribute:

```php
// a plain attribute of a node and everything below it
Document::replaceAttributeNames($node, 'href', 'link');

// a namespaced attribute, given as namespace and qualified name
Document::replaceAttributeNames($node, [
    'http://www.depagecms.net/ns/page', 'pg:name',
], [
    'http://www.depagecms.net/ns/page', 'pg:title',
]);
```

The document and the node a node belongs to:

```php
[$document, $node] = Document::getDocAndNode($someNode);
```

## Development

```sh
make test       # run the PHPUnit test suite
make cs         # check the code style
make compat     # check the PHP version compatibility
make doc        # generate the API documentation
```

## License (dual)

- GPL-2.0: <https://www.gnu.org/licenses/gpl-2.0.html>
- MIT: <https://opensource.org/licenses/MIT>