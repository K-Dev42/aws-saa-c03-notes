## Definition
Amazon Kendra is an enterprise machine learning search engine service. Uses natural language to suggest answers to questions instead of just simple keyword maching 

> Instead of keyword-based search, Amazon Kendra uses semantic and contextual understanding capabilities to a search query. It's like interacting with a human

Amazon Lex chatbot can be used as an interface to Amazon Kendra

Amazon Kendra has the following components:
- Index: a table that holds the index of your documents to make it searchable
- Data source: where your documents are stored eg. S3, Postgres, etc and you need to define a schema
    - Data Source Template Schemas: AWS provides around 40 schema templates for common AWS services or third-party cloud storage services
- Document Addition API: an API to add documents directly to an index 



Kendra has two versions which provides all features but with different limitations
- Developer Edition
- Enterpise Edition