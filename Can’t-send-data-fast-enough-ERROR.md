To check try one or both of these :)

When you aren’t streaming music, run a speed test on your connection ( http://www.speedtest.net), select a location near you and check to see what you upload and download speeds are. Ideally you should have at least 200kbits available for a 128kbits stream.

Try pinging the shoutcast server and see what the response time is. In Windows, click Start > Run > cmd to open command prompt. Then type ping followed byt the ip address of the server in the dos window, example ping 75.126.100.42 Ideally the ping should be lower than 200ms. 
If the ping is higher than around 100ms, you might like to try this. In SAM, Click Config > Audio Mixer Pipeline. Then Click the “Air Out” button. On that new window you have Buffer settings. Set the packets to 15 and increase the Packet time, this may be enough to overcome the latency between your connection and the server
