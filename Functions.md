# Functions included in the PBAData package.

## load_pba2023()  
* Loads the dataset containing the data on PBA Tour Players in 2023.  
## load_pbaseniorusopen2024()  
* Loads the dataset containing the results of the PBA Senior US Open 2024.  
### Example Usage
```
library(PBAData)

pba2023 <- load_pba2023()
pbaseniors <- load_pbaseniorusopen2024()

pba2023$Name[which(pba2023$Average > mean(pba2023$Average))]
pbaseniors$Name[which(pbaseniors$Average > mean(pbaseniors$Average))]
```  
## player_summary()  
* Has two parameters, dataset and player.  
* Summarizes key player statistics in a dataframe  
### Example Usage  
```
library(PBAData)

pba2023 <- load_pba2023()

player_summary(pba2023, "EJ Tackett")
```  
## above_avg()  
* Has three parameters, dataset, player, and chfactor.  
* Tells how far the player's chosen factor is from the average of that factor. (has some issues which will be updated)  
### Example Usage
```
library(PBAData)

pba2023 <- load_pba2023()

above_avg(pba2023, "Patrick Hanrahan", "Average")
```
## scatterplot_average()
* Has four parameters, dataset, y_axis, linear_regression, and lregression_method.  
* Plots the average against a chosen factor (Earnings by default).
### Example Usage
```
library(PBAData)

pbaseniors <- load_pbaseniorusopen2024()

scatterplot_average(pbaseniors, linear_regression=TRUE, lregression_method="loess")
```