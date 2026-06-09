# Dictionary module
The Dictionary module is an implementation of a collection of key-value pairs based on a linked list. It provides a set of functions for creating, adding, deleting, and searching entries in the dictionary, as well as various methods for iterating, filtering, sorting, and transforming data.

## Creating and deleting a dictionary
- `create_dictionary` — creating a new empty dictionary.  
`create_dictionary_with_metadata` — creating a new empty dictionary with metadata.
- `delete_dictionary` — deletes the dictionary and all its entries.

## Adding and updating entries
- `add_record_to_dictionary` — adding a new entry to the dictionary by key.  
`add_record_to_dictionary_by_index` — adding a new entry to the dictionary by index.
- `emplace_record_to_dictionary` — insert a new entry at the beginning of the dictionary.
- There also `..._with_metadata` versions of specified functions.
- `update_record_in_dictionary` — updating the record value by key.  
`update_record_in_dictionary_by_index` — updating the record value by index.

## Deleting entries
- `remove_record_from_dictionary` — deleting an entry from the dictionary by key.  
`remove_record_from_dictionary_by_index` — deleting an entry by index.

## Searching and getting values
- `contains_value_in_dictionary` — checking for the presence of value in the dictionary.
- `get_value_from_dictionary`, `get_head_value_from_dictionary`, `get_tail_value_from_dictionary`, `get_next_value_from_dictionary` and `get_prev_value_from_dictionary` — getting the record value according to various criteria.

## Getting keys and records
- `contains_key_in_dictionary` - checking for the presence of key in the dictionary.
- `get_head_key_from_dictionary`, `get_tail_key_from_dictionary`, `get_next_key_from_dictionary` and `get_prev_key_from_dictionary` — getting the record key according to various criteria.
- `get_record_from_dictionary` and `get_record_from_dictionary_by_value` — getting the first record by the specified key or value.  
`get_records_from_dictionary` and `get_records_from_dictionary_by_value` — search for all records by key or value.
- `get_head_record_from_dictionary`, `get_tail_record_from_dictionary` — getting the record key according to various criteria.
- `get_record_from_dictionary_by_index` — getting the record by index.
- `get_index_from_dictionary_by_key` — getting the index of the record by the specified key.
- `get_index_from_dictionary_by_ref_record` — getting the index of the record by the specified record address.

## Iteration and data processing
- `iterate_over_dictionary`, `iterate_over_dictionary_keys`, `iterate_over_dictionary_values`, `iterate_over_dictionary_records` — functions for iterating over records, keys, values or all dictionary data using custom callbacks.
- `map_dictionary`, `filter_dictionary`, `reduce_dictionary`, `sort_dictionary` are methods for converting, filtering, convolving, and sorting dictionary data, respectively.
- There also `..._with_args` versions of specified functions.


# Bitset module
The Bitset module is an implementation of a fixed-size set of bits. It provides functions for initializing and releasing a bitset, reading and modifying individual bits, modifying ranges of bits, and searching for the first/last free or busy bit.

## Initializing and releasing
- `init_bitset` — initializes the bitset with the specified capacity.
- `release_bitset` — releases the bitset.

## Bitset operations
- `get_bit` — gets bit value.
- `set_bit`, `reset_bit` and `invert_bit` — sets bit to 1, 0 or inverts it.
- `clear_bitset`, `fill_bitset`, `invert_bitset` — sets ranges of bits to 0, 1 or inverts them.
- `get_first_free_bit` and `get_last_free_bit` — search for the first/last unset bit.
- `get_first_busy_bit` and `get_last_busy_bit` — search for the first/last set bit.


# Container module
The Container module provides shared containers for global access to application services.

## Service lifetimes
Each service is registered with one of three lifetimes:
- `singleton` — a single shared instance per container, created lazily on the first request and reused afterwards.
- `transient` — a new instance is created on every request (the number of retained instances is bounded by `set_max_transient_service_count`).
- `glblvalue` — a stored global value that is returned as-is.

