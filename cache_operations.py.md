# [cache_operations.py](https://github.com/Ride2Rail/r2r-offer-utils/blob/main/r2r_offer_utils/cache_operations.py)

Python script ***"cache_operations.py"*** implements the following procedures:

```Python
def extract_data_from_cache(
        # cache identifier
        pa_cache,
        # request id for which the data should be extracted from cache
        pa_request_id,
        # list of attributes at the offer level that should be extracted from the cache
        pa_offer_level_items,
        # list of attributes at the tripleg level that should be extracted from the cache
        pa_tripleg_level_items)
``` 

### Description
A simple procedure to extract data from the cache. The procedure is applicable inside a feature collector to extract values of a selected determinant factor (attributes) at the offer and at the tripleg level.

### Outputs
* ***output_offer_level_items*** - dictionary containing values of requested attributed at the offer level. It contains a list of offer identifiers named "offer_ids" and dictionaries containing values of requested attributes identified by offer id
* ***output_tripleg_level_items*** - dictionary containing values of requested attributed at the tripledlevel. For each offer id it contains a list of tripleg identifiers named "triplegs" and dictionaries containing values of requested attributes identified by composite keys

