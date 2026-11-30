## Definition
Amazon Lex (V2) is a conversation interface service. With Lex you can build conversational voice and text chatbots

> Intergrates with AWS Lambda to connect to various AWS services 

### Components of a Bot
- Bot: performs automated tasks, the input to interact with your conversational model
    - Version: a number of version of the snapshot of your bot model
        - Alias: a lable/tag that point to a specific version of a bot
    - Language: the target language(s) that the bot can converse in eg. English, Spanish
- Intent: represents an aciton that the user want to perform
    - Sample Utterance: text how a user might request their intent
    - Slot: inputs that an intent will require of the user (can be set to zero)
        - Slot Type: defines the data type of the slot 