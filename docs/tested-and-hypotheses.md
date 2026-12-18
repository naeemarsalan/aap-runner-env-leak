# What was tested and what was not

Detail behind the main README.

## Tested

- **OpenShift, AAP 2.6:** an `env` injector puts the secret in the job pod log, in plaintext and in the base64 payload. `file` and `extra_vars` injectors do not.
- **OpenShift Logging 6.5:** each forwarder config removes what it says it removes, and other logs keep flowing. Tested by replaying captured job pod output, not with a live job pod.
- **AAP 2.4 RPM on RHEL 9.9, `ee-supported-rhel8`:** the secret is not in journald or `/var/log`. A task result that contains the environment (for example `debug: var=ansible_env`) is forwarded by external logging.
- **Cribl 4.21 pipeline (`cribl/aap_env_mask.yml`):** run with `cribl pipe` against 356 external-logging events captured from live AAP 2.4 jobs. 13 events held the secret before, 0 after, and all 356 events were kept. Not run as a live route.

## Hypotheses (not tested)

- The forwarder configs behave the same with a live job pod as with replayed output.
- AAP keeps working when the runner container is filtered or excluded, because receptor reads the stream from the kubelet and not from the collector.
- A `message.env.<VAR>` field seen in a log platform comes from job pod stdout, not from AAP's external logging.
- Built-in credential types other than VMware vCenter leak the same way. The list comes from the injector source; only VMware vCenter was run.
- A runner line that fails JSON parsing in the forwarder keeps its raw text. Not observed either way.
- The `EXEC` drop rule in the filter-by-name config. The same rule was tested in the strip-env config; it was added to the filter-by-name config afterwards.
- Other AAP, Logging and Cribl versions behave the same.
