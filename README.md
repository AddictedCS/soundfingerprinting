## Audio/Video fingerprinting and recognition in .NET

[![Join the chat at https://gitter.im/soundfingerprinting/Lobby](https://badges.gitter.im/soundfingerprinting/Lobby.svg)](https://gitter.im/soundfingerprinting/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)
![.NET Core](https://github.com/AddictedCS/soundfingerprinting/workflows/.NET%20Core/badge.svg)
[![MIT License](http://img.shields.io/badge/license-MIT-blue.svg?style=flat)](license.txt)
[![NuGet](https://img.shields.io/nuget/dt/SoundFingerprinting.svg)](https://www.nuget.org/packages/SoundFingerprinting)

_soundfingerprinting_ is a C# framework designed for companies, enthusiasts, researchers in the fields of digital signal processing, data mining and audio/video recognition. It implements an efficient algorithm which provides fast insert and retrieval of acoustic and video fingerprints with high precision and recall rate.

## Want a ready-to-run server?

The library fingerprints in-process and keeps the index in RAM. When you need the index to survive a restart, a JSON API for code that is not .NET, video fingerprinting, live stream monitoring, or a catalog that outgrows one process, run **Emy**, the server built on this library, as one Docker container:

```bash
docker run -d -v /persistent-dir:/app/data -p 3399:3399 -p 3340:3340 emysound/emy:latest
```

Open `http://localhost:3340`: the backoffice starts with a one-minute quickstart (a bundled sample track and a degraded cut of it), and every page shows the equivalent API call. The Community Edition is free for evaluation, development, CI and non-commercial use. [Quick start and API reference](https://emysound.com/developers/).

| | SoundFingerprinting library | Emy server |
|---|---|---|
| Runs | in your .NET process | as a Docker container |
| Index | in memory, rebuilt at start | on disk, persistent |
| Clients | C# | cURL, any language over JSON, the .NET client |
| Audio and video | audio and video fingerprints | audio and video, matched in one query |
| Live streams | your code feeds samples | registers HTTP, HLS and radio streams itself |
| Backoffice | none | tracks, queries, streams, matches |

## Documentation

Full documentation is available on the [Wiki][wiki-page] page.

Below code snippet shows how to extract acoustic fingerprints from an audio file and later use them as identifiers to recognize unknown audio query. These _fingerprints_ will be stored in a configurable datastore.

```csharp
private readonly IModelService modelService = new InMemoryModelService(); // store fingerprints in RAM
private readonly IAudioService audioService = new SoundFingerprintingAudioService(); // default audio library

public async Task StoreForLaterRetrieval(string file)
{
    var track = new TrackInfo("GBBKS1200164", "Skyfall", "Adele");

    // create fingerprints
    var avHashes = await FingerprintCommandBuilder.Instance
                                .BuildFingerprintCommand()
                                .From(file)
                                .UsingServices(audioService)
                                .Hash();
								
    // store hashes in the database for later retrieval
    await modelService.InsertAsync(track, avHashes);
}
```

### Querying
Once you've inserted the fingerprints into the datastore, later you might want to query the storage in order to recognize the song those samples you have. The origin of query samples may vary: file, URL, microphone, radio tuner, etc. It's up to your application, where you get the samples from.

```csharp

public async Task<TrackData?> GetBestMatchForSong(string file)
{
    int secondsToAnalyze = 10; // number of seconds to analyze from query file
    int startAtSecond = 0; // start at the begining
	
    // query the underlying database for similar audio sub-fingerprints
    var queryResult = await QueryCommandBuilder.Instance.BuildQueryCommand()
                                         .From(file, secondsToAnalyze, startAtSecond)
                                         .UsingServices(modelService, audioService)
                                         .Query();

    return queryResult.BestMatch?.Audio.Track;
}
```

If the source was played with vinyl-style pitch control (tempo and pitch changed together) by a known percentage, pass it with the query samples to compensate before fingerprinting: `.From(audioSamples, sourcePlaybackSpeedPercentage: 8)`.

### Fingerprints Storage
The default storage, which comes bundled with _soundfingerprinting_ NuGet package, is a plain in-memory storage, available via <code>InMemoryModelService</code> class. If you plan to use an external persistent storage for fingerprints **Emy** is the preferred choice. **Emy** provides a community version which is free for non-commercial use. More about **Emy** can be found [on wiki page][emy-wiki-page].

### Supported audio/video formats
Read [Supported Media Formats][audio-services-wiki-page] page for details about processing different file formats or realtime streams.

### Asynchronous storage contract since version 16.0.0
Since `v16.0.0` the storage contract is asynchronous. `IModelService` and `IQueryService` methods return a `Task` and take a `CancellationToken`, `IQueryCommand.Query` and `IRealtimeQueryCommand.Query` take a `CancellationToken`, and the realtime callbacks return a `Task` that the command awaits before it consumes the next chunk. `InMemoryModelService` still computes synchronously and returns completed tasks, so local behavior is unchanged. To migrate, `await` the renamed `*Async` calls and return `Task.CompletedTask` from callbacks that do no I/O. The library does not resume on the caller's `SynchronizationContext`, so a UI application marshals callback results back to its own context.

### Realtime seam jump policy since version 15.17.0
A realtime query stitches consecutive chunks that match the same track into one result entry. When the track position jumps ahead of where the stream advance puts it, `RealtimeQueryConfiguration.SeamJumpPolicy` decides whether the chunk continues the same playing of the track (`Stitch`, the default), is a seek in the source (`SourceSkip`), or is another occurrence of audio that the track repeats (`NewOccurrenceAbove(seconds)`). Use the last one when stored tracks can contain the same audio several times, for example long programs that embed their advertising spots. Details, the reasoning and the measurements are on the [Realtime Seam Jump Policy][seam-jump-policy-wiki-page] wiki page.

### Spectral-profile path bridging since version 15.0.0
Since `v15.0.0` an optional per-second spectral profile (SFM + relative power) can be captured at ingest and consumed at query time to bridge regions where hashes don't match across recordings — broadband intros (e.g. ocean waves), fade-outs, atmospheric silence. The mechanism is invisible by default; opt in per-query by setting `QueryConfiguration.SfmMatchStrategy` to one of the built-in strategies. The setter cascades through to `FingerprintConfiguration.ComputeSpectralProfile` so the profile is captured during query-time fingerprinting automatically.

```csharp
var queryResult = await QueryCommandBuilder.Instance.BuildQueryCommand()
    .From(file)
    .WithQueryConfig(config =>
    {
        // covers both broadband and silent regions in one pass
        config.Audio.SfmMatchStrategy = CompositeBridgingStrategy.BroadbandOrSilent;
        return config;
    })
    .UsingServices(modelService, audioService)
    .Query();
```

Available strategies: `NoBridgingStrategy` (default — no change vs. v14), `BroadbandNoiseBridgingStrategy` (per-second SFM > 0.70 on both sides), `SilentRegionBridgingStrategy` (per-second power < 5% on both sides — replaces the removed `TreatSilenceAsSignal` flag), `SimilarProfileBridgingStrategy` (tight |Δsfm| < 0.10 tolerance, capped to `min(10s, 0.30 × queryLength)` to keep speech-vs-speech merges safe), and `CompositeBridgingStrategy` for safe unions. Bridging is bounded by a universal 70% cumulative-bridged-seconds sanity cap and reported back via `Coverage.BridgedSeconds`. Since `v17.1.0` the real matches are reconstructed into paths first and each path is bridged along its own diagonal, so a track that holds the matched audio twice bridges every alignment and the longest one wins; the result no longer depends on the order the storage returns matches in. Synthetics are structurally indistinguishable from real matches downstream — no wire-format changes to `MatchedWith`. Tracks without a stored profile short-circuit cleanly to no-bridging (behavior identical to v14).

### Video fingerprinting support since version 8.0.0
Since `v8.0.0` video fingerprinting support has been added. Similarly to audio fingerprinting, video fingerprints are generated from video frames, and used to insert and later query the datastore for exact and similar matches. You can use `SoundFingerprinting` to fingerprint either audio or video content or both at the same time. More details about video fingerprinting are available [here][video-fingerprinting-wiki-page].

### Version Matrix
If you are using `FFmpegAudioService` as described in the [wiki][audio-services-wiki-page], follow the below version matrix.
| SoundFingerprinting  | SoundFingerprinting.Emy | FFmpeg |
| ---- | ------ |-----|
| 17.x | 17.x   | 9.x |
| 16.x | 16.x   | 8.x |
| 15.x | 15.x   | 8.x |
| 14.x | 14.x   | 8.x |
| 13.x | 13.x   | 7.x |
| 12.x | 12.x   | 7.x |
| 11.x | 11.x   | 6.x |
| 10.x | 10.x   | 6.x |
| 9.x  | 9.x    | 5.x |
| 8.x  | 8.x    | 4.x |



### FAQ
- Can I apply this algorithm for speech recognition purposes?
> No. The granularity of one fingerprint is roughly ~1.46 seconds.
- Can the algorithm detect exact query position in resulted track?
> Yes.
- Can I use **SoundFingerprinting** to detect ads in radio streams?
> Yes. Actually this is the most frequent use-case where SoundFingerprinting was successfully used.
- How many tracks can I store in `InMemoryModelService`?
> 100 hours of content with `DefaultFingerprintingConfiguration` will consume ~5GB of RAM.

### Get it on NuGet

    Install-Package SoundFingerprinting
### How it works
[Audio Fingerprinting][emysound-how-it-works].

[Video Fingerprinting][emysound-video-fingerprinting].

    
### Demo
My description of the algorithm alogside with the demo project can be found on [CodeProject](http://www.codeproject.com/Articles/206507/Duplicates-detector-via-audio-fingerprinting). The article is from 2011, and may be outdated.
The demo project is a Audio File Duplicates Detector. Its latest source code can be found [here](src/SoundFingerprinting.DuplicatesDetector). Its a WPF MVVM project that uses the algorithm to detect what files are perceptually very similar.

### Contribute
If you want to contribute you are welcome to open issues or discuss on [issues](https://github.com/AddictedCS/soundfingerprinting/issues) page. Feel free to contact me for any remarks, ideas, bug reports etc. 

### License
The framework is provided under [MIT](https://opensource.org/licenses/MIT) license agreement.

&copy; Soundfingerprinting, 2010-2025, sergiu@emysound.com


[emy-nuget]: https://www.nuget.org/packages/SoundFingerprinting.Emy
[emysound-how-it-works]: https://emysound.com/blog/open-source/2020/06/12/how-audio-fingerprinting-works.html
[emysound-video-fingerprinting]: https://emysound.com/blog/open-source/2021/08/01/video-fingerprinting.html
[emysound]: https://emysound.com
[wiki-page]: https://github.com/AddictedCS/soundfingerprinting/wiki
[emy-wiki-page]: https://github.com/AddictedCS/soundfingerprinting/wiki/Emy-Storage
[audio-services-wiki-page]: https://github.com/AddictedCS/soundfingerprinting/wiki/Audio-Services
[video-fingerprinting-wiki-page]: https://github.com/AddictedCS/soundfingerprinting/wiki/Video-Fingerprints
[seam-jump-policy-wiki-page]: https://github.com/AddictedCS/soundfingerprinting/wiki/Realtime-Seam-Jump-Policy
