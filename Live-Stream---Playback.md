### Create Playback Endpoints On MediaPackage
In this session, we will learn to create different endpoints with MediaPackage. 

1. On MediaPackage, click on the Channel created in previous step 

**Endpoint A: Clear HLS Stream**
1. Create HLS endpoint with default settings
2. Verify playback of MediaPackage URL and Cloudfront URL in MediaPackage player or other supported HLS players.

**Endpoint B: Clear DASH Stream**
1. Create a DASH endpoint with default settings.
2. Verify playback of MediaPackage URL and Cloudfront URL with DASH reference player: DASH player https://reference.dashif.org/dash.js/v2.9.1/samples/dash-if-reference-player/index.html

**Endpoint C: Clear CMAF HLS Stream**
1. Create CMAF endpoint with default settings.
2. Verify playback of MediaPackage URL and Cloudfront URL in MediaPackage player or other supported HLS players.

**Endpoint D: HLS Stream with Time Delay**
1. Create HLS stream
2. Enable Time Delay option and enter 20 (sec) in the field
3. Verify playback of MediaPackage URL and Cloudfront URL in MediaPackage player or other supported HLS players.

**Endpoint E: HLS Stream With Time-shifted viewing**
1. Create HLS stream
2. Enable Startover option and enter 600 (sec) in the field
3. Verify playback of live MediaPackage URL and Cloudfront URL in MediaPackage player or other supported HLS players.
4. Amend the URL with Start/End time in the following format: `https://15bcd044c531aa99.mediapackage.ap-northeast-1.amazonaws.com/out/v1/5cfc4ded755245f0a75bc1c5984cdcaa/index.m3u8?start=2019-09-06T18:14:00+08:00&end=2019-09-06T18:14:30+08:00`
5. Verify playback of time-shifted MediaPackage URL and Cloudfront URL in MediaPackage player or other supported HLS players.

### Homework - DRM with SPEKE
At your own time, learn how to create an encrypted video stream with MediaPackage.
This link https://github.com/awslabs/speke-reference-server contains a sample SPEKE reference server that you can deploy with Cloudformation and exchange keys with MediaPackage.






