At the ``end``
***
 of your CSV, you can find the columns associated with messaging history, which also can be sent to the webhook. So it is important to understand what each column brings in order to implement integrations via webhook or upload CSV into other CRM in a correct way.

"full_messaging_history" - in this column you can see the whole messaging history with this profile, including manual messages. It may contain several chats if you had more than one with that person:
mceclip6.png

"campaign_messaging_history" - in this column you can find the messaging history of a certain campaign you exported profile(s) from:
mceclip3.png

You probably already noticed the difference in layout between the full and the campaign messaging history. That's because in the former case Convert multi-line values into single line: option was switched to No, and in the latter case it was switched to Yes before downloading:

mceclip14.png
![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c5/JPEG_example_down.jpg/350px-JPEG_example_down.jpg)

"last_sent_message_from", "last_sent_message_text" and "last_sent_message_send_at" are columns that define name of the profile from whom you received last message and when you received that message:
mceclip4.png

"last_received_message_from", "last_received_message_text" and "last_received_message_send_at" are columns that define the last message that you sent to a profile:
mceclip5.png

add_to_target_date denotes the time when the profile was added to the Queue of the Action from where you downloaded the profile (or if you download profiles from CRM, the time when the profile was added to its first campaign); result_created_at shows the time when the profile was processed, i.e. got into Processed list;
message_1_from, message_1_text, and message_1_send_at are columns that define the message sent by the action from which you downloaded the profile:

***
