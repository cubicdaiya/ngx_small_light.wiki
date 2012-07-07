## ngx_small_light

ngx_small_light is a dynamic image transformation module for Nginx.
And ngx_small_light is written for using as the same way as [mod_small_light](http://code.google.com/p/smalllight/) as possible in Nginx.(mod_small_light is a Apache module)

## Installation

Before install ngx_small_light( and nginx), install following dependencies.

  - [PCRE](http://www.pcre.org/)
  - [ImageMagick](http://www.imagemagick.org/script/index.php)

```
cd ${ngx_small_light_src_dir}
./setup
cd {$nginx_src_dir}
./configure --with-pcre --add-module=${ngx_small_light_src_dir}
make
sudo make install
```
