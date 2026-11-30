## Definition
Amazon Personalize is a real-time recommendation service. Same technology used to make product recommendations to customers shopping on the Amazon platform

### Components
- Dataset Group: A container organizing related datasets and personalization resources
- Datasets: Information used to train the recommendation model
- Schema: Defines the structure and data types of your dataset
- Recipe: A predefined machine learning algorithm or apporach
- Solution: Configuration for training a custom recommendation model using a recipe
- Event tracker: Receives new user activity, such as clicks and pruchases
- Filter: Rules that include or exclude certain recommendations 
- Campaign: Deploys a trained custom solution version so application can request real-time recommendations 

### Execution
The steps needed to set up this service:
1. Create a data set group
2. Upload your data set to your data group (csv files)
    - You will provide multiple data sets
        - User Item Interaction Data
        - User Data
        - Item Data 
    - You will need to provide a json schema mapping for the CSV files
    - Reference that dataset location from an S3 object location
3. Solutions and Recipes allows you to finetune your model
    - Solutions help generate recommendations
    - Recipe is a predefined AWS algorithm
4. Event Trackers: using the ingestion SDK you can track user events and feed them to your solution
5. Filters: allows you to remove certain items from your recommendations based on rules 
Launch a Campaign to allow your applications to get recommendations from your solutions 