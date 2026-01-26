## Setting up SimpleVoice-Geyser

1. Go to https://github.com/TheodoreMeyer/SimpleVoice-Geyser/releases

2. Download the latest version for your platform (or whatever version you want)
     a. -Dev versions are not recommended and are NOT for productional use.

3. Make sure you have Simple Voice Chat set up on your server.
     a. https://github.com/henkelmax/simple-voice-chat

4. Set up the plugin configs to your liking.

   a. server.port: 8080(default)- port the server will use to run the interface on.

   b. debug: false(default), whether to enable more debug logging
   
   c. client.vctimeout: disabled by developer

5. Restart the server (Do NOT use /reload)

6. Congrats! The Plugin is now ready for use!

## Players using it
1. Join the server and use /svg pswd [password between 5 and 20 characters].

2. They may now join the Address made (same address as server, server.port is port) to join vc.

NOTE: Players have up to configured amount of time to join the server after clicking join in the Web Page. Currently you have to wait that time to join the vc too.

NOTE: I will NOT provide the certificate required to make your connection https:// or wss://. Players connecting will automatically use http:// and ws:// for their connection.

NOTE: Audio is not currently encrypted, and is planned to be changed in the future.