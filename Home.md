Hydra 异步的事件服务


#发送事件:
```php
Hydra::trigger("echo","pylon") ;
```

# 订阅消费

```php
  require_once("hydra.php") ;
  class ConsumeDemo implements HydraConsume
  {
      public function consume(HydraDTO $dto)
      {
          echo "-----------------\n" ;
          echo $dto->name  ;
          echo " " ;
          echo $dto->data ;
          echo "\n" ;
          return true ;

      }
      public function needStop($job)
      {
          if(!$job) return true ;
          return false ;
      }
  }
```


```php
  $consumer = new HydraSvc();
  $consumer->subscribe("echo","demo",new ConsumeDemo);
  $consumer->serving(new EmptyLogger() );

  //可选
  $consumer->unsubscribe("echo","demo");

```