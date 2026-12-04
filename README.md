# IBM_Data_Science_Course
# Categories of Data Science Tools

## 1. Data Science Task Categories

### 1.1 Data Management
Data Management is the process of collecting, persisting (storing), and retrieving data securely, efficiently, and cost-effectively.

Data can be collected from different sources, such as Twitter, Flipkart, media, and sensors. The collected data is stored in persistent storage for future use.

### 1.2 Data Integration and Transformation

Data Integration and Transformation is the process of Extracting, Transforming, and Loading data. This process is called **ETL**.

**ETL Process:**

- **Extract:** Extract data from different repositories, such as databases, data cubes, and flat files.
- **Transform:** Transform the values, structure, and format of data.
- **Load:** Load the transformed data into a central repository.

**Data Warehouse:** A central repository used to collect and store massive amounts of data for data analysis.

### 1.3 Data Visualization

Data Visualization is the graphical representation of data and information using charts, plots, maps, and animations.

**Types of Data Visualization:**

- **Bar Chart:** Compares the size of different components.
- **Treemap:** Displays hierarchical data.
- **Line Chart:** Plots data points over time.
- **Map Chart:** Displays data according to geographical locations.

### 1.4 Model Building

Model Building is the process of training data and analyzing patterns using Machine Learning algorithms.

The system learns to make predictions or decisions and can use the trained model to predict new, unseen data.

### 1.5 Model Deployment

Model Deployment is the process of integrating a developed model into a production environment.

A Machine Learning model is made available to third-party applications through APIs.

**API (Application Programming Interface):** Allows third-party applications to communicate with and use a deployed model.

### 1.6 Model Monitoring and Assessment

Model Monitoring and Assessment involve continuous quality checks to ensure a model's accuracy, fairness, and robustness.

- **Model Monitoring:** Tracks the performance of deployed models in a production environment.
- **Model Assessment:** Evaluates model performance using metrics such as F1 Score, True Positive Rate, and Sum of Squared Error (SSE).

---

## 2. Code Asset Management

Code Asset Management provides a unified view for managing an inventory of code assets.

It helps developers update code, fix bugs, improve features, and manage changes through version control.

**Version Control:** A system used to track and manage changes to a software project's code.

**Centralized Repository:** A shared location where team members can upload, edit, and manage code files.

**Collaboration:** Allows different developers to share and update the same project.

---

## 3. Data Asset Management (DAM)

Data Asset Management, also called Digital Asset Management (DAM), is the process of organizing and managing important data collected from different sources.

It helps store and organize images, videos, text, and other data in a central location.

DAM platforms support:

- Versioning
- Collaboration
- Replication
- Backup
- Access Rights Management

---

## 4. Development Environment (IDE)

IDE stands for **Integrated Development Environment**.

It provides a workspace and tools to:

- Develop source code
- Implement programs
- Execute code
- Test and simulate code
- Deploy source code

IDEs also provide testing and simulation tools to understand how code will behave after deployment.

---

## 5. Execution Environment

An Execution Environment provides libraries to compile source code and system resources to execute and verify code.

Cloud-based execution environments are not tied to specific hardware or software.

They provide tools for:

- Data Preprocessing
- Model Training
- Model Deployment

---

## 6. Integrated Visual Tools

Fully integrated visual tools cover different Data Science tooling components and can be used to develop Machine Learning and Deep Learning models.

# Open-Source Tools for Data Science – Part 1

## 1. Open-Source Data Management Tools

Data management tools are used to store, organize, and retrieve data.

### 1.1 Relational Databases
- **MySQL:** An open-source relational database management system.
- **PostgreSQL:** An open-source relational database system.

### 1.2 NoSQL Databases
- **MongoDB:** A NoSQL database.
- **Apache CouchDB:** A document-oriented NoSQL database.
- **Apache Cassandra:** A NoSQL database.

### 1.3 File-Based and Cloud File Systems
- **Hadoop File System (HDFS):** A distributed file system.
- **Ceph:** A cloud-based file system.

### 1.4 Elasticsearch
- Stores text data.
- Creates search indexes for fast document retrieval.

