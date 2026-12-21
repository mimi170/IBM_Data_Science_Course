# Libraries for Data Science — Study Notes

**Topic:** Data Science Libraries

## 1. Introduction

**Libraries** are collections of pre-built functions, methods, and modules (sometimes called frameworks) that let you perform complex tasks without writing everything from scratch.

## 2. Learning Objectives

- List Python scientific computing libraries.
- List Python visualization libraries.
- Identify high-level machine learning and deep learning libraries.
- List data science libraries used in other languages.

## 3. Python Libraries

### 3.1 Scientific Computing Libraries

- **NumPy:** Built around arrays and matrices; supports applying mathematical functions directly to array structures.
- **Pandas:** Built on top of NumPy; provides data cleaning, manipulation, indexing, and analysis tools, centered on the two-dimensional **DataFrame** (rows and columns).

### 3.2 Data Visualization Libraries

Used to communicate findings through graphs, charts, and maps.

- **Matplotlib:** The best-known, highly customizable Python plotting library.
- **Seaborn:** Built on top of Matplotlib; high-level library suited for heat maps, time series plots, and violin plots.

### 3.3 Machine Learning Libraries

- **Scikit-learn:** Built on NumPy, SciPy, and Matplotlib; provides high-level statistical modeling tools for regression, classification, and clustering.

### 3.4 Deep Learning Libraries

- **Keras:** High-level interface for building standard deep learning models quickly; can leverage GPUs.
- **TensorFlow:** Lower-level framework geared toward large-scale production and deployment (can feel less ergonomic during rapid experimentation).
- **PyTorch:** Popular for research and experimentation because it makes testing ideas straightforward.

## 4. Distributed Computing & Other Languages

### 4.1 Apache Spark

- General-purpose **cluster-computing framework** for parallel processing across multiple machines.
- Offers capabilities analogous to Pandas, NumPy, and Scikit-learn.
- Supports jobs written in **Python, R, Scala, and SQL**.

### 4.2 Scala

- Widely used in data engineering and data science alongside Spark.
- **Vegas:** Statistical data visualization library compatible with data files and Spark DataFrames.
- **BigDL:** Library for deep learning workflows.

### 4.3 R

- Includes built-in ML and visualization features, supplemented by external packages.
- **ggplot2:** Widely used data visualization library.
- Supports interfaces to **Keras** and **TensorFlow**.
- Historically a de facto open-source data science standard, though largely superseded by Python in broad adoption.



# Application Programming Interfaces (APIs)

## Learning Objectives
After watching this video, you will be able to:
- Define an API.
- List API libraries.
- Define REST API in relation to request and response.

## What is an API?
An Application Programming Interface (API) allows communication between two pieces of software.

- An API allows software components to communicate using inputs and outputs.
- It allows communication without knowing what happens at the back end.
- The API only refers to the interface.
- The library contains all the program components.

## API Example: Pandas Library
- Pandas is a set of software components where not all components are written in Python.
- We can use the Pandas API to process data by communicating with other software components.

## TensorFlow API
- TensorFlow is written in C++ at the back end.
- It can use APIs for different languages, such as:
  - Python
  - JavaScript
  - C++
  - Java
  - Go
- Other volunteer-developed APIs for TensorFlow include:
  - Julia
  - MATLAB
  - R
  - Scala

The software component at the back end can be the same, but there can be APIs for different languages.

## REST API

REST stands for **Representational State Transfer**.

REST APIs allow communication through the internet and provide access to resources like:
- Storage
- Data
- Artificially intelligent algorithms
- Much more

### Common Terms in REST API

- **Client:** You or your code.
- **Resource:** The web service.
- **Endpoint:** The address through which the client finds the service.
- **Request:** The client sends a request to the resource.
- **Response:** The resource sends a response to the client.

