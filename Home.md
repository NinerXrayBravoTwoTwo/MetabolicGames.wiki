Welcome to the MetabolicGames wiki!

Analysis tool that eats Nutrisense data dumps to generate a set of statistical tables at different bucket time scales.
This tables can the be read by other programs for graphs or just for statistical reporting of Glucose, Ketone, and GKI over time.

This software is still under development.
The software is not guaranteed to be fit for any purpose.
There is not medical advice offered not implied by any statistic calculated.

Note as well that as the length of time per bucket decreases the 'accuracy' of the data result per bucket becomes less.  While fun it becomes less scientifically/mathematically reliable the smaller the data set in each bucket.

Note as well that very small bucket sizes will result in the software trying to 'improve' the data by interpolated results for buckets of 1 sample.  This data interpolation model I am skeptical of and the model will be improved in a future release.  Though I suspect diminishing returns when trying to guess data between points.
