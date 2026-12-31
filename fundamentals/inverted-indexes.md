# Inverted Indexes

## What is an inverted index?

An inverted index is a data structure that maps terms to the documents containing those terms. It is commonly used in full-text search engines such as Elasticsearch and OpenSearch.

Without an inverted index, we may need to scan every document to find one containing a particular word.

## How it works

Suppose we have three documents:

```text
1: New York Jazz Festival
2: New York Rock Concert
3: Boston Jazz Concert
```

We tokenize the documents into individual words and normalize them (for example, converting them to lowercase). We then create an index mapping each term to a list of document IDs, called a posting list.

| Term | Posting list |
| --- | --- |
| new | 1, 2 |
| york | 1, 2 |
| jazz | 1, 3 |
| festival | 1 |
| rock | 2 |
| concert | 2, 3 |
| boston | 3 |

```mermaid
flowchart LR
    J[jazz] --> D1[Document 1]
    J --> D3[Document 3]
    C[concert] --> D2[Document 2]
    C --> D3
```

## Searching

To find documents containing both "jazz" and "concert", we intersect their posting lists.

```python
jazz = {1, 3}
concert = {2, 3}

results = jazz & concert  # {3}
```

In practice, posting lists are typically sorted and can be intersected efficiently. We only need to process the relevant lists instead of scanning all documents.

For phrase searches, the index can also store the position of each term in a document, allowing us to check whether words appear next to one another.

## Ranking

Search engines generally rank matches rather than returning them in arbitrary order.

BM25 is a common ranking algorithm. It considers how frequently a term occurs in a document, how rare the term is across all documents, and how long the document is.

## Trade-offs

- Fast full-text searches at the cost of additional storage.
- Inserts, updates, and deletes require updating the index.
- Very common terms can still have large posting lists.
- An inverted index does not automatically support arbitrary substring searches; tokenization and indexing choices matter.

## Example

In the [Ticketmaster design](../designs/ticketmaster.md), Elasticsearch indexes event names, descriptions, performer names, and venue information. This is more efficient than scanning the events table for every text search. The index can also be combined with filters for location, event type, and date.
