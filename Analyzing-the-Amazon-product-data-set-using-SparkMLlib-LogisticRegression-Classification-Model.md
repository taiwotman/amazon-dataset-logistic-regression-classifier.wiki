# Analysing  Amazon DataSet using SparkMLlib

In this tutorial, we set out to analyze the  Amazon product dataset using SparkMLlib[SparkMLlib](https://spark.apache.org/docs/2.0.2/ml-guide.html). The training data set includes ASIN, Brand Name, Category Name, Product Title, Image URL. For detailed description of the Amazon product data, the reader can refer to Julian McAuley [webpage](http://snap.stanford.edu/data/amazon/productGraph/) about the Amazon review data. 

For the purpose of our analyses, the following key features and label are defined:

### Features
1. ASIN: ID of the product
2. BrandName: name of the brand
3. Title: Title of the product
4. ImageUrl: Url of the product image

### Label to use

5. CategoryName: Name of the category.

It is noteworthy that the features and labels are mainly categorical in nature; hence it would be necessary to  convert them to a numerical type that the machine understands. In a short while, we would get to this.

The objective is using Scala programming language to write a classifier utilizing all the product features provided in the training file. To accomplish this objective, the following main steps are required:
 * Creating a Scala object and relevant functions for the classification
 * Reading the models and exploring the feature characteristics
 * Model transformation
 * Creating a pipeline
 * Train and test the model
 * Evaluating the model
        
        
