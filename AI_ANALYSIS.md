{
  "schema": "vibecoding.harness.ai_analysis.v1",
  "mode": "harness",
  "node": {
    "id": "packages.file_picker_bridge",
    "kind": "flutter_package",
    "package": "file_picker_bridge",
    "path": "../file_picker_bridge",
    "status": "active"
  },
  "entrypoints": ["lib/file_picker_bridge.dart"],
  "owns": ["file_picker_api","method_channel_client"],
  "depends": ["flutter_sdk"],
  "mutates": ["lib/**","test/**","pubspec.yaml","AI_ANALYSIS.md"],
  "files": ["README.md","lib/file_picker_bridge.dart","lib/src/file_picker_service.dart","lib/src/method_channel_file_picker.dart","pubspec.lock","pubspec.yaml","test/method_channel_file_picker_test.dart"],
  "contracts": {
    "no_natural_language": true,
    "doc_consumer": "vibecoding",
    "doc_mode": "harness",
    "update_required_on_file_change": true,
    "import_direction_enforced": true
  },
  "validation": ["dart format .","flutter analyze","flutter test"]
}
