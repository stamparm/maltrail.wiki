The article describes Maltrail trails-base format.

Maltrail has several types of bases, which contain information about signs of malicious network activity. But all of them have the same format: ```plain-text```. It is done for simplification of reading, understanding and updating its content.

![Trails-base format](https://user-images.githubusercontent.com/7167300/193420358-0f152598-4744-45ea-b17a-2e2a174d8824.png)

1: (Required) Header field, which contains information about Maltrail's copyright and license. Applicable for all detection trails.

2: (Optional) Aliases field, which contains information about aliases, if they applicable. Useful for additional identification of malware names.

3: (Required) Body of trail, which contains information about signs of malicious network activity for specific malware.


**Note:**  ```#```-signed strings and space-lines are ignored from operations and work for comments and separators purposes respectively.