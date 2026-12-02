# Finding Excessive Data Exposures

Is when an API provider sends more info than the API consumer requests.This happens 
because the devs designed the API to depend on the consumer to filter data. 

When testing for excessive data exposure on large scale, it's best to use a took like postman's collection runner which helps you make many requests quickly and provides you an easy way to review results

