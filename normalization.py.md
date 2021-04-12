# Code: [normalization.py](https://github.com/Ride2Rail/r2r-offer-utils/blob/main/r2r_offer_utils/normalization.py)

Python script ***"normalization.py"*** implements the following procedures:

# Procedure ***"zscore"***

```Python
def zscore(
# dictionary containing values  of a determinant factor, values are identified by offer identifiers as keys
offers: Mapping, 
# binary value indicating whether resulting weights need to be flipped (i.e. substracted from 1)
flipped = False) -> Mapping:
``` 

### Description
A procedure implementing calculation of the z-score weights for a determinant factor across all offers.

# Procedure ***"minmaxscore"***

```Python
def minmaxscore(
# dictionary containing values  of a determinant factor, values are identified by offer identifiers as keys
offers: Mapping, 
# binary value indicating whether resulting weights need to be flipped (i.e. subtracted from 1)
flipped = False) -> Mapping:
``` 
### Description
A procedure implementing calculation of the minmax-score weights for a determinant factor across all offers

# Procedure ***"aggregate_a_quantity_over_triplegs"***

```Python
def aggregate_a_quantity_over_triplegs(
        tripleg_ids,
        weights,
        quantity)
``` 
### Description
A procedure implementing aggregation of values of a determinant factor for an offer over trip legs belonging to the offer