### How REST API Works
1. The client sends a request to the resource.
2. Data is transmitted over the internet using HTTP methods.
3. The request is sent using an HTTP message containing a JSON file.
4. The JSON file contains instructions about the operation to be performed by the web service.
5. The web service performs the operation.
6. The web service returns a response through an HTTP message containing a JSON file.
7. The information is transmitted back to the client.

## Examples of REST API

### 1. Watson Speech-to-Text API
- This API converts speech to text.
- The client sends a copy of the audio file to the API.
- This is called a **POST request**.
- The API sends the text transcription of what the individual is saying.
- At the back end, the API makes a **GET request**.

### 2. Watson Language Translator API
- You send the text you want to translate to the Watson Language Translator API.
- The API translates the text and sends the translation back to you.
- In this example, the API translates English to Spanish.




# Data Sets – Powering Data Science

Welcome to “Data Sets – Powering Data Science.”

## Learning Objectives
After watching this video, you will be able to:
- Define a data set.
- Describe the types of data ownership.
- List the sources of data.
- Describe the Community Data License Agreement.

## What is a Data Set?
A data set is a structured collection of data.

Data embodies information represented as:
- Text
- Numbers
- Media such as images, audio, or video files.

## Types of Data Sets

### Tabular Data Set
A tabular data set comprises a collection of rows containing columns that store information.

**CSV (Comma Separated Values):**
- A CSV file is a delimited text file.
- Each line represents a row.
- A comma separates data values.

**Example:** Weather station dataset.
- Each row represents an observation at a given time.
- Each column contains information such as temperature, humidity, and other weather conditions.

### Hierarchical or Network Data
Hierarchical or network data structures are typically used to represent relationships between data.

- Hierarchical data is organized in a tree-like format.
- Network data is stored as a graph.

**Example:** Connections between people on a social networking website are often represented as a graph.

### Raw Data Files
A data set might also include raw data files, such as images or audio.

**MNIST Dataset:**
- Modified National Institute of Standards and Technology (MNIST) dataset.
- Contains images of handwritten digits.
- Commonly used to train image processing systems.

## Data Ownership

### Private Data
Traditionally, most data sets were private because they contained proprietary or confidential information such as:
- Customer data
- Pricing data
- Other commercially sensitive information

These datasets are typically not shared publicly.

### Open Data
Many public and private entities, such as scientific institutions, governments, organizations, and companies, have started making data sets available to the public as open data, providing free information.

**Examples:**
- United Nations
- Federal governments
- Municipal governments worldwide

These organizations publish datasets covering:
- Economy
- Society
- Healthcare
- Transportation
- Environment
- Much more

## Importance of Open Data
- Enables data scientists, researchers, analysts, and others to uncover previously unknown and potentially valuable insights.
- Used to create new applications for commercial purposes and the public good.
- Used to carry out further research.
- Open data has played a significant role in the growth of data science, machine learning, and artificial intelligence.
- Allows practitioners to hone their skills in various data sets.

## Sources of Open Data
There are many open data sources on the internet.

- **Open Knowledge Foundation:** Provides a comprehensive list of available data portals worldwide on its datacatalogs.org website.
- **United Nations:** Maintains data repositories.
- **European Union:** Maintains data repositories.
- **Governmental and Intergovernmental Organizations:** Provide access to a wide range of information.
- **Kaggle:** A popular data science online community where users can find and contribute datasets.
- **Google:** Provides a search engine that might help you find useful datasets.

## Community Data License Agreement (CDLA)

Open data distribution and use might be restricted, as defined by certain licensing terms.

Without a license for open data distribution, many data sets were shared in the past under open-source software licenses.

These licenses were not designed to cover specific considerations related to the distribution and use of data sets.

To address the issue, the Linux Foundation created the Community Data License Agreement (CDLA).

Two licenses were initially created for sharing data:

### 1. CDLA-Sharing
- Grants permission to use and modify the data.
- If you publish your modified version of the data, you must do so under the same license terms as the original data.

### 2. CDLA-Permissive
- Grants permission to use and modify the data.
- You are not required to share changes to the data.

