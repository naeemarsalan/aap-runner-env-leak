# AAP job credentials leaking into logs

Credentials injected as environment variables end up in the log platform. This repo has a workaround for each install type that keeps the job logs flowing and removes only the credentials.

## AAP on OpenShift

**Problem:** the job pod prints the full job environment on stdout, and cluster log forwarding ships it.

**Do this:** merge the inputs, filters and runner pipeline from [`clusterlogforwarder-strip-env.yaml`](clusterlogforwarder-strip-env.yaml) into your existing ClusterLogForwarder. Do not apply the file as it is: it would replace a forwarder of the same name and its output is a placeholder. Job logs still reach the log platform; the `env` object, the base64 payload and `-vvv` `EXEC` lines with variable assignments are removed.

Alternative:

- [`clusterlogforwarder-filter-by-env-name.yaml`](clusterlogforwarder-filter-by-env-name.yaml): remove only named variables, or drop the record when a name matches a pattern.

**Prerequisites:**

- OpenShift Logging 6 (`observability.openshift.io/v1` ClusterLogForwarder).
- An existing ClusterLogForwarder with a working output and collector service account, and permission to edit it.
- The namespace where job pods run, and the runner container name (`worker` by default).

## AAP RPM install

**Problem:** AAP's own external logging forwards the environment in task results. The runner stream itself does not reach journald or `/var/log`.

**Do this:** add the Cribl pipeline [`cribl/aap_env_mask.yml`](cribl/aap_env_mask.yml) on the route that carries AAP's external logging. Every event still reaches the log platform; every value under `env` and `ansible_env` becomes `REDACTED`.

**Prerequisites:**

- Cribl Stream in the log path, and permission to add a pipeline and route.
- No other route delivers the same events unmasked.
- AAP external logging sends JSON events to Cribl (for example the Splunk HEC source).
- Log agents do not collect `/tmp/receptor` or `/tmp/awx_*`. The pipeline does not handle those files.

## Assumptions

- Tested on AAP 2.6 on OpenShift with Logging 6.5, and AAP 2.4 RPM on RHEL 9.9 with Cribl 4.21. Other versions are untested.
- The OpenShift configs were tested by replaying captured job pod output, and the Cribl pipeline with `cribl pipe` on captured events. Neither has run in a live route. Test before relying on them.
- Runner lines are valid JSON. What the forwarder does with a runner line that fails to parse was not tested.
- The secrets are in environment variables. Secrets a playbook prints as free text, or stores under another field name (for example a custom fact), are not removed by any of these.
- On OpenShift, the `-vvv` rule matches `EXEC /bin/sh -c 'VAR=value ...`. Commands wrapped by privilege escalation are not matched. The filter-by-name alternative leaves the other variables in place by design.
- With the OpenShift fix, runner records arrive as `structured.*` fields, not `message`. Existing searches need updating.
- In Cribl, the pipeline expects each event's JSON as a string in `_raw`. An event that was split, is not a JSON object, or arrives as already-parsed fields passes through unmasked. If a task result contained the environment, that event's `stdout` text is replaced with `REDACTED` as well.
- These are workarounds. The product fix is for the runner to mask the environment itself.

## More detail

- What was tested and what is still a hypothesis: [`docs/tested-and-hypotheses.md`](docs/tested-and-hypotheses.md)
- Reproducing: [`test/`](test/)
