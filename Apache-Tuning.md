# Tuning Notes

* What is in the WSGI environment passed to the clearinghouse?
* Why do we see so many clearinghouse starts? Are they threads? Or processes?
** Is apache killing idle processes and creating new processes? It doesn't seem to be, based on the START time (`ps aux | grep httpd`)
** Why isn't apache killing idle processes?
*** We are setting the mpm_prefork variables to keep max 10 idles processes, but have more than that.
* Should we set `KeepAlive` to `Off`?
* We disabled database pooling (`NullPool`) in SQLAlchemy. Can we re-enable it?
* We set a max of 20 workers in mpm_prefork. Can we bump that number up?

# Web server configuration for SSL
* Portal scores A at https://www.ssllabs.com/ssltest/
* Clearinghouse scores A at https://www.ssllabs.com/ssltest/

# GPO Lab WSGI environment
In the GPO Lab, the clearinghouse has the following WSGI environment (partial):

```
01/23/2017 14:29:07:INFO    :chapi:CH_SERVER: 'mod_wsgi.version': (3, 3)
01/23/2017 14:29:07:INFO    :chapi:CH_SERVER: 'wsgi.multiprocess': False
01/23/2017 14:29:07:INFO    :chapi:CH_SERVER: 'wsgi.multithread': True
01/23/2017 14:29:07:INFO    :chapi:CH_SERVER: 'mod_wsgi.process_group': 'ch_server'
```

# AWS mock environment
Using the same settings in the httpd conf file on a mock server, the likely WSGI environment is:

```
'mod_wsgi.version': (3, 4)
'wsgi.multiprocess': True
'wsgi.multithread': False
'mod_wsgi.process_group': ''
```

# Changing the AWS WSGI environment
How do we change the WSGI environment? We want multithread, no multiprocess, and a process_group.

If we add the `WSGIProcessGroup` directive, we get the same environment we used to have

```
WSGIProcessGroup ch_server
```
