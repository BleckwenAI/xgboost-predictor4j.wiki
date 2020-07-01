## Why another implementation of Xgboost for Java?

At [Bleckwen](https://bleckwen.ai/) we use Machine Learning within streaming applications to detect fraud on financial transactions. Our objective is to minimize end-to-end latency especially for Instant Payments and to increase global throughput (number of transactions processed by seconds)

Initially we used [XGboost4J](https://xgboost.readthedocs.io/en/latest/jvm/) but this package performs poorly in a distributed JVM environnement such as Flink and was not adapted to prediction on-the-fly (no need for `DMatrix`). Additionally the dependency on library `libgomp` is a real deployment constraint and JNI seems to overload the system.

We also looked at alternatives such as https://github.com/h2oai/xgboost-predictor but identified a couple of problems and found that implementation was too much C++ oriented (why using Int Arrays when we can have Objects?)

This implementation is faster, and the scala code is concise and clear. Additionally we've added more unit tests and a comparison test with XGBoost4J to ensure predictor integrity

## How to use it?

See the examples included in the README




 