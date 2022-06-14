# Results

The following results are gathered by our performance-evaluation.py script, and are obtained using both protocols for data communication, an dby varying sample frequencies and number of packets involved in the performance evaluation.

## MQTT performance evaluation

| **SAMPLE_FREQUENCY** | **PACKETS NUM.** | **PDR** | **AVG DELAY** |
|:--------------------:|:----------------:|:-------:|:-------------:|
| 60 s                 | 10               | 100%    | 12.00 ms      |
| 30 s                 | 50               | 100%    | 10.00 ms      |
| 15 s                 | 100              | 100%    | 10.00 ms      |

## CoAP performance evaluation

| **SAMPLE_FREQUENCY** | **PACKETS NUM.** | **PDR** | **AVG DELAY** |
|:--------------------:|:----------------:|:-------:|:-------------:|
| 60 s                 | 10               | 100%    | 7.00 ms       |
| 30 s                 | 50               | 98%     | 9.00 ms       |
| 15 s                 | 100              | 100%    | 9.00 ms       |

## Prophet Mean Squared Error

The test has been performed on a dataset spanning from 2022-06-12 10:20:00 to 2022-06-12 23:00:00.000. The initial setting of the cross validation function of the prophet diagnostic is set to 4 hours, so data spanning from 2022-06-12 10:20:00 to 2022-06-12 14:20:00 are only used as training data and are not subject of evaluation. The chosen horizon is of 60 minutes.

From the obtained results it is clear that the forecasting is more accurate the more the forecasted data is near the initial training data. This is good for our application as, per default, the forecasted data is just one minute away from the actual data, and a good forecasting performance can be achieved and this is also mirrored in the forecasted data from our dashboards.

| HORIZON         | MSE                 |
|:---------------:|:-------------------:|
| 0 days 00:04:41 | 0.15184785549279994 |
| 0 days 00:04:51 | 0.1514308917051325  |
| 0 days 00:05:01 | 0.1716251293273928  |
| 0 days 00:05:11 | 0.16793966894276321 |
| ...             | ....                |
| 0 days 00:15:00 | 0.23484172227590333 |
| 0 days 00:16:00 | 0.25394008169748766 |
| 0 days 00:17:00 | 0.2811735223711975  |
| 0 days 00:18:00 | 0.29804726093233475 |
| ...             | ...                 |
| 0 days 00:35:00 | 0.5689014768971715  |
| 0 days 00:36:00 | 0.6141606520261431  |
| 0 days 00:37:00 | 0.664021128781608   |
| 0 days 00:38:00 | 0.7148044029436148  |
| ...             | ...                 |
| 0 days 00:57:00 |                     |
| 0 days 00:58:00 | 1.1629530917478526  |
| 0 days 00:59:00 | 1.169953890608764   |
| 0 days 01:00:00 | 1.1720441958272463  |