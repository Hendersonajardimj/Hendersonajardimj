# Josh Henderson-Jardim

I’m a software engineer based in New York. Through Hendeaux, I build full-stack software for clients and develop applied AI products of my own. I’m looking for a full-time engineering role.

### [Hormozi Advisor](https://hendeaux.dev/projects/hormozi-advisor#correction) · AI research and decision-support application

What happens when the person asking for advice corrects a number? In the demo, a fictional gym owner changes the average membership from eight months to fourteen. You can see the calculation change, undo the correction and jump from a citation to the moment in the source video.

I built the chatbot with React, TypeScript and a streaming Node.js API. The Python retrieval pipeline combines keyword search and vector embeddings. Moving the SQLite FTS5 index into memory cut median search time from 8.5 seconds to under half a second on repeat benchmarks. The chatbot is invite-only. The public case study lets you try the calculation and inspect the sources.

### [FUTRSPORT · Try PENTA](https://futrsport.com/products/the-futr-soccer) · Client work

I built the Shopify storefront for PENTA, a training airbag for goalkeepers. Try switching from green to blue. The product photo changes, and the stock status and purchase controls follow the same selection. I tied all three to the selected Shopify variant. I also made the training videos editable so the team can replace a clip themselves. [How I built the storefront](https://hendeaux.dev/work/futrsport)

### Read the code

The client code stays private. For a public example of how I test software, see [how Read Along validates a narration package](https://github.com/Hendersonajardimj/readalong-core/blob/main/companion/ReadAlongKit/Sources/ReadAlongKit/ReadAlongBundle.swift) and [what happens if a file is missing or corrupted](https://github.com/Hendersonajardimj/readalong-core/blob/main/companion/ReadAlongKit/Tests/ReadAlongKitTests/ReadAlongBundleTests.swift).

[More projects and demos](https://hendeaux.dev/)

## Other projects

### Read Along

A reader that keeps text and narration together. The text highlights as the recording plays, and choosing a word moves playback to that point.

The web tool checks text and timing data and stores them with the audio as a local artifact. The Mac generates narration on the device, labels its word timings as estimated, and publishes a completed package to a selected shared folder. The iPhone and iPad companion validates and downloads that package into its own storage for playback and saved progress. These are development builds, with no public native release claimed.

The public sample includes the shared Swift bundle validator and its failure tests, alongside the small browser timing example. The validator checks hashes, exact text ranges and complete playable audio before committing a local copy.

[Read Along story and demo](https://hendeaux.dev/projects/read-along) · [Public source](https://github.com/Hendersonajardimj/readalong-core) · [Swift validator](https://github.com/Hendersonajardimj/readalong-core/blob/main/companion/ReadAlongKit/Sources/ReadAlongKit/ReadAlongBundle.swift) · [Failure tests](https://github.com/Hendersonajardimj/readalong-core/blob/main/companion/ReadAlongKit/Tests/ReadAlongKitTests/ReadAlongBundleTests.swift)

### Watch Party

A native Mac watch-party app with synchronized playback and chat. Its SwiftUI clients coordinate through a Rust service.

The public example pairs the Swift playback decisions with the Rust room protocol. A reproducible local scenario exercises play, pause, seek and waiting for a participant; Swift consumes the messages emitted by Rust. The full player, personal media and private deployment stay outside this example.

[Watch Party story](https://hendeaux.dev/projects/watch-party) · [Public example](https://github.com/Hendersonajardimj/watchparty-sync) · [Swift synchronization](https://github.com/Hendersonajardimj/watchparty-sync/blob/main/swift/Sources/SyncCore/SyncEngine.swift) · [Tests](https://github.com/Hendersonajardimj/watchparty-sync/tree/main/swift/Tests/SyncCoreTests)

### MotorLab

A browser experiment for understanding feedback control. Change target speed, load or the drive ceiling and compare a fixed command with proportional–integral feedback. The deterministic model shows disturbance rejection, saturation and recovery without accumulating error against a saturated actuator.

It is a software simulation with ideal measurements, not a physical motor experiment. The public project includes the interactive lesson, model and tests.

[MotorLab story](https://hendeaux.dev/projects/motorlab) · [Try the simulation](https://hendersonajardimj.github.io/motorlab/) · [Source](https://github.com/Hendersonajardimj/motorlab) · [Model](https://github.com/Hendersonajardimj/motorlab/blob/main/src/model.js) · [Tests](https://github.com/Hendersonajardimj/motorlab/tree/main/tests)

## Working with agents

Coding agents are part of my development workflow. For each code example, I aim to make the problem, implementation choices, agent contributions, and current limitations clear.
