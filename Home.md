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

## Show data

## SQL
    sqlContext = SQLContext(sc)