## 2. Open-Source Data Integration and Transformation Tools

Data integration and transformation tools are used to collect, combine, clean, and transform data.

### 2.1 ETL and ELT

- **ETL (Extract, Transform, Load):** Data is extracted from different sources, transformed, and then loaded into a destination.
- **ELT (Extract, Load, Transform):** Data is extracted and loaded first. Transformation is performed afterward by a data engineer or data scientist.

Another term used for this process is **Data Refinery and Cleansing**.

### 2.2 Common Tools

- **Apache Airflow:** Originally created by Airbnb.
- **Kubeflow:** Allows data science pipelines to run on Kubernetes.
- **Apache Kafka:** Originally developed at LinkedIn.
- **Apache NiFi:** Provides a visual editor for data integration.
- **Apache SparkSQL:** Supports ANSI SQL and scales across large computing clusters.
- **Node-RED:** Provides a visual editor and consumes very few resources. It can run on small devices such as Raspberry Pi.

## 3. Open-Source Data Visualization Tools

Data visualization tools present data through graphical representations.

There are two approaches:
- **Programming libraries:** Require writing code to create visualizations.
- **Tools with user interfaces:** Provide graphical interfaces for creating visualizations.

### 3.1 Visualization Tools

- **PixieDust:** A Python library with a user interface that makes plotting easier.
- **Hue:** Creates visualizations from SQL queries.
- **Kibana:** A web application for data exploration and visualization. It uses Elasticsearch as its data provider.
- **Apache Superset:** A web application for data exploration and visualization.

## 4. Open-Source Model Deployment Tools

Model deployment makes a trained machine learning model available to other developers and applications. A model can be exposed through an API.

### 4.1 Apache PredictionIO
- Supports Apache Spark ML models for deployment.
- Support for other libraries was planned.

### 4.2 Seldon
- Supports frameworks such as TensorFlow, Apache Spark ML, R, and Scikit-learn.
- Can run on Kubernetes and Red Hat OpenShift.

### 4.3 MLeap
- Used to deploy Apache Spark ML models.

### 4.4 TensorFlow Serving
- Serves trained TensorFlow models.

### 4.5 TensorFlow Lite
- Allows TensorFlow models to run on embedded devices such as Raspberry Pi and smartphones.

### 4.6 TensorFlow.js
- Allows TensorFlow models to run in web browsers.

## 5. Open-Source Model Monitoring and Assessment Tools

Model monitoring tracks the performance of deployed machine learning models as new data arrives. It helps identify when models become outdated.

### 5.1 ModelDB
- A machine learning model metadata database.
- Stores and allows querying of model information.
- Supports Apache Spark ML Pipelines and Scikit-learn.

### 5.2 Prometheus
- A general-purpose monitoring tool.
- Can also be used for machine learning model monitoring.

### 5.3 IBM AI Fairness 360
- Detects and helps mitigate bias in machine learning models.
- Focuses on bias against protected groups, such as gender or race.

### 5.4 IBM Adversarial Robustness 360 Toolbox
- Detects vulnerabilities against adversarial attacks.
- Helps make machine learning models more robust against manipulated data.

### 5.5 IBM AI Explainability 360
- Helps explain machine learning model decisions.
- Finds similar examples in a dataset for manual comparison.
- Can train a simpler machine learning model to explain the contribution of different input variables to the final decision.

## 6. Open-Source Code Asset Management Tools

Code asset management is also known as **Version Management** or **Version Control**.

### 6.1 Git
- Git is the de facto standard for code asset management.
- Tracks and manages changes in source code.

### 6.2 GitHub
- A popular platform built around Git.
- Supports code hosting and collaboration.

### 6.3 GitLab
- An open-source platform built around Git.
- Can be hosted and managed on your own infrastructure.

### 6.4 Bitbucket
- Another platform for Git-based code management.

## 7. Open-Source Data Asset Management Tools

Data asset management is also known as **Data Governance** or **Data Lineage**.

It is important in enterprise-level data science. Data should be versioned and annotated with metadata.

