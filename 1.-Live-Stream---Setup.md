### Architecture Overview

In this workshop, we will learn how to create a live stream video with MediaLive and MediaPackage. 

![Architecture](https://user-images.githubusercontent.com/55482973/65131526-f464a500-da31-11e9-8f2c-e961b10966b0.png)



### (A) Creating MediaLive RTMP Input
1. Create a RTMP (push) input on MediaLive.
![RTMP Input](https://user-images.githubusercontent.com/55482973/65132014-ca5fb280-da32-11e9-9581-5cc2d241da8c.png)

2. Input security group enables user to limit a certain range of IP address to send inputs to MediaLive. For this workshop, enter `0.0.0.0/0` 

3. Enter application name and instance for both Destination A and B. For this workshop, we will enter:

`Application name: live`

`Instance: stream`

4. Click Create. The input RTMP endpoints will be created. Note down the rtmp address URL, you will need this address to stream from OBS software.

![RTMP Url](https://user-images.githubusercontent.com/55482973/65132182-1d396a00-da33-11e9-9f6d-7eb85b12c6fa.png)

### (B) Create a MediaPackage Channel

1. On MediaPackage page, click on Create. Enter the channel ID and description. 

![MediaPackage Channel](https://user-images.githubusercontent.com/55482973/65132872-3858a980-da34-11e9-9792-10a47e4fc28c.png)

2. Select `Create a Cloudfront distribution for this channel`. This will create Cloudfront endpoints automatically for each of the playback endpoint you create.

3. Once you click on Create, two inputs will URL will be generated. Note down the Channel ID. You will need this information to configure the MediaLive outputs.

### (C) Create a MediaLive Channel

1. On MediaLive page, click on Create Channel. Enter the channel name. If you are a first time user of MediaLive, you can select `Create role from Template`. Else, you can select an existing role. Select the input created above to this channel.

![ML-create](https://user-images.githubusercontent.com/55482973/65133615-7f936a00-da35-11e9-8261-b4d29e2d3b23.png)

2. Under Channel Template, choose `Live Event - MediaPackage` as the channel template.

![Channel Template](https://user-images.githubusercontent.com/55482973/65133800-dbf68980-da35-11e9-9411-89926f895914.png)

3. Click on `1. HD (MediaPackage)` under Output groups and run through the settings of each profile. 

4. Enter the MediaPackage channel ID created into the field. 

![channelid](https://user-images.githubusercontent.com/55482973/65134206-7787fa00-da36-11e9-86ee-334e2d7df32a.png)

5. Click on `Create Channel`. Once the channel is created and in Idle mode, click on `Start` and wait for the channel status to change to `Running`

### (D) Create a RTMP stream from OBS 

1. Open OBS software on you PC. Select your choice of Sources on OBS

2. Click on Settings → Stream. Enter the RTMP push address created in (A)
 Note: Stream key of OBS = Instance name of MediaLive.

![OBS](https://user-images.githubusercontent.com/55482973/65134631-2d534880-da37-11e9-91c8-9ba9a8447f93.png)

3. Click on Start Streaming to start streaming to MediaLive.

