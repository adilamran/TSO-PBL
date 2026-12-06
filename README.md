# TSO-PBL

 


FAKULTI TEKNOLOGI KEJURUTERAAN ELEKTRIK DAN ELEKTRONIK



Report
Technology System Optimization II

BVI3114
Forcasting Reseach




NAME	ID MATRIC

MUHAMAD HAIKAL HAKIM AZHARI	VC24044

ADIL AZFAR BIN AMRAN	VC24018
 
1.0	Introduction

Forecasting is a statistical process used to estimate future values based on historical observations and patterns. In Internet of Things (IoT) applications, forecasting extends conventional monitoring by enabling users to anticipate changes in environmental conditions and make informed decisions.

The IoT Sensor Data Forecasting System uses an ESP32 microcontroller and a DHT11 sensor to collect temperature and humidity readings. The readings are transmitted through Wi-Fi and stored in Google Sheets. Google Apps Script processes the historical data and generates predictions for the next 24 hours at one-hour intervals. Google Looker Studio displays historical measurements, predicted values and prediction bounds.

1.1	Research Objectives
The research aims to investigate suitable forecasting techniques, understand their mathematical principles, identify their strengths and limitations, and evaluate their suitability for temperature and humidity data. The selected technique must also be feasible to implement in Google Apps Script.

1.2	Forecasting Techniques
Technique	Basic principle
Simple Moving Average (SMA)	Averages recent observations equally.
Exponential Moving Average (EMA)	Assigns greater weight to recent observations.
Linear Regression	Estimates future values using a fitted trend line.
Exponential Smoothing	Updates estimated levels and, in extended forms, trends.
Holt-Winters Method	Models level, trend and seasonal patterns.


1.3	Application to the Project
The forecasting process involves data validation, cleaning, hourly aggregation, model fitting and future prediction. Linear Regression is selected because it provides an interpretable estimate of the direction of sensor trends and can be implemented efficiently in Google Apps Script. Its accuracy must be evaluated against actual future measurements; a fitted trend alone does not establish predictive accuracy.

Reference: Hyndman, R. J., & Athanasopoulos, G. (2021). Forecasting: Principles and Practice (3rd ed.). https://otexts.com/fpp3/
 
2.0	Simple Moving Average (SMA)

2.1	Basic Principle
Simple Moving Average (SMA) estimates the next observation by calculating the arithmetic mean of a fixed number of recent values. Each observation within the selected window has equal weight. As new readings arrive, the oldest observation is removed and the average is recalculated. This helps reduce short-term fluctuations and sensor noise (NIST, n.d.).

SMA◻ = (x◻ + x◻₋₁ + … + x◻₋□₊₁) / n

Where x represents the observed sensor value, t is the current time index, and n is the number of observations in the moving average window.

2.2	Example Calculation
Assume six illustrative hourly temperature readings of 28, 29, 30, 31, 32 and 33°C from 8:00 AM to 1:00 PM. Using the latest five observations, the forecast for 2:00 PM is:

SMA = (29 + 30 + 31 + 32 + 33) / 5 = 31.00°C

The predicted temperature is lower than the latest reading because earlier observations contribute equally to the average.

2.3	Strengths and Limitations
Strengths	Limitations
Simple calculation and easy Apps Script implementation.	May respond slowly to sudden changes.
Reduces short-term noise and fluctuations.	Does not explicitly model trends or seasonality.
Low computational requirements.	Sensitive to the choice of window size.


2.4	Suitability for Sensor Data
SMA is suitable for relatively stable temperature and humidity conditions, such as indoor monitoring. However, rapid changes caused by sunlight, ventilation or moisture may cause the average to lag behind actual conditions. Basic SMA does not explicitly predict rising or falling trends, limiting its usefulness for the project’s 24-hour trend forecasting. It is therefore considered a research alternative and a potential baseline rather than the implemented algorithm.

Reference: NIST. (n.d.). What are moving average or smoothing techniques? https:// www.itl.nist.gov/div898/handbook/pmc/section4/pmc42.htm
 
