## Bare Minimum JSON Video

```json
{
    "scenes": [
        {
            "html": "<html><body></body></html>",
            "speech": "",
            "duration": "auto",
            "comment": "Scene 1"
        },
		{
            "html": "<html><body></body></html>",
            "speech": "",
            "duration": "auto",
            "comment": "Scene 2"
        },
		{
            "html": "<html><body></body></html>",
            "speech": "",
            "duration": "auto",
            "comment": "Scene 3"
        }
    ],
    "audio": "data:audio/mpeg;base64,"
}
```

## Prototyping Links
- [https://video-examples.vercel.app/](https://video-examples.vercel.app/)
- [https://aistudio.google.com/](https://aistudio.google.com/)

## Base64 Tools
- [Image to base64](https://base64.guru/converter/encode/image)
- [Audio to base64](https://base64.guru/converter/encode/audio)

## Audio Generation
- Audio Generation Agents: [https://audio-orchestrator-service-631856927933.us-central1.run.app/](https://audio-orchestrator-service-631856927933.us-central1.run.app/)
  - If you don't want to share chat histories: use `https://audio-orchestrator-service-631856927933.us-central1.run.app/dev-ui/?app=audio_orchestrator_agent&userId=user` and change `&userId=user` to `&userId={yourName}`
- [Overview Video](https://www.loom.com/share/0b2e539aab024f8d82d6b0ace580736e)

## Overview Videos

- If all you're curious about is "what kinds of videos are folks making? What's the cool stuff?", then here's an [overview of just the videos themselves](https://www.loom.com/share/24ef73e6bc5242498451e68a8be98b95) that we've been able to produce in this system. Key links in the video:
  - https://video-examples.vercel.app/
- If you are further intrigued about the underlying structure and wondering "wait - so what are these videos themselves? They're just text somehow? How does that work?", then [this overview of the json-video format is for you](https://www.loom.com/share/0686e56f03a6437aa614c3d132e1516a). It also includes tips on how to start making some proof of concept videos on your own using AI, but stops short of the more scalable tool I use. Key links:
  - https://github.com/code-dot-org/code-dot-org/wiki/JSON-Videos
  - https://video-examples.vercel.app/
  - https://aistudio.google.com/
- And then if you think you'll have a project with these videos soon or wanna see the neat thing Dan uses to make videos that was previewed in the first video: [this overview of the Video Agent Pipeline is for you](https://www.loom.com/share/6b7e906cc6974b9fb11a0ab3d84b894e).
  - https://github.com/dancodedotorg/json-video-agent/
  - https://json-video-service-631856927933.us-central1.run.app/dev-ui/?app=json_video_agent (will only work for a few people due to access controls)