# Code: [cache_operations.py](https://github.com/Ride2Rail/r2r-offer-utils/blob/main/r2r_offer_utils/cache_operations.py)

Python script ***"cache_operations.py"*** implements the following procedures:

# Procedure ***"extract_data_from_cache"***

```Python
def extract_data_from_cache(
        # cache identifier
        pa_cache,
        # request id for which the data should be extracted from cache
        pa_request_id,
        # list of attributes at the offer level that should be extracted from the cache
        pa_offer_level_items,
        # list of attributes at the trip leg level that should be extracted from the cache
        pa_tripleg_level_items)
``` 

### Description
A procedure to extract data from the cache. The procedure is applicable inside a feature collector to extract values of selected determinant factors (attributes) at the offer and at the trip leg level.

### Outputs
* ***output_offer_level_items*** - dictionary containing values of requested attributed at the offer level. It contains a list of offer identifiers named "offer_ids" and dictionaries containing values of requested attributes identified by offer id
* ***output_tripleg_level_items*** - dictionary containing values of requested attributed at the trip leg level. For each offer id, it contains a list of trip leg identifiers named "triplegs" and dictionaries containing values of requested attributes identified by composite keys

# Procedure ***"read_data_from_cache_wrapper"***

```Python
def read_data_from_cache_wrapper(
        # cache identifier
        pa_cache,
        # request id for which the data should be extracted from cache
        pa_request_id,
        # list of attributes at the offer level that should be extracted from the cache
        pa_offer_level_items,
        # list of attributes at the trip leg level that should be extracted from the cache
        pa_tripleg_level_items)
``` 
### Description
Wrapper procedure for reading operation from cache used by feature collectors. Wrapper ensures repeated reading attempts when reading from cache is failing. After a certain number of unsuccessful attempts, an error is raised.

### Outputs
* ***output_offer_level_items*** - dictionary containing values of requested attributed at the offer level. It contains a list of offer identifiers named "offer_ids" and dictionaries containing values of requested attributes identified by offer id
* ***output_tripleg_level_items*** - dictionary containing values of requested attributed at the trip leg level. For each offer id it contains a list of trip leg identifiers named "triplegs" and dictionaries containing values of requested attributes identified by composite keys


# Procedure ***"store_simple_data_to_cache"***

```Python
def store_simple_data_to_cache(
    # cache identifier
    pa_cache,
    # request id for which the data should be stored to cache
    pa_request_id,
    # dictionary containing data indexed by offer ids that are supposed to be stored to cache
    pa_data,
    # subkey (final part of the composite key) that is added to request_id and offer_id
    # under which the data is stored in the cache
    pa_sub_key)
``` 
### Description
A procedure to store data to the cache.

### Outputs

The procedure returns value ***1*** if the writing was successful.

# Procedure ***"store_simple_data_to_cache_wrapper"***

```Python
def store_simple_data_to_cache_wrapper(
        # cache identifier
        pa_cache,
        # request id for which the data should be stored to cache
        pa_request_id,
        # dictionary containing data indexed by offer ids that are supposed to be stored to cache
        pa_data,
        # subkey (final part of the composite key) that is added to request_id and offer_id
        # under which the data is stored in cache
        pa_sub_key)
``` 

### Description

Wrapper procedure for writing operation to cache used by feature collectors. Wrapper ensures repeated writing attempts when writing to cache is failing. After a certain number of unsuccessful attempts, an error is raised.

### Outputs

The procedure returns value ***1*** if the writing was successful.