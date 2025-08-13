# How data is stored and accessed from disk

Manticore Search is designed to handle datasets that exceed available memory while still delivering fast search responses. It achieves this through a combination of disk-based storage layouts and efficient access modes.

## Real-time and plain table structure

A [real-time table](Creating_a_table/Local_tables/Real-time_table.md) combines a memory-resident **RAM chunk** for incoming data with one or more on-disk **disk chunks** structured like [plain tables](Creating_a_table/Local_tables/Plain_table.md). When the RAM chunk reaches the configured limit, it is written to disk and becomes another chunk in the table.

Plain tables—and disk chunks—store data across a set of files, each dedicated to a specific role such as attribute values, document lists, word lists, and kill lists. See the [plain table files structure](Creating_a_table/Local_tables/Plain_table.md#Plain-table-files-structure) for a full list.

## Access modes

Manticore supports two access modes for table files:

* **seek+read** uses `pread` with internal buffers for document and hit lists.
* **mmap** maps files into memory and relies on the operating system's page cache. Variants like `mmap_preread` warm up the cache, and `mlock` pins files in RAM to avoid swapping. Access modes are configured through settings such as `access_plain_attrs`, `access_blob_attrs`, `access_doclists`, `access_hitlists`, and `access_dict`.

By default, attributes and dictionaries are memory-mapped while doclists and hitlists are read from disk. This lets the OS keep frequently accessed pages in memory, avoiding the need to load the entire dataset.

## Row-wise and columnar attribute storage

Attributes can be stored in either row-wise or columnar format. Row-wise storage keeps all attributes of a document together and provides very low access latency, but generally requires all attribute data to reside in memory for good performance. Columnar storage keeps each attribute independently, compresses data into blocks, and can skip irrelevant blocks during queries, enabling large datasets to reside primarily on disk with a much smaller memory footprint.

## Serving large datasets efficiently

These design choices allow Manticore to manage far more data than fits in RAM:

* Recent data is kept in the RAM chunk while older data lives in disk chunks.
* Memory mapping and the OS page cache keep only hot portions of attribute and dictionary files in memory.
* Columnar storage compresses attributes and loads only the blocks needed for a query.
* Doclists and hitlists are read from disk on demand, so only relevant portions are brought into memory.

Together, this architecture lets Manticore serve large indexes quickly without requiring the full dataset to be loaded into memory.

<!-- proofread -->
