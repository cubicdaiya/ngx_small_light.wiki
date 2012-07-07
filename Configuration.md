# Configuration

## Configuration Example

```nginx
server {
    listen 8000;
    server_name localhost;

    small_light on;
    small_light_pattern_define msize dw=500,dh=500,da=l,q=95,e=imagemagick,jpeghint=y;
    small_light_pattern_define ssize dw=120,dh=120,da=l,q=95,e=imagemagick,jpeghint=y;

    location ~ small_light[^/]*/(.+)$ {
        set $file $1;
        rewrite ^ /$file;
    }
}
```

## Directives

### ngx_small_light

|Syntax |ngx_small_light on OR off|
|---------|-----------|
|Default|off|
|Context|server|

This directive sets whether ngx_small_light is enabled in a server context.

### ngx_small_light_material_dir

|Syntax |ngx_small_light_material_dir {$material_dir_path}|
|---------|-----------|
|Default||
|Context|server|

This directive assigns the directory for embedded icon images.

### ngx_small_light_pattern_define

|Syntax |ngx_small_light_pattern_define {$pattern_name} {$parameters}|
|---------|-----------|
|Default||
|Context|server|

This directive names sets of parameter.