### Important Note
Neither license imposes any restrictions on results you might derive by using the data.

**Example:**
- Suppose you are building a model that performs a prediction.
- If you train the model using CDLA-licensed data sets, you are under no obligation to share the model.
- You are also not required to share it under a specific license if you choose to share it.

## Key Takeaways
- Open data is fundamental to Data Science.
- Community Data License Agreement makes it easier to share open data.
- Open datasets might not meet enterprise requirements, due to the impact they might have on the business.



## Dataset Licenses

When you select a dataset, it is necessary to look into the license. A license explains whether you can use that dataset or not; or explains if you have to accept certain guidelines to use that dataset. The different license types are listed below.

1. **PUBLIC DOMAIN MARK - PUBLIC DOMAIN**

   When a dataset has a Public Domain license, all the rights to use, access, modify and share the dataset are open to everyone. Here there is technically no license.

2. **OPEN DATA COMMONS PUBLIC DOMAIN DEDICATION AND LICENSE – PDDL**

   Open Data Commons license has the same features as the Public Domain license, but the difference is the PDDL license uses a licensing mechanism to give the rights to the dataset.

3. **CREATIVE COMMONS ATTRIBUTION 4.0 INTERNATIONAL CC-BY**

   This license allows users to share and modify a dataset, but only if they give credit to the creator(s) of the dataset.

4. **COMMUNITY DATA LICENSE AGREEMENT – CDLA PERMISSIVE-2.0**

   Like most open-source licenses, this license allows users to use, modify, adapt, and share the dataset, but only if a disclaimer of warranties and liability is also included.

5. **OPEN DATA COMMONS ATTRIBUTION LICENSE - ODC-BY**

   This license allows users to share and adapt a dataset, but only if they give credit to the creator(s) of the dataset.

6. **CREATIVE COMMONS ATTRIBUTION-SHAREALIKE 4.0 INTERNATIONAL - CC-BY-SA**

   This license allows users to use, share, and adapt a dataset, but only if they give credit to the dataset and show any changes or transformations, they made to the dataset. Users might not want to use this license because they have to share the work they did on the dataset.

7. **COMMUNITY DATA LICENSE AGREEMENT – CDLA-SHARING-1.0**

   This license uses the principle of ‘copyleft’: users can use, modify, and adapt a dataset, but only if they don’t add license restrictions on the new work(s) they create with the dataset.

8. **OPEN DATA COMMONS OPEN DATABASE LICENSE - ODC-ODBL**

   This license allows users to use, share, and adapt a dataset but only if they give credit to the dataset and show any changes or transformations they make to the dataset. Users might not want to use this license because they have to share the work they did on the dataset.

9. **CREATIVE COMMONS ATTRIBUTION-NONCOMMERCIAL 4.0 INTERNATIONAL - CC BY-NC**

   This license is a restrictive license. Users can share and adapt a dataset, provided they give credit to its creator(s) and ensure that the dataset is not used for any commercial purpose.

10. **CREATIVE COMMONS ATTRIBUTION-NO DERIVATIVES 4.0 INTERNATIONAL - CC BY-ND**

    This license is also a restrictive license. Users can share a dataset if they give credit to its creator(s). This license does not allow additions, transformations, or changes to the dataset.

11. **CREATIVE COMMONS ATTRIBUTION-NONCOMMERCIAL-SHAREALIKE 4.0 INTERNATIONAL - CC BY-NC-SA**

    This license allows users to share a dataset only if they give credit to its creator(s). Users can share additions, transformations, or changes to the dataset, but they cannot use the dataset for commercial purposes.

12. **CREATIVE COMMONS ATTRIBUTION-NONCOMMERCIAL-NODERIVATIVES 4.0 INTERNATIONAL - CC BY-NC-ND**

    This license allows users to share a dataset only if they give credit to its creator(s). Users are not allowed to modify the dataset and are not allowed to use it for commercial purposes.



