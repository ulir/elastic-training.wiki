# Json Lines
```
bin/logstash-plugin.bat install logstash-codec-json_lines

bin/logstash.bat -f json_lines.conf < /path/to/json_lines_file
```

Config für Logstash, um Twitter json_lines nach Elasticsearch zu indexieren:

`src/main/logstash/json_lines/json_lines.conf`

