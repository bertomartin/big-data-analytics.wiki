Todo:
* write down features
* describe steps for data retrieval
* describe steps taken for data cleansing and munging (selecting quarterly data)
* describe steps for feature engineering (for each feature stated above)

### features
some of these may be hard to calculate, those we leave out.
* 50dma > 200dma at end of quarter (1 or 0)
* 20dma > 50dma at end of quarter
* price > 50dma at end of quarter
* price > 200dma at end of quarter
* number of days 50dma > 200dma for entire quarter
* number of days price > 200dma
* number of days price > 50dma
* number of up days
* number of days volume increased from prior day
* number of up days with volume increase

to start we can calculate the 50, 20 and 200 dmas and add to the data frame. then we can simple compare values for
the end of quarters. we can calculate other indicators such as force index, roc(http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:rate_of_change_roc_and_momentum), obv(http://stockcharts.com/school/doku.php?st=obv&id=chart_school:technical_indicators:on_balance_volume_obv) and ema and add them to the 
data frame. We can try coming up with some indicators based on these.