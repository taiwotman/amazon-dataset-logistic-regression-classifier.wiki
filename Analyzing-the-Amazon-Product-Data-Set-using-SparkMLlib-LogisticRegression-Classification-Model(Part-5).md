### Model Evaluation
In the [previous lesson](https://github.com/taiwotman/amazon-dataset-logistic-regression-classifier/wiki/Analyzing-the-Amazon-product-data-set-using-SparkMLlib-LogisticRegression-Classification-Model(Part-4)), we presented the training and testing of our model. This was on the basis of creating our ML pipeline. The following figure illustrates the workflow.

![Pipeline model](https://raw.githubusercontent.com/taiwotman/amazon-dataset-logistic-regression-classifier/master/Images/Evaluation%20model.jpg)

In this final lesson, we set out to evaluate our model. It can be  performed using:

     val evaluator = new MulticlassClassificationEvaluator()
       .setLabelCol("CategoryNameIndex")
       .setPredictionCol("prediction")
       .setMetricName("accuracy")

Next, is to determine the accuracy of the model as follows:  

     val accuracy = evaluator.evaluate(predictions)

We print the accuracy to the console and neatly end the spark job with `spark.stop()`.

       println("Accuracy= " + accuracy)
      
       spark.stop()

And here is the output:

     Accuracy = 0.935483870967742


### About the Author
Taiwo O. Adetiloye is a data science nerd, very interested in large-scale data processing and analytics using AI and ML frameworks like Spark, Keras, Tensorflow, and MxNet. Favourite programming languages are Scala, Python, and Go-lang.

He is constantly developing himself as an information technologist working and acquiring new skill sets to help him in his career growth. He is a highly motivated individual, good communicator and great team player with a passion for creativity and a drive for excellence. 

You can reach me by email at taiwo@mavencode.com or connect with me on [LinkedIn](https://www.linkedin.com/in/taiwo-o-adetiloye-ph-d-505a8023/).