### Setup

We have set up a logstash/filebeat instance on vocms0240.cern.ch to feed log files from running spider_cms to es-cms-logmon.cern.ch for monitoring. The way it works is that filebeat tails the logfiles and preformats the harvested messages, adding tags about the hostname, log-path, etc, and then feeds them to logstash. Logstash attempts to match the messages to a set of known formats, which extracts information from the messages, stores it in fields, and sets a `message_type` field.

For example, the spider_cms script first logs a message about how many schedds are to be processed, in the following format:
```
2019-03-26 09:48:02,689 : root:WARNING - &&& There are 61 schedds to query.
```
Logstash does a match, using grok/regex patterns defined in `/etc/logstash/conf.d/logstash.conf`, and extracts a `@timestamp` field from the timestamp, a `log-source` (`'root'`), a `log-level` (`'WARNING'`), a `message` (`'&&& There are 61 schedds to query.'`), and a custom `n_schedds` (`61`) field. It also adds a `message_type` for each format (`'script_start'` in this case).

Filebeat automatically adds information about the host, the source log file, the offset in the file, etc. It also adds a custom field called `spider_source`, either `'condor_history'` or `'condor_queue'`, for the two files we are currently watching:
```
/home/cmsjobmon/cms-htcondor-es/log/spider_cms.log
/home/cmsjobmon/cms-htcondor-es/log_history/spider_cms.log
```

***

### Maintenance

Relevant configuration files are:
```
/etc/logstash/conf.d/logstash.conf
/etc/logstash/conf.d/patterns/extra
/etc/filebeat/filebeat.yml
```

They are also (manually, after **removing username/password information**) preserved on this git repo in `doc/logstash/`.

Relevant log files to watch:
```
/var/log/filebeat/filebeat
/var/log/logstash/logstash-plain.log
```

To stop/start/restart the two services (note that you need root access to do this):
- For logstash: `sudo systemctl [stop|start|restart|status] logstash`
- For filebeat: `sudo service filebeat [stop|start|restart|status]`

Note: start logstash before filebeat.

To add new patterns, you need to edit the `logstash.conf` config file and add them there. Make sure to use the [grokdebugger](https://grokdebug.herokuapp.com/) to test your patterns. To load the new config, first stop filebeat, restart logstash, wait for it to be up again without errors from the edited config, then start filebeat again. Note that filebeat keeps track of the last position it processed in a registrar file (in `/var/lib/filebeat/registry`), so you don't need to worry about losing information when stopping/restarting the services. (On the other hand, if you __want__ to reprocess all log files with a modified logstash config, delete the registrar file and restart filebeat.)