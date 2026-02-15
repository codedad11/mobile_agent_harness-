# mobile_agent_harness

Flutter/Dart starter for running AI agents from your phone.

> Current status: minimal starter scaffold. It shows a single screen titled "Mobile Agent Harness" and includes stubs for an agent config model and a local agent service.

## Requirements

- Flutter SDK 3.16+ (Dart 3.0+)

## Getting started

The repository currently contains only Dart source and `pubspec.yaml` — no platform folders (`android/`, `ios/`, `web/`, `windows/`, etc.). Generate them before running the app:

```bash
flutter create .
flutter pub get
flutter run
```

## Project structure

```text
.
├── lib/
│   ├── main.dart                      # App entry point ("Mobile Agent Harness" screen)
│   ├── models/
│   │   └── agent.dart                 # AgentConfig(name)
│   └── services/
│       └── local_agent_service.dart   # LocalAgentService.start() stub
├── pubspec.yaml
└── README.md
```

## Usage

```dart
import "models/agent.dart";
import "services/local_agent_service.dart";

final config = AgentConfig("claude-1");
LocalAgentService().start(); // prints "Agent started"
```

## Notes

- No tests are included yet; add a `test/` directory and the `flutter_test` dev dependency to enable `flutter test`.
- `flutter analyze` uses default rules because there is no `analysis_options.yaml`.