3.0	Exponential Moving Average (EMA)

3.1	Basic Principle
Exponential Moving Average (EMA) is a weighted averaging technique that gives greater importance to recent observations while gradually reducing the influence of older values. It updates the previous smoothed value using the latest sensor measurement and a smoothing factor, α (NIST, n.d.).

EMA◻ = αx◻ + (1 − α)EMA◻₋₁	;	α = 2 / (n + 1)

Here, x◻ is the latest observation, EMA◻₋₁ is the previous smoothed value, and n is the selected smoothing period. A larger α increases responsiveness; a smaller α increases smoothing.

3.2	Example Calculation
Using the same illustrative temperature readings (28, 29, 30, 31, 32 and 33°C), select a five-hour smoothing period. Initialize EMA using the first five readings, which have an average of 30°C.

α = 2 / (5 + 1) = 1/3
EMA = (1/3)(33) + (2/3)(30) = 31.00°C

The updated EMA provides a next-hour prediction of 31.00°C. This example uses hypothetical measurements, not collected project data.

3.3	Strengths and Limitations
Strengths	Limitations
Prioritizes recent observations.	Requires a suitable smoothing factor.
Efficient recursive calculation with low memory use.	Efficient recursive calculation with low memory use.
Useful for continuously updated sensor readings.	Basic EMA does not explicitly model trend or seasonality.

3.4	Suitability for Sensor Data
EMA is useful for temperature and humidity monitoring when conditions fluctuate due to ventilation, weather or moisture. Compared with SMA, it can react faster to recent changes, depending on its smoothing factor. However, basic EMA produces a constant multi-step forecast without new observations. Linear Regression is preferred in this project to represent directional trends, although superior forecasting accuracy has not been established. EMA remains a research alternative, not the implemented algorithm.
 
Reference: NIST. (n.d.). Single exponential smoothing. https://www.itl.nist.gov/div898/handbook/ pmc/section4/pmc431.htm
4.0	Linear Regression for Trend Forecasting

4.1	Basic Principle
Linear Regression estimates the relationship between time and a sensor variable by fitting a straight line to historical observations. The Least Squares method determines the slope and intercept by minimizing the sum of squared residuals between observed and fitted values.
Separate models can be fitted for temperature and humidity.

ŷ = a + bx
b = Σ[(xᵢ − x̄)(yᵢ − ȳ)] / Σ[(xᵢ − x̄)²]	;	a = ȳ − bx̄

Here, x is elapsed time in hours, y is the observed sensor value, a is the intercept, and b is the estimated change per hour.

4.2	Example Calculation
Assume six illustrative hourly temperatures of 28, 29, 30, 31, 32 and 33°C at time indices 0 to 5. Applying Least Squares gives a slope of 1°C per hour and an intercept of 28°C. The next-hour prediction is:

ŷ = 28 + 1(6) = 34.00°C

The model extrapolates the increasing trend rather than simply averaging the recent readings.

4.3	Strengths and Limitations
Strengths	Limitations
Identifies the direction and magnitude of trends.	Assumes an approximately linear relationship.
Interpretable slope and intercept; easy to implement.	Sensitive to outliers and changes in trend.
Supports multi-hour forecasts and prediction bounds.	Sensitive to outliers and changes in trend.

4.4	Suitability for Sensor Data
Linear Regression is selected for the ESP32 and DHT11 project because it can estimate directional temperature and humidity trends using a 24-hour training window. Google Apps Script generates 24 hourly predictions with nominal prediction bounds. Environmental fluctuations may weaken the linear fit, so future prediction accuracy must be evaluated using corresponding measured readings rather than training error alone.
 
Reference: Hyndman, R. J., & Athanasopoulos, G. (2021). Forecasting: Principles and Practice (3rd ed.). https://otexts.com/fpp3/

5.0	Exponential Smoothing

