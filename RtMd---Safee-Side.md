Safee has a small part in the RtMD part. Here it is:
- The tracking admin gives the license to a partner.
- The partner gives the license to a company.
- When the license is added to a company, the Pipeline starts sending the messages to Kakfa. All messages for different companies are being published to the same topic in Kafka.
- Every message has the company UUID to recognize what company will receive this message.