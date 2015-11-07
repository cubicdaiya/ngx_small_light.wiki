## Configuration Example

```nginx
server {
    listen 8000;
    server_name localhost;

    small_light on;
    small_light_pattern_define lsize dw=500,dh=500,da=l,q=95,e=imagemagick,jpeghint=y;
    small_light_pattern_define msize dw=120,dh=120,da=l,q=95,e=imlib2,jpeghint=y;
    small_light_pattern_define ssize dw=60,dh=60,da=l,q=95,e=gd;

    location ~ small_light[^/]*/(.+)$ {
        set $file $1;
        rewrite ^ /$file;
    }
}
```

## Directives

### small_light

|Syntax |small_light on &#124; off|
|---------|-----------|
|Default|off|
|Context|server|

This directive sets whether ngx_small_light is enabled in a server context.

### small_light_getparam_mode

|Syntax |small_light_getparam_mode on &#124; off|
|---------|-----------|
|Default|off|
|Context|server|

This directive sets whether converting-image is enabled by GET parameters 
instead of a specific pattern-url of small_light(e.g. ``/small_light(dw=200,dh=200)``).
At the expense of it, a specific pattern-url of small_light is disabled. 
But you need to set both **small_light** and **small_light_getparam_mode** 'on' to enable the feature of this directive.

### small_light_material_dir

|Syntax|small_light_material_dir $material_dir_path|
|---------|-----------|
|Default||
|Context|server|

This directive assigns the directory for embedded icon images.

### small_light_pattern_define

|Syntax |small_light_pattern_define $pattern_name $parameters|
|---------|-----------|
|Default||
|Context|server|

This directive names comma-delimited parameters.

### small_light_imlib2_temp_dir

|Syntax |small_light_imlib2_temp_dir path [ level1 [ level2 [ level 3]]] |
|---------|-----------|
|Default|/tmp 1 2|
|Context|server|

This directive assigns the directory for temporary file for Imlib2 processing.

### small_light_buffer

|Syntax |small_light_imlib2_temp_dir size|
|---------|-----------|
|Default|1M|
|Context|server|

This directive assigns the maximum size of the buffer used for reading images
when Content-Length is not set in response headers.

## Parameters

|Parameter|Type|Default|Description|
|---------|-----------|-----------|-----------|
|sx|coord||source x coordinate|
|sy|coord||source y coordinate|
|sw|coord||source witdh|
|sh|coord||source height|
|dx|coord|sx|destination x coordinate|
|dy|coord|sy|destination y coordinate|
|dw|coord|sw|destination width|
|dh|coord|sh|destination height|
|da|char|l|destination aspect ratio contol|
|ds|char|n|destination scaling control(s, n)|
|cw|number||canvas width|
|ch|number||canvas height|
|cc|color|000000|canvas color|
|bw|number||border width|
|bh|number||border height|
|pt|char|n|pass through cntrol|
|q|number||quality|
|of|string||output format(jpg, gif, png, webp)|
|p|string||named pattern of comma-delimited parameters|
|e|string|imagemagick|engine name(imagemagick, imlib2, gd)|
|sharpen|string||radius,sigma|
|unsharp|string||radius,sigma,amount,threshold|
|blur|string||radius,sigma|
|embedicon|string||embedded icon file in 'small_light_material_dir'|
|ix|number|0|embedded icon x coordinate|
|iw|number|0|embedded icon y coordinate|
|jpeghint|char|n|enable jpeg hinting|
|cmyk2rgb|char|n|convert colorspace from CMYK to sRGB|
|angle|number|0|angle of rotation(90, 180, 270)|
|progressive|char|n|make JPEG progressive|
|rmprof|char|y|remove profile|

Types of each parameter is following.

|Type|Description|
|---------|-----------|
|coord|coordicante or pixel. percent when appeinding 'p'|
|char|character|
|number|number|
|color|rrggbb(aa)|
|string|string|

## Named Pattern

ngx_small_light can name comma-delimited parameters with the 'small_light_define_patern'.

```nginx
small_light_pattern_define small dw=120,dh=120,q=80,e=imagemagick,jpeghint=y;
```

If above line is added to some server context in nginx.conf, following two URLs return same response.

```
http://$host:$port/small_light(p=lsize)/img/image.jpg
http://$host:$port/small_light(dw=500,dh=500,da=l,q=95,e=imagemagick,jpeghint=y)/img/image.jpg
```
