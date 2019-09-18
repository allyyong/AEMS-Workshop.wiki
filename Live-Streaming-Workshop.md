**Architecture Overview**

In this workshop, we will learn how to create a live stream video with MediaLive and MediaPackage. 

![Architecture](https://user-images.githubusercontent.com/55482973/65131526-f464a500-da31-11e9-8f2c-e961b10966b0.png)



**Creating MediaLive RTMP Input**
1. Create a RTMP (push) input on MediaLive.
![RTMP Input](https://user-images.githubusercontent.com/55482973/65132014-ca5fb280-da32-11e9-9581-5cc2d241da8c.png)

2. Input security group enables user to limit a certain range of IP address to send inputs to MediaLive. For this workshop, enter `0.0.0.0/0` 

3. Enter application name and instance for both Destination A and B. For this workshop, we will enter:

`Application name: live`

`Instance: stream`

4. Click Create. The input RTMP endpoints will be created. Note down the rtmp address URL, you will need this address to stream from OBS software.

![RTMP Url](https://user-images.githubusercontent.com/55482973/65132182-1d396a00-da33-11e9-9f6d-7eb85b12c6fa.png)

