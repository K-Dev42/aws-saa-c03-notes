## Definition
Amazon Fraud Detector is a fully managed fraud detection sevice. Identify potentially fraudulent online activities such as online payment fraud and the creation of fake accounts. 

Amazon Fraud Detector comes with the following predefined models which you'll train your data against:
- Online Fraud Insights: optimized to detect fraud when little historical data is available about the entity being evaluated, for example, a new customer registering online for a new account.

- Transaction Fraud Insights: testing fraud use cases where the entity that is being evaluated might have a history of transactions that the model can analyze to imporve prediciton accuracy. 

- Account Takeover Insights: if an account was compromised by phishing ot another type of attack

> Using the AWS SDK real-time fraud detections systems can be architected using AWS Step, Functions, Amazon Kinesis, AWS Lambda and other AWS application integration services 

### Events for models
To define an event type we need to define labels, entities, and variables 

- Entity represents who is performing the event
- Label classifies an event as fradulent or legitimate
- Variables are data points used in your model 

> Event are containers of the data and rules that will be analyzed by the model 