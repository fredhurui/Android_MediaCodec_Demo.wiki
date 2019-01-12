Welcome to the Android_MediaCodec_Demo wiki!
Reference:
https://developer.android.com/reference/android/media/MediaCodec

MediaCodec class can be used to access low-level media codecs, i.e. encoder/decoder components. It is part of the Android low-level multimedia support infrastructure (normally used together with MediaExtractor, MediaSync, MediaMuxer, MediaCrypto, MediaDrm, Image, Surface, and AudioTrack.)

On Android platform, MediaCodec is a very useful class, it can be used to encode audio, encode video, decode audio, decode video. Also it can be used to video/audio transcode.

And the ExoPlayer is implemented base on MediaCodec.

In this project, I'd like to explain how MediaCodec work and demonstrate it with the sample code to cover the common use case