# Machine Learning Models – Learning from Models to Make Predictions

After watching this video, you will be able to:
- Define a machine learning model.
- Describe the different learning model types.
- Describe how to use a learning model to solve a problem.

## Machine Learning Models

Data contains a wealth of information that can be used to solve certain types of problems.

Traditional data analysis approaches can be:
- A person manually inspecting the data.
- A specialized computer program that automates human analysis.

These approaches reach their limits due to the amount of data to be analyzed or the complexity of the problem.

Machine Learning (ML) uses algorithms, also known as **models**, to identify patterns in the data.

The process by which the model learns these patterns from data is called **model training**.

Once a model is trained, it can be used to make predictions.

When the model is presented with new data, it tries to make predictions or decisions based on the patterns it has learned from past data.

## Types of Machine Learning Models

Machine Learning models can be divided into three basic classes:

1. Supervised Learning
2. Unsupervised Learning
3. Reinforcement Learning

## 1. Supervised Learning

In Supervised Learning, a human provides input data and correct outputs.

The model tries to identify relationships and dependencies between the input data and the correct output.

This type of learning comprises two types of models:

### Regression
Regression models are used to predict a numeric (or “real”) value.

**Example:**

If information is given about past home sales, such as:
- Geographic location
- Size
- Number of bedrooms
- Sales price

You can train a model to predict the estimated sales price for other homes with similar characteristics.

### Classification
Classification models are used to predict whether some information or data belongs to a category (or “class”).

**Example:**

For a set of emails along with a designation, you can classify whether they are to be considered as spam or not.

You can train an algorithm to identify unsolicited emails.

## 2. Unsupervised Learning

In Unsupervised Learning, the data is not labeled by a human.

The models must analyze the data and try to identify patterns and structure within the data based on its characteristics.

### Clustering
Clustering models are used to divide each record of a dataset into one of a similar group.

**Example:**

Providing purchase recommendations for an e-commerce store based on past shopping behavior and the content of a shopping basket.

### Anomaly Detection
Anomaly detection identifies outliers in a dataset.

**Examples:**
- Fraudulent credit card transactions.
- Suspicious online log-in attempts.

## 3. Reinforcement Learning

Reinforcement Learning is loosely based on the way human beings and other organisms learn.

**Example: Mouse in a Maze**

- If the mouse gets to the end of the maze, it gets a piece of cheese.
- This is the “reward” for completing a task.
- The mouse learns through trial and error how to get through the maze to get as much cheese as it can.

In a similar way, a reinforcement learning model learns the best set of actions to take, given its current environment, to get the most rewards over time.

This type of learning has recently been very successful in beating the best human players in games such as:
- Go
- Chess
- Popular strategy video games

## Deep Learning

Deep learning is a specialized type of machine learning.

It refers to a general set of models and techniques that loosely emulate the way the human brain solves a wide range of problems.

It is commonly used to analyze:
- Natural language (both spoken and text)
- Images
- Audio
- Video
- Time series data forecasting
- Much more

Deep learning has recently been very successful in these and other areas and hence is becoming an increasingly popular and important tool for data science.

### Requirements of Deep Learning
- Requires large datasets of labeled data to train a model.
- Is compute intensive.
- Usually requires special-purpose hardware to achieve acceptable training times.

### Deep Learning Models and Frameworks

You can build a custom Deep Learning model from scratch or use pre-trained models from public model repositories.

Deep Learning models are implemented using popular frameworks such as:
- TensorFlow
- PyTorch
- Keras

The learning frameworks provide a Python API and many support other programming languages, such as C++ and JavaScript.

### Model Zoos

You can download pre-trained state-of-the-art models from repositories commonly referred to as model zoos.

Popular model zoos include those provided by:
- TensorFlow
- PyTorch
- Keras
- ONNX

Models are also published by academic and commercial research groups.

## Building a Machine Learning Model

**Example:** Training a deep learning model to identify objects in images.

