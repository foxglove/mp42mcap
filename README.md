# mp42mcap

Convert MP4 or WEBM video files to MCAP format with H.264/H.265/VP9 compression.

AI wrote this code so no guarantees.

## Usage

```sh
$ cargo run -- --help

Converts MP4 or WEBM videos to MCAP

Usage: mp42mcap [OPTIONS] <INPUT> <OUTPUT>

Arguments:
  <INPUT>   Input MP4 or WEBM file
  <OUTPUT>  Output MCAP file

Options:
      --topic <TOPIC>        Topic name for the video messages [default: video]
      --frame-id <FRAME_ID>  Frame ID for the video messages [default: video]
  -h, --help                 Print help
  -V, --version              Print version
```
