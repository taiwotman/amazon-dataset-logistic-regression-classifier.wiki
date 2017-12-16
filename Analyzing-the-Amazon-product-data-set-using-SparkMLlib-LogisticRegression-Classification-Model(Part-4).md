### Training and testing the model
In the previous lesson, we created the model pipeline. It is noteworthy that the machine learning pipeline contains vital workflow comprising of the transformers and logistic regression estimator.  We will need to fit our processed training dataset unto the pipeline. So, continuing from where we stopped, we have:

val model = pipeline.fit(trainProcessed.mainDataProcessor)