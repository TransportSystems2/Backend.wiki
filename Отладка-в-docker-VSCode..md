Для отладки в докере, необходимо указать путь до папки с нугет пакетами: `/usr/local/share/dotnet/sdk/NuGetFallbackFolder`

To attach process debuging ts.api from VSCode.

Launch.json:
```json
{
            "name": "ts.api",
            "type": "coreclr",
            "request": "attach",
            "processId": "${command:pickRemoteProcess}",
            "pipeTransport": {
                "pipeProgram": "docker",
                "pipeArgs": [ "exec", "-i", "backend_transportsystems.backend.api_1" ],
                "debuggerPath": "/root/vsdbg/vsdbg",
                "pipeCwd": "${workspaceRoot}/BACKEND/API/src",
                "quoteArgs": false
            },
            "sourceFileMap": {
                "/src": "${workspaceRoot}/"
            }
}
```

check docker-compose

`
  transportsystems.backend.api:
    build:
      args:
        buildconfig: Debug
`