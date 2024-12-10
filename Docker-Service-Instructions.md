This page documents how to interact with the trustworthiness checker as a Docker container, using MQTT communication to send data and receive monitoring results.

# Running the monitoring service

The Trustworthiness checker is provided via the docker image `thomasdwright/trustworthiness-checker:latest`, which directly a command line client for trustworthiness checker with the provided arguments.

To pull the image locally run
`thomasdwright/trustworthiness-checker:latest`

Then, for example, you can run the command to view the documentation of the tool like

```bash
$ docker run --network host -it thomasdwright/trustworthiness-checker:latest --help
Usage: trustworthiness_checker [OPTIONS] <--input-file <INPUT_FILE>|--input-mqtt-topics <INPUT_MQTT_TOPICS>...|--input-ros-topics <INPUT_ROS_TOPICS>> <MODEL>

Arguments:
  <MODEL>
          

Options:
      --input-file <INPUT_FILE>
          

      --input-mqtt-topics <INPUT_MQTT_TOPICS>...
          

      --input-ros-topics <INPUT_ROS_TOPICS>
          

      --output-stdout
          

      --output-mqtt-topics <OUTPUT_MQTT_TOPICS>...
          

      --output-ros-topics <OUTPUT_ROS_TOPICS>
          

      --language <LANGUAGE>
          Possible values:
          - lola: LOLA + Eval language

      --semantics <SEMANTICS>
          [possible values: untimed, typed-untimed]

      --runtime <RUNTIME>
          [possible values: async, queuing, constraints]

  -h, --help
          Print help (see a summary with '-h')
```

For example, to run the model with example monitor examples/simple_add.lola against the input file examples/simple_add.input with output to the terminal, you can run
```bash
$ docker run --network host -it thomasdwright/trustworthiness-checker:latest /opt/trustworthiness-checker/examples/simple_add.lola --input-file /opt/trustworthiness-checker/examples/simple_add.input --output-stdout
z[0] = Int(3)
z[1] = Int(7)
```

The `--output-stdout` option can be omitted since it is the default output setting.

# Providing custom model files

In order to provide custom model or input files to the container you need to make the folder containing them available inside the Docker container. This can be done by mounting the folder `<host_models>` containing them as a folder `/mnt/host_models` using the `-v` docker flag e.g.
```bash
$ docker run --network host -v <host_models>:/mnt/host_models -it thomasdwright/trustworthiness-checker:late
st /mnt/host_models/simple_add.lola --input-file /mnt/host_models/simple_add.input --output-stdout
z[0] = Int(3)
z[1] = Int(7)
```

# MQTT Support

The trustworthiness checker also supports communication over MQTT topics to receive its inputs and send its monitoring results.

To use the MQTT input/output support you must have a running MQTT server. You can launch the MQTT server in a Docker container using
```bash
$ docker run --network host emqx
```

## MQTT input

Then you can tell the monitor to use MQTT to provide inputs for streams x and y using the flag `--input-mqtt-topics` e.g.
```bash
$ docker run --network host -it thomasdwright/trustworthiness-checker:latest /opt/trustworthiness-checker/examples/simple_add.lola --input-mqtt-topics x y
```

This will output results asynchronously to the terminal as they are received. You can test sending messages using the hive-mq client e.g.
```bash
$ docker run --network host hivemq/mqtt-cli pub --topic x --message "{\"Int\": 4}"
$ docker run --network host hivemq/mqtt-cli pub --topic y --message "{\"Int\": 4}"
```

## MQTT output

The monitor can also publish its results to an MQTT topic. This can be enable via the `--output-mqtt-topics` commandline flag e.g.
```bash
$ docker run --network host -it thomasdwright/trustworthiness-checker:latest /opt/trustworthiness-checker/examples/simple_add.lola --input-file /opt/trustworthiness-checker/examples/simple_add.input --output-mqtt-topics z
```

You can test that the output is being sent via the hivemq client e.g.
```bash
$ docker run --network host hivemq/mqtt-cli sub --topic z
{"Int":3}
{"Int":7}
```

This can be combined with MQTT input or any other supported input options e.g.
```bash
docker run --network host -it thomasdwright/trustworthiness-checker:latest /opt/trustworthiness-checker/examples/simple_add.lola --input-mqtt-topics x y --output-mqtt-topics z
```

## Message format
The trustworthiness checker expects MQTT messages to JSON of form `{"Type": data}` where `Type` is the name of the data type and data is a JSON representation of the payload.

We currently support the following monitor input and output types:
| Type | Description    | Example    |
| :---:   | :---: | :---: |
| Int | 64-bit signed integers   | {"Int": 42} |
| Bool | Booleans (used for Boolean monitor judgements)   | {"Bool": true} |
| Str | 64-bit signed integers   | {"Str": "Hello World"} |

This message format will be extended in the future to support realtime monitoring and additional data types.