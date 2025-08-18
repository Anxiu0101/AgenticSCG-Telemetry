# AgenticSCG-Telemetry

The monitor component for [AgenticSCG](https://github.com/Anxiu0101/AgenticSCG-ChatAsst), relays on the jaeger official image in Docker Hub.

![image-20250818150902139](https://github.com/Anxiu0101/AgenticSCG-Telemetry/blob/master/public/sample-request.webp)

## Get started

Download or clone this project to an empty folder, keep sure the folder contains two necessary files `config-badger.yaml` and `config-ui.json`. 

Open terminal in this folder with running the following command, 

```shell
docker run --name AgenticSCG-Telemetry -p 16686:16686 -p 4317:4317 -p 4318:4318 -p 5778:5778 -p 9411:9411 -v ./config-badger.yaml:/jaeger/config.yaml -v jaeger-badger:/badger -v ./config-ui.json:/cmd/jaeger/config-ui.json -e SPAN_STORAGE_TYPE=badger cr.jaegertracing.io/jaegertracing/jaeger:2.8.0 --config /jaeger/config.yaml
```

The AgenticSCG-Telemetry have been started. You can see the `localhost:16686` dashboard contains `AgenticSCG-ChatAsst` when you running the AgenticSCG-ChatAsst service after starting the AgenticSCG-Telemetry container.

![image-20250818151121043](https://github.com/Anxiu0101/AgenticSCG-Telemetry/blob/master/public/localhost-16686.webp)

> [!note]
>
> The vercel ai-sdk which relied by [AgenticSCG-ChatAsst](https://github.com/Anxiu0101/AgenticSCG-ChatAsst) contains open-telemetry exporter, which would automatic running. This jaeger container will receive the monitor data and present visualization.
