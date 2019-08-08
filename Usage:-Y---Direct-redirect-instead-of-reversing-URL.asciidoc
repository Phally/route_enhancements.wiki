Hello,

this library can be changed a little bit to just provide redirections instead of going to ::reverse which can sometimes gives you wrong URL.

> protected function redirect($params) {
>     $url = FULL_BASE_URL .'/'. $params['controller'] .'/' . $params['action'];
>     $url.= '?' . http_build_query ($params['named']);
>
>     if ($this->options['permanent']) {
>       $code = 301;
>       $status = 'Moved Permanently';
>     } else {
>       $code = 302;
>       $status = 'Found';
>     }
>
>     $this->header('HTTP/1.1 ' . $code . ' ' . $status);
>     $this->header('Location: ' . $url);
>     $this->_stop();
>   }