5.1	Basic Principle
Exponential Smoothing is a family of forecasting techniques that assigns progressively smaller weights to older observations. Simple Exponential Smoothing uses the same recursive level update as basic EMA. To distinguish this section from EMA, Holt’s linear method is considered because it estimates both the current level and trend.

ℓ◻ = αy◻ + (1 − α)(ℓ◻₋₁ + b◻₋₁) b◻ = β(ℓ◻ − ℓ◻₋₁) + (1 − β)b◻₋₁ ŷ◻₊□ = ℓ◻ + hb◻

Here, ℓ is the smoothed level, b is the trend, α and β are smoothing parameters between 0 and 1, and h is the forecast horizon.

5.2	Example Calculation
Assume the previous temperature level is 30°C, the previous trend is 0.5°C/hour, and the latest reading is 32°C. Select α = 0.4 and β = 0.3 for this illustrative calculation.

ℓ◻ = 0.4(32) + 0.6(30 + 0.5) = 31.10°C
b◻ = 0.3(31.10 − 30) + 0.7(0.5) = 0.68°C/hour ŷ◻₊₁ = 31.10 + 0.68 = 31.78°C

5.3	Strengths and Limitations
Strengths	Limitations
Holt’s method captures changing linear trends.	Requires suitable smoothing parameters.
Holt’s method captures changing linear trends.	May lag sudden changes or amplify noise.
Supports multiple forecast horizons efficiently.	Basic Holt method does not model seasonality.


5.4	Suitability for Sensor Data
Holt’s method may suit temperature and humidity data that exhibit changing short-term trends. It can be implemented in Google Apps Script, but parameter selection and initialization require additional testing. It remains a research alternative in this project; Linear Regression is the implemented method.
 
Reference: Hyndman, R. J., & Athanasopoulos, G. (2021). Forecasting: Principles and Practice (3rd ed.). https://otexts.com/fpp3/

6.0	Holt-Winters Method

6.1	Basic Principle
The Holt-Winters method extends exponential smoothing by incorporating level, trend and seasonality. The additive form is appropriate when seasonal fluctuations have approximately constant magnitude. For hourly sensor data with a daily cycle, the seasonal period may be set to 24 hours if supported by the observations.

ℓ◻ = α(y◻ − s◻₋□) + (1 − α)(ℓ◻₋₁ + b◻₋₁) b◻ = β(ℓ◻ − ℓ◻₋₁) + (1 − β)b◻₋₁
s◻ = γ(y◻ − ℓ◻₋₁ − b◻₋₁) + (1 − γ)s◻₋□ ŷ◻₊□ = ℓ◻ + hb◻ + s◻₊□₋□	(1 ≤ h ≤ m)

Here, ℓ is the level, b is the trend, s is the seasonal component, m is the seasonal period, and α, β and γ are smoothing parameters between 0 and 1.

6.2	Example Calculation
Assume an illustrative fitted temperature level of 30°C, a trend of 0.2°C/hour, and a seasonal adjustment of +1.5°C for the next hour. The additive next-hour forecast is:

ŷ◻₊₁ = 30 + 1(0.2) + 1.5 = 31.70°C

The seasonal adjustment accounts for a recurring temperature pattern in addition to the estimated trend.

6.3	Strengths and Limitations
Strengths	Limitations
Models level, trend and recurring seasonal patterns.	Requires multiple seasonal cycles of reliable data.
Supports forecasts across daily environmental cycles.	More parameters and initialization complexity.
Adapts estimates as additional data arrive.	May perform poorly when seasonality changes.

6.4	Suitability for Sensor Data
Holt-Winters could improve temperature and humidity forecasts if repeated daily patterns are present. However, the project’s limited historical coverage is insufficient to establish reliable seasonality. Several days or weeks of measured data and validation would be needed. It is proposed for future research rather than current implementation.
 
Reference: Hyndman, R. J., & Athanasopoulos, G. (2021). Forecasting: Principles and Practice (3rd ed.). https://otexts.com/fpp3/

*note to sir:*
all the files are inside the ZIP file because of upload issue to github preventing the planned upload arrangement
