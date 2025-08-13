Scraper provides various interfaces to scrape, trace, and parse data from the internet.

> 💡 Before using this package, consider the website's terms of use, robots.txt, and similar other structures for scraping the data.

> ⛁ To help mitigate the issue of hitting rate-limit imposed by the website where content is being scraped, the [Scrapable] interface provides caching methods to store and retrieve the scraped content.

> 👉 Either way, it is highly recommended to cache scraped data to prevent frequent visit to source URI.

## Installation

Install library using composer command:

```sh
$ composer require thewebsolver/scraper
```

## Structure

### Interfaces

Besides [Scrapable] interface, this library also provides interfaces to trace and infer data based on DOM Node or simply from string. One of them is [Table Tracer] which traces a Table structure and infers data from its child structures.

To support maximum interoperability, this library is created following Interface Segregation principle where developer is free to create concretes how they want.

### Attributes

To scrape data from URL, concrete class must use [ScrapeFrom] attribute to define the source URL and cache filename (with extension, **_.html_** is recommended).

For tracing content that supports a collection of dataset such as Table Columns (**_\<td\>_**), List (**\<li\>**), etc., [CollectUsing] attribute may be used to provide indices for mapping as index keys of collected dataset.

### Transformers

When tracing data, transformers may be used to transform the scraped data currently being traced. Transformer is scope-aware. Meaning, it can only be used within the object scope where a certain behavior is needed.

> For eg: if a table is being traced, a concrete may implement [Table Tracer], [Accented Indexable Item], and [Validatable] interfaces to validate traced dataset by using [Item Validator Proxy] to transform as well as validate those traced table columns.

Transformers are grouped following below design patterns (and exist in their respective directories):

- **_Decorator_**: Accepts base transformer to attach additional behavior
- **_Proxy_**: Uses one or more transformers to handle complex transformation on its own

[Scrapable]: ../blob/main/Src/Interfaces/Scrapable.php
[Table Tracer]: ../blob/main/Src/Interfaces/TableTracer.php
[Accented Indexable Item]: ../blob/main/Src/Interfaces/AccentedIndexableItem.php
[Validatable]: ../blob/main/Src/Interfaces/Validatable.php
[CollectUsing]: ../blob/main/Src/Attributes/CollectUsing.php
[ScrapeFrom]: ../blob/main/Src/Attributes/ScrapeFrom.php
[Item Validator Proxy]: ../blob/main/Src/Proxy/ItemValidatorProxy.php
