In the [previous lesson](https://github.com/taiwotman/amazon-dataset-logistic-regression-classifier/wiki/Analyzing-the-Amazon-product-data-set-using-SparkMLlib-LogisticRegression-Classification-Model(Part-4)), we presented the training and testing of our model. This was on the basis of creating our ML pipeline. The following figure illustrates the workflow.

![Pipeline model](https://raw.githubusercontent.com/taiwotman/amazon-dataset-logistic-regression-classifier/master/Images/Evaluation%20model.jpg)

To perform our model evaluation we used the following.

     val evaluator = new MulticlassClassificationEvaluator()
       .setLabelCol("indexedLabel")
       .setPredictionCol("prediction")
       .setMetricName("accuracy")

This takes the prediction column as input in order to measure the accuracy of the model.  

     val accuracy = evaluator.evaluate(predictions)

       println("Test Error = " + (1.0 - accuracy))
      
       spark.stop()

And, we print to the console our test eror.

   `Test Error = 0.935483870967742 `