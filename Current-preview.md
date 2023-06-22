I thought I would create this page to document the progress I am making with this ai spongebob app. I will edit this document frequently and add new entries to show how it is going.

## 22-06-2023

- The characters now talk to eachother without user input (except for when you click the "Start talking!" button)
- The characters now look the character talking

This was a decent challenge, because the client should request the new data only when the current audio track has finished! And the server should keep track of what line they are on for each subsequent request.

[![thumbnail](https://img.youtube.com/vi/-I1Vgrm7_Qk/0.jpg)](https://www.youtube.com/watch?v=-I1Vgrm7_Qk)

## 20-06-2023

- I created a new utils package which will be home to reusable units of javascript code.
- I migrated the audio downloading to tRPC instead of express. Unfortunately, express was a bit more efficient with the audio download but I wanted to keep as many queries using tRPC as possible.
- Audio now plays in the browser, rather than downloading a WAV.
- I also set up websockets, which when you send a query to fetch the voice audio for a character, a websocket packet is sent to the 3d client so the camera can respond to who is talking.

[![thumbnail](https://img.youtube.com/vi/nTCueTCOVss/0.jpg)](https://www.youtube.com/watch?v=nTCueTCOVss)

## 19-06-2023

So far, I have added OpenAI, voice synthesis and a 3D environment with some example movements. Check out the video below to see how it is going!

[![thumbnail](https://img.youtube.com/vi/nBUJyjqHmpQ/0.jpg)](https://www.youtube.com/watch?v=nBUJyjqHmpQ)

As you can see there's a lot to iron out, and the code is a bit shabby but it's coming along. :)

