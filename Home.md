# Multiple Linear Regression on resale prices on HDB from 2017.

## Project Description:
This Linear Regression model aims to predict the price of resale HDBs dataset from data.gov.sg from 2017 onwards using multiple simple linear regression and random forest regression using the Sklearn library on Python.

## Executive Summary:
This project aims to predict the resale prices of HDBs by addressing the factors obtained from the data.gov dataset, including the address, type of rooms, floor area sqm, etc. On top of that, this project plans to include distances from the HDB to the nearest MRT station. In order to achieve the best-fit regressor model, multiple simple linear regression and random forest regression, which are machine learning functions from sklearn were used. Once obtaining the regressor model, the model was evaluated by obtaining the Mean Squared Errors, residuals, and the R-squared value. As this model drops the year and the month, we disregard time series forecasting which could be done in the future.

## Dataset:
The dataset obtained is from data.gov.sg and is uploaded to repo

## Data:
![image](https://user-images.githubusercontent.com/98143616/235737087-6895db9c-33f1-41ad-a4e8-78f54c188416.png)

## Code Documentation👋 : 
### Step 1) Loading Dataset
### HDB Locations
The data obtained needed to be cleaned in order to be parsed in pandas easily. Upon a quick glance, the data obtained included type: str in most of the cells of each column. Hence, cells remaining_lease and flat type had to be converted into float and integer values. For example, using Excel, the flat type which consists of 2,3,4, and 5 bedrooms, executive suites and multi-generation was listed as numbers 2-6 using LEFT() and IF statements. 
Since each HDB unit sold had their respective block and street name listed, I could use the ONEMAP API provided by the Singapore Government, to obtain each resale HDB coordinates. 

```ruby
def getcoordinates(address):
    req = requests.get('https://developers.onemap.sg/commonapi/search?searchVal='+address+'&returnGeom=Y&getAddrDetails=Y&pageNum=1')
    resultsdict = eval(req.text)
    if len(resultsdict['results'])>0:
        return resultsdict['results'][0]['LATITUDE'], resultsdict['results'][0]['LONGITUDE']
    else:
        pass
```
_function to obtain coordinates from Onemap API_

```ruby
coordinateslist= []
count = 0
failed_count = 0
for address in addresslist:
    try:
        if len(getcoordinates(address))>0:
            count = count + 1
            print('Extracting',count,'out of',len(addresslist),'addresses')
            coordinateslist.append(getcoordinates(address))
    except:
        count = count + 1           
        failed_count = failed_count + 1
        print('Failed to extract',count,'out of',len(addresslist),'addresses')
        coordinateslist.append(None)
print('Total Number of Addresses With No Coordinates',failed_count)
```
_extracting coordinates from 134168 addresses_
Above are the scripts used to extract the precise coordinates from the locations with ~8hr runtime. All but 6 locations failed to obtain coordinates and had to be manually extracted online which accounted to around 8 errors.
### MRT locations and distance
Similarly, we obtained the MRT locations manually using their street locations and extracted the coordinates using OnemapAPI. With both coordinates found, we can calculate the distance between each HDB unit and the MRTs to obtain the nearest MRT distance using the code below from a nested array of starting and destination coordinates.

```ruby
distances=distance.cdist(HDB_coordinates,mrt_stations_np).min(axis=1) 
distances.tolist()
```
_obtaining each distance from HDB to the nearest MRT station_

![image](https://user-images.githubusercontent.com/98143616/235828700-bd5fd626-426b-4fed-9818-1855d36071dd.png)

_Post dataset excel analysis_

### Step 2) Dataset Analysis and preprocessing
The data had to undergo cleaning to ensure the least amount of failure during processing. Using .info(), each column was ensured to have all the non-null values with their supposed Dtype. For instance, I found that flat_type_rooms had #VALUE! in cells marked "Multi-generation". Thus, the data had to be replaced with the number 6 as it would be assumed to be the best HDB type. 

```ruby
<class 'pandas.core.frame.DataFrame'>
Int64Index: 134168 entries, 0 to 134167
Data columns (total 11 columns):
 #   Column               Non-Null Count   Dtype  
---  ------               --------------   -----  
 0   Latitude             134168 non-null  float64
 1   Longitude            134168 non-null  float64
 2   flat_type_rooms      134168 non-null  int64  
 3   storey_range         134168 non-null  object 
 4   floor_area_sqm       134168 non-null  int64  
 5   flat_model           134168 non-null  object 
 6   lease_commence_date  134168 non-null  int64  
 7   remaining_lease      134168 non-null  float64
 8   resale_price         134168 non-null  float64
 9   Nearest_MRT          134168 non-null  float64
 10  month                134168 non-null  object 
dtypes: float64(5), int64(3), object(3)
memory usage: 12.3+ MB
```
_data.info()_

### Splitting train/test models
Initially, from the X variables, we need to remove the "resale_price" column and declare it as a Y variable as it is the variable to be predicted. Furthermore, we obtain a dataframe for X_train, X_test, y_train, and y_test by splitting the total X and y variables in a train:test ratio of 80:20.

```ruby
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
train_data= X_train.join(y_train)
```

### Stasticial analysis of variables
![Statistics](https://user-images.githubusercontent.com/98143616/235955952-72bfb933-a93e-4196-bf2d-4caa668729f1.jpg)
Data shown followed approximately skewed normal distributions with peaks at certain values which made sense given the conditions of evaluating conditions for HDB locations. On top of that, the distance of the nearest MRT to each HDB peaked at 0.005° which is equal to 0.555km.

### Correlation heatmap of variables
![Correl plot](https://user-images.githubusercontent.com/98143616/235965417-25d87cf4-74e1-437a-8727-2b0c996af87c.jpg)
A correlation plot is used to identify variables for possible multicollinearity within the variables as they may not be independent of each other. Possible solutions for multicollinearity would be to standardize and center the data which will be updated in the next iteration of the model.

### Step 3) Data Preprocessing

### Dummy Variables
Dummy variables were used as a binary matrix to classify each of the flat models and unit-storey height as they needed to be represented as multiple groups within the regressor. 

```ruby
train_data=train_data.join(pd.get_dummies(train_data.flat_model)).drop(['flat_model'], axis=1)
train_data=train_data.join(pd.get_dummies(train_data.storey_range)).drop(['storey_range'], axis=1)
```
With that, the correlation plot of all values with 46 variables were plotted as:
![Correlation plot](https://user-images.githubusercontent.com/98143616/235968567-830ddf3d-2d96-41bd-b77d-97bac9c6e1ea.jpg)

### Regional analysis of resale prices
![SingaporeHDB prices](https://user-images.githubusercontent.com/98143616/235969625-10d8ef13-31c9-45eb-be4e-828e1313ad4b.jpg)
The resale values plotted are in a colour gradient of cold to warm where the resale price is in the millions of SGD$. As we can see, the resale prices are most affected within the west of Singapore and Bukit Timah.

### Step 4) Multiple Linear Regression 😋
Using the Sklearn library, we can perform multiple linear regression to obtain the optimal straight-line predictor for HDB resale prices using

```ruby
reg=LinearRegression()
reg.fit(X_train, y_train)
```

which fits the linear model based on the training data given in X_train and y_train. However, in order to test the regression, we need to predict using the linear regression straight line onto the test data. 

### Obtaining test data
The test data basically undergoes the same preprocessing as the training data. However, we need to make sure that the testing data contains the same number of columns as the training data. First, check the number of counts of each category of training data. 

```ruby
Model A                   35528
Improved                  26797
New Generation            13669
Premium Apartment         12474
Apartment                  4250
Simplified                 4148
Maisonette                 3195
Standard                   3057
DBSS                       2064
Model A2                   1225
Model A-Maisonette          196
Adjoined flat               195
Type S1                     194
Type S2                     113
Premium Apartment Loft       62
Terrace                      58
Multi-Generation             54
2-room                       23
Improved-Maisonette          17
Premium Maisonette           13
3Gen                          2
Name: flat_model, dtype: int64
```
Due to the proportion of the training and testing data, we can predict that 3Gen may not be included in the test dataframe. The test cases will require an additional row of zeroes labeled "3Gen" at the specific column location as the training data. 

### Step 5) Results evaluation
The multiple linear regression is tested with reg.score(X_test, y_test) with the R-squared value of 1 which shows that the linear regression is fitted perfectly. 

### Statistical evaluation
On top of that I checked out different tests to evaluate the performance of the multiple linear regression model.

* **Mean Squared Error, MSE**: 1.1982861531558312e-20
* **Root Mean Squared Error**, RMSE: 1.0946625750229297e-10
* **Mean Absolute Error, MAE**: 7.72866458417078e-11
(RMSE value is approx 0 which means that we can expect the predictions to be off by more than 1.198e-20 SGD$ and less than 1.198e-20 SGD$)

_Test for over/underfitting_
** Training Set Score: 1.0
** Testing Set Score: 1.0
(there is no difference between both scores. Hence, the training set performs well)

### Residual errors plot
![Residuals plot](https://user-images.githubusercontent.com/98143616/236114404-7ab866a2-70a2-468c-9113-ece445adad78.jpg)
The residual errors shown are in the magnitude of 1e-10 which signifies that for each predicted value, the error is ~0 for HDB sales from $250000 - $1400000. Thus, the multiple linear regression model is correct.

### Testing predictions
![predictions ](https://user-images.githubusercontent.com/98143616/236115498-814cf70d-a4ca-4bf0-92bd-e5ed252e96ed.jpg)
_Graph of Predicted HDB Resale prices against Actual HDB Resale prices_

### Step 5) Random Forest Regressor using Scikit-learn
Using training data, we determine the best parameters for the Random Forest Regressor using grid_search by iterating through n_estimators, max_depth and min_samples_split which correspond to the number of decision trees in the forest, the maximum depth of tree, and the minimum number of samples to split an internal node with the following code. The grid search has scoring keys of negative mean squared error which aims to minimize the mean squared error when selecting parameters of choice.

```ruby
from sklearn.model_selection import GridSearchCV
forest=RandomForestRegressor()
param_grid={
    'n_estimators':[100,200,300],
    'max_depth':[None,4,8],
    'min_samples_split':[2,4]
}

grid_search = GridSearchCV(forest, param_grid,cv=5,
                          scoring="neg_mean_squared_error",
                          return_train_score=True)
grid_search.fit(X_train,y_train)
grid_search.best_estimator_
grid_search.best_estimator_.score(X_test,y_test)
```
The best estimator for the Random Forest Regressor turns out to be with the R-squared score of:
```
RandomForestRegressor(min_samples_split=4, n_estimators=300)
0.9999969892954322 ~ 1
```

### Step 6) Statistical Evaluation of the Random Forest Regressor

* **Mean Squared Error, MSE**: 80398.20555902788
* **Root Mean Squared Error**, RMSE: 283.54577330481914

This means that for every prediction of resale HDB prices, we expect to be $283.55 off the actual value which is significantly more than the multiple linear regression. However, relative to the magnitude of average HDB resale prices, it is statistically insignificant.

## Conclusion
Overall, the HDB resale models can both be modeled after the Mutliple Linear Regression and the Random Forest Regression as both models have the R-squared value of 1. On top of that, there are still many improvements to be made with many statistical challenges to overcome such as Multicollinearity and Time Series Forecasting. 