### 7.1 Apache Atlas
- Supports data asset management.
- Helps manage metadata and data governance.

### 7.2 ODPi Egeria
- Managed through the Linux Foundation.
- Provides an open ecosystem.
- Offers open APIs, types, and interchange protocols.
- Allows metadata repositories to share and exchange data.

### 7.3 Kylo
- An open-source data management software platform.
- Provides extensive support for data asset management tasks.

## 4. Open-Source Model Development Tools

IBM provides different tools and platforms for developing, training, and managing machine learning models.

### 4.1 IBM Watson Studio
- An integrated environment for developing, training, and deploying machine learning models.
- Supports multiple programming languages and frameworks, including Python, R, and TensorFlow.
- Provides collaboration features and data preparation tools.
- Offers different model deployment options.

### 4.2 IBM AutoAI
- A feature available within IBM Watson Studio.
- Automates the machine learning model-building process.
- Explores different algorithms and hyperparameters.
- Helps identify a suitable model for a given dataset.

### 4.3 IBM Watson Machine Learning
- Available as a service on the IBM Cloud platform.
- Supports scalable training and deployment of machine learning models.
- Supports popular frameworks such as TensorFlow, PyTorch, and Scikit-learn.
- Provides APIs to integrate models with other applications.

### 4.4 IBM Watson OpenScale
- A platform for monitoring and managing AI models in production.
- Helps ensure model fairness and explainability.
- Supports bias detection and mitigation.
- Provides insights into model performance and drift over time.

  # Open-Source Tools for Data Science – Part 2

## 1. Development Environments

Development environments provide tools for writing, executing, testing, and visualizing code in data science.

### 1.1 Jupyter Notebook
- Jupyter was originally developed for interactive Python programming.
- It now supports more than 100 programming languages through kernels.
- Kernels provide the execution environment for different programming languages.
- Jupyter Notebook combines documentation, code, code output, shell commands, and visualizations in a single document.

### 1.2 JupyterLab
- JupyterLab is the next-generation version of Jupyter Notebook.
- It has a modern and modular architecture.
- It allows users to open different types of files, including notebooks, data files, and terminals.
- Users can arrange these files and tools together on a single workspace.
- It is expected to replace the traditional Jupyter Notebook in the long term.

### 1.3 Apache Zeppelin
- Apache Zeppelin was inspired by Jupyter Notebook.
- It provides a similar interactive programming experience.
- It has integrated plotting capabilities.
- Users can create plots without writing additional plotting code.
- Its capabilities can be extended using additional libraries.

### 1.4 RStudio
- RStudio is one of the oldest development environments for statistics and data science.
- It originated in 2011.
- It mainly supports R and its associated libraries.
- Python development is also possible in the R environment.
- It integrates programming, execution, debugging, remote data access, data exploration, and visualization into one tool.

### 1.5 Spyder
- Spyder is a Python development environment.
- It tries to provide functionality similar to RStudio for Python users.
- It integrates code, documentation, and visualizations into a single workspace.
- Although it does not provide all the functionality of RStudio, it is considered an alternative.
- Jupyter is more widely used in the Python data science world.

## 2. Cluster Execution Environments

Sometimes data cannot fit into a single computer's storage or main memory. Cluster execution environments allow data processing across multiple computers.

### 2.1 Apache Spark
- Apache Spark is one of the most popular Apache projects.
- It is widely used across different industries, including Fortune 500 companies.
- Its key feature is linear scalability.
- If the number of servers in a cluster is doubled, performance roughly doubles.
- It is a batch data processing engine that can process large amounts of data.

### 2.2 Apache Flink
- Apache Flink was developed after Apache Spark gained popularity.
- It mainly focuses on stream processing.
- It is designed to process real-time data streams.
- Both Apache Spark and Apache Flink support batch and stream processing.

### 2.3 Ray
- Ray is a newer execution environment for data science.
- It focuses on large-scale deep learning model training.

## 3. Fully Integrated Visual Data Science Tools

These tools provide visual interfaces and allow users to perform important data science tasks without requiring programming knowledge.

