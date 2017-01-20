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
