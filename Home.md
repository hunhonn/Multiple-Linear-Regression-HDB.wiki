# Multiple Linear Regression on resale prices on HDB from 2017.

## Project Description:
This Linear Regression model aims to predict the price of resale HDBs dataset from data.gov.sg from 2017 onwards using multiple simple linear regression and random forest regression using the Sklearn library on python.

## Executive Summary:
This project aims to predict the resale prices of HDBs by addressing the factors obtained from the data.gov dataset, including the address, type of rooms, floor area sqm, etc. On top of that, this project plans to include distances from the HDB to the nearest MRT station. In order to achieve the best-fit regressor model, multiple simple linear regression and random forest regression which are machine learning functions from sklearn were used. Once obtaining the regressor model, the model was evaluated by obtaining the Mean Squared Errors, residuals, and the R-squared value.

## Dataset:
The dataset obtained is from data.gov.sg and is uploaded to repo

## Data:
![image](https://user-images.githubusercontent.com/98143616/235737087-6895db9c-33f1-41ad-a4e8-78f54c188416.png)

## Code Documentation👋 : 
### Step 1) Loading Dataset
The data obtained needed to be cleaned in order to be parsed in pandas with ease. Upon a quick glance, the data obtained included type: str in most of the cells of each column. Hence, cells remaining_lease and flat type had to be converted into float and integer values. For example, using Excel, the flat type which consists of 2,3,4, and 5 bedrooms, executive suites and multi-generation was listed as numbers 2-6 using LEFT() and IF conditions. 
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