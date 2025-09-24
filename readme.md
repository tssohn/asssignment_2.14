
Assignment 2.14

Answer the following:

Does SNS guarantee exactly once delivery to subscribers?

What is the purpose of the Dead-letter Queue (DLQ)? This is a feature available to SQS/SNS/EventBridge.

How would you enable a notification to your email when messages are added to the DLQ?

+++++++++++++++++++++++++++++

1. Does SNS guarantee exactly-once delivery to subscribers?
	•	No.
Amazon SNS provides at-least-once delivery, not exactly-once.
This means a subscriber may receive duplicate messages, and the application must be designed to handle idempotency (processing duplicates safely).

⸻

2. What is the purpose of the Dead-letter Queue (DLQ)?
	•	A DLQ is used to capture messages that cannot be successfully processed after a defined number of retries.
	•	Purpose:
	•	Prevents message loss.
	•	Allows you to inspect and debug problematic events.
	•	Ensures that failing messages don’t block newer ones.

⸻

3. How would you enable a notification to your email when messages are added to the DLQ?
You can set up monitoring + alerting:
	•	Use Amazon CloudWatch Alarms:
	•	Configure a CloudWatch metric (e.g., ApproximateNumberOfMessagesVisible) on the DLQ (SQS queue).
	•	Create an alarm that triggers when the message count is ≥ 1.
	•	Have the alarm publish to an SNS topic.
	•	Subscribe your email address to that SNS topic.
	•	Result: Whenever a message lands in the DLQ, you get an email.
