The article describes Maltrail trails-base format.

Maltrail has several types of bases, which contain information about signs of malicious network activity. But all of them have the same format: ```plain-text```. It is done for simplification of reading, understanding and updating its content.

## **Operational fields**

![Trails-base format](https://user-images.githubusercontent.com/7167300/193420358-0f152598-4744-45ea-b17a-2e2a174d8824.png)

1: (Required) Header field, which contains information about Maltrail's copyright and license. Applicable for all detection trails.

2: (Optional) Aliases field, which contains information about aliases, if they applicable. Useful for additional identification of malware names.

3: (Required) Body of trail, which contains information about signs of malicious network activity for specific malware.


**Note:**  ```#```-signed strings and space-lines are ignored from operations and work for comments and separators purposes respectively.

## **Optional fields**

Optional fields used to handle generic signs, that are related to specific trail.

It can can be:
- Specific part(s) of URL.
- Specific filename(s), which can increase the chance for correct identification of malware-family name.

Generally can be placed in any part of trail, but the best practice is to keep them in the end as the dedicated section(s), after all records, related to body of trail.

![Optional fields](https://user-images.githubusercontent.com/7167300/193428121-50cfef6b-b5e8-4be6-9752-cf08eca30949.png)