1. **Collect and Prepare Data**

   First, collect and prepare data that will be used to train a model.

   Data preparation can be a time-consuming and labor-intensive process.

2. **Label the Data**

   To train a model to detect objects in images, you need to label the raw training data.

   For example, you can draw bounding boxes around objects and label them.

3. **Build or Select a Model**

   Build a model from scratch or select an existing model that might be well suited for the task from a public or private resource.

4. **Train the Model**

   Train the model on your prepared data.

   During training, your model learns from the labeled data how to identify objects that are depicted in an image.

5. **Analyze Training Results**

   Once training has commenced, analyze the training results and repeat the process until the trained model performance meets your requirements.

6. **Deploy the Model**

   When the trained model performs as desired, deploy it to make it available to your applications.

## Key Takeaways

- Machine learning (ML) uses algorithms, also known as “models”, to identify patterns in the data.
- The process by which the model learns data patterns is called “model training”.
- Types of ML are Supervised, Unsupervised, and Reinforcement.
- Supervised learning comprises two types of models, regression and classification.
- Deep learning refers to a general set of models and techniques that loosely emulate the way the human brain solves a wide range of problems.



# The Model Asset eXchange (MAX)

After watching this video, you will be able to:
- Navigate the Model Asset eXchange from IBM.
- Explain how deep learning model-serving detects images.

## What is Model Asset eXchange (MAX)?

The Model Asset eXchange or MAX on the IBM Developer platform is a free open-source resource for deep learning models.

The tasks needed to train a model from scratch require a large amount of data, labor, time, and resources. Because of this, time to value can be quite long.

To reduce time to value, consider taking advantage of pre-trained models for certain types of problems.

These pre-trained models can be ready to use right away, or they might take less time to train.

Models are created by running data through a model using compute resources and domain expertise.

After research, evaluation, test, train, and validate steps are complete, you will have a validated model.

## Model Asset eXchange Repository

The Model Asset eXchange is a free open-source repository for ready-to-use and customizable deep-learning microservices.

These microservices are configured to use pre-trained or custom-trainable deep learning models to solve common business problems.

- These models have been fully tested.
- They can be quickly deployed in local and Cloud environments.
- All models in MAX are available under permissive open-source licenses.
- This makes it easier to use them for personal and commercial purposes, reducing the risk of legal liabilities.

## Models Available on MAX

On MAX, you can find models for a variety of domains, including:

- Object detection
- Image, audio, video, and text classification
- Named entity recognition
- Image-to-text translation
- Human pose detection
- More

## Components of a Model-Serving Microservice

Each microservice includes:

1. A pre-trained deep learning model.
2. Code that pre-processes the input before it is analyzed by the model.
3. Code that post-processes the model output.
4. A standardized public API that makes the service's functionality available to applications.

Model-serving microservices are created by running inputs through a validated model and then applying the output to a REST API.

After implement, package, document, and test steps are complete, you will have a model-serving microservice that can be sent to a local machine or a private, hybrid, or public Cloud.

## Docker

MAX model-serving microservices are built and distributed as open-source Docker images.

Docker is a container platform that makes it easy to build and deploy applications.

- The Docker image source is published on GitHub.
- It can be downloaded and customized for use in personal and commercial environments.

## Kubernetes

Use the Kubernetes open-source system to automate the deployment, scaling, and management of these Docker images.

## Red Hat OpenShift

Red Hat OpenShift is a popular enterprise-grade Kubernetes platform.

It is available on:
- IBM Cloud
- Google Cloud Platform
- Amazon Web Services
- Microsoft Azure

## Key Takeaways

- The Model Asset eXchange is a free open-source repository for ready-to-use and customizable deep-learning microservices.
- To reduce time to value, consider taking advantage of pre-trained models for certain types of problems.
- MAX model-serving microservices are built and distributed on GitHub as open-source Docker images.
- Red Hat OpenShift is a Kubernetes platform used to automate deployment, scaling, and management of microservices.


