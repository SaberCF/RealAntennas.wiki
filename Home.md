调试界面
有时候你可能会发现自己处于一种你不知道为什么会得到这种结果的状态。在这种情况下，你可能会想点开在天线规划界面最下面的“显示细节”按钮并查看弹出来的调试界面。这个界面会告诉你规划界面显示的结果在计算中用到的每一个数值。你也可以在载入的载具中打开调试GUI查看任何其他天线。这可以让你调试连接那个天线与其他任何可以与其进行配对的天线。
Sometimes you may find yourself in a situation where you don't quite understand why you are getting a specific result. In those cases you may want to enable Show Details button at the bottom of the planning GUI and look at the new debug GUI it opens. This GUI will show you the specific values being used by the planner to produce the results it reports. You can also open the debug GUI for any antenna on a loaded vessel. This will enable you to debug the connection between that antenna and any possible peer for that antenna.
如果你没有连接到目标但是天线规划告诉你在这个距离上应该可以连接的时候，你可以在这里查看一些项目。记住这里有好几个显示了调试信息的格子，同时有主端接收对等端以及对等端接收主端。你需要查看不止一个格子来确认问题出在哪里。
If you do not have a connection but the planner indicates that you should have a connection at the given distance then there are a few things you can look at here. Remember that there are blocks of debug information for both the primary receiving the peer and the peer receiving the primary. You may need to scan through more than one block to find the problem.
如果地面站的天线接收仰角过低（低于15°），那么连接可能因为大气路径衰减过大，导致没有余量而失败。这种情况很容易出现在X波段以及0余量的任务中。当（低轨的）载具到达每个地面站的较高仰角时，将表现为周期性连接与断连，每天最多断连3次。
如果你发现天体噪声占了总噪声的大部分时（6000K），那么你可能正在经历太阳干扰。你需要等到天体有更好的朝向，或者如果有足够的余量可以进行进阶的天线瞄准。
如果你发现连接有200dB的指向衰减，，那说明你的天线完全指向了错误的方向。如果你发现有不是那么离谱的指向衰减（小于20dB），那说明你的天线只是没有指向正确的方向。要解决这个问题，你需要调整天线的指向。
If the ground station receiving elevation is very low (<15 degrees) then connections with no margin may start to fail due to increased atmospheric path losses. Very apparent at X-band and above in zero margin missions. Will manifest as periodic dropouts that come and go up to 3 times a day as the spacecraft rises to a higher elevation at each DSS station.
If you see that the Body Noise component of TotalNoise is large (6000 K), then you probably are experiencing interference from the Sun. You will have to wait for a more favorable celestial alignment, or do some advanced antenna targeting if you have enough margin.
If you see that a connection has a pointing loss of 200 dB, then you have antennas which are pointed in entirely the wrong direction. If you see a more tame pointing loss (<20 dB), then the antennas are simply pointed in kindof the wrong direction. To resolve these cases you should fix the antenna targeting.
以下是其中最重要的一些细节。
Here's some tidbits of wisdom from the most important bits of this.
最小链路 Eb/N0告诉了你，你离你的失联边界还有多远的距离。如果这个数字大于0，说明我们还有信噪比可以花，还可以在更远的距离上进行连接。
有效速率是编码率（0.87）与带宽（4 Hz）相乘得到的最小速率再乘以2的次方。我们的理论速率860来自于我们目前的距离需要5次速率减半（速率减半次数：5）。总剩余的速率减半次数为（2*科技等级+3）次。
这里我们有24.6的最小链路 Eb/N0，然后理论速率除以有效速率是256=2^8。这说明我们距离失联还有8次速率减半。
每次我们将距离翻倍后，所接收到的信号就会降低6dB。而每次速率减半后可以补回来3dB。所以剩下的8次速率减半可以让我们的距离翻倍4次（2^4）。所以我们将会在离2^4 * 5.38兆米（Mm）的不远处失联。这个距离不会再远多少了，因为我们用8次速率减半所换来的4次距离翻倍使我们剩下的最小链路 Eb/N0只剩下了0.6.
记住，更高的科技等级可以让你有更多次的速率减半。
The Min Link EB/N0 tells you how close to the edge of your connection range you are. If this number is >0 then we have signal to noise ratio to spare and can go further with the connection.
The valid rates are powers of two multiplied by the minimum rate which is the product of encoder rate (0.87) with bandwidth (4 Hz). Our achieved rate of 860 is coming from the five bandwidth halvings we need at this distance (Steps: 5). The number of bandwidth halvings remaining is 2*TL+3-Steps.
Here we have a Min Link EB/N0 of 24.6 and the achieved rate over the minimum rate is 256=2^8. That means we have eight more bandwidth halvings to go before everything falls apart.
Every time we double the distance the received signal will drop by 6 dB. Each bandwidth halving will buy 3 dB back. The eight bandwidth halvings remaining is equivalent to doubling the distance four times (2^4). So we know we'll have connection out to a little past 2^4 * 5.38 Mm. But not very far past that because those four distance doublings we bought with eight bandwidth halvings leaves us with a Min Link Eb/N0 of 0.6.
Remember that higher TL antennas will get you more bandwidth halvings.