## Why another implementation of Xgboost for Java?

At [Bleckwen](https://bleckwen.ai/) we use Machine Learning within streaming applications to detect frauds on financial transactions. Our objectives are 
both to minimize the end-to-end latency especially for Instant Payments and to increase the global throughput (number of transactions processed by seconds).

Initially we used [XGboost4J](https://xgboost.readthedocs.io/en/latest/jvm/) but this package performs poorly in a distributed JVM environnement such as Flink and was not adapted to predictions on-the-fly (no need for a `DMatrix` features bur rather a simple Vector). Additionally the dependency on library `libgomp` is a major deployment constraint on a shared infrastructure, and the Java Native Interface (JNI) used by XGboost4J adds an overhead and results to very fluctuent response times.

We also looked at alternatives such as https://github.com/h2oai/xgboost-predictor but identified a couple of problems and found a major functional gap: AI interpretability (method `predictContrib`) was missing.

## What are the key features of this implementation?

The purpose was to have a simple and fast Xgboost predictor for JVM without any external dependency and that supports AI interpretability. The code is written in Scala which gives a very concise and clear implementation. The design is fully object oriented and does not not use Integer Arrays and special tricks like bit shift operators.

The main API supports both Scala and Java Collections (`Array` and `Map`) as input/output. For instance, if you call the API with a Java Map you will get a Java Array as a result.

Additionally we've added more unit tests and a comparison test with XGBoost4J  to ensure predictor integrity.

## Does it perform better?

Yes, as shown in the README the predict is in average twice faster but we obtained significant gains in a distributed environment. The maximum throughput 
(number of transactions that the system can process keeping end to end latency in the 300 ms constraints) were multiplied by at least four.

## How to use it?

See the examples included in the README. Basically this very close to XGBoost4J and migrating from its should be straightforward.

## How to contribute?

We made this project Open Source because we trust and promote XGboost which is probably today the only ML algorithm that can satisfy our business requirements (on the fly predictions and explainable AI). Also we want to share our expertise and concerns and get your feedback.








 