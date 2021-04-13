# Code: [normalization.py](https://github.com/Ride2Rail/r2r-offer-utils/blob/main/r2r_offer_utils/normalization.py)

Python script ***"normalization.py"*** implements the following procedures:

# Procedure ***"zscore"***

```Python
def zscore(
# a dictionary containing values  of a determinant factor, values are identified by offer identifiers as keys
offers: Mapping, 
# binary value indicating whether resulting weights need to be flipped (i.e. substracted from 1)
flipped = False) -> Mapping:
``` 

## Description
The procedure implements calculation of the z-score weights for a determinant factor across all offers. To define mathematically how the values of the z-score are calculated, we introduce the following notation: 

* <img src="https://render.githubusercontent.com/render/math?math=N"> - number of offers with known values of a determinant factor belonging to a mobility request,
* <img src="https://render.githubusercontent.com/render/math?math=v_i"> - value of a determinant factor associated with offer <img src="https://render.githubusercontent.com/render/math?math=i = 1, \dots, N">,
* <img src="https://render.githubusercontent.com/render/math?math=\mu"> - mean of the <img src="https://render.githubusercontent.com/render/math?math=v_i"> values for <img src="https://render.githubusercontent.com/render/math?math=i = 1, \dots, N">,
* <img src="https://render.githubusercontent.com/render/math?math=\sigma"> - standard deviation of the <img src="https://render.githubusercontent.com/render/math?math=v_i"> values for <img src="https://render.githubusercontent.com/render/math?math=i = 1, \dots, N">.


If flipped = 0, the value of the z-score, <img src="https://render.githubusercontent.com/render/math?math=s^{\text{z-score}}_i">, for the determinant factor associated with the offer <img src="https://render.githubusercontent.com/render/math?math=i = 1, \dots, N"> is calculated following the formula <img src="https://render.githubusercontent.com/render/math?math=s^{\text{z-score}}_i = \frac{v_i - \mu}{\sigma}">, otherwise (i.e. if flipped = 1) <img src="https://render.githubusercontent.com/render/math?math=s^{\text{z-score}}_i = 1 - \frac{v_i - \mu}{\sigma}">.
 
# Procedure ***"minmaxscore"***

```Python
def minmaxscore(
# a dictionary containing values  of a determinant factor, values are identified by offer identifiers as keys
offers: Mapping, 
# binary value indicating whether resulting weights need to be flipped (i.e. subtracted from 1)
flipped = False) -> Mapping:
``` 
### Description
The procedure implements calculation of the minmax-score weights for a determinant factor across all offers. To define mathematically how the values of the minmax-score are calculated, we introduce the following notation: 

* <img src="https://render.githubusercontent.com/render/math?math=N"> - number of offers with known values of a determinant factor belonging to a mobility request,
* <img src="https://render.githubusercontent.com/render/math?math=v_i"> - value of a determinant factor associated with offer <img src="https://render.githubusercontent.com/render/math?math=i = 1, \dots, N">,
* <img src="https://render.githubusercontent.com/render/math?math=v^{min} = \min\limits_{i = 1, \dots, N}\{v_i\}"> - minimum value of a determinant factor,
* <img src="https://render.githubusercontent.com/render/math?math=v^{max} = \max\limits_{i = 1, \dots, N}\{v_i\}"> - maximum value of a determinant factor.

If flipped = 0, the value of the minmax-score, <img src="https://render.githubusercontent.com/render/math?math=s^{minmax}_i">, for the determinant factor associated with the offer <img src="https://render.githubusercontent.com/render/math?math=i = 1, \dots, N"> is calculated following the formula <img src="https://render.githubusercontent.com/render/math?math=s^{minmax}_i = \frac{v_i - v^{min}}{v^{max} - v^{min}}">, otherwise (i.e. if flipped = 1) <img src="https://render.githubusercontent.com/render/math?math=s^{minmax}_i = 1 - \frac{v_i - v^{min}}{v^{max} - v^{min}}">.


# Procedure ***"aggregate_a_quantity_over_triplegs"***

```Python
def aggregate_a_quantity_over_triplegs(
# array of trip leg identifiers to be aggregated
tripleg_ids,
# a dictionary containing weights identified by keys (trip leg key identifiers) that are used as weights in the aggregation. Typically, the duration of trip legs is used as a weight.
weights,
# a dictionary containing values of a determinant factor (identified by trip leg identifiers) to be aggregated
quantity)
``` 
### Description
The procedure implements aggregation of values of a determinant factor for an offer over trip legs belonging to the offer. To define mathematically how the values of the minmax-score are calculated, we introduce the following notation: 

* <img src="https://render.githubusercontent.com/render/math?math=M"> - number of trip legs with known values of a determinant factor belonging to an offer.
* <img src="https://render.githubusercontent.com/render/math?math=w_i"> - value of a weigth determining the importance of trip leg <img src="https://render.githubusercontent.com/render/math?math=i = 1, 'dots, M"> (typically, in calculations the duration of a trip leg is used as a weight),
* <img src="https://render.githubusercontent.com/render/math?math=q_i"> - value of a determinant factor associated with the trip leg <img src="https://render.githubusercontent.com/render/math?math=i = 1, 'dots, M">.


odetermining the importance of trip legs. Typically, in calculations the duration of a trip leg is used as a weight.


, determinant factor associated with offer <img src="https://render.githubusercontent.com/render/math?math=i = 1, \dots, N">,
* <img src="https://render.githubusercontent.com/render/math?math=v^{min} = \min\limits_{i = 1, \dots, N}\{v_i\}"> - minimum value of a determinant factor,
* <img src="https://render.githubusercontent.com/render/math?math=v^{max} = \max\limits_{i = 1, \dots, N}\{v_i\}"> - maximum value of a determinant factor.