They support tasks such as:
- Data integration and transformation
- Data visualization
- Model building

### 3.1 KNIME
- KNIME originated at the University of Konstanz in 2004.
- It provides a visual user interface with drag-and-drop capabilities.
- It has built-in data visualization features.
- Its functionality can be extended using R and Python.
- It also provides connectors to Apache Spark.

### 3.2 Orange
- Orange is another visual data science tool.
- It is less flexible than KNIME.
- It is easier to use.

  # Open-Source Tools for Data Scientists

## Data Management Tools

1. MySQL
2. PostgreSQL
3. MongoDB
4. Apache CouchDB
5. Apache Cassandra
6. Hadoop Distributed File System (HDFS)
7. Ceph
8. Elasticsearch

   # Open-Source Tools for Data Scientists

## Development Environment Tools

1. Jupyter
2. PyCharm
3. RStudio
4. Spyder
5. Microsoft Visual Studio
6. Anaconda Navigator

# Open-Source Tools for Data Scientists

## Data Integration and Transformation Tools

1. Spark SQL
2. Kubeflow
3. Node-RED
4. Airflow
5. NiFi
6. Kafka

## Data Visualization Tools

1. PixieDust
2. Kibana
3. Hue
4. Apache Superset

## Model Deployment Tools

1. PredictionIO
2. Seldon
3. Kubernetes
4. OpenShift
5. MLeap
6. TensorFlow Serving
7. TensorFlow Lite
8. TensorFlow.js

## Model Monitoring and Assessment Tools

1. AI Fairness 360
2. AI Explainability 360
3. Adversarial Robustness 360
4. Prometheus
5. ModelDB

## Code Asset Management Tools

1. Git
2. GitHub
3. Bitbucket
4. GitLab


## Data Asset Management Tools

1. Atlas
2. Egeria
3. Kylo

# Commercial Tools for Data Science

## 1. Commercial Data Management Tools

1. Oracle Database
2. Microsoft SQL Server
3. IBM Db2

## 2. Commercial Data Integration and Transformation Tools

1. Informatica PowerCenter
2. IBM InfoSphere DataStage
3. SAP
4. Oracle
5. SAS
6. Talend
7. Microsoft
8. Watson Studio Desktop (Data Refinery)

## 3. Commercial Data Visualization Tools

1. Tableau
2. Microsoft Power BI
3. IBM Cognos Analytics
4. Watson Studio Desktop

## 4. Commercial Model Building Tools

1. SPSS Modeler
2. SAS Enterprise Miner

SPSS Modeler is also available in Watson Studio Desktop.

## 5. Commercial Model Deployment Tools

1. SPSS Collaboration and Deployment Services

**Predictive Model Markup Language (PMML):**
- SPSS Modeler supports exporting models in PMML format.
- PMML allows other commercial and open-source software packages to read exported models.

## 6. Model Monitoring Tools

- Relevant commercial model monitoring tools are currently not available.
- Open-source tools are the first choice for model monitoring.

## 7. Code Asset Management Tools

- Open-source tools are the industry standard for code asset management.
- Git and GitHub are widely used.

## 8. Commercial Data Asset Management Tools

1. Informatica Enterprise Data Governance
2. IBM Information Governance Catalog

### IBM Information Governance Catalog Features

- **Data Dictionary:** Helps discover data assets.
- **Data Steward / Data Owner:** Each data asset is assigned to a responsible person who can be contacted.
- **Data Lineage:** Tracks the transformation steps and identifies the original source data.
- **Rules and Policies:** Supports data privacy and data retention requirements.

## 9. Commercial Development Environment

### Watson Studio

- A fully integrated development environment for data scientists.
- Available in cloud and desktop versions.

### Watson Studio Desktop

- Combines Jupyter Notebooks with graphical tools.
- Includes tools to support data science activities.
- Provides Data Refinery for data integration and transformation.

## 10. Fully Integrated Commercial Data Science Tools

### 10.1 Watson Studio with Watson OpenScale
- Covers the complete data science life cycle.
- Combines different data science tasks and tools.
- Can be deployed in a local data center.
- Supports deployment on Kubernetes and Red Hat OpenShift.

