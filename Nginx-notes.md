

* [Caching](https://www.oreilly.com/library/view/nginx-cookbook/9781492078470/ch04.html)
* [load location block in different confs](https://stackoverflow.com/questions/55691000/how-to-include-location-blocks-in-nginx)

## General notes
* Setting debug level can be helpful when troubleshooting: `error_log  /var/log/nginx/error.log debug;` (usually in `nginx.conf`)
* 400 Bad Request, The SSL certificate error' (and 'uninitialized variable while logging request'?) might be due to `ssl_verify_depth` not being set

## How to do specific things
* **upstream_http_headers**: 
* [Proxy pass url from get argument](https://serverfault.com/questions/671991/nginx-proxy-pass-url-from-get-argument)