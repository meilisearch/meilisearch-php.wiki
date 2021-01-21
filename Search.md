⚠️ This page is a WIP so is not up-to-date! Please don't use it to develop your project with meilisearch-php.

## Usage

`search()` is a method of the `Index` class.

```php
public function search($query, array $searchParams = [], array $options = [])
```

#### Parameters:

`$query`: the query words.

`$searchParams` (optional): the [search parameters](https://docs.meilisearch.com/guides/advanced_guides/search_parameters.html) handled by MeiliSearch.

`$options` (optional): options you can pass during the search. There are described in the [options section](#options).

#### Return:
The `search()` method returns a [`SearchResult` instance](https://github.com/meilisearch/meilisearch-php/blob/master/src/Search/SearchResult.php).

💡 If you don't want the `search` method to return a class instance, use the `rawSearch()` method or set `raw` to `true` in the `$options` parameter. No instance class will be created during the process which might improve the performances in some situations.

👍 All the accessible methods from this instance are described in [this section](#accessible-methods-from-the-searchresult-instance).

## Search Parameters

All the supported parameters are described in the [search parameters](https://docs.meilisearch.com/guides/advanced_guides/search_parameters.html) section of the documentation.

You will be able to filter, use facets, restrict the fields to retrieve...

### Filters Examples

With `filters`, both single and double quotes are supported.

```php
// Enclosing with double quotes
$index->search('prince', $searchParams = ['filters' => "title = 'Le Petit Prince' OR author = 'J. R. R. Tolkien'"]);

// Enclosing with single quotes
$index->search('hobbit', $searchParams = ['filters' => 'title = "The Hitchhiker\'s Guide to the Galaxy" OR author = "J. R. R. Tolkien"']);
```

## Options

Here are the different options you can pass in the `$options` parameter.

### `removeZeroFacets` 

Default: `false`

Remove the `facetsDistribution` values that are equal to zero returned by MeiliSearch.

_More about the [Faceted Search](https://docs.meilisearch.com/guides/advanced_guides/faceted_search.html)._

```php
$index->search(
    'prince',
    $searchParams = ['facetsDistribution' => ['genre']],
    $options = [removeZeroFacets => true]
);

// With removeZeroFacets = false
// "facetsDistribution": {
//   "genre": {
//     "horror: 443,
//     "thriller": 200,
//     "comedy": 0
//   }
// }

// With removeZeroFacets = true
// "facetsDistribution": {
//   "genre": {
//     "horror: 443,
//     "thriller": 200,
//   }
// }
```

### `transformFacetsDistribution`

The callback that will be applied to the `facetsDistribution` array returned by MeiliSearch.

```php
$facetsToUpperFunc = function (array $facets) {
    $changeOneFacet = function (array $facet) {
        $result = [];
        foreach ($facet as $k => $v) {
            $result[strtoupper($k)] = $v;
        }
        return $result;
    };
    return array_map($changeOneFacet, $facets);
};

$response = $this->index->search(
    'prince',
    ['facetsDistribution' => ['genre']],
    ['transformFacetsDistribution' => $facetsToUpperFunc]
);
```

### `transformHits`

The callback that will be applied to the `hits` array returned by MeiliSearch.

```php
// Before PHP 7.4
function titlesToUpperCase(array $hits) {
    return array_map($hits, function (array $hit) {
        $hit['title'] = strtoupper($hit['title']);
            return $hit;
    });
}

// PHP 7.4 and later
function titlesToUpperCase(array $hits) {
    return array_map($hits, function (array $hit) {
        return [
            ...$hit,
            title: strtoupper($hit['title']
        ]
    });
}

$index->search('prince', $searchParams = [], $options = ['transformHits' => 'titlesToUpperCase'])
```

### `raw`

Default: `false`

The `search()` will return the raw information returned by the MeiliSearch server in an `Array`. No class instance will be created.

```php
$index->search('prince', $searchParams = [], $options = [raw => true]);
```

⚠️ Because no class instance is created if you use this option, it means the other options passed as parameter will not be applied.<br>
If you only want to get an `Array` with your transformed `hits` and `facetsDistribution`, please use `toArray` instead:

```php
$index->search(
    'prince',
    $searchParams = ['facetsDistribution' => ['genre']],
    $options = [removeZeroFacets => true]
)->toArray();
```

### More Option Examples

- Oder your `facetsDistribution` by alphanumerical order:

```php
$facetsToUpperFunc = function (array $facets) {
    $sortOneFacet = function (array $facet) {
        ksort($facet);
        return $facet;
    };
    return array_map($sortOneFacet, $facets);
};

$response = $this->index->search(
    'prince,
    ['facetsDistribution' => ['genre']],
    ['transformFacetsDistribution' => $facetsToUpperFunc]
);
```

- To remove some specifics hits in the results:

```php
$removeLePetitPrince = function (array $hits) {
    return array_filter(
        $hits,
        function (array $hit) { 'Le Petit Prince' !== $hit['title']; }
    );
};

$response = $index->search('prince', $searchParams = [], $options = ['transformHits' => $removeLePetitPrince]);
```

## Accessible methods from the `SearchResult` instance

- All the getter to get the MeiliSearch fields returned by MeiliSearch

```php
$searchResult = $index->search('prince', ['facetsDistribution' => ['genre']]);
$hits = $searchResult->getHits();
$facetsDistribution = $searchResult->getFacetsDistribution();
$offset = $searchResult->getOffset();
```

- `getHitsCount()` or `count()`: the length of the `hits` field.

```php
$hitsCount = $searchResult->getHitsCount();
$hitsCount = $searchResult->count();
```

- `getRaw()`: the raw response returned by MeiliSearch before applying any change.

```php
$response = $searchResult->getRaw();
```

- `toJson()`: convert to JSON.

```php
$jsonResponse $searchResult->toJson();
```

- `toArray()`: return the information of the class instance as an `Array`.

```php
$searchResultArray = $searchResult->toArray();
```

- The `$options` can also be used as method: `removeZeroFacets()`, `transformFacetsDistribution()`, and `transformHits()`.

```php
$searchResult->removeZeroFacets();
$searchResult->transformFacetsDistribution($callable);
$searchResult->transformHits($callable);
```