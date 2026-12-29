# Khister Sanquillos

I build software that replaces repetitive manual work.

I am based in the Philippines. I focus on work that people copy by hand between chats, spreadsheets, and apps. My projects cover the full path from screen to database to server.

Most of my code is private because it runs business workflows or active products. This profile explains what I build and how I work.

## What I am building

### OpenDrogue

*A computer-use runtime in Rust. In active development.*

People still repeat small clicks and edits across desktop apps. With OpenDrogue you ask in plain words. It reads the screen, moves the mouse, types, and checks each step against safety rules.

- It starts in dry-run mode and blocks risky commands before input runs.
- It executes streamed command lines as each arrives, dropping prose and bad lines.
- It skips frames that did not change. In my benchmark, the typical screen capture time went from 7.36 ms to 3.70 ms.
- In my own typing test it reached 201 words a minute at 100% accuracy.

Built with Rust, X11, and optional Whisper and Kokoro voice tools.

### MEGATEMP

*An aircon booking and dispatch platform with its own social media scheduler. In use.*

Teams lose requests when copying messages across chats, maps, and receipts. MEGATEMP turns each request into one shared booking until payment. Inside it, Meridian schedules and publishes posts for connected social pages.

- Web bookings queue a deduplicated alert in the background, so responses never wait for Telegram.
- Partner payouts use a double-entry ledger and timestamped GPS proof photos.
- Meridian sets post priority from post type, keeping 90 minutes between slots.

Built with Next.js, React, TypeScript, Rust, Axum, PostgreSQL, Drizzle, and PayMongo.

### Zukitor

*A desktop video editor with 12 editing bots in a 3D workspace. In active development.*

Matching a reference video pace takes hours of manual cutting. Zukitor measures a reference edit and applies its rhythm, titles, and camera motion to your clips. It never copies source pictures, sound, or words.

- It saves reference measurements locally so repeat runs skip re-measuring.
- It tracks camera motion 10 times a second and caps zoom at 1.8x.
- Each of the 12 bots handles one step, from cuts to audio mixing.

Built with TypeScript, Three.js, Node.js, esbuild, and ffmpeg.

### ParaPH

*An offline-first public transport and walking navigation app for the Philippines. In active development.*

Commuters often lose mobile signal while checking routes, stops, and fares. ParaPH runs search, routing, and navigation offline on Android and iPhone with one shared Rust core. Detailed street routes currently cover a pilot area around Metro Manila.

- The app removes the network permission and reads local SQLite and PMTiles files on the device.
- Its routing graph uses 910,496 road nodes and 1,008,677 road segments across the pilot area.
- Fares and transit records keep honest provisional labels until a human reviewer verifies each source.

Built with Rust, Kotlin, Jetpack Compose, Swift, SwiftUI, MapLibre, UniFFI, SQLite, and PMTiles.

### OmniStream

*A directory of free and legal streaming services. A new version is in active development.*

Streaming links break or slow down without notice. OmniStream checks each service automatically so visitors see what answers before clicking.

- A probe checks primary URLs and up to two mirrors, marking each online, degraded, or dead.
- A Rust server keeps the latest results ready, so the page opens quickly.

Built with Rust, Axum, Tokio, Python, and SQLite.

### Personal website

*Interactive walkthroughs of my projects. Live at [khistersanquillos.dev](https://khistersanquillos.dev).*

Static screenshots rarely show how a workflow moves from start to end. My site explains each project in plain words with small animated worlds, where pixel bots do the work step by step.

- The animations run in the browser, and visitors can choose which project to watch.

Built with Next.js, React, TypeScript, Tailwind CSS, Three.js, and Motion.

## How I work

- **Automatic checks first:** I keep test suites and check scripts next to the code.
- **Measured speed:** I time real paths like screen capture before claiming gains.
- **Preview before going live:** Tools default to dry-run or preview before acting or posting.
- **Plain words in the interface:** Buttons and statuses describe what actually happens.

## Tools I use

| Group | Tools |
| --- | --- |
| Languages | Rust, TypeScript, JavaScript, Python, SQL, Kotlin, Swift |
| Web | Next.js, React, Tailwind CSS, Axum, Node.js |
| Mobile | Jetpack Compose, SwiftUI, MapLibre |
| Desktop and systems | Tokio, X11, Three.js, esbuild, Linux |
| Data | PostgreSQL, Drizzle ORM, SQLx, SQLite |
| Media | ffmpeg, ffprobe, Whisper, Kokoro |

## Contact

Email: [hello@khistersanquillos.dev](mailto:hello@khistersanquillos.dev)  
Website: [https://khistersanquillos.dev](https://khistersanquillos.dev)

Send a note if you want to discuss replacing manual work or building tools together.
