# FAQs

## General

**Q: What is ProTVConvertor?**

A: ProTVConvertor is a tool that converts lots of YouTube and HTTP/HTTPS links into the format required for ProTV, a VRChat add-on.

**Q: Why did it not export/load all of my videos?**

A: Try to clear all links, reload each link/playlist, and export again. If the issue continues, open an issue on the relevant Github.

## C# Version

**Q: Why does it only export some videos from a playlist?**

A: The application may remove invalid links or duplicates. Check the settings to ensure all links are valid.

**Q: What are the risks of using Fast Export?**

A: When using the C# desktop app, if you are not on v2.4.0 or up, you might get incomplete thumbnails or experience crashes. Check [v2.4.0 release](https://github.com/ifBars/VRChat-ProTVConvertor/releases/tag/v2.4.0) for more information.

**Q: What does "API Key Status: Invalid" mean?**

A: It indicates an issue with the YouTube API key. Verify the key in the YouTube API portal.

## Flask Version

**Q: Why isn't the playlist exporting correctly?**

A: Ensure that the input URLs and playlists are valid and give the app some time to load the links, and export them.

**Q: How do I contribute the Flask version?**

A: Follow the development instructions provided in the [web version documentation](#web-version) under 'For Developers and Contributors'.

For more help, please refer to the relevant documentation sections of your version.
