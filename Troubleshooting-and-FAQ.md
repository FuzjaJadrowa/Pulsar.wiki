# Troubleshooting and FAQ

## A download or conversion failed. What should I check?
- Check that the URL or source file is still available and that your internet connection works, if the task needs one.
- Confirm that the destination folder exists and that you can write to it.
- Try the task again. For downloads, the source service may have changed or may be temporarily unavailable.
- Open the task's console from the queue and read the error output. Include the relevant message when reporting a bug.

## The task is taking a long time
Large files, slow connections, and demanding quality settings can all increase processing time. Check the task's progress and ETA in the queue. Conversion and compression time also depends on your computer and the source file.

## I can't find the output file
Check the output folder selected for that task. A completed queue item includes a button to open its output location. The save path can differ between the Downloader, Converter, and Compressor screens.

## A format or quality option isn't available
Options depend on the URL or source file and the chosen output format. Try a different format or quality. Some sources do not provide every quality or stream combination.

## Pulsar says a file type isn't supported
Check that the file is a supported media type and can be read by the app. The Converter and Compressor do not accept every file type; image compression, for example, is limited to supported image formats.

## Where can I report a problem?
Search [existing issues](https://github.com/fuzjajadrowa/Pulsar/issues) first. If you don't find a matching report, open a new issue and include your operating system, the steps that led to the problem, and the relevant task console output. Remove private URLs or other personal information before sharing logs.