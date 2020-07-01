## Why another implementation of Xgboost for Java?

At [Bleckwen](https://bleckwen.ai/) we use Machine Learning within streaming applications to detect frauds on financial transactions. Our objectives were both to minimize the end-to-end latency especially for Instant Payments and to increase the global throughput (number of transactions processed by seconds)

Initially we used [XGboost4J](https://xgboost.readthedocs.io/en/latest/jvm/) but this package performs poorly in a distributed JVM environnement such as Flink and was not adapted to prediction on-the-fly (no need for `DMatrix` actually). Additionally the dependency on library `libgomp` is a real deployment constraint and JNI adds an overhead and gives very fluctuent response times.

We also looked at alternatives such as https://github.com/h2oai/xgboost-predictor but identified a couple of problems and found a majorfunctional gap: AI interpretability (method `predictContrib`) was missing.

## What are the key features of this implementation?

The purpose was to have a simple and fast Xgboost predictor for JVM without any external dependency and that supports AI interpretability. The code is written in Scala which allows to have a concise and very clear implementation. The design is fully object oriented and does not not use Int Arrrays and special tricks like bits shift operators.
The main API supports both Scala and Java Collections (`Array` and `Map`) as input/output. For instance, if you call the API with a Java Map you will get a Java Array as a result.

Additionally we've added more unit tests and a comparison test with XGBoost4J  to ensure predictor integrity

## How to use it?

See the examples included in the README




 