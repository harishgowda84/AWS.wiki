SNS
  
  SNS is a fast, flexible, fully managed push notification service.
  
  It is a web service that's coordinates and manages the delivery or sending of messages
  to subscribing endpoints or end users.
  
  Send individual messages.
  
  Sends fanout messages to large number of recipients or other distributed AWS services.
  
  Messages are published to SNS topics.
  
  Recipients subscribe to the topics.
  
  Messages sent are delivered to subscribers immediately.
  
  
  Features of SNS
     Send push messages
	 scale as you grow
	 engage audience directly or all at once
	 deliver message worldwide 
	 deliver message across various protocols
	 easily connect with other aws services like cloudwatch,SQS,S3,Lambda
	 Message delivery analysis
	 Usage based pricing
	 
	 
	 
 You can  control who can publish messages to the topic and who can subscribe to the topic
 by using access policies
 
 Publishers communicate asynchronously with subscribers by producing and sending message to the topics
 
 
 Subscribers could be aws services like
    Lambda
	SQS
	http/s
	Email
	SMS
	
 SNS topic
 
   It is a logical access point and communication channel.
   Each topic has a unique name.
   A topic is limited to 256 alphanumeric characters.
   Topic must be unique within AWS account.
   Each topic has an amazon resource name once it get's created.
   
   A topic can support subscribers and notification deliveries over various protocols.
   
   
   
 Supported delivery formats
   SMS: Notification sent to registered phone number  of the topic
   Email: Messages are sent as text email to registered email addresses.
   Email-JSON: Messages are sent as JSON messages to registered email addresses.
        This are meant for applications that can process emails.
		
   HTTP/S: Subscribers specify url as a part of their registration process. SNS messages will be sent as POST.
   SQS: SNS will enqueue messages in the specified SQS queue as the notification request.
   
   
 Reliability:
    SNS stores all topic and message information within amazon infrastruture  and datacenters
	Atleast 3 copies are stored across multiple availability zones
	 This means no single computer or network failures can render sns inaccessible.
	 
 All API calls to Amazon SNS are validated using user's AWS id and signature
  AWS user can secure their data over wire by connecting to secure SSL endpoints
  
Authenticating API calls:
   All api calls to sns are validated for the user's AWS ID and signature
   
All publishers are required to   
	 
  
 By default only topic owner can publish to the topic
 
 The owner can change permission of one or more users to publish to his topic
 
 Only subscriber with AWS ID can request permission to subscribe
 
 SNS Mobile push let's you use simple notification service to push notification 
  
  With push notifications, installed mobile applications can notify it's users immediately by sending a notification
  
  Push notification platforms, 
  
   Amazon device messaging
   Apple
   Google cloud messaging
   Windows
   Microsoft
   
   
   You can get history of SNS API calls by using Cloudtrail.
   
   API caller
   Source IP address
   Time of the call
   Request parameters
   
   Auditing,security,trouble shooting purpose
   
   
   
  
  
  
