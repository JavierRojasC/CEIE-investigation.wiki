## 1. Generate a new project in R, with the _Package_ specification.

<div>
<p style = 'text-align:center;'>
<img src="https://github.com/JavierRojasC/JavierRCam/blob/master/projectR.png?raw=true" width="300px">
</p>
</div>

## 2. Use the function [_use_rstan()_](https://www.rdocumentation.org/packages/rstantools/versions/2.1.1/topics/use_rstan) from the **rstantools** package. This function add Stan functionality to an existing R package.
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/JavierRojasC/JavierRCam/blob/master/userstan.png?raw=true" width="300px">
</p>
</div>

## 3. The folder where the package is hosted will have these files.
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/JavierRojasC/JavierRCam/blob/master/folderpkg.png?raw=true" width="400px">
</p>
</div>

## 4. Locate the necessary rstan files in _inst > stan_
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/JavierRojasC/JavierRCam/blob/master/standir.png?raw=true" width="400px">
</p>
</div>

## 5. Locate the necessary r files in _R_. 
> Here is the .R file that contains the function that will be reproduced when the package is installed.
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/JavierRojasC/JavierRCam/blob/master/rfunct.png?raw=true" width="500px">
</p>
</div>

## 6. Change the content of DESCRIPTION with the data of your package.
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/JavierRojasC/JavierRCam/blob/master/DESCRIPTION.png?raw=true" width="500px">
</p>
</div>

## 7. Submit your package on [here.](https://cran.r-project.org/submit.html)

# **WARNING**
## To obtain the expected result after completing these steps, it is necessary that you fulfill the following aspects.
## * You must have **rstan** installed.
> You can find a good guide here https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started
## * You must have the devtools package installed.