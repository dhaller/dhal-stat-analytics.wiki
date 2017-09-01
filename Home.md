Welcome to the dhal-stat-analytics wiki!

# Spark Notes
## Startup
    from pyspark import SparkContext
    sc = SparkContext.getOrCreate()

## Data Types
### Row
    from pyspark.sql import Row
    department1 = Row(id='123456', name='Computer Science')
    type(department1)
    OUT: pyspark.sql.types.Row

### Data Frame
### Create 
    df1 = sqlContext.createDataFrame([employee1,employee2])
    type(df1)
    OUT: pyspark.sql.dataframe.DataFrame

## Show data
### Schema
    display(department1)
### Print
    print(department1)
### Data Frame: print
    df1.show()
### Data Frame: Force computation and print
    df1.collect()

## SQL
    from pyspark.sql import *
    sqlContext = SQLContext(sc)
