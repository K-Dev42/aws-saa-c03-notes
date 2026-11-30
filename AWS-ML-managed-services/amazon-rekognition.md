## Definition
Amazon Rekognition is an image and video recognition service. Analyze images and videos to detect and label objects, people, celebrities. 

Amazon Rekognition has the following prebuilt models:
- Object Detection
- Face Detection
- Searching Faces in Connection
- People pathing
... 

Image requirements
- Jpg or pngs
- Base 64 encoding when passed via the HTTP API
    - AWS SDKs for Java, Javascript, Python and PHP will automatically base64 encoded
- Can access images from S3 bucket 

> Amazon Rekognition Custom Lables can identify the objects, logos, and scences in images that are specific to your business needs