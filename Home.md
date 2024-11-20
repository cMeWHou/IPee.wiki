# Dictionary module
The Dictionary module is an implementation of a collection of key-value pairs based on a linked list. It provides a set of functions for creating, adding, deleting, and searching entries in the dictionary, as well as various methods for iterating, filtering, sorting, and transforming data.

## Creating and deleting a dictionary:
`create_dictionary` — creating a new empty dictionary.`delete_dictionary` — deletes the dictionary and all its entries.

## Adding and updating entries:
add_record_to_dictionary — adding a new entry to the dictionary by key.
emplace_record_to_dictionary — insert a new entry at the beginning of the dictionary by key.
update_record_in_dictionary — updating the record value by key or index.

## Deleting entries:
remove_record_from_dictionary — deleting an entry from the dictionary by key and returning its value.
remove_record_from_dictionary_by_index — deleting an entry by index with a value return.

## Searching and getting values:
contains__key_in_dictionary, contains_value_in_dictionary — checking for the presence of a key or value in the dictionary.
get_value_from_dictionary, get_head_value_from_dictionary, get_tail_value_from_dictionary,
get_next_value_from_dictionary, get_prev_value_from_dictionary
 — getting the record value according to various criteria.

## Getting keys and records:
get_record_from_dictionary — getting the first record by the specified key.
get_records_from_dictionary_by_key, get_records_from_dictionary_by_value — search for all records by key or value.
get_index_from_dictionary_by_key — returns the index of the record by the specified key.

## Iteration and data processing:
iterate_over_dictionary, iterate_over_dictionary_keys, iterate_over_dictionary_values,
iterate_over_dictionary_records — functions for iterating over records, keys, values or all dictionary data using custom callbacks.
map_dictionary, filter_dictionary, reduce_dictionary, sort_dictionary are methods for converting, filtering, convolving, and sorting dictionary data, respectively.