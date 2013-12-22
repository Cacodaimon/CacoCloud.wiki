Before you can start installing CacoCloud, make sure you have a running Arch Linux on your Raspberry Pi, install Arch Linux on a SD card from [here](http://archlinuxarm.org/platforms/armv6/raspberry-pi).

### Install needed packages
The following packages has to be installed first.

```
pacman -S php php-fpm nginx php-mcrypt php-sqlite git nodejs sqlite3
```

Since `nodejs` is installed, the grunt cli can be installed via npm. 

```
npm install -g grunt-cli
```

### Creating a Self-Signed Certificate 

**CacoCloud** should be served via https, let's create a self signed certificate.

```
mkdir /etc/httpd/ssl
openssl req -new -x509 -days 365 -nodes -out /etc/httpd/ssl/caco-cloud.pem -keyout /etc/httpd/ssl/caco-cloud.key
```

### Install CacoCloud

Run the following command to clone the latest version via git:

```
cd /srv/http
git clone https://github.com/Cacodaimon/CacoCloud.git
```

Run the **build.sh** script located here: **/srv/http/CacoCloud**.
 
### Configuring php fpm and nginx
#### Enable PHP output compression
If you wants to recieve the API responses compressed, edit the **/etc/php/php.ini** config file for enabling output compression.

```
zlib.output_compression = On
zlib.output_compression_level = 1
```

#### Add php-fpm and nginx to the servers autostart.
```
systemctl enable  php-fpm
systemctl enable  nginx
```

#### Configure nginx

Configure the **/etc/nginx/nginx.conf** configuration file like in the example below:

```
worker_processes 1;

events {
    worker_connections 1024;
}

http {
    include mime.types;
    default_type application/octet-stream;
    sendfile on;
    keepalive_timeout 15;
    gzip on;
    gzip_comp_level 1;

    server {
        listen 443 default_server ssl;
        #listen              443;
        #ssl                 on;
        ssl_certificate     /etc/httpd/ssl/caco-cloud.pem;
        ssl_certificate_key /etc/httpd/ssl/caco-cloud.key;
        ssl_session_timeout 5m;

        location / {
            root /srv/http/CacoCloud/public/;
            index  index.html index.htm;
        }

        location ~ \.php {
            root            /srv/http/CacoCloud/public;
            fastcgi_pass    unix:/run/php-fpm/php-fpm.sock;
            fastcgi_index   index.php;
            fastcgi_param   SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            try_files       $uri $uri/ /index.php?$request_uri;
            fastcgi_intercept_errors on;
            include         /etc/nginx/fastcgi_params;
        }

        location /api {
            root                    /srv/http/CacoCloud/public;
            fastcgi_split_path_info ^/api/(.+\.php)(/.+)$;
            try_files               /api/$uri $uri /api/index.php?$uri&$args;
        }
    }
} 
```

Restart the service and enjoy using **CacoCloud** on your Raspberry Pi.

```
systemctl restart php-fpm
systemctl restart nginx
```

### Overclocking

**At your own risk!**

If CacoCloud runs too slow think about [Overclocking]     (https://wiki.archlinux.org/index.php/Raspberry_Pi#Overclocking.2FUnderclocking) your Raspberry Pi, SSL and Mcrypt needs a lot of perfromance.