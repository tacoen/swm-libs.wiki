## htmlize function

### Create container

```create_container($container,$tag="div",$attr=NULL )```

### Set Cache

``` set_cache( $container, $mode=false, $expire=0 )```

### Query

``` query( $container, $element, $func=NULL, $attr=NULL, $order=NULL, $array_passed=array(), $enclose=false )```

### Add

``` add( $container, $func, $name=NULL, $array_passed=array() )```

### Build 

``` build( $container, $close=true )```

### Style Query

``` style_query( $container , $name, $url, $media, $order=NULL )```

### Script Query

``` script_query( $container , $name, $url , $order=NULL )```


### 

``` form_query( $container, $el='input', $name, $type='text', $func, $label=NULL, $option=array(), $array_passed=array() )```

### Add Attribute into form element

``` fq_addAttribute( $container, $name, $attr )```


### Form: Submit
``` fq_submitter( $container, $name=NULL, $with_cancel=NULL )```