## Configure module
- `set_max_service_count` — limit of services.
- `set_max_transient_service_count` — limit of instances for transient service.

## Initializing and releasing the container
- `init_container` — creating a new container.
- `release_container`, `release_container_by_name` and `release_all_containers` — freeing the resources of the container and all its services.
- `get_container` — get container with specified name.  
`get_all_containers` — get all containers.

## Adding singletons, transitive objects, and other types of services
- `add_glblvalue_to_container`, `add_singleton_to_container`, `add_transient_to_container` or `add_service_to_container` (for any type of service) — are corresponding functions to add different types of services.
- There also `..._global_...` (ex. `add_service_to_global_container`) versions for specified functions.
- There also `..._by_name` (ex. `add_service_to_container_by_name`) versions for specified functions.

## Getting services from a container
- `get_service_from_global_container`, `get_service_from_container` and `get_service_from_container_by_name` — get specified service.
- `get_service_from_container_with_args` — get specified service by applying arguments for initial callback function.

Service resolution is thread-safe. Each container is guarded by a recursive mutex, so a singleton's initial callback may resolve its own dependencies by calling `get_service_from_container` again on the same thread without dead-locking on the already-held lock.


# Event module
The Events module provides a common event system for managing subscriptions and event notifications in context. It includes functions for global subscriptions and notifications, as well as for subscriptions and notifications in a specific context. The module allows you to pass arguments to callback functions when subscribing to events and contains functions for preparing event names.

## Get contexts/events/subscriptions
- `get_context_list` — list of contexts.
- `get_context_events` — events for the specified context.
- `get_context_event_subscribers` — subscribers to the specified event in the specified context.

## Subscribe/unsubscribe
- `subscribe` — subscribing to an event in a specific context using the specified callback function.  
`global_subscribe` — global subscription to an event using the specified callback function.
- There also `..._with_args` versions of specified functions to capture arguments.
- `unsubscribe` — unsubscribes an event in the specified context.  
`global_unsubscribe` — canceling the global subscription to the event.
- `unsubscribe_from_event` — unsubscribes from all subscribers to a specific event in this context.
- `unsubscribe_from_context` — unsubscribe from all subscriptions in this context.

## Send notification/Misc
- `notify` — notifies all subscribers of the specified event in the specified context by passing them the specified arguments.  
`global_notify` — notifies all subscribers of the specified event in the global context by passing them the specified arguments.
- `prepare_event_name` — generates the event name from the passed parameters.


# Threadpool module
The threadpool module is an implementation of a shared thread pool. It allows you to create and manage threads to perform tasks in parallel. The module provides functions for creating new tasks, running them in a thread from a pool, waiting for a task to complete, and managing task completion. You can also configure the pool size and set the behavior when completing tasks: automatically releasing resources after completion or manually managing the release.

## Configure module
- `set_threadpool_size` — size of thread pool (use before `init_thread_pool`).
- `set_internal_task_counter_limit` — max count of parallel tasks (use before `init_thread_pool`).
- `set_task_waiting_timeout` — max time for waiting an idle of task.

## Initializing and releasing
- `init_thread_pool` — initializes the thread pool.
- `destroy_thread_pool` — Destroys the thread pool.

## Control task lifecycle
- `make_task` — creates a new task.
- `run_task` — starts a task in a thread from the pool.
- `run_task_with_args` — starts a task in a thread from the pool by providing special arguments.
- `start_task` — a combination of `make_task` and `run_task` functions.
- `await_task` — waits for the task to complete and returns the result.
- `cancel_task` — interrupts task processing.

## Configure task
- `on_complete` — adds a callback function that will be called upon completion of the task.
- `on_final` — adds a callback function that will be called immediately after the task is completed. It is preferable to free up resources.
- `as_immediate` — specify the task should be completed immediately after completion.
- `as_manual` — specify the task resources should be released manually.