### 10.2 H2O Driverless AI
- A fully integrated commercial tool.
- Covers the complete data science life cycle.
  # Cloud-Based Tools for Data Science

## 1. Fully Integrated Cloud Platforms

Cloud platforms integrate multiple data science tasks into a single environment. They use compute clusters consisting of multiple server machines for large-scale execution of data science workflows.

### 1.1 IBM Watson Studio and Watson OpenScale
- Cover the complete development life cycle for data science, machine learning, and AI tasks.
- Provide integrated tools for different stages of the data science life cycle.

### 1.2 Microsoft Azure Machine Learning
- A fully cloud-hosted platform.
- Supports the complete development life cycle of data science, machine learning, and AI tasks.

### 1.3 H2O Driverless AI
- A product that can be downloaded and installed.
- Supports one-click deployment on standard cloud service providers.
- The cloud provider does not manage its operations and maintenance like a PaaS or SaaS platform.

## 2. Cloud-Based Data Management Tools

Cloud-based data management tools allow cloud providers to operate databases and handle operational tasks such as backup, updates, installation, and scaling.

### 2.1 Amazon Web Services DynamoDB
- A NoSQL database service.
- Supports key-value and document store formats.
- Uses JSON as a prominent document data structure.

### 2.2 IBM Cloudant
- A database-as-a-service offering.
- Based on the open-source Apache CouchDB.
- Supports application migration to another CouchDB server without changing the application.

### 2.3 IBM Db2 as a Service
- A commercial database available as a cloud service.
- Reduces the user's operational responsibilities.

## 3. Cloud-Based Data Integration and Transformation Tools

These tools support ETL (Extract, Transform, Load) and ELT (Extract, Load, Transform) processes.

### 3.1 Informatica Cloud Data Integration
- A widely used commercial cloud data integration tool.

### 3.2 IBM Data Refinery
- Part of IBM Watson Studio.
- Transforms large amounts of raw data into quality, usable information.
- Provides a spreadsheet-like user interface.

## 4. Cloud-Based Data Visualization Tools

Cloud data visualization tools help users explore data and create visual reports and visual representations.

### 4.1 Datameer
- A cloud-based data visualization tool.

### 4.2 IBM Cognos Business Intelligence
- IBM's Cognos Business Intelligence suite is available as a cloud solution.

### 4.3 IBM Data Refinery
- Provides data exploration and visualization functionality in Watson Studio.

### 4.4 Data Visualization Types in Watson Studio

1. **3D Bar Chart:** Displays a target value based on two other values using three dimensions.
2. **Hierarchical Edge Bundling:** Shows correlations and affiliations between entities.
3. **Bar Chart:** Represents data using rectangular bars.
4. **2D Scatter Plot with Heat Map:** Displays two data fields with different color intensities.
5. **Treemap:** Shows the distribution of subsets within a set.
6. **Pie Chart:** Shows the distribution of subsets in a non-hierarchical manner.
7. **Word Cloud:** Highlights significant terms in a document collection.

## 5. Cloud-Based Model Building Tools

### 5.1 Watson Machine Learning
- A cloud service for training and building machine learning models.
- Supports different open-source libraries.

### 5.2 Google AI Platform Training
- Google's cloud service for model training.

## 6. Cloud-Based Model Deployment Tools

### 6.1 SPSS Collaboration and Deployment Services
- Used to deploy assets created by the SPSS software tools suite.

### 6.2 Predictive Model Markup Language (PMML)
- SPSS Modeler supports exporting models in PMML format.
- Other commercial and open-source software packages can read PMML models.

### 6.3 Watson Machine Learning
- Deploys machine learning models.
- Makes deployed models available to consumers through a REST interface.

## 7. Cloud-Based Model Monitoring Tools

### 7.1 Amazon SageMaker Model Monitor
- Continuously monitors deployed machine learning and deep learning models.

### 7.2 Watson OpenScale
- Supports monitoring of deployed models.
- Works with Watson Studio to cover the data science life cycle.
