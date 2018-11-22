# Motivation
Right now there are 1000s of new machine learning papers being published every year. Along with them the authors often publish code or an interested developer implements it. However, this code is usually very specific and geared toward replicating the results on the dataset. Very few of these models can be used in in actual production applications without extensive refactoring (and possibly retraining). The goal of Model Agnostic Prediction is to provide a framework for quickly and easily refactoring these models for use in production applications. The project aims to make it as easy as possible to take an existing model fine-tune it for your application (if necessary), export into the the most appropriate format, and run it in production. As the name suggests we aim to make this easy regardless of the model's backend implementation.

# Goals
## Short-Term
1. Integrate easy exportation for GraphPipe [Done]
2. Allow easy integration with Kubeflow 
3. Collect metrics (optional from deployments) 
4. Model versioning 
## Long-Term 
**Ultimate Goal** - Given a GitHub repository with code and a model export format generate a model that can be served with the desired framework in the desired language (customizable to size and user/preference regarding input format).