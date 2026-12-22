# MeetingScribe (archivado)

App nativa de barra de menús (Swift, Speech en el dispositivo). Se fusionó en `~/Projects/MeetingsScribe` el 2026-11-17: no se desarrolla más aquí, solo se consulta.

- Compilar: `xcodegen generate` y `xcodebuild -project MeetingScribe.xcodeproj -scheme MeetingScribe build`.
- Lo que sigue siendo útil saber: `SFSpeechRecognizer` local solo admite una tarea por proceso; una segunda mata a la primera con el error 1110.
