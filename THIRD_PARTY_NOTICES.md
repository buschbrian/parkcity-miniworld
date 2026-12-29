# Third-party notices

These parts came from other people. The Apache License in `LICENSE` does not cover them. If you reuse one, follow its own
terms and credit the people who made it. This list was checked on December 29, 2026.

| What | Where | Maker | Terms |
|---|---|---|---|
| Leaflet 1.9.4 | `viewer/vendor/` | Volodymyr Agafonkin and CloudMade | BSD 2-Clause. The text is at the end of this file |
| Ski runs and lifts | `data/osm_ski.json`, and anything drawn from it | OpenStreetMap contributors | [Open Database License](https://www.openstreetmap.org/copyright). A database made from it must keep that license. The file here is a short, approximate list, so run `pipeline/osm_ski.py` for the full data |
| Photorealistic 3D Tiles | Not in this repository. The scripts read them with your own key | Google and its imagery providers | Google's Map Tiles API terms, which restrict storing the content and making works from it |

The [Mini World workflow](https://marceloeduardo.com/tiny-city-workflow.html) that this project follows is by Marcelo
Eduardo. Much of the code is shared with [slc-miniworld](https://github.com/buschbrian/slc-miniworld), where it is also
available under the MIT License.

npm packages such as three.js and 3d-tiles-renderer are downloaded when you install the project. They have their own
licenses.

## Painted tiles

The winter tiles on the live map are not in this repository, and no license is given for them. They were made with an AI
image tool from renders of Google's 3D tiles, so Google's terms apply.

## Leaflet license text

```text
BSD 2-Clause License

Copyright (c) 2010-2023, Volodymyr Agafonkin
Copyright (c) 2010-2011, CloudMade
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
