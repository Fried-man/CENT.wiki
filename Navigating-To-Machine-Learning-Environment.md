# Background
The beautiful thing about Azure is that there is no installations required for the machine learning environment, all the data is either stored in the Data Lake directly, stored in spark tables in the Databricks tree menu for tables, or accessible through SQL commands through a connection to our PostgreSQL server.

# First Steps
1. Launch Databricks from the resource group
2. Navigate to repos where you wish to develop
3. Before running a notebook attach a compute
4. You can now run cells and expect an output

## Demonstration
![Machine Learning Environment](https://user-images.githubusercontent.com/98774846/205800184-b0a1710a-8df1-44a3-b1df-8b879174c4fe.gif)

# Setting up a Compute Resource
1. Have Databricks launched
2. Navigate to "compute" in tree
3. Click create compute or configure an existing one

## Tips
* Multi nodes are highly preferred
* Auto Scalability is what allows our compute resources to accept the massive parameters of our models
* Workers allow us to fall back on other computer resources if one get too overloaded 2-8 is sufficient for most applications

## Demonstration
![Compute Resource](https://user-images.githubusercontent.com/98774846/205804232-ec0e9275-d3a8-4449-9d43-9b7871f13d9a.gif)

# MLflow - accessing Model Histories and Reports
1. Have Databricks launched
2. Navigate to Machine Learning from tree
3. View models - (here you can go into details/serving)
4. View model histories

## Tips
* Go to details for information about inputs and outputs of the endpoint
* Go to serving for more information about the url to connect to the model

## Demonstration
![Models](https://user-images.githubusercontent.com/98774846/205804938-3b104dec-4195-4ac1-86a5-7b90f5157550.gif)

# View Model Experiments
1. Have Databricks launched
2. Go to source of model/navigate to a model notebook
3. Click the flask
4. View metrics and runtime details

## Tips
* From these views you can reproduce model results
* We do not have to worry about re-running the model with new parameters so long as we are logging
* Logging with Sklearn is done through autologging

## Demonstration
![Exper](https://user-images.githubusercontent.com/98774846/205805288-124694b7-cab1-4160-a77d-3acaabb22778.gif)


