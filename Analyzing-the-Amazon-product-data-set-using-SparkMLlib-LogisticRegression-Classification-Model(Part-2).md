### Model transformation
In the previous steps, we performed the basic steps of data exploration and characteristics assessment. This step and the current one are important preprocessing steps before a model can be trained. 

In the model transformation, the model features would often need to be transformed in a way that would be easy for the computer to process without error. Machines likes numbers and they do better with little or less noisiness in the data e.g. null and missing values, outliers etc.

For our Amazon product set, we would consider the electronic items for our classifier model. The following steps will form our TODO list.


    ` TODO: Transformation`

        `StringIndexer()`
        `SQLTransformer()`
        `VectorAssembler()`
        `Normalizer()`
 
