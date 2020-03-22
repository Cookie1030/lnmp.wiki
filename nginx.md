yum install -y gcc gcc-c++ glibc pcre-devel  zlib-devel openssl-devel

groupadd -g 80 www
adduser -o --home /www --uid 80 --gid 80 -c "Web Application" www

cd /srv
wget http://nginx.org/download/nginx-1.15.8.tar.gz
tar zxvf nginx-1.15.8.tar.gz
cd nginx-1.15.8

./configure  --prefix=/opt/local/nginx --sbin-path=/opt/local/nginx/sbin/nginx --conf-path=/opt/local/nginx/conf/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --pid-path=/var/run/nginx/nginx.pid --lock-path=/var/lock/nginx.lock --user=www --group=www --with-http_ssl_module --with-http_stub_status_module --with-http_gzip_static_module --http-client-body-temp-path=/var/tmp/nginx/client/ --http-proxy-temp-path=/var/tmp/nginx/proxy/ --http-fastcgi-temp-path=/var/tmp/nginx/fcgi/ --http-uwsgi-temp-path=/var/tmp/nginx/uwsgi --http-scgi-temp-path=/var/tmp/nginx/scgi --with-pcre
make && make install

ln -s /opt/local/nginx/sbin/nginx /usr/bin/
mkdir -pv /var/tmp/nginx/client/
nginx -t
nginx
