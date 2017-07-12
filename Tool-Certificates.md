# Requesting a tool certificate

When a tool developer wants a certificate for their tool, point them at http://groups.geni.net/geni/wiki/GENIDeveloper/ToolCertificates for the procedure for submitting a request.

# Creating a tool certificate

There are three pieces of information required to generate a tool certificate:
 
1. A certificate signing request (CSR) from the tool developer or admin
2. A unique id for use in the tool's URN
   * This is generally something like ''tool''-''instance'' and must follow the [rules for tool URNs](http://groups.geni.net/geni/wiki/GAPI_AM_API_DRAFT/Adopted#ToolCertificates)
3. An email address for the developer or admin of this tool instance
   * Often a mailing list, but may be an individual developer

Tool certificates are signed by the member authority (MA) because they are actors in GENI and thus similar to members. The logic goes that generally speaking, certificates signed by an MA are used to secure communications with GENI services while certificates signed by a slice authority (SA) are for passive objects in GENI (projects, slices). In the future we may want to introduce a new "tool authority" but for now the MA will suffice.

## Signing the tool CSR

* Use `geni-sign-tool-csr` to sign tool CSRs and thus generate tool certificates.
* Run the command via user `www-data` because the CA directory where certificates are stored is owned by `www-data`
  * N.B. Take care that `www-data` may not have permission to write the certificate to your directory. It is advisable to write the certificate to `/tmp`. If `geni-sign-tool-csr` cannot write to the requested file it will write it to stdout so that it is not lost. If for some reason it does get lost you can find it manually in `/usr/share/geni-ch/CA/newcerts` where all generated certificates are stored.
* Use the MA key (`/usr/share/geni-ch/ma/ma-key.pem`) and MA certificate (`/usr/share/geni-ch/ma/ma-cert.pem`) to sign the tool certificate.
* Use the authority found in the URN of the MA certificate (probably `ch.geni.net` unless you're testing on a development host)

Here is a sample command for a instance "instance1" of tool "tool1" with admin email address "tool-admins@example.com":

```
# Set environment variables
export TOOL_EMAIL=example@example.com
export TOOL_NAME=collector-example
export TOOL_CSR=collector-example.csr
export TOOL_EXPIRATION=1825  # 5 years

# Generate the certificate
sudo -u www-data geni-sign-tool-csr -k /usr/share/geni-ch/ma/ma-key.pem -c /usr/share/geni-ch/ma/ma-cert.pem \
    -a ch.geni.net -d "${TOOL_EXPIRATION}" -e "${TOOL_EMAIL}" -i "${TOOL_NAME}" --csr "${TOOL_CSR}" > /tmp/"${TOOL_NAME}".pem
```

## Compute expiration days
Here are a few lines of Python to compute how many days between now and a future date.
We are expiring certificates in early September right now, so we use that as the future date.
The output goes in the above signing command as the `$TOOL_EXPIRATION`.

```
import datetime
x= datetime.datetime(2014, 9, 4)
(x - datetime.datetime.now()).days + 1

```

## Preserving the Subject

_N.B. This is an advanced use case and atypical._

In rare circumstances we want to preserve the Subject present in the certificate signing request. This is not the default behavior of the `geni-sign-tool-csr` script, but available as a command line option. The default behavior is to ignore the Subject in the CSR and generate our own using UUID and email address.

If the CSR contains a subject that should be present in the resulting certificate, use the `--use-csr-subject` to carry it forward from the CSR to the certificate.
