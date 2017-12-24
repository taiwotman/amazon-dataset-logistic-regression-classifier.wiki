In the [previous lesson](https://github.com/taiwotman/amazon-dataset-logistic-regression-classifier/wiki/Analyzing-the-Amazon-product-data-set-using-SparkMLlib-LogisticRegression-Classification-Model(Part-4)), we presented the training and testing of our model. This was on the basis of creating our ML pipeline. The following figure illustrates the workflow.

![Pipeline model](https://raw.githubusercontent.com/taiwotman/amazon-dataset-logistic-regression-classifier/master/Images/Evaluation%20model.jpg)

To perform our model evaluation we used the following.

     val evaluator = new MulticlassClassificationEvaluator()
       .setLabelCol("indexedLabel")
       .setPredictionCol("prediction")
       .setMetricName("accuracy")

This takes the prediction column as input in order to determine the accuracy of the model as follows:  

     val accuracy = evaluator.evaluate(predictions)

       println("Test Error = " + (1.0 - accuracy))
      
       spark.stop()

Finally, as above, we print the test error to the console and neatly end the spark job with `spark.stop()`.

   `Test Error = 0.935483870967742 `


### Author's biography

Taiwo O. Adetiloye is a software developer that is passionate about developing cool software technologies which impact everything we do. He has many years of experience in data science. His favorite programming languages are  Go, Python and Scala. 

He is constantly developing himself as an information technologist working and acquiring new skill sets to help him in his career growth. He is a highly motivated individual, good communicator and great team player with a passion for creativity and a drive for excellence. He can be reached at taiwo.adetiloye@gmail.com and will only respond to a relevant email.
