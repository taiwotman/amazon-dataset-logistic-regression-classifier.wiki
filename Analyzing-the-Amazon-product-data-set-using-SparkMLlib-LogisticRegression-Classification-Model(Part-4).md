### Training and testing the model
In the previous lesson, we created the model pipeline. It is noteworthy that our ML pipeline contains vital workflow comprising of the transformers and logistic regression estimator.  We would need to fit our processed training dataset unto this pipeline. So, we have:

`val model = pipeline.fit(trainProcessed.mainDataProcessor)`