Welcome to the Predictive-Data-Analytics- wiki!
#to check avaible data set -data()
# to use data base- data(airquality)
# show heading or variable -names(airquality)
#"Ozone"   "Solar.R" "Wind"    "Temp"    "Month"   "Day"
# show grpph btw - plot(Ozone~Solar.R,data=airquality)
#calculate mean - mean(airquality$Ozone) error remove NA 
# show mean value remove Na - mean(airquality$Ozone,na.rm=T)
#store in a variable to plot a line
#mean.Ozone=mean(airquality$Ozone,na.rm=T)
#plot a line on Ozone mean values - abline(h=mean.Ozone)
#use lm to fit the regression line though these data - model1=lm(Ozone~Solar.R,data=airquality)
#model1=lm(Ozone~Solar.R,data=airquality)
#model1  #18.5987 = interscep     0.1272 = slop
#plot a line of reg. - abline(model1,col="red")
