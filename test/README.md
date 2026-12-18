# Reproducing

1. Create a custom credential type with one secret field and an injector from `../credential-types/`, adapted to set `ZZ_SECRET` (env), `zz_secret` (extra var) or `ZZ_SECRET_FILE` (file).
2. Create a credential of that type with a unique dummy value.
3. Run `canary.yml` against localhost with the credential attached.
4. While the job runs, capture the pod log (`oc logs -f <automation-job-pod>`) and search it for the dummy value.

To see the second copy, base64-decode the line after `{"zipfile": N}` and unzip it; look in the file `command`.
